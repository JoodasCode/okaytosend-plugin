# Installing Okaytosend

Okaytosend is a remote MCP server. There is nothing to download or build.

1. Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "okaytosend": {
      "type": "streamableHttp",
      "url": "https://mcp.okaytosend.com"
    }
  }
}
```

2. Connect. The server asks the person to sign in at okaytosend.com in the browser and choose a workspace. A free account has 25 checks a month and needs no card.

3. For an agent that runs without a person to sign in, create a key at https://okaytosend.com/connect and add it as a header instead:

```json
{
  "mcpServers": {
    "okaytosend": {
      "type": "streamableHttp",
      "url": "https://mcp.okaytosend.com",
      "headers": { "Authorization": "Bearer ots_live_..." }
    }
  }
}
```

4. Test it by asking: "Check this email with Okaytosend before you send it", followed by the email.

The six tools are check_email, get_check, get_latest_check, list_projects, get_project and add_source. Setup for other clients: https://okaytosend.com/docs/connect
