---
name: schedule-message
description: Schedule one GoHighLevel SMS or email for a later date and time, show which scheduled messages wait for a person, and cancel them, after approval. Use when someone says send this tomorrow, on Monday or at 9, or text later, asks which message is scheduled for a person, or wants to stop, cancel or change a message scheduled for one person.
---

# Schedule a message

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so scheduling messages is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Schedule

1. Find the person and the thread as in [reading threads](../../references/reading-threads.md). Look for a scheduled message with the same content that is already waiting.
2. Text: the person's own words, or write it as an answer to the thread. It has to be right on the day it arrives: "tomorrow" and "today" are read then, not now. Use a weekday and a date instead.
3. Time: full date and time in the location's time zone from `get_location_summary`. No time given: suggest 9 am on a working day. If the contact's `timezone` differs, say what time it is for them. Between 9 pm and 8 am their time: ask whether that is meant. Never in the past.
4. Show person, channel, full text, weekday, date and time with the zone, and that it can be cancelled until it goes out. One question: schedule this?
5. After the yes, following [before any change](../../references/approval.md) and [sending](../../references/sending.md), send it with `scheduledTimestamp`.
6. Read the thread again. The message has to be there with the status `scheduled`. If it says `sent` or `delivered`, it went out at once: tell the person immediately.

## See what is waiting

For one person: read the thread and pick the messages with status `scheduled`. Show the text and, if the data has it, the time. There is no single list of all scheduled messages here; say so when asked for everybody, and offer to check named people.

Messages that a workflow or a campaign will send later may not appear in the thread. Do not say "nothing will go out"; say "no scheduled message in this conversation".

## Cancel or change

Show the person, the text and the time it would go out, ask, and after the yes, following [before any change](../../references/approval.md):

- SMS or chat: `ghl_conversations_delete_cancelascheduledmessage_b4af4d9f` with the message ID.
- Email: `ghl_conversations_delete_cancelascheduledemailmessage_8c8fc05b` with `emailMessageId` from the send answer, else the ID in `meta.email.messageIds`. No ID found: say so and have the person cancel it in Conversations.

Read the thread again to confirm. To change the text or the time, show the old and the new text and time together and get one yes for both steps. Then cancel first, check that it is gone, then schedule the new one. This order avoids two messages. If it already went out, say so; it cannot be taken back.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the text and give the date and time to set in GoHighLevel.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
