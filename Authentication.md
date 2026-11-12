# Authentication

Almost every API wants a credential on every request, and the ways they want it are few: a key in a header or query parameter, a username and password, a bearer token, or a client certificate presented when the connection is made. Writing that into each client by hand means the same `request_headers` override everywhere, and nowhere to put the two things that differ between schemes: what happens at connection time, and what to do when the API answers 401.

Resteze gives each client module an `Authenticator`. One line on the module, `authenticate_with`, names the scheme and hands it the credential, and the client applies it on every request. Schemes are implementations of one base class, so a scheme Resteze does not ship is a small subclass of the same thing. You only open `MyApi::Authenticator` itself to override how it behaves.

## Choosing a scheme

The credential lives in a module setting, filled by an initializer the way `api_base` is, and the strategy reads it through a callable:

```ruby
module WidgetApi
  include Resteze

  class << self
    attr_accessor :api_key
  end

  authenticate_with :api_key, header: "X-Api-Key", value: -> { WidgetApi.api_key }
end

# config/initializers/widget_api.rb
WidgetApi.configure do |config|
  config.api_base = "https://api.widgets.example/"
  config.api_key  = ENV["WIDGET_API_KEY"]
end
```

That is the whole of it. Every request from every resource in `WidgetApi` now carries the header. The callable runs on each request, so a key rotated by reassigning `WidgetApi.api_key` takes effect at once, and a setting that is still `nil` when a request goes out raises an `ArgumentError` naming the option instead of sending an empty credential.

Each built-in scheme has its own page with its options, what it sends, and how to test a client that uses it:

| Scheme | Page | Sends |
|---|---|---|
| `:api_key` | [[API Key Strategy]] | the key in a header (default `X-Api-Key`) or in the query string on every request |
| `:basic` | [[HTTP Basic Strategy]] | `Authorization: Basic <base64 of username:password>` |
| `:bearer` | [[Bearer Token Strategy]] | `Authorization: Bearer <token>`, or another prefix such as `Token` |
| `:mtls` | [[Mutual TLS Strategy]] | a client certificate on the TLS connection; nothing on the requests |

When none of them fits, [[Custom Authentication Strategies]] has the contract and a complete worked scheme.

Every credential option takes a value or something callable. The callable normally reads a module setting as above; it can equally read anywhere else, such as `-> { TokenStore.current }` for a token the application obtained some other way. A literal works for a value that never changes, such as a certificate path.

Schemes combine. An API that wants a client certificate and an API key is two lines:

```ruby
authenticate_with :mtls,    cert: Rails.root.join("config/certs/client.pem"), key: Rails.root.join("config/certs/client-key.pem")
authenticate_with :api_key, value: -> { WidgetApi.api_key }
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

## Replacing the instance

`WidgetApi.authenticator` is built once from `WidgetApi::Authenticator`. Assign another to replace it, which tests do to swap credentials, or `nil` to go back to the default:

```ruby
WidgetApi.authenticator = Resteze::Authenticator.new(strategy: Resteze::Authenticator::Bearer.new(token: "test"))
```

Whatever is assigned is told which module it serves, so it raises `WidgetApi`'s errors.

## The escape hatch

`Client#request_headers` is still there and still overridable. The authenticator is the right place for a credential; `request_headers` remains the right place for headers that are not one, such as a version pin or a user agent.
