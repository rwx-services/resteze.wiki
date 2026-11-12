# Fixed Window Strategy

At most `limit` requests in each `window` of seconds. Windows are consecutive and aligned to the first request: if the first call lands at 10:00:07 with a 60-second window, the windows run 10:00:07 to 10:01:07, 10:01:07 to 10:02:07, and so on. When a window's count reaches the limit, the next request waits for the window to end.

```ruby
module CampaignApi
  class RateLimiter
    strategy :fixed_window, limit: 100, window: 60
  end
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `limit:` | required unless `headers:` supplies it | Requests allowed per window |
| `window:` | required | Window length in seconds |
| `headers:` | `false` | `true` to follow the API's `X-RateLimit-*` headers, or a Hash naming other headers; see below |
| `reset:` | `:epoch` | How to read the reset header: `:epoch` for a time, `:seconds` for a countdown |

## Behaviour

With `limit: 3, window: 60` and the first request at second 0:

| Time | Request | Result |
|---|---|---|
| 0 | 1st | admitted, count 1 |
| 5 | 2nd | admitted, count 2 |
| 9 | 3rd | admitted, count 3 |
| 12 | 4th | waits 48 seconds for the window to end, then is admitted into the next window as its 1st |
| 61 | 5th | admitted, count 2 of the second window |

A quiet period changes nothing about the alignment: a request at second 200 lands in the fourth window (180 to 240), not in a window that starts at 200.

`rate_limit` on any response or error reports `limit`, `remaining` as `limit - count`, and `reset` as the time the current window ends.

## Following the API's headers

Some APIs tell you where you stand on every response, in headers such as `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. `headers: true` makes the strategy follow those instead of trusting its own count:

```ruby
strategy :fixed_window, window: 3600, headers: true
```

After each response the strategy compares what the server reported with what it counted locally and keeps the stricter view:

- **Remaining.** Within a window the lower of the local and reported remaining counts wins. Requests this process admitted after the server produced that response are not in the server's number yet, so the server's count alone would over-admit by the number in flight; the local count alone would miss what other processes spent. The minimum is right in both cases.
- **Reset.** The local window is moved so that it ends at the reported reset. A reset beyond the end of the local window means the server has moved on to a new window, so the budget is refreshed.
- **Limit.** Taken from the header when present. `limit:` can be left out entirely; the strategy also works when the API sends only the remaining count, and a reported `remaining` of zero makes it wait even with no limit known. Until the first response arrives, a strategy with no limit admits everything.

This keeps the local view right even when several processes or hosts share one API key, since each learns the shared count from the server after every call.

Pass a Hash to name different headers, and `reset: :seconds` when the API reports the reset as a countdown rather than a time. Names you leave out keep their defaults:

```ruby
strategy :fixed_window, limit: 1000, window: 60, reset: :seconds,
                        headers: { remaining: "RateLimit-Remaining", reset: "RateLimit-Reset" }
```

Header names are matched case-insensitively. A header whose value is not an integer is ignored, and a reset that is non-finite or more than one window in the future is not trusted: it cannot legitimately be further away than the end of the current window, so it is clamped to that. Combined with the limiter's `max_wait`, a bad header costs at most one bounded wait.

## When to use it

- The API documents "N requests per minute" or "per hour" and nothing about bursts or pacing.
- The API reports its own counters in headers. With `headers: true` this is the only strategy that stays correct across processes.

Its weakness is the window edge: a client can make `limit` requests at the end of one window and `limit` more at the start of the next, so an API that enforces a *sliding* window may still answer 429 to a client that never exceeded a fixed one. When the API documents a trailing window, use the [[Sliding Window Strategy]].

See [[Rate Limits]] for the limiter these strategies plug into, and [[Custom Rate Limit Strategies]] for writing one.
