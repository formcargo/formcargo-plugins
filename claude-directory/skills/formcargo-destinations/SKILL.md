---
name: formcargo-destinations
description: Choose where a FormCargo form's submissions go, or change that. Connects email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram or a webhook, and pauses, resumes or removes them. Use when someone says "send my form to Google Sheets", "notify Slack", "stop emailing Pat", "pause the webhook" or "add a column".
---

# Where submissions go

Every submission is saved in the Inbox first. A form can also send it to up to five places.

Start with `list_forms`, then `list_destinations` for the form and `list_connections` for the accounts and channels already connected. If the tools are missing, use the sign-in step of the `formcargo-setup` skill. If only the `add_`, `update_` and `remove_` tools are missing, the person left that permission off when they connected.

## Connect

| To | Do this |
| --- | --- |
| **Email** | `add_email_destination`. The person's own address and teammates start at once. |
| **Slack, Discord, Telegram** | Already in `list_connections`: `add_chat_destination`. If not: `start_connection`, and the channel they pick is added to the form. |
| **Google Sheets, Notion, Airtable** | See below. |
| **Webhook** | `add_webhook_destination`. Choose `zapier`, `make` or `n8n` for their hooks. For the person's own server, choose `own`: it has to answer the `challenge` first, and the `signingKey` is shown only once, so put it in the server's environment and never in chat or code. |

When an answer has an `approvalUrl` or a `url`, give it to the person and wait. Only they can approve it, and nothing is sent before they do. If there are several, send all the links together.

### Sheets, Notion and Airtable

1. `get_destination_schema` with the `connectionId` lists the files, databases or bases. If more than one could fit, ask which.
2. Call it again with the `resourceId` (and the `tableId` for Airtable) to see the real columns.
3. Match them yourself and show the result as **column ← form field**, for example `Email address ← email`. Point out any field with no column and any column that stays empty. Ask only if a match is unclear.
4. `configure_destination` takes `mapping` in that same direction: column to field. The column is its header in Google Sheets, and its `id` in Notion and Airtable.

A select column takes only the options it lists. Any other answer leaves that cell empty.

## Change

| The person wants | Do this |
| --- | --- |
| Pause or resume | `update_destination` with `enabled` |
| Stop emailing one address, keep the rest | `update_destination` with `removeEmail` |
| Telegram without a sound | `update_destination` with `silent` |
| Different columns | `configure_destination` again for the same file |
| A different webhook address | Add the new one, test it, then remove the old one |
| Stop for good | `remove_destination`, after a clear yes. Offer a pause first. |
| One daily email instead of one each time | Tools can't set this. It's in the form's Notifications tab. |

## Test

A test with `deliver: true` puts a real message or row in the person's app, so ask first unless they already agreed to one. `send_test_submission`, then `get_test_status` until it settles. If it failed, use the `formcargo-submissions` skill.

Finish with one line per place: what it is, whether the test arrived, and anything the person still has to approve.
