<img src="./clod-checklist.svg" width="560" height="400" alt="Clod, the blocky orange-headed cartoon character, grading a report with a red pen, most lines getting a plain checkmark, one rare line circled with a scribbled flick as a standout.">

# Evaluate Me ver 1.0.0

**Objective Self-Assessment** - [back to Clod Code Agentic Skills](../README.md)

**Evaluate Me** gives you a candid, evidence-based assessment of how you are working with an AI assistant and how you are handling a project. It is meant for useful self-review, not for reassurance, diagnosis, or a pretend psychological test.

The skill is model-agnostic and can be adapted to other AI models or coding assistants with minimal changes. The complete operating definition is in [`SKILL.md`](./SKILL.md).

## What repeated use gets you

Repeated use compounds in two specific ways. Point 7 (Markers of higher intelligence) works as more than a compliment — when it cites a concrete instance of a reasoning move that actually worked, that's externally-validated proof a specific technique is available to you, which you can then deliberately reach for again in a different situation instead of waiting for it to happen by accident. And the effect of repeated evaluations isn't behavior redirection — if your overall direction is already sound, nothing here should point you somewhere new. It's convergence: each pass narrows the gap between where you are and a goal that was never moving, so the corrections should get smaller and less frequent the more this gets used, not pile up into an ever-growing list.

A few other effects worth naming. The Observed/Reported/Unknown evidence labeling is itself a transferable habit — running your own work through that same three-way split, even outside a formal evaluation, is a useful self-audit reflex on its own. The fixed ten-point structure, repeated the same way every time, also makes change visible across sessions rather than each evaluation existing in isolation — a point that was Unknown becomes Observed, or a pattern flagged once stops recurring. And because point 8 is explicitly gated to require an ongoing or repeated pattern rather than a single already-corrected slip, it protects against overreacting to one rough day as if it were a standing weakness.

## How to use it

Ask explicitly with the phrase `evaluate me`. That exact phrase is the trigger — no inferred equivalents.

The more real work available to inspect, the more useful the result will be. You can ask for an evaluation based on a conversation, a workspace, a project, a completed task, or a combination of those sources.

You can also provide context that is not visible in the current session. The report will identify that context as information you supplied rather than information that was independently checked.

## What you should expect

The report is direct. It names strengths only when the available evidence supports them, and it names weaknesses without softening them merely to be pleasant. It also says when there is not enough evidence to judge something.

A guess or floated idea that turns out wrong is never treated as a finding against you — only a false assertion is. Testing ideas against the assistant to see what sticks is expected, not penalized.

The report distinguishes among:

- **Observed:** directly visible in the conversation, workspace, or files that were inspected.
- **Reported:** information you supplied that was not independently visible.
- **Unknown:** an area for which the available evidence is too thin.

A short, evidence-light session is judged as exactly that, not stretched into more than it shows. A dense session with real decisions and corrections can be more informative than a long session with little meaningful work.

## What the report covers

Every report works through up to ten areas, in this order — point 8 is conditional and can be absent, see its own description below:

1. **Effective use of an AI assistant.** How clearly you communicate, delegate, review, correct, and push back.
2. **Project-specific technical judgment.** Architecture, design choices, verification, error handling, risk, and governing rules.
3. **General competence.** What technical skill and judgment can reasonably be inferred beyond one narrow task.
4. **Work ethic.** Discipline, follow-through, iteration, and behavior when work becomes tiring or difficult.
5. **Consistency between principles and behavior.** Whether the values and standards you state appear in your actual decisions and actions.
6. **Personality.** Communication style, humor, temper, warmth, patience, self-awareness, independence, and response to correction or praise. Includes highlighting humor and other social skills that help collaboration, and noting any defensiveness, dismissiveness, or other friction points.
7. **Markers of higher intelligence.** Evidence of reasoning quality rather than status, vocabulary, or confidence. This includes:

    - **Novel problem solving:** forming a useful approach when no memorized procedure is available.
    - **Abstraction:** identifying the underlying structure of a problem instead of reacting only to surface details.
    - **Transfer:** applying a principle learned in one context to a new context without forcing a superficial analogy.
    - **Fluid reasoning:** comparing possibilities, updating beliefs, and drawing valid conclusions from incomplete information.
    - **Counterfactual reasoning:** anticipating what would change if an assumption, constraint, or input changed.
    - **Prediction and mental modeling:** anticipating another party's, including the assistant's, likely reasoning, errors, or next move.
    - **Metacognition:** recognizing the limits of your knowledge, noticing reasoning errors, and choosing an appropriate way to verify them.
    - **Cross-domain synthesis:** combining ideas from different fields to produce a more accurate or useful model of the problem.
    - **Compression and explanation:** reducing a complex issue to a clear model without dropping details that control the outcome.
    - **Pattern speed and learning:** recognizing meaningful patterns, incorporating correction, and improving the next attempt.

   You should expect this section to rely on concrete evidence rather than fast replies, technical vocabulary, confidence, verbosity, or agreement with the assistant. When the available material is too thin, the report will identify that limitation instead of guessing, and may ask you for a specific example. This section is not an IQ score.
8. **Masterclass or Distinction.** A flag given only when something in the session actually earns it, never a default or participation flag. Masterclass means clear mastery of a specific moment, decision, or piece of reasoning; Distinction means that same mastery plus a point most people would miss — the rarer, higher bar of the two.
9. **Points that need improvement.** Person-scoped, forward-looking behavioral or judgment patterns synthesized from points 1-7.
10. **Overall tier.** A holistic synthesis across all nine points above, not a computed average or a formula-driven score. You get one label from a small qualitative scale - Developing, Competent, Strong, or Exceptional - plus a sentence naming which point or two most drove the call.

## The communication register

The report closes with a communication-register note: not a fresh test, but a direct read of the complexity you and the assistant were actually operating at across the session, using only evidence already established in the ten points above. It states which register the assistant is calibrated to write to you at, and names the specific evidence behind that call.

The scale runs from grammar school through post-grad. This is only an analogy for demonstrated complexity - not a claim about your actual schooling, credentials, or intelligence. A sharp child can demonstrate a high register, and a credentialed adult can write simply.

Because this skill may be used by children, a register landing on the younger end of the scale is paired with something constructive rather than left as a flat, bare judgment.

## Report format

The complete evaluation arrives as one visually distinct block — a Markdown blockquote — so headings, bold text, and bullets render normally instead of showing as raw markup. Each numbered review point stays together with its supporting text. It contains:

1. A heading naming what this is (e.g. `# Evaluate Me Report`)
2. Up to ten review areas, in order (point 8 appears only when earned)
3. The communication-register note
4. The final `evaluate me` attribution

## Known limitations

- Attribution of who raised a given point can blur across a long conversation, in either direction - a point you raised may get recast as a shortcoming rather than credited as your contribution, or a point the AI supplied may get credited to you as something you originated. Caught and corrected multiple times across real use.

Worth spot-checking any attribution call against the actual transcript rather than trusting it by default. This section reflects one person's ongoing observation, not a formal audit - treat it as a starting calibration, not an exhaustive list.

## What it is not

`evaluate me` does not provide an IQ score, a clinical diagnosis, or a complete personality profile. It does not pretend that a thin session is a complete history. It does not require a personal toy project to follow production-level process, and it does not treat one universal risk model as appropriate for every person or project.

It is also not a replacement for feedback from people who have actually worked with you over time. It is a structured reading of the evidence made available to the AI assistant at the time of the request.

## Portability

The behavioral instructions are written in ordinary Markdown and are not tied to one AI brand. If you adapt the skill elsewhere, keep its evidence standard, ten-part review order, communication-register note, blockquote output format, and final `evaluate me` attribution. Platform-specific metadata such as `user-invocable` and `allowed-tools` may need to be changed.

## Related skills

- [Autonomon](../autonomon) — contains several personal workflow fixes, including how generated files are handled and how concise responses stay.
- [Adjudicate Me](../adjudicate-me) — the content-scoped counterpart: judges one specific public post or comment against a security-clearance/perception standard, rather than the user's overall collaboration across a session.
- [Don't Flatter Me](../dont-flatter-me) — a standing calibration rule this skill's own assessment is also subject to, guarding against unearned praise specifically.

## Disclaimer

Use these skills at your own risk. The repository owner provides them "as is," without warranties, and is not liable for any loss, damage, claim, or consequence arising from their use, to the fullest extent permitted by law. You are responsible for reviewing outputs, commands, files, and results before relying on them.

## License

[MIT](../LICENSE)

---

[Back to Clod Code Agentic Skills](../README.md) | [Read the operating definition](./SKILL.md)
