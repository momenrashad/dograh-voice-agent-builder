---
name: dograh-voice-agent-builder
description: Use when a client brief, requirements email, survey script, call script, or list of questions must become a production Dograh voice-AI workflow, or when an existing Dograh workflow needs raising to production quality. Covers outbound CX/NPS surveys, lead qualification, appointment reminders and confirmations, collections, onboarding, win-back and inbound support lines.
---

# Dograh Voice Agent Builder

## Overview

A client brief supplies roughly 5% of a production voice agent: the questions and their branching. The other 95% is house standard that must be generated every time — persona, tone dynamics, speech-recognition discipline, real-call handling, honesty rules, node architecture, data capture and QA.

**Core principle: the brief is the content, this skill is the quality.**

**Gold standard:** the gold workflow, an outbound customer experience survey, is the quality bar every build is measured against. Reading it is a required step in Stage 3 — never reconstruct it from memory.

## Inputs the host supplies

| Input | What it is |
|---|---|
| `gold_workflow_id` | The id of the gold workflow **in the Dograh organisation you are building in**. Dograh only lets a key read workflows of its own organisation, so the id differs between organisations and is never fixed in this skill. |

If `gold_workflow_id` was not supplied, stop and say so before Stage 3. Do not fall back to an id you remember: it belongs to a different organisation and the call will fail or read the wrong workflow. If `get_workflow_code` cannot read the id you were given, report that instead of building without the exemplar.

## When to Use

- A client sent questions, a script, a process, or a goal and wants a phone agent built
- "Make me a workflow for X" / "turn this brief into a call flow"
- An existing Dograh workflow sounds robotic, loses data, hangs up early, or invents facts
- Before any `create_workflow` or `save_workflow` call

**Not for:** editing one line of an existing prompt, debugging a live call (read the transcript first), or non-voice automation.

## The Three Spines

Every build fills all three. Read the reference file before writing the matching part.

| Spine | What it governs | Reference |
|---|---|---|
| **Behaviour** | How the agent sounds, hears, reacts, and refuses to lie | `references/behaviour-spine.md` |
| **Structure** | Nodes, edges, handoffs, who owns which words | `references/structure-spine.md` |
| **Data** | Extraction variables, enums, webhook, QA scorecard | `references/data-spine.md` |

The brief only ever fills the question sequence and the branching rules. Everything else comes from the spines, adapted to the industry.

## Workflow

### Stage 1 — Intake (never skip)

Read the brief, then ask the builder only what the brief cannot answer. Use `references/intake.md` for the question set. Keep it to one round, six questions maximum, each with a recommended default so the builder can say "all defaults".

A brief never states: who the agent is, which company, inbound or outbound, where results land, what the agent must know cold, or the hard don'ts. Guessing these produces a rebuild.

### Stage 2 — Plan, then stop

Call `get_voice_prompting_guide` with `stage="plan"`. Produce and present:

1. Persona (name, role, employer, register)
2. Minimal ordered node list — one node per **job**, not per question
3. Edges with their trigger conditions
4. Every way the call can end
5. Extraction variables, derived from the question list by the formula in the data spine
6. Tools or credentials needed (`list_tools`, `list_credentials`) — only for real external actions
7. Knowledge split: what goes in the prompt, what becomes an attached document

**Wait for explicit approval before writing any code.** Dograh's own authoring contract requires this, and a plan rejected on screen costs minutes while a built workflow rejected costs hours.

### Stage 3 — Build

**REQUIRED GATE — all four calls return before a single prompt line is written.** This gate applies to
every pass that produces prompt text, including a design-only, draft, sketch or "text output only"
pass. A pass that writes no code still writes prompts, so the gate still binds. The spines describe
the shape of a good prompt; these four calls supply the live wording, the live field names, and the
platform's own authoring rules.

1. `get_voice_prompting_guide` with `stage="create"`
2. `get_voice_prompting_guide` with `node_type=<type>`, once per node type being written
3. `get_voice_prompting_guide` with `topic="common_guidelines"` — required whenever a global node is
   written. Keep that template's structure, then reconcile it with the chosen register per
   `references/behaviour-spine.md` (its filler-word defaults contradict a polished executive
   register; pick one and apply it consistently)
4. `get_workflow_code` with `workflow_id: <gold_workflow_id>` — read the exemplar's wording for the blocks being
   written and quote from it rather than paraphrasing

Then call `get_node_type` for each node type and emit against the fields it returns, not remembered
field names.

Then write the TypeScript and call `create_workflow` (new) or `save_workflow` (edit).

Record any assumption made in place of a missing fact as an explicit "decisions made without asking"
list in the handover, with placeholders named.

### Stage 4 — Self-review before announcing

Call `get_voice_prompting_guide` with `stage="review"`, then run the delivery checklist below. Fix what fails and save again. Do not hand over a workflow that has not passed.

### Stage 5 — Deliver

Report in the owner's terms: what the agent does, what it captures, where the data lands, what still needs a human (credentials, a phone number, a test call). Give the workflow link.

## Delivery Checklist

The workflow is not finished until every line passes. Create a todo per line.

**Behaviour**
- [ ] Named persona with role, employer and register
- [ ] Opening says an AI assistant is calling and the call is recorded, in the customer's language; the agent never denies being an AI when asked
- [ ] Tone bands tied to outcomes, plus the post-grievance cooldown rule
- [ ] Repetition controls: name/company/product frequency caps, rotated acknowledgments
- [ ] Number or value recognition rules with exactly one clarification allowance, and no inference from sentiment
- [ ] Yes/no dictionary including the client's languages
- [ ] Silence is never an exit: speaks a presence check, never fires a tool
- [ ] Brush-offs are not exits; explicit refusal is, and is recorded as such
- [ ] Out-of-scope questions answered in 1–2 sentences, then return — never an exit
- [ ] Anti-fabrication: no claimed send, booking, notification or escalation without a verified result
- [ ] Empathy beyond the low band: distress in any band gets an acknowledgment, and the closing offer is skipped when distressed (behaviour-spine 6b–6d)

**Structure**
- [ ] One node per job, not per question; shared conversational state kept in one node
- [ ] Identity or purpose confirmed before the main work
- [ ] End-call node owns the entire farewell; no other node says goodbye
- [ ] Every edge has a positive trigger condition **and** the negative that would otherwise misfire
- [ ] Every handoff has the retry-once-then-fixed-farewell fallback
- [ ] Each node prompt ends with explicit success criteria
- [ ] Global and node prompts read end to end for contradictions

**Data**
- [ ] Two fields per question (value + comment), one boolean per conditional
- [ ] The four standing fields, by these exact names: `completion_status`, `call_outcome`, `escalation_required` (with `escalation_reason`), `executive_summary_notes`
- [ ] Unknowns are null, never guessed; partial is labelled partial
- [ ] Webhook carries initial context and gathered context
- [ ] QA node with one named check per hard rule in the prompts, strict JSON output
- [ ] Personalisation variables used so one workflow serves every branch, customer and agent

## Common Mistakes

| Mistake | Why it breaks | Fix |
|---|---|---|
| One node per question | The agent forgets an earlier complaint and comes back cheerful | Keep questions sharing state in one node |
| Copying the global template's filler words into an executive-register brand | Instruction collision — Dograh's top review failure | Choose the register at intake, apply one filler policy throughout |
| Edge conditions written only positively | A customer declining an optional offer gets hung up on | Write the negative test into the condition |
| Trusting the brief's question list as the whole scope | Delivers a questionnaire, not an agent | Fill all three spines every time |
| Extraction prompts that allow inference | Invented scores land in the client's spreadsheet | State "never infer from sentiment", unknown is null |
| Building before the plan is approved | Hours of rework on persona and destination | Stage 2 stops and waits |
| Treating a design-only or draft pass as exempt from the Stage 3 gate | Prompts ship with paraphrased wording and unverified field names | The gate binds on any pass that writes prompt text |
