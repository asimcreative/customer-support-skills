---
name: feature-request-handling
description: Replies to a customer asking for a feature the product does not have, honestly and without roadmap promises, offers a workaround, records the problem behind the request so the product team can count it, and tells customers when it ships. Use when someone asks "how do I reply to a feature request", "customer wants a feature we don't have", "can I say it's on the roadmap", "how to track feature requests", "say no to a customer feature request" or "tell customers a feature shipped".
license: MIT
---

# Reply to Customer Feature Requests and Track Them

When a customer asks for a feature, support holds two things at once: a person who needs to get something done today, and a signal that may shape the product. Most teams waste both: the reply says "great idea, passed to the team" and the request disappears. This skill handles the customer honestly and records the request so it is useful later.

## Find the job behind the request

Customers ask for solutions. "Add a dark mode" may mean "my eyes hurt at night". "Let me export to a spreadsheet" may mean "my accountant needs a monthly report". Before replying, look for:

- **What they are trying to do**, and what they do today instead.
- **How often** they hit this, and **what it costs** them.
- **Who they are**: plan, team size, how long they have been a customer. Ask the user what fields matter to their product team.
- **Whether it already exists.** Many requests are for features that are there but hidden or named differently. Check the docs and ask the user before saying no.

If the problem is clear, there may be a workaround today: another feature, an integration, a manual process. That is often the most useful part of the reply.

## The reply

Three parts, in order:

1. **Straight answer.** "There is no way to schedule reports at the moment." Do not make them read three lines to find out.
2. **Something useful now.** A workaround, a related feature, or an honest "I do not have a workaround for this."
3. **What happens to the request.** That it has been recorded with their use case, and whether they will hear back. Only promise a follow-up if the team really sends one.

What to avoid:

- **Roadmap promises.** Do not say "coming soon", "planned for next quarter" or "the team is working on it" unless the product team has said so publicly and approved support saying it. Unkept roadmap promises turn into angry tickets later.
- **False enthusiasm.** "Great idea!" to every request sounds like a script and implies it will be built.
- **Arguing.** If the product deliberately does not do this, a short reason is fine. A debate is not.

Hypothetical reply:

```text
Hi Ayesha,

You are right that invoices can only be downloaded one at a time right now. There is no bulk download yet.

For your month-end, the Billing > History page has an "Export CSV" button that gives every invoice amount and date in one file. Your accountant may find that enough for reconciliation.

I have logged your request with the detail that you need all invoices for a month as PDFs for your accountant. I cannot promise if or when it will be built, but if it is, I will let you know on this thread.

Bilal
```

## Record it so it counts

A request is only useful if it can be counted and read later. Ask the user where requests are tracked (a tag, a board, a spreadsheet). For each one record:

```text
Request (short title in customer terms):
Problem behind it:
Current workaround:
Customer, plan, ticket link:
Frequency or impact, as the customer described it:
Date:
```

- Link each new request to an existing one for the same problem, rather than creating a new entry. Count of linked customers is more useful than a pile of near-duplicates.
- Keep the customer's words. Product teams value direct quotes.
- Separate bugs from requests. "The export is broken" is a bug; "the export should include tax" is a request.

## Reporting requests to the product team

When asked for a summary, group requests by the underlying problem, not by the solution named. Show for each group: number of customers, plan mix, sample quotes, workarounds in use. Avoid ranking by raw count alone; one request from many small accounts and one from a large account mean different things, and that weighting is the product team's call.

## Closing the loop

When a requested feature ships, the tracked links make it possible to tell everyone who asked. Draft a short, personal message pointing to the help article. The agent prepares the list and the message; it does not send bulk messages without the user's OK, and it checks that each person is still a customer who agreed to receive email of that kind.
