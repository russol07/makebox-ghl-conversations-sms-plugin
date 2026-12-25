# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_conversations_get_searchconversations_4b1b2a69`**: find conversations by person, state or last message

- `contactId`
- `assignedTo`
- `mentions`
- `query`
- `sort` asc|desc
- `startAfterDate`
- `limit` number
- `lastMessageType` TYPE_CALL|TYPE_SMS|TYPE_EMAIL|TYPE_SMS_REVIEW_REQUEST|TYPE_WEBCHAT|TYPE_SMS_NO_SHOW_REQUEST|TYPE_CAMPAIGN_SMS|TYPE_CAMPAIGN_CALL|TYPE_CAMPAIGN_EMAIL|TYPE_CAMPAIGN_VOICEMAIL|TYPE_FACEBOOK|TYPE_CAMPAIGN_FACEBOOK … and 24 more values in the live schema
- `lastMessageDirection` inbound|outbound
- `status` all|read|unread|starred|recents
- `sortBy` last_manual_message_date|last_message_date|score_profile

**`ghl_conversations_get_getconversation_43a4b8fa`**: read unread count, star and owner of one conversation

- `conversationId*`

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read the messages of one thread, newest first, page by page

- `conversationId*`
- `lastMessageId`
- `limit` number
- `type` TYPE_CALL|TYPE_SMS|TYPE_EMAIL|TYPE_FACEBOOK|TYPE_GMB|TYPE_INSTAGRAM|TYPE_WHATSAPP|TYPE_ACTIVITY_APPOINTMENT|TYPE_ACTIVITY_CONTACT|TYPE_ACTIVITY_INVOICE|TYPE_ACTIVITY_PAYMENT|TYPE_ACTIVITY_OPPORTUNITY|TYPE_LIVE_CHAT|TYPE_INTERNAL_COMMENTS|TYPE_ACTIVITY_EMPLOYEE_ACTION_LOG

**`ghl_conversations_get_getemailbyid_9cb38444`**: read the full text of one email

- `id*`

**`ghl_conversations_get_getmessagebymessageid_46d28843`**: read one message, for example its status after sending

- `id*`

**`ghl_conversations_get_gettranscriptionbymessageid_9af83613`**: read the transcript of one recorded call

- `messageId*`

**`ghl_conversations_get_exportmessagesbylocationid_4b5cbb13`**: read all messages of a period, 10 to 1000 per page

- `channel` Call|SMS|Email|WhatsApp|Instagram|Facebook
- `limit` number
- `cursor`
- `sortOrder` asc|desc
- `conversationId`
- `contactId`
- `startDate`
- `endDate`

**`ghl_contacts_get_getcontact_4470314e`**: check do-not-disturb, phone, email and the fields a template needs

- `contactId*`

**`ghl_contacts_post_searchcontacts_421bca85`**: find a contact who has no conversation yet; in `body` send `query`, `page` and `pageLimit`

- `body*` object

**`ghl_users_get_getuser_e827a925`**: turn a user ID into a team member's name

- `userId*`

**`ghl_locations_get_getalloremailsmstemplates_71005856`**: list saved SMS and email templates with their text; `originId` is the location ID

- `skip`
- `limit`
- `type` sms|email|whatsapp
- `originId*`

**`ghl_emails_get_listtemplates_841dc3ca`**: list templates of the email builder by name

- `limit` number
- `offset` number
- `search`

**`ghl_emails_get_getemailtemplatebyid_80549d2e`**: read name, subject and sender of one email builder template

- `templateId*`

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_conversations_post_sendanewmessage_87590caf`**: send or schedule one message, or add one team comment

- In `body`: `type*` SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat|InternalComment, `contactId*`, `attachments` [string], `emailCc` [string], `html`, `message`, `subject`, `replyMessageId`, `threadId`, `scheduledTimestamp` number, `emailReplyMode` reply|reply_all, `status*` delivered|failed|pending|read, `mentions` [string], `userId`

**`ghl_conversations_delete_cancelascheduledmessage_b4af4d9f`**: cancel one scheduled SMS or chat message

- `messageId*`

**`ghl_conversations_delete_cancelascheduledemailmessage_8c8fc05b`**: cancel one scheduled email

- `emailMessageId*`

**`ghl_conversations_put_updateconversation_f959629a`**: mark one conversation as read or unread, or set the star

- `conversationId*`
- In `body`: `locationId*`, `unreadCount` number, `starred` boolean
