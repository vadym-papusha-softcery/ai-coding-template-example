---
description: Create or update a stable project-specific reference under docs/refs.
---

Write a reference for the system: $ARGUMENTS.

## Protocol

### 1. Restate

Define the system boundary.
Say what is in scope and out of scope.

### 2. Read existing refs

Read `CLAUDE.md` and any overlapping file in `docs/refs/` when that directory exists.
Do not duplicate existing rules.

### 3. Inspect implementation

Map the public surface, ownership boundary, persistence shape, side effects, and call flow.
Read load-bearing files only.

### 4. Distill rules

Capture invariants that prevent real mistakes.
Prefer rules enforced by types, schemas, constraints, or one chokepoint.
Flag convention-only rules as risks.

### 5. Write

Create or update one file under `docs/refs/`.
Use this shape:

```text
# System Name

## Purpose

## Invariants

## Boundaries

## Authoring Recipe

## Smells
```

### 6. Cross-link

Cross-link from an existing refs index when the project has one.
If the project has no refs index, skip this step.

### 7. Receipt

Report the ref path, key invariants, and any implementation drift found.
