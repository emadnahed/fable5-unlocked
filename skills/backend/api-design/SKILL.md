---
name: api-design
description: Design HTTP/RPC API endpoints and contracts — resource shapes, status codes, pagination, versioning, error format — consistent with the service's existing API. Use when adding or changing endpoints. Whole-system boundaries belong to architecture/system-design.
---

# API Design

## Purpose
An API is a promise consumed by code you don't control; every inconsistency (this endpoint paginates differently, that one returns errors as strings) becomes permanent client-side special-casing. Design here means: consistent with the service's own conventions first, with the ecosystem's second, clever third.

## Workflow
1. **Read three existing endpoints first** — the service's real conventions (envelope shape, error format, naming, auth pattern, pagination style) outrank any style guide, including this one.
2. **Model the resource, not the screen**: endpoints expose nouns with predictable verbs; a `/getDashboardData` shaped like one screen's needs breaks on the second screen.
3. **Specify the contract completely before implementing**: request/response schemas including *every* error response (shape + status), nullability, and units in field names where ambiguity kills (`duration_ms`, `amount_cents`).
4. **Design the failure semantics**: 400 vs 404 vs 409 vs 422 chosen deliberately; error bodies machine-readable (stable `code` field) with human `message`; validation errors itemized per field.
5. **Paginate anything that grows** — from day one, in the service's established style; retrofitting pagination is a breaking change.
6. **Treat every change to a shipped endpoint as breaking until proven additive**: adding optional fields is safe; renaming, retyping, or changing semantics needs a version/migration path and a search for existing consumers first.
7. **Idempotency for anything money- or state-critical** invoked over an unreliable network (client retries WILL happen): idempotency keys or naturally idempotent PUTs.

## Example
Adding "export report" to a service whose APIs use `{data, error}` envelopes and cursor pagination: `POST /reports/{id}/exports` returning `202` + export resource with status polling (long-running work is a resource, not a hanging request), errors as the service's standard envelope, ownership check per `security/security-review` IDOR rules.

## Anti-patterns
- Returning 200 with `{success: false}` — status codes are the contract's first field.
- Contract shaped by what the ORM happens to return (leaking internal columns, snake/camel soup).
- "We'll document it later": the schema written down *is* the design step, not paperwork.
- Breaking a consumer you didn't grep for.

## Failure modes
- **Two conventions already coexist in the service**: match the one the team is migrating toward (ask/check recent endpoints), and say which you chose.
- **The obvious REST shape fights a real client need** (N+1 on mobile): compose deliberately (an explicit `include` param or a BFF endpoint), and document that the deviation is intentional.

## Verification
Walk the contract as the client: can every UI state (loading/empty/error/partial) be built from the specified responses alone? Exercise the implemented endpoint including two error paths (`verification/verify-before-done`).

## Success criteria
A client developer can integrate from the contract without reading the server source; the endpoint is indistinguishable in style from the service's best existing ones.

## Exit criteria
Contract specified, implemented, exercised, and consumers of any changed shape identified.

## Related skills
- Boundaries from `architecture/system-design`; conventions via `implementation/convention-matching`; authz/input concerns from `security/security-review`; schema changes may trigger `backend/safe-data-migration`.

## Meta
- **Why it exists**: contract mistakes outlive code mistakes by years; the discipline is repeatable per-endpoint.
- **Why separate**: system-design decides *what services exist*; this decides *what a given endpoint promises*.
- **Activation frequency**: high in backend work.
- **Overlaps**: none requiring merge.
