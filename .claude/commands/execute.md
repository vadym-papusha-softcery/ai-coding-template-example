---
description: Execute an approved task or plan.
---

Execute the approved work: $ARGUMENTS.

## Protocol

### 1. Ingest

Read the task or plan completely.
Identify the expected behavior, files likely touched, and acceptance checks.

### 2. Read references

Read `CLAUDE.md`, `docs/refs/architecture.md`, `docs/refs/testing.md`, and any matching task file.

### 3. Inspect worktree

Run `git status`.
Preserve unrelated user changes.
Do not switch branches unless the user explicitly approves.

### 4. Validate scope

If the plan is ambiguous, unsafe, or blocked, stop and ask one concrete question.
Otherwise continue.

### 5. Implement

Make the smallest production-ready change that satisfies the plan.
Keep controllers thin, use cases framework-free, domain pure, and infrastructure isolated.
Enforce invariants in the domain or at a single application chokepoint.
Guard writes with transactions, locks, unique constraints, or idempotency where needed.

### 6. Verify

Run focused checks for the changed surface.
Prefer domain and application tests for business behavior.
Run lint/type checks when the touched code requires them.

### 7. Receipt

Report:

- files changed and intent
- checks run
- behavior delivered
- risks or follow-ups

