---
name: test-writing
description: Write tests that assert requirements and catch regressions — behavior-focused, convention-matching, and honest about coverage. Use when adding tests for new code, converting a bug repro into a regression test, or filling coverage gaps. Not for diagnosing failures (see test-failure-triage).
---

# Test Writing

## Purpose
A test's value is the bug it will catch later. Tests that mirror the implementation, over-mock, or assert incidental details produce green dashboards and zero protection — worse than no tests, because they buy false confidence.

## Workflow
1. **Assert the requirement, not the implementation.** Derive each assertion from what the code *must do* for its callers, so refactors don't break tests and bugs do.
2. **Name each test after the behavior**: `rejects_expired_tokens`, not `test_auth_2`.
3. **Cover the boundaries first**: empty input, one item, max, null, unicode, concurrent access where relevant — that's where bugs live; the happy path is one test among these.
4. **Mock only at ownership boundaries** (network, clock, external services). Mocking your own modules tests the mocks.
5. **Match the repo's test conventions** (`implementation/convention-matching`): runner, fixture style, file placement.
6. **Watch each new test fail** — break the code or assert the wrong value momentarily. A test that can't fail is decoration.
7. For bug fixes: the regression test is the minimized repro from `debugging/reproduce-first`, and it must fail on the pre-fix code.

## Example
For `applyDiscount(cart, code)`: tests for valid code, expired code, code on empty cart, stacking rules, and rounding at .005 — one behavior per test. Not: a snapshot of the whole cart object that breaks on any field addition.

## Anti-patterns
- Tautological tests: `expect(add(2,2)).toBe(add(2,2))` shapes — asserting the code against itself.
- Snapshot tests as default (they assert "something changed," not "something broke").
- One mega-test covering ten behaviors; the first failure hides the other nine.
- Writing tests after the fact that simply encode current behavior, bugs included, and calling it coverage.

## Failure modes
- **Flaky-by-construction**: real time, real network, shared global state. Inject the clock; isolate state per test.
- **Fixture drift**: giant shared fixtures that every test depends on and nobody can change. Prefer minimal per-test builders.

## Verification
Each new test was observed failing for the intended reason before passing. Suite runs green twice consecutively (flake check).

## Success criteria
Deleting the code under test's key logic makes at least one well-named test fail with a readable message.

## Exit criteria
Requirements covered at boundaries → hand suite to `verification/verify-before-done`. Coverage beyond the change's blast radius is separate, opt-in work.

## Related skills
- Consumes repros from `debugging/reproduce-first`; constrained by `implementation/convention-matching`; results reported via `verification/evidence-based-reporting`.

## Meta
- **Why it exists**: test quality (not quantity) determines whether verification means anything.
- **Why separate from test-failure-triage**: writing asserts intent going forward; triage adjudicates intent vs code when they already disagree.
- **Activation frequency**: high.
- **Overlaps**: none requiring merge.
