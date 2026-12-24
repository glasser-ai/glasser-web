# Glasser for Claude

Search the public web, read the text of a page, and compare what the original sources say. The plugin includes a remote MCP connector and a skill that guides Claude through pricing, approval and source attribution.

## Connect

Install Glasser in Claude. Sign in to Glasser with OAuth and select the Workspace to charge. No API key or local program is required. The connector uses `https://api.glasser.ai/mcp/web`.

In Claude Code, install it from this repository.

```
/plugin install glasser-web --marketplace glasser-ai/glasser-web
```

## Try it

- Find the official Python 3.14 release notes and give me the links. Show the price before searching.
- Read https://www.iana.org/help/example-domains and explain whether I can register example.org. Ask before spending and cite the page.
- Find the W3C specifications for WCAG 2.1 and 2.2. Check both pages for publication dates and give me a table with the dates, links and total charge.
- Show the selected Workspace, its available balance and the last three web lookups on this connection.

## Charges and results

Each Workspace has a free daily quota for searches and page reads. Claude shows the current quota before a lookup. The quota resets at 00:00 UTC. After it is used up, Claude shows the price of the paid endpoint and asks again.

Claude checks the price and asks for approval before a lookup. Each paid Run has a spending limit that Glasser enforces. Search is billed per query, including empty searches. A fetch can read up to ten URLs. Glasser reserves for the submitted URLs and charges for successful ones, including cached or unchanged pages. A pending Run has no final charge yet.

If a request is interrupted, check recent Runs before buying the data again. If the available balance is too low, check the selected Workspace. If a page requires sign-in or blocks extraction, choose another public source. You can ask Claude to submit a dispute for affected Runs. Save the receipt to follow up with support. Submitting a dispute does not issue a refund.

## Data and permissions

Claude sends Glasser a short endpoint search, the web query or page URLs, chosen endpoint, input, spending limit and request identifiers. Glasser sends the search terms or page addresses and relevant lookup options to TinyFish. Glasser records Run inputs, results and charges in the selected Workspace. Use public URLs and omit passwords, private links and unrelated personal data.

The connector can list your Workspace names, check the selected balance, and read web Runs created through this connection. It can send your feedback or dispute and the affected Run IDs to Glasser when you ask. It cannot edit websites, switch Workspaces or add funds.

## Support

Contact support@glasser.ai. See the [Glasser website](https://glasser.ai), [privacy policy](https://glasser.ai/privacy-policy) and [terms](https://glasser.ai/terms-of-service).
