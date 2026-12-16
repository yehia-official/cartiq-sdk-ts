# Contributing

Thanks for taking the time to improve the CartIQ TypeScript SDK.

## Before opening a pull request

For a substantial change, open an issue first so the expected behavior and API compatibility can be discussed. For a focused bug fix, include a reproduction and the behavior you expect.

Keep changes scoped and preserve the public TypeScript API unless a breaking change is explicitly intended and documented.

## Local development

Use Node.js 18 or newer.

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
```

Run the full checks before submitting a pull request.

## SDK-specific guidelines

- Add or update tests for request construction, response parsing, retries, timeouts, abort signals, and typed errors when those behaviors change.
- Preserve stable error codes and request metadata where possible.
- If the upstream OpenAPI contract changes, update `spec/openapi.json` and regenerate types with `npm run generate`. Do not hand-edit generated output as the source of truth.
- Keep examples runnable and avoid embedding real credentials, account data, or private API responses.
- Document behavior changes and note any compatibility impact.

## Pull request checklist

- [ ] The change has a clear problem statement.
- [ ] Tests cover the changed behavior.
- [ ] Lint, typecheck, tests, and build pass locally.
- [ ] Public API or compatibility changes are documented.
- [ ] No secrets or private user data are included.
