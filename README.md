# Neonex for Claude

Publish websites, connect domains and manage databases on your [Neonex](https://mcp.neonex.se/) hosting account from Claude.

The plugin connects Claude to the Neonex MCP server at `https://api.mcp.neonex.se/mcp` and adds three skills:

| Skill | Use it to |
| --- | --- |
| `publish-site` | Create a site, publish or update its files, read build logs and roll back a version |
| `custom-domain` | Search and price domains, buy one, connect it to a site and edit DNS records |
| `site-database` | Create a PostgreSQL, SQLite or Redis database, connect it to a site and run SQL |

## Setup

You need a Neonex account. Create one at <https://mcp.neonex.se/>.

1. Install the plugin. In Claude Code:

   ```sh
   claude plugin marketplace add https://mcp.neonex.se/claude/marketplace.json
   claude plugin install neonex@neonex
   ```

   Or add this repository as the marketplace instead of the URL:

   ```sh
   claude plugin marketplace add grasberg/neonex-claude-plugin
   ```

2. Connect the `neonex` server and sign in with your Neonex account. In Claude Code, run `/mcp`, choose `neonex` and follow the browser sign-in.
3. On the consent page, review the permissions and set the spending limits for this connection.

Then ask Claude, for example:

- "Show my Neonex sites."
- "Publish this folder to my Neonex site."
- "Is example.se available, and what does it cost?"

## Costs and approvals

A website costs €9 per month after the 14-day trial. Domain purchases are charged at the price shown before the purchase. Actions that cost money or delete a live site or a database wait for your approval in the Neonex dashboard, or for payment through Stripe Checkout, depending on your spending limits.

## Privacy

The plugin sends Claude's tool calls to the Neonex MCP server and nothing else. See the [privacy policy](https://mcp.neonex.se/privacy).

## Support

<https://neonex.se/kontakt.html>
