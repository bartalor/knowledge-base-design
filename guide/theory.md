# KB design — theory references

Background reading behind the choices in [../SKILL.md](../SKILL.md) and the other guide files. Load this only when asked to justify, extend, or push back on the design.

## Complementary Learning Systems (CLS)

McClelland, McNaughton, O'Reilly (1995) — the brain has two memory systems with different update rules:
- **Episodic** (hippocampus): fast, high-detail, append-only. Captures specifics without interference.
- **Semantic** (neocortex): slow, generalized, mutable. Extracts patterns across many episodes.

Value comes from the **pipeline between them**, not either alone. Episodic alone → scattered notes. Semantic alone → unfounded generalizations with no evidence trail.

Maps onto the blueprint: `memory/<slug>/` is episodic, `docs/` is semantic, promotion happens on recurrence.

- https://en.wikipedia.org/wiki/Complementary_learning_systems

## Generative Agents (Park et al. 2023)

Three-layer agent memory: observations → reflections → higher-level abstractions. Same CLS pattern. The reflection step is non-automatic — triggered by salience thresholds. Translates to: consolidation needs a ritual, it won't happen passively.

- https://arxiv.org/abs/2304.03442

## Claude Code's auto-memory design

Semantic-only by deliberate design:
- Four types: `user`, `feedback`, `project`, `reference`. All distilled, none episodic.
- `MEMORY.md` capped at 200 lines / 25KB — auto-loaded every session.
- "Dreaming" / auto-consolidation periodically rewrites and dedups notes.
- Episodic role is assigned to the JSONL transcript archive, not to the memory folder.

Why the blueprint doesn't extend auto-memory with an "episodic" type: the cap and dreaming step would fight append-only event storage. Jesse Vincent's writeup is the canonical community analysis of this gap.

- https://code.claude.com/docs/en/memory
- https://blog.fsck.com/2025/10/23/episodic-memory/
- https://tessl.io/blog/anthropic-tests-auto-dream-to-clean-up-claudes-memory

## Production LLM memory systems compared

- **Zep** — explicit split: episodic + semantic + community subgraphs.
- **Letta / MemGPT** — paginates episodic to archival storage, retrieves on demand; semantic stays in-context.
- **Mem0** — collapses to semantic key-value with extract/update/delete.
- **Claude Code** — closest to Mem0 + MemGPT: semantic-only in the loaded layer, episodic delegated to transcript archive.

Lesson: the systems that separate episodic from semantic store episodic *outside* the always-loaded context. The blueprint follows this — episodic lives on the filesystem in `memory/<slug>/`, not in auto-memory.

## PKM / knowledge-management theory

- **Zettelkasten (Luhmann)** — atomic notes, dense linking, sparse keyword index (not a full TOC). https://en.wikipedia.org/wiki/Zettelkasten
- **Linking Your Thinking (Nick Milo)** — Maps of Content (MOCs) built at the "mental squeeze point," not prophylactically. https://obsidian.rocks/maps-of-content-effortless-organization-for-notes/
- **Evergreen notes (Andy Matuschak)** — inline links over explicit indexes; outline notes emerge only when a cluster warrants it. https://notes.andymatuschak.org/
- **PARA (Tiago Forte)** — Projects / Areas / Resources / Archive. Project = time-bounded with an outcome. Maps loosely onto work-items.

Consistent cross-tradition message: indexes are emergent, not prescribed. Grep + good filenames delay the need indefinitely.

## Operational practice (SRE)

- Google SRE book — incident → postmortem → runbook. Same CLS pattern in a different vocabulary. https://sre.google/sre-book/effective-troubleshooting/
- Fowler's **Rule of Three** — abstract on the third occurrence, not the first. https://refactoring.com/
- Sandi Metz — *The Wrong Abstraction*: "duplication is far cheaper than the wrong abstraction." https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction

Applies to the `docs/` promotion rule: wait for the second or third work-item showing the same pattern before consolidating.

## Common failure modes (across all traditions)

- No consolidation ritual → episodic log piles up, nothing promotes.
- Mutating episodic entries to "clean up" → destroys evidence trail.
- Premature abstraction / prophylactic folders → structure without content.
- Hand-maintained indexes drift silently → false map worse than no map.
- Folders used where links/MOCs should be → one note forced into one home.
