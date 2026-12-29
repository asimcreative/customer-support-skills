---
name: privacy-request-routing
description: Spots privacy requests in the support queue, such as a copy of my data, delete my data, correct my records or stop using my data for marketing, records when they arrived, verifies the requester, routes them to the privacy owner and replies without legal claims. Use when someone asks "customer wants their data deleted", "how to handle a data subject access request (DSAR)", "delete my account and all my data", "GDPR or CCPA request in support" or "right to be forgotten request".
license: MIT
---

# Handle Data Access and Deletion Requests in Customer Support

Privacy laws in many places give people rights over their personal data, such as seeing it, correcting it or having it deleted, and many of these laws set deadlines for responding. Requests often arrive in the support inbox, in ordinary words, and look like any other ticket. Support's job is usually not to decide the legal answer. It is to recognise the request, verify the person, start the clock correctly and hand it to whoever the company names as responsible for privacy.

The rules differ by country and region, and they change. The agent does not quote deadlines, exemptions or legal duties from memory. It tells the user to follow the company's privacy procedure and to check with their privacy lead or legal adviser.

## Spot the request

Customers rarely use legal terms. Treat these as possible privacy requests:

- "Send me everything you have on me." "What data do you store about me?"
- "Delete my account and all my information." "Forget me."
- "Your records about me are wrong, fix them."
- "Stop using my data for marketing." "Stop selling my data."
- "Who did you share my information with?"
- A request made on behalf of someone else, such as a parent, a lawyer or a relative of a deceased customer.

Deleting the account in the app and deleting the person's data may not be the same thing. Do not assume one covers the other; ask the user how their company handles both.

## What to record at once

Many laws count time from when the company received the request, which may be the moment the ticket arrived, not when the privacy team saw it. So record immediately, in an internal note:

```text
Privacy request received: [date and time, time zone]
Channel: [email, chat, form, phone]
Type (as the customer described it): access / deletion / correction / objection / other
Requester: [name, contact used]
On behalf of someone else: yes / no
Customer's location, if stated or on record: [country, region]
Routed to: [privacy owner or queue], at [time]
```

Location matters because it may decide which law applies. Do not guess it from a name or language.

## Verify, proportionately

Before data is sent or deleted, the company must be reasonably sure the requester is the person the data is about, or is authorised to act for them. Use the company's verification process, and see the account-access-verification skill for warning signs. Two traps:

- **Too little:** sending a data export to an attacker is itself a data breach.
- **Too much:** demanding excessive documents can be unlawful in some places and puts off genuine requesters. Ask only for what the procedure requires.

If someone acts for another person, the procedure will say what proof of authority is needed. Support does not decide that alone.

## Reply to the customer

The first reply acknowledges and sets expectations without making legal statements:

```text
Hi Farah,

Thanks for your request to delete your personal data. I have passed it to our privacy team, who handle these requests.

To protect your information, they will first confirm the request comes from you, using [the method in your procedure]. They will then be in touch about next steps.

You do not need to send anything else right now.

Imran
```

Avoid in this reply:

- Promising a completion date unless the privacy owner has set one.
- Saying what will or will not be deleted. Some data may have to be kept for legal reasons, and that decision belongs to the privacy owner.
- Discouraging the request or asking why they want it. Some laws do not require a reason.
- Attaching any personal data. Exports go through the secure method the procedure names.

## When there is no privacy owner

Small companies sometimes have no named person or procedure. If the user says so, tell them this is a gap with legal risk, suggest they get advice on what applies to them, and in the meantime record and acknowledge the request as above so time is not lost. The agent does not invent a procedure and does not pretend to give legal advice.

## Ask before acting

The agent drafts notes and replies and suggests routing. It does not delete accounts or data, export personal data, change marketing consent, or close the ticket. Each of those is done by the responsible person, with the user's confirmation, following the company's procedure.
