# Ryffar LinkedIn MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/ryffar/ryffar-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-com.ryffar%2Flinkedin--mcp-2563eb)](https://registry.modelcontextprotocol.io/v0/servers?search=ryffar)
[![Glama Connector](https://img.shields.io/badge/Glama-Healthy-16a34a)](https://glama.ai/mcp/connectors/com.ryffar/linkedin-mcp)

Connect **Claude Desktop**, **Claude Code**, **Cursor**, **Windsurf**, and other MCP-compatible AI assistants directly to your LinkedIn workflow using Ryffar's hosted **Streamable HTTP** MCP server. No local server or `npm install` is required.

> This public repository hosts the registry manifest (`server.json`) and public setup documentation for Ryffar's hosted MCP server. The hosted Ryffar platform itself is proprietary software.

- **Docs & Full Tool Reference:** https://ryffar.com/features/linkedin-mcp
- **Step-by-Step Setup Guide:** https://ryffar.com/blog/connect-linkedin-to-claude-and-cursor-mcp
- **Endpoint (Streamable HTTP):** `https://mcp.ryffar.com/mcp`
- **Official Registry ID:** `com.ryffar/linkedin-mcp`
- **Free Browser Tools (No Login):** https://ryffar.com/tools

## What You Can Do

- Draft and refine LinkedIn posts that match your natural writing style and personality
- Manage draft variants, posting slots, and scheduled personal profile or company page posts
- Automate delayed follow-up self-comments, self-reposts, and self-reactions
- Read and reply to reader comments from one unified inbox
- Review engagement insights and account relationships
- Guard high-impact write and publish actions behind explicit confirmation previews

## Quick Setup

1. Create a workspace-scoped API key (`read`, `write`, or `admin` scope) inside **Ryffar Dashboard -> Settings -> API Keys**. Keys use the `ryf_mcp_<your_key>` format, are shown once, and can be revoked immediately.
2. Add the server to your MCP client config (`claude_desktop_config.json`, `.cursor/mcp.json`, or your client's MCP config file):

```json
{
  "mcpServers": {
    "ryffar": {
      "url": "https://mcp.ryffar.com/mcp",
      "headers": {
        "Authorization": "Bearer ryf_mcp_<your_key>"
      }
    }
  }
}
```

Or add it in **Claude Code** from your terminal:

```bash
claude mcp add --transport http ryffar https://mcp.ryffar.com/mcp --header "Authorization: Bearer ryf_mcp_<your_key>"
```

3. Restart or reload MCP servers in your client.

## Troubleshooting

- **`404` on browser `GET`:** The endpoint accepts `POST` JSON-RPC 2.0 requests (Streamable HTTP), not plain browser `GET` navigation.
- **`401` / Unauthorized:** Double-check the `Authorization` header starts with `Bearer ryf_mcp_` and that the key has not been revoked.
- **Permission scope errors:** Drafting and scheduling require a `write` key; immediate unscheduled publishing or deletion requires an `admin` key.

## Free LinkedIn Tools & Guides (No Login)

- **LinkedIn Wrapped:** https://ryffar.com/wrapped
- **LinkedIn Post Analyzer & Scorer:** https://ryffar.com/tools/linkedin-post-analyzer
- **LinkedIn Post Preview (Mobile & Desktop):** https://ryffar.com/tools/linkedin-post-preview
- **LinkedIn Banner Maker:** https://ryffar.com/tools/linkedin-banner-maker
- **LinkedIn Banner Size & Safe Zone Guide:** https://ryffar.com/blog/linkedin-banner-size-and-safe-zone-guide-2026

## Links

- Website: https://ryffar.com
- Company LinkedIn: https://www.linkedin.com/company/ryffar
- Glama Connector: https://glama.ai/mcp/connectors/com.ryffar/linkedin-mcp
- Awesome MCP Servers: https://mcpservers.org/servers/ryffar/ryffar-mcp
- Support: hello@ryffar.com
