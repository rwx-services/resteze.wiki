# Nested Resources

> **Introduced in v1.1.0.** `path_template`, `nested?` and the `parent:` reference are not available in earlier versions.
>
> v1.1.0 is not yet released. The feature is merged to `main`; the version number itself is set in PR #36, open on 2026-11-17.

Some resources only exist under a parent. The parent's id is part of every path:

```
GET  /catalogs/shoes/items              Item.list(catalog_name: "shoes")
GET  /catalogs/shoes/items/sku1         Item.retrieve("sku1", catalog_name: "shoes")
POST /catalogs/shoes/items              item.save      (no id yet)
PUT  /catalogs/shoes/items/sku1         item.save      (has an id)
DELETE /catalogs/shoes/items/sku1       item.destroy   (with include Destroy)
POST /catalogs/shoes/items/sku1/archive item.archive
```

You declare that path once, with `path_template`. Nothing else is overridden. This page covers the declaration, how the parent's value travels, and how to walk from a nested record back up to its parents.

## 1. Declare the path

```ruby
module WidgetApi
  class Item < ApiResource
    include List
    include Save

    property :id
    property :price

    path_template "catalogs/:catalog_name/items"

    action :archive,     method: :post, on: :member
    action :bulk_update, method: :post
  end
end
```

The template is the resource's whole path, in place of the slug Resteze would derive from the class name. A segment written `:name` is a **path value**: a blank that every call fills in. The id still goes on the end.

A resource with a template knows it is nested, and you can ask it:

```ruby
WidgetApi::Item.nested?      # => true
WidgetApi::Item.path_tokens  # => [:catalog_name]
WidgetApi::Catalog.nested?   # => false
```

Records answer `nested?` as well.

A few rules, all checked when the class loads:

- A template needs at least one token. With none, set `resource_slug` instead.
- A token is a whole segment and is named like a method. `"catalogs/v:version/items"` is rejected.
- `id`, `params`, `values` and `parent` cannot be token names.
- A token cannot reuse the name of an existing method. Resources are Hashes, so `:key`, `:count` and `:default` are out; call it `:store_key`.

## 2. Call it

Path values are keywords. Request params stay under `params:`, so the two can never be confused:

```ruby
WidgetApi::Item.list(catalog_name: "shoes", params: { cursor: "abc" })
# GET /catalogs/shoes/items?cursor=abc

WidgetApi::Item.retrieve("sku1", catalog_name: "shoes")
# GET /catalogs/shoes/items/sku1

WidgetApi::Item.new(catalog_name: "shoes", values: { price: 10 }).save
# POST /catalogs/shoes/items            body: {"price":10}

WidgetApi::Item.destroy("sku1", catalog_name: "shoes")
# DELETE /catalogs/shoes/items/sku1     (with include Destroy)

WidgetApi::Item.bulk_update(catalog_name: "shoes", items: [...])
# POST /catalogs/shoes/items/bulk_update

WidgetApi::Item.archive("sku1", catalog_name: "shoes", reason: "old")
# POST /catalogs/shoes/items/sku1/archive   body: {"reason":"old"}
```

A path value is percent-encoded for the path, so `catalog_name: "red shoes"` is sent as `/catalogs/red%20shoes/items`. It never appears in the query string or the body. Leave one out and you get `WidgetApi::InvalidRequestError` with `param` set to its name, before any request is sent. The same goes for a value of `.` or `..`, which a URL would treat as a step out of the path, and for an id of `.` or `..`.

## 3. Records remember where they live

Every record keeps the path values it was built with, including each record in a list:

```ruby
item = WidgetApi::Item.list(catalog_name: "shoes").first

item.catalog_name   # => "shoes"
item.path_params    # => { catalog_name: "shoes" }
item.refresh        # GET  /catalogs/shoes/items/sku1
item.save           # PUT  /catalogs/shoes/items/sku1
item.archive        # POST /catalogs/shoes/items/sku1/archive
```

The values sit beside the properties, not in them, so they are not part of `as_json` or the save body.

On a record, every keyword of an action is a request param. That is how you send a param that happens to share a token's name:

```ruby
item.move(catalog_name: "boots")
# POST /catalogs/shoes/items/sku1/move      body: {"catalog_name":"boots"}
```

## 4. Reach children from the parent

Resteze has no associations. The parent side is an ordinary method that you write, and it is one line:

```ruby
module WidgetApi
  class Catalog < ApiResource
    property :name

    def items(params: {})
      Item.list(catalog_name: name, parent: self, params:)
    end

    def item(id)
      Item.retrieve(id, catalog_name: name, parent: self)
    end
  end
end
```

`catalog_name: name` fills the path. `parent: self` is the subject of the next section.

## 5. Walk back up to the parent

Pass `parent:` and Resteze hands that object to every record the call builds. Each record exposes it as `parent`:

```ruby
catalog = WidgetApi::Catalog.new(values: { name: "shoes" })
item    = catalog.items.first

item.parent                  # => catalog
item.parent.equal?(catalog)  # => true, the same object, not a copy
```

What `parent:` is, and is not:

- It is a plain reference. Resteze stores it and gives it back.
- It travels with the path values: every record in a list gets it, and it survives `refresh` and `save`.
- It is never fetched, never serialized, and never read for path values. Pass those too.
- It is accepted wherever path values are: `list`, `retrieve`, `new`, `destroy` and the class forms of actions.

Give it a better name with an alias:

```ruby
class Item < ApiResource
  path_template "catalogs/:catalog_name/items"
  alias catalog parent
end

item.catalog   # => catalog
```

### More than one level

Each level passes itself down, and the chain forms by itself:

```ruby
module WidgetApi
  class Item < ApiResource
    include List

    property :id
    path_template "catalogs/:catalog_name/items"
    alias catalog parent

    def variants(params: {})
      Variant.list(**path_params, item_id: id, parent: self, params:)
    end
  end

  class Variant < ApiResource
    include List

    property :id
    path_template "catalogs/:catalog_name/items/:item_id/variants"
    alias item parent

    def catalog = item&.catalog
  end
end
```

`**path_params` forwards the values the item already holds (`catalog_name`), so each level adds only its own id.

```ruby
variant = catalog.items.first.variants.first
# GET /catalogs/shoes/items
# GET /catalogs/shoes/items/sku1/variants

variant.path_params     # => { catalog_name: "shoes", item_id: "sku1" }
variant.item            # => the item it was listed from
variant.item.catalog    # => catalog
variant.parent.parent   # => catalog, without the aliases
variant.catalog         # => catalog
```

No request is made on the way up. Every object in the chain is the one you already had.

### When there is no parent object

A record built directly has path values but no parent:

```ruby
item = WidgetApi::Item.retrieve("sku1", catalog_name: "shoes")

item.catalog_name   # => "shoes"
item.parent         # => nil
```

The path values are always enough to get one. Build a handle from them, or fetch it if the API has an endpoint for that:

```ruby
class Item < ApiResource
  def catalog
    parent || Catalog.new(values: { name: catalog_name })
    # or: parent || Catalog.retrieve(catalog_name)
  end
end
```

The handle makes no request. It is enough to call `catalog.items` or any other method that only needs the name.

If the resource has a property that is itself called `parent`, the property keeps that reader and the reference is available as `path_parent`.

## 6. When the API echoes the parent's id

Some APIs include the parent's id in each record's body. Declare it as a property and it becomes the fallback for routing, so a record built from a bare payload can still find its path:

```ruby
class Field < ApiResource
  property :id
  property :catalog_name

  path_template "catalogs/:catalog_name/fields"
end

Field.new("f1", values: { catalog_name: "shoes" }).resource_path
# => "/catalogs/shoes/fields/f1"
```

A value passed as a keyword wins over the property.

## 7. Test the routes

`has_action` fills each token with its upcased name, the way it uses `"ID"` for the id:

```ruby
describe WidgetApi::Item do
  include Resteze::Testing::Minitest::Object

  subject { WidgetApi::Item }

  it "routes under its catalog" do
    has_action :retrieve, path: "/catalogs/CATALOG_NAME/items/ID"
    has_action :archive, method: :post, on: :member, path: "/catalogs/CATALOG_NAME/items/ID/archive"
  end
end
```

## Things to know

- **Equality ignores path values.** Two items with the same properties under different catalogs are `==`. Compare `path_params` as well if you put items from several parents in one `Set` or call `uniq` on them.
- **One shape per resource.** A resource is either nested or not. If an API lists items under a catalog but retrieves them from a top-level path, re-route that one action with the `action` DSL (see [[Non-REST APIs]]).
- **The reference is in the repo.** [docs/NESTED_RESOURCES.md](https://github.com/rwx-services/resteze/blob/main/docs/NESTED_RESOURCES.md) lists every rule in one place.
