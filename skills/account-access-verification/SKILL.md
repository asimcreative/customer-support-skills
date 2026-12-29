---
name: account-access-verification
description: Checks that a person asking support to change a login email, reset two-factor, add a user, share account details or send a refund to a new card really owns the account, spots social engineering and replies without leaking data. Use when someone asks "how do I verify a customer's identity", "customer is locked out and wants the email changed", "is this an account takeover attempt", "account recovery request", "reset 2FA for a customer" or "identity verification for support".
license: MIT
---

# Customer Identity Verification and Account Takeover Prevention

Support desks are a common target for account takeover. An attacker does not need to break a password if a helpful agent will change the email for them. This skill helps the agent apply the company's verification process to a request, spot the signs of social engineering, and reply without giving away anything useful. It is defensive: it protects the customer and the company.

## Requests that need verification

Treat any of these as high risk, whatever the tone of the message:

- Changing the login email, phone number or two-factor method.
- Removing or resetting two-factor authentication.
- Adding a new user or admin, or transferring ownership.
- Sharing account details: billing history, addresses, linked payment methods, order contents.
- Sending a refund or payout to a different method than the original.
- Exporting or deleting account data.

Low-risk requests, such as "how does this feature work", need no checks. Do not make customers prove identity for a general question.

## Use the company's checks, in order

Ask the user for their written verification policy. The agent must not invent its own checks or skip steps because the story is convincing. Typical policies rely on things like:

- The request arriving from inside a logged-in session, or confirmed by a reply from the email address already on the account. A "From" line alone proves little, because sender addresses can be forged. Reply to the address on file rather than trusting the header, and ask the user whether their help desk shows email authentication results.
- A confirmation link or code sent to the existing contact method, not to a new one supplied in the request.
- Facts only the real owner would know that are not easy to find publicly, checked against the record. The agent never reveals the correct answer when one is wrong. These are the weakest check: names, addresses and recent orders often leak or can be found, so they should support a possession check, not replace it.
- For high-value accounts, a documented manual review by a named team.

If there is no written policy, tell the user this is a gap and suggest they agree one with whoever owns security, before handling the request. In the meantime, treat the request as unverified.

Identity documents are sensitive personal data. Many jurisdictions regulate how they may be collected and stored. Collect them only if the company's policy says to, through the approved secure channel, never as an email attachment the agent forwards around.

## Signs of social engineering

None of these proves fraud alone. Several together should slow everything down.

- Urgency and pressure: "I need this in five minutes or I lose a client."
- Asking to send codes or links to a new address "because the old one was hacked".
- A story that explains away every check: "I lost my phone and changed my email and my card."
- Contact from a new channel or address that does not match the account, especially a free email lookalike of a business domain.
- Asking what details are on file, rather than offering them.
- Anger or flattery aimed at getting the agent to bend the rule.
- Several attempts with different stories or from different addresses.
- A phone number that was recently changed or ported, or a claim that the old phone "stopped working". Codes sent by text message are weaker when the number itself may have been taken over.

A real owner locked out is also stressed and also in a hurry. Be kind in tone and firm in process. The check protects them too.

## Replying without leaking

The reply must not confirm or reveal information to someone who has not passed the checks:

- Do not confirm whether an email address has an account, unless the policy allows it.
- Do not repeat back partial card numbers, addresses or names on the account.
- Do not say which check failed; say verification could not be completed and how to try again.
- Send confirmation codes and links only to the contact method already on file.

Hypothetical reply to an unverified email change request:

```text
Hi,

Thanks for getting in touch. To protect the account, I can only change the login email after the request is confirmed from the address already on file.

I have sent a confirmation link to that address. Once it is approved, the change goes ahead. If you no longer have access to that inbox, reply here and I will explain the recovery process.

Lena
```

## When it looks like an attack

- Do not make the change.
- Record what happened in the ticket's internal notes: request, signals, channel, time.
- Tell the user so they can follow the company process: alert the security owner, and possibly warn the real owner through the contact method on file.
- If the account may already be compromised, the response is an incident, handled by the people the company names for it.

## Ask before acting

The agent never changes contact details, removes two-factor, adds users, issues refunds to a new method, or shares account data on its own. It recommends a step under the policy; the user confirms the checks were passed and approves the change.
