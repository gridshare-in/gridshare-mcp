# Installing the GridShare MCP connector

The GridShare connector is a hosted, remote MCP server. There is nothing to download, build or run.

- Address: `https://gridshare.in/mcp`
- Transport: Streamable HTTP
- Authentication: none (no API key, no sign-in)
- Read only: it cannot rent, stop or charge anything.

Add it to the MCP settings as a remote server:

```json
{
  "mcpServers": {
    "gridshare": {
      "type": "streamableHttp",
      "url": "https://gridshare.in/mcp"
    }
  }
}
```

To check it works, ask: "List GridShare's GPUs with 24 GB of VRAM or more and their rates."
