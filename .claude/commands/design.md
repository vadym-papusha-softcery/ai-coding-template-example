---
description: Design a solution with the user. No code edits.
---

Design the topic with the user: $ARGUMENTS.

Do not edit files in this command.

## Protocol

### 1. Restate

Restate the request in concrete engineering terms.
Name unknowns and constraints.
Confirm the target outcome before moving deeper if the scope is unclear.

### 2. Read references

Read `CLAUDE.md`, any relevant task file, and any project-specific refs under `docs/refs/` when they exist.
If a needed project reference is missing, call it out.

### 3. Map terrain

Inspect the current code and module boundaries.
Find the smallest surface that can satisfy the request.

### 4. Options

Present at least two viable designs when there is a meaningful tradeoff.
For each option, include:

- boundaries touched
- data flow
- concurrency and failure risks
- test strategy
- expected blast radius

### 5. Select

Choose the simplest correct design.
Explain why alternatives are weaker.

### 6. Plan

Produce an implementation plan with file paths and checks.
Keep the plan small enough to review.

### 7. Stop

Wait for explicit approval before implementation.
