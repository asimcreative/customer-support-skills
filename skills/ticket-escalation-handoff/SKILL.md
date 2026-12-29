---
name: ticket-escalation-handoff
description: Decides whether a support ticket should be escalated, to whom and how urgently, then writes the internal handoff note so the next team can act without rereading the thread, plus the holding reply that tells the customer what happens next. Use when someone asks "should I escalate this ticket", "write an escalation to engineering or tier 2", "hand this ticket to billing", "escalation email template", "how do I escalate to a manager" or a ticket is stuck and needs someone else.
license: MIT
---

# Ticket Escalation and Handoff Notes

An escalation moves a ticket to someone with more access, skill or authority. Done badly, it moves the confusion too: the next person rereads twenty messages, asks the customer the same questions, and the customer waits twice. This skill decides if escalation is right and writes a handoff that stands on its own.

## Is this an escalation?

Escalate when at least one of these is true:

- The fix needs access the current person does not have: a database change, a billing system, a code change.
- The decision is above their authority: a refund outside policy, a contract exception, a legal or privacy request.
- It is a probable bug affecting more than this customer, or a security concern.
- The customer asks for a manager and the frontline person has done what they can.
- There is a risk to someone's safety, or a threat of legal action.

Do not escalate to avoid an unpleasant reply, or before the basic checks are done. A tier 2 engineer who gets a ticket with no reproduction steps sends it straight back.

Ask the user for their team's escalation paths: who handles what, the channel or queue for each, and any severity scale they use. If none exists, suggest a simple one (below) and let them adapt it.

## Set urgency honestly

A simple scale, to be replaced by the team's own if it has one:

| Level | Meaning | Example |
| --- | --- | --- |
| Urgent | Many customers blocked, money or data at risk, or a security issue | Checkout fails for everyone |
| High | One customer fully blocked, business impact today | Customer cannot log in before a launch |
| Normal | Workaround exists or impact is small | Report shows wrong date format |
| Low | Question or polish | Wording on a button |

Do not mark everything urgent. Teams that see false alarms stop reacting. State the impact in facts so the receiver can judge for themselves.

## The handoff note

Write it so someone who has never seen the ticket can start work in two minutes. Use this order:

```text
SUMMARY: one sentence. Who, what is broken, since when.
IMPACT: who is affected, what they cannot do, any deadline or money at stake.
ASK: the exact thing you need from the receiver (fix, decision, approval, data).
DETAILS:
- Account / order / user ID: [ID]
- Environment: plan, device, browser, app version, region
- Steps to reproduce, numbered, with expected vs actual result
- Error text, copied exactly; screenshots or logs attached
- Time it happened, with time zone
TRIED ALREADY: each check done and its result.
CUSTOMER TOLD: what the customer has been promised, word for word if possible.
LINK: ticket link.
```

Two common failures to avoid:

- **No ask.** "FYI, customer has a problem" gets no action. "Can you confirm whether the March invoice was charged twice and, if so, approve a refund of the second charge?" does.
- **Opinion instead of facts.** "Seems like the API is broken" helps less than the request, the response code and the time.

Keep private customer data to what the receiver needs. Do not paste full card numbers, passwords or identity documents into a chat channel; point to where they are stored securely.

## Tell the customer

The customer should never find out about an escalation by the silence. Draft a holding reply:

- Say that a specialist team is now looking at it, in plain words. Avoid internal jargon like "tier 2" or "L3".
- Say what they can expect and when the next update will come, even if the update is "no news yet". Ask the user what timeline is realistic; do not invent one.
- Say whether they need to do anything meanwhile, including any workaround.
- Keep the current owner visible: "I am still your contact on this."

## Keep ownership

An escalated ticket still needs an owner on the frontline side who:

- Checks for the receiver's answer and chases it if the promised update time is near.
- Translates the technical answer into a customer reply.
- Closes the loop with the customer, and only closes the ticket when the customer has what they need.

## Ask before acting

The agent drafts the note and the customer reply. It does not post into engineering channels, reassign tickets, change priority, or message a manager unless the user asks it to and confirms the exact message and recipient.
