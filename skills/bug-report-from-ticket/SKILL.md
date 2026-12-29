---
name: bug-report-from-ticket
description: Turns a customer's description of a problem into a bug report engineers can reproduce, with steps, expected and actual result, environment, evidence and customer impact, and the one message of questions to send the customer first. Use when someone asks "write a bug report from this ticket", "how do I report this bug to the developers", "engineering can't reproduce it", "what info should I ask the customer for", "bug report template for support" or "escalate a bug to engineering".
license: MIT
---

# Write a Bug Report From a Customer Support Ticket

Customers describe what they felt: "it doesn't work", "it keeps crashing", "the page is blank". Engineers need what happened: on which device, after which click, with which error. Support sits in between. This skill gathers the missing facts with the fewest questions to the customer, tries to reproduce the problem, and writes a report that does not come back with "cannot reproduce".

## Is it a bug?

Before filing, rule out the common non-bugs:

- **Expected behaviour the customer did not expect.** Check the docs or ask the product owner. If the product works as designed but confuses people, that is feedback for the product team, not a bug.
- **Account or data state.** Plan limits, expired trials, permissions, a typo in an email address.
- **Local environment.** Old browser or app version, browser extensions, blocked cookies, a company network or firewall.
- **A known issue.** Search the existing bug tracker or known issues list. If it is already filed, add this customer to it instead of creating a duplicate.

## Ask the customer once, well

Every round trip to the customer costs a day. Ask everything in one message, numbered, with reasons in plain words:

```text
To help our developers find this quickly, could you send:
1. A screenshot or short screen recording of what you see.
2. The exact steps you took just before it happened.
3. Which device and browser (or app version) you are using.
4. Roughly what time it happened, and your time zone.
5. Does it happen every time, or only sometimes?
```

Only ask for what is missing. Never ask for passwords. If logs or console output would help, give simple instructions or ask the user whether the company has a standard guide to link.

Browser network captures (HAR files) and some logs contain session cookies and tokens that let anyone holding the file act as that user. Ask for them only through the company's secure upload route, follow its redaction guidance, never paste them into a ticket thread or chat channel, and delete them when the bug is closed.

## Reproduce it

Try the steps yourself, or ask the user to, in an environment as close as possible to the customer's:

- Same plan and role. Many bugs only show up for one permission level.
- Same browser or app version.
- Same data shape where possible: a long name, an unusual character, a large file, an empty field.

Record the result honestly: reproduced every time, reproduced sometimes, or not reproduced. A bug that support cannot reproduce can still be filed, but it must say so and include everything known.

If the agent has access to test or staging accounts, it uses only those. It does not act inside a customer's real account without the user's approval and, where policy requires it, the customer's consent.

## Write the report

```text
TITLE: [Area] What fails, under what condition
  e.g. "Invoices: PDF download returns blank page when company name contains '&'"

SUMMARY: One or two sentences.

STEPS TO REPRODUCE:
1. Log in as an admin on the Business plan.
2. Go to Billing > Invoices.
3. Click Download on any invoice.

EXPECTED: The invoice PDF downloads.
ACTUAL: A blank tab opens. No file downloads.

REPRODUCED: Yes, every time, in [browser and version] on [OS].
NOT REPRODUCED: When the company name has no '&'.

ENVIRONMENT: plan, role, device, OS, browser or app version, region.
EVIDENCE: screenshots, recording, error text copied exactly, request IDs, timestamps with time zone.
IMPACT: customers reporting so far, links to their tickets, whether a workaround exists, any money or deadline involved.
WORKAROUND: what customers can do meanwhile, if anything.
```

Keep the title specific. "Downloads broken" is the title of a hundred tickets. A good title lets an engineer recognise a duplicate.

## Facts versus guesses

Mark which is which. "The error appeared after Tuesday's release" is a guess unless you checked the release time against the first report. Engineers trust support reports more when guesses are labelled: "Possibly related to the new export setting, not confirmed."

Leave out customer personal data that is not needed to reproduce. Link to the ticket instead of pasting the whole conversation.

## After filing

- Link the bug to every related ticket, so impact is countable and customers can be told when it is fixed.
- Tell the customer it has been reported, any workaround, and that the team will update them. Do not promise a fix date unless engineering has given one.
- When the fix ships, send the follow-up. Customers remember the company that came back to them.

The agent writes the report and the customer messages as drafts. It files in the bug tracker or contacts engineering only when the user confirms.
