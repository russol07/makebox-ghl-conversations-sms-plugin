# Sending

## Before the yes

Read the contact with `ghl_contacts_get_getcontact_4470314e`. Do not write to someone with `dnd: true`, with this channel active or permanent in `dndSettings`, with the status `opt_out` on a message in this channel, or who asked to stop. Say so and offer a call or another allowed channel. A team comment is always possible, because the customer does not get it.

Then show channel, person with the last digits of the phone or the email, subject, the full text and the time, as in [before any change](approval.md).

## The call

`ghl_conversations_post_sendanewmessage_87590caf`, once per message, with a `body` that always has `type`, `contactId` and `status: "pending"`:

| Channel | Fields |
|---|---|
| SMS | `type: "SMS"`, `message` |
| Email | `type: "Email"`, `subject`, `html`; to stay in the thread `replyMessageId` or `threadId` |
| WhatsApp, Instagram, Facebook, live chat | `type` `WhatsApp`, `IG`, `FB` or `Live_Chat`, `message`; only in a thread that already uses this channel |
| Team comment | `type: "InternalComment"`, `message`, `mentions` |

If HighLevel declines a late answer on Instagram, Facebook or WhatsApp, say so and offer SMS or email. Do not switch the channel on your own.

**Files:** `attachments`, a list of links. Name each file before the yes.

**Later:** add `scheduledTimestamp`, UTC time in seconds. Work it out: day number × 86400, plus the local time in seconds, plus 3600 for each hour the location is behind UTC on that date (minus if ahead). Day number of 1 January: 2026 is 20454, 2027 is 20819, 2028 is 21184; add the days since then.

## After it

`messageId` in the answer means accepted. Read the thread once more, or the one message with `ghl_conversations_get_getmessagebymessageid_46d28843`, and report by status:

- `delivered`, `read`, `opened`, `clicked`: arrived.
- `sent`, `pending`: on its way, not confirmed.
- `scheduled`: waiting. Say when it goes out.
- `failed`, `undelivered`: did not arrive. Give the reason from `error`.
- `opt_out`: the person has opted out. Say so and do not write to them again on this channel.

Never send again because a status is unclear.
