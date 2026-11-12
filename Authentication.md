# Authentication

Almost every API wants a credential on every request, and the ways they want it are few: a key in a header or query parameter, a username and password, a bearer token, or a client certificate presented when the connection is made. Writing that into each client by hand means the same `request_headers` override everywhere, and nowhere to put the two things that differ between schemes: what happens at connection time, and what to do when the API answers 401.

Resteze gives each client module an `Authenticator`. You name the scheme and hand it the credential, and the client applies it on every request. Schemes are implementations of one base class, so a scheme Resteze does not ship is a small subclass of the same thing.

## Choosing a scheme

The credential lives in a module setting, filled by an initializer the way `api_base` is, and the strategy reads it through a callable:

```ruby
module WidgetApi
  include Resteze

  class << self
    attr_accessor :api_key
  end

  class Authenticator
    strategy :api_key, header: "X-Api-Key", value: -> { WidgetApi.api_key }
  end
end

# config/initializers/widget_api.rb
WidgetApi.configure do |config|
  config.api_base = "https://api.widgets.example/"
  config.api_key  = ENV["WIDGET_API_KEY"]
end
```

That is the whole of it. Every request from every resource in `WidgetApi` now carries the header. The callable runs on each request, so a key rotated by reassigning `WidgetApi.api_key` takes effect at once, and a setting that is still `nil` when a request goes out raises an `ArgumentError` naming the option instead of sending an empty credential. The built-in schemes:

| Scheme | Options | Sends |
|---|---|---|
| `:api_key` | `value:`, and `header:` (default `X-Api-Key`) or `query:` | The key in that header, or in the query string on every request whatever the method |
| `:basic` | `username:`, `password:` | `Authorization: Basic <base64 of username:password>` |
| `:bearer` | `token:`, `scheme:` (default `Bearer`) | `Authorization: Bearer <token>`; `scheme: "Token"` for APIs that want another prefix |
| `:mtls` | `cert:`, `key:`, `ca_file:`, `passphrase:`, `verify:` | A client certificate on the TLS connection; nothing on the requests |

Every credential option takes a value or something callable. The callable normally reads a module setting as above; it can equally read anywhere else, such as `-> { TokenStore.current }` for a token the application obtained some other way. A literal works for a value that never changes, such as a certificate path.

Schemes combine. An API that wants a client certificate and an API key is two lines:

```ruby
class Authenticator
  strategy :mtls,    cert: "config/client.pem", key: "config/client-key.pem"
  strategy :api_key, value: -> { WidgetApi.api_key }
end
```

### Mutual TLS

`cert:` and `key:` are PEM strings, paths to PEM files, or callables returning either. `passphrase:` decrypts an encrypted key. `ca_file:` is the path to a CA bundle for verifying the server when the system store is not enough, and `verify: false` turns server verification off, which is for development against a self-signed endpoint and nothing else.

The certificate lives in the connection rather than on requests, so it is applied when `Client.default_connection` builds the per-thread Faraday connection. A client that overrides `default_connection` must pass `connection_options` to Faraday itself:

```ruby
class Client
  def self.default_connection
    Thread.current["#{client_name}_default_connection"] ||= Faraday.new(connection_options) do |conn|
      # ...
    end
  end
end
```

## What happens on a request

The client consults the authenticator at three points:

| Method | When | What the built-ins do |
|---|---|---|
| `connection_options` | when the per-thread connection is built | `:mtls` returns its `ssl:` options; the others return nothing |
| `apply(request)` | before every request; `request` has `headers`, `params` and `query` to mutate | the header and query schemes add their credential |
| `refresh?(error, attempt)` | after a `WidgetApi::AuthenticationError` (401 or 403); `attempt` starts at 1 | the built-ins return `false`; a scheme that can renew its credential returns `true` once and the request is sent again |

A retry after `refresh?` is one request to the [[Rate Limits|rate limiter]] and two events to [[Responses and Errors#instrumentation|instrumentation]], so a renewed credential is visible in the metrics as a 401 followed by a 200.

`request.query` is new with the authenticator: parameters put there go in the query string regardless of the HTTP method, where `params` becomes the body for anything but GET, HEAD and DELETE. `Client#execute_request` accepts `query:` directly too, for the rare endpoint that wants both a body and a query string.

## Writing your own scheme

Every built-in is a subclass of `Resteze::Authenticator::Strategy`, and a custom scheme is the same. Implement `apply`; add `connection_options` and `refresh?` when the scheme needs them. Mutable state, such as a cached credential, goes in the `state` hash the authenticator passes in, which is shared by every thread and every strategy on the authenticator and is already under its lock when your code runs. Prefix your keys with the scheme's name.

Here is a scheme for an API that issues short-lived session tokens from a login endpoint and answers 401 when one expires:

```ruby
module WidgetApi
  class SessionToken < Resteze::Authenticator::Strategy
    def initialize(login_url:, username:, password:)
      super()
      @login_url = login_url
      @username  = username
      @password  = password
    end

    def apply(request, state)
      state[:session_token] ||= login
      request.headers["X-Session-Token"] = state[:session_token]
    end

    # On a 401, log in again and ask for one retry. A second 401 in a row
    # means the credentials are wrong, not the token: give up.
    def refresh?(_error, attempt, state)
      return false if attempt > 1

      state[:session_token] = login
      true
    end

    private

    def login
      response = Faraday.post(@login_url, { username: resolve(@username), password: resolve(@password) }.to_json,
                              "Content-Type" => "application/json")
      JSON.parse(response.body).fetch("token")
    end
  end

  class << self
    attr_accessor :username, :password
  end

  class Authenticator
    strategy SessionToken, login_url: "https://api.widgets.example/login",
                           username: -> { WidgetApi.username }, password: -> { WidgetApi.password }
  end
end
```

Things to notice:

- `apply` and `refresh?` run under the authenticator's lock, so when a token expires and ten threads get 401s at once, the first to reach `refresh?` logs in and the rest find the new token already in `state`. The lock is what prevents ten logins.
- The login call uses a plain Faraday connection, not the module's client, so it does not go through the module's own authenticator, error mapping or rate limiter. For a login endpoint that is usually what you want.
- `resolve` turns a value-or-callable option into its value. It is available to every strategy.

Options after the class in `strategy MyScheme, **options` go to your constructor.

## Schemes that live in their own gems

OAuth 2.0 and signed JWTs are the same kind of thing, a `Strategy` subclass that fetches or signs a token and caches it in `state`, but they pull in dependencies that a client using an API key should not have to install. They are meant to ship as separate gems that provide a strategy class, used like any custom scheme:

```ruby
strategy Resteze::OAuth2::ClientCredentials, token_url: "...", client_id: ..., client_secret: ...
```

Until such a gem exists, an application that obtains a token by any means can hand it to `:bearer` through a callable.

## Replacing the instance

`WidgetApi.authenticator` is built once from `WidgetApi::Authenticator`. Assign another to replace it, which tests do to swap credentials, or `nil` to go back to the default:

```ruby
WidgetApi.authenticator = Resteze::Authenticator.new(strategy: Resteze::Authenticator::Bearer.new(token: "test"))
```

Whatever is assigned is told which module it serves, so it raises `WidgetApi`'s errors.

## The escape hatch

`Client#request_headers` is still there and still overridable. The authenticator is the right place for a credential; `request_headers` remains the right place for headers that are not one, such as a version pin or a user agent.
