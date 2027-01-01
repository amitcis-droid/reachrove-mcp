# ReachRove Remote MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.amitcis--droid%2Freachrove--mcp-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=reachrove)
[![ReachRove SEO, AEO & Brand Governance MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.amitcis-droid/reachrove-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.amitcis-droid/reachrove-mcp)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/amitcis-droid/reachrove-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-amitcis-droid-reachrove-mcp-ff3d2228/badge.svg)](https://www.tensorblock.co/mcp/servers/github-amitcis-droid-reachrove-mcp-ff3d2228)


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
- AI Catalog (PulseMCP / ARD v1.0): `https://app.reachrove.com/.well-known/ai-catalog.json`
- MCP Server Card (SEP-2127): `https://app.reachrove.com/.well-known/mcp/server-card.json`

## Directory Listings
- **Official MCP Registry:** `io.github.amitcis-droid/reachrove-mcp`
- **Glama MCP Connector:** https://glama.ai/mcp/connectors/io.github.amitcis-droid/reachrove-mcp
- **mcpservers.org:** https://mcpservers.org/servers/amitcis-droid/reachrove-mcp

## Tools (13 Annotated Tools)
- **Read (`mcp.read`):** `list_brands`, `get_brand_overview`, `get_usage_and_billing`, `list_sources`, `list_briefs`, `list_site_checks`, `list_creatives`, `list_proposals`, `list_members`, `list_activity`
- **Write & Metered (`mcp.write`):** `create_source`, `create_brief`, `queue_site_check` (enforces brand RBAC, monthly SEO/AEO allowance holds, and dedicated MCP rate limits).

Plans start at $249/month USD: https://www.reachrove.com/pricing  
Guides: https://www.reachrove.com/guides · Privacy: https://www.reachrove.com/privacy · Support: `help@reachrove.com`
