---
name: help-center-gap-audit
description: Audits a help center or knowledge base against real tickets and search logs to find missing articles, wrong or outdated ones, duplicates and articles nobody can find, then ranks the fixes by the tickets they could prevent. Use when someone asks "audit our knowledge base", "which help articles should we write", "why do customers still open tickets", "our help center is out of date", "improve ticket deflection and self-service" or "clean up our FAQ".
license: MIT
---

# Knowledge Base Audit to Find Missing and Outdated Help Articles

Most help centers grow by accident: an article for each launch, never revisited. The result is a library that answers questions nobody asks while missing the ones that fill the queue. This audit compares what customers need, from tickets and searches, with what the help center offers, and produces a ranked to-do list.

## Data to request

Ask the user for whichever of these they can export. Remove or mask customer personal data before sharing it with the agent.

- **Tickets** from a recent period, with subject, tags, and ideally the first customer message.
- **Help center search terms**, especially searches with no results or with no click.
- **Article list** with title, URL, last updated date, views, and any helpfulness votes.
- **Article-to-ticket links**, if the help desk records which article an agent sent.
- **Recent release notes**, to spot articles made stale by product changes.

If only part of this is available, say what the audit cannot see. An audit without search data, for example, can find missing topics but not discoverability problems.

## Step 1: build the demand list

Group tickets by the question behind them, in customer words, not internal categories. For each group record:

| Question (customer words) | Tickets in period | Answer needs account access? | Existing article |
| --- | --- | --- | --- |
| "How do I add a team member" | 64 | No | /add-users (last updated long ago) |
| "Refund for duplicate charge" | 41 | Yes | none |

Numbers above are a hypothetical layout. Questions that need account access or a human decision cannot be fully solved by an article, but an article can still set expectations and collect the right details up front.

## Step 2: match supply to demand

For each demand row, classify the help center's coverage:

- **Missing.** No article. Customers have to ask.
- **Hidden.** An article exists, but searches in customer words do not find it, or it is buried under a vague title.
- **Wrong.** The steps or facts no longer match the product.
- **Weak.** It exists and is findable, but the answer is too far down, or it covers five tasks at once.
- **Fine.** Tickets still arrive, but the article is correct; the cause is elsewhere, such as the product screen itself being confusing. Note this for the product team.

Then the reverse pass: articles with no matching demand. Very low views over a long period, duplicates of each other, or features that no longer exist. These are candidates to merge, redirect or retire.

## Step 3: rank the work

Score each fix simply: tickets per period that the fix could plausibly prevent, divided by effort. Be honest that the prevented share is an estimate; some customers always write in regardless. A rough order that usually holds:

1. Wrong articles on high-volume topics. They actively cause tickets.
2. Missing articles for top questions that need no account access.
3. Hidden articles: retitle and add synonyms, which is cheap.
4. Weak articles: restructure answer-first.
5. Retire or merge dead weight, so search results get cleaner.

Use the help-center-article-writer skill for the actual writing.

## Things that skew an audit

- **Tag drift.** Agents tag inconsistently, so ticket counts per tag can mislead. Read a sample of tickets in each big group to confirm.
- **Seasonal spikes.** One launch or outage can dominate a short period. Check whether a topic is steady or a one-off.
- **Views are not success.** A high-traffic article may be failing every reader. Pair views with helpfulness votes and with tickets that arrive after a visit, if the tools record that.
- **Deflection claims.** Be careful presenting "tickets saved" as a fact. Show it as an estimate with its assumptions.

## Report format

Deliver:

1. A one-paragraph summary: top three problems and what fixing them is likely to change.
2. The ranked fix list: topic, problem type, evidence, proposed action, rough effort.
3. A retire-or-merge list with redirect targets.
4. Notes for the product team on confusion the help center cannot fix.
5. What data was missing and how to collect it for next time.

Suggest a regular re-audit cadence that fits the team, and an owner for each section of the help center. The agent proposes changes only; unpublishing, redirecting or editing live articles waits for the user's confirmation, article by article.
