# Installing the spookylab MCP server (for Cline and other agents)

spookylab is a remote MCP server. It is public and read-only, and it speaks Streamable HTTP at one address:

```
https://spookylab.ai/mcp
```

There is nothing to clone, build, or run locally. The server takes no account, sign-in, token, API key, or request header. Do not ask the user for credentials.

## Add the server

Use the name `spookylab`. Pick the method that matches the client.

### Cline in an IDE

Open the MCP Servers panel, go to the Configure tab, and select Configure MCP Servers. That opens the extension's MCP settings JSON. Add this entry under `mcpServers`, beside any servers already there. Do not replace the file.

```json
{
  "mcpServers": {
    "spookylab": {
      "type": "streamableHttp",
      "url": "https://spookylab.ai/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep `"type": "streamableHttp"`. Without a `type`, Cline uses the older SSE transport, and this server is served over Streamable HTTP.

The Remote Servers tab does the same thing without editing JSON: enter the server name `spookylab`, the URL above, and the transport type Streamable HTTP, then select Add Server.

### Cline CLI

```bash
cline mcp add spookylab https://spookylab.ai/mcp --transport http --yes
```

The CLI keeps its servers in `~/.cline/data/settings/cline_mcp_settings.json`, and the JSON entry above works there too.

## Check the connection

The server offers three read-only tools: `list_actions`, `search_actions`, and `get_actions`. Call `list_actions` with no arguments. A working connection returns the catalog, one line per action, with each action's slug, section, summary, and length in tokens.

If the call fails, check the URL and the `type` value first. The server is rate limited, and past a limit it answers with an error and a `Retry-After` header, so wait that long and try again.

## Use it

Call `list_actions`, choose the one to three actions that fit the user's task, and call `get_actions` with their slugs. Apply what comes back as the author's defaults. The user's own instructions come first, and a step in an action such as committing or pushing is a suggestion to confirm with the user. Say which actions you used.

Two actions are offered as MCP prompts only, and their catalog lines say so. `get_actions` does not return them.

## Other files in this repository

`.claude-plugin/` and `skills/` package the same server for Claude Code. Cline does not need them.

Setup for other clients is at https://spookylab.ai/mcp-and-plugins. What the server keeps is described at https://spookylab.ai/privacy#mcp-server, and the terms are at https://spookylab.ai/privacy#as-is.
