---
name: offline-first-data
description: Build mobile data layers that work without a network — local-first storage, mutation queues, sync and conflict strategy, cache hydration, and honest connectivity UX. Use when an app must function on flaky/no connectivity (most mobile apps), or when designing the client data layer. Server-side API shape belongs to backend/api-design.
---

# Offline-First Data

## Purpose
Mobile networks fail constantly — elevators, flights, dead zones, throttled data. A veteran treats offline not as an error state but as the *default state the app passes through daily*. The architecture question is never "are we online?" but "what does the user see and what happens to their writes, right now?"

## Workflow
1. **Classify every piece of data by its offline contract**:
   - **Read-critical** (lessons, user's own content): persisted locally, always renderable — the app opens usable in airplane mode.
   - **Read-degradable** (feeds, leaderboards): cached best-effort with a visible freshness state.
   - **Write-critical** (progress, drafts, purchases): queued locally, never lost, synced when possible.
   - **Online-only** (payments authorization, live features): gated with honest UX, never faked.
2. **Choose storage by shape and scale**: MMKV for hot key-value (settings, tokens, small state); SQLite (expo-sqlite / WatermelonDB / op-sqlite) for queryable/relational/large data; the server-cache library's persistence (react-query + persister) for cached API reads. AsyncStorage only for small, cold, non-sensitive leftovers — and secrets never in any of these unencrypted (`security/secrets-hygiene`; use Keychain/Keystore via SecureStore).
3. **Hydrate before you fetch**: on launch, render from local immediately, then revalidate in background (stale-while-revalidate as the app's constitution). The spinner-on-open app is announcing it kept nothing.
4. **Queue writes as durable mutations**: user actions append to a persisted outbox (action + payload + timestamp + retry count) applied optimistically to local state; a sync engine drains it on connectivity — surviving app kills mid-queue. Mutations must be **idempotent** on the server (client-generated IDs / idempotency keys per `backend/api-design`) because retries WILL double-fire.
5. **Pick the conflict strategy per data type, explicitly**: last-write-wins is fine for single-owner data (your own progress); server-wins for authoritative data (balances, entitlements); merge/field-level for genuinely collaborative data — and "we don't support concurrent edits" is a legitimate documented choice for v1. The unforgivable move is having no decided strategy and discovering one in production data.
6. **Design the connectivity UX honestly**: optimistic updates with a subtle pending marker for queued writes; a non-blocking offline indicator (banner, not modal); failed-after-retries surfaced with a user action (retry/discard), never silently dropped (`pr-review` silent-failure class). Never fake success on online-only actions.
7. **Test offline as a first-class scenario**: airplane-mode launch (renders? navigates?), mid-action network kill (write queued?), queue drain on reconnect (order? duplicates?), app-kill with pending queue (survives?), clock-skewed device (timestamps sane?). These five are the offline smoke suite.

## Example
Comedy app: lessons bundled + cached in SQLite (read-critical — practice on the subway); drill progress and joke drafts to an MMKV-indexed outbox with client-generated IDs, optimistic UI, synced idempotently on reconnect (LWW — single-owner data); leaderboard cached with "as of 2h ago" label (degradable); IAP online-only with honest gating. Airplane-mode test: full lesson + drill flow works, five queued writes drain once on reconnect, none duplicated.

## Anti-patterns
- Treating offline as an error page — the app that shows a retry screen in a tunnel while holding all the data it needs locally.
- Optimistic UI without a durable queue: the update that evaporates on app kill, teaching users to distrust every checkmark.
- Syncing by "just fetch everything again" at scale — delta/updated-since endpoints exist for a reason; full refetch burns data plans and batteries.
- Conflict strategy by accident (whoever wrote the code path last).
- Queue retries without backoff hammering a recovering server, or without a poison-message cap (one malformed mutation blocking the queue forever).

## Failure modes
- **Schema migration meets queued mutations**: an app update changes the payload shape while old mutations sit queued — version the outbox entries and migrate or tombstone them on upgrade (`backend/safe-data-migration` thinking, client-side).
- **"Online" that isn't** (captive portals, 1-bar 2G): treat connectivity as observed-per-request (did it succeed?) rather than trusted-from-NetInfo; NetInfo is a hint, not a fact.
- **Local and server state drift silently**: periodic full reconciliation for critical data (checksums/counts) catches what incremental sync misses.

## Verification
The five-scenario offline smoke suite passes on device; writes proven idempotent by forced double-delivery; queue survives app kill; conflict strategy per data type written in the repo docs.

## Success criteria
The app is fully usable for its core loop in airplane mode; no user write is ever lost or duplicated; connectivity states are honest.

## Exit criteria
Contracts classified, storage chosen, outbox + sync shipped, smoke suite green. Server-side sync endpoint design → `backend/api-design`; large-scale sync engines (CRDTs, multi-device merge) are explicit follow-on scope.

## Related skills
- `mobile/react-native-architecture` (storage seams, state lifetimes), `backend/api-design` (idempotency, delta endpoints), `security/secrets-hygiene` (secure storage), `mobile/mobile-performance` (hydration vs startup budget), `verification/verify-before-done` (the smoke suite).

## Meta
- **Why it exists**: offline handling separates veteran mobile apps from web-thinking ports, and it's a designable system, not a patch.
- **Why separate**: client data-layer architecture is distinct from app structure (architecture) and from server contracts (api-design).
- **Activation frequency**: high — any app with user data.
- **Overlaps**: idempotency shared with api-design by reference; queue durability echoes safe-data-migration principles client-side.
