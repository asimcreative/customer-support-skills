---
name: support-metrics-report
description: Builds a customer support metrics report or KPI dashboard (first response time, resolution time, backlog age, reopen rate, CSAT and contacts per customer) with written definitions, medians and 90th percentiles instead of misleading averages, and a short read-out of what changed and why. Use when someone asks "how to calculate first response time", "customer support KPIs", "make a support dashboard", "monthly support report", "CSAT report" or "are we getting faster or slower".
license: MIT
---

# Customer Support Metrics Report for First Response Time, CSAT and Backlog

Support numbers are easy to collect and easy to misread. Response time can look great while customers wait days for a real answer. Satisfaction can rise because fewer unhappy customers answered the survey. This skill picks a small set of metrics, defines them precisely, computes them in a way that resists those traps, and writes a read-out a manager can act on.

## Define before you count

Ask the user which help desk they use and what its built-in reports mean by each term. Tools differ, and one tool's "resolution time" may include weekends while another's excludes them. Write the definitions at the top of the report.

A core set that fits most teams:

| Metric | Definition to agree | Watch out for |
| --- | --- | --- |
| Volume | New tickets created in the period, by channel and type | Spam and auto-replies inflating counts |
| First response time | Time from ticket creation to the first human public reply | Auto-acknowledgements counted as replies |
| Full resolution time | Creation to final solved status, counting reopens | Tickets solved early and reopened |
| Backlog | Open tickets at period end, with age buckets | A flat count hides very old tickets |
| Reopen rate | Share of solved tickets that the customer reopened | Customers who opened a new ticket instead |
| One-touch rate | Share solved with a single agent reply | Pushes agents to close too soon if made a target |
| Satisfaction | Share of survey responses that are positive, with the ratings that count as positive written down | Low response rate, self-selection |
| Contacts per customer | Tickets divided by active customers | Needs a reliable active customer count |

Decide whether times are in calendar hours or business hours, and say which. Business hours fit when the team does not work nights; calendar hours show what the customer experiences.

## Use medians and percentiles

Ticket times are skewed: most are quick, a few take weeks. An average gets dragged by the few. Report:

- **Median** (half of tickets were faster than this).
- **90th percentile** (only one in ten waited longer). This is the number that shows the customers who are suffering.

Hypothetical example: nine tickets answered in 1 hour and one in 51 hours. The average is 6 hours, which describes nobody. The median is 1 hour, which is true for most customers, and the 51-hour ticket needs its own line. With only ten tickets a percentile is unstable, so on small samples also list the slowest tickets by name. Percentile methods differ slightly between tools; say which one was used.

If the user computes metrics in a spreadsheet, the agent can give the formulas; ask which tool they use, since function names differ.

Watch for the hidden tickets. First response time is usually computed only over tickets that got a reply, and resolution time only over tickets that were solved. In a month when the team falls behind, the slowest tickets are still unanswered, so they drop out of the numbers and the times can look better just as customers wait longer. Report the open backlog and the age of the oldest unanswered ticket next to every time metric.

## Satisfaction scores, carefully

- Always show the response count next to the score. A score from a handful of responses swings wildly.
- Show the response rate. If it drops, the score may change for reasons unrelated to service.
- Read the comments on negative ratings. Group them: product problem, policy, wait time, agent reply. Only the last two are fully within support's control.
- Do not compare scores across companies or survey tools without knowing the question and scale are the same.

## Segment before concluding

A total can hide opposite movements underneath. Split each key metric by:

- Channel (email, chat, phone, social).
- Ticket type or area.
- Plan or customer tier, if service levels differ.
- New vs returning issue.

Look for one segment driving a change. "Response time rose" often turns out to be "chat response time rose on weekends after a shift change".

## The read-out

Numbers without a story get skimmed. Write five short parts:

1. **Headline:** the one change that matters most this period, in a sentence.
2. **What moved:** each core metric against the previous period, median and 90th percentile, with direction.
3. **Why, with evidence:** the segment or event behind each big move. Mark guesses as guesses.
4. **What support learned about the product:** top contact reasons, and any that rose sharply. These are often the most useful lines for other teams.
5. **Proposed actions:** specific, owned, small. "Write an article for the new export error" beats "improve self-service".

## Traps that turn metrics against customers

- Targets on one-touch rate or handle time can push agents to close tickets before the problem is solved. Pair speed metrics with reopen rate and quality review.
- Rewarding low ticket volume can reward making support hard to reach.
- Comparing individual agents by raw numbers ignores that some handle the hard queue.

The agent builds the report from the data the user provides. If it has access to a help desk or analytics tool, it reads only; it does not change report definitions, survey settings or automations without the user's OK, and it does not share the report outside the team unless asked.
