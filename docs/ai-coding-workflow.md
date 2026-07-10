# AI Coding Workflow

## Structure

```text
Problem
  -> /design
  -> docs/tasks/todo
  -> docs/tasks/next
  -> /execute
  -> /audit
  -> docs/tasks/done
```

## Design

Use `/design <problem>` when the work changes architecture, data flow, domain rules, user flows, or persistence.

The command must produce:

- a restated problem
- unknowns
- options and tradeoffs
- selected design
- implementation plan
- verification plan

No code edits happen during design.

## Execute

Use `/execute <task-or-plan>` after the design is approved.

Execution must:

- read project-specific refs when present
- inspect the worktree
- preserve unrelated changes
- make the smallest correct change
- run focused checks
- report a receipt

## Audit

Use `/audit <scope>` before sharing important work or after implementation drift is suspected.

Audit is read-only.
Findings are ranked by severity and include a file line, impact, and fix.

## Repeat

If audit finds issues:

1. Create or update a task file.
2. Run `/design` if the fix changes shape.
3. Run `/execute` for the approved fix.
4. Run `/audit` again for the touched surface.

## Definition of done

Work is done when:

- behavior matches the task
- project-specific rules are followed
- concurrency and failure risks are addressed when relevant
- focused tests or checks passed
- no unrelated changes were introduced
- the task file can move to `docs/tasks/done/`
