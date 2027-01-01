---
name: integration-tests
description: Default for new tests — drive a real user-visible path (API, DB, queue, job) and assert observable behavior. For a simple bugfix, write the failing integration test first. A repo copy of this skill, if present, wins. Use when writing or extending integration tests, or when test-writer / implement-plan needs the convention.
---

# Integration tests

Default test kind. Assert what a caller or user can observe. Prefer these over unit tests.

If the current repo has its own `integration-tests` skill (`.cursor/skills/` or `.agents/skills/`), **that file wins**. This file is the fallback.

Apply `concise-english` to test names and failure messages (Strict mode).

## What to write

- One test = one observable behavior (happy path, then the bug or edge).
- Hit the real stack the repo already uses in tests: HTTP client, real DB session, task runner, factories. Copy the nearest existing test.
- Mock only a production boundary the suite already isolates (paid API, clock, mail). Do not mock the code under test.
- Deterministic: no `sleep`, no wall-clock unless the suite has a clock helper.

Pytest repos, when they already use them: `uut` fixture, real DB sessions, model factories for ORM rows. Do not introduce those if the suite does not.

## Simple bugfix — failing test first

When the intended behavior is clear and an integration path is cheap (existing client, fixture, or endpoint test nearby):

1. Write the **smallest** integration test that would have caught the bug. It encodes intended behavior, not the current implementation.
2. Run it. It must fail for that reason. If it passes, or fails for a fixture/import reason, fix the test before any production change.
3. Stop. The implementer (or caller) changes production code. You do not "make the test pass" by weakening it.
4. After the fix, the same test must pass. Keep it focused on the bug. No extra fixture churn.

Skip this path when the test would need a new harness, brittle mocks, production-only state, or vague reproduction. Then use the closest executable check and say so. Prefer **no new test** over a bad one.

## Do not

- Restate a unit test of internals that the integration test already covers.
- Change tests to match a wrong implementation.
- Broaden coverage "while you are here" unless the caller asked.

## After writing

Run the new tests (`running_tests_locally` if that skill exists). A red test you wrote is your bug to fix, unless it is red **on purpose** in step 2 of a bugfix.
