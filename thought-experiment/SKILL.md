---
name: thought-experiment
version: 0.8.0-alpha
description: Runs an evidence-based failure-scenario audit of any target, verifying claims against live sources before fixing. Triggered by "thought experiment" or "thot exp."
user-invocable: true
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - WebSearch
  - Edit
  - Write
  - mcp__playwright__browser_navigate
  - mcp__playwright__browser_snapshot
  - mcp__playwright__browser_console_messages
  - mcp__playwright__browser_network_requests
  - mcp__playwright__browser_evaluate
  - mcp__playwright__browser_take_screenshot
---

# Thought Experiment ver 0.8.0 alpha

**Trigger:** only the exact phrases "thought experiment" or "thot exp" — no inferred equivalents beyond these two — needs an explicit ask and a clear target; deliberate, never autonomous.

**Scope:** target-agnostic — a file, project, config, or anything making a claim (about itself, its structure, or a dependency) that could be wrong.

**Unlike a normal review:** concrete scenarios (exact input/state → exact break, not vague suggestions), plus a hunt for claims about something *outside* the target — most likely wrong from memory, missed by reading the target alone.

**Safety rail:** sternly recommend committing/pushing uncommitted changes first, so the round is rollback-safe.

## Process

1. **Ask once about a pre-run `/code-review` if the target is diff-shaped** (uncommitted work, or a PR/branch) — cheaper, clears easy bugs first. Skip for non-diff targets (a doc, config, or project): nothing for it to review.
2. **Read the target fresh.** Its current, real state — not earlier context about what it's supposed to contain.
3. **Enumerate its dependencies.** Ground truth outside the target: script — imports, APIs, CLI flags, config assumptions; service/cloud — other services, permissions/IAM, DNS, certs, third-party APIs, network paths; document — every factual claim about something else's behavior; deployment-bound — also rollback safety, dev/prod config parity, secrets handling, compatibility baseline, first-load/real-condition performance vs. dev-only testing. Paired docs (a README/SKILL.md pair, or docs and code): treat each file's claims about the other as a dependency too, and check formatting conventions (bold/casing, heading style) for consistency where one exists.
4. **Construct concrete failure-scenario thought experiments.** Specific inputs/states → a specific wrong output, crash, or security hole, not a vague impression. No fixed count — generate until the risk surface feels covered, not until a number is hit.
5. **Verify every dependency-behavior claim a scenario hinges on** against a live or authoritative source — real docs, an API response, real tool output, a rendered page — not memory. Usually the highest-value step.
6. **Ask once how fixes get authorized — CRUD options.** Read is free; only Create/Update/Delete are gated. Blanket (no more asks), process (per round), file (per file), or every step (per edit) — holds for the run; blanket still pauses on a surprising or higher-risk finding.
7. **Apply fixes** for confirmed findings, at the authorized granularity.
8. **Re-run this process against the fixed state.** A fix can break something else — an accuracy fix creating a new inconsistency, a corrected claim breaking a different assumption. Not done until a pass finds nothing new.
9. **Report.** Pass/fail plainly; detail only for confirmed failures or on request. Tag blocking (fix before deploy/ship) or non-blocking (ship now, fix after) as a go/no-go input, then close with one summary scaled to scope — a section per target on multi-target runs, one verdict line on a single clean target.

New line, close every report with `thought-experiment` in bold.