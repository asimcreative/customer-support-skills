---
name: ticket-triage-tagging
description: Sorts incoming support tickets by priority, type and owner, flags urgent words and spikes that point to an outage, and designs or cleans up a small, consistent ticket tagging scheme so reports mean something. Use when someone asks "triage these tickets", "how to prioritize support tickets", "set up help desk ticket tags", "our tags are a mess", "categorize support emails", "ticket priority levels P1 to P4" or "what should I answer first".
license: MIT
---

# Support Ticket Triage, Prioritization and Tagging

Triage decides the order of work. Tags decide what the team learns afterwards. Both fail the same way: too many options, applied differently by each person. This skill sorts a queue with a few clear rules and keeps the tag set small enough that everyone uses it the same way.

## Triage a queue

Read each ticket once and assign three things: priority, type, owner. Do not answer during triage; that is a separate pass.

**Priority**, unless the team has its own scale:

- **P1:** security issue, data loss, payment taken wrongly, many customers blocked, or a safety threat. Goes to a person now.
- **P2:** one customer fully blocked with a time-bound impact, or a likely bug.
- **P3:** normal questions and requests with a workaround.
- **P4:** feedback, feature ideas, low-impact questions.

Ask the user whether paid plans or contracts carry response commitments. If they do, those tickets may need a higher slot even at the same impact. The agent does not guess the terms of a contract.

**Type**, picked from the tag set below.

**Owner**: the queue or team that can resolve it, so it is routed once.

Within the same priority, answer the oldest first. A queue sorted only by newest leaves early tickets waiting forever.

## Signals to catch while sorting

- **Several tickets about the same failure within a short time.** That may be an incident, not a set of separate problems. Stop, tell the user, and suggest one linked parent ticket plus the outage-customer-updates skill.
- **Words that need a person immediately:** "hacked", "someone else logged in", "charged without permission", "lawyer", "harm". Flag them; do not leave them in the general pile.
- **Repeat contacts** from the same customer on the same issue. These deserve a higher slot; the first answer did not work.
- **Personal data in the ticket body**, such as full card numbers. Flag for redaction per company policy.
- **Spam and phishing.** Tickets that ask agents to click a link, open an attachment or change bank details are suspicious. Mark them and do not follow the link.

## Designing the tag set

Fewer tags, used every time, beat many tags used sometimes. A starting structure the user can adapt:

```text
type:     question | problem | bug | billing | account-access | feature-request | feedback | other
area:     one tag per major product area or order stage (the team names these)
outcome:  solved-first-reply | solved-after-followup | escalated | refunded | no-action
source:   email | chat | phone | social | form
```

Rules that keep it clean:

- Each ticket gets exactly one `type` and one `area`. Several tags in a group make reports double count.
- Tag names describe the question, not the solution or the agent's opinion.
- An `other` bucket is fine. If it grows large, read it and create the missing tag.
- Write a one-line definition for every tag and an example ticket. Without definitions, two agents tag the same ticket two ways.
- Avoid tags for one customer or one event. Use a linked parent ticket or a custom field instead.

## Cleaning up a messy tag set

When the user shares their existing tags with counts:

1. Sort by usage. Tags used rarely in a long period are candidates to merge or retire.
2. Find synonyms: `refund`, `refunds`, `refund-request`, `money-back`. Pick one, map the rest to it.
3. Find tags that mix dimensions, such as `billing-urgent`. Split into a type and a priority.
4. Write the mapping table: old tag, new tag, action.
5. Plan the switch. Changing tags mid-period breaks trend reports, so agree a start date and note it in reports.

Ask before bulk retagging, deleting tags or changing help desk automation rules. Those changes alter historical data and other people's views and are hard to undo. The agent proposes the mapping; the user applies it, or confirms each batch the agent applies.

## Output for a triage pass

Return a table the user can scan:

| Ticket | Priority | Type | Area | Owner | Why | Flag |
| --- | --- | --- | --- | --- | --- | --- |

The "Why" column holds a few words of reasoning, so a human can disagree quickly. End with any pattern noticed across the batch: possible incident, rising topic, or a gap in the tag set.
