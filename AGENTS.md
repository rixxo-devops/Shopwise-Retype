# Shopwise docs

This repository is the source for the Shopwise documentation at <https://docs.syncow.com>. Retype publishes every Markdown file it finds, except the paths in `exclude` in `retype.yml`. A push to `master` builds and deploys the site through `.github/workflows/pages.yml`.

`AGENTS.md` is for agents working in this repo. It is not a customer page. It is listed in `exclude`. If you rename or move it, keep it excluded.

When you learn a convention the next agent would get wrong, add it here. Do not put agent notes on a customer page.

## What to publish

Customer-facing setup, sync and support pages only. Write new prose in British English. Match the page you are editing. Do not add emoji to a page that does not already use them.

## What to keep off the site

Retype treats a root Markdown file as a page. A file that is not for customers must be added to `exclude` in `retype.yml` before it is committed. That includes this file, drafts, tickets and internal notes.

These trees are already excluded. Leave them out of the site:

- `directwatertanks-magento`
- `odb`
- `odb-forks-prepared`
- `rixxo-firedepot-project-m2`

Do not commit the `.retype` build output.

## Adding a page

1. Add a Markdown file at the repo root, or in a folder that is not excluded.
2. Give it front matter when it needs a nav label, icon, order or search description. Copy the shape from `support.md`:

```yaml
---
label: Short nav label
icon: question
order: 100
description: One sentence for search and the page header.
---
```

3. Add a top-nav link in `retype.yml` only when the page belongs in that short list. Other pages still appear in the sidebar.
4. Link the new page from the guide a reader would already be on, usually `readme.md` and the related page.

## Support requests

Readers raise ShopWise support on this form, and nowhere else:

<https://form.asana.com/?k=b0S6P7EyAUXfP-KHvlFWRQ&d=1148996136280884>

The form works whether or not the reader is signed in to Asana. They do not need an Asana account. The same form is on <https://rixxo.com/support> and on **Get Support** on the ShopWise listing in the Shopify App Store.

Do not tell readers to email `support@rixxo.com`. That address does not work, and a message sent there never becomes a ticket. Do not offer Slack, WhatsApp or phone as a way to start a request.

Point them at `support.md` for impact levels, tiers and response times. When you add a "need help" line, link the form and say not to email `support@rixxo.com`. Write the address in backticks so Retype does not turn it into a mailto link.

## Publishing

Commit and push only when the user asks. The live branch is `master`. Pushing `master` runs the Pages workflow and updates <https://docs.syncow.com>. When the user asks to publish straight to live, push to `master`. Do not open a pull request for that.
