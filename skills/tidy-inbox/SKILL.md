---
name: tidy-inbox
description: Mark GoHighLevel conversations as read or unread and star or unstar them, one or many, after approval, without hiding messages that still need an answer. Use when someone says mark as read, show, clear or clean up my unread messages, mark unread, star, flag or pin a conversation, or show starred ones.
---

# Tidy the inbox

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing conversations is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

`ghl_conversations_get_searchconversations_4b1b2a69` with `status: "unread"` or `"starred"`, `sortBy: "last_message_date"`, `sort: "desc"`, `limit: 50`. `total` is the full number. For a named person use `query`.

## Look before you clear

Marking as read removes the only sign that somebody waits. So sort the unread ones first:

- **Needs an answer:** the customer wrote last and asks something, wants a time, a price or a call, or is unhappy.
- **Can be cleared:** thanks, ok, automatic notices, spam, or your side wrote last.
- **Not sure:** goes to the first group.

Show both groups with name, date and the message in a few words. Suggest clearing the second group and keeping the first one unread, or starring it. The person decides; if they want everything cleared, put both groups in the preview below and ask.

## Ask and do

Show how many conversations, their names, and the state now and after: "unread, 2 messages" becomes "read". One question. After the yes, following [before any change](../../references/approval.md), call `ghl_conversations_put_updateconversation_f959629a` once per conversation with `conversationId` and in `body`:

- `locationId`, always;
- `unreadCount: 0` for read, `unreadCount: 1` for unread;
- `starred: true` or `false` for the star.

Send only what was asked for. The customer notices nothing. Colleagues who use the same inbox see the change, so say that once when there are many.

Read every changed conversation back with `ghl_conversations_get_getconversation_43a4b8fa`, or for a larger group read the list again and check each one. A new message may have come in meanwhile and make a conversation unread again; that is not a failure.

## No ready steps for this

Deleting conversations, and handing a conversation to another owner: go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md). For a handover offer a team comment with a mention first.

How to read rows: [reading threads](../../references/reading-threads.md). Field names: [tools](../../references/tools.md). Not signed in: sort a pasted list into the two groups, so the person can clear the rest by hand.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
