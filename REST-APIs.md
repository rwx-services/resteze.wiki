# REST APIs

> **`Destroy` needs v1.1.0.** `include Destroy`, `widget.destroy` and `Widget.destroy(id)` on this page are not in 1.0.0. They are merged to `main` for release in 1.1.0, which is not yet released (PR #36, open on 2026-11-17, sets the version). Everything else here works in 1.0.0.

This page builds a client for an API that follows REST conventions: one path per collection, the id in the path for a single record, GET to read, POST to create, PUT to update, DELETE to remove, JSON both ways.

```
GET    /widgets          Widget.list
GET    /widgets/42       Widget.retrieve(42)
POST   /widgets          widget.save      (no id yet)
PUT    /widgets/42       widget.save      (has an id)
DELETE /widgets/42       widget.destroy
```

Four methods cover all five requests. There is no `create` or `update` method to call; `save` sends POST or PUT depending on whether the record already has an id. Nothing on this page declares a route. Resteze derives every path from the class name.

## 1. The module

```ruby
require "resteze"

module WidgetApi
  include Resteze

  configure do |config|
    config.api_base     = "https://api.widgets.example/"
    config.api_key      = ENV.fetch("WIDGET_API_KEY")
    config.open_timeout = 5
    config.read_timeout = 15
    config.logger       = Logger.new($stdout)
  end
end
```

`include Resteze` is what creates `WidgetApi::Client`, `WidgetApi::ApiResource` and the rest (see [[Home]] for the full list). `configure` yields the module itself, so the settings are plain class-level accessors on `WidgetApi`.

Resteze ships five settings: `api_base`, `open_timeout`, `read_timeout`, `logger` and `proxy`. `api_key` above is declared by the authentication line in the next section, which expects it. Anything else your API needs you add with `attr_accessor` on the module and it works the same way.

## 2. Authentication

Name the scheme and hand it the credential in the module's `Authenticator`:

```ruby
module WidgetApi
  authenticate_with :bearer
end
```

Every request from every resource in `WidgetApi` now carries `Authorization: Bearer …`. `:api_key` (header or query parameter), `:basic` and `:mtls` are the other built-ins, schemes combine, and a scheme Resteze does not ship is a small subclass; [[Authentication]] covers all of it. The credential is a callable so it is read on each request, which is what lets a rotated key take effect without a restart.

## 3. A resource

```ruby
module WidgetApi
  class Widget < ApiResource
    include List
    include Save
    include Destroy

    property :id
    property :name
    property :status
    property :created_at, transform_with: ->(value) { Time.parse(value) }
  end
end
```

- `property` declares a typed attribute. Keys in a response that are *not* declared are kept in a property bag rather than raising, so a new field on the API side never breaks an old client.
- `include List` adds the class method `.list`.
- `include Save` adds the instance method `#save`.
- `include Destroy` adds the instance method `#destroy` and the class method `.destroy(id)`.

All three are opt-in. A read-only resource includes none of them and still gets `retrieve` and `refresh`.

The resource path comes from the class name: `Widget` becomes `/widgets`. Override `self.resource_slug` on the class if the API disagrees, or `self.default_resource_slug(klass)` on the module to change the rule for every resource.

## 4. Reading

```ruby
widget = WidgetApi::Widget.retrieve(42)   # GET /widgets/42
widget.name                               # => "Flux capacitor"
widget.created_at                         # => 1985-10-26 01:21:00 UTC (a Time)

widget.refresh                            # GET /widgets/42 again, updates in place
```

```ruby
widgets = WidgetApi::Widget.list                      # GET /widgets
widgets = WidgetApi::Widget.list(params: { page: 2 }) # GET /widgets?page=2

widgets.each { |w| puts w.name }   # a ListObject is an Array of Widget
widgets.metadata                   # => { page: 2, total: 117 }  everything that was not the list itself
```

By default a list response is expected to carry its items under a `data` key. Change that per resource with `self.list_key`, or for the whole API with `self.default_list_key(klass)` on the module.

If the API wraps single records in an envelope such as `{ "widget": { ... } }`, declare `self.object_key` on the resource (or `default_object_key` on the module) and Resteze unwraps it.

## 5. Writing

`save` picks the verb from whether the record has an id:

```ruby
widget = WidgetApi::Widget.new(values: { name: "Sprocket" })
widget.save                       # POST /widgets  with {"name":"Sprocket"}
widget.id                         # => 43, merged back from the response

widget.name = "Large sprocket"
widget.save                       # PUT /widgets/43
```

The body is `as_save_json`, which defaults to the object's `as_json`. Override it on the resource when the API wants a subset of fields or a different shape.

## 6. Deleting

```ruby
widget.destroy                    # DELETE /widgets/43
WidgetApi::Widget.destroy(43)     # same request, without retrieving first
```

`destroy` returns a `WidgetApi::Result` built from the response body. For the usual `204 No Content` that is an empty `Result`; the status is still at `result.http_response.http_status`. If the API answers with a body, say `{ "deleted": true }`, it reads as `result.deleted`. Override `process_destroy_response(response)` on the resource to return something else, such as `true` or the record itself.

A blank id raises `WidgetApi::InvalidRequestError` before any request is sent.

## 7. Errors

Any 4xx or 5xx response, and any connection failure, raises an error namespaced in your module. A rescue clause in your code never catches a failure from some other API client in the same process.

| What happened | Error |
|---|---|
| 400 | `WidgetApi::InvalidRequestError` |
| 401, 403 | `WidgetApi::AuthenticationError` |
| 404 | `WidgetApi::ResourceNotFound` |
| 409 | `WidgetApi::ConflictError` |
| 422 | `WidgetApi::UnprocessableEntityError` |
| 429 | `WidgetApi::RateLimitError`, with `retry_after` |
| Other 4xx, any 5xx | `WidgetApi::ApiError` |
| Connection refused, timeout, SSL | `WidgetApi::ApiConnectionError` |

All of them descend from `WidgetApi::Error`, so that one rescue is the catch-all. Every error carries `http_status`, `http_headers`, `http_body`, a parsed `json_body`, and the Faraday error as `cause`; Faraday's reader names (`response_status`, `response_body`, `response_headers`) work too.

`WidgetApi::InvalidRequestError` is also raised client-side before any request is made, for example `retrieve` or `destroy` with a blank id; its `http_status` is then `nil`.

```ruby
begin
  WidgetApi::Widget.retrieve(999)
rescue WidgetApi::ResourceNotFound
  # 404 from this API specifically
rescue WidgetApi::RateLimitError => e
  sleep(e.retry_after || 1)
  retry
rescue WidgetApi::Error => e
  e.http_status       # => 503
  e.json_body         # => { error: "upstream unavailable" }
end
```

That is enough for a REST API that fails by status. APIs that report failures inside a 2xx body, rate-limit headers, and instrumentation are covered in [[Responses and Errors]].

## 8. Anything else

A resource is an ordinary class. For an endpoint that does not fit the pattern, `request` is right there:

```ruby
module WidgetApi
  class Widget < ApiResource
    def archive
      request(:post, "#{resource_path}/archive")
    end
  end
end
```

That works, and for a one-off it is fine. When an API has many such endpoints, or when its *standard* operations do not look like the table at the top of this page, read [[Non-REST APIs]]. Everything above keeps working unchanged; the `action` DSL described there lets you declare those endpoints instead of coding each one.

## What a complete client looks like

```ruby
require "resteze"

module WidgetApi
  include Resteze

  configure do |config|
    config.api_base = "https://api.widgets.example/"
    config.api_key  = ENV.fetch("WIDGET_API_KEY")
    config.logger   = Logger.new(nil)
  end

  authenticate_with :bearer

  class Widget < ApiResource
    include List
    include Save
    include Destroy

    property :id
    property :name
    property :status
  end

  class Order < ApiResource
    include List

    property :id
    property :widget_id
    property :quantity
  end
end
```

That is the whole client. Two resources, every operation on each declared by a mixin, no HTTP code.
