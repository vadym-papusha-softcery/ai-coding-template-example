# Architecture Reference

## Purpose

Keep AI-generated changes aligned with the codebase architecture.
This file should describe durable rules, not task plans.

## Invariants

- Inner layers never import outer layers.
- Domain code contains business rules and no framework, database, HTTP, queue, or UI dependencies.
- Application code orchestrates use cases and transactions.
- API code translates request and response shapes only.
- Infrastructure code implements repositories, persistence, integrations, and queues.
- Repository interfaces live in domain. Implementations live in infrastructure.
- Writes that can race require a transaction, lock, unique constraint, idempotency key, or equivalent guard.

## Backend Boundaries

```text
api -> application -> domain
infrastructure -> domain
application -> domain repository interfaces
api -> application DTOs/use cases
```

Disallowed:

- domain importing ORM models
- domain importing FastAPI, Django, NestJS, React, Redis, Celery, or HTTP clients
- controllers containing business decisions
- repositories deciding domain policy

## Frontend Boundaries

```text
components -> hooks -> api
```

Components render UI and handle interaction.
Hooks coordinate client-side state.
API modules own transport details.
Business decisions belong outside presentational components.

## Authoring Recipe

1. Locate the module that owns the behavior.
2. Put rules in domain entities, value objects, or domain services.
3. Put orchestration in application use cases.
4. Put HTTP concerns in API controllers or schemas.
5. Put persistence and external calls in infrastructure adapters.
6. Add focused tests at the lowest layer that proves the behavior.

## Smells

- A controller branches on domain policy.
- A domain object accepts raw request dictionaries.
- A use case imports an ORM model directly when a repository interface exists.
- Two modules implement the same validation rule differently.
- A write path checks state and writes later without a guard.
- A test only proves mocks were called and not business behavior.

