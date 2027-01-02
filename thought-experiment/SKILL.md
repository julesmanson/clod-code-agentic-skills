---
name: thought-experiment
version: 1.0.0-beta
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
  - Agent
  - mcp__playwright__browser_navigate
  - mcp__playwright__browser_snapshot
  - mcp__playwright__browser_console_messages
  - mcp__playwright__browser_network_requests
  - mcp__playwright__browser_evaluate
  - mcp__playwright__browser_take_screenshot
---

# Thought Experiment ver 1.0.0 beta

**Trigger:** only the exact phrases "thought experiment" or "thot exp" — no inferred equivalents beyond these two — needs an explicit ask and a clear target; deliberate, never autonomous.

**Scope:** target-agnostic — a file, project, config, or anything making a claim (about itself, its structure, or a dependency) that could be wrong.

**Unlike a normal review:** concrete scenarios (exact input/state → exact break, not vague suggestions), plus a hunt for claims about something *outside* the target — most likely wrong from memory, missed by reading the target alone.

## Process

1. **Ask the four onboarding checks together, once, before reading the target.** If uncommitted changes exist, sternly recommend committing/pushing first so the round is rollback-safe. If the target is diff-shaped (uncommitted work, a branch, a PR), ask whether to run `/code-review` on it first — cheaper, clears easy bugs before this slower audit begins. Ask how many rounds to allow — 1 (this pass only, no re-verification), an integer (a cap on rounds), or open (no cap). For an integer or open, one clean pass alone isn't enough to call it done — keep re-running until two passes in a row, each approaching from a different angle (varying which dependency category or scenario type gets emphasis, not a rote repeat), find nothing new, or the cap is hit, whichever comes first. Always ask whether to run a final pass with a fresh subagent once this round reaches clean. Skip whichever diff-conditioned question doesn't apply; each answer holds for the rest of the round.
2. **Read the target fresh.** Its current, real state — not earlier context about what it's supposed to contain.
3. **Enumerate its dependencies.** Ground truth outside the target: script — imports, APIs, CLI flags, config assumptions; service/cloud — other services, permissions/IAM, DNS, certs, third-party APIs, network paths; document — every factual claim about something else's behavior; deployment-bound — also rollback safety, dev/prod config parity, secrets handling, compatibility baseline, first-load/real-condition performance vs. dev-only testing. Paired docs (a README/SKILL.md pair, or docs and code): treat each file's claims about the other as a dependency too, and check formatting conventions (bold/casing, heading style) for consistency where one exists.
4. **Construct concrete failure-scenario thought experiments.** Specific inputs/states → a specific wrong output, crash, or security hole, not a vague impression. No fixed count — generate until the risk surface feels covered, not until a number is hit.
5. **Verify every dependency-behavior claim a scenario hinges on** against a live or authoritative source — real docs, an API response, real tool output, a rendered page — not memory. Usually the highest-value step.
6. **Report findings first, numbered, before touching anything — then ask fix or don't fix.** Nothing gets created, updated, or deleted until that's answered. Close this report with `thought-experiment` in bold too, same as the final one.
7. **Ask once how fixes get authorized — CRUD options.** Read is free; only Create/Update/Delete are gated. Blanket (no more asks), process (per round), file (per file), or every step (per edit) — holds for the run; blanket still pauses on a surprising or higher-risk finding.
8. **Apply fixes** for confirmed findings, at the authorized granularity.
9. **Re-run this process against the fixed state, per the rounds setting from step 1.** A fix can break something else — an accuracy fix creating a new inconsistency, a corrected claim breaking a different assumption. 1 means skip this re-run entirely. Otherwise, not done until two passes in a row, each from a different angle (vary the dependency/scenario emphasis rather than repeating the same pass), find nothing new — capped at the integer given, or uncapped if open; whichever limit applies, it's a hard stop even mid-streak.
10. **If a subagent final pass was authorized at onboarding, run one once this round reaches clean.** Hand a fresh subagent a cold, minimal brief — the final state and the specific confirmed fixes, not this thread's context — for one independent check. Anything it surfaces folds into the fix/authorize/reverify flow (steps 7–9) once more, then report; a second clean subagent pass isn't required.
11. **Report.** Every finding numbered, matching the initial report. Per item: a suggested fix if not authorized to apply it, done if it was. State how many rounds actually ran against the cap from step 1. Pass/fail plainly; detail only for confirmed failures or on request. Tag blocking (fix before deploy/ship) or non-blocking (ship now, fix after) as a go/no-go input, then close with one summary scaled to scope — a section per target on multi-target runs, one verdict line on a single clean target.

New line, close every report with `thought-experiment` in bold.
