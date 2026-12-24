# Glasser for Claude

Search the public web, read the text of a page, and compare what the original sources say. The plugin includes a remote MCP connector and a skill that guides Claude through pricing, approval and source attribution.

## Connect

Install Glasser in Claude. Sign in to Glasser with OAuth and select the Workspace to charge. No API key or local program is required. The connector uses `https://api.glasser.ai/mcp/web`.

In Claude Code, install it from this repository.

```
/plugin install glasser --marketplace glasser-ai/glasser-web
```

## Try it

- Find the official Python 3.14 release notes and give me the links. Show the price before searching.
- Read https://www.iana.org/help/example-domains and explain whether I can register example.org. Ask before spending and cite the page.
- Find the W3C specifications for WCAG 2.1 and 2.2. Check both pages for publication dates and give me a table with the dates, links and total charge.
- Show the selected Workspace, its available balance and the last three web lookups on this connection.

## Charges and results

Claude checks the price and asks for approval before a lookup. Each lookup is charged to the balance of the selected Workspace, and Glasser never charges more than the maximum you approve. Search is billed per query, including searches that find nothing. Reading a page is billed per page, and a long page can cost more. If one data source fails, Glasser may try another within the same maximum. A pending Run has no final charge yet.

If a request is interrupted, check recent Runs before buying the data again. If the available balance is too low, check the selected Workspace. If a page requires sign-in or blocks extraction, choose another public source. You can ask Claude to submit a dispute for affected Runs. Save the receipt to follow up with support. Submitting a dispute does not issue a refund.

## Data and permissions

Claude sends Glasser the search query or page address, the lookup options, your spending limit and request identifiers. Glasser sends the query or page address and the relevant options to a data provider that runs the search or reads the page. The result names the provider. Glasser records Run inputs, results and charges in the selected Workspace. Use public URLs and omit passwords, private links and unrelated personal data.

The connector can list your Workspace names, check the selected balance, and read web Runs created through this connection. It can send your feedback or dispute and the affected Run IDs to Glasser when you ask. It cannot edit websites, switch Workspaces or add funds.

## Support

Contact support@glasser.ai. See the [Glasser website](https://glasser.ai), [privacy policy](https://glasser.ai/privacy-policy) and [terms](https://glasser.ai/terms-of-service).
