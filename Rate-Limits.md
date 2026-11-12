# Rate Limits

An API with a rate limit refuses requests that arrive too fast, usually with a 429, sometimes only after a quota you could not see has been spent. A client that ignores the limit fails at the worst moment, under load, and a client that retries blindly makes it worse. Handling it well means three things: pacing requests so the limit is rarely hit, knowing where you stand at any moment, and recovering sensibly when the API says no anyway. The algorithm the API enforces, what it reports back, and what a reasonable recovery looks like all differ from one API to the next.

Resteze provides the framework for all three without assuming the specifics of any API. Each client module gets a `RateLimiter`, which the client consults at fixed points in every request: before sending, after every response, and after every 429. Built-in strategies cover the four common algorithms, the limiter exposes its view of the limit on every response and error, and the retry policy is yours to set. The rest of this page covers each in turn.

## What Resteze does on its own

Two things, both HTTP rather than API-specific:

- A **429** raises `MyApi::RateLimitError`, a subclass of `MyApi::Error` like every other HTTP failure (see [[Responses and Errors]]).
- **`RateLimitError#retry_after`** reads the HTTP `Retry-After` header and returns seconds, whether the API sent delay-seconds or an HTTP-date. It is `nil` when the header is absent.

Everything else goes through the limiter, and every method on the default limiter is a no-op.

> [!IMPORTANT]
> **The limiter's scope is one process.** Its state lives in memory in the `MyApi.rate_limiter` instance. It is shared by every thread in that process and by nothing outside it. Two Puma workers, or a web process and a job process, each keep their own count, so a strategy configured with the API's full limit lets N processes send N times that limit between them. Before deploying a strategy, decide how to handle this:
>
> - **Divide the limit.** Give each process `limit ÷ processes`, so the local budgets add up to the API's. Simple, and correct as long as the process count is known.
> - **Follow the API's counters.** A [[Fixed Window Strategy|fixed window]] with `headers: true` takes its count and window from the API's response headers, so every process converges on the server's view after each call. There is still a small race between responses, which `retry?` covers.
> - **Rely on `retry?`.** With no strategy, or one that is only approximately right, a `retry?` override with a small attempt cap is what keeps a multi-process deployment correct.
>
> A shared store behind the limiter's state, such as Redis, would remove the limitation. The strategies already do all their bookkeeping through that state under the limiter's lock, so it is possible without changing them, but it is not built in today.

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

The four common algorithms are built in. Choose one with `rate_limit_with` on the module (or `strategy` inside `class RateLimiter`, when you are reopening it anyway to override `retry?` and the rest); each has its own page with options, a worked timeline, and advice on when it fits:

```ruby
module CampaignApi
  rate_limit_with :fixed_window, limit: 250_000, window: 3600, headers: true
end
```

| Strategy | Options | One line |
|---|---|---|
| [[Fixed Window Strategy]] `:fixed_window` | `limit:`, `window:`, `headers:`, `reset:` | N per window, windows aligned to the first request. `headers: true` follows the API's own `X-RateLimit-*` counters |
| [[Sliding Window Strategy]] `:sliding_window` | `limit:`, `window:` | N in any trailing window. Exact, no edge bursts |
| [[Token Bucket Strategy]] `:token_bucket` | `capacity:`, `refill_rate:` | Bursts up to the capacity, then paced at the refill rate |
| [[Leaky Bucket Strategy]] `:leaky_bucket` | `capacity:`, `leak_rate:` | A steady outbound rate; bursts are smoothed, not allowed |

When none of them describes how the API counts, write one: [[Custom Rate Limit Strategies]] has the contract and a complete example.

With a strategy in place:

- `before_request` waits until the request fits the budget. The wait happens outside the limiter's lock, so one thread sleeping never stops another thread from being admitted or from recording a response.
- `rate_limit` on any response or error returns a `Resteze::RateLimit` with `limit`, `remaining`, `reset` (a time, as seconds since the epoch, or `nil`) and `exhausted?`, reflecting the strategy's current view rather than any particular header.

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
  rate_limit_with :fixed_window, limit: 250_000, window: 3600, headers: true, on_wait: :raise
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

`on_wait:` is also a constructor argument, `CampaignApi::RateLimiter.new(on_wait: :raise)`, and `RateLimitError.new(message, retry_after: seconds)` builds such an error by hand from your own `before_request` override. Under `on_wait: :raise` a retry that `retry?` approved is not slept either: the 429 itself is raised, carrying its `retry_after`, so a spent local budget and a real 429 reach the job the same way.

### Bounding every wait

Every wait the limiter honours, whether a strategy's or a retry's, is clamped to `max_wait` seconds, one hour by default. That is what stands between your worker threads and a server that sends `Retry-After: 99999999` or a reset header a year out, by mistake or otherwise: the thread waits at most `max_wait`, and a non-finite value can never reach `sleep`. Set it next to `on_wait:` in `rate_limit_with`, or in the constructor, to whatever your workload can tolerate:

```ruby
strategy :fixed_window, limit: 1000, window: 60, max_wait: 120
```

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

## Instrumentation

The request event described on [[Responses and Errors]] cannot see the limiter's waits, because they happen before the request starts, and it never fires at all for a request the limiter refused. So the limiter has its own event. `rate_limit.wait.<key>` fires every time `wait` is called, whether by a strategy before sending or by the client before a retry:

```ruby
ActiveSupport::Notifications.subscribe("rate_limit.wait.campaign_api") do |event|
  event.duration              # milliseconds actually waited
  event.payload[:seconds]     # the wait asked for, after max_wait clamping
  event.payload[:reason]      # :throttle (a strategy) or :retry (after a 429)
  event.payload[:attempt]     # 1, 2, … for :retry; absent for :throttle
  event.payload[:on_wait]     # :sleep or :raise
  event.payload[:exception]   # set when on_wait: :raise refused the request instead of waiting
  event.payload[:api_module]  # "CampaignApi"
end
```

Summing `duration` tells you how much time the client loses to rate limiting; counting events by `reason` tells you how often it is paced versus how often the API pushed back. A refused request shows up here with `exception` set, which is the only place it shows up.

The request event also gains `payload[:rate_limit]`, the limiter's view of the quota after each exchange (`limit`, `remaining`, `reset`) whenever the limiter reports one, so a remaining-quota gauge comes from the events you already subscribe to.

## Deciding what to build

For a new client, answer these in order:

1. **Does the API publish an algorithm and numbers?** Pick the matching strategy with those numbers. Fixed window with headers when the API reports its count; token or leaky bucket when it documents a burst and a rate; sliding window when it documents "N per trailing minute".
2. **Does it say nothing until a 429?** Skip the strategy. Override `retry?` with a small attempt cap and let `retry_after` read `Retry-After`.
3. **How does it say how long to wait?** `Retry-After`: nothing to do. Another header or the body: override `retry_after`.
4. **Is a 429 the only signal?** No: raise `RateLimitError` from `body_error` or a middleware.
5. **Will the client run inside background jobs?** Add `on_wait: :raise` and let the job system reschedule from `retry_after`.
6. **Do some endpoints need special treatment?** Override `before_request` or `retry?` and branch on the path.
