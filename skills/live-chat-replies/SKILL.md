---
name: live-chat-replies
description: Drafts live chat and messaging support replies where speed and rhythm matter, with a fast first reply, short messages, honest hold messages, several chats at once, clean transfers and a written recap at the end. Use when someone asks "how should I reply in live chat", "live chat scripts for customer service", "customer is waiting in chat", "how to put a chat on hold politely", "handling multiple chats at once" or "how to end a chat politely".
license: MIT
---

# Live Chat Customer Service Replies and Scripts

Chat is not email in a smaller box. The customer is watching the screen, often while doing something else, and silence of a minute feels long. Good chat support is short messages, visible progress and a clear ending. This skill helps the agent draft chat messages and shape the flow of a conversation; a person on the team sends them.

## Opening the chat

- **Reply fast, even if short.** A first message that shows a human is there buys patience: "Hi Zara, I am here. Let me read through what you sent."
- **Read the pre-chat form and page context** if the tool shows them, so you do not ask for the order number they already typed.
- **Restate the problem in one line** if the first message was long or unclear, and ask them to confirm. One wrong guess early wastes the whole chat.
- **Check identity before account changes**, using the account-access-verification skill. Chat is a common channel for takeover attempts.

## Message rhythm

- One idea per message. Two or three short messages read better than one block.
- Steps one at a time when the customer is following along: send step 1, wait for "done", send step 2. For a confident user, a short numbered list is fine.
- Ask one question at a time. A list of four questions gets one answer.
- Plain words and full sentences. Avoid internal shorthand, and avoid slang unless the customer uses it first and the brand allows it.
- Do not paste long macros unedited. A wall of text in chat looks automated.

## Holding and checking

When you need time, say so with a reason and a time:

```text
Let me check your last payment in the billing system. This should take about two minutes.
```

If it takes longer, come back before the customer has to ask:

```text
Still checking, thanks for waiting. The payment record is taking a moment to load.
```

Never leave a chat silent while investigating. If the check will take much longer than a chat can reasonably wait, offer to continue by email and say exactly what they will receive and roughly when. Only give a time the team can keep.

## Several chats at once

Many teams handle more than one chat per person. Ask the user what their usual load is. To keep quality:

- Keep a one-line note per chat: name, problem, what you are waiting for.
- Prioritise the chat whose customer replied most recently and is waiting on you.
- If a chat turns complex or emotional, it needs full attention. Ask the user whether the team can route new chats away from you meanwhile.
- Watch for crossed wires: never send a message to the wrong chat. Read the name before each send.

## Hand off without making them repeat

If another person or team must take over:

- Tell the customer who they are being passed to and why, before you transfer.
- Write the internal note first: problem, what has been tried, what the customer was told, their mood.
- The receiver opens with a line that proves they read it: "Hi Zara, I see the invoice is showing the wrong tax amount and you have already cleared the cache."

## Ending the chat

- Confirm the fix worked, in their words: "Can you see the correct total now?"
- Summarise what was done and anything still pending, in two lines.
- Offer one route back.
- Let them leave first where possible. If they go quiet, send one check-in, then close politely with a note that replying reopens the conversation, if the tool works that way.

```text
Glad it is showing correctly now. To recap: I corrected the tax region on your account and reissued invoice [NUMBER]. If anything else looks off, just start a new chat or reply to the email copy of this conversation.
```

Ask the user whether the tool emails a transcript; if not, offer a short email summary for anything with steps or references.

## Saved chat responses

When building a set of chat snippets, write them shorter than email macros, in several small pieces that can be sent one after another. Mark parts to personalise. Review them with the same care as email macros (see the support-macro-library skill).

## Ask before acting

The agent drafts messages and notes. It does not send chat messages, transfer chats, end chats or change accounts unless the user confirms each action.
