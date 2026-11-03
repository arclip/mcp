# Installing the ARClip MCP server

ARClip is a hosted server: there is nothing to download, build or run locally.

## Add the server

1. Open the MCP Servers view and choose Remote Servers.
2. Server name: `arclip`. Server URL: `https://editor.arclip.design/api/mcp/v1`. Transport: Streamable HTTP.
3. Connect. A browser window opens the person's ARClip account (arclip.design): they sign in and allow the permissions.

The same entry in the MCP settings file:

```json
{
  "mcpServers": {
    "arclip": {
      "type": "streamableHttp",
      "url": "https://editor.arclip.design/api/mcp/v1"
    }
  }
}
```

## If the sign-in window does not open

Use a personal API token instead. The person creates it under **API & MCP** in their ARClip account and pastes it in place of `<your-api-token>`:

```json
{
  "mcpServers": {
    "arclip": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote@0.16.0",
        "https://editor.arclip.design/api/mcp/v1",
        "--header", "Authorization:Bearer <your-api-token>"
      ]
    }
  }
}
```

Never write the token into a file that is committed or shared.

## Check

Call `get_active_project` or `list_projects`. On the Free plan the server can read and check projects; building, generation and publishing need a paid plan.
