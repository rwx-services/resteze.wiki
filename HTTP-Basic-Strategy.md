# HTTP Basic Strategy

A username and password, sent on every request as the standard `Authorization: Basic` header. Common for older APIs, internal services, and APIs that treat an account id and secret as a username and password pair.

```ruby
module WidgetApi
  include Resteze

  authenticate_with :basic
end

WidgetApi.configure do |config|
  config.username = ENV["WIDGET_API_USER"]
  config.password = ENV["WIDGET_API_PASSWORD"]
end
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `username:` | `:username` | A Symbol naming a module setting (read on every request), a callable, or a literal |
| `password:` | `:password` | The same |

## What it sends

```
GET /widgets/42 HTTP/1.1
Authorization: Basic dXNlcjpwYXNz
```

The value is the base64 of `username:password`, as RFC 7617 describes. The strategy builds it with Ruby's packer and needs no `base64` gem.

A username cannot contain a colon: the server splits the decoded value on the first one, so `acme:ops` would log in as `acme` with the wrong password and get an unexplained 401. The strategy raises an `ArgumentError` naming the username instead. A password may contain colons freely.

Basic is only as private as the connection carrying it, since base64 is an encoding, not encryption. Use it over HTTPS, which every `api_base` should be anyway.

## Variants

**Secret-only APIs.** Some APIs want the secret as the username and an empty password, or the reverse. Name the setting for the real half and give a literal for the fixed one:

```ruby
authenticate_with :basic, username: :secret_key, password: ""
```

**Different setting names.** `username: :api_user, password: :api_secret` expects `WidgetApi.api_user` and `WidgetApi.api_secret` instead, and declares those.

**A colon in the username** is not allowed by the scheme itself; the API will reject it, and so will most servers. There is nothing the strategy can do about that.

## When a credential is missing

A setting that is still `nil` on the first request raises an `ArgumentError` naming it (`WidgetApi.password is not set; the basic authentication strategy needs it`). An empty string is allowed, since some APIs call for one.

## Testing a client that uses it

WebMock understands Basic directly:

```ruby
stub_request(:get, "https://api.widgets.example/widgets/42")
  .with(basic_auth: %w[test-user test-pass])
  .to_return(body: '{"id":42}')
```

See [[Authentication]] for the authenticator these strategies plug into, and [[Custom Authentication Strategies]] for writing one.
