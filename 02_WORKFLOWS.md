# RSCRLDS — WORKFLOWS

**Version:** 0.3 · **Status:** Draft
**Ref key:** Internal = `§` · Foundation = `F§` · Instruments = `I§` · Schemas = `S§`

---

## §1. Folder Convention

The system operates at two levels: **chapter** and **module**. A chapter contains modules. A module contains its PPTs, companion applet storyboards, video assets, working space, and all output.

### §1.1 Chapter-Level Structure

```
chapter-folder/
├── chapter-scope.md              ← topic scope, textbook excerpt, or chapter brief (user provides)
├── output/
│   ├── research/
│   │   ├── LO_BRIEF.md          ← chapter-level LO(s) + prerequisite chain
│   │   └── RESEARCH_BRIEF.md    ← chapter-level research (shared across modules)
│   ├── KNOWLEDGE_TRACE.md       ← chapter-level trace, entries tagged by module sequence
│   └── BATCH_SUMMARY.md         ← cross-module summary (references knowledge trace)
├── module-1/
│   └── ...                       ← (see module-level structure)
├── module-2/
│   └── ...
└── module-3/
    └── ...
```

### §1.2 Module-Level Structure

```
module-folder/
├── *.pptx                        ← module PPT(s)
├── applet-storyboards/           ← companion applet storyboard PPTs
│   ├── applet-1.pptx
│   └── applet-2.pptx
├── videos/                       ← video assets, links, transcripts, descriptions
│   ├── video-1-transcript.txt
│   └── video-links.md
├── working/                      ← intermediate artifacts (extracts, drafts, applet summaries)
│   └── ...                       ← system-managed, not user-facing
└── output/
    ├── research/
    │   ├── LO_BRIEF.md                    ← module-specific LO (narrower than chapter LO)
    │   ├── RESEARCH_BRIEF.md              ← module-specific research (inherits from chapter)
    │   ├── IDEAL_MODULE_BLUEPRINT.md      ← system-generated ideal module reference (from module research)
    │   ├── APPLET_1_RESEARCH.md           ← applet-specific research (inherits from module)
    │   └── APPLET_2_RESEARCH.md
    ├── build/                             ← revised PPTs (from build workflow)
    │   ├── REVISED_MODULE.pptx
    │   ├── REVISED_APPLET_1.pptx
    │   └── REVISED_APPLET_2.pptx
    └── reviews/
        ├── MODULE_REVIEW.md
        ├── MODULE_REVIEW.html            ← interactive visual companion (from render)
        ├── MODULE_REVIEW.html_assets/    ← slide thumbnails + any images the HTML references
        │   ├── slide-01.jpg
        │   ├── slide-02.jpg
        │   └── ...
        ├── APPLET_1_REVIEW.md
        ├── APPLET_1_REVIEW.html
        ├── APPLET_1_REVIEW.html_assets/
        │   └── ...
        ├── APPLET_2_REVIEW.md
        └── APPLET_2_REVIEW.html
```

### §1.3 Fully Expanded Example

```
grade-4-fractions/                          ← chapter folder
├── chapter-scope.md
├── output/
│   ├── research/
│   │   ├── LO_BRIEF.md
│   │   └── RESEARCH_BRIEF.md
│   ├── KNOWLEDGE_TRACE.md
│   └── BATCH_SUMMARY.md
├── 01-what-is-a-fraction/                  ← module (Learn)
│   ├── what-is-a-fraction.pptx
│   ├── applet-storyboards/
│   │   └── fraction-wall-explorer.pptx
│   ├── videos/
│   │   └── pizza-sharing-intro.md
│   ├── working/
│   │   └── applet-extract-fraction-wall.md
│   └── output/
│       ├── research/
│       │   ├── LO_BRIEF.md
│       │   ├── RESEARCH_BRIEF.md
│       │   ├── IDEAL_MODULE_BLUEPRINT.md
│       │   └── APPLET_1_RESEARCH.md
│       ├── build/
│       │   ├── REVISED_MODULE.pptx
│       │   └── REVISED_APPLET_1.pptx
│       └── reviews/
│           ├── MODULE_REVIEW.md
│           ├── MODULE_REVIEW.html
│           ├── MODULE_REVIEW.html_assets/
│           ├── APPLET_1_REVIEW.md
│           ├── APPLET_1_REVIEW.html
│           └── APPLET_1_REVIEW.html_assets/
├── 02-equivalent-fractions/                ← module (Learn)
│   ├── equivalent-fractions.pptx
│   ├── applet-storyboards/
│   │   ├── fraction-strip-matcher.pptx
│   │   └── number-line-equivalence.pptx
│   ├── working/
│   └── output/
│       ├── research/
│       │   ├── LO_BRIEF.md
│       │   ├── RESEARCH_BRIEF.md
│       │   ├── IDEAL_MODULE_BLUEPRINT.md
│       │   ├── APPLET_1_RESEARCH.md
│       │   └── APPLET_2_RESEARCH.md
│       ├── build/
│       │   ├── REVISED_MODULE.pptx
│       │   ├── REVISED_APPLET_1.pptx
│       │   └── REVISED_APPLET_2.pptx
│       └── reviews/
│           ├── MODULE_REVIEW.md
│           ├── MODULE_REVIEW.html
│           ├── MODULE_REVIEW.html_assets/
│           ├── APPLET_1_REVIEW.md
│           ├── APPLET_1_REVIEW.html
│           ├── APPLET_1_REVIEW.html_assets/
│           ├── APPLET_2_REVIEW.md
│           ├── APPLET_2_REVIEW.html
│           └── APPLET_2_REVIEW.html_assets/
└── 03-fraction-practice/                   ← module (Practice)
    ├── fraction-practice.pptx
    ├── working/
    └── output/
        ├── research/
        │   ├── LO_BRIEF.md
        │   └── RESEARCH_BRIEF.md
        ├── build/
        │   └── REVISED_MODULE.pptx
        └── reviews/
            ├── MODULE_REVIEW.md
            ├── MODULE_REVIEW.html
            └── MODULE_REVIEW.html_assets/
```

### §1.4 Rules

- **User provides one path.** Either a chapter folder or a module folder. The system detects which level by checking for module subfolders.
- **Output nests inside the folder it belongs to.** Module output inside the module. Chapter output inside the chapter. Never external.
- **Working/ is system-managed.** Intermediate artifacts (applet extracts, draft scores, partial research) land here. Not user-facing. Cleaned on `--force-*` runs.
- **Research inheritance.** Chapter → Module → Applet. Chapter research is the broad evidence base. Module research narrows it to the module's LO. Applet research narrows further to interaction-specific scope. Each level inherits from the one above and saves its own file. If a module is reviewed standalone (no chapter folder), module research is self-contained. If an applet has no module research, it flags.
- **Ideal blueprints.** Two-stage generation. (1) `IDEAL_MODULE_BLUEPRINT.md` is system-generated during the module review's research phase (Workflow 2 step A3b) from the module-level RESEARCH_BRIEF. It describes what an ideal module looks like for this module's LO: slide sequence, visual model options, CPA progression, trope placement, misconception handling — and includes **applet placement recommendations** identifying which concepts need interactive treatment and what each applet's purpose would be. (2) During applet review (Workflow 3 step A2b), the applet-specific ideal screen sequence is generated directly into `APPLET_[N]_RESEARCH.md`, drawing from the module blueprint's applet placement section and the module research. There is no standalone applet blueprint file — each applet's ideal lives inside its own research file. Module blueprint is the reference for module scoring; applet research (ideal screen sequence section) is the reference for applet scoring.
- **Knowledge trace is chapter-level.** A single `KNOWLEDGE_TRACE.md` lives at `chapter/output/`. Entries are tagged by module sequence number. Module compile and applet compile both write to this file. For standalone module reviews (no chapter folder), the trace is written to `module/output/reviews/KNOWLEDGE_TRACE.md` as fallback.
- **Detection logic.** Chapter folder = contains subdirectories with `.pptx` files. Module folder = contains `.pptx` files at root level.

---

## §2. Context Loading & Execution Type

Each workflow step declares which document sections it needs in the **Context** column (e.g., `F§2.1, I§M.1`). The executing skill loads ONLY the listed sections — nothing more. If the Context column says `—`, the step needs no document context (file operation or control flow only).

Every Action cell is prefixed with its execution type:

- `[LLM]` — Requires language model reasoning. Consumes tokens. Context sections are loaded into the prompt.
- `[CODE]` — Deterministic operation (file I/O, control flow, mechanical assembly). Zero token cost. Context references in the Action text (e.g., "per I§E.5") tell the implementer what rules to code against.

**Phase sequencing:** Phases within a workflow run sequentially (A → B → C → D). Steps within a phase marked as parallel may run concurrently.

---

## §3. Workflow 1 — Research Chapter

**Purpose:** Produce the chapter-level LO brief and research brief. This is the shared evidence base that all module and applet reviews inherit from.

**Trigger:** User provides a chapter folder with a chapter-scope.md (or textbook excerpt / topic description).

**Output:** `chapter/output/research/LO_BRIEF.md`, `chapter/output/research/RESEARCH_BRIEF.md` — per S§1.

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| 1 | [CODE] **File check.** Are chapter-scope.md (or equivalent input) and any existing output/research/ files present? If LO_BRIEF.md and RESEARCH_BRIEF.md both exist, skip unless `--force-research`. Also scan for existing module subfolders — their presence determines whether step 2 validates an existing sequence or recommends a new one. | — | Folder scan | Continue or skip; module subfolder list (if any) |
| 2 | [LLM] **Derive chapter LO.** Derive chapter-level LO(s). Validate against 5+ curricula. Identify full prerequisite chain, grade band. **Module sequence:** take existing order (from subfolders, or flow listed in chapter scope). Check against prerequisite chain — does each module's assumed knowledge come from a prior module? Is every Practice preceded by its Learn? Document: (a) sequence as-is, (b) prerequisite chain validation (holds, or breaks at which module with reason), (c) reorder recommendation if chain breaks. If no modules exist yet, recommend a decomposition from scratch. | F§2.1, F§5.1, F§6.1 | Chapter scope / textbook excerpt + module subfolder list | LO_BRIEF.md per S§1 |
| 3 | [LLM] **Deep research.** Cross-curricular analysis. Interactive landscape scan. Misconception research (≥3 per LO, severity rated). Visual model recommendations. IAS/CATF mapping. | F§2, F§3, F§4, F§9 | LO_BRIEF.md | RESEARCH_BRIEF.md per S§1 |
| 4 | [CODE] **Write.** Save to `chapter/output/research/`. | — | Both briefs | Files written |

---

## §4. Workflow 2 — Review Module

**Purpose:** Research and score a module PPT against the module rubric. Research is embedded as the first phase of review — not a separate workflow. Includes a lightweight applet extract pass for module context, then triggers full applet reviews.

**Trigger:** User says "review this module" or provides a module PPT path.

**Output:** `module/output/research/` (LO_BRIEF.md, RESEARCH_BRIEF.md, IDEAL_MODULE_BLUEPRINT.md), `module/output/reviews/MODULE_REVIEW.md` per S§2, appends to `chapter/output/KNOWLEDGE_TRACE.md` per S§3 (+ triggers Workflow 3 for each applet storyboard)

### Phase A — Research (embedded in review)

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| A1 | [CODE] **File check.** (a) Confirm module PPT exists. (b) Check `module/output/research/` — if LO_BRIEF and RESEARCH_BRIEF exist, skip to Phase B. (c) Check parent `chapter/output/research/` for chapter-level research to inherit from. | — | Folder scan | Continue research, or skip to Phase B, or inheritance base found |
| A2 | [LLM] **Derive module LO.** Module-specific LO (narrower than chapter LO if available). Content type (Learn/Practice). Prerequisites = what prior modules in this chapter teach. | F§2.1, F§5.1, F§6.1 | Module PPT + chapter LO_BRIEF (if available) | LO_BRIEF.md per S§1 |
| A3 | [LLM] **Module research.** If chapter RESEARCH_BRIEF exists: narrow it — filter misconceptions, models, and landscape to this module's LO scope. If not: full standalone research. Detailed pass contextual to module scope. | F§2, F§3, F§4, F§9 | LO_BRIEF.md + chapter RESEARCH_BRIEF (if available) | RESEARCH_BRIEF.md per S§1 |
| A3b | [LLM] **Build ideal module blueprint.** From module RESEARCH_BRIEF: construct `IDEAL_MODULE_BLUEPRINT.md` — the reference model of what a well-designed module looks like for this module's LO. Recommended slide sequence with pedagogical intent per slide, visual model options (multiple, with rationale), CPA progression map, trope placement, misconception handling strategy, facilitation cues. Also identifies **applet placement recommendations** — which concepts in this module need interactive treatment, what each applet's purpose and LO scope would be, where in the slide sequence applets belong. Per S§1. | F§2, F§3, F§4, F§5, F§6, F§9 | RESEARCH_BRIEF.md + LO_BRIEF.md | IDEAL_MODULE_BLUEPRINT.md per S§1 |
| A4 | [CODE] **Write.** Save to `module/output/research/`. | — | All research outputs | Files written |

### Phase B — Validate & Extract

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| B1 | [CODE] **Asset check.** (a) Scan for `applet-storyboards/*.pptx` — list found storyboards. (b) Scan for `videos/` — list found video assets. (c) Check module slides for applet/video placeholders. Flag any placeholder with no matching file. (d) Check `module/output/reviews/` for existing applet reviews — if found, their summaries feed module context. | — | Folder scan | Asset report: found storyboards, found videos, missing assets, existing applet review summaries |
| B2 | [CODE] **Pause if gaps.** If placeholders reference missing storyboards or videos, ask user for: file path, description, or confirmation to proceed without. Do not silently skip. | — | Asset report | User response or proceed signal |
| B3 | [LLM] **Applet extract pass.** For each storyboard in `applet-storyboards/`: quick read to extract (a) applet LO, (b) key interaction type, (c) one-line takeaway. If an existing applet review was found at B1d, pull the summary from there instead. Save extracts to `working/`. This feeds module context — it is NOT the detailed applet review. | — | Storyboard PPTs or existing applet review summaries | Applet summary list |

### Phase C — Score

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| C1 | [LLM] **Gate check.** Run G1–G9 binary gates from I§M.0. Any failure → stop scoring, return FAIL + gate violations. | I§M.0 | Module PPT + research brief | Gate pass/fail report |
| C2a | [LLM] **Score pedagogy.** Score P1–P8 from I§M.1. Uses research brief for curriculum alignment (P7) and misconception checking (P4). Per I§E: for each criterion below max, document recommendation (operation + location + what to do + points recoverable). | I§M.1, I§E | Module PPT + research brief + applet summaries | P scores + notes + recommendations |
| C2b | [LLM] **Score instructional design.** Score D1–D7 from I§M.2. Traces walk the slide deck in order. Per I§E: recommendations for each deduction. | I§M.2, I§E | Module PPT + research brief | D scores + notes + recommendations |
| C2c | [LLM] **Score experience.** Score X1–X7 from I§M.3. Checks visual models, facilitation cues, applet/video context quality. Vets the module PPT against the system-generated `IDEAL_MODULE_BLUEPRINT.md` — compares slide sequence, visual model choices, CPA progression, and trope placement against the research-derived ideal. Per I§E: recommendations for each deduction. | I§M.3, I§E | Module PPT + applet summaries + IDEAL_MODULE_BLUEPRINT.md | X scores + notes + recommendations |
| C2d | [LLM] **Score accessibility.** Score L1–L8 from I§M.4. Checks vocabulary, language, geography, translation. Per I§E: recommendations for each deduction. | I§M.4, I§E | Module PPT + research brief | L scores + notes + recommendations |
| C3 | [LLM] **Anti-pattern scan.** Run I§C shared anti-patterns against module. Flag each violation as named defect with slide reference + concrete fix per I§E.4. | I§C (shared only), I§E.4 | Module PPT | Anti-pattern defect list + fixes |

**Steps C2a–C2d run in parallel.** C3 runs in parallel with C2.

### Phase D — Compile & Dispatch

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| D1 | [CODE] **Compile review.** Merge gate report + four quadrant scores + anti-pattern defects. Calculate total. Assign verdict band. Write per-slide annotations. Assemble all scorer recommendations into **Path to 100** per I§E.5 — sort by recoverable points, group by operation type. Any `[needs-grounding]` tags pass through as-is. | I§E.5 | All scorer outputs | MODULE_REVIEW.md per S§2 |
| D2 | [LLM] **Write knowledge trace.** Append this module's contribution to `chapter/output/KNOWLEDGE_TRACE.md` per S§3, tagged with module sequence number: concepts introduced (slide refs), concepts assumed, vocabulary introduced, gaps found. Standalone fallback: `module/output/reviews/KNOWLEDGE_TRACE.md`. | — | Module PPT + research brief + scorer outputs | KNOWLEDGE_TRACE.md (appended) |
| D3 | [CODE] **Dispatch applet reviews.** For each storyboard in `applet-storyboards/`: trigger Workflow 3 with storyboard path + module research as inheritance base. | — | Storyboard list | Workflow 3 dispatch per applet |
| D4 | [CODE] **Prompt: render HTML?** Present verdict summary (score, band, recommendation count) and ask user: "Generate interactive HTML review?" If yes → trigger Workflow 5. If no → done. Render is never auto-triggered. | — | Review summary | User decision |

---

## §5. Workflow 3 — Review Applet

**Purpose:** Research and score an applet storyboard PPT against the applet rubric. Research is embedded as the first phase — focused on interaction-specific deep research, inheriting from the parent module's research.

**Trigger:** Dispatched from Workflow 2 step D3, or user says "review this storyboard" with a direct path.

**Output:** `module/output/research/APPLET_[N]_RESEARCH.md` per S§1, `module/output/reviews/APPLET_[N]_REVIEW.md` per S§2, appends to `chapter/output/KNOWLEDGE_TRACE.md` per S§3

### Phase A — Research (embedded in review)

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| A1 | [CODE] **File check.** (a) Confirm storyboard PPT exists. (b) Check `module/output/research/APPLET_[N]_RESEARCH.md` — if exists, skip to Phase B. (c) Check parent `module/output/research/RESEARCH_BRIEF.md` for module-level research — this is the inheritance base. If module research is missing, flag: applet review requires module research context. | — | Folder scan | Continue research, or skip to Phase B, or flag |
| A2 | [LLM] **Interaction research.** From module RESEARCH_BRIEF: extract and deepen the interaction-specific research for this applet's LO. Identify: best IAS archetype, CATF mapping, interaction patterns that fit this specific concept, misconception surfacing sequences. Localized to applet scope. | F§2, F§3, F§6, F§9 | Storyboard PPT + module RESEARCH_BRIEF | Applet research fields per S§1 (all sections except Ideal screen sequence) |
| A2b | [LLM] **Build ideal screen sequence.** Using the applet placement recommendations from `IDEAL_MODULE_BLUEPRINT.md` (which identified this applet's purpose and LO scope) plus the interaction research from A2, construct the ideal screen sequence for THIS specific applet. Recommended screens mapped to six-stage progression, interaction mode per screen, scaffolding withdrawal plan, misconception surfacing sequences, visual model choices. This is the reference against which the storyboard is scored. Saved as the "Ideal screen sequence" section within APPLET_[N]_RESEARCH.md. | F§2, F§3, F§6, F§9 | A2 output + IDEAL_MODULE_BLUEPRINT.md (applet placement section) | Ideal screen sequence section for APPLET_[N]_RESEARCH.md per S§1 |
| A3 | [CODE] **Write.** Save to `module/output/research/APPLET_[N]_RESEARCH.md`. | — | A2 + A2b outputs | File written |

### Phase B — Score

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| B1 | [LLM] **Gate check.** Run G1–G7 binary gates from I§A.0. Any failure → stop scoring, return FAIL + gate violations. | I§A.0 | Storyboard PPT + APPLET_[N]_RESEARCH.md | Gate pass/fail report |
| B2a | [LLM] **Score pedagogy.** Score P1–P7 from I§A.1. Six-stage trace walks screens in order. Per I§E: recommendations for each deduction. | I§A.1, I§E | Storyboard PPT + APPLET_[N]_RESEARCH.md | P scores + notes + recommendations |
| B2b | [LLM] **Score instructional design.** Score D1–D7 from I§A.2. Screen continuity and scaffolding traces. Per I§E: recommendations for each deduction. | I§A.2, I§E | Storyboard PPT + APPLET_[N]_RESEARCH.md | D scores + notes + recommendations |
| B2c | [LLM] **Score experience.** Score X1–X8 from I§A.3. Interaction richness, feedback design, animation. Vets the storyboard against the ideal screen sequence from `APPLET_[N]_RESEARCH.md` — compares interaction choices, six-stage progression, scaffolding design, and visual models against the research-derived ideal. Per I§E: recommendations for each deduction. | I§A.3, I§E | Storyboard PPT + APPLET_[N]_RESEARCH.md (includes ideal screen sequence) | X scores + notes + recommendations |
| B2d | [LLM] **Score accessibility.** Score L1–L8 from I§A.4. Screen zones, vocabulary, geography, translation. Per I§E: recommendations for each deduction. | I§A.4, I§E | Storyboard PPT + APPLET_[N]_RESEARCH.md | L scores + notes + recommendations |
| B3 | [LLM] **Anti-pattern scan.** Run I§C shared + applet-specific anti-patterns. Flag each violation as named defect with screen reference + concrete fix per I§E.4. | I§C (all), I§E.4 | Storyboard PPT | Anti-pattern defect list + fixes |

**Steps B2a–B2d run in parallel.** B3 runs in parallel with B2.

### Phase C — Compile

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| C1 | [CODE] **Compile review.** Merge gate report + four quadrant scores + anti-pattern defects. Calculate total. Assign verdict band. Write per-screen annotations. Assemble all scorer recommendations into **Path to 100** per I§E.5 — sort by recoverable points, group by operation type. Any `[needs-grounding]` tags pass through as-is. | I§E.5 | All scorer outputs | APPLET_[N]_REVIEW.md per S§2 |
| C2 | [LLM] **Write knowledge trace.** Append this applet's contribution to `chapter/output/KNOWLEDGE_TRACE.md` per S§3, tagged with module sequence + applet name: interaction patterns used, misconceptions surfaced, concepts reinforced. Standalone fallback: `module/output/reviews/KNOWLEDGE_TRACE.md`. | — | Storyboard PPT + scorer outputs | KNOWLEDGE_TRACE.md (appended) |
| C3 | [CODE] **Prompt: render HTML?** Present verdict summary and ask user. Same gate as Workflow 2 step D4. Render is never auto-triggered. | — | Review summary | User decision |

---

## §6. Workflow 4 — Review Batch

**Purpose:** Run Workflows 2 + 3 across all modules in a chapter folder, then produce a cross-batch summary. Chapter-level research runs first and is inherited by all modules.

**Trigger:** User provides a chapter folder containing multiple module subfolders, or says "review all."

**Output:** Per-module and per-applet reviews (via Workflows 2 & 3) + `chapter/output/BATCH_SUMMARY.md`. See §1.1 for full folder structure.

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| 1 | [CODE] **Discover.** Scan chapter folder for module subfolders. For each module: identify PPT(s), storyboards, video assets, and existing outputs (research + reviews). Build manifest with status per module. | — | Chapter folder path | Module manifest |
| 2 | [CODE] **Chapter research gate.** Check `chapter/output/research/` for chapter-level LO_BRIEF and RESEARCH_BRIEF. If missing, trigger Workflow 1. | — | Chapter folder | Chapter-level research (shared) |
| 3 | [CODE] **Dispatch reviews.** For each module: check for existing MODULE_REVIEW.md. If review exists, ask user: re-run or skip? If no review exists, trigger Workflow 2 (which includes module research as Phase A, and internally triggers Workflow 3 for storyboards). | — | Module manifest | Review outputs per module |
| 4 | [LLM] **Cross-batch analysis.** Read all MODULE_REVIEW.md and APPLET_REVIEW.md files across every module subfolder, plus `chapter/output/KNOWLEDGE_TRACE.md`. Identify: (a) patterns across modules (recurring defects, consistent strengths), (b) chapter-level progression issues (difficulty doesn't build across modules, vocabulary inconsistency between modules, CPA progression across chapter), (c) knowledge trace gaps (concepts assumed before taught, vocabulary drift). | I§M.2 D2, I§M.2 D5, I§D | All review files + knowledge trace | Cross-batch findings |
| 5 | [CODE] **Compile batch summary.** Write BATCH_SUMMARY.md to `chapter/output/`. Contents: per-module verdict table, cross-batch patterns, knowledge trace analysis, recommended action sequence (fix order — which module to fix first). | — | Cross-batch findings | BATCH_SUMMARY.md |

**Step 3 dispatches modules in parallel where possible.** Step 2 must complete before step 3 (chapter research feeds module research).

---

## §7. Re-run Behavior

| Scenario | Behavior |
|---|---|
| **Chapter research exists** | Skip Workflow 1 (module research still runs within Workflow 2 if missing) |
| **Module research exists, module review missing** | Skip Phase A, run Phase B → C → D |
| **Applet research exists** | Skip Workflow 3 Phase A, run Phase B → C |
| **Module review exists (standalone run)** | Skip. User must pass `--force-review` to re-run. |
| **Module review exists (batch run)** | Ask user: re-run or skip this module? |
| **Existing applet review found during module review** | Pull applet summary from existing review for module context (B1d → B3). Applet review is NOT re-run. |
| **No applet review exists** | Module does applet extract pass (B3 reads storyboard directly), then dispatches Workflow 3 (D3). |
| **`--force-research`** | Re-run research phases (Workflow 1, Workflow 2 Phase A, Workflow 3 Phase A) regardless of existing output. Clears `working/`. |
| **`--force-review`** | Re-run review phases (Workflow 2 Phase B–D, Workflow 3) regardless of existing output. Does not re-run research unless also `--force-research`. |
| **`--force-all`** | Re-run everything. Clears `working/` and all `output/`. |
| **HTML already exists for a review** | `rscrlds render` overwrites HTML and its `_assets/` folder without asking — both are derived artifacts, always regenerable from the .md + PPT. |
| **Review .md updated after HTML** | HTML is stale. Re-running `rscrlds render` regenerates it. No automatic detection — user triggers. |
| **Build output already exists** | `rscrlds build` overwrites without asking — the revised PPT is a derived artifact. |
| **Build run without review** | Viable. Build from blueprint only. Warn user: less targeted without Path to 100. |
| **Build run after review updated** | Build is stale. Re-running `rscrlds build` regenerates from latest review + blueprint. |

---

## §8. Command Interface

Six commands. Each triggers one workflow, runs it top to bottom, writes output to the folder structure in §1.

| Command | Workflow | Input | Output |
|---|---|---|---|
| `rscrlds research <chapter-folder>` | §3 | Folder with `chapter-scope.md` | `LO_BRIEF.md` + `RESEARCH_BRIEF.md` in `output/research/` |
| `rscrlds review-module <module-folder>` | §4 | Folder with `.pptx` at root | Research files (if missing) + `MODULE_REVIEW.md` + applet reviews (if storyboards exist) |
| `rscrlds review-applet <storyboard.pptx>` | §5 | Single storyboard PPT path | Research file (if missing) + `APPLET_[N]_REVIEW.md` |
| `rscrlds review-batch <chapter-folder>` | §6 | Folder with module subfolders | All of the above for every module + `BATCH_SUMMARY.md` |
| `rscrlds render <review.md or folder>` | §9 | Review .md path, module folder, or chapter folder | Interactive HTML companion(s) alongside each review .md |
| `rscrlds build <module-folder or storyboard.pptx>` | §10 | Module folder or storyboard path | `REVISED_MODULE.pptx` or `REVISED_APPLET_[N].pptx` in `output/build/` |

**Flags:** Append `--force-research`, `--force-review`, or `--force-all` to any review/research command. See §7. The render command accepts `--all` to render every review .md found in the target folder tree. The build command accepts `--all` to build all module + applet PPTs in a module folder.

**Auto-detection:** If the user provides a path without specifying a command, detect the level per §1.4 detection logic: folder contains `.pptx` at root → `review-module`; folder contains subdirectories with `.pptx` files → `review-batch`; single `.pptx` file path → `review-applet`. A `.md` file path ending in `_REVIEW.md` → `render`.

---

## §9. Workflow 5 — Render Review

**Purpose:** Transform a review markdown into an interactive HTML companion. Extracts slide/screen thumbnails from the source PPT, matches them to review annotations, generates contextual blurbs and annotated overlays, and assembles a browsable visual report. The markdown remains the canonical artifact — the HTML is a presentation layer.

**Trigger:** User says "render this review" or provides a review .md path. Also callable with a module folder or chapter folder + `--all` flag.

**Output:** `MODULE_REVIEW.html` or `APPLET_[N]_REVIEW.html` alongside the source .md in the same `reviews/` folder. Per S§6.

### Pre-flight checks

| Check | Action on fail |
|---|---|
| **P1. Review .md exists** | Abort. Cannot render without a review. Suggest running the review workflow first. |
| **P2. Review .md conforms to S§2** | Abort. Parse the markdown for required sections (Header, Gate report, quadrant scores, Path to 100). If structure is missing or malformed, report which sections failed validation and abort. |
| **P3. Source PPT path resolvable** | The review Header contains the source file path. Resolve it (relative to module folder). If the PPT has been moved or deleted: warn, offer to continue without thumbnails (text-only HTML), or abort. |
| **P4. PPT openable and slides extractable** | Attempt to open with python-pptx and extract at least one slide thumbnail. If extraction fails (corrupt file, unsupported format): warn, offer text-only fallback or abort. |
| **P5. Output directory writable** | Confirm the `reviews/` folder is writable. If not: abort with path error. |
| **P6. Research files present (optional)** | Check for RESEARCH_BRIEF.md and IDEAL_MODULE_BLUEPRINT.md (for modules) or APPLET_[N]_RESEARCH.md (for applets). If present: used to enrich blurbs. If absent: proceed without research context — blurbs draw from review content only. Not a blocker. |

All pre-flight checks run as a single [CODE] step before any rendering begins. If any blocking check (P1–P5) fails, the workflow stops with a clear error message and suggested fix.

### Render steps

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| 1 | [CODE] **Pre-flight.** Run checks P1–P6. Collect results. If any blocking check fails, stop with diagnostic. | — | Review .md path | Pre-flight report (pass/warn/fail per check) |
| 2 | [CODE] **Extract thumbnails.** Open source PPT. For each slide/screen: export as JPEG (800px wide, 85% quality). Save to `[REVIEW_NAME].html_assets/` alongside the HTML (e.g., `MODULE_REVIEW.html_assets/slide-01.jpg`). Index by slide/screen number. | — | Source PPT | Thumbnail images in assets folder + index map |
| 3 | [CODE] **Parse review structure.** Parse the review .md per S§2 into structured data: header fields, gate table, quadrant score tables, recommendation lists, anti-pattern list, Path to 100 items, slide annotations. Tag each item with its slide/screen number(s). | — | Review .md | Parsed review object |
| 4 | [LLM] **Generate blurbs and annotations.** For each slide/screen that has review commentary: write a concise visual blurb (1–2 sentences) that connects what the scorer found to what's visible in the thumbnail. For Path to 100 items: write an actionable caption under each "before" thumbnail explaining what needs to change and why. If research files are available (P6), ground blurbs in research findings. | — | Parsed review + thumbnails + research files (if available) | Blurb set: per-slide blurbs, Path to 100 captions, annotation overlay data |
| 5 | [CODE] **Assemble HTML.** Build HTML file with inline CSS/JS. Thumbnail images referenced via relative path to sibling `_assets/` folder (e.g., `MODULE_REVIEW.html_assets/slide-01.jpg`). Layout per S§6: collapsible sections, verdict banner, quadrant score cards, slide gallery with overlay annotations, Path to 100 visual plan, tag filters. | — | Parsed review + thumbnail paths + blurbs | Review HTML file |
| 6 | [CODE] **Write.** Save HTML to `reviews/` alongside the source .md. Assets folder already written at step 2. | — | HTML file | File written |

**Batch render:** When called with a folder path + `--all`, step 1 discovers all `*_REVIEW.md` files in the folder tree, runs pre-flight on each, then processes them sequentially. Step 4 (LLM blurb generation) is the only token-consuming step — all others are [CODE].

---

## §10. Workflow 6 — Build Revised PPT

**Purpose:** Generate a revised module PPT or applet storyboard PPT that aims for a score of 100. The ideal blueprint is the spine — it defines the structure, sequence, and pedagogical architecture. The original PPT is reference material, mined for good elements, assets, and author intuitions that scored well. If a review exists, the Path to 100 provides targeted, deduction-driven action items. If no review exists, the build works from the blueprint alone.

**Trigger:** User says "build this module" or "build this applet" or provides a module folder / storyboard path with the build command.

**Output:** `module/output/build/REVISED_MODULE.pptx` or `module/output/build/REVISED_APPLET_[N].pptx` per S§7.

### Pre-flight checks

| Check | Action on fail |
|---|---|
| **P1. Research files exist** | Abort. `RESEARCH_BRIEF.md` and `IDEAL_MODULE_BLUEPRINT.md` must exist for module builds. `APPLET_[N]_RESEARCH.md` (with ideal screen sequence section) must exist for applet builds. Without these, there is no blueprint spine. Suggest running the review workflow first (which generates research as Phase A). |
| **P2. Original PPT exists** | Abort. The original module PPT or storyboard PPT must be present — it is the reference for author intuitions, assets, and good elements to preserve. |
| **P3. Review files present (optional)** | Check for `MODULE_REVIEW.md` or `APPLET_[N]_REVIEW.md`. If present: Path to 100 is parsed and used as targeted action plan. High-confidence recommendations are incorporated automatically; medium flagged in-PPT as speaker notes. If absent: build from blueprint only — viable but less targeted. Warn user: "No review found. Building from blueprint only." Not a blocker. |
| **P4. Output directory writable** | Confirm `module/output/build/` is writable (create if absent). If not: abort with path error. |

### Build steps — Module

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| 1 | [CODE] **Pre-flight.** Run checks P1–P4. Create `output/build/` if absent. | — | Module folder path | Pre-flight report |
| 2 | [LLM] **Blueprint interpretation.** Parse `IDEAL_MODULE_BLUEPRINT.md` into a slide plan: for each slide in the recommended sequence, resolve the pedagogical intent, visual model choice (select high-confidence model; note medium alternatives), trope assignment, CPA phase, and misconception handling responsibility. If a review exists: overlay the Path to 100 — map each high-confidence recommendation to the slide it targets; incorporate medium-confidence recommendations as annotated alternatives. For any `[needs-grounding: F§X.Y]` tagged items: do a targeted Foundation lookup on the cited section to resolve the recommendation before incorporating. | — | IDEAL_MODULE_BLUEPRINT.md + RESEARCH_BRIEF.md + MODULE_REVIEW.md (if available) | Resolved slide plan |
| 3 | [LLM] **Mine original PPT.** Walk the original PPT slide by slide. For each slide: identify what scored well (from review, if available), extract reusable elements (phrasing, examples, visual layout patterns, good facilitation cues, author voice). Flag what to discard (elements linked to deductions). If no review: extract all content, tag with "author element — confidence TBD." | — | Original module PPT + MODULE_REVIEW.md (if available) | Reusable element inventory (per original slide, tagged by quality) |
| 4 | [LLM] **Generate slide content.** For each slide in the resolved plan: write all text content. Title, body text, facilitation cues (what to say, what to watch for, when to pause, how to transition — full script, not outline), trope content (Math Vault entries, Exit Questions, Snapshot prompts, Math Trap setups), visual model descriptions (precise enough for a designer: what the model looks like, what's labeled, what moves conceptually). Incorporate reusable elements from step 3 where they serve the blueprint's intent. Modules are static — no animation cues. | I§G.1 | Resolved slide plan + reusable elements + RESEARCH_BRIEF.md | Full slide content set |
| 5 | [CODE] **Assemble PPT.** Build the `.pptx` file using python-pptx. One slide per plan entry. Text content placed in standard layout zones. Speaker notes carry: facilitation cues, medium-confidence alternatives (if review was available), and visual model descriptions for designer handoff. | — | Slide content set | REVISED_MODULE.pptx |
| 6 | [CODE] **Write.** Save to `module/output/build/`. | — | PPT file | File written |

### Build steps — Applet

| Step | Action | Context | Input | Output |
|------|--------|---------|-------|--------|
| 1 | [CODE] **Pre-flight.** Run checks P1–P4 (applet variant). Create `output/build/` if absent. | — | Storyboard path | Pre-flight report |
| 2 | [LLM] **Screen plan resolution.** Parse the ideal screen sequence from `APPLET_[N]_RESEARCH.md` into a screen plan: for each screen, resolve the six-stage assignment, interaction mode (select high-confidence; note alternatives), visual model, scaffolding level, and misconception surfacing role. If a review exists: overlay Path to 100 targeting. For any `[needs-grounding]` tagged items: do a targeted Foundation lookup to resolve before incorporating. | — | APPLET_[N]_RESEARCH.md + RESEARCH_BRIEF.md + APPLET_[N]_REVIEW.md (if available) | Resolved screen plan |
| 3 | [LLM] **Mine original storyboard.** Walk the original storyboard slide by slide. Extract: interaction patterns that worked, concept flow, author's visual approach, any elements flagged as strengths in the review. Tag reusable vs. discard. | — | Original storyboard PPT + APPLET_[N]_REVIEW.md (if available) | Reusable element inventory |
| 4 | [LLM] **Generate screen content.** For each screen in the resolved plan, produce the three-layer screen zone content per I§G.2: (a) **Action instruction** (bottom zone) — what the student does, clear verbs ("Tap the button," "Drag the circle to rotate"). (b) **Scaffolding text** (visual or control area) — reasoning guidance ("Think about what stays the same," "Notice which groups are equal"). (c) **Dev notes** (visual area) — animation cues (precise: "the whole splits into N equal pieces, each piece slides apart with 400ms ease-out, pieces change color to orange as they separate, then snap to grid below"), state transitions, interaction mechanics, feedback behavior. Also generate: segue content between stages, misconception surfacing screen sequences, and consolidation prompts. | I§G.2 | Resolved screen plan + reusable elements + RESEARCH_BRIEF.md | Full screen content set |
| 5 | [CODE] **Assemble PPT.** Build the `.pptx` storyboard. One slide per screen. Three-zone layout: visual area (dev notes + animation cues as text annotations), control area (scaffolding text), bottom bar (action instruction). Speaker notes carry: medium-confidence alternatives, interaction mechanic details for developer reference. | — | Screen content set | REVISED_APPLET_[N].pptx |
| 6 | [CODE] **Write.** Save to `module/output/build/`. | — | PPT file | File written |

**Steps 2 and 3 can run in parallel** (blueprint interpretation and original mining are independent). Step 4 depends on both.

**Token note:** This is the heaviest workflow in the system. Steps 2, 3, and 4 are all [LLM]. The user should be aware that building a full module or applet PPT consumes significantly more tokens than reviewing one.
