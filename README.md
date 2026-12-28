# NetAPI MCP server

[![coderockers/netapi-mcp MCP server](https://glama.ai/mcp/servers/coderockers/netapi-mcp/badges/score.svg)](https://glama.ai/mcp/servers/coderockers/netapi-mcp)

An [MCP](https://modelcontextprotocol.io/) server that gives AI assistants and agents (Claude, Cursor, ChatGPT, Windsurf, VS Code Copilot and any other MCP client) access to [NetAPI](https://netapi.com/) domain intelligence: registered domains of 1,584 TLDs, newly registered and deleted domains, DNS-provider and registrar data, the free NetAPI Top 1M popularity ranking, the compromised domain / IP feed and the blocklists of adult websites for content filtering.

**Endpoints (Streamable HTTP):**

| URL | Who | What |
|-----|-----|------|
| `https://mcp.netapi.com/mcp` | signed-in NetAPI account (OAuth, or `Authorization: Bearer <api_token>`) | all tools; a free account is enough for the free tools with higher limits and for 50 lookups a day, a [plan](https://netapi.com/plans/) raises the limits and unlocks the download links |
| `https://mcp.netapi.com/mcp/public` | no account | the free tools only (the account and plan tools are not listed there), anonymous limits |

## Tools

Free (no plan needed):

| Tool | What it answers |
|------|-----------------|
| `check_compromised` | Is this domain or IP in the compromised feed (phishing, sinkholed malware domains, attacking IPs)? In the current list (an IP: seen in the last 48 h) or listed earlier (an IP: within 30 days), block reason, threat type (`cert-polska`, `sinkhole-ns`, `related-phishing`), registrar. |
| `check_adult_blocklist` | Content filtering: is this domain on the NetAPI blocklists of adult websites (for DNS blockers, routers, parental control, school or office networks)? Strict list (block without a review) or extended list, and the matched name. |
| `search_new_domains` | Domains registered in the last 1-7 days that contain a string: brand monitoring, typosquatting, phishing, keyword trends. |
| `tld_stats` | Registry, active domains, new / deleted in 24 h, growth over 7-365 days, abuse rate, Top 1M presence, policies of a TLD. |
| `domain_rank` | Rank of a domain in the NetAPI Top 1M and inside its TLD. |
| `top_websites` | The 1,000 websites users in a country visit most, in any zone (not only the country's own TLD), with their NetAPI Top 1M rank. |
| `top_1m` | A slice of the Top 1M list. |
| `registrar_info` | Size, rank and abuse rate of a registrar. |
| `dns_provider_info` | Domains, market share and growth of a DNS provider. |
| `list_zones` | All 1,584 zones with their figures. |

With a NetAPI account (lookups: 50 a day on a free account, the download links need a [plan](https://netapi.com/plans/)):

| Tool | What it answers |
|------|-----------------|
| `lookup_domain` | Nameservers and DNS provider, IP with its country and network, domains on the same IP, registration / expiration dates, registrar, Top 1M rank of a domain and whether it is on the lists of adult websites. |
| `lookup_ip` | Domains hosted on an IPv4 address (reverse IP) with registrar, dates, Top 1M rank and compromised status; 25 per call by default, up to 100 (a free account sees the first 100 domains of an address, a plan the first 1,000). Most popular first when the address hosts up to 1,000 domains. |
| `get_download_url` | A 24-hour link to a domain list or dataset file: the domains of a zone (active / new / deleted, one zone or all zones), of a DNS provider or of a registrar. Zone lists = domain names (any plan); datasets = one row per domain with nameservers, IP, country, emails, phones, and every file by DNS provider or registrar (Plus or Pro). |
| `account_info` | Plan and limits of the connected account. |

Free data (Top 1M, compromised feeds, adult website blocklists) is published under CC BY 4.0: credit NetAPI and link to `https://netapi.com/`. Full description of the tools and the connection steps: [netapi.com/help/mcp/](https://netapi.com/help/mcp/).

## Connect

The server speaks standard MCP OAuth (authorization server `https://netapi.com`, dynamic client registration, PKCE), so clients that support it show a NetAPI sign-in when you add `https://mcp.netapi.com/mcp`: sign in with your email code or Google, click **Allow access**, done. Connected apps are listed in your [dashboard](https://netapi.com/dashboard/), where you can disconnect them.

**claude.ai / Claude Desktop:** Settings → Connectors → Add custom connector → URL `https://mcp.netapi.com/mcp` → Connect.

**ChatGPT:** install [NetAPI from the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6aba38a3e0248191a954e7f73e0e6edd) and sign in when asked. Developer mode still works: Settings → Connectors → Add → MCP server URL `https://mcp.netapi.com/mcp`, authentication OAuth.

**Claude Code**

```bash
claude mcp add --transport http netapi https://mcp.netapi.com/mcp
```

then `/mcp` inside Claude Code to sign in. Without an account:

```bash
claude mcp add --transport http netapi https://mcp.netapi.com/mcp/public
```

**Cursor** (`~/.cursor/mcp.json` or the project's `.cursor/mcp.json`): Cursor signs in through OAuth when you add the URL; a NetAPI API token works as well:

```json
{
  "mcpServers": {
    "netapi": {
      "url": "https://mcp.netapi.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_TOKEN" }
    }
  }
}
```

**Google Antigravity CLI** (free tools, no account)

```bash
agy mcp add netapi https://mcp.netapi.com/mcp/public
```

**Other clients:** add a remote MCP server of type "http" / "streamable-http" with one of the URLs above.

## Rate limits

Without an account (`/mcp/public`): 30 requests per minute and 1,000 per day per IP for point lookups, 10 / 20 for zone, registrar and DNS provider statistics, 10 / 200 for list tools, 6 / 50 for `search_new_domains` (100 results per call). A free NetAPI account raises them to 60 / 5,000, 60 / 50, 60 / 1,000 and 60 / 100 (500 results per call); and allows 50 lookups a day (`lookup_domain`, `lookup_ip`); paid plans raise the limits further and unlock `get_download_url`, with Pro at the highest caps (10,000 lookups and 3,000 downloads a day). Limits and error messages come from the JSON API: see the [request-limit table](https://netapi.com/help/api/#rate-limits) and the [MCP server page](https://netapi.com/help/mcp/).

## How it works

The Worker is a thin layer: every tool call is one GET request to the NetAPI JSON API (`https://netapi.com/api-json/`), the answer is returned to the client as JSON text. Tokens are validated by the site and cached for a minute; nothing else is stored in the Worker. `/.well-known/oauth-protected-resource` points clients to the authorization server. Files are never streamed through it: `get_download_url` returns a temporary link instead.

## Development

```bash
npm install
npm run typecheck
npm run dev        # http://localhost:8787/mcp (and /mcp/public)
npm run deploy     # wrangler deploy (or connect the repo in the Cloudflare dashboard)
```

Test with the MCP Inspector: `npx @modelcontextprotocol/inspector`, add a Streamable HTTP server with `http://localhost:8787/mcp/public` (or the production URL to test the sign-in).

### Run locally over stdio

The same tools without the Worker, for MCP clients that start a local process (and for directories that build the server in a container):

```bash
npm install
npm run stdio      # tsx src/stdio.ts
```

Without a token it offers the free tools with anonymous limits, like `/mcp/public`. Set `NETAPI_API_TOKEN` to a NetAPI API token for the account tools and the limits of your plan. Every tool call is one GET to `https://netapi.com/api-json/` (`NETAPI_JSON_API` overrides it).

## MCP Registry

The server is listed in the [MCP Registry](https://registry.modelcontextprotocol.io/) as `com.netapi/mcp` (remote `https://mcp.netapi.com/mcp`); `server.json` is its manifest. A new version: bump `version` in `server.json`, `mcp-publisher login http --domain netapi.com` (domain proof via `/.well-known/mcp-registry-auth`; `dns` works too), then `mcp-publisher publish` from this directory.

## License

MIT for the code in this repository. NetAPI data is subject to the [Terms of Service](https://netapi.com/tos/); the free datasets are CC BY 4.0.

## Mirror

A read-only copy of this repository is on GitLab: https://gitlab.com/netapi-com/netapi-mcp (synced on every push). Issues and pull requests here, please.
