# Zipped.app plugin for Claude Code

This plugin lets Claude Code publish an HTML page, artifact, design or static site to [Zipped.app](https://zipped.app) and give you a public link. Ask in your own words. The Free plan includes one site, which stays online for 14 days.

## Install

```bash
claude plugin marketplace add vickyapps-com/claude-plugins
```

```bash
claude plugin install zipped@vickyapps-com
```

Then connect your account:

1. In Claude Code, type `/mcp`.
2. Choose **zipped**, then choose to sign in. Your browser opens.
3. Sign in to Zipped.app and click **Allow**.

New to Zipped.app? Create your account and confirm your email, then start again from `/mcp`. You do not need an API key.

## What can the plugin do?

It publishes new sites, updates existing ones and reads client review comments. Each row links to the page that explains it.

| Task | Ask Claude | Learn more |
| --- | --- | --- |
| Publish a design you exported or saved as HTML | "How do I publish this design?" | [Publish a design online](https://zipped.app/publish-a-design) |
| Publish one HTML page or artifact | "Put this page online and give me a link." | [Getting started](https://zipped.app/docs/getting-started) |
| Publish a built React, Vite, Next.js or Astro site | "Build this and put it online." | [Which folder to upload](https://zipped.app/docs/which-folder-to-upload) |
| Upload a folder with images and fonts | "Put my static site online." | [Supported file types](https://zipped.app/docs/supported-file-types) |
| Replace the files on a live site | "Update the site I published yesterday." | [MCP tools reference](https://zipped.app/docs/mcp) |
| Read and resolve client comments (Studio and Agency) | "What did my client ask to change?" | [Client website feedback tool](https://zipped.app/client-website-feedback-tool) |
| Find out which outside scripts or APIs are blocked | "Why is part of my page not loading?" | [Outside services](https://zipped.app/docs/outside-services) |

Claude tells you what it will publish and at which address, then waits for your yes. It skips that step only if you already named both.

## What does it not do?

Zipped.app hosts static files only, so these do not work on a published site:

- **Server code.** API routes, server-side rendering and databases do not run.
- **Artifact-only features.** `window.claude` and `window.storage` stop working outside the chat.
- **Figma files as they are.** Export the design or turn it into a page first.

## Do it in the dashboard

The plugin does not cover these tasks. Set them up at [my.zipped.app](https://my.zipped.app):

- [Connect a custom domain](https://zipped.app/docs/custom-domains) on Freelancer and above.
- [Add a password to a site or page](https://zipped.app/docs/password-protection) on Freelancer and above.
- [Turn a Markdown file into a web page](https://zipped.app/markdown-to-html).
- [Start a client review round](https://zipped.app/docs/client-review) on Studio and Agency.

## How much does it cost?

The plugin is free and MIT licensed. Zipped.app Free has 1 site and 50 MB of storage, and its link stops after 14 days or 3,000 visits. Paid plans keep links online. See [Zipped.app pricing](https://zipped.app/pricing).

## Publish without Claude Code

- [Connect claude.ai or another MCP client](https://zipped.app/docs/mcp)
- [Deploy from GitHub Actions](https://zipped.app/docs/github-action)
- [Use the REST API with an API key](https://zipped.app/docs/api-keys)

## What data does the plugin send?

The plugin connects Claude Code to `my.zipped.app`, after you sign in. It sends nothing to any other service.

- **What goes to Zipped.app:** the files you agree to publish, the site name and address you choose, site setting changes, and any review comment status you ask Claude to change.
- **What comes back:** your plan limits, your list of sites, publish results and the review comments on your sites.
- **Who can see a published site:** anyone with its link.

See the [Zipped.app privacy policy](https://zipped.app/privacy) for how Zipped.app handles this data.

## Disconnect

Go to [my.zipped.app](https://my.zipped.app), open **Settings**, then **Apps and keys**. Under **Connected apps**, click **Disconnect**. Your sites stay as they are.

## Support

[Contact Zipped.app](https://zipped.app/contact) · [Privacy](https://zipped.app/privacy) · [Terms](https://zipped.app/terms) · [License](LICENSE)
