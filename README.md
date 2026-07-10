# AI Coding Example

## Structure

```text
ai-coding-example/
  CLAUDE.md
  .claude/
    settings.json
    commands/
      design.md
      execute.md
      audit.md
      ref.md
  docs/
    ai-coding-workflow.md
    setup.md
    tasks/
      README.md
      _template.md
      todo/
      next/
      done/
```

This repository is a reusable example of an AI-assisted engineering workflow for Claude Code.
It contains the minimum files a production codebase needs before agents start changing code:

- `CLAUDE.md` - project-level operating rules.
- `.claude/commands/` - repeatable commands for design, implementation, audit, and reference docs.
- `docs/tasks/` - a file-based work board for planned, ready, and completed work.

Project-specific architecture, testing, domain, and infrastructure refs are intentionally not included.
Create them inside the target project when that project needs them.

## Workflow

```text
/design <problem>
  -> produce and refine the plan without code edits

/execute <task-or-plan>
  -> implement the approved plan, run focused checks, report the receipt

/audit <scope>
  -> read-only review, ranked findings, no edits

repeat
```

Start with `docs/setup.md`, then read `docs/ai-coding-workflow.md`.
