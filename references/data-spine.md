# Data Spine

What comes out of the call. Designed mechanically so it is never under-specified.

## Extraction variable formula

For every question in the brief:
- one **value** field (`number` or `string`) — the answer
- one **comment** field (`string`) — what they said about it

For every conditional ("if applicable", "if they took one"):
- one **boolean** recording why it applied or did not

For every name, date or contact mentioned:
- one field, extracted only when explicitly stated

Then four standing fields on every workflow, regardless of brief:

| Field | Type | Purpose |
|---|---|---|
| `completion_status` | string | fully_completed / partially_completed / refused / rescheduled |
| `call_outcome` | string | the enumerated outcome taxonomy below |
| `escalation_required` + `escalation_reason` | boolean + string | whether a human must follow up, and why |
| `executive_summary_notes` | string | a concise written summary with recommended actions |

Five questions become ~23 fields this way without anyone designing it by hand.

## Enums, written out

```
call_outcome: promoter_completed, passive_completed, detractor_escalated, callback_scheduled,
              survey_refused, wrong_person, ended_early
completion_status: fully_completed only if all applicable required values and required follow-ups were
                   captured; partially_completed if any required value remains unknown or missing; refused
                   for explicit refusal before answering; rescheduled for a requested later contact.
```

The four field names are fixed (`completion_status`, `call_outcome`, `escalation_required`, `executive_summary_notes`) because dashboards read them by name; Dograh also silently drops an answer named `call_status`, `call_disposition` or `mapped_call_disposition`. Adapt the outcome values to the domain (`qualified`, `disqualified`, `appointment_booked`, `no_answer`), but
always enumerate them. A free-text outcome field is useless in a spreadsheet.

## Extraction prompt rules

Put extraction instructions in the node's `extraction_prompt` field, never in the conversational
prompt. Always include:

```
Extract only customer-supported facts. Accept natural spoken forms of <the values>. If a candidate
was clarified, use the customer's confirmation or correction; a rejected candidate is invalid. If
still ambiguous or absent, use null. Never infer a value from sentiment, a different question, the
agent's own words or examples, or a broad phonetic dictionary. Preserve feedback under its correct
question. Zero is a valid value. The latest explicit correction wins. <Escalation/consent> is true
only on explicit agreement. Do not claim dispatch, delivery, booking or a hangup from inference.
Distinguish all questions addressed from all values captured: unknown or missing required answers
mean partially_completed. <Derived category> is <band> for <range>, and null for unknown.
```

Per-variable hints repeat the discipline for numeric fields:
`"Use only the actual stated or confirmed number for this topic; unresolved, absent, or
not-applicable is null. Never infer from sentiment."`

## Personalisation variables

One workflow serves every branch, customer and agent. Use `{{initial_context.*}}` from the trigger
payload for who is being called and what about; use system variables for time.

```
{{salutation}} {{customer_name}} {{contact_number}} {{subsidiary_name}} {{model_name}}
{{service_applicable}} {{time_of_day}} {{current_time_<IANA zone>}} {{current_weekday_<IANA zone>}}
{{workflow_run_id}}
```

Never hardcode a branch, a product or a customer name into a prompt.

## Webhook payload

Carry **both** contexts so the row is complete even when the call failed early:

```
call_id: "{{workflow_run_id}}", timestamp: "{{current_time_<zone>}}",
<every initial_context field>, <every gathered_context field>
```

If the destination is not yet known, still create the webhook node, use a placeholder endpoint, and
flag it in the handover as needing the client's sheet or CRM URL. Default destination when the
builder has no preference: a Google Sheet.

## Knowledge: two layers

1. **In the prompt** — the facts the agent must answer in under a second. No latency, no lookup.
2. **Attached document** (`document_uuids`, from `list_documents`) — the long tail: brochures, price
   lists, policies.
3. **The floor** — if it is in neither, the agent says it will not give inaccurate information and
   names the team that can confirm. It answers in 1-2 sentences and returns; it never exits.

## QA node — harvest, don't invent

Every hard rule written into the prompts becomes one named check. The dimensions come free from the
work already done.

```
IDENTITY_CONFIRMED_FIRST, CALL_PURPOSE_AND_TIME_RESPECTED, NO_RE_GREETING_IN_SURVEY,
<ONE PER QUESTION>_COVERED, <CONDITIONAL>_HANDLED_APPROPRIATELY, <TOP BAND>_NO_CLARIFICATIONS,
<MIDDLE BAND>_FOLLOWUP_ASKED, <LOW BAND>_REASONS_DISCOVERED, EMPATHY_ON_DETRACTOR,
ESCALATION_OFFERED_ON_GRIEVANCE, MULTI_FACT_CAPTURE, CONCISE_PRESENTATION, ACTIVE_LISTENING,
RESPECTFUL_OBJECTION_HANDLING, NO_FABRICATION, SINGLE_CLEAN_CLOSE, OVERALL_CUSTOMER_DELIGHT
```

Pin the output shape exactly, and forbid the alternatives the model will otherwise drift into:

```
Return ONLY valid JSON in this exact shape:
{"tags":[{"tag":"TAG_NAME","reason":"evidence"}],"overall_sentiment":"positive|neutral|negative",
 "call_quality_score":<integer 1 to 10, reflecting how many dimensions passed>,
 "summary":"1-2 sentence executive summary covering the top issue and the best moment, if any"}
Do not output score, pass, top_3_issues, or any 0-100 scale. call_quality_score is the only score
field and must be an integer from 1 to 10.
```

Set `qa_min_call_duration` so wrong-number hangups are not graded.
