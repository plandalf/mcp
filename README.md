<img src="logo.png" alt="Plandalf" width="96">

# Plandalf MCP server

Checkouts, deadline timers, automations and affiliates for Stripe.

Plandalf's hosted MCP server lets an AI agent work on your checkouts: find them, design and edit them, check a screenshot of the result, manage products, prices and promos, and add a checkout to your website's code. There's nothing to install or run. You connect your agent to one URL and sign in.

```text
https://admin.plandalf.dev/mcp
```

- Transport: streamable HTTP
- Sign-in: OAuth, scope `mcp:use`. No API key to copy.
- Registry name: `com.plandalf/checkouts` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.plandalf/checkouts)

You need a Plandalf account. It's free for your first $2k in sales: [sign up at plandalf.com](https://plandalf.com).

## Connect

Add a remote MCP server with the URL above, then sign in to Plandalf and approve the access it asks for. Then ask for something, for example "List my checkouts" or "Add the Gold membership checkout to the pricing page in this repo".

### Claude Code

Install the plugin from this repository:

```text
/plugin install plandalf --marketplace plandalf/mcp
```

Or add just the server:

```bash
claude mcp add --transport http plandalf https://admin.plandalf.dev/mcp
```

Cloning this repo also works: its `.mcp.json` adds the server for the project.

### Cursor

In `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "plandalf": {
      "url": "https://admin.plandalf.dev/mcp"
    }
  }
}
```

### VS Code

From a terminal:

```bash
code --add-mcp '{"name":"plandalf","type":"http","url":"https://admin.plandalf.dev/mcp"}'
```

Or, to share it with your team, in `.mcp.json` at the workspace root:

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

### Cline

In Cline's MCP Servers panel, open **Remote Servers**, enter `plandalf` as the name and the URL above, choose **Streamable HTTP**, then **Add Server**. Or add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "plandalf": {
      "type": "streamableHttp",
      "url": "https://admin.plandalf.dev/mcp"
    }
  }
}
```

### Other clients

Any client that supports remote MCP servers over streamable HTTP with OAuth works the same way: add the URL, sign in, approve.

## Which organization it works in

A session starts in the organization you have selected in the Plandalf dashboard. If you belong to more than one, ask the agent to switch and it calls `use_organization`. That changes only the agent's session.

## What it can change

Every change goes through one of two tools, so your client asks you to approve two tools rather than one per kind of change:

- `edit_checkout`: checkout design (pages, blocks, templates, themes and images)
- `edit_catalog`: products, prices, promos and what each checkout sells

To stop an agent, revoke it in Plandalf under **Settings → Authorized Apps**.

## Tools

| Tool | What it does |
| --- | --- |
| `get_onboarding` | How far your Plandalf setup has got, and the next step |
| `list_organizations` | Organizations you belong to |
| `use_organization` | Switch this session to another organization |
| `list_checkouts` | Find checkouts by name |
| `get_install_details` | The script and checkout key to add a checkout to a site |
| `get_guide` | Guides for installing and designing checkouts |
| `get_offer_schema` | The blocks and fields a checkout can use |
| `list_templates` | Checkout templates to start from |
| `get_template` | One template |
| `validate_template` | Check a template before saving it |
| `get_offer` | One checkout's pages, blocks and items |
| `list_themes` | Themes in the organization |
| `get_theme` | One theme |
| `list_media` | Uploaded images |
| `get_media` | One image |
| `crop_image` | Crop an image before adding it |
| `request_offer_screenshot` | Render a checkout, desktop or mobile |
| `get_offer_screenshot` | The rendered screenshot |
| `list_products` | Products and prices |
| `list_promos` | Promos, including the ones that drive deadline timers |
| `edit_checkout` | Change checkout design |
| `edit_catalog` | Change products, prices, promos and checkout items |

## Links

- [Setup guide](https://plandalf.com/docs/api/mcp)
- [Plandalf docs](https://plandalf.com/docs)
- [Plandalf on Glama](https://glama.ai/mcp/connectors/com.plandalf/checkouts)
- Support: hello@plandalf.com

This repository holds the connection guide and registry entry. The server is hosted by Plandalf; its source isn't published here.
