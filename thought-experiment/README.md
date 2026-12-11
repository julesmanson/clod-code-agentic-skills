# Thought Experiment ver 0.9.0 alpha

**Caution:** alpha, not beta. The established core — dependency verification, failure-scenario construction — has real mileage: partially tested across real use, mostly successful, with occasional minor misses on a step or a missed bug, but no catastrophic failure ever observed. The newest additions specifically (sibling-file/formatting checks, the fix-authorization question, the consolidated closing report, Playwright-based runtime verification, the combined onboarding checks, the subagent final pass) haven't been through any real rounds yet, which is what's actually driving the alpha designation. This skill touches files directly via Edit/Write, can navigate/inspect a live browser via Playwright, and can spawn a subagent, so extra scrutiny is warranted on the new parts until they've logged substantial use.

**Rigorous Failure-Scenario Audits and Fixes** — [← back to Clod Code Agentic Skills](../README.md)

Use this skill for a rigorous, evidence-based audit of a script, document, configuration, project, cloud setup, or other target — and for fixing what it finds: a confirmed bug gets repaired directly in the target's own files, not just named in a list. It constructs concrete failure scenarios and checks claims about dependencies against live or authoritative sources instead of relying on memory. See [`SKILL.md`](./SKILL.md) for the complete behavior definition.

## Where this came from

This grew from an audit of this repository's Commit skill. That audit checked concrete break scenarios and verified `gh`, `glab`, and GitHub license claims against live sources. It caught two genuine bugs that an ordinary read-through missed: a fabricated `isc` license key and incorrect `glab` flag names. This skill generalizes that process to any target.

## How it's different from a normal review

Two things set it apart:

1. **Concrete scenarios, not vague suggestions.** Every finding takes the shape "given this input or state, here's exactly what breaks and why" — not "this could be cleaner."
2. **A deliberate pass over dependencies.** Most bugs live in a target's own logic and get caught by ordinary review. With this skill, you also get an inventory of what the target *depends on* — libraries, CLI flags, APIs, service defaults, permissions, and other outside assumptions — with those claims checked against a live source. This is where high-value findings often appear, because outside behavior is easy to remember incorrectly and difficult to catch by reading the target alone. For paired documentation (a README and its SKILL.md, or docs and the code they describe), each file's claims about the other count as a dependency too, and established formatting conventions get checked for consistency across both, where one actually exists. When the target is headed to deployment, the dependency pass also covers rollback safety, dev/prod config parity, secrets handling, the stated compatibility baseline, and first-load/real-condition performance versus dev-only testing.

## Why not just `/code-review`?

Short version: Claude Code's built-in `/code-review` finds bugs and cleanup opportunities in a diff. This skill verifies claims against reality, on any target — a diff included, but not required.

Concretely:

- **Scope.** `/code-review` needs something to review — a current diff, a branch, a PR. This skill can point at a static file, a whole doc, or a config with nothing changed at all, and ask "is what this still says true."
- **What gets hunted.** `/code-review`'s job is bugs and cleanup *in code that changed*. This skill specifically hunts claims a target makes about something *outside itself* — a doc describing code, one file describing another, a comment citing a file that may no longer exist — verified against a live source instead of trusted from memory. That's a different failure class than a diff review is built to see, not a narrower version of the same one.
- **Loop vs. pass.** This skill re-runs itself against its own fixes until a pass turns up nothing new (see "Using it" below). `/code-review`'s effort levels scale how much one pass covers, not a fix-then-reverify cycle.

Where it's honestly not better: pointed at a live diff, `/code-review` has more raw throughput for pure bug-hunting — parallel review agents, structured confidence scoring, direct PR-comment posting. That infrastructure isn't something this skill tries to match. The case for this skill being the more effective tool *overall* rests on territory `/code-review` doesn't reach at all: claims that are quietly wrong with no diff in sight, caught by actually checking them instead of trusting a target's own description of its dependencies. In this repo's own history, that's caught real bugs no diff review would have had a reason to go looking for — a fabricated license key and a wrong CLI flag (see "Where this came from" above), and, elsewhere, a doc citing a file that no longer exists.

## Using it

To invoke it say either of the two phrases "thought experiment" or "thot exp" (shortened form) — naming the target along with a goal. It never runs without both an explicit ask and a clear target.

Before a round starts, expect three onboarding questions asked together, once: a serious recommendation to commit or push any existing uncommitted changes first (skipped if the working tree's already clean) — a safety rail, since a clean checkpoint beforehand means the round can always be rolled back to it if something goes wrong; whether to run `/code-review` first if the target is diff-shaped — uncommitted work, a branch, a PR (see ["Why not just `/code-review`?"](#why-not-just-code-review) above), skipped for a non-diff target since there's nothing for it to review; and whether to run a final pass with a fresh subagent once this round reaches a clean state. Aside a blip or two (uncaught potential bugs but regularly catches others), no catastrophic changes were ever observed.

There is no fixed number of scenarios or passes. Expect a fresh reading of the target, a dependency inventory, concrete failure scenarios, live checks of outside claims, a one-time question on how to authorize fixes using four CRUD options — blanket, process (per round), file (per file), or every CRUD step (per edit); Read is always free, only Create/Update/Delete get gated, and blanket still pauses on anything genuinely surprising — fixes applied at that granularity, and a repeat audit until a pass turns up nothing new. If a subagent final pass was authorized at onboarding, it runs once the audit goes clean: a cold, minimal brief to a fresh subagent — the final state and the specific confirmed fixes, not this thread's own context — so it isn't re-checking its own work with its own blind spots. Anything it finds folds back into one more fix-and-reverify cycle before the report; a second clean subagent pass isn't required. Findings use pass/fail tags, blocking or non-blocking, detailed only where it's a confirmed failure or asked for. Every run closes with one consolidated summary — a section per target on a multi-target run, one plain verdict line on a single clean target.

## Related skills

- [Commit](../commit) — the skill an early audit of led to this one being generalized into its own tool.
- [Your Mother's Not Here](../your-mothers-not-here) — the same core discipline from a different angle: verify by content, not filename or age, before acting on anything irreversible.
- [Flexflow](../flexflow) — a rule file this skill gets run against directly, checking for redundancies, collisions, dangling cross-references, and stale claims any time the rules change.

## Disclaimer

Use these skills at your own risk. The repository owner provides them “as is,” without warranties, and is not liable for any loss, damage, claim, or consequence arising from their use, to the fullest extent permitted by law. You are responsible for reviewing outputs, commands, files, and results before relying on them.

## License

[MIT](../LICENSE)

---
[← back to Clod Code Agentic Skills](../README.md)
