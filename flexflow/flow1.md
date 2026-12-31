---
name: flexflow
version: 1.1.0-beta
description: CAD-style relations for hand-authoring SVG flowchart, UML/class, communication and sequence diagrams — every placement is a named relation, every size and gap a hoisted constant. Use before hand-authoring any such SVG diagram, or when "flexflow" is named to review existing diagram work.
user-invocable: true
---

# Flexflow ver 1.1.0 beta

**Trigger:** before hand-authoring a new SVG flowchart, UML/class, communication or sequence diagram — read before building starts, not fetched only on request. Also by name ("flexflow") to re-apply or review these relations against existing diagram work.

A placement language for SVG diagrams — every placement decision reduces to a named relation instead of a typed-in coordinate, the same discipline a CAD sketch uses; sizes and gaps hoist to single-source-of-truth constants instead of getting re-chosen box by box. Not one-shot: expect iterative refinement through further prompts as a diagram takes shape, built up in passes like any hand-authored work.

**Safety rail:** first time touching a given file, recommend a commit first so the round is rollback-safe. If declined, ask whether to make a working copy instead — user's call either way.

## Defaults

Starting values for a new diagram. Item 0 covers how to hold them, item 7 when to depart. Reach for these first; override only when content demands it.

Geometry:
- Base block **B = 240×150** — 16:10, whole-number midpoints and thirds.
- Leader spacing **S = 50** — minimum between parallel leaders.
- Edge clearance **C = S/2 = 25** — leader to a parallel block edge.
- Inter-block gap **G = 2C = 50** — fits exactly one leader on its centerline; widen by S for each additional leader routed through it.
- Minimum leader length **Lmin = 50**.
- Split-connector bubble radius **r = 8**.

Theme:
- Title 11.5px bold monospace, ink. Content 9px sans-serif, muted. Multi-column content 8px (item 4).
- Stroke 1.5, corner radius 6, one arrowhead marker 8×6.
- Colors: ink `#1F2328`, muted `#6E7781`, ok `#1A7F37`, warn `#BC4C00`. Fills are `none` or the page background — never counted as a color.

Box anatomy (item 4):
- Padding **P = 12**, divider-to-first-row **D = 16**, row pitch **R = 14**, bottom padding = R.

Labels (item 6, item 5g):
- Visible clearance **Lh = 14** (horizontal lines), **Lv = 12** (vertical lines), **Ls = 6** (sequence calls).
- Baseline offsets derive from font size *fs*: above = Lh + 0.22·fs, below = Lh + 0.72·fs, rounded to whole px → 16/21 at 9px, 16/20 at 8px.

## 0. Hoist constants

Declare once, reference everywhere, like a linked stylesheet — tweak here, never restate elsewhere.

SVG attributes can't reference variables, so the declaration is made enforceable two ways:
- **Constants header (required).** Every diagram opens with an XML comment listing each constant it uses, its value, any derived values (G = 2C, grown block sizes), and an item-7 reason for every override. Every coordinate in the body must trace to header values through a named relation (item 1) — a number the header can't explain is a defect.
- **Check pass (required).** Item 9, run before every hand-off.
- **Generator (optional).** When hand derivation gets error-prone (roughly 8+ blocks, or a rework that moves many), generate the SVG from a short script whose constants are the header.

Geometry:
- **0.G-a Base block** — one size and ratio per diagram. Every block uses it exactly, growing only along the axis its content needs — x and y grow independently, never both by default.
- **0.G-b Leader spacing S and edge clearance C** — one value each, held between every pair of parallel leaders (S) and between a leader and a parallel block edge (C).
- **0.G-c Inter-block gap G** — one value between every sibling pair in a row or column (Equal, 1e), the same role CSS flexbox's `gap` plays. A gap that carries n leaders widens to n·S.
- **0.G-d Minimum leader length** — held by every leader: direct, mediated, split-connector stub alike; shorter reads cramped.
- **0.G-e Bubble radius** — reused everywhere a split-connector bubble appears.

Theme:
- **0.T-a Type scale** — one title face/weight/color, one content face/weight/color.
- **0.T-b Stroke and corner** — one stroke width, one corner radius.
- **0.T-c Line style** — solid = direct, dashed = mediated.
- **0.T-d Four colors** — ink (structural/text), muted (secondary content, anything not owned by the system), ok and warn (branch outcomes). Values may change; a fifth color is an item-7 departure. Color never carries meaning alone: every ok/warn leader also carries a text label, so the diagram reads in grayscale and for color-blind readers.

## 1. Relations, not coordinates

Build placement from relations — SolidWorks's sketch-relation model — never typed coordinates. A relation determines the coordinate; never both.

- **1a Horizontal** — two or more points share y, with or without a drawn reference line — e.g. boxes centered on one shared centerline.
- **1b Vertical** — two or more points share x.
- **1c Coincident** — a point lies exactly on a line or another point — e.g. a leader endpoint on a wall.
- **1d Wall partition** — n leaders on one wall land at k/(n+1) of its length, k = 1…n; n = 1 is the midpoint. Spacing between them must be ≥ S and land on whole pixels; if not, grow the block along that wall (per 1f) to the next length that satisfies both — e.g. three leaders on a 150 wall need 200. No other entry or exit point exists.
- **1e Equal** — a gap, length, or radius matches its header value exactly, everywhere it recurs.
- **1f Fix** — a point or edge held in place; everything else grows or moves around it — an anchored box grows only from its unfixed edge.
- **1g Grouped** — this skill's own, not SolidWorks: an element sits where its connectors' combined length is shortest, not wherever first drawn (procedure in item 2).

Priority when relations compete, highest first:
1. Fix (1f) — anchors don't move.
2. Wall partition (1d) — never traded away.
3. Center — Horizontal, Vertical, or both; the diagram's most important symmetry.
4. Equal size — grow only the needed axis.
5. Grouped (1g).

Think CSS Flexbox for blocks, SolidWorks relations for leaders. Real builds produce exceptions — item 7.

## 2. Positions follow relations, not fiat

No position is final by default. Grouped pass:
1. For each block, find the move that most shortens its connectors' combined length.
2. Accept it only if total leader length drops and no higher-priority relation (item 1) breaks.
3. After an accepted move, recompute every leader and stub on the walls it touched and reverify 1d.
4. Stop after a full pass with no accepted move. Never return to a layout already rejected.

## 3. Diagram modes and their sizing behaviors

- **3a Structural/class** (divider + real content): size to content. Boxes in one row may differ in height.
- **3b Communication** (title only): holds B unmodified — title-only content never forces growth.
- **3c Sequence/lifeline** (time flows down the page): boxes along a lifeline size to their own label; the lifeline itself is a line, not a block. Anatomy in item 5.
- **3d Flowchart** (process flow): one flow direction per diagram, top-down or left-right.
  - Process step: B, sized like 3b.
  - Start/end: pill, width B, height B/2, corner radius = half its height.
  - Decision: diamond whose bounding box is B, condition inside. Its four vertices are its wall midpoints (1d). Entry at the upstream vertex; each exit labeled and colored per 0.T-d.
  - Forward edges run in the flow direction only — straight per 1a/1b.
  - Loop-back edges (against the flow): elbowed, routed outside the column on the side with no decision exits, at clearance C from the outermost block edge, entering the target's side wall per 1d. Several loop-backs on one side nest at spacing S. A loop-back never crosses a forward edge — split it (6f) instead.
  - Item 5b's time-flows-down rule is sequence-only; it doesn't govern loop-backs.

These are starting behaviors, not a ceiling. Uneven content and boxes needing more room than a neighbor are expected and handled case by case (item 7).

## 4. Box anatomy — structural/class diagrams

Rhythm from the box's top edge: P → title → divider → D → first content row → each further row at pitch R → bottom padding R. Outer padding P and divider gap D are independent values.

Growth follows Fix (1f): centerline members grow symmetrically about the shared center; a box fixed on one edge grows only from its unfixed edge.

Typography: title centered, bold, monospace, full contrast; content sans-serif, muted, left-aligned, indented left. Items are labeled, not numbered — real bullet characters, never 1/2/3. A sub-list heading matches its list's font, bold only. Multi-column boxes use the smaller content size.

Exception (item 7): a one-list box has no second column to indent against, so apply Vertical (1b) to the list instead — shared start-x found from the block's widest line, centered as a group; items stay left-aligned. Multi-column boxes keep their shared indent, since it aligns columns to each other. A one-item box skips list treatment entirely — no bullet, no indent — just the single line centered, like a title-only block's subtitle.

## 5. Sequence/lifeline anatomy

- **5a** One lifeline per participant, each a Vertical line (1b) running the diagram's full height; column headers above share a Horizontal relation (1a).
- **5b** Time flows down the page only — a call always arrives later (lower) than it left, never above.
- **5c** A call between two lifelines is horizontal or elbowed, never diagonal.
- **5d** A branching decision is a diamond, not a box; condition inside, each outcome leader in its own outcome color and label (0.T-d).
- **5e** An event and its payload sent as one package bundle into one bordered block instead of two labels, so "sent as one unit" reads visually, not just logically.
- **5f** A participant not owned by the system (a native platform object, an external service) gets the muted border, never ink.
- **5g** Call labels use clearance Ls — a different line type and purpose than item 6's Lh/Lv.

## 6. Lines, arrows, split connectors

Lines:
- **6a** One arrowhead marker per diagram.
- **6b** Line style follows 0.T-c, matched to the relationship's real nature — fix it once that's clear.
- **6c** Construction/composition edges: straight, Horizontal or Vertical, head-on, never diagonal. Injection/dependency edges: elbowed — two segments, each Horizontal or Vertical, meeting at a Coincident bend (1c), entering a side wall (never top or bottom) at its partition point (1d).
- **6d** Color encodes meaning only, never decoration.
- **6e** Every entry and exit point comes from 1d — never an arbitrary offset.

Split connectors — split a leader instead of letting it cross another:
- **6f** Matching labeled bubble pair (next unused letter, radius r), each with a stub into its own nearest wall. A stub may bend; the halves needn't match in length or shape, only style and label.
- **6g** Stub style follows direct/mediated.
- **6h** Every stub ends in an arrowhead, no exceptions — an asymmetric connector makes any omission ambiguous.
- **6i** Mirroring a connector's shape ≠ mirroring its arrow direction: the arrow goes on whichever end receives the relationship.

Labels:
- **6j** Once a diagram shows runtime communication, label every line — content font, clear of elements — with what passes along it; label a bare signal too ("no args").
- **6k** Event/payload placement is fixed: on a Horizontal line, event above, payload below; on a Vertical line, event left, payload right. A direct call with no event name still puts its arguments on the payload side. Prefer splitting a long label onto two lines over cramming one side.
- **6l** Horizontal-line clearance is measured to the visible glyph edge, not the baseline — SVG's `y` is the baseline, and cap height grows back toward the line on the below side. Use the derived offsets from Defaults (Lh + 0.22·fs above, Lh + 0.72·fs below), never per-string ascender/descender checks, which break the moment text changes.
- **6m** Vertical-line clearance is Lv, both sides — `text-anchor` fixes the horizontal edge exactly, so this case doesn't fight glyph geometry.

## 7. Rules can be broken — three bars

A departure is justified when:
- **7a** It doesn't break the contract.
- **7b** The reasoning is recorded in the constants header (item 0).
- **7c** It doesn't compromise clarity or safety.

The log answers "why does this look different."

## 8. Notes, captions, legends, prose

- **8a Note:** a real `<text>` element positioned from the diagram's outer frame (viewBox edge), not from any block, at fixed offsets; wraps naturally.
- **8b Caption:** "Figure N — Title"; longer explanation goes in body prose.
- **8c Legend:** only while a real distinction needs a key; drop it once moot.
- **8d Prose** precedes the diagram and establishes vocabulary; tabular data goes in prose as a table, never in the diagram.
- **8e Width:** a caption reads at the figure's own width, never a narrower fixed measure. Set the width rule where the figure's width is set, not as a second number that can drift.

## 9. Check pass

Run before every hand-off and after every revision round. Fix or log (item 7) every failure.

- [ ] Every body coordinate traces to the constants header through a named relation; no unexplained numbers.
- [ ] All coordinates are whole pixels.
- [ ] Every leader enters and exits per 1d; parallel leaders ≥ S apart; ≥ C from parallel block edges.
- [ ] Every leader and stub ≥ Lmin; no diagonals; no crossings (split connectors instead).
- [ ] Sibling gaps = G, widened by S per routed leader.
- [ ] One arrowhead marker; every split-connector stub ends in it.
- [ ] Four colors or fewer; every colored outcome also labeled.
- [ ] Labels sit at the derived offsets and overlap nothing.
- [ ] Every departure is logged in the header.
- [ ] Rendered and looked at — rasterize and view it. Passing numbers don't prove it reads.