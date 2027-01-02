---
name: your-mothers-not-here
version: 1.1.0-beta
description: Cleans up Claude-generated backroom files and stale memory, via "backroom" and "amnesia" operations.
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Write
  - Edit
---

# Your Mother's Not Here ver 1.1.0 beta

**⚠️ Warning and disclaimer — read this whole file before invoking.** Nearly every action here is a deletion, or an unrecoverable memory edit. The specifics reflect one person's workflow, not a universal standard — amnesia's judgment calls (what's "stale," whether merging helps) get no default. Edit paths, defaults, and "safe to delete" to match your situation before trusting it with anything irreplaceable.

**Trigger:** explicit only — invoking by name ("your mother's not here," or "your mother isn't here"/"your mother is not here"), or describing backroom-file cleanup, opens a dialog for both: delete-all/partial/keep-all for **backroom**, whether to also run **amnesia**. Answer either or both in the call itself — name **amnesia** explicitly (e.g. "your mothers not here do amnesia too"), give backroom's answer, or both — to skip what's given; anything left open falls back to backroom's default (delete partial, keep last two) or gets asked plainly for amnesia, which has none. Never self-triggers on noticed clutter — only the keyword, or an explicit ask, starts it.

Two keyworded operations, independently addressable, each gating its riskiest action with a question — backroom before touching anything, amnesia before merging — not one blanket confirmation.

## backroom

Cleans old session transcripts, project-level AI scratch output, and `.claude`'s own backroom-style subfolders.

**First, every invocation: inventory everything below, flagging live entries (rule 4).** Then ask once — **delete all**, **delete partial** (keep the N most recent/live, default last two), or **keep all** — never skipped; live entries stay excluded regardless.

**Covers:**
- **Session transcripts** (`.claude/projects/<project>/*.jsonl`).
- **`.claude`'s own backroom subfolders** — `backups/`, `cache/`, `file-history/`, `ide/` (locks), `sessions/`, `shell-snapshots/`, plus any sibling folder of the same shape (small, regenerable, app-internal).
- **Sandbox-style scratch folders** (`tmp/`, `scratch/`, similar) — keep real work; delete superseded drafts (named `temp`/`old`/`draft`, replaced by a current file) only once content-confirmed dead, never by filename alone.
- **Loose Playwright output** — `.playwright-mcp/` (default dir when a call omits `filename`) and loose root-level screenshots (a relative `filename` resolves there instead).
- **`GENERATED/` is never touched, under any circumstance** — real project work product lives there; deletion rights belong to the user alone, not delegated even with a yes.
- **The `memory/` folder itself is never touched by backroom** — only `amnesia` touches memory content.

**Offering amnesia:** ask once ("amnesia too?") if the dialog didn't settle it. Without a yes, proceed with backroom alone.

## amnesia

Cleans the memory system (`memory/*.md`). **Never runs unprompted** — requires the keyword "amnesia" named explicitly, or an explicit yes after backroom offers it.

Once triggered, always performs, in this order:

1. **Remove stale content** — verify every factual claim against the current codebase before editing; don't infer staleness from age, or currency from an unflagged status. A feature-tracking memory whose prototype has since shipped is deleted outright, not edited.
2. **Remove redundancies** — merge memories covering the same ground into one, keeping every distinct fact, dropping the repetition.
3. **Report the resulting state** — current file count and average length, after 1-2. What the merge question depends on, not a courtesy update.
4. **Ask whether to merge** — only now, armed with that count. Plain yes/no, no default: whether consolidation's still worth it once stale/redundant content is gone can go either way, which is exactly what this asks.
5. **Merge, if yes** — consolidate into fewer, type-organized files, never below 4: `user`, `feedback`, `project`, `reference` — the official memory types this project's own `memory/` shape already follows. That floor is respected, not a default to override.

## Shared process (both operations)

1. **Ask the relevant question before the step it gates, not before everything.** Backroom's delete-all/partial/keep-all choice gates its one action. Amnesia's "merge?" gates only the merge step — stale/redundancy removal runs first since it's always safe; merge is asked after, informed by the count.
2. **Enumerate before touching anything.** List candidates non-destructively first.
3. **Verify by content, not filename or age.** A suspicious name or old timestamp is a reason to check, not delete.
4. **Check for live use.** Don't touch a lock file, cache, or transcript an actively running process is currently writing to.
5. **Confident vs. uncertain.** Confident = matches a rule above exactly. Uncertain = anything needing a guess about intent or scope — ask, don't guess. Backroom's delete-all/partial/keep-all choice and whether to merge are never "confident" — both asked every time regardless.
6. **Report at moderate detail, two lenses:** **Housekeeping** (prunable? why — regenerable vs. irreplaceable) and **Understanding** (what it is, what's lost if pruned). Labeled bullets, not an essay.
7. **After deleting, report exactly what was removed** (paths, approximate sizes) so there's a record to object to if misjudged.
8. **Close every run with one consolidated summary** — recap what backroom kept/removed and amnesia removed/merged, scaled to what ran: one line for a single operation, a short section each if both did.

New line, close every report with `your mothers not here`.

## Related skills

- [Commit](../commit) — same irreversible-action-behind-an-explicit-ask discipline, opposite direction (push vs. delete).
- [Thought Experiment](../thought-experiment) — same "verify by content or a live source, never by assumption" discipline.
- [Don't Pollute Comments](../dont-pollute-comments) — same "fix only what's gone stale" instinct, applied to memory instead of code comments.
- [Autonomon](../autonomon) — its memory-cap mini-skill flags an approaching file-count ceiling; fixing that is amnesia's job, not memory-cap's.
