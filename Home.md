# Resteze

Resteze is a small framework for building Ruby client libraries for HTTP APIs. You describe an API as a module and a set of resource classes; Resteze supplies the HTTP client, the request and response plumbing, a typed object layer, a namespaced error hierarchy, and a routing layer that maps each operation on a resource to an HTTP method and path.

The design goal is that a client for a well-behaved REST API is almost entirely declarations, and a client for an API that is *not* well-behaved is still mostly declarations, with the odd endpoints described rather than hand-coded.

## How to read this wiki

1. **[[REST APIs]]** builds a complete client for an API that follows REST conventions: configuration, resources, `retrieve`, `list`, `save`, `destroy`, and errors. Everything on that page works with no routing declarations at all.
2. **[[Non-REST APIs]]** covers everything else: APIs that address endpoints by verb (`/campaigns/list`, `/campaigns/details?campaign_id=…`, `/users/track`) instead of by id, and APIs with operations beyond the standard five. It introduces the `action` DSL, which describes those endpoints instead of hand-coding them.

If you only ever talk to REST-shaped APIs you can stop after the first page. The second page changes nothing about how the first page works; it explains the mechanism underneath it and how to bend it.

## The one idea to hold on to

When a module does `include Resteze`, Resteze creates a private copy of every framework class inside that module:

| Constant | What it is |
|---|---|
| `MyApi::Object` | Base class for API objects. A [Hashie::Trash](https://github.com/hashie/hashie#trash) with declared `property` keys |
| `MyApi::ApiResource` | An `Object` that knows its URL and can `retrieve` and `refresh` itself |
| `MyApi::Client` | The Faraday-backed HTTP client, one per thread |
| `MyApi::Response` | A parsed HTTP response |
| `MyApi::Result` | The loose, dot-accessible return value of a custom action |
| `MyApi::ListObject` | An array of resources plus the metadata that came with them |
| `MyApi::List`, `MyApi::Save`, `MyApi::Destroy` | Mixins that add `.list`, `#save` and `#destroy` to a resource |
| `MyApi::Error` and subclasses | The error hierarchy, namespaced so rescues never cross APIs |

Every one of those is a real subclass that lives in your module, so you can reopen it, subclass it, or override a method on it without affecting any other Resteze-based client loaded in the same process. Two gems built on Resteze never share a client, a config, or an error class.

## Versions

| Version | Notes |
|---|---|
| 0.5.0 | Adds the `action` DSL (see [[Non-REST APIs]]) and the `Destroy` mixin. No breaking changes for 0.4.0 clients |
| 0.4.0 | Instrumentation via ActiveSupport::Notifications |

The full changelog and the reference docs (`docs/API.md`, `docs/ACTIONS.md`, `docs/ADVANCED_USAGE.md`, `docs/TESTING.md`) live in the repository.
