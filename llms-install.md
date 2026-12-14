# Installing the Omkar Cloud MCP server (for AI agents)

Omkar Cloud is a hosted, remote MCP server. There is nothing to clone, build or run: only add the server to the MCP settings.

- Server name: `omkar-cloud`
- URL: `https://mcp.omkar.cloud/mcp`
- Transport: Streamable HTTP

## 1. Add the server

Add this entry to the client's MCP settings file (for Cline: `cline_mcp_settings.json`, opened from the MCP Servers panel → Configure):

```json
{
  "mcpServers": {
    "omkar-cloud": {
      "type": "streamableHttp",
      "url": "https://mcp.omkar.cloud/mcp"
    }
  }
}
```

Keep any servers already in the file.

## 2. Sign in

If the client supports MCP sign-in (OAuth), it opens a browser page: the user signs in with their Omkar Cloud account (free sign-up at https://www.omkar.cloud) and clicks **Allow**.

If the client cannot sign in, use an API key instead. Ask the user to copy their key from https://www.omkar.cloud/api-key and add it as a header:

```json
{
  "mcpServers": {
    "omkar-cloud": {
      "type": "streamableHttp",
      "url": "https://mcp.omkar.cloud/mcp",
      "headers": { "Authorization": "Bearer YOUR_OMKAR_CLOUD_API_KEY" }
    }
  }
}
```

Never invent a key, and never commit it to a repository.

## 3. Check it works

The server has four tools: `search_apis`, `get_api_details`, `get_endpoint_details` and `call_api`. Call `search_apis` with `{"query": "google maps"}`: it should return the Google Maps Scraper API. Searching and reading docs are free; each `call_api` uses one request from the user's plan.
