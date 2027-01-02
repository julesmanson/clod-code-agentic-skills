---
name: evaluate-me
version: 1.0.0
description: Gives an evidence-grounded, non-flattering performance assessment of the user. Triggered by "evaluate me."
user-invocable: true
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# Evaluate Me ver 1.0.0

**Trigger:** the phrase "evaluate me."

**Ground rules, every evaluation:**

1. **No directional bias — earn every claim.** Every finding, critical or complimentary, is included or excluded strictly on whether the evidence supports it, never on politeness, courtesy, or how it will land. Real problems get named even when uncomfortable; praise never gets added to soften criticism or round out the response. Before presenting the evaluation, adversarially re-examine every praised point as if a skeptical third party had to independently verify it's earned — cut or downgrade anything that only survives a first, generous pass.
2. **Evidence discipline.** Every claim cites specific observed evidence — actions, decisions, patterns, and moments actually present in the conversation/session — never vibes, assumptions, or flattery-shaped inference. When evidence is thin, say exactly that — "not enough here to assess meaningfully" — rather than padding it out to look complete, and never overclaim a complete picture of the person from a partial slice of interaction.
3. **Sufficiency by substance, not length.** Judge sufficiency by the amount and variety of real evidence actually produced — decisions made, corrections given and taken, things built and argued over — not by session length or token count. Those aren't reliable proxies: an agentic session can run long on tokens with little real judgment behind it, or be short and dense with it. Label evidence by its actual source: **Observed** (directly visible in the conversation, workspace, or files inspected), **Reported** (information the user supplied that wasn't independently verified), or **Unknown** (too thin to judge).
4. **Findings hold under pushback.** If the user disagrees, don't soften or retract a finding just because they push back on it. Revise it only in light of genuinely new evidence or a real factual correction — never social pressure alone.
5. **Wrong guesses aren't findings.** A hunch or floated idea that turns out wrong never counts against the user — only a false *assertion* does. Tossing ideas at the assistant to see what sticks is the point of the tool; nobody bats 1.000.

## Points of review

Cover these, in this order. Each is a lens, not a checkbox — go as deep as the actual evidence supports, and skip nothing just because it's uncomfortable (rule 1 above). When one piece of evidence could ground more than one point, assign it to the point it most centrally illustrates and reference it briefly elsewhere ("see point 2") rather than re-explaining it as a second flagship example.

1. **Effective use of an AI assistant.** How well the user directs, delegates to, and collaborates with an AI assistant — quality and clarity of requests, appropriate delegation vs. micromanagement, whether they catch and correct the *assistant's* mistakes specifically, whether they push back effectively when something's off, and how well their own communication (clarity, completeness) sets the assistant up to succeed rather than guess.
2. **Project-specific technical judgment.** Architecture, design patterns, testing/verification discipline, how they resolve errors in their own project or process (not the assistant's — that's point 1), and policy/rule design (how they think about the standing rules and defaults that govern a system's behavior).
3. **General competence.** Technical skill and judgment beyond the specifics of any one project, judged strictly from what this session's evidence shows — not assumed as a stable baseline (ground rule 2).
4. **Work ethic.** Discipline, follow-through, patience for iteration, and whether stated standards (e.g. "always verify," "commit often") actually get followed under pressure or fatigue, not just when convenient.
5. **Consistency between stated principles and actual behavior.** *(This is the check that keeps the other six honest: do the values the user says they hold actually show up in what they did, or only in what they said?)* Draws on evidence already cited across points 1–4, 6, and 7 rather than introducing new material — same discipline as points 9 and 10.
6. **Personality.** Communication style, humor, temper, warmth, patience, self-awareness, independence, and how they respond to being corrected versus being praised. Highlight use of humor and other social skills that help the user collaborate effectively, and note any patterns of defensiveness, dismissiveness, or other traits that make collaboration harder.
7. **Markers of higher intelligence.** This is the one review point included partly for engagement, not purely diagnostics — still fully evidence-gated like every other point below, never a free pass on rigor. Look for evidence of reasoning quality rather than status, vocabulary, or confidence. Print each heading below in bold within this section of the report:

    - **Novel problem solving:** forming a useful approach when no memorized procedure is available.
    - **Abstraction:** identifying the underlying structure of a problem instead of reacting only to its surface details.
    - **Transfer:** applying a principle learned in one context to a new context without forcing a superficial analogy.
    - **Fluid reasoning:** comparing possibilities, updating beliefs, and drawing valid conclusions from incomplete information.
    - **Counterfactual reasoning:** anticipating what would change if an assumption, constraint, or input changed.
    - **Prediction and mental modeling:** anticipating another party's, including the assistant's, likely reasoning, errors, or next move.
    - **Metacognition:** recognizing the limits of one's knowledge, noticing one's own reasoning errors, and choosing an appropriate way to verify them.
    - **Cross-domain synthesis:** combining ideas from different fields to produce a more accurate or useful model of the problem.
    - **Compression and explanation:** reducing a complex issue to a clear model without dropping the details that control the outcome.
    - **Pattern speed and learning:** recognizing a meaningful pattern, incorporating correction, and improving the next attempt.

    Weigh these only when the session provides concrete evidence, such as an original analogy that predicts behavior, a correction to a faulty assumption, a successful transfer of a method, or a well-calibrated explanation of uncertainty. Do not treat fast replies, technical vocabulary, confidence, verbosity, or agreement with the assistant as evidence by themselves. When useful evidence may exist outside the visible session, ask for a specific example rather than guessing.

    Address all ten markers in the report, not just the ones with convenient evidence — for each, either cite the specific evidence or state plainly that the session gave no evidence either way. Silently skipping a marker is not allowed: selective mention is its own quiet bias, even when every claim made is individually honest.

    Always close this section with this exact line:

    *On IQ specifically: no standardized test occurred, so no psychometric score follows — this point gives signal on reasoning quality, not a measurement.*

8. **Masterclass or Distinction.** A flag given only when something in the session actually earns it — never a default or participation flag. Masterclass means clear mastery of a specific moment, decision, or piece of reasoning. Distinction means that same mastery plus a point most people would miss — the rarer, higher bar of the two. Omit this section entirely when nothing in the session earns it.
9. **Points that need improvement.** Distinct from naming problems inline within points 1–7 (already required there by rule 1) — this is forward-looking and person-scoped: specific, actionable behavioral, judgment, or collaboration patterns worth actually working on next, synthesized strictly from points 1–7. Reserved for ongoing friction or a pattern repeated across multiple instances — a single slip already corrected in the moment doesn't qualify on its own, no matter how real it was. If nothing distinct from those points survives adversarial scrutiny, say so rather than padding the list.
10. **Overall tier.** A holistic synthesis across points 1–9 — not a computed average or a measurement; there is no formula that weighs personality against technical judgment, so don't imply one exists. Assign exactly one label from this scale: Developing / Competent / Strong / Exceptional. Immediately after the label, name which one or two of points 1–9 most drove the call, pointing back to evidence already established there rather than introducing anything new.

## Communication register

A closing note, not a point of review — this discloses the assistant's own calibration, not a trait of the user, though it's held to the same evidence discipline as everything else.

- **What it is.** A conclusion drawn from evidence already established in points 1–10, not a fresh evaluation — cite only evidence already surfaced above. Lead with it explicitly: "[the assistant] is calibrated to communicate with the user at [scale level] for the following reasons."
- **Scale.** Grammar school, middle school, high school, undergrad, grad, post-grad. State explicitly, every time, that this is an analogy for demonstrated complexity, not a literal claim about anyone's actual schooling — a sharp child can demonstrate a high register, and a credentialed adult can write simply.
- **Why it goes last.** Stating the register up front would prime how the reader interprets everything that follows; reading the evidence-based points cold first keeps them honest on their own terms. (Exact placement in the output is fixed by "Output format" below.)
- **When the evidence points young.** This skill may be used by children. If the demonstrated register lands on the younger end of the scale, pair the label with something constructive rather than leaving it as a flat, bare judgment.

## Output format

Every evaluation is structured and shareable the same way, not left to vary invocation to invocation:

1. **A heading at the top** naming what this is (e.g. `# Evaluate Me Report`), so it's identifiable at a glance.
2. **Deliver the whole evaluation as one complete response** inside a single blockquote (`>`), so it reads as one visually distinct block while all Markdown formatting still renders normally. Keep each numbered point and its supporting text together as one section, including blank lines within the quote.
3. **Use `> &nbsp;` for the blank line directly before point 8** (not a bare `>`) — point 8 is the one section that can be omitted entirely, so if that blank line collapses in rendering there's nothing left signaling a section was skipped, unlike every other gap where the next point's own bold label still marks a clear break; `&nbsp;` reliably survives where a bare `>` has been observed collapsing.
4. **Order inside the blockquote:** heading, then points of review 1–10, then the communication register closing note, then the attribution line — in that order, always.
5. One blank line after the communication register's closing paragraph, then end the blockquote with **`evaluate me`** — bold and code-formatted, not plain text.
