# WordPress MCP by GoBuildWP

GoBuildWP connects your AI coding agent to the WordPress sites you authorize in your GoBuildWP Cloud account. It works in Cursor and Google Antigravity.

With it, the agent can create and edit posts and pages, work with supported page builders (Elementor, Bricks, Divi and more), manage WooCommerce catalog data, form and SEO settings, and check site health. Which operations are available depends on the integrations installed, licensed and enabled on each site.

With a paid plan it also reads SEO scores, Google Search figures, visitor and campaign statistics, and shop, download, membership, course and donation sales. Sales reports hold totals only, never customer names, emails or addresses.

## What's included

- **MCP server** `https://app.gobuildwp.com/mcp/agents` (OAuth sign-in, no API key to paste).
- **Skills**
  - `connect-first-site`: sign in, connect the first WordPress site and try a first safe action.
  - `review-and-undo`: show what changed on a site and roll back specific changes.
  - `bulk-maintenance`: run one operation across several sites, with a dry run first.
  - `seo-check-and-fix`: check the SEO of one or all sites and work on the most useful fixes.
  - `traffic-and-sales-report`: report on visitors, conversions and sales, and explain a rise or fall.

## How it stays safe

- The agent finds an operation with `operations_list`, reads its reviewed input schema with `operation_help`, and runs it through `run_read_operation` (marked read-only) or `run_write_operation` (marked destructive). Each call is checked against that operation's own schema before it reaches a site. Besides the reviewed operations, `operations_list` lists the GoBuildWP Cloud tools your plan includes (names `wp_cloud_*`, such as security, SEO, analytics and site health) and, with the query `site:<site id>`, the site's own other abilities (names `wp_ext_*`, such as Rank Math, WooCommerce or FluentCRM tools). They run through the same two tools, and the site applies the same safety rules.
- Each site keeps its own permissions, safety profile, confirmation rules and undo records. GoBuildWP never approves a change on a site's behalf.
- Changes are recorded on the site, and undo is offered for changes the site marks reversible.
- It does not run arbitrary commands or PHP, access the server filesystem, or handle payments.

## Requirements

- A free [GoBuildWP Cloud](https://app.gobuildwp.com) account.
- The GoBuildWP plugin (1.18.8 or newer) on each WordPress site.

## Setup

1. Install the plugin from the Cursor Marketplace or the Antigravity Marketplace.
   - Antigravity, from GitHub: `agy plugin install https://github.com/gobuildwp/gobuildwp-agent-plugin`
2. When the agent first uses GoBuildWP, your browser opens GoBuildWP Cloud to sign in. Choose which sites the agent can reach and whether the connection is read-only.
3. Ask, for example: "List my WordPress sites and check the health of each one."

You can restrict or revoke the connection at any time in GoBuildWP Cloud.

## Example prompts

- "List my WordPress sites and check the health of each one."
- "Show what changed on my site this week and what I can undo."
- "Find pages on my site with missing SEO titles or meta descriptions."

## Support

- Docs: https://gobuildwp.com/docs
- Email: support@gobuildwp.com
- Privacy: https://gobuildwp.com/privacy
