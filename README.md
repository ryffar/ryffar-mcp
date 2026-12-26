# Ryffar LinkedIn MCP Server

Connect **Claude Desktop**, **Cursor**, **Windsurf**, and other MCP-compatible AI assistants directly to your LinkedIn workflow using Ryffar's hosted **Streamable HTTP** MCP server. No local server or `npm install` is required.

> This public repository hosts the registry manifest (`server.json`) and public setup documentation for Ryffar's hosted MCP server. The hosted Ryffar platform itself is proprietary software.

- **Docs & Full Tool Reference:** https://ryffar.com/features/linkedin-mcp
- **Step-by-Step Setup Guide:** https://ryffar.com/blog/connect-linkedin-to-claude-and-cursor-mcp
- **Endpoint (Streamable HTTP):** `https://mcp.ryffar.com/mcp`
- **Free Browser Tools (No Login):** https://ryffar.com/tools

## What You Can Do

- Draft and refine LinkedIn posts that match your natural writing style and personality
- Manage draft variants, posting slots, and scheduled personal profile or company page posts
- Automate delayed follow-up self-comments, self-reposts, and self-reactions
- Read and reply to reader comments from one unified inbox
- Review engagement insights and account relationships
- Guard high-impact write and publish actions behind explicit confirmation previews

## Quick Setup

1. Create a workspace-scoped API key (`read`, `write`, or `admin` scope) inside **Ryffar Dashboard → Settings → API Keys**. Keys use the `ryf_mcp_<your_key>` format, are shown once, and can be revoked immediately.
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

3. Restart or reload MCP servers in your client.

## Links

- Website: https://ryffar.com
- LinkedIn Wrapped (Free, No Login): https://ryffar.com/wrapped
- LinkedIn Banner Size & Safe Zone Guide: https://ryffar.com/blog/linkedin-banner-size-and-safe-zone-guide-2026
- Company LinkedIn: https://www.linkedin.com/company/ryffar
- Support: hello@ryffar.com
