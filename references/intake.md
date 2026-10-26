# Intake

One round. Six questions maximum. Every question carries a recommended default so the builder can
answer "all defaults" and still get a correct workflow.

A brief never tells you these. Guessing any of them means a rebuild.

| # | Ask | Recommended default |
|---|---|---|
| 1 | **Who is the agent?** Name, role, employer, and which register — casual human or executive polished (see behaviour-spine group 0) | A named specialist at the client's company; register inferred from the brand's market |
| 2 | **Inbound or outbound?** And if outbound, is there a customer list to drive it? | Outbound with an API trigger and a customer list |
| 3 | **Where do results land?** A Google Sheet, a CRM, a webhook URL | A Google Sheet; build the webhook with a placeholder and flag it |
| 4 | **What must the agent know cold?** Company facts, hours, brands, prices it may quote. Anything long — brochures, policies — becomes an attached document | The public company facts, plus the "I won't give inaccurate information" floor |
| 5 | **Hard don'ts.** Topics it must never raise, claims it must never make, anything legal or compliance requires | Never discuss topics outside the brief's subject; never claim an action completed |
| 6 | **Languages, and is the call recorded?** | The client's primary language plus yes/no recognition in the local second language; the opener always says an AI assistant is calling and the call is recorded |

Anything else the brief leaves open — question order, conditional applicability, which answers need a
follow-up — decide it from the brief and state the decision in the plan. Do not spend a question on it.

## Then stop

Present the plan from SKILL.md Stage 2 and wait for explicit approval before writing code.
