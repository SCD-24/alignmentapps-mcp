# AlignmentApps Remote MCP Servers

Public connector manifests and setup docs for the hosted Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers operated by [AlignmentApps](https://alignmentapps.com) (Fetchwork LLC).

All 5 endpoints below are stateless, read-only remote MCP servers published to the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.alignmentapps) under the verified `com.alignmentapps/*` domain namespace.

## Hosted Remote MCP Servers

| Server | Official Registry ID | Streamable HTTP Endpoint | Docs & Free Web Tool |
|---|---|---|---|
| **Vendor Status Alerts** | `com.alignmentapps/vendor-status-alerts` | `https://alignmentapps.com/mcp/vendor-status-alerts` | [Overview & Live Catalog](https://alignmentapps.com/products/vendor-status-alerts/) |
| **DNS & DMARC Watch** | `com.alignmentapps/dns-dmarc-watch` | `https://alignmentapps.com/mcp/dns-dmarc-watch` | [Overview & Instant Auditor](https://alignmentapps.com/products/dns-dmarc-watch/) |
| **MCP Watch** | `com.alignmentapps/mcp-watch` | `https://alignmentapps.com/mcp/mcp-watch` | [Overview & Instant Inspector](https://alignmentapps.com/products/mcp-watch/) |
| **API Deprecation Radar** | `com.alignmentapps/api-deprecation-radar` | `https://alignmentapps.com/mcp/api-deprecation-radar` | [Overview & Sunset Calendar](https://alignmentapps.com/products/api-deprecation-radar/) |
| **SAML & OIDC Cert Watch** | `com.alignmentapps/saml-cert-watch` | `https://alignmentapps.com/mcp/saml-cert-watch` | [Overview & Cert Inspector](https://alignmentapps.com/products/saml-cert-watch/) |

Machine-readable discovery catalog: `https://alignmentapps.com/.well-known/ai-catalog.json`

## What Each Server Does

- **Vendor Status Alerts (`com.alignmentapps/vendor-status-alerts`):** Query live operational status, active incidents, and account watchlists across 115 cloud, AI, and SaaS vendor status pages.
- **DNS & DMARC Watch (`com.alignmentapps/dns-dmarc-watch`):** Inspect SPF 10-lookup limits, DMARC policies, DKIM selectors, CAA rules, and monitored DNS drift.
- **MCP Watch (`com.alignmentapps/mcp-watch`):** Check remote MCP server reachability, tool-schema drift, and prompt-injection changes on monitored endpoints.
- **API Deprecation Radar (`com.alignmentapps/api-deprecation-radar`):** Look up end-of-life and shutdown dates for cloud runtimes, databases, SDKs, and AI models.
- **SAML & OIDC Cert Watch (`com.alignmentapps/saml-cert-watch`):** Inspect SAML 2.0 metadata XML and OIDC JWKS signing certificates for expiration and silent key rotations.

## Authentication

All endpoints use standard Bearer API key authentication (`Authorization: Bearer <API_KEY>`).

1. Create a free account at [alignmentapps.com/account](https://alignmentapps.com/account/).
2. Generate a read-only API key from your account settings.
3. Add the server URL and header to your MCP client.

## Client Configuration

### Cursor / VS Code / Generic `mcp.json`

```json
{
  "mcpServers": {
    "alignmentapps-vendor-status": {
      "url": "https://alignmentapps.com/mcp/vendor-status-alerts",
      "headers": {
        "Authorization": "Bearer YOUR_ALIGNMENTAPPS_API_KEY"
      }
    },
    "alignmentapps-saml-cert-watch": {
      "url": "https://alignmentapps.com/mcp/saml-cert-watch",
      "headers": {
        "Authorization": "Bearer YOUR_ALIGNMENTAPPS_API_KEY"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http alignmentapps-vendor-status \
  https://alignmentapps.com/mcp/vendor-status-alerts \
  --header "Authorization: Bearer YOUR_ALIGNMENTAPPS_API_KEY"
```

## Protocol & Security Notes

- **Transport:** Streamable HTTP (`POST`, stateless JSON-RPC 2.0).
- **Supported protocol versions:** `2026-07-28`, `2025-11-25`, and `2025-06-18`.
- **Read-only by design:** Every exposed tool carries `readOnlyHint: true` and cannot modify account state or alert destinations.
- **Live system status:** [alignmentapps.com/status](https://alignmentapps.com/status/)

## Registry Manifests

The validated Official MCP Registry manifests are included under [`servers/`](./servers/):

- [`servers/vendor-status-alerts/server.json`](./servers/vendor-status-alerts/server.json)
- [`servers/dns-dmarc-watch/server.json`](./servers/dns-dmarc-watch/server.json)
- [`servers/mcp-watch/server.json`](./servers/mcp-watch/server.json)
- [`servers/api-deprecation-radar/server.json`](./servers/api-deprecation-radar/server.json)
- [`servers/saml-cert-watch/server.json`](./servers/saml-cert-watch/server.json)

## Support

Questions or vendor requests: [alignmentapps.com](https://alignmentapps.com) or `support@alignmentapps.com`.
