# Structure Spine

Nodes, edges, handoffs, and who owns which words. Call `get_node_type` for the live field schema of
every node type before emitting it. Call `list_node_types` if unsure what exists.

## Node inventory

| Node | Job | Generate? |
|---|---|---|
| `globalNode` | House rules inherited by every agent node: identity, tone, value recognition, silence discipline, honesty | Always |
| `trigger` | Public HTTP path that fires calls from a customer list | Whenever outbound or bulk |
| `startCall` | Greeting plus confirming who you are talking to, before any work | Always |
| `agentNode` (main) | The actual work — all questions that share conversational state live here | Always |
| `agentNode` (offer) | A closing optional offer, after the work is done | When there is something to offer |
| `endCall` | One job only: speak the right farewell, then stop | Always |
| `webhook` | Push the finished result to a sheet or CRM | Always, once the destination is known |
| `qa` | Grade the call afterwards against named checks | Always |

## The one-node-per-job rule

**Split a node when the job changes, never when the topic changes.**

The gold workflow runs all five survey questions inside a single `agentNode`. Splitting them into five
nodes destroys the shared state — which question is active, whether a grievance already happened,
which acknowledgments have been used — so the agent comes back cheerful two questions after a
complaint. One employee handling the whole conversation, not four passing the phone around.

Jobs that genuinely differ: verify identity, do the work, make the optional offer, say goodbye.

## Edge conditions

Every edge needs a **positive trigger** and the **negative that would otherwise misfire**.

```
wf.edge(main, offer, {
    label: "work complete",
    condition: "All <N> topics resolved in order: each has an explicit value, explicit
      non-applicability, or is unknown after one clarification. Every <middle band> received its
      follow-up question and the customer's response or explicit decline. Every <low band> had its
      reason handled. The appropriate pre-closing branch is resolved. No request to end the call.",
});
wf.edge(main, end, {
    label: "conversation complete",
    condition: "The customer explicitly refuses to continue, says goodbye or stop, is unable to
      talk, or clearly wants to end the call, at any point. A no to a specific optional offer, or
      nothing in response to a feedback question, is NOT an exit request.",
});
```

That last sentence is the difference between a polite close and hanging up on a customer who simply
declined a WhatsApp message.

## Handoff discipline

- Name each handoff tool after the event, not the destination: `identity_confirmed`,
  `survey_complete`, `whatsapp_answered`, `conversation_complete`.
- Handoffs are silent. The agent never narrates a transition.
- Silence never triggers a handoff.
- Every handoff carries the fallback:

```
HARD EXIT FALLBACK: if <tool> does not visibly transition the call within a moment, try it exactly
ONE more time, silently. If it still does not transition, STOP improvising filler lines — speak this
exact farewell and then say nothing further: "Thank you so much for your time today. Have a
wonderful day. Goodbye." Do not say "I'm still here" or any other filler. Once you have spoken that
line the conversation is over: do not continue talking, do not ask another question, do not wait.
```

Without this, a failed handoff produces an agent that ad-libs forever on a live call.

## One owner per utterance

The `endCall` node owns the complete farewell. No other node speaks a goodbye, an apology, a
congratulation or the closing offer. Each node prompt states what it does **not** own:

```
# NODE HANDOFF RULE
Once <branch> is complete, DO NOT speak any farewell, goodbye, apology or offer here — the next step
owns that. IMMEDIATELY trigger <tool> silently without speaking.
STRICTEST INVARIANT: never trigger <tool> before <the required step> has been handled.
```

Then give the end-call node one labelled farewell per ending, with an explicit priority order (clear
exit or wrong person first, then busy/later, then grievance, then the normal outcome), and the rule
that the whole farewell including "Goodbye" must be spoken before termination.

## Success criteria

Every node prompt ends with a success-criteria section naming which tool fires under which condition,
and what does **not** count as done:

```
# SUCCESS CRITERIA
Invoke <tool> only after <all required items> have been resolved in order, each required follow-up
has been handled, and <the branch> is complete. A <middle band> without its follow-up and the
customer's response is not resolved. Use <exit tool> for an explicit exit at any time. Do not
silently treat an unknown value as a good one, or classify incomplete evidence as fully completed.
```

## Collision check

Read the global prompt and each node prompt end to end together, looking for sentences that
contradict each other even slightly. This is Dograh's primary review-stage failure. The usual
offenders: register and filler policy, who speaks the farewell, whether silence may end a call, and
whether an unanswered question may be skipped.
