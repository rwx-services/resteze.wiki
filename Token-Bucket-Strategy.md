# Token Bucket Strategy

A bucket holds up to `capacity` tokens and is refilled continuously at `refill_rate` tokens per second. Each request takes one token. When the bucket is empty, the next request waits for the next token to arrive. After a quiet period the bucket is full, so a burst of up to `capacity` requests goes through at once; sustained traffic is paced at the refill rate.

```ruby
module CampaignApi
  class RateLimiter
    strategy :token_bucket, capacity: 20, refill_rate: 5
  end
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `capacity:` | required | Maximum tokens, and so the largest burst |
| `refill_rate:` | required | Tokens added per second, and so the sustained rate |

Refill is continuous, not in steps: half a second at 2 tokens per second adds one token.

## Behaviour

With `capacity: 3, refill_rate: 2` and a full bucket:

| Time | Request | Result |
|---|---|---|
| 0.0 | 1st, 2nd, 3rd | admitted; the bucket is empty |
| 0.0 | 4th | waits 0.5 seconds for one token, then is admitted |
| 0.5 | 5th | the token just arrived was taken by the 4th: waits another 0.5 seconds |
| 10.0 | 6th | ten seconds of refill would be 20 tokens, capped at 3: admitted, 2 left |

`rate_limit` reports `limit` as the capacity, `remaining` as the whole tokens in the bucket, and `reset` as the time the next token arrives when the bucket is empty, else `nil`.

## Translating an API's numbers

APIs rarely say "token bucket" outright. The signs are a burst allowance plus a sustained rate:

| The API says | Configure |
|---|---|
| "10 requests per second, bursts up to 50" | `capacity: 50, refill_rate: 10` |
| "600 per minute, bursts up to 100" | `capacity: 100, refill_rate: 10` (600 ÷ 60) |
| "5 per second, no bursting" | `capacity: 1, refill_rate: 5`, or a [[Leaky Bucket Strategy]] |

## When to use it

- The API documents both a burst size and a sustained rate.
- Your traffic is naturally bursty, such as a batch job that fires many calls then idles, and the API tolerates that.

If the API wants a steady stream rather than bursts, the [[Leaky Bucket Strategy]] enforces the same long-run rate without them.

See [[Rate Limits]] for the limiter these strategies plug into, and [[Custom Rate Limit Strategies]] for writing one.
