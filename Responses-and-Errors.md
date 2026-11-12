# Responses and Errors

Every request a Resteze client makes ends one of two ways: with a `MyApi::Response`, or with an exception from the `MyApi::Error` hierarchy. This page covers both, then the two places where an API's own conventions need describing rather than assuming: failures reported inside a *successful* response, and rate limits. It closes with instrumentation, which sees all of it.

> Describes Resteze as of pull requests #7, #8, #9 and #10, open against `main` on 2026-11-12. Before those merge, `rescue MyApi::Error` does not catch HTTP errors, and `success?`, `body_error`, `rate_limit` and `RateLimitError` do not exist.

## The response object

`retrieve`, `list`, `save`, `destroy` and every generated action go through `Client#execute_request`, which returns a `MyApi::Response`. You meet it directly when you call `request` yourself, and as `result.http_response` on a `Result`.

| Method | Meaning |
|---|---|
| `data` | The parsed body: a Hash or Array for JSON and XML, the raw String for anything else |
| `http_status`, `http_headers`, `http_body` | The raw response |
| `request_id` | The `Request-Id` response header, when the API sends one |
| `success?` | Any 2xx |
| `ok?` | Exactly 200. A `201 Created` is `success?` but not `ok?` |
| `rate_limit` | The API's rate-limit headers as a `RateLimit`, or `nil` (see [Rate limits](#rate-limits)) |

Parsing follows the `Content-Type` header and defaults to JSON. A 204, a 3xx, or a blank body leaves `data` as the raw body rather than raising.

## The error hierarchy

`include Resteze` builds a complete set of error classes inside your module. Every one of them is a subclass of your module's own `Error`:

```
StandardError
└── Resteze::Error
    └── MyApi::Error
        ├── MyApi::ApiError             5xx, and any 4xx with no more specific class
        ├── MyApi::ApiConnectionError   connection refused, timeout, SSL failure
        ├── MyApi::AuthenticationError  401, 403
        ├── MyApi::InvalidRequestError  400, and requests the client could not build
        └── MyApi::RateLimitError       429, with #retry_after
```

The `RaiseError` middleware in the client maps every Faraday error onto that tree:

| What happened | Raised |
|---|---|
| 400 | `MyApi::InvalidRequestError` |
| 401 or 403 | `MyApi::AuthenticationError` |
| 429 | `MyApi::RateLimitError` |
| Any other 4xx, any 5xx | `MyApi::ApiError` |
| Connection refused, timeout, SSL failure | `MyApi::ApiConnectionError` |
| 404, 409, 422 | `MyApi::ResourceNotFound`, `MyApi::ConflictError`, `MyApi::UnprocessableEntityError` (see below) |
| `retrieve` or `destroy` with a blank id | `MyApi::InvalidRequestError`, before any request is sent |

Three things follow from this that are worth holding on to:

- **`rescue MyApi::Error` catches everything** the client raises from an HTTP exchange, with the one exception described next.
- **Errors are isolated per module.** `rescue BrazeApi::Error` never catches a `GithubApi::ApiError`, even though both gems are built on Resteze and both sit under `Resteze::Error`. Two clients in one process cannot swallow each other's failures.
- **The Faraday error is still there** as `e.cause`.

**The three Faraday-derived classes.** For compatibility with earlier releases, 404, 409 and 422 raise classes that subclass Faraday's `ResourceNotFound`, `ConflictError` and `UnprocessableContentError` rather than `MyApi::Error`. They are still namespaced in your module, so they never cross APIs either, and they carry Faraday's `response`, `response_status`, `response_headers` and `response_body`. Rescue them by name, or alongside the base:

```ruby
begin
  MyApi::Widget.retrieve(42)
rescue MyApi::ResourceNotFound
  nil
rescue MyApi::Error => e
  raise unless e.http_status.to_i >= 500
  retry_later(e)
end
```

### What an error carries

```ruby
begin
  MyApi::Widget.retrieve(42)
rescue MyApi::Error => e
  e.message               # Faraday's message, e.g. "the server responded with status 503 for GET …"
  e.http_status           # 503; nil for connection failures
  e.http_headers          # the response headers
  e.header("Retry-After") # case-insensitive header lookup
  e.http_body             # the raw body
  e.json_body             # the body parsed as JSON or XML when it parses, else nil
  e.response              # Faraday's response hash: { status:, headers:, body:, request: }
  e.rate_limit            # RateLimit or nil
  e.cause                 # the original Faraday error
end
```

`RateLimitError` adds `retry_after`: the `Retry-After` header as a number of seconds, whether the API sent delay-seconds or an HTTP-date, or `nil` when absent. `InvalidRequestError` adds `param`, the offending parameter when the client knows it.

### Adding your own

Subclass the nearest built-in so existing rescues keep working, and raise it from a Faraday middleware placed before `RaiseError` in the connection stack. The worked example is in [docs/ADVANCED_USAGE.md](https://github.com/rwx-services/resteze/blob/main/docs/ADVANCED_USAGE.md#custom-error-handling). For failures the API reports in a 2xx body you do not need middleware at all; read on.

## Failures reported in a successful response

Some APIs answer with a 2xx and put the failure in the body. Braze is the canonical case:

```
POST /users/track   201  { "message": "success", "errors": [ { "type": "...", "input_array": "events", "index": 0 } ] }
POST /users/track   200  { "message": "Invalid API key" }
```

The first is a partial failure: the batch was accepted and some records in it were rejected. The second is a hard failure wearing a 200. The status-based middleware cannot see either, so your client has to say what "failed" means for this API.

Override `body_error` on your module's `Response`. It receives the parsed `Response` after the middleware has accepted the status. Return an exception to raise it, or `nil` to accept the response:

```ruby
module Braze
  class Response
    SUCCESS = %w[success queued].freeze

    def self.body_error(response)
      data = response.data
      return unless data.is_a?(Hash)
      return if SUCCESS.include?(data[:message]) && data[:errors].blank?

      ApiError.from_response(response, data[:message] || "errors in response body")
    end
  end
end

begin
  Braze::User.track(events: batch)
rescue Braze::ApiError => e
  e.http_status          # 201
  e.json_body[:errors]   # the per-record errors
end
```

`Error.from_response` builds the error with `http_status`, `http_headers`, `http_body` and `json_body` filled in from the response, and the `Response` itself as `e.response`. The hook runs inside `execute_request`, so the error it returns is caught by `rescue Braze::Error` and instrumented with its status like any other. A 4xx still wins: the middleware raises before the hook runs.

**Raise, or expose?** Raising on a partial failure is consistent with the rest of Resteze, and nothing is lost because the exception carries the whole body. If callers will routinely accept the good records and inspect the bad ones, give them a distinct class to rescue (`class PartialFailure < ApiError`), or return `nil` from the hook for the partial case and let them read `result.errors` off the `Result`, which already exposes every key the body had.

## Rate limits

Every `Response` and every `MyApi::Error` exposes `rate_limit`, read from the response headers. It is `nil` when the API sent none of them.

```ruby
response = Braze::Campaign.request(:get, "/campaigns/list")
response.rate_limit.limit        # 250000
response.rate_limit.remaining    # 249990
response.rate_limit.reset        # as the API sent it: an epoch for Braze and GitHub,
                                 # seconds-until for APIs following the IETF draft
response.rate_limit.exhausted?   # remaining == 0

begin
  Braze::User.track(events: batch)
rescue Braze::RateLimitError => e
  e.rate_limit.remaining   # 0
  e.retry_after            # seconds, from Retry-After
end
```

The default header names are `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`, matched case-insensitively. That covers Braze and GitHub. For an API that uses other names, configure them on the module; any key you leave out keeps its default:

```ruby
module MyApi
  include Resteze

  configure do |config|
    config.rate_limit_headers = { limit: "RateLimit-Limit", remaining: "RateLimit-Remaining", reset: "RateLimit-Reset" }
  end
end
```

### Retrying

Resteze raises `RateLimitError` and leaves the retry policy to you, because the right policy depends on the endpoint: a `GET` can always be retried, a `POST` only when the API promises a 429 means "not processed". For automatic retries add the [`faraday-retry`](https://github.com/lostisland/faraday-retry) gem (not a Resteze dependency) and put it **after** `RaiseError` in the stack. That places it nearer the adapter, so it sees the raw 429 and retries before `RaiseError` turns the final answer into an error, and `retry_statuses: [429]` makes it honor `Retry-After` on its own:

```ruby
require "faraday/retry"

module Braze
  class Client
    def self.default_connection
      Thread.current["#{client_name}_default_connection"] ||= Faraday.new do |conn|
        conn.use Faraday::Request::UrlEncoded
        conn.use Middleware::RaiseError
        conn.request :retry, max: 3, interval: 0.5, backoff_factor: 2,
                             retry_statuses: [429], methods: %i[get post]
        conn.adapter Faraday.default_adapter
      end
    end
  end
end
```

Keep the `Thread.current` memoization when you override `default_connection`; the base client relies on one connection per thread. The full recipe, including non-standard retry headers, is in [docs/CONFIGURATION.md](https://github.com/rwx-services/resteze/blob/main/docs/CONFIGURATION.md#rate-limits).

## Instrumentation

The client fires an `ActiveSupport::Notifications` event for every request, named `request.<key>` where the key is your module name underscored (`Braze` → `request.braze`; set `INSTRUMENTATION_KEY` in the module to choose another).

```ruby
ActiveSupport::Notifications.subscribe("request.braze") do |event|
  event.duration              # milliseconds
  event.payload[:method]      # :post
  event.payload[:path]        # "/users/track"
  event.payload[:status]      # 201, 429, …
  event.payload[:request_id]  # the Request-Id header
  event.payload[:api_module]  # "Braze"
  event.payload[:exception]   # ["Braze::RateLimitError", "…"] when the request raised
end
```

The event fires whether the request succeeded or raised. When it raised with an HTTP response behind it, including an error from `body_error`, `status` and `request_id` are filled in from that response, so a histogram keyed on status sees the 429s and the 503s next to the 200s. A connection failure has no status and leaves both keys unset. With no subscribers the instrumentation costs nothing.

## Checklist for a new client

Questions to answer about the API before you write the first resource:

1. **Which statuses mean failure, and does any 2xx carry one?** If a successful status can carry an error, override `Response.body_error`.
2. **Which headers carry the rate limit?** If they are not the `X-RateLimit-*` set, configure `rate_limit_headers`.
3. **Should 429s be retried automatically, and for which methods?** If yes, add `faraday-retry` after `RaiseError` as above.
4. **Does the API send a request id?** Resteze reads `Request-Id`. If the API uses another name, read it from `http_headers` or `e.header(...)` for now.
5. **What should callers rescue?** Document `rescue MyApi::Error` as the catch-all, and name the specific classes they will want: `RateLimitError`, `AuthenticationError`, `ResourceNotFound`.
