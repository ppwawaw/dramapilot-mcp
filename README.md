# DramaPilot MCP

[DramaPilot](https://dramapilot.com/) is an AI short-drama tool that goes from one sentence to a finished episode: outline, scripts, character and scene images, storyboards, and final video.

The DramaPilot MCP server lets AI agents such as Claude Code, Cursor, and other MCP clients drive that workflow through the Model Context Protocol.

- Website: https://dramapilot.com/
- Setup guide: https://dramapilot.com/mcp
- Official MCP Registry: `com.dramapilot/dramapilot`

## Connection

| | |
|---|---|
| Endpoint | `https://dramapilot.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | `Authorization: Bearer <your DramaPilot API key>` |

Each user uses their own DramaPilot API key. Calls are billed against that user's own DramaPilot credits. Get a key from your DramaPilot account; see the [setup guide](https://dramapilot.com/mcp).

### Example configuration

```json
{
  "mcpServers": {
    "dramapilot": {
      "type": "streamable-http",
      "url": "https://dramapilot.com/api/mcp",
      "headers": {
        "Authorization": "Bearer dp_live_xxx"
      }
    }
  }
}
```

Replace `dp_live_xxx` with your own API key. Do not share your key.

## Tools

Ask your MCP client to list tools after connecting (`tools/list`). Requests without a valid key receive HTTP 401.

## License

The configuration and documentation in this repository are released under the MIT License.
