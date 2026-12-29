# Sidemail for Cursor

Set up and run your app's email from Cursor. Verify a sending domain, customize templates, send transactional emails, run marketing campaigns, receive replies, and find out why an email bounced.

## Setup

1. Install the plugin. It requires Cursor 3.13 or newer.
2. Connect the **sidemail** MCP server in Cursor's MCP settings.
3. Sign in to Sidemail in the browser, choose the project Cursor may access, and approve the connection.

There is no API key to copy. The `CLIENT_ID` in `mcp.json` is Cursor's public identity, not a secret.

You need a [Sidemail](https://sidemail.io) account. Sending requires a verified sender, and receiving email requires a verified domain.

## Try asking

- Is my sending domain verified in Sidemail? If not, which DNS records are missing?
- Show the emails that bounced or failed in the last 7 days.
- Which Sidemail API requests failed today and why?
- Create a password reset template that matches this project's branding.

## What the tools can do

The plugin adds one remote MCP server, `https://api.sidemail.io/mcp`. It runs no code on your computer. Cursor works only in the Sidemail project you choose at sign-in. Some tools send real email or permanently change data:

- **Send email.** Send or schedule transactional emails to any recipient, with attachments. Send or schedule a marketing campaign to your contacts by queuing a Messenger draft. A queued campaign can no longer be edited.
- **Delete data.** Delete sending domains, contacts, contact groups, Messenger drafts, inbound routes, and scheduled emails that haven't been sent. If the connected project is a linked project, delete that project and its data.
- **Change contacts.** Create and update contacts and groups, and subscribe or unsubscribe contacts. Cleaning a group unsubscribes invalid addresses and deletes their scheduled emails.
- **Change settings and content.** Add sending domains and set up Mail-From. Create and update templates, Messenger drafts, and inbound routes. Rename the project and change its email design. For a linked project, change its reputation limits and pause or resume sending.
- **Read data.** View domains, project settings, contacts, templates, drafts, sent and received emails, delivery events, and API request logs. Validate email addresses. Deep validation uses validation credits.

No tool makes payments, creates API keys, or changes who can access your account.

## Links

- [Documentation](https://sidemail.io/docs/mcp-server/)
- [Privacy policy](https://sidemail.io/legal/privacy-policy/)
- [Terms of service](https://sidemail.io/legal/terms-of-service/)
- Support: support@sidemail.io
