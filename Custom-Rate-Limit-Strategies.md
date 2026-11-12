# Custom Rate Limit Strategies

When none of the built-in strategies ([[Fixed Window Strategy]], [[Sliding Window Strategy]], [[Token Bucket Strategy]], [[Leaky Bucket Strategy]]) describes how an API counts, write one. A strategy is a small, stateless object that the [[Rate Limits|RateLimiter]] calls under its lock; everything else, retrying, `on_wait:`, thread safety and `rate_limit` on responses and errors, works the same as with a built-in.

## The contract

Subclass `Resteze::RateLimiter::Strategy` and implement up to three methods. Each is handed the limiter's state hash, already under the limiter's lock, and `now` as seconds since the epoch.

| Method | Required | Contract |
|---|---|---|
| `acquire(state, now)` | yes | Either record one request in `state` and return `0`, or record nothing and return the seconds until a request could be admitted. The limiter sleeps that long (or raises, under `on_wait: :raise`) and calls `acquire` again |
| `observe(state, response, now)` | no | Called after every response and every error, to learn from what the API reported. `response` is a `Response` (parsed body in `data`) or a `MyApi::Error` (parsed body in `json_body`); both answer `http_status`, `http_headers` and `http_body` |
| `describe(state, now)` | no | Returns a `Resteze::RateLimit` (`limit`, `remaining`, `reset`) for `rate_limit`, or `nil` |

Two rules keep it correct under concurrency:

- **All bookkeeping goes in `state`.** The strategy instance is shared by every thread and must hold only its configuration.
- **A wait must be a pure answer.** When `acquire` returns a positive number it must not have changed `state`, because the request has not been admitted and another thread may be admitted first.

Options after the class in `strategy MyStrategy, **options` go to your constructor. Call `super()` in it.

## A complete example: a daily quota

Suppose an API allows 10,000 calls per calendar day, resetting at midnight UTC, and reports the calls left in every response body as `calls_remaining`. That is not quite a [[Fixed Window Strategy|fixed window]], which aligns windows to the first request rather than the clock, so:

```ruby
module CampaignApi
  class DailyQuota < Resteze::RateLimiter::Strategy
    DAY = 86_400

    def initialize(limit:)
      super()
      @limit = limit
    end

    def acquire(state, now)
      roll(state, now)
      return (state[:day_started] + DAY) - now if state[:count] >= @limit # wait for midnight

      state[:count] += 1
      0
    end

    def observe(state, response, now)
      data = response.respond_to?(:data) ? response.data : response.json_body
      return unless data.is_a?(Hash) && data[:calls_remaining]

      roll(state, now)
      state[:count] = @limit - data[:calls_remaining].to_i # the server's count beats ours
    end

    def describe(state, now)
      roll(state, now)
      Resteze::RateLimit.new(limit: @limit, remaining: @limit - state[:count], reset: state[:day_started] + DAY)
    end

    private

    # Start a fresh count when the UTC day changes.
    def roll(state, now)
      today = now - (now % DAY)
      return if state[:day_started] == today

      state[:day_started] = today
      state[:count]       = 0
    end
  end

  class RateLimiter
    strategy DailyQuota, limit: 10_000
  end
end
```

Things to notice:

- `roll` is called at the top of every method, so the day boundary is handled no matter which method runs first. The first version of this example forgot `roll` in `observe`, and a server-reported count arriving before any request was then wiped out by the next `describe`.
- `observe` trusts the server. When the API says how many calls are left, that beats a local count, especially when several processes share one key.
- `describe` is what `response.rate_limit` and `error.rate_limit` return, so callers see `remaining` and the next `reset` without knowing the algorithm.

## Testing a strategy

The limiter takes an injectable clock and sleeper, so a strategy's arithmetic can be tested without waiting. A sleeper that advances a fake clock:

```ruby
now = Time.utc(2026, 1, 1, 23, 59, 50).to_f
sleeps = []
limiter = CampaignApi::RateLimiter.new(
  strategy: CampaignApi::DailyQuota.new(limit: 2),
  clock: -> { now },
  sleeper: ->(seconds) { sleeps << seconds; now += seconds }
)

2.times { limiter.throttle }        # admitted
limiter.throttle                    # waits 10 seconds, until midnight, then is admitted
sleeps                              # => [10.0]
limiter.rate_limit(nil).remaining   # => 1
```

`throttle` is the method `before_request` calls; driving it directly keeps the test free of HTTP. For the `observe` path, build a `CampaignApi::Response`, set `data`, and pass it to `track`.

## What does not belong in a strategy

- **Rules about the request itself.** `acquire` never sees the method or path. A separate budget for one endpoint, or a reserve kept back for important calls, belongs in the limiter's `before_request`, which does see them; see [[Rate Limits#overriding-the-lifecycle|Overriding the lifecycle]].
- **Deciding whether to retry a 429.** That is `retry?` and `retry_after` on the limiter.
- **Anything per thread.** The strategy is shared. If a limit really is per thread, keep the per-thread part in `Thread.current` from a limiter override, not in the strategy.
