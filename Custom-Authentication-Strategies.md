# Custom Authentication Strategies

When none of the built-in schemes ([[API Key Strategy]], [[HTTP Basic Strategy]], [[Bearer Token Strategy]], [[Mutual TLS Strategy]]) matches how an API authenticates, write one. Every built-in is a subclass of `Resteze::Authenticator::Strategy`, and a custom scheme is the same kind of subclass, used the same way.

## The contract

Implement `apply`; add `connection_options` and `refresh?` when the scheme needs them.

| Method | Required | Contract |
|---|---|---|
| `apply(request, state)` | yes | Add the credential to `request.headers`, `request.params` or `request.query`. `query` always goes in the query string whatever the HTTP method |
| `connection_options` | no | Faraday options the scheme needs on the connection, such as `ssl:`. Called once per thread when the connection is built |
| `refresh?(error, attempt, state)` | no | After a `MyApi::AuthenticationError` (401 or 403): renew the credential and return `true` to have the request sent once more, or `false`. `attempt` counts failures so far, starting at 1 |
| `sensitive_keys` | yes, in practice | Where `apply` put the credential, as `{ headers: [...], query: [...], params: [...] }`, so the client can mask it in the `DEBUG` log, which prints the whole request. Leave it out and the credential is logged |

Two rules keep it correct under concurrency:

- **Mutable state goes in `state`, never in instance variables.** The strategy instance is shared by every thread; `state` is the authenticator's hash, already under its lock when your code runs. It is also shared by every strategy on the authenticator, so prefix your keys with the scheme's name.
- **`apply` and `refresh?` run under the lock.** When a credential expires and ten threads get 401s at once, the first to reach `refresh?` renews it and the rest find the new one already in `state`. That is the whole reason the lock is there; do not spawn work outside it to "speed things up".

Options after the class in `authenticate_with MyScheme, **options` go to your constructor. Call `super()` in it, and use `required!(:name, value)` there for an option that must not be `nil`. Credential options follow the same convention as the built-ins: a `DEFAULTS` constant whose Symbol values name module settings makes `authenticate_with` declare those settings on the module, and the `resolve` helper turns an option into its value whether it is a Symbol (read from the module), a callable, or a literal. `resolve!` does the same but raises a clear `ArgumentError` naming the setting when it is `nil`. A setting the scheme can work without goes in an `OPTIONAL` constant (`OPTIONAL = %i[realm].freeze`, naming the option); it is still declared on the module, but `missing_settings` does not report it.

## A complete example: session tokens from a login endpoint

Suppose an API issues a short-lived session token from a login endpoint, wants it in an `X-Session-Token` header, and answers 401 when it expires. The scheme logs in on first use, caches the token, and logs in again once when the API rejects it:

```ruby
module WidgetApi
  class SessionToken < Resteze::Authenticator::Strategy
    # The settings this scheme expects; authenticate_with declares them.
    DEFAULTS = { username: :username, password: :password }.freeze

    def initialize(login_url:, username: :username, password: :password)
      super()
      @login_url = login_url
      @username  = username
      @password  = password
    end

    def apply(request, state)
      state[:session_token] ||= login
      request.headers["X-Session-Token"] = state[:session_token]
    end

    # On a 401, log in again and ask for one retry. A second 401 in a row
    # means the credentials are wrong, not the token: give up.
    def refresh?(_error, attempt, state)
      return false if attempt > 1

      state[:session_token] = login
      true
    end

    # Masked in the DEBUG log, which otherwise prints every header.
    def sensitive_keys
      { headers: ["X-Session-Token"] }
    end

    private

    def login
      body = { username: resolve!(:username, @username), password: resolve!(:password, @password) }.to_json
      response = Faraday.post(@login_url, body, "Content-Type" => "application/json")
      JSON.parse(response.body).fetch("token")
    end
  end

  authenticate_with SessionToken, login_url: "https://api.widgets.example/login"   # expects WidgetApi.username and .password
end

WidgetApi.configure do |config|
  config.username = ENV["WIDGET_API_USER"]
  config.password = ENV["WIDGET_API_PASSWORD"]
end
```

Things to notice:

- The login call uses a plain Faraday connection, not the module's client, so it does not pass through the module's own authenticator (which would recurse), error mapping or rate limiter. For a login endpoint that is what you want; map its failures yourself if the raw response is not enough.
- The credentials are module settings named in `DEFAULTS`, like every built-in, so `authenticate_with SessionToken` declares `WidgetApi.username` and `WidgetApi.password` and the initializer fills them. A caller can still pass `username: -> { ... }` to read from elsewhere. The strategy's other options are whatever its constructor declares.
- `refresh?` is called with the `MyApi::AuthenticationError` the API produced, so a scheme can inspect `error.http_status`, `error.json_body` or `error.header(...)` before deciding to renew.

## Testing a custom scheme

Drive the authenticator directly with a `Request` for `apply`, and the client with WebMock for the renew-and-retry path:

```ruby
authenticator = WidgetApi::Authenticator.new
request = Resteze::Authenticator::Request.new(http_method: :get, path: "/widgets/1",
                                              headers: {}, params: {}, query: {})

stub_request(:post, "https://api.widgets.example/login").to_return(body: '{"token":"t1"}')
authenticator.apply(request)
assert_equal "t1", request.headers["X-Session-Token"]

# Renewal: a 401 with the stale token, then success with the fresh one
stub_request(:post, "https://api.widgets.example/login").to_return(body: '{"token":"t2"}')
stub_request(:get, "https://api.widgets.example/widgets/1")
  .with(headers: { "X-Session-Token" => "t1" }).to_return(status: 401)
stub_request(:get, "https://api.widgets.example/widgets/1")
  .with(headers: { "X-Session-Token" => "t2" }).to_return(body: '{"id":1}')

WidgetApi.authenticator = authenticator
assert_equal 1, WidgetApi::Widget.retrieve(1).id
```

Assign a fresh authenticator per test so cached tokens in `state` do not leak between them.

## What does not belong in a strategy

- **Headers that are not a credential.** A version pin or a user agent belongs in `Client#request_headers`.
- **Deciding whether to retry a 429.** That is the [[Rate Limits|rate limiter]].
- **Per-request choices of credential.** A strategy sees the request, so it *can* branch on `request.path`, but a client that needs different credentials per endpoint is usually two modules.
