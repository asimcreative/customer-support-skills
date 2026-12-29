---
name: ticket-backlog-cleanup
description: Plans a recovery from a large support ticket backlog by sizing it against inflow and capacity, sorting old tickets into buckets, writing honest catch-up replies, merging duplicates, closing stale tickets safely and setting a daily limit so it does not grow back. Use when someone says "we have hundreds of unanswered tickets", "how to clear a support backlog", "the queue is out of control", "catch up on tickets after a holiday or launch" or "can we close old tickets".
license: MIT
---

# Clear a Support Ticket Backlog

A backlog feeds itself. Customers who wait write again, chase on social, or open a second ticket, so every unanswered ticket creates more. The way out is not working faster on the same order; it is sorting first, answering the cheap and urgent tickets in bulk-friendly batches, and being honest with people who waited. This skill makes the plan and drafts the messages.

## Size it before you start

Ask the user for an export of open tickets with created date, last update, channel, tags, requester and subject. Then work out:

- **Total open, and age buckets:** under 1 day, 1 to 3 days, 4 to 7 days, 8 to 30 days, over 30 days. Buckets must not overlap, or tickets get counted twice.
- **Inflow:** new tickets per day recently.
- **Capacity:** tickets the team really solves per person per day, and the hours available. Use recent numbers, not hopes.
- **Duplicates:** the same requester with more than one open ticket on the same issue.

The simple arithmetic shows whether the plan can work. Hypothetically: 600 open, 120 new a day, team solves 150 a day. The backlog shrinks by about 30 a day. The target is not zero, because a healthy queue always holds about a day of new work; say the team aims for 120 open. That leaves 600 - 120 = 480 to clear, and 480 / 30 = 16 working days. If that is too long, the plan has to cut work (bulk answers, self-service, deflecting a known issue) or add hours. If the team solves fewer tickets a day than arrive, the backlog grows whatever the effort. Say this plainly to the user.

## Sort into buckets

Go through the export and give every ticket one bucket. Most can be bucketed from the subject and first message.

| Bucket | What goes in | Action |
| --- | --- | --- |
| Urgent | Security, money taken wrongly, account takeover, blocked business | Pull out now, answer individually first |
| Duplicates | Second or third ticket from the same person on the same problem | Merge into the oldest, reply once |
| Known issue | Same bug or outage many people reported | One linked group, one tested reply |
| Quick answers | Questions a macro or article answers fully | Batch with a personalised line each |
| Probably resolved | Old tickets where the problem may have gone away | Check-in message, see below |
| Needs work | Real investigation needed | Normal queue, oldest first |

Do the urgent bucket before anything else, even if it is small.

## The catch-up reply

People who waited deserve an acknowledgement, but not a paragraph of excuses. Lead with the answer, then one honest line:

```text
Hi Kamran,

Sorry for the slow reply; we fell behind on emails this month and your message waited longer than it should have.

[The actual answer or next step.]

If you have already sorted this out, no need to reply.
```

Do not blame the customer for writing twice, and do not invent a reason such as "technical issues" if the real reason was volume.

## Old and probably resolved tickets

Closing old tickets silently clears the number but tells customers their problem did not matter. Instead:

1. Send a short check-in: apologise for the wait, ask whether they still need help, and say that the ticket will be closed after a stated number of days if there is no reply, and that replying reopens it.
2. Give the answer anyway if it is known. A late answer is better than a question.
3. After the stated period, close as no reply, with a tag so these do not count as solved in quality reports.

Agree the waiting period and wording with the user. Never bulk close tickets in the urgent or needs-work buckets.

## Stop it coming back

- **Daily limit:** pick a maximum age for an unanswered ticket the team is willing to accept, and check the oldest ticket every morning, not only the count.
- **Inflow fixes:** the top three reasons in the backlog are the top three candidates for a help article, a product fix or a clearer message in the product. Hand them to the right owners.
- **Auto-acknowledgement:** an automatic receipt that sets an honest expectation reduces chasers. It must not pretend to be a human reply or promise times the team cannot meet.
- **Staffing note:** if inflow is above capacity most weeks, the backlog will return. Say so in the summary for the user's manager.

## Ask before bulk actions

Merging, bulk replies, bulk tagging and closing tickets all change many customer records at once and can be hard to undo. The agent proposes each batch: the filter, the number of tickets, a sample of five, and the exact message. It acts only after the user confirms that batch.
