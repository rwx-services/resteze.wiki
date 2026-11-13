# Authentication

Almost every API wants a credential on every request, and the ways they want it are few: a key in a header or query parameter, a username and password, a bearer token, or a client certificate presented when the connection is made. Writing that into each client by hand means the same `request_headers` override everywhere, and nowhere to put the two things that differ between schemes: what happens at connection time, and what to do when the API answers 401.

Resteze gives each client module an `Authenticator`. One line on the module, `authenticate_with`, names the scheme and hands it the credential, and the client applies it on every request. Schemes are implementations of one base class, so a scheme Resteze does not ship is a small subclass of the same thing. You only open `MyApi::Authenticator` itself to override how it behaves.

## Choosing a scheme

Each scheme expects its credential in a conventional module setting, filled by an initializer the way `api_base` is. Declaring the scheme declares the setting, so there is nothing else to write:

```ruby
module WidgetApi
  include Resteze

  authenticate_with :api_key, header: "X-Api-Key"
end

# config/initializers/widget_api.rb
WidgetApi.configure do |config|
  config.api_base = "https://api.widgets.example/"
  config.api_key  = ENV["WIDGET_API_KEY"]
end
```

That is the whole of it. `authenticate_with :api_key` expects `WidgetApi.api_key`, declares the accessor, and reads it on every request, so a key rotated by reassigning `WidgetApi.api_key` takes effect at once. A setting that is still `nil` when a request goes out raises an `ArgumentError` naming it, `WidgetApi.api_key is not set`, instead of sending an empty credential. `WidgetApi.authenticator.missing_settings` lists the required settings that are still `nil`, for a check at boot; a scheme's optional ones, such as a key passphrase, are not reported.

Each built-in scheme has its own page with its options, what it sends, and how to test a client that uses it:

| Scheme | Page | Expects | Sends |
|---|---|---|---|
| `:api_key` | [[API Key Strategy]] | `api_key` | the key in a header (default `X-Api-Key`) or in the query string on every request |
| `:basic` | [[HTTP Basic Strategy]] | `username`, `password` | `Authorization: Basic <base64 of username:password>` |
| `:bearer` | [[Bearer Token Strategy]] | `api_key` | `Authorization: Bearer <token>`, or another prefix such as `Token` |
| `:mtls` | [[Mutual TLS Strategy]] | `client_cert`, `client_key`, `client_key_passphrase` | a client certificate on the TLS connection; nothing on the requests |

When none of them fits, [[Custom Authentication Strategies]] has the contract and a complete worked scheme.

The convention is a default, not a rule. Every credential option also takes a Symbol naming a different setting, a callable, or a literal:

```ruby
authenticate_with :api_key, value: :partner_key                  # expects WidgetApi.partner_key instead
authenticate_with :bearer,  token: -> { TokenStore.current }     # a token obtained some other way
authenticate_with :mtls,    cert: Rails.root.join("config/certs/client.pem"),
                            key:  Rails.root.join("config/certs/client-key.pem")   # literal paths
```

Schemes combine. An API that wants a client certificate and an API key is two lines:

```ruby
authenticate_with :mtls,    cert: Rails.root.join("config/certs/client.pem"), key: Rails.root.join("config/certs/client-key.pem")
authenticate_with :api_key
```

## What happens on a request

The client consults the authenticator at three points:

| Method | When | What the built-ins do |
|---|---|---|
| `connection_options` | when the per-thread connection is built | `:mtls` returns its `ssl:` options; the others return nothing |
| `apply(request)` | before every request; `request` has `headers`, `params` and `query` to mutate | the header and query schemes add their credential |
| `refresh?(error, attempt)` | after a `WidgetApi::AuthenticationError` (401 or 403); `attempt` starts at 1 | the built-ins return `false`; a scheme that can renew its credential returns `true` once and the request is sent again |

A retry after `refresh?` is one request to the [[Rate Limits|rate limiter]] and two events to [[Responses and Errors#instrumentation|instrumentation]], so a renewed credential is visible in the metrics as a 401 followed by a 200.

## Credentials and the log

At `Logger::DEBUG` the client logs each request in full, headers and query string included. Every built-in tells the client where it put the credential, and the client writes `[REDACTED]` there in the logged copy; the request itself is untouched. `Authorization` and `Proxy-Authorization` are masked no matter what, so a credential added through an overridden `request_headers` is covered too. A custom scheme declares its own through `sensitive_keys`; see [[Custom Authentication Strategies]].

```
WidgetApi::Client Full Request:

GET http://api.widgets.example/widgets/42
User-Agent: Ruby/3.4.2 Faraday/2.15.1 (net_http) Resteze/1.0.0 WidgetApi/1.0.0
Accept: application/json
Content-Type: application/json
X-Api-Key: [REDACTED]
```

`request.query` is new with the authenticator: parameters put there go in the query string regardless of the HTTP method, where `params` becomes the body for anything but GET, HEAD and DELETE. `Client#execute_request` accepts `query:` directly too, for the rare endpoint that wants both a body and a query string.

## Replacing the instance

`WidgetApi.authenticator` is built once from `WidgetApi::Authenticator`. Assign another to replace it, which tests do to swap credentials, or `nil` to go back to the default:

```ruby
WidgetApi.authenticator = Resteze::Authenticator.new(strategies: [Resteze::Authenticator::Bearer.new(token: "test")])
```

Whatever is assigned is told which module it serves, so it raises `WidgetApi`'s errors.

## The escape hatch

`Client#request_headers` is still there and still overridable. The authenticator is the right place for a credential; `request_headers` remains the right place for headers that are not one, such as a version pin or a user agent.
