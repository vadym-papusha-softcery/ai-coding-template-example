# Project

Reusable AI coding workflow template for production software teams.

The repository demonstrates how to configure Claude Code with project rules,
custom commands, stable reference docs, and a file-based task board.

## Engineering Principles

- Build production-ready, scalable, maintainable systems.
- Prefer simple designs over clever designs.
- Keep responsibilities separated by layer and module.
- Optimize for readability, testability, failure safety, and fast review.
- Do not mix planning text into production code.
- Preserve user changes. Never overwrite unrelated work.

## Architecture

Use DDD and Clean Architecture when business logic is non-trivial.

Layer direction:

```text
API
-> Application
-> Domain
-> Infrastructure
```

Dependency rule:

- Domain is pure business logic.
- Domain does not know about frameworks, databases, queues, HTTP, or UI.
- Application orchestrates use cases and transactions.
- API translates transport input/output only.
- Infrastructure implements repositories, persistence, integrations, and queues.
- Repository interfaces live in the domain layer. Implementations live in infrastructure.

Recommended backend module shape:

```text
app/
  modules/
    example/
      domain/
        entities.py
        value_objects.py
        repositories.py
      application/
        use_cases.py
        services.py
      infrastructure/
        models.py
        repositories.py
      api/
        controllers.py
        schemas.py
```

Recommended React module shape:

```text
src/
  modules/
    example/
      api/
      hooks/
      components/
```

## Required References

Before making or recommending architectural decisions, read:

- `docs/refs/architecture.md`
- `docs/refs/testing.md`
- Any task file under `docs/tasks/` that matches the work.

If a required reference is missing, flag that gap before proceeding.

## Coding Rules

- Type all public boundaries.
- Validate all untrusted input.
- Use dependency injection for infrastructure dependencies.
- Keep controllers thin.
- Keep use cases framework-free.
- Keep domain code free of IO.
- Keep database transactions short.
- Consider concurrency before writing data.
- Avoid check-then-act flows without a lock, unique constraint, idempotency key, or transactional guard.
- Log errors, critical flows, and external integrations.
- Use environment variables for secrets.
- Do not commit secrets, local settings, generated build output, or private client data.

## Testing Rules

- Test domain invariants directly.
- Test application use cases with mocked infrastructure.
- Mock external systems.
- Add integration tests only for meaningful cross-boundary risk.
- Keep tests focused on behavior, not implementation details.

## Collaboration Rules

- Use the current branch unless the user explicitly approves switching.
- Inspect the current worktree before editing.
- If unrelated changes exist, leave them alone.
- If a plan is ambiguous, ask one blocking question before editing.
- When doing a read-only audit, do not edit files.
- Report changed files, checks run, and remaining risks at the end.

## Commands

- `/design <topic>` - design dialogue, no edits.
- `/execute <plan-or-task>` - implement approved work.
- `/audit <scope>` - read-only review.
- `/ref <system>` - write or update a stable architecture reference.

