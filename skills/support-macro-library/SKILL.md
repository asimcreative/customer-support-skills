---
name: support-macro-library
description: Builds, rewrites and maintains a library of support macros, canned responses, saved replies and email templates that sound human, have clear fill-in fields, stay correct after product changes and are easy to find. Use when someone asks "write macros for our help desk", "our canned responses sound robotic", "create saved replies for common questions", "customer service email templates", "which macros do we need" or "audit and clean up our support templates".
license: MIT
---

# Support Macros and Canned Responses Library

A macro saves time only if the agent trusts it enough to send it with light edits. Bad macros get pasted unread and produce replies that miss the question. This skill helps build a small set of macros that cover the most common tickets, read like a person wrote them, and get reviewed before they go stale.

## Decide which macros to write

Do not start from a blank list. Start from evidence.

1. Ask the user for a recent export or sample of tickets with their tags or subjects. A few weeks of volume is usually enough to see the pattern.
2. Group tickets by the answer they needed, not by how customers phrased them. "Where is my order", "tracking not working" and "package late" may share one answer.
3. Rank groups by how often they appear and how much the answer varies. High volume and low variation make the best macros.
4. Leave out anything that needs judgement each time: angry customers, refunds outside policy, legal or security requests. A macro for those becomes a shortcut around thinking.

Keep the set small enough that every agent knows roughly what exists. A library of hundreds means nobody can find the right one, and near-duplicates drift apart until they disagree.

## Naming and organising

Agents search by name, so make names predictable:

```text
<Area> - <Situation> - <Outcome>
Billing - Double charge - Refund issued
Shipping - Order late - Inside delivery window
Account - Password reset - Email not arriving
```

Keep a short description field for each macro: when to use it and when not to. Add tags that match the help desk's ticket tags so reporting stays clean.

## Writing a macro

Every macro has the same parts in a fixed order, but the words must vary by topic.

- **Placeholders** in the exact syntax the help desk documents. Each tool names its fields differently, so the `{{customer.first_name}}` style below is only an illustration; check the tool's placeholder list and send a test to an internal address before the macro goes live. Use manual fields in square brackets such as `[TRACKING LINK]`, so nobody sends a gap by mistake.
- **One short opener** that the agent is expected to edit to fit this ticket. Mark it `[PERSONALISE]`.
- **The answer**, written for the most common version of the problem.
- **Steps** with exact screen labels.
- **A branch line** for the most common exception: "If you see X instead, reply with a screenshot and I will check."
- **A help article link**, if one exists and is current.

Example, all details hypothetical:

```text
Hi {{customer.first_name}},

[PERSONALISE: one line about their order or situation]

Your order left our warehouse on [SHIP DATE] and is with the courier now. Tracking can take up to [N] working days to show movement after pickup, so a blank page this early is normal.

You can follow it here: [TRACKING LINK]

If it still shows no update by [DATE], reply to this email and I will open a trace with the courier for you.

{{agent.first_name}}
```

## Actions inside macros

Many help desks let a macro also set tags, status, priority or assignee. Keep actions conservative:

- Setting a tag is fine.
- Changing status to solved or closed inside a macro should be avoided for anything except the simplest answers; it closes tickets before the customer confirms.
- Never put refunds, account changes or deletions in a macro action.

Ask the user before creating, editing or deleting any macro in their live help desk. The agent drafts macros as text unless the user explicitly asks it to make the change and confirms which ones.

## Keeping them correct

A wrong macro repeats the same wrong answer hundreds of times. Set up maintenance with the user:

- **Owner per macro.** One person responsible for its accuracy.
- **Review date.** Each macro carries a "last checked" date in its description. Review on a regular cycle the team chooses, and always after a release that touches the area.
- **Usage check.** Macros nobody uses for a long period are candidates to merge or delete. Ask the user before deleting.
- **Edit rate.** If agents rewrite most of a macro every time, the macro is wrong or is covering two situations. Split or fix it.
- **Feedback path.** A simple way for agents to flag a broken macro, such as an internal tag or a channel.

## Audit an existing library

When the user shares their current macros, go through each and mark it:

| Mark | Meaning |
| --- | --- |
| Keep | Correct, used, reads well |
| Rewrite | Correct but robotic, long or unclear |
| Fix | Contains a wrong fact, dead link or old screen label |
| Merge | Duplicates another macro |
| Retire | Unused or no longer true |

Return the marked list with proposed new text for every Rewrite and Fix row. Flag any macro whose facts the agent could not confirm, so the owner checks them against the live product.
