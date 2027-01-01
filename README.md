# Customer Support Skills: 19 agent skills for customer service and help desk teams who need clear ticket replies, calmer angry customers, fair refunds and a help center that answers questions

**Customer Support Skills is a free, open-source collection of 19 agent skills for customer service and help desk work: writing ticket replies, responding to angry customers, handling refund requests, escalating tickets, building canned responses, writing knowledge base articles and reporting support metrics such as first response time and CSAT. Each skill is a SKILL.md file that teaches an AI agent what to find out first, the order of work, the traps and the checks for one support task, and it drafts for a person to approve. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/customer-support-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/customer-support-skills/actions/workflows/ci.yml) [![Skills: 19](https://img.shields.io/badge/skills-19-0c6b4e.svg)](#all-19-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/customer-support-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/customer-support-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/customer-support-skills --skill ticket-reply-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/customer-support-skills
/plugin install customer-support-skills@customer-support-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 19 skills

| Skill | What it does |
| --- | --- |
| [account-access-verification](skills/account-access-verification/SKILL.md) | Checks that a person asking support to change a login email, reset two-factor, add a user, share account details or send a refund to a new card really owns the account, spots social engineering and replies without leaking data. |
| [angry-customer-de-escalation](skills/angry-customer-de-escalation/SKILL.md) | Drafts a reply that calms an angry, upset or threatening customer by naming the real problem and its cost, owning what went wrong once, offering a concrete fix or choice and setting firm limits on abuse, without grovelling or arguing. |
| [bug-report-from-ticket](skills/bug-report-from-ticket/SKILL.md) | Turns a customer's description of a problem into a bug report engineers can reproduce, with steps, expected and actual result, environment, evidence and customer impact, and the one message of questions to send the customer first. |
| [feature-request-handling](skills/feature-request-handling/SKILL.md) | Replies to a customer asking for a feature the product does not have, honestly and without roadmap promises, offers a workaround, records the problem behind the request so the product team can count it, and tells customers when it ships. |
| [help-center-article-writer](skills/help-center-article-writer/SKILL.md) | Writes or rewrites a help center article, knowledge base page, FAQ entry or how-to guide so customers find it with their own search words, get the answer in the first lines and follow steps that match the screen without contacting support. |
| [help-center-gap-audit](skills/help-center-gap-audit/SKILL.md) | Audits a help center or knowledge base against real tickets and search logs to find missing articles, wrong or outdated ones, duplicates and articles nobody can find, then ranks the fixes by the tickets they could prevent. |
| [live-chat-replies](skills/live-chat-replies/SKILL.md) | Drafts live chat and messaging support replies where speed and rhythm matter, with a fast first reply, short messages, honest hold messages, several chats at once, clean transfers and a written recap at the end. |
| [outage-customer-updates](skills/outage-customer-updates/SKILL.md) | Writes customer messages during an outage or incident, from the first status page post through updates, the bulk reply for the ticket flood and in-app banners to the all-clear and the post-incident summary, honest about what is known and always with a next update time. |
| [privacy-request-routing](skills/privacy-request-routing/SKILL.md) | Spots privacy requests in the support queue, such as a copy of my data, delete my data, correct my records or stop using my data for marketing, records when they arrived, verifies the requester, routes them to the privacy owner and replies without legal claims. |
| [public-review-response](skills/public-review-response/SKILL.md) | Drafts public replies to bad reviews and social media complaints, such as one-star reviews, app store reviews and angry posts, that stay calm, reveal no personal data, move the fix to a private channel and read well to future customers. |
| [refund-request-handling](skills/refund-request-handling/SKILL.md) | Handles a refund, return or cancellation request by checking the written policy and the customer's consumer rights, choosing full, partial, credit or no refund with the arithmetic shown, and drafting a clear yes, no or partial reply for a person to approve. |
| [support-macro-library](skills/support-macro-library/SKILL.md) | Builds, rewrites and maintains a library of support macros, canned responses, saved replies and email templates that sound human, have clear fill-in fields, stay correct after product changes and are easy to find. |
| [support-metrics-report](skills/support-metrics-report/SKILL.md) | Builds a customer support metrics report or KPI dashboard (first response time, resolution time, backlog age, reopen rate, CSAT and contacts per customer) with written definitions, medians and 90th percentiles instead of misleading averages, and a short read-out of what changed and why. |
| [support-quality-review](skills/support-quality-review/SKILL.md) | Reviews solved support tickets against a clear QA scorecard (correct answer, completeness, process, customer effort and tone), with fail-the-ticket rules and calibration, and turns findings into specific coaching notes instead of vague scores. |
| [support-voice-guide](skills/support-voice-guide/SKILL.md) | Writes a customer support tone of voice and style guide for a team, with voice choices shown by example, words to use and avoid, how to apologise, say no and write about money and bugs, and formatting rules, so replies sound like one company. |
| [ticket-backlog-cleanup](skills/ticket-backlog-cleanup/SKILL.md) | Plans a recovery from a large support ticket backlog by sizing it against inflow and capacity, sorting old tickets into buckets, writing honest catch-up replies, merging duplicates, closing stale tickets safely and setting a daily limit so it does not grow back. |
| [ticket-escalation-handoff](skills/ticket-escalation-handoff/SKILL.md) | Decides whether a support ticket should be escalated, to whom and how urgently, then writes the internal handoff note so the next team can act without rereading the thread, plus the holding reply that tells the customer what happens next. |
| [ticket-reply-writer](skills/ticket-reply-writer/SKILL.md) | Drafts a reply to a customer support ticket or email that answers the real question in the first lines, gives numbered steps with the exact screen labels, sets an honest next step and matches the company tone, ready for a person to review and send. |
| [ticket-triage-tagging](skills/ticket-triage-tagging/SKILL.md) | Sorts incoming support tickets by priority, type and owner, flags urgent words and spikes that point to an outage, and designs or cleans up a small, consistent ticket tagging scheme so reports mean something. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| A customer sent a long, confusing email and I don't know how to answer so they don't have to write back. | [ticket-reply-writer](skills/ticket-reply-writer/SKILL.md) |
| This customer is furious and says they will leave a bad review. What do I say? | [angry-customer-de-escalation](skills/angry-customer-de-escalation/SKILL.md) |
| They want a refund outside our policy. Should we say yes, and how do I say no nicely? | [refund-request-handling](skills/refund-request-handling/SKILL.md) |
| Someone emailed saying they're locked out and asked us to change the account email. Is that safe? | [account-access-verification](skills/account-access-verification/SKILL.md) |
| Our site is down and tickets are pouring in. What do we post on the status page? | [outage-customer-updates](skills/outage-customer-updates/SKILL.md) |
| We have hundreds of unanswered tickets after the holidays. Where do we start? | [ticket-backlog-cleanup](skills/ticket-backlog-cleanup/SKILL.md) |

## Who it is for

For support agents, team leads and founders who answer customers themselves, from a one-person shop to a growing help desk team. You get skills that draft replies a customer can act on without writing back, turn angry threads around, write escalation notes engineers can use, decide refunds against the written policy and the customer's legal rights, protect accounts from takeover, and grow a help center from real tickets. The agent drafts and checks; a person on the team approves and sends every reply, refund and account change.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the ticket-reply-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How do you respond to an angry customer?

Restate their problem in specific words, including what it cost them, own the part that was the company's fault once and plainly, then give a concrete fix or a real choice with a time for the next step. Keep it short, and set a calm boundary if the messages become abusive.

### What makes a good customer support reply?

It answers the real question in the first lines, gives numbered steps using the exact labels on screen, says what happens next and when, and gives one clear way to come back. The test is whether the customer can act without writing back.

### How do I say no to a refund request politely?

Give the decision in the first two lines, explain the reason in plain words, and offer the best alternative the policy allows, such as credit or a plan change. Check first that the customer has no legal right to a refund where they live, because consumer law can override store policy.

### When should a support ticket be escalated?

When the fix needs access or authority the current person does not have, when it is a likely bug or security issue affecting others, or when someone's safety or a legal threat is involved. Escalate with a handoff note that states the impact, the exact ask and what was already tried.

### How do you calculate first response time?

Measure the time from when the ticket was created to the first public reply from a person, not an automatic acknowledgement, and say whether you count calendar hours or business hours. Report the median and the 90th percentile rather than the average, and show the unanswered backlog next to it, because tickets with no reply yet are left out of the number.

### Can these skills send replies or issue refunds by themselves?

No. The skills tell the agent to draft and check, then hand over to a person. Sending replies, issuing refunds, changing accounts, bulk actions and public posts all wait for the user's explicit approval.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/customer-support-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
