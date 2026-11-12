# Rate Limits

Every API rate-limits differently. Some count requests in fixed windows and report the count in `X-RateLimit-*` headers. Others refill a token bucket, drain a leaky bucket, or count a sliding window, and say nothing until a 429. Some put the quota in the body, some signal a secondary limit with a 403, and many set different limits per endpoint. Resteze does not try to know any of this. Each client gets one object, its `RateLimiter`, through which it describes the API's mechanics, and the client consults that object at fixed points in every request.

## What Resteze does on its own

Two things, both HTTP rather than API-specific:

- A **429** raises `MyApi::RateLimitError`, a subclass of `MyApi::Error` like every other HTTP failure (see [[Responses and Errors]]).
- **`RateLimitError#retry_after`** reads the HTTP `Retry-After` header and returns seconds, whether the API sent delay-seconds or an HTTP-date. It is `nil` when the header is absent.

Everything else goes through the limiter, and every method on the default limiter is a no-op.

## The limiter

`include Resteze` creates `MyApi::RateLimiter < Resteze::RateLimiter`, and `MyApi.rate_limiter` is the one instance of it the client uses, shared by every thread in the process. The client calls it at these points:

| Method | When the client calls it | What the default does |
|---|---|---|
| `before_request(method, path, params:, headers:)` | before sending | waits for the strategy, if one is configured; otherwise nothing |
| `track(response_or_error)` | after every `Response` and every `MyApi::Error` | lets the strategy learn from what the API reported |
| `retry?(error, attempt)` | after a `MyApi::RateLimitError`; `attempt` counts failures so far, from 1 | `false` |
| `retry_after(error)` | before a retry, for how long to wait | the error's `retry_after` |
| `rate_limit(response_or_error)` | whenever `rate_limit` is read on a response or an error | the strategy's current view as a `Resteze::RateLimit`, or `nil` |

Both a `Response` and a `MyApi::Error` answer `http_status`, `http_headers` and `http_body`. A `Response` has the parsed body in `data`, an `Error` in `json_body`.

When `retry?` says yes, the client waits `retry_after` seconds and sends the request again. Each attempt is logged and instrumented on its own, so a retried request shows up as two events with two statuses.

## Picking a strategy

The four common algorithms are built in. Choose one with `strategy` in your module's `RateLimiter`:

```ruby
module CampaignApi
  class RateLimiter
    strategy :fixed_window, limit: 250_000, window: 3600, headers: true
  end
end
```

| Strategy | Options | Behaviour |
|---|---|---|
| `:fixed_window` | `limit:`, `window:` (seconds), `headers:`, `reset:` | At most `limit` requests per window, windows aligned to the first request. A spent window waits for the next one |
| `:sliding_window` | `limit:`, `window:` (seconds) | At most `limit` requests in any trailing window. Exact, with memory bounded by `limit` |
| `:token_bucket` | `capacity:`, `refill_rate:` (tokens per second) | Bursts of up to `capacity` after a quiet spell, then paced at the refill rate |
| `:leaky_bucket` | `capacity:`, `leak_rate:` (requests per second) | Smooths bursts into a steady rate; a full bucket waits for room |

With a strategy in place:

- `before_request` waits until the request fits the budget. The wait happens outside the limiter's lock, so one thread sleeping never stops another thread from being admitted or from recording a response.
- `rate_limit` on any response or error returns a `Resteze::RateLimit` with `limit`, `remaining`, `reset` (a time, as seconds since the epoch, or `nil`) and `exhausted?`, reflecting the strategy's current view rather than any particular header.

### Fixed windows that follow the API

Some APIs tell you where you stand on every response. `headers: true` makes the fixed window follow those headers instead of trusting its own count:

```ruby
strategy :fixed_window, window: 3600, headers: true
```

After each response the count becomes `limit - remaining` and the window is placed so that it ends at the reported reset. `limit:` can be left out, since the API sends it. This keeps the local view right even when several processes share one API key. Pass a Hash to name different headers, and `reset: :seconds` when the API reports the reset as a countdown rather than a time:

```ruby
strategy :fixed_window, limit: 1000, window: 60, reset: :seconds,
                        headers: { remaining: "RateLimit-Remaining", reset: "RateLimit-Reset" }
```

### Your own algorithm

Subclass `Resteze::RateLimiter::Strategy` and implement `acquire(state, now)`: record the request in `state` and return `0` to admit it, or return the seconds until one could be admitted and record nothing. `state` is the limiter's hash, already under its lock; `now` is seconds since the epoch. Optionally implement `observe(state, response, now)` to learn from responses and `describe(state, now)` to answer `rate_limit`. Then pass the class instead of a name:

```ruby
module MyApi
  class RateLimiter
    strategy PerEndpointBudget, budgets: { "/exports" => 10, "/events" => 1000 }
  end
end
```

## Responding to a 429

A strategy keeps you under the limit. `retry?` and `retry_after` decide what happens when the API still says no, and they work with or without a strategy:

```ruby
module CampaignApi
  class RateLimiter
    strategy :fixed_window, limit: 250_000, window: 3600, headers: true

    def retry?(_error, attempt)
      attempt <= 3
    end
  end
end
```

`retry_after` defaults to the HTTP `Retry-After` header. For an API that signals the wait through its own header or the body, override it. `header` does a case-insensitive lookup on the error, and `super` keeps the HTTP behaviour as the fallback:

```ruby
def retry_after(error)
  error.header("X-Retry-In")&.to_i || super
end
```

Whether to retry at all depends on the endpoint. A `GET` can always be retried; a `POST` only when the API promises that a 429 means "not processed". If that differs per endpoint, `retry?` can look at `error.response[:request]` for the method and path, or `before_request` can record them in state.

## Waiting without blocking a thread

By default a strategy makes `before_request` sleep in the calling thread until the request fits. That is right for a request/response cycle that has nothing else to do, and other threads are never blocked because the wait happens outside the lock. A background job is different: it would rather hand its worker thread back and run again later.

`on_wait: :raise` makes the limiter raise `MyApi::RateLimitError` instead of waiting. The error carries the computed wait in `retry_after` and has no `http_status`, because nothing was sent. It is a refusal rather than a failed attempt, so it never goes through `retry?`; the client raises it straight away.

```ruby
module CampaignApi
  class RateLimiter
    strategy :fixed_window, limit: 250_000, window: 3600, headers: true, on_wait: :raise
  end
end
```

With Sidekiq, let its retry mechanism do the rescheduling and read the wait off the error. Leave `retry?` at its default of `false` so a real 429 raises too, and both cases land in the same place:

```ruby
class TrackEventsJob
  include Sidekiq::Job

  sidekiq_options retry: 10

  sidekiq_retry_in do |_count, exception|
    exception.respond_to?(:retry_after) ? (exception.retry_after || 60) : :default
  end

  def perform(events)
    CampaignApi::User.track(events:)
  end
end
```

Why the job and not the limiter does the re-enqueueing: the limiter sees an HTTP request, not the unit of work. It cannot know the job class or its arguments, so it signals with an exception and leaves the rescheduling to the code that can. If you prefer to re-enqueue explicitly, rescue the error in `perform` and call `perform_in(e.retry_after || 60, events)`.

`on_wait:` is also a constructor argument, `CampaignApi::RateLimiter.new(on_wait: :raise)`, and `RateLimitError.new(message, retry_after: seconds)` builds such an error by hand from your own `before_request` override.

## Overriding the lifecycle

Any of the five methods can be overridden. Call `super` to keep the strategy's part. The one rule is that state goes in the limiter's hash, never in instance variables: `state` returns a snapshot, `update_state` merges values, and `synchronize { |state| ... }` yields the live hash for a read-modify-write sequence. All three take the lock for you and are safe to nest, so a subclass is thread-safe without doing anything about threads.

```ruby
module CampaignApi
  class RateLimiter
    strategy :fixed_window, limit: 250_000, window: 3600, headers: true

    # Keep a reserve for exports, which are expensive to retry
    def before_request(method, path, **)
      if path.start_with?("/users/export") && state[:remaining].to_i < 1_000
        raise RateLimitError, "reserve exhausted; export deferred"
      end

      super
    end

    def track(response)
      super
      update_state(remaining: rate_limit(response)&.remaining)
    end
  end
end
```

Raising from `before_request` refuses the request without sending it. Because the error is a `RateLimitError`, callers rescue it like any other.

## Limits that are not a 429

If the API reports a limit on another status, or inside a 2xx body, raise `RateLimitError` from the place that sees it so the limiter's `retry?` and `retry_after` apply. A body-level signal goes through `Response.body_error` ([[Responses and Errors]]):

```ruby
module QuotaApi
  class Response
    def self.body_error(response)
      return unless response.data.is_a?(Hash) && response.data[:error] == "rate_limited"

      RateLimitError.from_response(response, "rate limited")
    end
  end
end
```

A status-level signal, such as GitHub's 403 for secondary limits, is a Faraday middleware placed before `RaiseError` that raises `RateLimitError.new(message, http_status:, http_headers:)`.

## Replacing the instance

`MyApi.rate_limiter` is built once from `MyApi::RateLimiter`. Assign something else when a test wants a fresh one, or when the limiter needs constructor arguments:

```ruby
CampaignApi.rate_limiter = CampaignApi::RateLimiter.new(clock: -> { Time.now.to_f }, sleeper: ->(s) { sleep(s) })
```

The `clock` and `sleeper` arguments exist for exactly that reason: tests inject a fake clock whose "sleeps" advance time instead of waiting, which is how the gem's own strategy tests run in milliseconds.

## Deciding what to build

For a new client, answer these in order:

1. **Does the API publish an algorithm and numbers?** Pick the matching strategy with those numbers. Fixed window with headers when the API reports its count; token or leaky bucket when it documents a burst and a rate; sliding window when it documents "N per trailing minute".
2. **Does it say nothing until a 429?** Skip the strategy. Override `retry?` with a small attempt cap and let `retry_after` read `Retry-After`.
3. **How does it say how long to wait?** `Retry-After`: nothing to do. Another header or the body: override `retry_after`.
4. **Is a 429 the only signal?** No: raise `RateLimitError` from `body_error` or a middleware.
5. **Will the client run inside background jobs?** Add `on_wait: :raise` and let the job system reschedule from `retry_after`.
6. **Do some endpoints need special treatment?** Override `before_request` or `retry?` and branch on the path.
