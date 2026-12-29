---
name: outage-customer-updates
description: Writes customer messages during an outage or incident, from the first status page post through updates, the bulk reply for the ticket flood and in-app banners to the all-clear and the post-incident summary, honest about what is known and always with a next update time. Use when someone says "we are down", "write a status page update", "outage message to customers", "incident communication template", "customers are flooding us about an outage" or "tell customers the issue is fixed".
license: MIT
---

# Outage Communication and Status Page Updates for Customers

During an outage, support becomes the voice of the company. Customers forgive a lot if they hear early, often and honestly. They do not forgive silence, or an update that turns out to be wrong. This skill writes the messages; the technical team owns the facts, and a named person approves every public post.

## Before the first post

Get these from the incident lead or the user. If any is unknown, the message says so rather than guessing.

- **What customers experience.** In their terms: "cannot log in", "payments fail at checkout", "emails delayed". Not "elevated error rates on the auth cluster".
- **Who is affected.** All customers, a region, one plan, one feature.
- **When it started**, with time zone.
- **Workaround**, if any.
- **Who approves** public text. Outage messages can have legal and contract weight, especially around data or security; anything touching those goes to whoever the company names for it.

Do not wait for a cause to post the first update. "We know, we are working on it" is the most valuable message, and it is most valuable early.

## Update templates

Status updates follow a progression. Fill in what is known and remove lines that do not apply.

**Investigating:**

```text
[Time, time zone] We are looking into reports that [what customers see]. [Who is affected, if known.] We will post an update by [time].
```

**Identified:**

```text
[Time] We have found the cause of [problem] and are working on a fix. [Workaround, if any.] Your data is [state ONLY what the incident lead has confirmed]. Next update by [time].
```

**Monitoring:**

```text
[Time] A fix is in place and [feature] is working again for most customers. We are watching closely. If you still see [problem], [action, such as refresh or log out and back in].
```

**Resolved:**

```text
[Time] This is fixed. [Feature] has been working normally since [time]. [Anything customers need to do, such as retry a failed payment.] We are sorry for the disruption to your work.
```

Rules for every update:

- Always give the next update time, and post at that time even if there is no news. Pick an interval the team can actually keep.
- Never post an estimated fix time unless the engineers give one and agree to it being public.
- Never say "no data was affected" unless that has been confirmed. If unknown, leave it out or say it is being checked.
- No blame on a vendor, a partner or a person in public updates. That conversation happens elsewhere.
- Plain words. Name the feature as customers know it.
- Each post may go out by email or text to everyone subscribed to the status page, so a post is a bulk send. Do not post "Resolved" until the incident lead confirms; a fix that is still being watched is "Monitoring". The agent drafts; the approver publishes each update.

## The ticket flood

When tickets pile up about the same outage:

1. Ask the user to create one parent ticket or tag, and link or tag every related ticket to it, so all can be updated together.
2. Draft one short bulk reply: acknowledge, point to the status page, give the workaround, promise a follow-up when it is fixed.
3. Do not close these tickets on the first reply. They stay open until the resolved message goes out.
4. Watch for tickets that are not the outage but look like it; those must be pulled back into the normal queue.
5. Prepare the resolution reply in advance, so it can go out minutes after the all-clear.

Sending bulk replies affects many customers at once. The agent drafts the text and the selection criteria; the user confirms before any bulk send.

## After it is over

For a significant incident, customers may need a short summary. Draft it with the incident lead:

- What happened, in plain terms.
- How long, and who was affected.
- What has been done to stop it happening again, only things that are actually done or committed.
- Anything the customer should do, such as retry failed actions.
- An apology that names the impact.

Credits or compensation are a business decision and may depend on contracts or service commitments. The agent does not offer them; it asks the user whether any apply and how they will be applied.

## Check before posting

- Times include a time zone.
- Nothing claims more than the incident lead confirmed.
- The next update time is set and someone owns it.
- Banner, status page, social post and bulk reply all say the same thing.
- The approver has seen the final text.
