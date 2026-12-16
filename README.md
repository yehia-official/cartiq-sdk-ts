<div align="center">

# `@cartiq/sdk`

### A typed TypeScript client for the CartIQ market API.

**Turn commerce-market endpoints into one predictable developer interface — with generated types, structured errors, request controls, and contract-aware retries.**

[![npm version](https://img.shields.io/npm/v/@cartiq/sdk?logo=npm)](https://www.npmjs.com/package/@cartiq/sdk)
[![CI](https://github.com/yehia-official/cartiq-sdk-ts/actions/workflows/ci.yml/badge.svg)](https://github.com/yehia-official/cartiq-sdk-ts/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-typed-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Zero runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-0-success)](package.json)

[Install](#-install) · [Quick start](#-quick-start) · [API surface](#-api-surface) · [Reliability](#-retries-errors-and-observability)

</div>

---

## 
<p align="center">
  <img src="assets/readme-hero.svg" alt="CartIQ SDK request lifecycle" width="100%" />
</p>

The integration problem

A market API is useful only when application code can consume it consistently. Hand-written HTTP calls quickly turn into repeated query serialization, status handling, retry rules, and hand-maintained types.

`@cartiq/sdk` provides a typed client for the CartIQ market API. It keeps the transport layer small while exposing explicit methods for search, product resolution, offers, price history, and market intelligence.

The design goals are simple:

- **Contract-first types:** request and response types are generated from the vendored OpenAPI contract.
- **Predictable failures:** API refusals become `CartIQError` instances with stable codes and retry hints.
- **Safe request control:** per-attempt timeouts, abort signals, bounded retries, and request IDs.
- **Portable transport:** uses the Fetch API and has zero runtime dependencies.
- **Market-aware calls:** one client is scoped to a market, with an explicit way to create another scope.

## Request lifecycle

```mermaid
flowchart LR
    A["Your application"] --> B["CartIQ client"]
    B --> C["Typed tool method<br/>or request()"]
    C --> D["Query serialization<br/>+ auth + timeout"]
    D --> E["CartIQ Market API<br/>HTTPS GET"]
    E --> F{"Response"}
    F -->|Success| G["Typed result"]
    F -->|Refusal| H["CartIQError"]
    H --> I{"Retry hint"}
    I -->|backoff / after_header| D
    I -->|never / after_publication| J["Return actionable error"]
```

Every tool call is a read-only `GET` request to:

```text
https://serve.cartiq.net/markets/{market}/v1/{tool}
```

## ⚡ Install

```bash
npm install @cartiq/sdk
```

Create an API key from [CartIQ](https://www.cartiq.net), then configure it in your server environment:

```bash
export CARTIQ_API_KEY="your-api-key"
```

Keep API keys on a trusted server. Do not embed a private key in browser-delivered code.

## Quick start

```ts
import { CartIQ } from "@cartiq/sdk";

const cartiq = new CartIQ(); // reads CARTIQ_API_KEY; defaults to market "sg"

const { hits, facet_coverage, exhaustive } = await cartiq.search({
  q: "usb-c charger 65w",
  facets: ["connector=usb-c"],
  in_stock: true,
  limit: 5,
});

for (const hit of hits) {
  console.log(hit.sku_id, hit.title, hit.price_minor);
}
```

Each operation has a metered unit cost documented by the API contract (`x-price` in `spec/openapi.json`). `describe()` is free, and API refusals are not billed. Check the contract and your account plan before designing high-volume workflows.

Need to inspect the market contract before building filters? Start with the free `describe()` call:

```ts
const capabilities = await cartiq.describe();
```

It reports which facets are enforced or treated as soft filters, the filterable/sortable columns, and the tools currently served by that market.

## 🧭 API surface

The SDK maps the market tools to named TypeScript methods.

| Capability | SDK methods |
| --- | --- |
| **Discover products** | `search()`, `browse()`, `resolve()`, `lookup()`, `describe()` |
| **Inspect products and offers** | `product()`, `offers()`, `priceHistory()` |
| **Compare the market** | `compare()`, `marketMap()`, `gaps()`, `trend()`, `whitespace()` |
| **Evaluate a product or seller** | `position()`, `alternatives()`, `whyNot()`, `brandBrief()`, `assortmentGap()` |

Each method has a corresponding parameter and result type generated from `spec/openapi.json`. The SDK also exports the generated OpenAPI `paths`, `operations`, and `components` types.

### Example: market-scoped clients

A market represents a jurisdiction. Create a separate client scope without rebuilding the other settings:

```ts
const sg = new CartIQ();
const us = sg.market("us");

const product = await us.product({ sku_id: "your-sku-id" });
// GET /markets/us/v1/product
```

### Example: repeated query parameters

Array values are serialized as repeated query keys:

```ts
await cartiq.compare({ sku_ids: ["sku-a", "sku-b", "sku-c"] });

// GET /markets/sg/v1/compare?sku_ids=sku-a&sku_ids=sku-b&sku_ids=sku-c
```

### Example: handle a resolution union

Some API results describe either a resolved entity or a refusal/candidate set. Narrow the result before reading branch-specific fields:

```ts
const result = await cartiq.lookup({ gtin: "0012345678905" });

if (result.resolved && "sku_id" in result) {
  console.log(result.sku_id, result.title);
} else if ("refusal" in result) {
  console.log("Not resolved:", result.refusal, result.candidates);
}
```

For a tool that is newer than the current SDK surface, use `request(tool, params)`:

```ts
const result = await cartiq.request("new_tool_name", { q: "example" });
```

## Reliability by contract

### Configure the client

```ts
const cartiq = new CartIQ({
  apiKey: process.env.CARTIQ_API_KEY,
  market: "sg",
  baseUrl: "https://serve.cartiq.net",
  timeoutMs: 30_000,       // per attempt; 0 disables the timeout
  maxRetries: 2,
  maxRetryDelayMs: 60_000,
  headers: { "x-app": "my-agent" },
  onResponse: (info) => {
    console.debug(info.tool, info.status, info.requestId, info.rateLimit);
  },
});
```

You can also inject a custom `fetch` implementation for tests or a host environment. Environment variables are read only where `process.env` exists; pass options explicitly when your runtime does not provide that interface.

### Retry behavior

The SDK does not blindly retry every failure. It follows the API's retry hint:

| Hint | Client behavior |
| --- | --- |
| `backoff` | Exponential backoff with jitter, bounded by `maxRetries` and an 8-second backoff cap. |
| `after_header` | Wait for `retry-after`; stop immediately if the wait exceeds `maxRetryDelayMs`. |
| `never` | Throw without retrying. |
| `after_publication` | Throw without retrying; the market does not serve the capability yet. |

Connection failures and client timeouts are also retried within the configured budget. All SDK tools are read-only GET requests, so retrying them does not replay a write operation.

### Typed errors

`CartIQError` exposes fields designed for programmatic handling:

```ts
import { CartIQ, CartIQError } from "@cartiq/sdk";

const cartiq = new CartIQ();

try {
  await cartiq.product({ sku_id: "unknown-sku" });
} catch (error) {
  if (error instanceof CartIQError) {
    console.error({
      code: error.code,
      status: error.status,
      retry: error.retry,
      requestId: error.requestId,
      retryAfter: error.retryAfter,
    });
  } else {
    throw error;
  }
}
```

Branch on `code`, not the human-readable message. API refusals use the contract's error codes; the SDK also represents connection failures, client timeouts, and unexpected non-API responses.

### Observe rate limits and requests

Every response exposes the request ID. Successful responses may also include rate-limit metadata. Use `onResponse` to feed this information into your logs or telemetry:

```ts
const cartiq = new CartIQ({
  onResponse: ({ tool, status, requestId, rateLimit, attempt }) => {
    console.info({ tool, status, requestId, rateLimit, attempt });
  },
});
```

Limits are per serving replica; treat the response headers as operational signals rather than a global quota counter.

## Runtime and verification

The package has **zero runtime dependencies** and ships ESM and CommonJS builds with TypeScript declarations.

| Runtime | What CI verifies |
| --- | --- |
| Node.js 22 and 24 | Lint, typecheck, tests, build, and generated-type consistency |
| Node.js 18 and 20 | Smoke test against the built package |
| Bun and Deno | Built-package smoke tests using a stubbed Fetch transport |

Browser and edge-runtime support are **not currently covered by CI**. The client accepts an injected `fetch`, but verify your target browser or edge platform with its own runtime harness before treating it as supported.

## Development

```bash
npm ci
npm run generate
npm run lint
npm run typecheck
npm test
npm run build
```

`spec/openapi.json` is the versioned API contract used to generate `src/generated/openapi.ts`. The tests check that the declared tool paths and error metadata stay aligned with the SDK surface.

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

**Typed at the boundary. Predictable in the application.**

</div>
