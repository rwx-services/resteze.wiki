# Resteze

Resteze is a small framework for building Ruby client libraries for HTTP APIs. You describe an API as a module and a set of resource classes; Resteze supplies the HTTP client, the request and response plumbing, a typed object layer, a namespaced error hierarchy, and a routing layer that maps each operation on a resource to an HTTP method and path.

The design goal is that a client for a well-behaved REST API is almost entirely declarations, and a client for an API that is *not* well-behaved is still mostly declarations, with the odd endpoints described rather than hand-coded.

## How to read this wiki

1. **[[REST APIs]]** builds a complete client for an API that follows REST conventions: configuration, resources, `retrieve`, `list`, `save`, `destroy`, and errors. Everything on that page works with no routing declarations at all.
2. **[[Non-REST APIs]]** covers everything else: APIs that address endpoints by verb (`/campaigns/list`, `/campaigns/details?campaign_id=…`, `/users/track`) instead of by id, and APIs with operations beyond the standard five. It introduces the `action` DSL, which describes those endpoints instead of hand-coding them.
3. **[[Nested Resources]]** covers resources that live under a parent (`/catalogs/:catalog_name/items`): declaring the path once with `path_template`, and walking from a nested record back up to its parents.
4. **[[Responses and Errors]]** is the cross-cutting page: what a `Response` is, the namespaced error hierarchy and what each error carries, how to describe an API that reports failures inside a 2xx body (some do), and the instrumentation event. It ends with a checklist of questions to answer about an API before writing its client.
5. **[[Authentication]]** covers the `Authenticator`: credentials as module settings filled by an initializer, combining schemes, and what happens on a 401. Each built-in scheme has its own page ([[API Key Strategy]], [[HTTP Basic Strategy]], [[Bearer Token Strategy]], [[Mutual TLS Strategy]]) and [[Custom Authentication Strategies]] shows how to write one as a subclass of the same base class the built-ins use.
6. **[[Rate Limits]]** covers the `RateLimiter` through which a client describes its API's rate-limit mechanics, which Resteze itself makes no assumptions about: retrying after a 429, waiting without blocking a thread, and thread safety. Each built-in strategy has its own page ([[Fixed Window Strategy]], [[Sliding Window Strategy]], [[Token Bucket Strategy]], [[Leaky Bucket Strategy]]) and [[Custom Rate Limit Strategies]] shows how to write one.

If you only ever talk to REST-shaped APIs you can stop after the first page. The second page changes nothing about how the first page works; it explains the mechanism underneath it and how to bend it. Read the third when you need to decide what callers of your client should rescue, or when the API's failure or rate-limit conventions are its own.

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
| `MyApi::Error` and subclasses | The error hierarchy, namespaced so rescues never cross APIs. `rescue MyApi::Error` is the catch-all |
| `MyApi::Authenticator` | Describes how the API authenticates; `MyApi.authenticator` is the thread-shared instance the client consults |
| `MyApi::RateLimiter` | Describes the API's rate limiting; `MyApi.rate_limiter` is the thread-shared instance the client consults |

Every one of those is a real subclass that lives in your module, so you can reopen it, subclass it, or override a method on it without affecting any other Resteze-based client loaded in the same process. Two gems built on Resteze never share a client, a config, or an error class.

## Versions

| Version | Notes |
|---|---|
| 1.1.0 | Adds `path_template` for nested resources, and the `parent:` reference (see [[Nested Resources]]). Adds the `Destroy` mixin (see [[REST APIs]]); it was written for 1.0.0 but was not in that release. Ids and other path segments are now percent-encoded, so a space is sent as `%20` where it was `+`, and an id of `.` or `..` is refused. Not yet released: the features are merged to `main`, and PR #36, open on 2026-11-17, sets the version |
| 1.0.0 | Adds the `action` DSL (see [[Non-REST APIs]]). Completes the error hierarchy so every HTTP failure, including 404, 409 and 422, is a `MyApi::Error` and `rescue MyApi::Error` is the catch-all; adds `Response#success?`, `Response.body_error` (see [[Responses and Errors]]), `RateLimitError` and the per-module `RateLimiter` with four built-in strategies (see [[Rate Limits]]). Breaking for code that rescued `Faraday::` classes directly; switch to the `MyApi::` names |
| 0.4.0 | Instrumentation via ActiveSupport::Notifications |

The full changelog and the reference docs (`docs/API.md`, `docs/ACTIONS.md`, `docs/ADVANCED_USAGE.md`, `docs/TESTING.md`) live in the repository.
