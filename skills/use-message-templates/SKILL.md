---
name: use-message-templates
description: Find a saved GoHighLevel SMS or email template, fill it with the details of one customer, show the result and send it after approval. Use when someone asks which SMS templates or snippets they have, or wants to send one person a saved text or email, such as a review request or directions.
---

# Use saved templates

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading templates and sending are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find

`ghl_locations_get_getalloremailsmstemplates_71005856` with `originId` set to the location ID, `type: "sms"` or `"email"`, `limit: "50"`. `totalCount` says whether there are more; go on with `skip`.

Templates made in the email builder are listed by `ghl_emails_get_listtemplates_841dc3ca`; `search` finds them by name. `ghl_emails_get_getemailtemplatebyid_80549d2e` gives name, subject and sender, but not the text. Say that, and ask the person to paste the text if it has to be changed.

"What templates do I have?": a list by channel with the name and the first words. Point out templates with the same text, an old date or an empty body, only if you saw it.

Asked for a purpose, such as "the review one": take the template whose name or text fits. Two fit: show both and ask. None fits: say so and offer to write a text. Do not present your own text as a saved template.

## Fill

A template holds fields such as `{{contact.first_name}}`. Read the contact with `ghl_contacts_get_getcontact_4470314e` and put in the real values before you show anything.

- The value is empty on the contact: write the sentence so that it works without it, and say that you did.
- A field for a link or company value (`{{custom_values.…}}`, `{{location.…}}`) that you cannot look up: ask the person for the value. Never invent a link.
- Nothing in curly brackets may stay in the text that is sent.
- The template has files (`attachments` or `urlAttachments`): name them and send their links in `attachments`. If you cannot, say before the yes that the text goes out without them.

Keep the wording of the template. Suggest a change only if something is wrong, such as an old date, and show it as a suggestion.

## Show and send

Template name, person, channel, the filled text, which values you put in. After the yes, following [before any change](../../references/approval.md) and [sending](../../references/sending.md).

Saving, changing or deleting templates is not part of this plugin: give the improved text, which the person saves in GoHighLevel.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: fill the pasted template with the details the person sent.

**Before you send the answer:** if there are no MakeBox tools in this conversation, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
