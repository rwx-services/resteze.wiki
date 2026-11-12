# Sliding Window Strategy

At most `limit` requests in any trailing `window` of seconds, measured from the current moment backwards. There are no window boundaries: a request is admitted when fewer than `limit` requests were admitted in the last `window` seconds, and otherwise waits until the oldest of them ages out.

```ruby
module CampaignApi
  class RateLimiter
    strategy :sliding_window, limit: 100, window: 60
  end
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `limit:` | required | Requests allowed in any trailing window |
| `window:` | required | Window length in seconds |

## Behaviour

With `limit: 3, window: 10`:

| Time | Request | Result |
|---|---|---|
| 0 | 1st | admitted |
| 4 | 2nd | admitted |
| 4 | 3rd | admitted |
| 6 | 4th | three requests in the last 10 seconds: waits 4 seconds, until the 1st ages out at 10, then is admitted |
| 14 | 5th | the two at second 4 aged out at 14: admitted |

Compare the [[Fixed Window Strategy]], where the 4th request would have waited for a boundary and the 5th might have found a fresh window.

The implementation keeps the time of each admitted request until it ages out (a "sliding log"), so it is exact rather than an approximation. Memory is bounded by `limit`; for a limit in the millions, prefer a fixed window.

`rate_limit` reports `limit`, `remaining` as the requests still admissible right now, and `reset` as the time the oldest counted request ages out, which is when one more slot opens. `reset` is `nil` when nothing is counted.

## When to use it

- The API documents a trailing window: "no more than N requests in any 60-second period".
- You want the smoothest behaviour a count-based limit can give, with no edge bursts.

If the API documents a burst allowance and a sustained rate rather than a count per window, the [[Token Bucket Strategy]] models that directly.

See [[Rate Limits]] for the limiter these strategies plug into, and [[Custom Rate Limit Strategies]] for writing one.
