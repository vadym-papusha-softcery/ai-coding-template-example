# Testing Reference

## Purpose

Keep tests focused on production risk and stable behavior.

## Invariants

- Domain invariants get direct unit tests.
- Application use cases get tests with mocked infrastructure.
- External systems are mocked unless the test explicitly verifies integration wiring.
- Tests assert behavior and outcomes, not private implementation.
- Bug fixes include a regression test when the bug is reproducible in the local test stack.

## Test Levels

### Domain

Use for:

- entities
- value objects
- domain services
- pure rules and invariants

These tests should be fast and framework-free.

### Application

Use for:

- use-case orchestration
- transactions
- permission decisions
- idempotency behavior
- repository interaction through interfaces

Mock repositories and external gateways.

### Integration

Use for:

- ORM mappings
- migrations
- API routing and serialization
- external adapter wiring
- queue contracts

Keep integration tests narrow and meaningful.

## Authoring Recipe

1. Identify the risk introduced by the change.
2. Test at the lowest layer that can observe the behavior.
3. Add only the fixtures required for the behavior.
4. Avoid snapshot churn unless rendering is the behavior.
5. Run the focused test first, then broader checks if the surface requires them.

## Smells

- Tests duplicate implementation line by line.
- Tests require the whole app for a pure domain rule.
- Mock assertions replace outcome assertions.
- A concurrency-sensitive path has no idempotency or transaction test.
- A failure path logs nothing and has no test coverage.

