# RSCRLDS — FOUNDATION

**Version:** 0.1 · **Status:** Draft · **Scope:** All levels (Chapter, Module, Applet)
**Ref key:** Internal = `§` · This doc = `F§` · Instruments = `I§` · Schemas = `S§`

---

## §1. What This System Reviews

Teacher-facilitated classroom content — modules (slide decks) and applets (interactive storyboards) — designed so one teacher, one screen, and a room full of students can move from not-knowing to mastery. The teacher doesn't need subject expertise. The content carries the pedagogy.

---

## §2. Design Philosophy

### §2.1 Mastery, Not Coverage

Content exists to produce understanding, not to "cover" a topic. Every slide, every screen, every interaction moves a learner closer to mastery of one learning objective — or a tight cluster of immediately connected objectives. If removing an element doesn't reduce understanding, the element is decorative.

### §2.2 Concrete First, Abstract Last

Hands before eyes. Eyes before symbols. Always.

- **Concrete:** On-screen objects, real-world scenarios, things you can touch/move.
- **Pictorial:** Structured visual models (area models, number lines, bar diagrams).
- **Abstract:** Symbols, equations, formal notation — earned after the concept is understood.

Procedure emerges from concept. Never the reverse.

*(Theoretical root: Bruner's Enactive-Iconic-Symbolic; operationalised as CPA in Singapore Math.)*

### §2.3 Working Memory Is Tiny — Respect It

Four slots. Every decorative icon, every extra color, every side-note steals a slot from the actual learning. One new idea per screen. No exceptions.

*(Theoretical root: Sweller's Cognitive Load Theory.)*

### §2.4 Vary One Thing, Hold Everything Else

Concepts form through contrast against an invariant background. Change the number but keep the model. Change the context but keep the structure. Never change number AND shape AND context simultaneously.

*(Theoretical root: Marton's Variation Theory.)*

### §2.5 Explore Before You Explain

Discovery before instruction. The learner encounters the idea through action before being told the rule. Let them play with it. Let them mess it up. THEN name it.

### §2.6 Scaffolding Must Withdraw

Support that never removes itself creates dependency, not competence. Heavy scaffolding first, then reduce, then let them walk alone, then celebrate.

*(Theoretical root: Vygotsky's ZPD; Wood, Bruner & Ross on scaffolding.)*

### §2.7 Wrong Answers Are Data, Not Failures

Wiggle and hint. Never red-X and block. Track WHICH answers — not just how many. First mistake? Let them think. Second mistake? Soft hint. Never punish trying.

### §2.8 Show the Same Idea Multiple Ways

Visual. Symbolic. Textual. One representation = shallow recall. Multiple representations = transfer. If you're showing a concept only one way, you're not done.

---

## §3. Interaction Principles

Every click must teach something. If a kid can skip your interaction and still understand the concept, that interaction was for you, not for them.

### §3.1 Interaction Must Encode Concept

The interaction IS the learning, not a wrapper around it. Dragging a number to a number line IS place value. Splitting a shape IS fractions. If the interaction doesn't encode the concept, it decorates.

**The razor:** Remove the interaction. Does understanding change? No → decorative. Yes → keep it.

### §3.2 Every Action Gets a Response

Zero dead clicks. Visual feedback (color shift), textual feedback ("Good job!" only when earned), coaching feedback ("Look at..."). Within 100ms.

### §3.3 Animation Is a Math Operation

When an element moves, splits, or scales — it performs the concept. When 635 morphs into 600 + 30 + 5, that animation IS the decomposition. Not decoration. Operation.

### §3.4 Feedback Redirects Attention, Not Rewards Clicks

"Great job!" after every click is noise — Pavlovian conditioning, not learning. Real feedback says "look here" not "you're amazing." Praise the understanding, not the clicking. Celebration is for mastery milestones.

### §3.5 Interaction Archetypes Map to Cognitive Actions

Every interaction pattern (drag, tap, toggle, sequence, input) maps to a cognitive action:

- **Observe** — Watch a transformation, notice a pattern
- **Manipulate** — Change a value, move an object, test a hypothesis
- **Translate** — Convert between representations (visual → symbolic, concrete → pictorial)
- **Discriminate** — Choose between options, identify the correct one, compare
- **Generate** — Produce an answer, construct a solution, create an example
- **Verify** — Check work, confirm a conjecture, validate reasoning

If you can't name the cognitive action an interaction induces, the interaction has no purpose.

---

## §4. Visual Design Principles

### §4.1 Color Carries Meaning

Green = correct. Salmon = error. Orange = interactive. Gold = highlighted. Never decorative. Once a learner learns your color language, they read your content like a book.

### §4.2 Dark Backgrounds Push Content Forward

Figure-ground: dark recedes, bright elements advance. The UI becomes invisible. The content becomes the star. This isn't aesthetic — it's pedagogical.

### §4.3 Consistent UI Frees the Brain for Content

Predictable interface = invisible interface = maximum learning bandwidth. Same layout, same buttons, same colors. Boring for the designer. Freedom for the learner.

### §4.4 Characters Help Young Learners, Distract Older Ones

K-5: mascots scaffold emotion, make math feel safe. 6-8+: the math speaks for itself. Decide by concept, not age alone.

---

## §5. Module Structure

### §5.1 Content Types

**Learn** — Build conceptual foundation. Full CPA progression. Worked examples → guided practice. One core idea.
**Practice** — Deepen fluency. Combine with prior learning. Escalating difficulty. Synthesis.

### §5.2 TGAR Rhythm

Every module cycles: **Teach** (introduce idea) → **Get examples** (show worked examples) → **Ask practice** (students do it) → **Review** (consolidate). Repeated per major idea within the module.

### §5.3 The Seven Tropes

Structural templates for learning moments within modules:


| Trope              | Purpose                                          | When                                    | Required?                                          |
| ------------------ | ------------------------------------------------ | --------------------------------------- | -------------------------------------------------- |
| **Snapshot**       | Visual anchor of core concept — "see it"         | After concept introduced                | REQUIRED ≥ 3 as checkpoints across module          |
| **Math Vault**     | Permanent knowledge deposit — "lock it in"       | After concept understood                | REQUIRED ≥1                                        |
| **Math Trap**      | Misconception confrontation — "don't get fooled" | When major misconception exists         | Required if misconception exists                   |
| **Shout Out Loud** | Active recall, class energy — "say it together"  | After knowledge established             | Required wherever classroom engagement is possible |
| **Math Twist**     | Cognitive surprise — "think deeper"              | When counter-intuitive result available | Optional                                           |
| **Math World**     | Real-world grounding — "find it in your world"   | When authentic context available        | Optional                                           |
| **Exit Question**  | Understanding verification — "prove you got it"  | End of module                           | REQUIRED ≥1                                        |


### §5.4 Difficulty Gradation

Within a module: direct application → variation → combination with prior ideas → transfer.
Across a chapter: modules progress simple → complex with consistent escalation.
Learn modules cap at direct variation. Practice modules reach combination and transfer.

### §5.5 Prerequisite Activation

Every assumption is either: stated as prerequisite and activated near module start, taught in this module, or flagged as first encounter. No knowledge gaps. No orphan assumptions.

---

## §6. Applet Structure

### §6.1 Content Types

**Learn** — Explore a concept interactively. Full progression from discovery to articulation.
**Practice** — Apply and deepen. Escalating challenge. Speed and fluency.

### §6.2 Six-Stage Progression

Every learning applet moves through:

1. **Explore** — Encounter the phenomenon. No instruction yet.
2. **Guided Manipulation** — Scaffolded interaction. Help without revealing.
3. **Pattern Recognition** — The invariant structure surfaces through designed interaction.
4. **Articulation** — Name the pattern. State the principle.
5. **Application** — Test in new contexts. Transfer.
6. **Consolidation** — Summarize. Connect to module. Preview what's next.

### §6.3 The Storyboard Is a State Machine

Each slide = one application state. Transitions encode logic. If a developer can't build the applet from the storyboard alone — without calling the designer — the storyboard failed.

### §6.4 Applet Screen Zones

Every applet screen separates what the student does, what the student thinks about, and what the developer builds. Three layers — action, reasoning, and mechanics — all present on every screen, all visually distinct. Remove any one and the screen either becomes mechanical (no reasoning), confusing (no action direction), or unbuildable (no dev spec).

*Full zone definitions with examples operationalized in I§G.2.*

### §6.5 Meaningful Segues

Between stages, use purposeful interrupts: consolidation moments, misconception checks, cognitive transitions, diagnostic checkpoints, real-world anchors. These should feel natural, not formulaic. One purpose per segue.

---

## §7. Teacher Facilitation Model

### §7.1 On-Screen Self-Sufficiency

Every slide includes visible facilitation cues: what to ask, what to do, when to pause, how to handle mistakes. A substitute teacher who has never seen this module should run it successfully using only on-screen content. *(Tested by gate I§M.0 G6.)*

### §7.2 Facilitation Zones

Every slide carries four facilitation zones: what to say, what to watch for, when to pause, and how to transition. These exist because the teacher is not the subject expert — the content is. The cues make the content teachable by anyone. Brief, scannable, actionable — never a wall of text.

*Full zone definitions operationalized in I§G.1.*

### §7.3 Module-Applet Integration

Every applet in a module has:

- **Context slide** — Why this applet matters right now. What to explore. What to watch for.
- **Applet placeholder** — Where the applet runs. Duration. Facilitation cues.
- **Consolidation slide** — Reconnect applet experience to module learning. ← Snapshot Trope

No applet floats without context. No applet ends without consolidation. *(Tested by gate I§M.0 G8.)*

### §7.4 Module-Video Integration

Every video in a module has:

- **Context slide** — What the video will show. Why it matters now. Specific watch-for prompt ("Notice how the blocks regroup when...").
- **Video placeholder** — Where the video plays. Duration. Uses module vocabulary and visual models.
- **Consolidation slide** — Reconnect video to module learning. Discussion prompt. ← Snapshot Trope

Video is not a break from learning. It's a different medium carrying the same thread. The vocabulary, visual models, and formalism in the video must match the module — no stylistic drift.

No video floats without context. No video ends without consolidation. *(Tested by gate I§M.0 G9.)*

---

## §8. Linguistic Standards

### §8.1 Progressive Formalization

Informal language → visual representation → formal term → symbol. In that order. Always. *(Scored at I§M.4 L1, I§A.4 L1.)*

### §8.2 Vocabulary Discipline

Introduced explicitly (bolded, defined on slide). Used consistently — never replaced with synonyms mid-module. Age-appropriate. Jargon-free unless explained.

### §8.3 Geographic Viability

Notation matches target geography (decimal conventions, thousands separators, operator placement). Mathematical terms use standard local language. Contexts are culturally authentic. *(Scored at I§M.4 L3, I§A.4 L4.)*

### §8.4 Translation Survivability

Content must survive translation. No wordplay. No idioms that break. No culture-locked humor. Text externalized from code. *(Scored at I§M.4 L7, I§A.4 L8.)*

---

## §9. Misconception Defense

Misconceptions are anticipated from research, not discovered in production.

For every learning objective: identify 3+ common misconceptions with severity (High/Medium/Low). Address proactively through non-examples, Math Trap tropes, or designed interactions that surface the wrong intuition and then correct it. In applets: elicit the wrong intuition → let the learner act on it → reveal why it fails → show the correct concept as the resolution.

---

## §10. Anti-Patterns

Automatic quality failures. These are not style preferences — they are structural defects that break learning. Each one violates a principle from §2–§6: abstract-first inverts CPA (§2.2), undisciplined variation breaks contrast (§2.4), click-to-reveal violates interaction-as-concept (§3.1), feedback inflation breaks earned celebration (§3.4), and so on.

Three shared anti-patterns apply to both modules and applets. Six additional anti-patterns are applet-specific, targeting interaction quality failures.

*Full checklist with tests operationalized in I§C.*