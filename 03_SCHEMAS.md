# RSCRLDS — SCHEMAS

**Version:** 0.1 · **Status:** Draft
**Ref key:** Internal = `§` · This doc = `S§` · Foundation = `F§` · Instruments = `I§`

Data contracts for every file the system produces. Each schema defines the required sections and fields. Implementations produce files conforming to these schemas. Workflows reference schemas as `S§1`, `S§2`, `S§3`.

---

# §1 — RESEARCH OUTPUT

Three levels of research output. Each inherits from the level above.

## §1.1 Chapter-Level Research

**Files:** `chapter/output/research/LO_BRIEF.md`, `chapter/output/research/RESEARCH_BRIEF.md`

### LO_BRIEF.md


| Section                  | Contents                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chapter LO(s)**        | One or more learning objectives for the chapter. Each specific, testable. If clustered, immediate connection stated.                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Grade band**           | Target grade range.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Prerequisite chain**   | What students must know before this chapter. Ordered by dependency.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Module sequence**      | Three parts: (a) **Sequence as-is** — modules in order, each tagged Learn or Practice, each with a one-line LO preview. Source noted ("from subfolders", "from chapter scope", or "recommended"). (b) **Prerequisite chain validation** — for each module, does its assumed knowledge come from a prior module? Is every Practice preceded by its Learn? States "holds" or flags each break with reason. (c) **Reorder recommendation** — if chain breaks, suggested reorder with rationale. If chain holds, states "no reorder needed." |
| **Curriculum alignment** | Mapping to ≥5 curricula (Kurikulum Merdeka, CCSS, Singapore, UK, CBSE). Standard codes + strand names.                                                                                                                                                                                                                                                                                                                                                                                                                                   |


### RESEARCH_BRIEF.md


| Section                          | Contents                                                                                                                                                                                                                                                                                                                                                              |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Misconception inventory**      | ≥3 misconceptions per LO. Each: description, severity (high/medium/low), research source, recommended surfacing strategy.                                                                                                                                                                                                                                             |
| **Visual model recommendations** | Which representations work for this topic (area model, number line, bar diagram, etc.). Why each fits. Progression order if applicable. **Confidence** per model: high / medium / low, with one-line rationale (e.g., "high — area model is the standard primary representation for fractions across 4+ curricula" or "medium — number line works but requires prerequisite understanding of equal partitioning"). |
| **Interactive landscape**        | For each relevant interactive found (GeoGebra, Desmos, PhET, Khan, Mathigon, others): link, what it teaches, what it does well, what it misses or gets wrong, what RSCRLDS can learn from it. Not exhaustive — top 3–5 most relevant per LO. Prioritize interactives that model visual representations or interaction patterns the chapter could adopt or improve on. |
| **IAS/CATF mapping**             | Which cognitive actions (Observe, Manipulate, Translate, Discriminate, Generate, Verify) apply. Which interaction patterns fit. Rationale grounded in research or landscape evidence.                                                                                                                                                                                                                                       |
| **Cross-curricular analysis**    | How different curricula sequence and scaffold this concept. Where they agree, where they diverge.                                                                                                                                                                                                                                                                     |


---

## §1.2 Module-Level Research

**Files:** `module/output/research/LO_BRIEF.md`, `module/output/research/RESEARCH_BRIEF.md`, `module/output/research/IDEAL_MODULE_BLUEPRINT.md`

Module-level research files contain **all sections from the chapter-level schema** (§1.1), narrowed to this module's LO scope. When chapter research exists, module research inherits and filters it. When chapter research is absent, module research is fully standalone — it covers the same ground (misconception inventory, visual models, interactive landscape, IAS/CATF, cross-curricular analysis) scoped to the module's LO. The sections below are **in addition to** the full base schema.

### LO_BRIEF.md (module-specific sections)


| Section                  | Contents                                                                                        |
| ------------------------ | ----------------------------------------------------------------------------------------------- |
| **Content type**         | Learn or Practice.                                                                              |
| **Module prerequisites** | What prior modules in this chapter teach. Not chapter prerequisites — module-to-module handoff. |
| **Inheritance note**     | References chapter LO_BRIEF if available. States what was narrowed.                             |


### RESEARCH_BRIEF.md (module-specific sections)


| Section                              | Contents                                                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| **Filtered misconception inventory** | Only misconceptions relevant to this module's LO. Inherited from chapter if available, otherwise standalone. |
| **Filtered visual models**           | Only models relevant to this module's LO.                                                                    |
| **Module-specific IAS/CATF**         | Narrowed to interactions applicable in this module. Inherits from chapter; may adjust based on module-specific scope.                                                          |
| **Inheritance note**                 | Which chapter research sections were narrowed from.                                                          |


### IDEAL_MODULE_BLUEPRINT.md

System-generated during module review research phase (Workflow 2 step A3b). Describes what an ideal module looks like for this module's specific LO. Built from the module RESEARCH_BRIEF (which inherits the chapter evidence base). Scorers use this as the reference against which the user-submitted module PPT is evaluated.


| Section                             | Contents                                                                                                                                                                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Module LO reference**             | This module's specific LO. Back-reference to module LO_BRIEF.md.                                                                                                                                                                           |
| **Recommended slide sequence**      | Ordered list of slides with pedagogical intent per slide. Each slide: purpose (teach / worked example / guided practice / review), what concept it advances, which trope it uses (if any). Follows TGAR rhythm per F§5.2. **Confidence** per slide: high / medium / low — indicates how certain the system is that this slide belongs at this position with this purpose. Low-confidence slides flag where the author’s original sequencing may be superior.                  |
| **Visual model options**            | Multiple visual models that serve this LO (e.g., area model, number line, bar diagram). For each: description, why it fits, when to use it in the sequence, progression order if applicable. Minimum 2 options with comparative rationale. **Confidence** per model: high / medium / low, with reasoning (research evidence, curricular prevalence, landscape precedent). The build workflow selects high-confidence models by default; medium-confidence alternatives are offered as options. |
| **CPA progression map**             | How the module should move from concrete → pictorial → abstract. Which slides are C, which are P, which are A. Transition points identified.                                                                                               |
| **Trope placement**                 | Where each required trope (Snapshot ≥3, Math Vault ≥1, Exit Question ≥1) should appear. Where optional tropes (Math Trap, Shout Out Loud, Math Twist, Math World) would add value and why. **Confidence** per optional trope placement: high / medium / low. Required tropes are always high confidence (they must exist); optional trope placements carry confidence based on how strongly the research supports their inclusion at that specific point.                                                 |
| **Misconception handling strategy** | Per misconception from research: which slide addresses it, how (non-example, Math Trap, designed contrast), expected student error, correction approach.                                                                                   |
| **Facilitation cue outline**            | Per key slide: what the teacher should say, what to watch for, when to pause. Lightweight — not full script, just intent.                                                                                                                                                                                                                          |
| **Applet placement recommendations**   | Which concepts in this module need interactive treatment. For each recommended applet: purpose (what concept it deepens), LO scope (narrower than module LO), where in the slide sequence it belongs (after which slide, why), recommended interaction archetype (drag, tap, slider, etc.), and what the applet should achieve that the static slides cannot. **Confidence** per recommended applet: high / medium / low, with rationale. Used as input to Workflow 3 step A2b when generating the applet-specific ideal screen sequence. |


---

## §1.3 Applet-Level Research

**File:** `module/output/research/APPLET_[N]_RESEARCH.md`


| Section                               | Contents                                                                                                                                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Applet LO**                         | Scoped to applet. References module LO.                                                                                                                                                           |
| **IAS archetype**                     | Best interaction archetype for this concept. Rationale. **Confidence**: high / medium / low. If not high, list 1–2 alternative archetypes with their own confidence and comparative rationale.                                                                                                                                           |
| **CATF mapping**                      | Cognitive actions this applet targets.                                                                                                                                                            |
| **Interaction patterns**              | Specific patterns that fit (drag-to-match, tap-on-visual, slider-to-explore, etc.). Why each serves learning. **Confidence** per pattern: high / medium / low. Alternatives listed for medium/low patterns.                                                                                     |
| **Misconception surfacing sequences** | How the applet should elicit wrong intuition → reveal failure → show correct concept. Specific to this applet's interaction mode.                                                                 |
| **Ideal screen sequence**             | Built during applet review (Workflow 3 step A2b) from the module IDEAL_MODULE_BLUEPRINT's applet placement recommendations + interaction research from step A2. Specific to this applet's LO: recommended screens mapped to six-stage progression, interaction mode per screen (with **confidence**: high / medium / low and alternatives for medium/low), scaffolding withdrawal plan, misconception surfacing sequences, visual model choices. The reference against which the storyboard is scored. |
| **Inheritance note**                  | Which module research sections were narrowed from.                                                                                                                                                |


---

# §2 — REVIEW OUTPUT

**Files:** `module/output/reviews/MODULE_REVIEW.md`, `module/output/reviews/APPLET_[N]_REVIEW.md`

Both module and applet reviews share the same structure. Differences noted where applicable.


| Section                           | Contents                                                                                                                                                                                                                                                                                                                                                  |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Header**                        | Module/applet name, file path, content type (Learn/Practice), LO, date, verdict band.                                                                                                                                                                                                                                                                     |
| **Gate report**                   | Pass/fail table. Each gate: number, name, result, note if failed. If any gate fails, remaining sections below are absent — review stops here.                                                                                                                                                                                                             |
| **Pedagogy (P)**                  | Score table: criterion number, name, score, max, note. Note explains why this score (what's present, what's missing, what's weak).                                                                                                                                                                                                                        |
| **Pedagogy recommendations**      | Per criterion below max: operation (DELETE/INSERT/EDIT/REPLACE/ADD), location (slide/screen #), what to do, source or reasoning (cited from research brief/interactive landscape, or scorer's rationale), points recoverable, **confidence** (high/medium/low), alternatives (if medium/low). Optional `[needs-grounding: F§X.Y]` tag if scorer cannot ground recommendation from rubric + research alone (per I§E). Free text. Visual descriptions welcome. Per I§E.2 (module) or I§E.3 (applet).                                               |
| **Instructional Design (D)**      | Score table + notes. Same format as Pedagogy.                                                                                                                                                                                                                                                                                                             |
| **ID recommendations**            | Same format as Pedagogy recommendations.                                                                                                                                                                                                                                                                                                                  |
| **Experience (X)**                | Score table + notes. Same format.                                                                                                                                                                                                                                                                                                                         |
| **Experience recommendations**    | Same format.                                                                                                                                                                                                                                                                                                                                              |
| **Accessibility (L)**             | Score table + notes. Same format.                                                                                                                                                                                                                                                                                                                         |
| **Accessibility recommendations** | Same format.                                                                                                                                                                                                                                                                                                                                              |
| **Anti-pattern defects**          | Table: anti-pattern name, location (slide/screen #), description (free text), concrete fix (free text). Per I§E.4.                                                                                                                                                                                                                                        |
| **Total**                         | Sum of P + D + X + L. Verdict band (Ship-ready / Upgradeable / Rework / Redesign).                                                                                                                                                                                                                                                                        |
| **Slide/screen annotations**      | Per-slide or per-screen inline comments. Each: slide/screen number, comment.                                                                                                                                                                                                                                                                              |
| **Applet summary list**           | (Module reviews only.) Per applet: name, LO, interaction type, one-line takeaway. Source: applet extract pass or existing applet review.                                                                                                                                                                                                                  |
| **Path to 100**                   | All recommendations from all quadrants + anti-pattern fixes, assembled into one list. Sorted by recoverable points (highest first). Grouped by operation type (DELETE → INSERT → EDIT → REPLACE → ADD). Each item: operation, location, what to do, source or reasoning, which criterion, points recoverable, **confidence** (high/medium/low), alternatives (if medium/low), `[needs-grounding]` tag if present. Total recoverable points stated. High-confidence recoverable points stated separately. Per I§E.5. |
| **Execution summary**             | Total LLM calls made, total tokens consumed (input + output), wall-clock time.                                                                                                                                                                                                                                                                            |


---

# §3 — KNOWLEDGE TRACE

**File:** `chapter/output/KNOWLEDGE_TRACE.md` (standalone fallback: `module/output/reviews/KNOWLEDGE_TRACE.md`)

A single file for the entire chapter. Entries are tagged by module sequence number. Appended to by each module compile and applet compile as reviews complete.


| Entry type       | Tag format                    | Contents                                                                                                                                                                                                                                 |
| ---------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Module entry** | `[M##]` (e.g., `[M01]`)       | Concepts introduced (term + slide where first taught). Concepts assumed (term + slide where used without teaching). Vocabulary introduced (term + slide). Gaps (concept used before taught, or assumed without prerequisite activation). |
| **Applet entry** | `[M##:A#]` (e.g., `[M01:A1]`) | Interaction patterns used. Misconceptions surfaced (which ones, how). Concepts reinforced (which module concepts the applet deepens).                                                                                                    |


**Ordering:** Entries appear in the order reviews complete. Within a module, module entry comes first, followed by applet entries.

**Batch usage:** Workflow 4 cross-batch analysis reads this file directly. No aggregation step needed.

---

# §4 — BATCH SUMMARY

**File:** `chapter/output/BATCH_SUMMARY.md`


| Section                          | Contents                                                                                                                   |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Per-module verdict table**     | Module name, content type, total score, verdict band, gate pass/fail. One row per module.                                  |
| **Per-applet verdict table**     | Applet name, parent module, total score, verdict band, gate pass/fail. One row per applet.                                 |
| **Cross-batch patterns**         | Recurring defects across modules (same anti-pattern, same weak criterion). Consistent strengths.                           |
| **Chapter progression analysis** | Does difficulty build across modules? Is CPA progression visible at chapter level? Vocabulary consistency between modules. |
| **Knowledge trace analysis**     | Summary of gaps from §3: concepts assumed before taught, vocabulary drift, missing prerequisite activations.               |
| **Recommended action sequence**  | Which module to fix first, second, third. Rationale (dependency order, highest impact, gate failures first).               |


---

# §5 — APPLET EXTRACT (working artifact)

**File:** `module/working/applet-extract-[name].md`

Not a deliverable. System-managed intermediate artifact used during module review.


| Field                    | Contents                                                                    |
| ------------------------ | --------------------------------------------------------------------------- |
| **Applet name**          | File name of the storyboard PPT.                                            |
| **Applet LO**            | One-line learning objective.                                                |
| **Key interaction type** | Primary interaction mode (drag, tap, slider, draw, etc.).                   |
| **One-line takeaway**    | What the applet achieves for the module's learning flow.                    |
| **Source**               | "Extracted from storyboard" or "Pulled from existing APPLET_[N]_REVIEW.md". |


---

# §6 — RENDER OUTPUT

**Files:** `module/output/reviews/MODULE_REVIEW.html` + `MODULE_REVIEW.html_assets/`, `module/output/reviews/APPLET_[N]_REVIEW.html` + `APPLET_[N]_REVIEW.html_assets/`

Interactive HTML companion to a review markdown. HTML file with inline CSS/JS. Slide/screen thumbnails stored as JPEGs in a sibling `_assets/` folder and referenced via relative paths — keeps the HTML lightweight and thumbnails independently inspectable. Produced by Workflow 5 (§9).

### Structure


| Section                      | Contents                                                                                                                                                                                                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Verdict banner**           | Module/applet name, total score, verdict band (color-coded: green/yellow/orange/red), content type tag, LO, date. Always visible at top.                                                                                                                                                               |
| **Gate report**              | Collapsible. Pass/fail table with color indicators. If any gate failed: prominently displayed as blocking, remaining sections shown greyed out.                                                                                                                                                        |
| **Quadrant score cards**     | Four cards (P, D, X, L) side by side. Each shows: quadrant score / max, bar visualization, expand to see per-criterion breakdown with notes.                                                                                                                                                           |
| **Slide/screen gallery**     | Thumbnail grid of every slide/screen from the source PPT. Each thumbnail is clickable → expands to show: (a) full-size image, (b) all annotations for this slide from the review, (c) visual overlay markers for defects and recommendations, (d) blurb connecting score rationale to what's visible.  |
| **Recommendations by slide** | Click a slide thumbnail → overlay panel shows all recommendations targeting that slide: operation tag (DELETE/INSERT/EDIT/REPLACE/ADD), which criterion, points recoverable, blurb. Color-coded by operation type.                                                                                     |
| **Anti-pattern defects**     | Collapsible. Each defect: name tag, slide thumbnail, description, concrete fix. Filterable by anti-pattern name.                                                                                                                                                                                       |
| **Path to 100**              | Visual repair plan. Each item: operation tag, slide thumbnail (before state), caption explaining what to change and why (LLM-generated blurb), criterion source, points recoverable. Sorted by recoverable points. Groupable by operation type or by slide. Running total of recoverable points shown. |
| **Tag filters**              | Persistent filter bar. Filter by: quadrant (P/D/X/L), operation type, slide number, severity (high/medium/low based on points recoverable). Filters apply across all sections simultaneously.                                                                                                          |
| **Execution summary**        | Collapsible footer. LLM calls, tokens, wall-clock time (from the review), plus render-specific stats (thumbnails extracted, blurbs generated).                                                                                                                                                         |


### Thumbnail spec


| Property      | Value                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------- |
| **Format**    | JPEG, 85% quality                                                                                     |
| **Size**      | 800px wide, proportional height                                                                       |
| **Storage**   | Sibling `_assets/` folder (e.g., `MODULE_REVIEW.html_assets/slide-01.jpg`). Referenced via relative path in HTML. |
| **Source**    | Extracted from source PPT via python-pptx                                                             |
| **Naming**    | Indexed by slide/screen number (slide-01.jpg, slide-02.jpg, …)                                        |
| **Fallback**  | If extraction fails for a slide: placeholder image with slide number and "thumbnail unavailable" text |


### Blurb spec


| Property       | Value                                                                                                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Length**     | 1–2 sentences per slide annotation. 1–3 sentences per Path to 100 caption.                                                                                             |
| **Grounding**  | References research findings (if research files available) or scorer rationale (if not).                                                                               |
| **Tone**       | Actionable, specific, visual. "Slide 4 uses an area model but switches to a number line on slide 5 without bridging the representations." Not "This slide has issues." |
| **Generation** | [LLM] — the only token-consuming step in the render workflow.                                                                                                          |


---

# §7 — BUILD OUTPUT

**Files:** `module/output/build/REVISED_MODULE.pptx`, `module/output/build/REVISED_APPLET_[N].pptx`

Revised PPTs built from the ideal blueprint spine, incorporating high-confidence recommendations and mining the original PPT for reusable author elements. Produced by Workflow 6 (§10).

### Module PPT structure

Each slide in the revised module PPT corresponds to one entry in the ideal blueprint's recommended slide sequence. Modules are static — no animation.

| Slide zone | Contents |
| --- | --- |
| **Title** | Slide purpose label (e.g., "Teach — Part-whole relationship"), trope icon if applicable (Snapshot, Math Vault, Exit Question, Math Trap, etc.) |
| **Body** | Content that advances the LO for this slide. Examples, visual model descriptions, worked problems, practice items — whatever the blueprint specified. Reusable author elements incorporated where they serve the blueprint's intent. |
| **Visual model description** | (Where applicable.) Precise text description of the intended visual: what the model looks like, what's labeled, what relationships are shown, how it connects to the CPA phase. Detailed enough for a designer to execute without further briefing. |
| **Speaker notes** | Full facilitation cues: what to say, what to watch for, when to pause, how to transition to next slide. Medium-confidence alternatives noted where relevant (e.g., "Alternative: use bar diagram instead of area model here — see RESEARCH_BRIEF visual models section"). |

### Applet PPT structure

Each slide in the revised applet storyboard corresponds to one screen in the ideal screen sequence. Three-zone layout per I§G.2.

| Screen zone | Position | Contents |
| --- | --- | --- |
| **Visual area** | Main canvas | Dev notes as text annotations: animation cues (precise timing, easing, visual description of what moves and how), state transitions, interaction mechanics, visual model description. These are textual — not rendered graphics (visual rendering gated for future). |
| **Control / scaffolding area** | Below or beside visual | Scaffolding text: reasoning guidance for the student. What to think about during this interaction. May also appear in visual area if spatially relevant to the interaction. |
| **Action instruction** | Bottom bar | What the student does. Clear, direct verbs. One instruction per screen. |
| **Speaker notes** | PPT notes pane | Facilitation cues for teacher, medium-confidence alternatives, developer reference notes (interaction detail beyond what fits in visual area dev notes). |

### Animation cue spec (applet only)

| Property | Value |
| --- | --- |
| **Precision** | Describe the visual transformation in enough detail that a developer can implement without calling the designer. Not "animate the fraction" but "the whole rectangle splits into N equal vertical strips; each strip slides apart horizontally with 400ms ease-out; strips change fill to orange (#F97316) as they separate; strips snap to evenly-spaced positions on a horizontal grid below." |
| **Timing** | Specify duration and easing where relevant. Standard: 300–500ms for simple transitions, 1000–2000ms for complex conceptual animations. |
| **Triggers** | What user action initiates the animation (tap, drag release, auto on screen load, after delay). |
| **States** | Before-state and after-state described. If the animation is reversible, describe both directions. |

### Confidence incorporation

| Confidence | Treatment in built PPT |
| --- | --- |
| **High** | Incorporated directly into slide/screen content. No annotation needed. |
| **Medium** | Incorporated as primary choice. Alternative noted in speaker notes with rationale. |
| **Low** | Not incorporated. Original author's approach preserved. Speaker notes flag: "Review suggestion (low confidence): [recommendation]. Author's original approach retained." |

