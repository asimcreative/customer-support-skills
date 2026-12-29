---
name: support-quality-review
description: Reviews solved support tickets against a clear QA scorecard (correct answer, completeness, process, customer effort and tone), with fail-the-ticket rules and calibration, and turns findings into specific coaching notes instead of vague scores. Use when someone asks "QA these support tickets", "build a customer service quality scorecard", "review my support replies", "how do I coach my support agents", "grade this conversation" or "ticket quality audit".
license: MIT
---

# Support Ticket QA Scorecard and Agent Coaching

Quality review is how a support team finds out whether replies are right, not just fast. A good review is specific, fair and useful to the person reviewed. A bad one is a number nobody understands and a list of nitpicks. This skill builds a scorecard, reviews tickets against it, and writes feedback a person can act on next shift.

## Agree the scorecard first

Ask the user for their existing rubric. If none exists, start with five areas and adapt them:

| Area | Question the reviewer asks | Weight |
| --- | --- | --- |
| Correctness | Was the information and the fix right? | Highest |
| Completeness | Was every question answered, and was the next step clear? | High |
| Process | Right tags, notes, escalation path, identity checks, policy followed? | High |
| Customer effort | Could the customer act without writing back? Were they asked to repeat themselves? | Medium |
| Tone | Clear, warm enough, matched to the customer's mood, free of blame? | Medium |

Some failures should fail the whole ticket regardless of other scores. Agree these with the user up front. Common ones:

- Gave wrong information that could cost the customer money or data.
- Skipped identity checks before an account change.
- Shared another customer's data or internal notes.
- Promised something the company does not offer.

Score each area on a short scale, for example "met, partly, not met", with written definitions. Wide scales such as 1 to 10 produce disagreement between reviewers without adding information.

## Picking tickets to review

- Sample at random from each person's solved tickets, so the review reflects normal work and not only the hard cases.
- Add a separate pass for tickets that drew bad satisfaction ratings or were reopened. Those find different problems, and mixing them into the random sample skews the person's score.
- Review the whole conversation, including internal notes, not only the last reply.
- Enough tickets per person per cycle to see a pattern; one ticket is an anecdote. Ask the user what their volume allows.

## Doing the review

For each ticket:

1. Read the customer's first message and write, in one line, what a perfect resolution would have been.
2. Read the agent's replies. Compare against that line.
3. Score each area. For every "partly" or "not met", quote the exact sentence and say what would have been better.
4. Note one thing done well, specifically. "Good tone" is useless; "You spotted that they had already tried resetting and skipped straight to checking the email address" is coaching.
5. Separate person problems from system problems. If the macro was wrong or the help article was out of date, the agent who used it did not cause the failure. Log it for the owner.

## Writing the feedback

Feedback goes to a person who will read it while also handling a queue. Keep it short:

```text
Ticket [ID]: Correctness met, Completeness partly, Process met, Effort partly, Tone met.

Worked well: You caught the duplicate charge from the invoice dates before the customer pointed it out.

Change next time: The customer asked two things (refund and how to stop it happening again). The reply covered the refund only, and they wrote back the next day. Try listing their questions before you start drafting.
```

One change per ticket at most, and the same theme across a review cycle if it recurs. Five corrections on one ticket get ignored.

## Calibration

Different reviewers score the same ticket differently unless they practise together. Suggest the team regularly scores the same small set of tickets independently, compares, and updates the definitions wherever they disagreed. Track how far apart reviewers are; if scores swing by reviewer, the scorecard needs sharper definitions.

## Reporting

At team level, report themes, not league tables:

- Most common "not met" area and example quotes.
- System problems found: wrong macros, stale articles, missing policy.
- Trend over cycles, with a note when the scorecard changed.

Quality scores used for pay or discipline carry extra weight; that is a decision for the user and their managers. The agent reviews and drafts feedback only. It does not send feedback to staff, record scores in HR systems, or post results without the user's approval.
