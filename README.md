# ReachRove Remote MCP Server

Official **ReachRove** Streamable HTTP Remote MCP Server (`https://app.reachrove.com/api/mcp`), authenticated via **OAuth 2.1 PKCE (S256) + Dynamic Client Registration (RFC 7591)**.

## Quick Connect
```json
{
  "mcpServers": {
    "reachrove": {
      "type": "http",
      "url": "https://app.reachrove.com/api/mcp"
    }
  }
}
```

## Discovery Endpoints
- Protected Resource (RFC 9728): `https://app.reachrove.com/.well-known/oauth-protected-resource`
- Authorization Server (RFC 8414): `https://app.reachrove.com/.well-known/oauth-authorization-server`

## Tools (13 Annotated Tools)
- **Read (`mcp.read`):** `list_brands`, `get_brand_overview`, `get_usage_and_billing`, `list_sources`, `list_briefs`, `list_site_checks`, `list_creatives`, `list_proposals`, `list_members`, `list_activity`
- **Write & Metered (`mcp.write`):** `create_source`, `create_brief`, `queue_site_check` (enforces brand RBAC, monthly SEO/AEO allowance holds, and dedicated MCP rate limits).

Support: `help@reachrove.com` · Privacy: https://www.reachrove.com/privacy
