# Installing the Plandalf MCP server

Plandalf is a hosted, remote MCP server. There is nothing to download, build or run locally, and no API key.

1. Add a remote MCP server named `plandalf` with this URL and the streamable HTTP transport:

   ```text
   https://admin.plandalf.dev/mcp
   ```

   In Cline, add it to `cline_mcp_settings.json`:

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

2. The first request opens Plandalf's OAuth sign-in in the browser. The user signs in (or signs up at https://plandalf.com) and approves the `mcp:use` scope. Do not ask the user for a password or key.
3. Check the connection by calling `list_checkouts`. A new account may have no checkouts yet; `get_onboarding` shows the next setup step.
4. If the user belongs to several organizations, call `list_organizations`, then `use_organization` with the one they want.

Setup guide: https://plandalf.com/docs/api/mcp
