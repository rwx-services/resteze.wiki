# Bearer Token Strategy

A token in the `Authorization` header with a scheme prefix, `Bearer` by default. This is how most modern APIs take a personal access token or a long-lived API token, and how a token the application obtained some other way is handed to the client.

```ruby
module WidgetApi
  include Resteze

  authenticate_with :bearer
end

WidgetApi.configure do |config|
  config.api_key = ENV["WIDGET_API_KEY"]
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `token:` | `:api_key` | Where the token comes from: a Symbol naming a module setting (read on every request), a callable, or a literal |
| `scheme:` | `Bearer` | The prefix before the token in the header |

## What it sends

```
GET /widgets/42 HTTP/1.1
Authorization: Bearer eyJhbGciOi…
```

With `scheme: "Token"`:

```
Authorization: Token 7f3a9c…
```

## Variants

**Another prefix.** APIs differ on the word before the token: `Bearer`, `Token`, `ApiKey`, a vendor name. `scheme:` sets it; the strategy does nothing else with it.

**Another setting name.** `token: :access_token` expects `WidgetApi.access_token` instead of `api_key`, and declares it.

**A token from elsewhere.** A callable can read anything. An application that runs its own token exchange and keeps the result in a store hands it over without the client knowing where it came from:

```ruby
authenticate_with :bearer, token: -> { TokenStore.current_for(:widget_api) }
```

Because the callable runs on every request, a store that refreshes the token in the background is picked up without any coordination with the client. What the strategy does not do is refresh the token itself when the API answers 401; a scheme that can renew its own credential is a [[Custom Authentication Strategies|custom strategy]] with `refresh?`.

## When the token is missing

A setting that is still `nil` on the first request raises an `ArgumentError` naming it (`WidgetApi.api_key is not set; the bearer authentication strategy needs it`) rather than sending `Authorization: Bearer ` and letting the API answer 401.

## Testing a client that uses it

```ruby
stub_request(:get, "https://api.widgets.example/widgets/42")
  .with(headers: { "Authorization" => "Bearer test-token" })
  .to_return(body: '{"id":42}')
```

See [[Authentication]] for the authenticator these strategies plug into, and [[Custom Authentication Strategies]] for writing one.
