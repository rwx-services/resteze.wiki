# API Key Strategy

A static key the API issued, sent on every request either in a header or as a query-string parameter. The most common scheme, and the one most APIs mean by "API key".

```ruby
module WidgetApi
  include Resteze

  authenticate_with :api_key, header: "X-Api-Key"
end

WidgetApi.configure do |config|
  config.api_key = ENV["WIDGET_API_KEY"]
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `value:` | `:api_key` | Where the key comes from: a Symbol naming a module setting (read on every request), a callable, or a literal |
| `header:` | `X-Api-Key` | The header to send it in |
| `query:` | none | Send it as this query-string parameter instead of a header. Exclusive with `header:` |

## What it sends

With `header:`, one header on every request:

```
GET /widgets/42 HTTP/1.1
X-Api-Key: wk_live_7f3a…
```

With `query:`, one parameter in the query string on every request, including requests that have a JSON body:

```
POST /widgets?api_key=wk_live_7f3a… HTTP/1.1
Content-Type: application/json

{"name":"Sprocket"}
```

That last point is why the strategy exists rather than merging the key into `params`: `params` becomes the body for anything but GET, HEAD and DELETE, and a key in the body is not what the API is looking for. The authenticator's `request.query` always goes in the query string.

## Variants

**A prefixed key in the Authorization header.** Some APIs want `Authorization: Token <key>` or `Authorization: ApiKey <key>`. Either build the value or use the [[Bearer Token Strategy]] with a `scheme:`, which exists for exactly this:

```ruby
strategy :api_key, header: "Authorization", value: -> { "ApiKey #{WidgetApi.api_key}" }
authenticate_with :bearer, scheme: "ApiKey"                                     # the same request
```

**Two keys.** An API that wants an application id and a secret in separate headers is two strategies, each naming its own setting; both settings are declared for the initializer to fill:

```ruby
authenticate_with :api_key, header: "X-App-Id",     value: :app_id
authenticate_with :api_key, header: "X-App-Secret", value: :app_secret
```

## When the key is missing

A setting that is still `nil` on the first request, because the initializer never filled it or the environment variable is unset, raises an `ArgumentError` naming it (`WidgetApi.api_key is not set; the api_key authentication strategy needs it`) rather than sending an empty header and letting the API answer 401. `WidgetApi.authenticator.missing_settings` reports the same at boot.

## Testing a client that uses it

With WebMock, match the header or the query parameter:

```ruby
stub_request(:get, "https://api.widgets.example/widgets/42")
  .with(headers: { "X-Api-Key" => "test-key" })
  .to_return(body: '{"id":42}')

stub_request(:post, "https://api.widgets.example/widgets")
  .with(query: { "api_key" => "test-key" }, body: { name: "Sprocket" })
  .to_return(body: '{"id":43}')
```

Set `WidgetApi.api_key = "test-key"` in the test setup, or assign a throwaway authenticator with a literal (see [[Authentication#replacing-the-instance|Replacing the instance]]).

See [[Authentication]] for the authenticator these strategies plug into, and [[Custom Authentication Strategies]] for writing one.
