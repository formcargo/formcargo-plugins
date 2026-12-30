---
name: formcargo-setup
description: Set up FormCargo across a whole website project. Finds every form to replace and every place that needs one, connects the ones the person picks, sends submissions where they want, and proves each one works. Use when someone wants to set up or add FormCargo, a form backend, or a contact, newsletter, waitlist, feedback, quote or job form, or to replace Formspree, Netlify Forms, a mailto link or a form that goes nowhere.
---

# Set up FormCargo

Look first, ask once, then do the rest yourself.

**Done** means each chosen form was submitted from its real page, and that submission reached the person's Inbox and every place they chose. Anything less isn't done: say exactly what's left.

## 1. Connect

Call `list_forms`, `get_workspace`, and name that workspace in step 3: this connection works in only one, and people often have several. Also call `list_connections`. If the tools are missing or ask to sign in, follow [sign-in.md](sign-in.md).

## 2. Look through the whole project

Change nothing yet. Search all the code, not only the page that's open:

- form tags, form components and submit handlers, including ones that only log, show a fake "thanks" or do nothing
- other form services: Formspree, Netlify Forms, Web3Forms, Getform, Basin, Google Forms, Typeform, Tally
- `mailto:` links used as the way to get in touch
- API routes and server actions that only email or store a form
- places where a visitor would want to write but can't: contact, footer, pricing, coming soon, careers, support
- forms already on `in.formcargo.com`: check them, don't redo them

Leave alone sign-in, sign-up, password, checkout, payment, search, filters, settings, and forms that are part of how the app itself works. In a repository with several apps, look at the ones visitors see. Skip tests, examples and build output.

Note how the site is run locally and whether it sets a Content Security Policy.

## 3. Show the plan and ask once

> **FormCargo plan** (workspace: Acme)
>
> | # | Where | Now | I suggest |
> | --- | --- | --- | --- |
> | 1 | Contact page, `src/pages/contact.tsx` | Shows "Thanks", saves nothing | **Replace** |
> | 2 | Footer, every page | Formspree | **Replace** |
> | 3 | Pricing page | No way to ask a question | **Add** a short question form |
>
> Left alone: sign-in, checkout.
>
> 1. **Which ones?** I'd do 1 and 2 first.
> 2. **Where should submissions go?** They're always saved in your Inbox. I can also send them to email, Google Sheets, Notion, Airtable, Slack, Discord, Telegram or a webhook. Slack #leads is already connected.
>
> I'll then send one marked test through each form, and it will reach the places you choose.

Put broken forms first. Suggest a new form only where a visitor would really use it, five at most. Suggest a destination too: one that's already connected, or email to the person. Anything else worth saying goes above the table, so the message ends on the two questions. If the person already named a form or a destination, don't ask about it again; do that one and mention the others in one line at the end. Wait for the answer.

## 4. Do the work

Don't stop between forms. For each one:

1. If the workspace already has a form that's clearly for this page, use it and keep its destinations. Otherwise `create_form` with a clear name and an `idempotencyKey` made from the site and the form, such as `acme-site-contact`. A shared key like `contact_v1` can return another site's form. Leave `allowedOrigins` out, so local and preview pages work while you test.
2. `get_installation_snippet` for the address and the script.
3. Set up the destinations as in the `formcargo-destinations` skill. Collect every link the person has to open, send them in one message, and carry on with the code.
4. Change the code, keeping the site's design, labels, validation and accessibility:
   - use the snippet's address as `action`, exactly, with `method="post"`
   - give every input a `name`; the form needs no other changes
   - add the snippet's script once per page: it keeps visitors on the page
   - with a JavaScript submit handler, keep that script (it adds the spam check to the form), post `new FormData(form)` to the same address, treat any 2xx as sent and show an error for the rest
   - a file field needs `enctype="multipart/form-data"`, the script, and Pro or Business
   - with a Content Security Policy, allow `https://formcargo.com` in `script-src`, `https://in.formcargo.com` in `connect-src` and `form-action`, and `blob:` in `worker-src`
5. For how it's done in a framework, site builder or host, read `https://formcargo.com/guides/<name>.md`, such as `html`, `nextjs`, `astro`, `react`, `webflow` or `github-pages`.
6. When you replace another service or an API route, leave its account, data and server code in place, and say what can be removed.

No project to open, as in a chat app or a site builder? Ask what the site is built with, skip step 2, and give the finished code with one line on where it goes.

## 5. Prove it from the page

Run the site, open each page in a browser, fill the form in with "FormCargo test" as the name, and send it like a visitor. Then find it with `list_submissions` and check `get_deliveries` until every destination has settled.

- **No browser:** use `send_test_submission` with `deliver: true`, then `get_test_status`. This skips the page, so ask the person to send the form once, and call it untested until they have.
- **Nothing arrived:** look for an old submit handler still running, inputs without a `name`, a blocked request in the console, or an address left in an environment variable.
- **`waiting_for_approval`:** nothing is sent there until the person opens the link. Once they have, send one more test.

## 6. Report

> | Form | Page | Sent from the page | Reached |
> | --- | --- | --- | --- |
> | Contact | `/contact` | Yes | Inbox, Slack #leads |

Then only what applies: what to deploy, what the person still has to approve, and what can be removed. Offer to limit the forms to their website's address, and to delete the test submissions. Never deploy, publish or push without being asked.
