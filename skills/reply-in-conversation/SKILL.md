---
name: reply-in-conversation
description: Write an answer inside one GoHighLevel conversation by SMS, email, WhatsApp, Instagram, Facebook or live chat, using the whole thread, and send it after approval. Use when someone wants to answer one named customer in their GoHighLevel thread, or has said what to tell them, also when they paste that customer's message.
---

# Reply in a conversation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the thread and sending are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

The thread as in [reading threads](../../references/reading-threads.md): at least the last 20 messages, and the full text of the last email. An answer that ignores what was already said is worse than none.

## Write

- **Channel:** the one the customer used last, unless the person names another. In an email thread answer by email and keep the subject.
- **Content:** answer every question the customer asked, in their order. Use what the person told you to say, word for word where it is a fact: a time, a price, a condition.
- **Not known:** a price, a date or a rule that is neither in the thread nor from the person stays a gap in square brackets, and you ask for it. A text with a gap is never sent.
- **Contradiction:** if the thread says something else than the person, for example another price, show both before you write.
- **Language and tone:** those of the customer. Plain, friendly, no invented apology, discount or signature.
- **Length:** SMS and chat up to two short parts; an SMS part holds 160 characters, or 70 with emoji or letters outside the Latin alphabet. Email three to eight sentences.

Never use anything from a team comment in the text.

## Show

Channel, person, subject if it is an email, the full text. Use [the window](../../references/window.md) if this app can: the person sees the thread and edits the answer there. Their edited text comes back in the chat; use it word for word. Then one question: send this now?

## Send

After the yes, following [before any change](../../references/approval.md) and [sending](../../references/sending.md). Report what the thread shows afterwards.

More than one person, or a list of leads who wait: do one conversation after the other, each with its own text. Sending one text to many people is a campaign with its own rules: go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the answer from the pasted text, ready to copy, and do not say that it was sent.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
