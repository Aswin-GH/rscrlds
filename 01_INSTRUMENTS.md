# RSCRLDS — INSTRUMENTS
**Version:** 0.2 · **Status:** Draft
**Ref key:** Internal = `§` · This doc = `I§` · Foundation = `F§` · Schemas = `S§`

---

## How Scoring Works

Every review runs three layers, in order:

1. **Gates** — Binary pass/fail. If any gate fails, the review stops scoring and returns FAIL + gate violations. Fix gates first.
2. **Quadrant Scoring** — Four parallel reviewers, each scores their quadrant (25 points each, 100 total). Some criteria are **presence checks** (is it there?), others are **trace checks** (does the sequence hold?).
3. **Anti-Pattern Scan** — Independent check against §C below (derived from F§10). Each violation is flagged as a named defect.

**Scoring scale per criterion:** 0 = absent, 1 = weak, 2 = good, 3 = strong.

**Verdict bands:**
- **90-100:** Ship-ready. Accept.
- **75-89:** Upgradeable. Accept with noted improvements, or remediate.
- **50-74:** Rework. Specific defects listed. Re-review after fixes.
- **Below 50:** Redesign. Structural problems. Back to research.

---

# §M — MODULE RUBRIC

## §M.0 Module Gates

Binary. All must pass before quadrant scoring begins.

| # | Gate | Test | Foundation ref |
|---|------|------|----------------|
| G1 | **Singular or clustered LO** | Module has one specific, testable LO — or a tight cluster of immediately connected LOs | F§2.1 |
| G2 | **CPA trace exists** | At least one concrete → pictorial → abstract sequence is traceable through the module | F§2.2 |
| G3 | **Math Vault present** | ≥1 Math Vault trope | F§5.3 |
| G4 | **Exit Question present** | ≥1 Exit Question trope | F§5.3 |
| G5 | **Snapshot checkpoints** | ≥3 Snapshot tropes distributed as visual anchors across the module | F§5.3 |
| G6 | **Teacher self-sufficiency** | A substitute teacher can run this module using only on-screen content | F§7.1 |
| G7 | **No knowledge gaps** | Every concept used is either prerequisite-activated, taught here, or flagged as first encounter | F§5.5 |
| G8 | **Applet integration complete** | Every applet has context slide → placeholder → consolidation slide | F§7.3 |
| G9 | **Video integration complete** | Every video has context slide → placeholder → consolidation slide | F§7.4 |

---

## §M.1 Quadrant 1 — Pedagogy (25 points)

*Is the teaching sound? Does the module move the learner from not-knowing to mastery of the LO?*

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| P1 | **LO clarity & scope discipline** — LO is specific, testable, scoped. No creep. Prerequisites stated. LO cluster permitted if immediately connected. | Presence | Full LO with prerequisite chain | LO references prior Learn module(s) | 3 |
| P2 | **CPA progression** — Concrete → Pictorial → Abstract traceable in sequence. Procedure emerges from concept. | TRACE | Full CPA required. Concrete dominant early. | Brief CPA recap. Pictorial-abstract dominant. | 4 |
| P3 | **Variation & example design** — Examples vary systematically (one dimension at a time). Non-examples included. Multiple representations used. | Presence + TRACE | ≥2 examples in Teach, ≥3 in Practice sections | ≥4 varied practice problems spanning contexts | 3 |
| P4 | **Misconception defense** — Anticipated misconceptions addressed through non-examples, Math Trap, or designed interactions. Not discovered in production. | Presence | Proactive: Math Trap if major misconception exists | Revealed through varied problem types | 3 |
| P5 | **TGAR rhythm** — Teach → Get examples → Ask practice → Review cycle traceable per major idea. | TRACE | Full TGAR with emphasis on Teach + Get | Full TGAR with emphasis on Ask practice | 4 |
| P6 | **Concept before procedure** — Students understand WHY before learning HOW. Naming comes last. | TRACE | Mandatory: concept foundation before any symbolic work | Brief recap of concept, then procedural fluency | 3 |
| P7 | **Curriculum alignment** — Module maps to target curriculum standards. Chapter position justified. Cross-curricular connections noted where natural. | Presence | Full mapping to standards | Inherits from Learn module + own mapping | 3 |
| P8 | **Explore before explain** — Discovery or inquiry before direct instruction where applicable. | Presence | Strongly expected | Optional (may go direct to practice) | 2 |

**Quadrant 1 total: 25 points**

---

## §M.2 Quadrant 2 — Instructional Design (25 points)

*Is the flow right? Does the difficulty build? Is cognitive load managed?*

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| D1 | **Slide-to-slide continuity** — Every transition is explicit. Student knows why slide N+1 follows N. No jumps. | TRACE | Section transitions explicit (Activate → Teach → Practice → Consolidate) | Transitions between problem sets explicit | 4 |
| D2 | **Difficulty gradation** — Direct application → variation → combination → transfer. Entry task achievable, ceiling matches content type. | TRACE | Caps at direct variation | Reaches combination and transfer | 4 |
| D3 | **Cognitive load per screen** — One new idea per slide. Essential information only. No decorative clutter. Working memory ≤4 items. | Presence | Strict: one concept per slide | May combine practiced concepts | 3 |
| D4 | **Scaffolding arc** — Fully worked → partially worked → guided → independent. Scaffolds fade as competence builds. | TRACE | Full arc required | Abbreviated: brief worked example → independent | 4 |
| D5 | **Knowledge state management** — Entry state explicit (what students know). Exit state explicit (what they now know). Handoff to next module clear. | Presence | Entry from prerequisites, exit to Practice module | Entry from Learn module, exit to next chapter topic | 3 |
| D6 | **Pacing & time design** — Time budget realistic. Thinking time after questions. No rushed sections. TGAR segments fit within allocated time. | Presence | Emphasis on Teach time (longer exposition) | Emphasis on Ask time (longer practice) | 3 |
| D7 | **Trope placement & sequencing** — Tropes appear at pedagogically optimal moments. Reveal sequences build (setup → reveal → explanation). Trope icons visually present. | TRACE | Full sequencing: Snapshot early, Vault after understanding, Trap when misconception | Vault for rule recording, Exit Question checks fluency | 4 |

**Quadrant 2 total: 25 points**

---

## §M.3 Quadrant 3 — Experience (25 points)

*Is it engaging? Is the visual design serving learning? Can the teacher facilitate effectively?*

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| X1 | **Visual model accuracy** — Diagrams mathematically accurate. Visual models match CPA phase. Consistent across module. | Presence | Models progress C → P → A across slides | Models consistent with Learn module representations | 5 |
| X2 | **Layout & visual hierarchy** — Key concept prominent. White space purposeful. Color semantic (F§4.1). Typography readable. Trope icons present and identifiable. | Presence | Same standard | Same standard | 3 |
| X3 | **Teacher facilitation cues** — Every slide has: what to say, what to watch for, when to pause, how to transition. Brief, scannable, actionable. | Presence | Full facilitation for concept building | Facilitation for practice management and error handling | 6 |
| X4 | **Shout Out Loud moments** — Class energy and vocalization present where engagement is possible. | Presence | Expected at key "aha" moments | Expected at fluency milestones | 2 |
| X5 | **Applet/Video context quality** — Context slides set up WHY, WHAT to watch for, and discussion prompt. Consolidation reconnects to module. All four facilitation zones present. | Presence | Required for all embedded assets | Required for all embedded assets | 5 |
| X6 | **Multiple representations** — Same idea shown visual + symbolic + textual. At least two modalities. | Presence | Required: ≥2 representation types | Required: ≥2, may emphasize symbolic | 2 |
| X7 | **Student agency** — Students have meaningful choice or control within activities. Choices matter to learning. | Presence | Expected in guided exploration | Expected in practice selection | 2 |

**Quadrant 3 total: 25 points**

---

## §M.4 Quadrant 4 — Accessibility (25 points)

*Is it inclusive? Does language serve learning? Will it work across geographies?*

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| L1 | **Vocabulary discipline** — Key terms introduced explicitly, bolded, defined on slide. Consistent throughout. No synonym drift. Progressive formalization (informal → visual → formal → symbol). | TRACE | Full formalization sequence | Formal terms used consistently from start | 4 |
| L2 | **Age-appropriate language** — Sentence complexity matches grade. Short and concrete for young learners. Technical vocabulary earned, not assumed. | Presence | Same standard | Same standard | 3 |
| L3 | **Geographic viability** — Notation matches target geography. Currency, measurement, conventions authentic. Terms survive translation. | Presence | Same standard | Same standard | 3 |
| L4 | **Growth mindset voice** — Effort over ability. No fixed-ability framing. Wrong answers are learning, not failure. | Presence | Same standard | Same standard | 3 |
| L5 | **Context relevance & equity** — Examples reflect students' lives and cultures. Substantive, not tokenized. Diverse without stereotyping. | Presence | Same standard | Same standard | 3 |
| L6 | **Accessibility** — Multiple means of representation (text + visuals). Color not sole indicator. Contrast sufficient. Readable fonts. | Presence | Same standard | Same standard | 3 |
| L7 | **Translation survivability** — No wordplay, idioms, culture-locked humor. Text externalizable. | Presence | Same standard | Same standard | 3 |
| L8 | **Linguistic viability** — Vocabulary survives localization. Notation verified for target geography. No prohibited terms. | Presence | Same standard | Same standard | 3 |

**Quadrant 4 total: 25 points**

---

# §A — APPLET RUBRIC

## §A.0 Applet Gates

| # | Gate | Test | Foundation ref |
|---|------|------|----------------|
| G1 | **Clear LO** | Applet has specific, testable LO scoped narrower than (or equal to) module LO | F§2.1 |
| G2 | **Six-stage progression traceable** | Explore → Guided Manipulation → Pattern Recognition → Articulation → Application → Consolidation sequence present | F§6.2 |
| G3 | **Every interaction serves thinking** | No interaction completable without concept-linked thought (no robot-completable sequences) | F§3.1 |
| G4 | **Concept before procedure** | Learner understands WHY before learning HOW | F§2.2 |
| G5 | **State machine readable** | Developer can build applet from storyboard alone without calling designer | F§6.3 |
| G6 | **Facilitation cues present** | Teacher-facing guidance present on screens | F§7.1 |
| G7 | **Screen zones present** | Every interactive screen has all three layers: action instruction + scaffolding text + dev notes | F§6.4 |

---

## §A.1 Quadrant 1 — Pedagogy (25 points)

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| P1 | **LO alignment & scope** — LO atomic, maps to module LO, no extraneous features. | Presence | Tight: one discrete concept | May address fluency across concept | 3 |
| P2 | **Six-stage progression** — Full Explore → Guided Manipulation → Pattern Recognition → Articulation → Application → Consolidation sequence. | TRACE | All 6 stages required, exploration substantial | Stages may compress (brief explore, emphasis on application) | 5 |
| P3 | **CPA within applet** — Concrete interaction → pictorial transition → symbolic representation. At least 2 representation types. | TRACE | Full CPA expected | Pictorial-to-symbolic dominant | 4 |
| P4 | **Misconception surfacing** — Wrong intuition elicited → learner acts on it → applet reveals failure → correct concept shown. | Presence | Strongly expected: designed misconception moments | Expected through error feedback on practice | 3 |
| P5 | **Variation discipline** — One variable changes at a time between examples. Invariant structure maintained. | TRACE | Required across exploration examples | Required across practice problem sets | 3 |
| P6 | **Concept anchoring** — WHY visible before HOW named. Articulation stage explicitly names pattern. | TRACE | Mandatory | Brief re-anchor before practice | 4 |
| P7 | **Inverse operations** — Both directions explored where conceptually central (addition/subtraction, multiplication/division). | Presence | Expected where applicable | Expected where applicable | 3 |

**Quadrant 1 total: 25 points**

---

## §A.2 Quadrant 2 — Instructional Design (25 points)

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| D1 | **Screen-to-screen continuity** — Every transition is logical. States flow without gaps. | TRACE | Full state progression visible | Practice set progression visible | 4 |
| D2 | **Difficulty gradation** — Entry interaction achievable, complexity builds incrementally, ceiling matches content type. | TRACE | Caps at guided application | Reaches combination and transfer | 4 |
| D3 | **Cognitive load per screen** — One interaction focus per screen. Essential elements only. | Presence | Strict | May layer practiced concepts | 3 |
| D4 | **Scaffolding withdrawal** — Heavy support early (guided manipulation), reduces through stages, absent at application. | TRACE | Full withdrawal arc | Brief scaffolding, faster withdrawal | 4 |
| D5 | **Meaningful segues** — Transitions between stages serve one instructional purpose: consolidation, misconception check, cognitive transition, diagnostic, or real-world anchor. | Presence | Expected between major stages | Lighter: between difficulty levels | 3 |
| D6 | **Pacing** — Thinking time between interactions. Wait time after reveals and feedback. Not rushed. | Presence | Generous thinking time | Brisker pacing, still with processing time | 3 |
| D7 | **Module integration** — Vocabulary matches module exactly. Notation consistent. Prerequisites explicit. Re-entry to module smooth. | Presence | Tight integration | Tight integration | 4 |

**Quadrant 2 total: 25 points**

---

## §A.3 Quadrant 3 — Experience (25 points)

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| X1 | **Interaction richness** — IAS archetype declared or identifiable. ≥2 distinct action types. Manipulation-rich, not click-to-advance. | Presence | Rich exploration interactions | Rich practice interactions | 4 |
| X2 | **Feedback design** — Specific, diagnostic, immediate (<1s). Misconceptions get targeted response. Partial correctness acknowledged. No penalty for attempts. | Presence | Coaching: "You found that..." | Efficiency: "Check your..." | 4 |
| X3 | **Visual model fidelity** — Models mathematically accurate. Consistent across screens. Match module representations. | Presence | Same standard | Same standard | 3 |
| X4 | **Animation as operation** — Movement, splitting, scaling performs the concept. Transition speed appropriate (300-500ms standard, 1000-2000ms complex). | Presence | Strongly expected | Expected where steps involve transformation | 3 |
| X5 | **Affordance clarity** — Tappable looks tappable. Draggable looks draggable. Input fields visible. Interactive elements have orange accent. | Presence | Same standard | Same standard | 3 |
| X6 | **Facilitation cues** — Teacher knows: what students are doing, what to watch for, when to pause for discussion, how to handle common errors. | Presence | Full facilitation for guided exploration | Facilitation for monitoring and error correction | 4 |
| X7 | **Sound & celebration** — Audio feedback purposeful (rising tones for correct, descending for incorrect). Celebration tied to mastery milestones, not clicks. | Presence | Expected | Expected | 2 |
| X8 | **Delight serves learning** — Engaging without distracting. Visual emphasis at aha moments. No gratuitous animation. | Presence | Same standard | Same standard | 2 |

**Quadrant 3 total: 25 points**

---

## §A.4 Quadrant 4 — Accessibility (25 points)

| # | Criterion | Type | Learn | Practice | Max |
|---|-----------|------|-------|----------|-----|
| L1 | **Vocabulary consistency with module** — Exact same terms, exact same notation. No stylistic drift. | Presence | Same standard | Same standard | 4 |
| L2 | **Action instruction clarity** — Explicit what-to-do text present on every interactive screen. Clear, direct ("Tap the button," "Drag the circle to rotate"). Necessary for teacher training and runtime ease. | Presence | Same standard | Same standard | 3 |
| L3 | **Scaffolding text present** — Reasoning guidance alongside action instruction. "Think about what stays the same," "Notice which groups are equal." Turns mechanical action into thinking action. Action without scaffolding = anti-pattern. | Presence | Guides discovery | Guides self-correction | 3 |
| L3b | **Dev notes completeness** — Distinct typesetting. Describes interaction mechanics, animation behavior, state transitions. Developer can build from notes alone. | Presence | Same standard | Same standard | 3 |
| L4 | **Geographic viability** — Notation, currency, conventions match target geography. Culturally authentic contexts. | Presence | Same standard | Same standard | 3 |
| L5 | **Touch target & ergonomics** — Interactive elements effortless to activate. Learner never thinks about the interface. | Presence | Same standard | Same standard | 3 |
| L6 | **Accessibility** — Contrast sufficient. Color not sole indicator. Readable typography. Multiple means of interaction where possible. | Presence | Same standard | Same standard | 3 |
| L7 | **Age-appropriate design** — K-5: characters/mascots acceptable. 6-8+: math speaks for itself. Visual abstraction matches learner maturity. | Presence | Same standard | Same standard | 2 |
| L8 | **Translation survivability** — No hardcoded text. No idioms. No culture-locked content. | Presence | Same standard | Same standard | 1 |

**Quadrant 4 total: 25 points**

---

> **Index note.** §M and §A are content-named sections (Module rubric, Applet rubric). §C–§E are sequential shared tools. §F is reserved. §G holds structural templates for the build workflow.

---

# §C — ANTI-PATTERN CHECKLIST

*Operationalized from F§10. Foundation carries the philosophical rationale; this section carries the scoring tests.*

Run independently. Each violation is a named defect.

**Shared (Module + Applet):**

| Anti-Pattern | Test |
|---|---|
| **Abstract-first** | Does any section/stage start with formula/symbol before concept is grounded? |
| **Storytelling exceeds learning** | Does narrative/story consume attention without advancing the LO? |
| **Undisciplined variation** | Do examples change >1 dimension simultaneously without purpose? |

**Applet-specific (in addition to shared):**

| Anti-Pattern | Test |
|---|---|
| **Click-to-reveal** | Does any interaction merely reveal content that could be a next screen? |
| **Feedback inflation** | Does "Great job!" (or equivalent) appear without earned mastery? |
| **Dead clicks** | Does any interactive element produce no visible response? |
| **Decorative interaction** | Can any interaction be removed without changing understanding? Includes MCQs where distractors don't encode meaningful misconceptions. |
| **Scaffolding lock-in** | Does support persist past the point where learner demonstrates competence? |
| **Action without reasoning** | Does the screen have action instruction but no scaffolding text guiding what to think about? |

---

# §D — TRACE SCORING GUIDE

Trace criteria check whether a **sequence** holds across the content, not just whether an element exists. Scoring a trace means walking the content in order and checking: does step N lead logically to step N+1?

**How to score a trace:**

| Score | Meaning |
|---|---|
| 0 | Sequence absent or unrecognizable |
| 1 | Sequence partially present but broken (steps skipped, order violated, gaps) |
| 2 | Sequence present and mostly correct (minor gaps or one inversion, overall direction clear) |
| 3 | Sequence complete, correctly ordered, smooth transitions between steps |
| 4 | (For 4-point traces) Sequence complete AND each step explicitly bridges to the next with on-screen justification |
| 5 | (For 5-point traces) Sequence complete, bridged, AND each stage is substantial with clear pedagogical intent |

**Traces in this system:**

| Trace | What the sequence is | Where scored |
|---|---|---|
| CPA progression | Concrete → Pictorial → Abstract | Module P2, Applet P3 |
| TGAR rhythm | Teach → Get examples → Ask practice → Review (per idea) | Module P5 |
| Difficulty gradation | Direct application → variation → combination → transfer | Module D2, Applet D2 |
| Scaffolding arc | Fully worked → partially worked → guided → independent | Module D4, Applet D4 |
| Concept before procedure | WHY before HOW, naming last | Module P6, Applet P6 |
| Vocabulary formalization | Informal → visual → formal term → symbol | Module L1 |
| Six-stage applet progression | Explore → Guided Manipulation → Pattern Recognition → Articulation → Application → Consolidation | Applet P2 |
| Slide/screen continuity | Each screen follows logically from the previous | Module D1, Applet D1 |
| Trope sequencing | Tropes placed at pedagogically optimal moments in correct order | Module D7 |

---

# §E — RECOMMENDATION PROTOCOL

Every scorer produces recommendations alongside scores. The rule: **every deduction comes with a prescription.** If a criterion scores below max, the reviewer must say what specific change would close the gap.

Recommendations are **not templates.** Free text, visual descriptions, sketches-in-words, and rough alternatives are all valid. The goal is actionable direction, not rigid conformity.

**Confidence required on prescriptive fields.** Confidence tags apply wherever the system recommends one path among viable alternatives: recommendations (all quadrants), Path to 100 items, visual model options, blueprint slide/screen sequence entries, trope placements, applet placement recommendations, IAS archetypes, and interaction patterns. Scale: **high** (strong research/landscape evidence, cross-curricular support, or clear pedagogical principle), **medium** (reasonable inference, some evidence, plausible alternatives exist), or **low** (exploratory suggestion, limited evidence, author's judgment may be better). Alternatives are listed for medium and low. Confidence does NOT apply to factual classifications (IAS/CATF cognitive-action mapping), raw rubric scores, or descriptive fields. The build workflow uses confidence to decide what to incorporate automatically (high), what to offer as options (medium), and what to preserve as the author's original (low).

**Grounding escape hatch.** Scorers work from the rubric + research brief — Foundation is not loaded at scoring time. If a scorer cannot ground a recommendation from these sources alone, they tag it `[needs-grounding: F§X.Y]` with the Foundation section they believe applies. The compile step passes this tag through mechanically into the review output. The tag signals to the human reader (and to the build workflow, which can do a targeted Foundation lookup) that this recommendation has weaker grounding than others. Most recommendations will never need this — the research brief carries Foundation principles in topic-specific form.

**Source attribution required.** Every recommendation must be traceable. If it references a visual model, interaction pattern, or approach from the research brief or interactive landscape — cite the source (e.g., "area model from PhET Fraction Matcher" or "scaffolding withdrawal pattern from research brief §Misconception Inventory"). If the recommendation is the scorer's own reasoning, state the rationale (e.g., "students at this grade struggle with part-whole when pieces are unequal — area model makes inequality visible"). No unsourced assertions.

## §E.1 Recommendation Types

Each recommendation is one of five operations:

| Operation | Meaning | Example |
|---|---|---|
| **DELETE** | Remove this element — it hurts more than it helps | "Delete slide 7 — the analogy confuses more than it clarifies" |
| **INSERT** | Add something that's missing | "Insert a concrete manipulative before slide 8 — students need physical grounding before the number line" |
| **EDIT** | Change what's there — wording, sequence, timing, visual | "Edit slide 12: replace the formula-first opening with the visual pattern students just built" |
| **REPLACE** | Swap one approach for a better alternative | "Replace the MCQ on screen 4 with tap-on-visual-area — students should point to the fraction, not read options" |
| **ADD** | Layer something additional onto what exists | "Add a Math Trap after slide 9 — the ½ vs ⅓ size misconception is undefended" |

## §E.2 Module Recommendation Categories

Each module scorer documents recommendations within their quadrant. Up to 3 per category unless more are critical.

**Pedagogy scorer (P):**
- Trope alternatives — additions (up to 3) and replacements (up to 3). Which trope, where, why.
- Misconception defense — missing Math Traps, unaddressed misconceptions from research brief, alternative surfacing strategies
- CPA phase gaps — missing concrete/pictorial/abstract stages, where to insert them
- Example alternatives — better examples, missing non-examples, contexts that would strengthen variation
- Explore-before-explain opportunities — where inquiry could replace direct instruction

**Instructional Design scorer (D):**
- Slide structural changes — DELETE, INSERT, MERGE, SPLIT, REORDER with slide numbers and rationale
- Scaffolding adjustments — where to add/remove worked examples, where to withdraw support earlier/later
- Pacing notes — where thinking time is needed, which sections are rushed, time budget adjustments
- Difficulty recalibration — where the gradient jumps or flatlines, what level to insert/remove

**Experience scorer (X):**
- Visual model alternatives — different representations that would serve the concept better, with description of what the model looks like
- Facilitation cue rewrites — specific replacement text for teacher notes that are vague or missing
- Shout Out Loud placement — where class energy moments belong, what students would say/do
- Applet/video context improvements — what the context slide should set up, what the consolidation should revisit

**Accessibility scorer (L):**
- Vocabulary corrections — exact current term → replacement term, with slide reference
- Geographic adaptations — notation, currency, measurement, convention changes needed per target geography
- Translation risk flags — specific phrases that won't survive translation, with suggested rewording
- Language simplification — sentences that are too complex for grade level, with simpler alternatives

## §E.3 Applet Recommendation Categories

**Pedagogy scorer (P):**
- Interaction type alternatives — for each screen, up to 2 alternative interaction approaches (e.g., "direct manipulation instead of MCQ", "drag-to-sort instead of tap-to-select") with rationale
- Probing question alternatives — better questions that surface thinking, with the misconception they target
- Stage resequencing — if the six-stage progression would work better in a different arrangement
- Misconception surfacing — alternative approaches to elicit and reveal wrong intuitions
- Inverse operation additions — where both directions should be explored

**Instructional Design scorer (D):**
- Screen structural changes — DELETE, INSERT, MERGE, SPLIT, REORDER with screen numbers
- Scaffolding withdrawal points — where support should drop off, what to remove at each stage
- Segue redesign — what each transition between stages should accomplish, alternative segue types
- Difficulty recalibration — where the interaction complexity jumps or flatlines

**Experience scorer (X):**
- IAS archetype alternatives — different interaction archetypes that could serve the concept, with description of how they'd work
- Feedback redesign — specific replacement text for feedback that's too generic or inflated, what diagnostic information to include
- Animation timing — where animation is too fast/slow, what speed serves comprehension
- Affordance fixes — what interactive elements should look/feel like, how to signal tappability/draggability

**Accessibility scorer (L):**
- Action instruction rewrites — clearer verbs, more explicit directions, with screen reference
- Scaffolding text alternatives — replacement reasoning prompts ("think about what stays the same" instead of "notice the pattern")
- Dev notes completeness — what's missing for the developer to build without calling the designer
- Screen zone fixes — where the three layers (action instruction, scaffolding text, dev notes) are incomplete or blurred

## §E.4 Anti-Pattern Recommendations

For each flagged anti-pattern, the scanner documents:
- The specific location (slide/screen number)
- What the anti-pattern looks like here (free text description)
- A concrete fix — not just "remove the anti-pattern" but what to do instead

## §E.5 Path to 100

The compile step assembles all scorer recommendations into a **Path to 100** section at the end of the review output. The compiler's job here is mechanical: collect, sort, group, sum. The analytical work was done by each scorer within their quadrant.

Assembly rules:
- Collect all recommendations from all four quadrants + anti-pattern fixes
- Sort by recoverable points (highest first)
- Group by operation type (DELETE → INSERT → EDIT → REPLACE → ADD)
- Each item shows: operation, location, what to do, which criterion it addresses, points recoverable, **confidence** (high/medium/low), alternatives (if medium/low)
- State total recoverable points
- State high-confidence recoverable points separately (the "guaranteed floor" if only high-confidence changes are applied)

The Path to 100 is the actionable repair plan. A designer should be able to read it top-to-bottom and execute every fix without re-reading the full review.

Output format defined in S§2 (Schemas).

---

# §G — STRUCTURAL TEMPLATES

*Operationalized from F§7.2 and F§6.4. Foundation carries the philosophical rationale (why these zones exist); this section carries the full definitions for content generation.*

Build workflow steps need structural templates that define *what zones exist* and *what goes in each zone*. Listed here so that build steps reference Instruments only.

## §G.1 Module Facilitation Zones

Every module slide includes four facilitation zones (from F§7.2):

- **What to say** — Exact wording the teacher can read aloud.
- **What to watch for** — Expected student behaviors, common struggles.
- **When to pause** — Thinking time, discussion moments.
- **How to transition** — "Now we know X. Let's apply it to Y."

Cues are brief (1-2 sentences), visually distinct, and actionable. A substitute teacher who has never seen this module should run it successfully using only on-screen content.

## §G.2 Applet Screen Zones

Every applet screen has three distinct text layers (from F§6.4):

- **Action instruction** — Bottom of screen. Explicit what-to-do: "Tap the button," "Drag the highlighted circle to rotate the object." Clear, direct, necessary for teacher training and runtime usability.
- **Scaffolding text** — On screen, visually distinct from action instruction. Guides reasoning alongside the action: "Think about what stays the same when you rotate," "Notice which groups have equal numbers." Turns mechanical action into thinking action.
- **Dev notes** — Distinct typesetting (e.g., monospace, bordered). Describes the interaction and animation mechanics so a developer can build the screen as a state. Animation IS the math operation — when an element moves, splits, or scales, it performs the concept.

All three are required. Action instruction without scaffolding text produces mechanical interaction. Scaffolding text without action instruction produces confusion. Dev notes absent or ambiguous = storyboard fails the state-machine test.
