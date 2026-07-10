# Project

Reusable AI coding workflow template for production software teams.

The repository demonstrates how to configure Claude Code with project rules,
custom commands, and a file-based task board.

## Engineering Principles

- Build production-ready, scalable, maintainable systems.
- Prefer simple designs over clever designs.
- Optimize for readability, testability, failure safety, and fast review.
- Do not mix planning text into production code.
- Preserve user changes. Never overwrite unrelated work.

## Project-Specific Rules

This template intentionally does not include architecture, testing, domain, or infrastructure refs.
Those are owned by the target project.

When using this template in a real repository:

- edit this file for the project stack, architecture, and operating rules
- add project-specific refs under `docs/refs/` when needed
- read any matching task file under `docs/tasks/` before changing code
- if expected project refs are missing, flag the gap before making architecture decisions

## Default Safety Rules

- Validate all untrusted input.
- Use environment variables for secrets.
- Do not commit secrets, local settings, generated build output, or private client data.
- Consider concurrency and failure modes before changing write paths.
- Run the smallest relevant verification for the changed surface.
- Log critical failures and integration errors when the target project has logging conventions.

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
- `/ref <system>` - write or update a project-specific reference.
