# HTTP Basic Strategy

A username and password, sent on every request as the standard `Authorization: Basic` header. Common for older APIs, internal services, and APIs that treat an account id and secret as a username and password pair.

```ruby
module WidgetApi
  include Resteze

  class << self
    attr_accessor :username, :password
  end

  class Authenticator
    strategy :basic, username: -> { WidgetApi.username }, password: -> { WidgetApi.password }
  end
end

WidgetApi.configure do |config|
  config.username = ENV["WIDGET_API_USER"]
  config.password = ENV["WIDGET_API_PASSWORD"]
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `username:` | required | A callable (read on every request) or a literal |
| `password:` | required | A callable or a literal |

## What it sends

```
GET /widgets/42 HTTP/1.1
Authorization: Basic dXNlcjpwYXNz
```

The value is the base64 of `username:password`, as RFC 7617 describes. The strategy builds it with Ruby's packer and needs no `base64` gem.

Basic is only as private as the connection carrying it, since base64 is an encoding, not encryption. Use it over HTTPS, which every `api_base` should be anyway.

## Variants

**Secret-only APIs.** Some APIs want the secret as the username and an empty password, or the reverse. A literal works for the fixed half:

```ruby
strategy :basic, username: -> { WidgetApi.secret_key }, password: ""
```

**A colon in the username** is not allowed by the scheme itself; the API will reject it, and so will most servers. There is nothing the strategy can do about that.

## When a credential is missing

A `username:` or `password:` that resolves to `nil` raises an `ArgumentError` on the first request, naming the option and the strategy. An empty string is allowed, since some APIs call for one.

## Testing a client that uses it

WebMock understands Basic directly:

```ruby
stub_request(:get, "https://api.widgets.example/widgets/42")
  .with(basic_auth: %w[test-user test-pass])
  .to_return(body: '{"id":42}')
```

See [[Authentication]] for the authenticator these strategies plug into, and [[Custom Authentication Strategies]] for writing one.
