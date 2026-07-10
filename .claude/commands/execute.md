---
description: Execute an approved task or plan.
---

Execute the approved work: $ARGUMENTS.

## Protocol

### 1. Ingest

Read the task or plan completely.
Identify the expected behavior, files likely touched, and acceptance checks.

### 2. Read references

Read `CLAUDE.md`, any matching task file, and any project-specific refs under `docs/refs/` when they exist.

### 3. Inspect worktree

Run `git status`.
Preserve unrelated user changes.
Do not switch branches unless the user explicitly approves.

### 4. Validate scope

If the plan is ambiguous, unsafe, or blocked, stop and ask one concrete question.
Otherwise continue.

### 5. Implement

Make the smallest production-ready change that satisfies the plan.
Follow the target project's architecture and naming conventions.
Enforce rules at the correct project-owned boundary.
Guard write paths with transactions, locks, unique constraints, idempotency, or the project's equivalent pattern when needed.

### 6. Verify

Run focused checks for the changed surface.
Prefer the lowest-level test that proves the behavior.
Run lint/type checks when the touched code requires them.

### 7. Receipt

Report:

- files changed and intent
- checks run
- behavior delivered
- risks or follow-ups
