# Changelog

All notable changes to this plugin will be documented here.

## 1.0.0 — initial release

- Added the `frameos` MCP server pointing at FrameOS's hosted Streamable HTTP endpoint (`https://frameos.studio/mcp`).
- Auth uses OAuth 2.1 with PKCE (S256) against FrameOS's sign-in server (`https://clerk.frameos.studio`). FrameOS has dynamic client registration off, so the plugin ships FrameOS's pre-registered public client `xdXqonkwYm2XzM1Z` (no secret). It accepts `http://localhost:8787/callback`, `http://127.0.0.1:8787/callback`, `cursor://anysphere.cursor-mcp/oauth/callback`, `https://www.cursor.com/agents/mcp/oauth/callback`, `https://www.cursor.com/bot/mcp/oauth/callback`, `https://grok.com/connectors-oauth-exchange-code/` and `https://console.x.ai/connectors-oauth-exchange-code/`.
- Scopes `frameos:mcp` and `offline_access` are both advertised by FrameOS: `frameos:mcp` in the server's `WWW-Authenticate` challenge and `/.well-known/oauth-protected-resource/mcp`, both in `https://clerk.frameos.studio/.well-known/oauth-authorization-server`.
- Declares `"placement": "server"` so Grok Bot (desktop and mobile) dials the server through the hosted MCP path and shows the connect card.
- Logo: FrameOS's mark (two lime bars on near-black), the same image as https://frameos.studio/frameos/frameos-logo-1024-plate.png.
