# FormCargo

Create website forms, add them to your site, test them, and route submissions to email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram, or a webhook directly from Claude.

This plugin connects Claude to FormCargo's hosted MCP server and includes four guided skills. No API keys are needed: connect your FormCargo account with OAuth sign-in.

## Getting started

1. Connect the FormCargo server in Claude and approve access on your FormCargo workspace (free accounts work with no credit card).
2. Ask Claude: "Set up FormCargo for the contact form on my website."

## Skills

- `formcargo-setup`: create a form, add it to your site with built-in spam protection, and verify with a test submission.
- `formcargo-inbox`: review Your Inbox and Spam, summarize new submissions, and release or delete items only with your approval.
- `formcargo-destinations`: connect and map email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram, or webhook notifications.
- `formcargo-debug-delivery`: diagnose why a notification did not arrive and retry it only when you agree.

## Capabilities and safety

FormCargo tools cover form creation and configuration, notification destinations, test submissions, reading submissions, spam moderation, delivery retries, workspace plan inspection, and team invitations. Permanent deletions require explicit typed confirmation, a new webhook or outside address waits until you approve it on formcargo.com, and billing or account deletion are never exposed. You can disconnect Claude at any time from your FormCargo dashboard.

The Free plan includes all eight integrations with 250 notifications per month and unlimited submissions under fair use. File uploads and extra email recipients require a paid plan.

## Links

- [Documentation](https://formcargo.com/docs/ai-agents)
- [Privacy Policy](https://formcargo.com/privacy)
- [Terms of Service](https://formcargo.com/terms)
- Support: support@formcargo.com