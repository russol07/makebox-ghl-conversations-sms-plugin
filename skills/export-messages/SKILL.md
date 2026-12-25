---
name: export-messages
description: Read all GoHighLevel messages of a period and turn them into a table, numbers and topics for review. Use when someone asks to export or download messages, SMS or emails, how many texts were sent or received, what customers write about, for a weekly or monthly message report, or to check how the team answers.
---

# Export and review messages

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading messages of a period is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Know the frame

Period with dates in the location's time zone; last seven days if none is given. Channels: all, unless the person names one. Purpose: a table to keep, numbers, topics, or how the team answers.

## Read

`ghl_conversations_get_exportmessagesbylocationid_4b5cbb13` with `startDate` and `endDate` as ISO dates with the offset, `sortOrder: "asc"`, `limit: 100`.

- Without `channel` it returns everything **except email**. Email needs a second reading with `channel: "Email"`.
- `total` says how many there are. Next page: `cursor` set to `nextCursor`. A cursor works for two minutes, so read the pages one after another without a break.
- Up to 500 messages without asking. More: say the number and offer a shorter period or one channel.
- Not included: activity rows such as bookings and payments, group chats and review request texts. Say so if it matters.

Check the first and the last date against the period you asked for.

## Work out

Count by `direction`, `messageType` and `status`. Keep automatic messages (`source` `workflow`, `campaign` or `bulk_actions`) apart from those written by people. Count each message once, and check that the parts add up to the total you read.

- **Topics:** sort what customers wrote into three to seven groups, with a count and one short example each, without names. A message that fits nowhere goes into "other".
- **How the team answers:** conversations where the customer wrote last, messages that failed and why. Judge texts, not people. Fewer than 20 messages: counts only, no rates.

## Answer

The period, how many messages out of how many, received and sent. Then what was asked for. A table has date, time, channel, direction, name if you know it, text and status. For more than 30 rows give a CSV file if this app can make files, else the table in parts.

Leave out phones and emails unless the person asks for them. The export holds private messages: remind the person once to keep the file in a safe place.

Nothing is changed or marked as read by this. Reading details: [reading threads](../../references/reading-threads.md). Field names: [tools](../../references/tools.md). Not signed in: do the same with a pasted or uploaded export.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
