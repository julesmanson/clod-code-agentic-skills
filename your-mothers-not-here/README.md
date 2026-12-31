<img src="./clod-scolded.svg" width="600" height="660" alt="A 1950s-catalog-style mother stands with hands on hips, looking sternly down at Clod, the blocky orange-headed cartoon character, who sits on the floor playing amid scattered toy blocks and a ball.">

# Your Mother's Not Here ver 1.1.0 beta

# ⚠️ Read carefully before use — every action is a deletion

**Claude-Generated Backroom File Cleanup** — [← back to Clod Code Agentic Skills](../README.md)

Two keyworded operations: **backroom** (session transcripts, `.claude`'s own backroom subfolders, sandbox scratch, Playwright/screenshot artifacts) and **amnesia** (stale/redundant memory cleanup + consolidation). The specifics reflect one person's workflow, not a universal standard — amnesia's calls (what's "stale," whether merging helps) get no default. Read [`SKILL.md`](./SKILL.md) in full and edit it to match your situation before trusting it with anything irreplaceable.

## Where this came from

Grew from an actual cleanup pass on a long-running project: 40+ memory files consolidated into 3 type-organized ones, superseded `GENERATED/` drafts cleared after confirming by content (not filename) they were dead, old transcripts deleted to a user-chosen set — each step starting with a listing and a question before anything irreversible. This skill generalizes that rhythm into two named operations.

## What backroom and amnesia do

- **`backroom`** — files. Inventories everything first (transcripts, `.claude`'s backroom subfolders — `backups/`, `cache/`, `file-history/`, `ide/`, `sessions/`, `shell-snapshots/` — sandbox scratch, Playwright output), then asks once: delete all, delete partial (keep the N most recent/live, default last two), or keep all — one question, nothing clears without it. Sandbox drafts (`tmp/`, `scratch/`, similar) only count as candidates when named `temp`/`old`/`draft` and superseded, content-confirmed dead, never by filename alone. `GENERATED/` is never touched — deletion rights belong to the user alone, same as `memory/`.
- **`amnesia`** — memory. Never unprompted; needs "amnesia" named explicitly, or a yes after backroom offers it. Removes stale content and redundancies once triggered (verified against the codebase, not assumed from age), reports the resulting file count and average length, then asks a plain yes/no on merging into fewer type-organized files, never below the 4 official memory types (`user`/`feedback`/`project`/`reference`) — informed by real numbers, not blind upfront.

## Using it

Invoke by name — "your mother's not here" (or "your mother isn't here"/"your mother is not here") — which opens the dialog above for both operations. Skip any part by giving specifics in the call itself: name `amnesia` explicitly (e.g. *"your mothers not here do amnesia too"*), give backroom's answer, or both. Live entries stay excluded from deletion no matter which of the three is picked. Expect content checks on anything ambiguous, a two-lens report (prune? what's lost?) at moderate detail, and a clear accounting of what was removed once it acts. Every run closes with one summary, then a new line with `your mothers not here`.

## Related skills

- [Commit](../commit) — same irreversible-action-behind-an-explicit-ask discipline, opposite direction (push vs. delete).
- [Thought Experiment](../thought-experiment) — same "verify by content or a live source, never by assumption" discipline.
- [Don't Pollute Comments](../dont-pollute-comments) — same "fix only what's gone stale" instinct, applied to memory instead of code comments.
- [Autonomon](../autonomon) — its memory-cap mini-skill flags an approaching file-count ceiling; fixing that is amnesia's job, not memory-cap's.

## Disclaimer

Use these skills at your own risk. The repository owner provides them "as is," without warranties, and is not liable for any loss, damage, claim, or consequence arising from their use, to the fullest extent permitted by law. You are responsible for reviewing outputs, commands, files, and results before relying on them.

## License

[MIT](../LICENSE)

---
[← back to Clod Code Agentic Skills](../README.md)
