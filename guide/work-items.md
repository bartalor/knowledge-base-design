# Work-items

A **work-item** is one distinct problem or thread of work. Not an "incident", not an "issue" — a work-item.

## Layout

- `work-items/<slug>/CLAUDE.md` — active working context: current plan, current state, live evidence.
- Anything else in the folder is scratch: logs, evidence files, things being actively edited.
- Slug: short kebab-case naming the problem, so `ls work-items/` and `rg` find it.

## Find or create

When the user brings a new problem:
1. Check `work-items/` for a matching slug.
2. Match → `cd` into it; its `CLAUDE.md` is the running context.
3. No match → create `work-items/<slug>/CLAUDE.md` and `cd` into it before working.

## Why per-work-item scoping

Claude Code's default is per-project (one `CLAUDE.md` per repo cwd). That's too coarse — one repo often hosts many unrelated threads of work, and cross-contamination between them wastes context and muddles reasoning.

Fix: use Claude Code's existing per-directory `CLAUDE.md` loader at a finer granularity. `cd work-items/<slug>/` → only that work-item's context loads. No cross-pollination.

Tradeoff: requires user awareness (the user must `cd` to the right folder). Anthropic defaults to per-project because the tool can't auto-detect work-item boundaries. The user accepts the awareness cost for the precision.
