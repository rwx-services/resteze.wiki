# Leaky Bucket Strategy

A bucket that holds up to `capacity` units and drains continuously at `leak_rate` units per second. Each request pours one unit in. When a request would overflow the bucket, it waits for enough to drain. The effect is a steady outbound rate of `leak_rate` requests per second, with `capacity` controlling how much backlog is tolerated before callers start waiting.

```ruby
module CampaignApi
  class RateLimiter
    strategy :leaky_bucket, capacity: 10, leak_rate: 5
  end
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `capacity:` | required | Units the bucket holds; how many requests can queue up before waiting starts |
| `leak_rate:` | required | Units drained per second, and so the sustained rate |

## Behaviour

With `capacity: 2, leak_rate: 1` and an empty bucket:

| Time | Request | Result |
|---|---|---|
| 0 | 1st, 2nd | admitted; the bucket is full |
| 0 | 3rd | would overflow: waits 1 second for one unit to drain, then is admitted |
| 1 | 4th | full again: waits 1 second |
| 7 | 5th | the bucket drained empty at second 4: admitted at once |

`rate_limit` reports `limit` as the capacity, `remaining` as the whole units of room left, and `reset` as the time the bucket would be empty, or `nil` when it already is.

## Token bucket or leaky bucket?

Both enforce the same long-run rate. The difference is what happens after a quiet period:

| | After idling | Shape of traffic |
|---|---|---|
| [[Token Bucket Strategy]] | a burst of `capacity` requests goes out at once | bursty, then paced |
| Leaky bucket | requests still go out one per `1/leak_rate` seconds | steady |

Pick the leaky bucket when the API, or the service behind it, wants an even stream: a `capacity:` of 1 means strict spacing, a larger capacity lets short bursts through at the cost of later waits. Pick the token bucket when the API explicitly allows bursts.

## When to use it

- The API documents a rate ("5 requests per second") and penalises bursts, or you have been asked to smooth your traffic.
- You are feeding a downstream system that prefers steady load, regardless of what the API allows.

See [[Rate Limits]] for the limiter these strategies plug into, and [[Custom Rate Limit Strategies]] for writing one.
