# Glasser for Claude

Search the web and read the text of public pages from Claude, through one [Glasser](https://glasser.ai) account.

This repository is a distribution package: configuration plus markdown. It ships no executable code and no install script.

## Use in Claude

**Claude Code**

```
/plugin install glasser-web --marketplace glasser-ai/glasser-web
```

**claude.ai and Claude Desktop** — install **Glasser** from Claude's plugin directory once the listing is published.

The first tool call opens your browser to sign in. Choose the Workspace to use and click **Allow**. There is no API key to create or paste.

## What you get

- **Web search** — ranked results with titles, URLs and snippets, for the web, news or research papers.
- **Page text** — the text of 1–10 public URLs in one call.

Claude finds an endpoint, shows its price, and runs it only after you agree. Each Workspace has a free daily quota. Beyond it, each Run is charged to the Workspace balance, never above the amount you agreed to.

| Tool | What it does | Charges |
|---|---|---|
| `glasser_discover` | find the offered endpoints | free |
| `glasser_inspect` | read an endpoint's input, price and quota | free |
| `glasser_run` | run one endpoint | free quota, or the shown price |
| `glasser_get_run` | read a Run and the rest of a long output | free |
| `glasser_list_runs` | list Runs from this connection | free |
| `glasser_balance` | read the Workspace balance | free |
| `glasser_list_workspaces` | list your Workspaces | free |
| `glasser_feedback` | send feedback when you ask | free |
| `glasser_dispute` | dispute a Run when you ask | free |

See the [plugin README](plugins/glasser-web/README.md) for example prompts, charges, and the data it sends.

## Network endpoints and credentials

| Endpoint | Used by | Credential |
|---|---|---|
| `https://api.glasser.ai/mcp/web` | the MCP server config | the OAuth access token Claude obtains at sign-in |
| `https://app.glasser.ai/api/auth` | Claude, at sign-in | OAuth authorization server |
| `https://app.glasser.ai` | sign-in and the Workspace consent page | your browser session |

The plugin sends no telemetry of its own. Glasser's [terms of service](https://glasser.ai/terms-of-service) and [privacy policy](https://glasser.ai/privacy-policy) govern the service.

## Releasing

1. Edit files under `plugins/glasser-web/`.
2. Run `node scripts/bump-version.mjs <version>`. Claude pins installs to the version.
3. Run `node scripts/check-manifests.mjs`.
4. Commit and push.

## License

MIT — see [LICENSE](LICENSE). The Glasser service has its own terms.
