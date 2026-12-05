---
name: knowledge-base-design
description: Use when designing or bootstrapping a knowledge-base repo (personal or project-tied) that Claude will read and write. Encodes the user's preferred shape: per-work-item scoping (finer than Claude's default per-project scope), episodic memory stored separately from active work-item folders, and consolidation into a long-term docs/ layer.
disable-model-invocation: true
---

# Knowledge-base design

The user's blueprint for a personal, git-tracked knowledge base that Claude reads and writes. General: nothing here is specific to any one KB.

## Files

- [template/](template/) — the KB repo itself, ready to copy. Its tree *is* the repo shape.
- [guide/bootstrap.md](guide/bootstrap.md) — how to create a new KB from `template/` (read this first when bootstrapping).
- [guide/work-items.md](guide/work-items.md) — what a work-item is, why scope per work-item.
- [guide/episodic-memory.md](guide/episodic-memory.md) — what goes in `memory/<slug>/` and what never does.
- [guide/consolidation.md](guide/consolidation.md) — promoting patterns into `docs/`; when an index is justified.
- [guide/theory.md](guide/theory.md) — academic/industry references (read only if asked to justify or extend the design).

## Core stance

- **Default to doing nothing.** Don't scaffold `incidents/`, `runbooks/`, `skills/`, `lib/` prophylactically. Add a layer only when material actually accumulates there.
- **Scope is per-work-item, not per-project.** One folder per work-item under `work-items/<slug>/`, each with its own `CLAUDE.md`. The user `cd`s into the relevant work-item before invoking Claude. This requires user awareness — that's the deliberate tradeoff.
- **Episodic memory is separate from active work-item folders.** `work-items/<slug>/` holds live scratch; `memory/<slug>/` holds the dated episodic record of what happened to the KB's subject. Same slug on both sides.
- **Auto memory stays semantic-only.** Episodic lives in the git repo, not in `~/.claude/projects/.../memory/`.
- **No prophylactic index files.** `rg` over markdown is instant and never drifts.

## When invoked

1. Follow [guide/bootstrap.md](guide/bootstrap.md).
2. If the user pushes back on a recommendation, don't quietly back off — rewrite the recommendation reflecting the new understanding.
