# Conversations & SMS for GoHighLevel

Read, understand and answer whole GoHighLevel conversations without scrolling through them.

## What you can do

- **Get the short version.** What the customer wants, what was promised and what is still open, from every channel in the thread.
- **Answer in the right channel.** SMS, email, WhatsApp, Instagram, Facebook or live chat, in the same thread.
- **Talk to your team.** Leave a comment in the conversation that the customer does not see.
- **Use your saved templates.** Find the right SMS or email template and fill it for one person.
- **Schedule and cancel.** Send a message later, see what is waiting to go out, and stop it.
- **Export a period.** All messages of a week or month as a table, with numbers and topics.
- **Tidy the inbox.** Mark conversations as read or unread, or star the important ones.

## Try it

- "Summarize my conversation with Maya Rowe."
- "Answer Jon's last email and say Saturday at 9 works."
- "Leave a note for the team: Maya prefers mornings."
- "What did customers write about last week?"

## The window in the chat

The thread like on a phone, with open points on top and a reply box below. Choose the channel, change the text or take a saved template. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Reading, summarizing and exporting change nothing. After you approve the text, the person and the channel, Claude sends the message from your GoHighLevel location and reads the thread again. A message that was sent cannot be taken back. A scheduled one can be cancelled until it goes out. Messages use your own GoHighLevel phone and email settings, and your provider may charge for them.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/ghl/mcp`. The same connection has more tools than this plugin uses, for other parts of GoHighLevel, also ones that send, change and delete. The skills here do not use them, and Claude is told to show you every change and ask first.

## What you need

A MakeBox account with your GoHighLevel location connected. Without it Claude can summarize a thread you paste and write the answer.

Sign in once: in Claude open Customize, Connectors, makebox-ghl, Connect. In Claude Code use `/mcp`, choose `makebox-ghl`, then Authenticate. Signing in does not start a plan; working with your CRM needs one. Then connect your location in your account with its Location ID and a Private Integration Token. Enter the token only there, never in the chat. Your account: https://mcp.makebox.ai/account/

This plugin is part of MakeBox for GoHighLevel and uses the same account as the other MakeBox plugins for GoHighLevel. Choose this one to work inside a conversation. To find leads who wait for an answer and win back quiet ones use Lead Follow-Up. For visits use Appointment Booking.

## Data

Every request and every answer passes through the MakeBox server, including message texts and contact details, with the access you gave your location. Claude asks only for what the task needs. What Claude reads, such as names, phone numbers, emails, whole message threads, call transcripts and team comments, becomes part of your conversation with Claude. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://mcp.makebox.ai/account/privacy-ghl.html) and [terms](https://mcp.makebox.ai/account/terms-ghl.html).

## Good to know

An answer on Instagram, Facebook or WhatsApp can be declined when it comes long after the customer's last message. An accepted message is not always delivered, so Claude reports what the thread shows. Deleting conversations and sending to many people at once are not part of this plugin.

Help: https://mcp.makebox.ai/account/support-ghl.html

MakeBox is independent and is not endorsed by HighLevel. Compatibility and feature availability depend on the underlying agency and provider settings.
