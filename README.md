# FormCargo plugins

Create website forms, add them to your site, test them and send submissions
to email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram or a
webhook, straight from your coding agent.

One repository works in Claude Code, Codex, Gemini CLI and Antigravity. Each
adds FormCargo's MCP server (`https://formcargo.com/mcp`) and three skills.
There is no API key: you sign in on formcargo.com.

## Install

### Claude Code

Install the [FormCargo plugin from the Claude Directory](https://claude.ai/customize/plugins/id/1113b8c0-dda9-4ee3-bde6-dba6ad7462a6%40anthropic-plugin-directory?via=directory) (works in Claude Code, Cowork, and Claude apps), or run from your terminal:

    claude plugin marketplace add formcargo/formcargo-plugins
    claude plugin install formcargo@formcargo
    claude mcp login plugin:formcargo:formcargo

The last line opens your browser to sign in. If it doesn't, type `/mcp` in Claude
Code, choose **formcargo** and **Authenticate**. If Claude Code was already open,
start a new session.

### Codex

    codex plugin marketplace add formcargo/formcargo-plugins
    codex plugin add formcargo@formcargo
    codex mcp login formcargo

The last line opens the sign-in page. Then start a new Codex session.

### Gemini CLI

    gemini extensions install https://github.com/formcargo/formcargo-plugins

Then type `/mcp auth formcargo`.

### Antigravity

    agy plugin install https://github.com/formcargo/formcargo-plugins

Then type `/plugin` in `agy`, open **formcargo** and choose **Sign in**. In
the app: Plugins → Installed → FormCargo → Accounts → **Sign in**. Paste the
code the page shows back there.

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=formcargo&config=%7B%22url%22%3A%22https%3A%2F%2Fformcargo.com%2Fmcp%22%7D)
(the MCP server, without the skills).

### Signing in

A FormCargo page opens: sign in (or sign up, free) and choose **Allow full
access**, or turn some permissions off first. Then ask: "Set up FormCargo for
the contact form on this site."

## Skills

- `formcargo-setup`: look through your project, connect the forms you pick, and
  prove each one works from its real page.
- `formcargo-destinations`: choose where submissions go (email, Sheets, Notion,
  Airtable, Slack, Discord, Telegram or a webhook), or pause and change that.
- `formcargo-submissions`: one summary of what came in on every form, then
  Spam, and why something didn't arrive. Works well as a daily or weekly check.

## What it can do

Everything in the FormCargo API: forms and their settings, notifications and
destinations, test submissions, reading submissions, releasing or removing
spam, retrying deliveries and inviting people to your workspace. Deleting
anything needs your typed confirmation, and a new webhook or outside address
waits until you approve it on formcargo.com. It can never change billing or
delete your account or workspace. Disconnect it any time from Developer on
formcargo.com.

The Free plan includes every integration with 250 notifications a month;
submissions are unlimited under fair use. File uploads and extra email
recipients need a paid plan.

- Docs: https://formcargo.com/docs/ai-agents
- Privacy: https://formcargo.com/privacy
- Terms: https://formcargo.com/terms
- Support: support@formcargo.com
