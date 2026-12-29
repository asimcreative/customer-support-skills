---
name: help-center-article-writer
description: Writes or rewrites a help center article, knowledge base page, FAQ entry or how-to guide so customers find it with their own search words, get the answer in the first lines and follow steps that match the screen without contacting support. Use when someone asks "write a help article", "turn this ticket into a knowledge base article", "write an FAQ for customers", "our help docs are confusing", "how-to article template" or "rewrite this support doc".
license: MIT
---

# Help Center and Knowledge Base Article Writer

A help article succeeds when the customer who searched for it never opens a ticket. That means three things: they find it with the words they would type, they see the answer before they give up, and the steps match the screen in front of them. This skill writes one article to that standard.

## Start from the question, not the feature

Ask the user, or find in their tickets:

- **The exact phrases customers use.** "Can't log in", "locked out", "forgot password" may all lead to one article. Product names like "Identity Settings" may mean nothing to them.
- **Who is reading.** Admin or end user? First week or power user? On a phone or a desktop?
- **The one task the article covers.** One article, one job. "Managing your account" is a category, not an article. "Change the email on your account" is an article.
- **The current product.** Screenshots or a walkthrough of the real screens, today. Never write steps from memory or from an old doc; ask the user to confirm each label.
- **Plan or role limits.** If only admins or certain plans can do this, the reader must learn that in the first lines, not at step 6.

## Title and opening

Write the title as the task or the question, in the customer's words:

- Good: "Change the email address on your account"
- Good: "Why was I charged twice?"
- Weak: "Email Management Overview"

The first one or two sentences give the answer or say what the article will let them do, plus any requirement: "Account owners can change the login email from Settings. It takes about a minute, and you will need access to both the old and new inbox."

## Steps that work

1. One action per step. "Open Settings, then click Profile" is two steps.
2. Start each step with the place, then the action: "In the top right, select your name."
3. Use the exact on-screen label in bold, with the same spelling and case: **Save changes**.
4. Say what the reader should see after a step that changes the screen: "A green banner confirms the change."
5. Put warnings before the step they apply to, not after.
6. If web and mobile app differ, give separate short sections rather than mixing them.

Screenshots help when a control is hard to find; crop tight and mark the spot. They also go stale, so use only where text is not enough, and note them in the review list.

## When it goes wrong

End with a short section for the two or three most common failures, drawn from real tickets:

```text
If you do not get the confirmation email
- Check spam or junk folders for a message from [SENDER].
- Links expire after [TIME]; request a new one from step 4.
- Still nothing? Contact us and include the new address you entered.
```

Each item should be a fix the reader can try, not just a description.

## Plain language rules for articles

- Short sentences, everyday words. Write "use", not "make use of"; "turn on", not "enable functionality".
- Second person: "you".
- No marketing. The reader has a problem, not a buying decision.
- Avoid "simply" and "just". If it were simple, they would not be reading.
- Explain any unavoidable term once, in a few words.
- Keep it scannable: headings that say what is under them, short lists.

## Findability

- Put the main customer phrase in the title and the first paragraph naturally.
- Add synonyms customers use to the article's search keywords or tags, if the help center supports them.
- Link to it from related articles, and from the product screen it covers, if the product team can add a help link.
- Ask the user for a list of searches that returned no results. Those phrases are free article ideas.

## Review before publishing

- Walk through every step on the live product, or ask the user to. Do it with the role and plan the article targets.
- Check every link.
- Read it on a phone screen.
- Add an owner and a "last reviewed" date, kept in the help center's internal fields if possible.

Hand the article to the user as a draft. The agent does not publish, unpublish, or overwrite live articles without the user's explicit OK, because a live change is seen by every customer at once.
