<p align="center">
  <img src="assets/logo.png" width="96" alt="Omkar Cloud logo">
</p>

<h1 align="center">Omkar Cloud — Scraper & Data APIs (MCP server)</h1>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/omkar-cloud-tools-google-maps-scraper-integrate-62387132/badge.svg)](https://www.tensorblock.co/mcp/servers/omkar-cloud-tools-google-maps-scraper-integrate-62387132)


<p align="center">
  Scrape Google Maps, Amazon, Zillow, LinkedIn Jobs, TikTok, Instagram and 200+ more sites from your AI assistant, as live JSON.
</p>

<p align="center">
  <a href="https://www.omkar.cloud/tools/google-maps-scraper/integrate?utm_source=github&utm_medium=mcp-directory">Setup guide</a> ·
  <a href="https://www.omkar.cloud/tools?utm_source=github&utm_medium=mcp-directory">All APIs</a> ·
  <a href="https://www.omkar.cloud/?utm_source=github&utm_medium=mcp-directory">Free sign-up</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=cloud.omkar/omkar-cloud">MCP Registry</a>
</p>

---

Omkar Cloud is one remote MCP server in front of 260 scraper and data APIs (3,700+ endpoints). Your assistant finds the right API, reads its parameters and calls it for you:

- **Maps & local business:** Google Maps businesses, reviews and contacts, Yelp
- **E-commerce:** Amazon, AliExpress, Alibaba, Shein, Temu, Etsy, Shopify stores
- **Real estate:** Zillow, Realtor.com, Redfin
- **Jobs:** LinkedIn Jobs, Indeed, Glassdoor
- **Social media:** TikTok, Instagram, YouTube, Reddit, X (Twitter)
- **Travel:** Booking.com, Skyscanner, Google Flights, TripAdvisor data
- **And more:** Google Search, sports data (Sofascore, Flashscore), reviews (G2, Trustpilot), finance, news

This repository holds only the connection files (`mcp.json`, `server.json`, a Cursor plugin manifest). The server itself is a hosted service; there is nothing to install or run.

## Connect

| | |
|---|---|
| **URL** | `https://mcp.omkar.cloud/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth with your Omkar Cloud account (the app opens a sign-in page) |
| **API key instead** | Header `Authorization: Bearer <key>`, or the URL `https://mcp.omkar.cloud/<key>/mcp` for apps without sign-in |
| **MCP Registry name** | `cloud.omkar/omkar-cloud` |

Sign-up is free and every API has a free monthly quota (most give 1,000 calls a month).

**Claude Code**

```bash
claude mcp add --transport http --scope user omkar-cloud https://mcp.omkar.cloud/mcp
claude mcp login omkar-cloud
```

**Cursor** (`~/.cursor/mcp.json`), **Windsurf** and most other apps:

```json
{
  "mcpServers": {
    "omkar-cloud": { "url": "https://mcp.omkar.cloud/mcp" }
  }
}
```

**VS Code**

```bash
code --add-mcp '{"name":"omkar-cloud","type":"http","url":"https://mcp.omkar.cloud/mcp"}'
```

**Claude, ChatGPT, Codex, Gemini CLI, Grok Build, Kiro and more:** step-by-step guides on the [setup page](https://www.omkar.cloud/tools/google-maps-scraper/integrate?utm_source=github&utm_medium=mcp-directory).

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `search_apis` | Find an API by site or task | Free |
| `get_api_details` | List an API's endpoints | Free |
| `get_endpoint_details` | Read one endpoint's parameters | Free |
| `call_api` | Run the call and return JSON | One request from your plan |

## Try asking

1. "Find dentists in Austin, TX on Google Maps with their phone numbers, websites, emails and ratings."
2. "Search Amazon for wireless headphones under $50 rated 4 stars and up, and list price and rating."
3. "List 3-bedroom homes for sale in Seattle under $900k on Zillow with price, beds and address."

## Support

- Email: happy.to.help@omkar.cloud
- Privacy policy: https://www.omkar.cloud/legal/privacy

Chetan / Omkar Cloud
