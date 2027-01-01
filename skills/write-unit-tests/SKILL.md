---
name: write-unit-tests
description: Write a unit test only for logic-heavy units with a clear interface, when an integration test would miss the failure or be expensive. Skip unit tests that restate glue, CRUD, or already-covered behavior. A repo copy of this skill, if present, wins.
---

# Unit tests

Unit tests are the exception. Default to the `integration-tests` skill.

If the current repo has its own `write-unit-tests` skill, **that file wins**. This file is the fallback.

## Gate — write a unit test only when all of these hold

1. **Logic-heavy** — branching, parsing, scoring, state machine, money/time math, or a pure transformation. Not a handler that delegates, not CRUD, not a one-line mapper.
2. **Clear interface** — a named function or type with stable inputs and outputs you can call without standing up the app.
3. **Value** — the test fails when that logic is wrong, and an integration test would miss it or cost too much (slow, wide fixture, many layers).

If any item fails: write an integration test instead, or write nothing. Say which gate failed.

## Do not

- Mock the unit under test, or mock so much that the test asserts the mock plan.
- Test getters, constructors, or framework wiring.
- Duplicate an integration test that already exercises the same behavior.
- Add a unit test "for coverage" or because a template expects one.

## How

- Copy the nearest existing unit-test style in the repo (pytest: `mocker.patch.object` with `autospec`/`spec_set` only for true collaborators).
- Assert observable results of the function, not private helpers.
- Keep it deterministic.

A repo that has no unit-test directory and no `write-unit-tests` skill should get integration tests, not a new unit-test tree.
