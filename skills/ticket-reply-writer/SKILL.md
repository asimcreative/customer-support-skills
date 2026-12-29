---
name: ticket-reply-writer
description: Drafts a reply to a customer support ticket or email that answers the real question in the first lines, gives numbered steps with the exact screen labels, sets an honest next step and matches the company tone, ready for a person to review and send. Use when someone asks "write a reply to this ticket", "how should I answer this customer", "draft a customer service email", "make this support reply better", "rewrite my response to a customer" or pastes a customer message and wants an answer.
license: MIT
---

# Customer Support Ticket Reply Writer

A support reply has one job: leave the customer able to do the next thing without writing back. This skill reads the ticket, works out what the customer actually needs, and drafts a reply that a tired person can act on in under a minute. The agent drafts. A person on the support team reviews and sends.

## Read the ticket twice before writing

First pass: what did they ask? Second pass: what do they need? These are often different. "How do I export my data?" from a customer whose subscription ends tomorrow may really mean "I am leaving and I am afraid of losing my work."

Collect these before drafting:

- The literal question or request, in one sentence.
- The goal behind it, if it is visible.
- What the customer has already tried. Never suggest a step they say they did.
- Account facts the reply depends on: plan, order number, dates, device, version. If the user has not given them, ask, or leave a clearly marked gap such as `[ORDER NUMBER]`.
- Earlier messages in the thread. A reply that ignores the last three emails reads as a robot.
- The emotional temperature. Calm, confused, worried, or angry. For angry tickets, use the angry-customer-de-escalation skill alongside this one.

If the ticket contains two or more questions, list them. Every one gets an answer, in the order the customer asked.

## Shape of a good reply

1. **Greeting with their name.** Short. No "I hope this email finds you well."
2. **The answer or the outcome first.** "Your refund was sent today." "Yes, you can change the plan yourself." If there is bad news, it still goes first, followed by what you can do.
3. **Steps, numbered, one action each.** Use the exact labels the customer will see on screen, in the same case and spelling.
4. **What happens next and when.** Who acts, by roughly when. Only promise times the team can keep; ask the user what the real timeline is.
5. **One clear way to come back.** "Reply to this email if step 3 shows an error" beats "Let me know if you have any other questions."
6. **Sign-off with a human name**, if that is the company's practice.

Keep paragraphs to one to three sentences. A simple answer should fit on one phone screen without scrolling. A long technical reply is fine if every line earns its place.

## Tone choices

Ask the user for the company's voice if it is not obvious: formal, friendly, or somewhere between. Then hold it steady.

- Apologise once, for something specific. "Sorry the invoice showed the wrong amount" is real. "We apologise for any inconvenience" is noise.
- Thank them for something they did: reporting the bug, sending the screenshot, waiting.
- Use "I" for actions you take, "we" for company policy.
- Do not blame the customer, even when the cause is user error. "That setting is easy to miss; it is under Billing" does the same work without the sting.
- Cut words that sound like a script: "kindly", "please be advised", "as per", "rest assured", "valued customer".
- Match their language level. A developer who sent a stack trace wants technical detail. A shop owner who wrote two lines wants the short version.

## Before and after

Hypothetical ticket: "I changed my email in settings and now I can't log in. I've tried resetting my password three times and never get the email. I have a client presentation at 2pm."

Weak draft:

```text
Hi, thanks for reaching out! We're sorry for the inconvenience. Please try resetting your password. Let us know if you have any other questions!
```

Problems: suggests the step they already tried, ignores the deadline, no cause, no next step.

Better draft:

```text
Hi Sana,

The reset emails are most likely going to the new address you entered when you changed it, not the old one. Please check that inbox, including the spam folder.

If that inbox has nothing:
1. Reply here from your old email address, the one you used before the change.
2. I will check the new address on the account for a typo. If it needs correcting, I will confirm the change with you through the old address first, so nobody else can take over the account.

I am watching this ticket until you are in, so you are ready before 2pm.

Asad
```

The second version names the likely cause, gives a path that does not repeat what failed, and responds to the deadline. It also does not change the login address just because someone asked by email: that is a classic account takeover route, so the fix goes through the account-access-verification checks. The promise "I am watching this ticket" is only allowed if the agent's user confirms someone really will.

## Checks before handing over the draft

- Every question in the ticket has an answer.
- No step repeats something the customer already tried.
- Facts are confirmed: prices, dates, policy terms, feature names. If the agent is not sure, mark it `[CHECK]` rather than guessing. A confident wrong answer costs more than a slow right one.
- No promise the team cannot keep: no "this will be fixed tomorrow" without a source.
- Links point to real, current help articles. Ask the user for the URL if unknown.
- No private data from another customer, internal notes, or internal ticket links in the customer-facing text.
- Read it as the customer. Would you need to write back? If yes, fix the gap.

## Ask before sending

The agent never sends the reply, closes the ticket, or changes the account. It hands the draft to the user with a short note: what it assumed, what it marked `[CHECK]`, and anything the customer said that should go into an internal note instead of the reply.
