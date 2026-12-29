---
name: refund-request-handling
description: Handles a refund, return or cancellation request by checking the written policy and the customer's consumer rights, choosing full, partial, credit or no refund with the arithmetic shown, and drafting a clear yes, no or partial reply for a person to approve. Use when someone asks "should we refund this customer", "how to deny a refund politely", "refund denial email", "customer wants their money back", "partial refund reply", "refund outside our policy" or "customer cancelled and wants a refund".
license: MIT
---

# Refund Request Handling and Polite Refund Denial Replies

A refund decision touches money, the law and the relationship at once. The goal is a decision that follows the written policy, respects the customer's legal rights, treats similar customers the same way, and is explained so plainly that even a "no" does not need a second email. The agent helps decide and drafts. A person with authority approves, and the person who processes the payment does so in the payment system themselves.

## Gather the facts first

- The company's written refund and return policy, in its current version. Ask the user for it. If there is none, say so: decisions will be inconsistent until one exists.
- What was bought, when, for how much, and how it was paid.
- The reason the customer gives, and any evidence: photos of damage, error logs, usage records, delivery tracking.
- What has already happened: partial use, earlier refunds or credits, a promise made by another agent.
- Where the customer is. Consumer protection law differs by country and sometimes by state or province. Some places give rights to cancel online purchases within a set period, or to a repair, replacement or refund for faulty goods, whatever the store policy says. The agent must not quote periods or rules from memory: tell the user to check the official consumer authority for the customer's location, or ask their legal adviser.
- Whether a payment dispute or chargeback is already open. If so, the reply and the refund may need to go through whoever handles disputes, to avoid refunding twice.

## Choose an outcome

Work through these in order and stop at the first that fits:

1. **Legal right applies.** The customer is entitled; refund or remedy as the law requires. Policy cannot override it.
2. **Policy covers it.** Inside the window and conditions: approve as written.
3. **Our fault.** A bug, wrong item, missed delivery or billing error caused the problem: approve, even if outside the window, subject to the approver's OK.
4. **Outside policy, good case.** Long-time customer, small amount, honest mistake: consider an exception. Exceptions need a named approver and a note on the account, so the next agent sees it.
5. **Outside policy, no special reason.** Decline, and offer whatever is possible instead.

Options between yes and no often fit better than either: partial refund for partial use, store credit, an extension, a downgrade to a cheaper plan, an exchange. Offer what the policy and approver allow; never invent an offer.

Consistency matters. If two customers in the same situation get different answers, one of them will find out. Keep a short log of exceptions and the reason for each.

## Drafting the reply

**Approved:**

- Say the refund is approved in the first line.
- State the amount, the payment method it goes back to, and roughly how long the bank or card provider usually takes to show it. Ask the user for the timing their payment provider states; do not invent days.
- Say whether anything is needed from the customer, such as returning an item, and how.

**Declined:**

- Give the decision in the first two lines; do not bury it under sympathy.
- Give the reason in plain words, citing the policy point without quoting legal-sounding clauses at them.
- Offer the best alternative available.
- Tell them how to ask for a review if the team has an appeal path.

Hypothetical decline:

```text
Hi Omar,

I have looked at your request, and I am not able to refund the annual plan you bought in January. Our refund window for annual plans is [N] days from purchase, and your account shows regular use since then.

What I can do is switch you to the monthly plan at your next renewal on [DATE], so you are not charged for another full year. If you want that, reply "switch" and I will set it up.

If you think I have missed something about your situation, tell me and I will ask a manager to review it.

Hina
```

**Partial:**

- Say what is refunded and what is not, with the arithmetic shown so it can be checked.
- Hypothetical: an annual plan of 120, cancelled after 3 of 12 months, under a policy that refunds unused whole months. Refund = 120 x 9 / 12 = 90. If the policy also deducts a fee or excludes a discount, show that line too.

If the original sale had an invoice with tax on it, a refund may need a matching credit note and a tax adjustment, and the rules differ by country. Ask the user how their finance team or accountant records refunds; do not work out tax amounts in the reply.

Cancelling and refunding are separate actions. Stopping the next renewal does not return money already paid, and a refund does not always cancel the plan. Say clearly which of the two the customer is getting.

## Signs of abuse, handled fairly

Repeat refund requests, claims that conflict with tracking or usage data, or pressure to refund to a different card than the one charged can be signs of fraud. Flag the pattern to the user with the evidence; do not accuse the customer in the reply. Refunds should go back to the original payment method unless the policy and payment provider say otherwise.

## Before anything is sent

Confirm with the user:

- The decision and the amount, approved by someone with authority to approve it.
- That the refund is not already in progress through a dispute.
- The exact wording of any offer.

The agent never issues a refund, cancels a subscription, or promises money in a reply without that confirmation.
