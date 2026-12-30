# FormCargo

Create website forms, add them to your site, test them, and route submissions to email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram, or a webhook directly from Claude.

This plugin connects Claude to FormCargo's hosted MCP server and includes three guided skills. No API keys are needed: connect your FormCargo account with OAuth sign-in.

## Getting started

1. Connect the FormCargo server in Claude and approve access on your FormCargo workspace (free accounts work with no credit card).
2. Ask Claude: "Set up FormCargo for the contact form on my website."

## Skills

- `formcargo-setup`: look through your project, connect the forms you pick, and
  prove each one works from its real page.
- `formcargo-destinations`: choose where submissions go (email, Sheets, Notion,
  Airtable, Slack, Discord, Telegram or a webhook), or pause and change that.
- `formcargo-submissions`: one summary of what came in on every form, then
  Spam, and why something didn't arrive. Works well as a daily or weekly check.

## Capabilities and safety

FormCargo tools cover form creation and configuration, notification destinations, test submissions, reading submissions, spam moderation, delivery retries, workspace plan inspection, and team invitations. Permanent deletions require explicit typed confirmation, a new webhook or outside address waits until you approve it on formcargo.com, and billing or account deletion are never exposed. You can disconnect Claude at any time from your FormCargo dashboard.

The Free plan includes all eight integrations with 250 notifications per month and unlimited submissions under fair use. File uploads and extra email recipients require a paid plan.

## Links

- [Documentation](https://formcargo.com/docs/ai-agents)
- [Privacy Policy](https://formcargo.com/privacy)
- [Terms of Service](https://formcargo.com/terms)
- Support: support@formcargo.com