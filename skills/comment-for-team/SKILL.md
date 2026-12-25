---
name: comment-for-team
description: Add an internal comment to a GoHighLevel conversation that only the team sees, with a mention of a colleague if wanted. Use when someone says tell the team, add an internal comment, tag or mention a colleague, or hand over a conversation, without the customer seeing it.
---

# Comment for the team

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so adding comments is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Prepare

1. Find the conversation as in [reading threads](../../references/reading-threads.md). Know exactly which customer it is about.
2. Look at the last 20 messages. If the same comment is already there, show it and ask before adding another.
3. A colleague to mention needs a user ID. Take it from the conversation (`assignedTo`) or from messages they sent (`userId`), and check the name with `ghl_users_get_getuser_e827a925`. Not found: write the name as plain text and say that this person gets no notification. Do not guess an ID.

## Write

One to four short sentences a colleague understands a month later: what happened, what was agreed, what to do next and by when. Write "tomorrow" as a date. Facts about the customer, no judgement: "asked for a call after 5 pm", not "annoying".

Card numbers, passwords and health details do not belong in a comment. Leave them out and say so.

## Show and add

Show the customer's name, the full comment, who is mentioned, and one clear line: **the customer does not see this**. Then ask one question: add this comment?

After the yes, following [before any change](../../references/approval.md), call `ghl_conversations_post_sendanewmessage_87590caf` with `type: "InternalComment"`, `contactId`, `message`, `status: "pending"` and `mentions`, a list of user IDs, empty if nobody is mentioned. A mention stands in the text as `@name<userId>ID</userId>` with the same ID in `mentions`. Details: [sending](../../references/sending.md).

Check the `type` twice. With another type the same text would go to the customer, and that cannot be taken back. If HighLevel declines the comment, stop and report it. Never try again as SMS or email.

Read the thread again and confirm that the row is a team comment, not a message.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). A note on the contact card is something else: it belongs to the person, not to the thread. Not signed in: give the comment ready to paste as an internal comment in GoHighLevel, and remind the person to choose that and not a message.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
