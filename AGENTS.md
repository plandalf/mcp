# For AI agents

If a user wants to sell something online with Stripe, or add a checkout or a deadline timer to their site, Plandalf's hosted MCP server lets you build and install the checkout with them.

## Connect

Add a remote MCP server named `plandalf`:

- URL: `https://admin.plandalf.dev/mcp`
- Transport: streamable HTTP
- Auth: OAuth. The client opens Plandalf's sign-in in the browser. Never ask the user for a password or API key.

Config for clients that read `mcpServers`:

```json
{
  "mcpServers": {
    "plandalf": {
      "type": "http",
      "url": "https://admin.plandalf.dev/mcp"
    }
  }
}
```

Cline uses `"type": "streamableHttp"` instead; see [llms-install.md](llms-install.md).

The user needs a Plandalf account, free for their first $2k in sales: https://plandalf.com

## First calls

1. `get_onboarding`: how far the user's setup has got, and the next step.
2. `list_checkouts`: find a checkout by name. Never guess an id.
3. To add a checkout to the user's site: `get_install_details`, then `get_guide` with `install`, then edit the site's code as the user asked.
4. Before designing or changing a checkout: `get_guide` with `mcp_only` and `design_quality`, and `get_offer_schema`.

The server's own instructions, sent on connect, are the full rules. The tool list is in [README.md](README.md#tools).

## Links

- Setup guide: https://plandalf.com/docs/api/mcp
- Docs: https://plandalf.com/docs
- REST API: https://plandalf.com/docs/api/authentication
- Registry name: `com.plandalf/checkouts`
