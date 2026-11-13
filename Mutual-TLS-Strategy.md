# Mutual TLS Strategy

The client proves who it is with a certificate when the TLS connection is made, rather than with anything in the request. The API issued, or signed, that certificate; the server checks it during the handshake and refuses the connection otherwise. Common for financial, healthcare and partner APIs.

```ruby
module WidgetApi
  include Resteze

  authenticate_with :mtls, cert: Rails.root.join("config/certs/widget-client.pem"),
                           key:  Rails.root.join("config/certs/widget-client-key.pem")
end
```

Nothing is added to requests. The strategy's work happens once, when `Client.default_connection` builds the per-thread Faraday connection.

## Where paths are resolved

A path is handed to `File.read` as given, so a relative path resolves against the process's current working directory at the moment the connection is first built, which is the first request on each thread, not when `authenticate_with` runs. Under a Rails server started from the app root that is the app root; under a daemon, a cron job or a console started elsewhere it is wherever that process began, and the failure is an `ENOENT` on the first request rather than at boot. Use an absolute path: `Rails.root.join(...)` in a Rails app (a `Pathname` is accepted directly), or `File.expand_path("../certs/client.pem", __dir__)` to anchor to the declaring file outside Rails. Or avoid paths altogether and supply PEM text from the environment, as the next section shows.

## Options

| Option | Default | Meaning |
|---|---|---|
| `cert:` | `:client_cert` | The client certificate: a Symbol naming a module setting, a callable, or a literal, each giving a PEM string or a path to a PEM file |
| `key:` | `:client_key` | The private key, in the same forms |
| `passphrase:` | `:client_key_passphrase` | Decrypts an encrypted private key; `nil` (the usual case) means the key is not encrypted |
| `ca_file:` | `:ca_file` | Path to a CA bundle that verifies the *server*, when the system store does not know its issuer; `nil` means the system store |
| `verify:` | `true` | Whether to verify the server's certificate at all. `false` is for development against a self-signed endpoint and nothing else, and a warning is logged every time a connection is built with it |

PEM versus path is detected by content: a value containing `-----BEGIN` is used as PEM, anything else is read as a file path. Paths should be absolute; see below.

`client_key_passphrase` and `ca_file` are optional settings: `authenticate_with :mtls` declares them on the module like the other two, but `WidgetApi.authenticator.missing_settings` reports only `client_cert` and `client_key`, so a boot-time check passes for an unencrypted key against a server the system store already trusts.

## Where the credential comes from

Paths are the usual form, with the files deployed alongside the application. When the certificate and key are injected through the environment instead, the settings-and-callable pattern applies as with any other scheme:

```ruby
module WidgetApi
  authenticate_with :mtls
end

WidgetApi.configure do |config|
  config.client_cert = ENV["WIDGET_CLIENT_CERT"]            # PEM text
  config.client_key  = ENV["WIDGET_CLIENT_KEY"]
  config.client_key_passphrase = ENV["WIDGET_CLIENT_KEY_PASSPHRASE"]
end
```

A `cert:` or `key:` that resolves to `nil` raises an `ArgumentError` naming the option when the connection is built.

## Combining with another scheme

Mutual TLS identifies the client; many APIs still want a per-request credential on top. Add the second strategy and both apply:

```ruby
authenticate_with :mtls,    cert: Rails.root.join("config/certs/client.pem"), key: Rails.root.join("config/certs/client-key.pem")
authenticate_with :api_key
```

## If you override `default_connection`

The certificate reaches Faraday through the authenticator's `connection_options`, which the stock `Client.default_connection` passes in. A client that builds its own connection, to add middleware say, must do the same:

```ruby
class Client
  def self.default_connection
    Thread.current["#{client_name}_default_connection"] ||= Faraday.new(connection_options) do |conn|
      conn.use Faraday::Request::UrlEncoded
      conn.use Middleware::RaiseError
      conn.adapter Faraday.default_adapter
    end
  end
end
```

Leave `connection_options` out and the connection is built without the certificate, and the handshake fails.

## Testing a client that uses it

WebMock does not perform TLS, so the handshake cannot be exercised in a unit test. What can be tested is that the connection was built with the right material:

```ruby
ssl = WidgetApi::Client.default_connection.ssl
assert_equal expected_cert.to_pem, ssl.client_cert.to_pem
assert_equal expected_key.to_pem,  ssl.client_key.to_pem
```

The gem's own tests generate a self-signed certificate with OpenSSL at test time for exactly this; copy that approach rather than committing test certificates. Reset `Thread.current["#{WidgetApi::Client.client_name}_default_connection"]` to `nil` between tests that change the strategy, since the connection is memoised per thread.

See [[Authentication]] for the authenticator these strategies plug into, and [[Custom Authentication Strategies]] for writing one.
