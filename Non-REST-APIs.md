# Non-REST APIs

The [[REST APIs]] page showed `retrieve`, `list`, `save` and `destroy` producing `GET /widgets/42`, `GET /widgets`, `POST /widgets` and `DELETE /widgets/42` with nothing declared. This page explains the layer that decided those routes, the `action` DSL, and how to use it when an API does not look like that.

Available from Resteze 0.5.0. A resource that declares nothing behaves exactly as it did in 0.4.0.

## The problem it solves

Plenty of APIs call themselves REST and are really verb-addressed. Here is a typical one:

```
GET  /campaigns/list
GET  /campaigns/details?campaign_id=abc
POST /campaigns/duplicate         { "campaign_id": "abc", ... }
POST /users/track                 { "events": [...] }
POST /users/export/ids
```

Same resources, same operations, but the id travels as a parameter and the operation is named in the path. Before 0.5.0 each of those meant overriding a path method or writing a `request` call by hand. With the DSL they are one line each, and the client still reads like a Resteze client: `CampaignApi::Campaign.retrieve("abc")`, `CampaignApi::Campaign.list`, `CampaignApi::User.track(events: [...])`.

## Every operation is an action

An **action** is a named route on a resource: an HTTP method, a scope (collection or member), a path segment, where the id goes, and what the call returns. Five actions are built in and pre-registered with REST defaults on every `ApiResource`:

| Action | Method | Scope | Route | Used by |
|---|---|---|---|---|
| `retrieve` | GET | member | `/widgets/:id` | `Widget.retrieve(id)`, `widget.refresh` |
| `list` | GET | collection | `/widgets` | `Widget.list` |
| `create` | POST | collection | `/widgets` | `widget.save` when the record has no id |
| `update` | PUT | member | `/widgets/:id` | `widget.save` when the record has an id |
| `destroy` | DELETE | member | `/widgets/:id` | `widget.destroy`, `Widget.destroy(id)` |

Note the split between an action and the method that uses it. `create` and `update` are routes, not methods; `save` is the method, and it picks one of the two routes by whether the record is persisted. `retrieve`, `list`, `save` and `destroy` look up their action and use its route. That is all the REST APIs page was doing. These five names are **reserved**: declaring one changes its route but never generates a new method, so the existing `retrieve`, `list`, `save` and `destroy` keep their bodies and their behavior and only pick up the new path.

`list`, `save` and `destroy` are also opt-in through the `List`, `Save` and `Destroy` mixins. The action is always registered; the mixin is what adds the method. Declaring `action :destroy` on a resource without `include Destroy` sets the route and nothing else.

## Adding an action

```ruby
module CampaignApi
  include Resteze

  class User < ApiResource
    property :external_id

    action :track,      method: :post
    action :identify,   method: :post
    action :export_ids, method: :post, path: "export/ids"
  end
end

CampaignApi::User.track(events: [{ external_id: "u1", name: "rented_movie" }])
# POST /users/track  with a JSON body

CampaignApi::User.export_ids(external_ids: ["u1"])
# POST /users/export/ids
```

Each declaration generates a method with the action's name. Params are keyword arguments and are sent the way the client always sends them: GET, HEAD and DELETE put them in the query string, everything else sends a JSON body.

### Options

| Option | Values | Default | Meaning |
|---|---|---|---|
| `method:` | HTTP verb symbol | required for custom actions | HTTP method |
| `on:` | `:collection`, `:member` | `:collection` | Whether the action addresses the collection or one record |
| `path:` | string or `nil` | the action name | Segment after the slug (and after the id for `id: :path`). May contain `/`. `nil` means no segment |
| `id:` | `:path`, `:param` | `:path` | Member actions only. Id in the path, or sent as a param |
| `id_param:` | symbol | singular slug + `_id` | Member actions with `id: :param`. The param key carrying the id |
| `returns:` | `nil`, `:self`, `:list`, an `Object` subclass | `nil` | What the generated method returns |
| `as:` | symbol | the action name | Ruby method name to generate, for collisions |

Mistakes fail when the class loads, not when the method is first called: an unknown option, `id:` on a collection action, `returns: :list` on a class without `List`, or an action whose method name already exists on the class.

```ruby
action :send, method: :post               # ArgumentError: Object#send exists; pass as:
action :send, method: :post, as: :deliver # CampaignApi::Message.deliver(...)
```

## Collection and member actions

A collection action generates a class method. A member action generates an instance method *and* a class method that takes the id first, mirroring `retrieve(id)`:

```ruby
class Campaign < ApiResource
  property :id
  property :name

  action :data_series, method: :get                  # collection
  action :duplicate,   method: :post, on: :member    # member
end

CampaignApi::Campaign.data_series(length: 7)         # GET  /campaigns/data_series?length=7
campaign.duplicate(name: "copy")               # POST /campaigns/abc/duplicate
CampaignApi::Campaign.duplicate("abc", name: "copy") # same request
```

`id:` controls where the id goes:

| `id:` | Request |
|---|---|
| `:path` (default) | `POST /campaigns/abc/duplicate` |
| `:param` | `POST /campaigns/duplicate` with `campaign_id: "abc"` merged into the body |

A param you pass with the same key as `id_param` wins over the merged id. Calling a member action on a record with a blank id raises `CampaignApi::InvalidRequestError` before any request is made.

## Re-routing the built-ins

This is the part that makes a verb-addressed API feel like a REST one. Redeclare a reserved name with just the options that differ:

```ruby
class ContentBlock < ApiResource
  include List
  include Save
  include Destroy

  property :id

  action :retrieve, path: "info",   id: :param   # GET  /content_blocks/info?content_block_id=…
  action :list,     path: "list"                 # GET  /content_blocks/list
  action :create,   path: "create"               # POST /content_blocks/create
  action :update,   path: "update", method: :post, id: :param
  action :destroy,  path: "delete", method: :post, id: :param
end

CampaignApi::ContentBlock.retrieve("cb1")   # GET  /content_blocks/info?content_block_id=cb1
CampaignApi::ContentBlock.list              # GET  /content_blocks/list
block.save                            # POST /content_blocks/update with content_block_id in the body
block.destroy                         # POST /content_blocks/delete with content_block_id in the body
```

No new methods. `retrieve`, `list`, `save` and `destroy` are the same methods from the REST APIs page with a different route underneath.

Why `destroy` is a built-in rather than something you declare yourself: a custom `action :destroy, method: :delete, on: :member` would route to `/widgets/42/destroy` unless you remembered `path: nil`, and the name `delete` is rejected at load time because every resource already has `Hash#delete`. The built-in sidesteps both.

## API-wide defaults

When the whole API follows one convention, say it once on the module:

```ruby
module CampaignApi
  include Resteze

  action_defaults id: :param          # every member action carries the id as a param

  action :retrieve, path: "details"
  action :list,     path: "list"
  action :create,   path: "create"
  action :update,   path: "update", method: :post
end

class Campaign < ApiResource
  include List
  property :id
end

CampaignApi::Campaign.retrieve("abc")   # GET /campaigns/details?campaign_id=abc
CampaignApi::Campaign.list              # GET /campaigns/list

class ContentBlock < ApiResource
  action :retrieve, path: "info"  # the one outlier
end
```

`action_defaults` accepts `method:`, `id:` and `id_param:`. A module-level declaration of a *custom* name only supplies defaults; it does not generate a method on any resource. A resource that wants the action declares it, with or without further options:

```ruby
module CampaignApi
  action :export, method: :post
end

class User < ApiResource
  action :export        # POST /users/export, method supplied by the module
end
```

Routing options are resolved when an action is *used*, not when it is declared, so a module-level call in a Rails initializer still applies to resource classes that loaded earlier. The two options that shape the generated method, `on:` and `as:`, are read at declaration time and so must be known when the resource declares the action.

## Lookup order

An action's options are merged lowest priority first:

1. The REST built-in defaults, for the five reserved names.
2. The module's `action_defaults`.
3. The module's `action` declaration for that name.
4. Each ancestor resource class's declaration, farthest first.
5. The resource's own declaration.

Subclasses inherit every action of their parent and can override single options. The slug is still derived per class, so `SpecialCampaign < Campaign` routes under `/special_campaigns` unless it overrides `resource_slug`.

## What a call returns

| `returns:` | Result |
|---|---|
| omitted | `CampaignApi::Result`, a dot-accessible Mash of the response body |
| `:self` | one resource built from a Hash body, or an Array of resources from an Array body |
| `:list` | a `CampaignApi::ListObject` using the resource's `list_key` |
| an `Object` subclass | as `:self`, with that class |

The default exists because most verb endpoints return ad hoc status payloads that are not resources. `Result` never raises on body shape: a 204, an empty body, or a non-JSON body all yield an empty `Result`, and the full response is always at `result.http_response`.

```ruby
result = CampaignApi::User.track(events: [...])
result.message                    # => "success"
result.events_processed           # => 2
result.http_response.http_status  # => 201
result.http_response.rate_limit   # => CampaignApi.rate_limiter's view of the quota, see [[Rate Limits]]

class TrackResult < Object
  property :message
  property :events_processed
end

class User < ApiResource
  action :track, method: :post, returns: TrackResult   # typed instead
end
```

`:self` on a member action builds a **new** instance and leaves the receiver alone. Mutating the receiver remains the job of `refresh` and `save`.

## Hooks

Generated methods pass params and headers through two class methods you can override, mirroring `list_params` and `list_headers`:

```ruby
class User < ApiResource
  action :track, method: :post

  def self.action_params(name, params)
    params.merge(app_group_id: CampaignApi.app_group_id)
  end

  def self.action_headers(name, params)
    { "X-Request-Source" => "my-app" }
  end
end
```

The built-ins expose their routed paths as overridable methods too: `retrieve_resource_path`, `save_resource_path` and `destroy_resource_path` on the instance, `list_resource_path(params)` on the class. `destroy` also has `destroy_params` and `destroy_headers`, the latter falling back to `retrieve_headers` when you define one. The instance method `resource_path` is unchanged and still means "this record's REST path", so hand-rolled requests built on it keep working even when `retrieve` has been re-routed.

## Introspection and testing

```ruby
CampaignApi::Campaign.actions                               # => { retrieve: #<Resteze::Action>, list: ..., ... }
CampaignApi::Campaign.actions.fetch(:retrieve).path_for("abc") # => "/campaigns/details"
CampaignApi::Campaign.actions.fetch(:duplicate).to_h
```

The Minitest and RSpec testing helpers gain `has_action`, which asserts an action is declared and checks any options you pass. `path:` is compared against the fully routed path, using the id `"ID"` for member actions:

```ruby
describe CampaignApi::Campaign do
  include Resteze::Testing::Minitest::Object
  subject { CampaignApi::Campaign }

  it "routes its actions" do
    has_action :data_series, method: :get, on: :collection, path: "/campaigns/data_series"
    has_action :duplicate,   method: :post, on: :member, id: :param, path: "/campaigns/duplicate"
    has_action :retrieve,    path: "/campaigns/details"
  end
end
```

## The escape hatch is still there

Anything the DSL does not express is one `request` call away, exactly as on the [[REST APIs]] page:

```ruby
class User < ApiResource
  def update_with_version(version, attributes)
    request(:patch, resource_path, params: attributes, headers: { "If-Match" => version })
  end
end
```

## A complete verb-addressed client

```ruby
require "resteze"

module CampaignApi
  include Resteze

  class << self
    attr_accessor :api_key
  end

  configure do |config|
    config.api_base = "https://api.campaigns.example/"
    config.api_key  = ENV.fetch("CAMPAIGN_API_KEY")
  end

  class Client
    def request_headers
      super.merge("Authorization" => "Bearer #{CampaignApi.api_key}")
    end
  end

  # This API reports some failures inside a 2xx body; see Responses and Errors
  class Response
    SUCCESS = %w[success queued].freeze

    def self.body_error(response)
      data = response.data
      return unless data.is_a?(Hash)
      return if SUCCESS.include?(data[:message]) && data[:errors].blank?

      ApiError.from_response(response, data[:message] || "errors in response body")
    end
  end

  # It counts in fixed windows and reports them in X-RateLimit-* headers; see Rate Limits
  class RateLimiter
    strategy :fixed_window, window: 3600, headers: true

    def retry?(_error, attempt)
      attempt <= 3
    end
  end

  action_defaults id: :param
  action :retrieve, path: "details"
  action :list,     path: "list"
  action :create,   path: "create"
  action :update,   path: "update", method: :post
  action :destroy,  path: "delete", method: :post

  class Campaign < ApiResource
    include List
    include Save
    include Destroy

    property :id
    property :name

    action :data_series, method: :get
    action :duplicate,   method: :post, on: :member, returns: :self
  end

  class User < ApiResource
    property :external_id

    action :track,      method: :post
    action :identify,   method: :post
    action :export_ids, method: :post, path: "export/ids"
  end
end

CampaignApi::Campaign.retrieve("abc")             # GET  /campaigns/details?campaign_id=abc
CampaignApi::Campaign.list                        # GET  /campaigns/list
CampaignApi::Campaign.data_series(length: 7)      # GET  /campaigns/data_series?length=7
CampaignApi::Campaign.duplicate("abc", name: "x") # POST /campaigns/duplicate  { campaign_id: "abc", name: "x" }
CampaignApi::Campaign.destroy("abc")              # POST /campaigns/delete     { campaign_id: "abc" }
CampaignApi::User.track(events: [...])            # POST /users/track
```

Six module-level lines turn a verb-addressed API into something that reads exactly like the REST client; a `Response` override teaches it this API's habit of reporting failures inside a 2xx, and a `RateLimiter` tells it how the API counts and when to retry. Everything the [[REST APIs]] page says about properties, lists, saving, deleting and errors applies unchanged; [[Responses and Errors]] covers the error hierarchy, `body_error` and instrumentation, and [[Rate Limits]] the limiter.
