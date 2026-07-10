---
description: Audit a system or change set. Read-only.
---

Audit the scope: $ARGUMENTS.

Read-only. Do not edit files.

## Protocol

### 1. Restate

State the exact audit scope.
List files, modules, or behavior under review.

### 2. Anchor

Read `CLAUDE.md`, any relevant task file, and any project-specific refs under `docs/refs/` when they exist.

### 3. Inspect

Read the load-bearing code end to end.
Check the changed boundaries, persistence, side effects, tests, and migrations where relevant.

### 4. Evaluate

Look for:

- correctness bugs
- project architecture boundary violations
- missing validation
- concurrency races
- transaction or idempotency issues
- N+1 queries or avoidable performance risks
- missing meaningful tests
- leaked internals or secrets
- unclear ownership or duplicated logic

### 5. Rank

Report findings first, ordered by severity:

- `P0` production outage, data loss, security breach
- `P1` serious bug or architecture violation
- `P2` maintainability, testing, or edge-case risk
- `P3` minor clarity issue

Each finding must include `file:line`, impact, and the recommended fix.

### 6. Verdict

End with a short verdict and the highest-leverage next action.
