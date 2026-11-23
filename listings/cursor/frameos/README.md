# FrameOS

Cursor plugin that connects agents to [FrameOS](https://frameos.studio) through FrameOS's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Turn long videos into captioned short clips: submit a link or upload, track the render, restyle captions, export MP4s, make thumbnails, draft social copy, and post to connected accounts.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **FrameOS**.
3. Click **Install**, then complete the FrameOS sign-in prompt.

Or run `/add-plugin frameos` in chat.

In Grok Bot, add **FrameOS** from the plugin catalog and complete the same FrameOS sign-in.

## MCP

```json
{
  "mcpServers": {
    "frameos": {
      "type": "http",
      "url": "https://frameos.studio/mcp",
      "placement": "server",
      "auth": {
        "CLIENT_ID": "xdXqonkwYm2XzM1Z",
        "scopes": ["frameos:mcp", "offline_access"]
      }
    }
  }
}
```

Auth is OAuth 2.1 with PKCE (S256). FrameOS's sign-in server does not offer dynamic client registration, so the plugin uses FrameOS's pre-registered public client `xdXqonkwYm2XzM1Z` (no secret). Both scopes are advertised by FrameOS (`WWW-Authenticate` on `https://frameos.studio/mcp`, `https://frameos.studio/.well-known/oauth-protected-resource/mcp`, `https://clerk.frameos.studio/.well-known/oauth-authorization-server`). Each user signs in with their own FrameOS account; the first sign-in creates a workspace.

`"placement": "server"` makes Grok Bot dial the server through the hosted MCP path.

## Before you connect

- You need a FrameOS account. Making clips uses FrameOS credits: 1 credit per started minute of source video, charged only when clips are delivered; thumbnails use 10 credits each. Exports, caption changes, copy drafts, collections and posting use no credits. Plans: https://frameos.studio/pricing.
- To post, connect YouTube, Facebook, Instagram or LinkedIn once in the FrameOS web app. Scheduling posts, timeline edits and connecting accounts happen there, not through these tools.

## What agents can do

| Category | Capabilities |
| --- | --- |
| Clips | Submit a video link or a local file (through a one-hour upload link), track the render, list ranked clips |
| Captions | Change caption style, font, size, position and animation on a clip |
| Exports | Get a captioned MP4 download link (expires in about an hour) |
| Thumbnails | Make up to 3 thumbnails per run from real frames |
| Social copy | Draft titles, captions and hashtags |
| Posting | Post a clip to a connected YouTube, Facebook Page, Instagram Business or LinkedIn account |
| Library | Browse projects, transcripts, collections, brand settings and credit use |

The hosted runtime is the source of truth for tool names and schemas.

## Notes

- Only rendering a video and making thumbnails spend credits, and credits are not refunded; the server asks agents to confirm with the user first.
- Posting publishes right away and cannot be undone from FrameOS. The server asks agents to confirm every post with the user first.
- Tool calls run as the FrameOS user who signed in and only see that user's workspace.
- Revoke access by disconnecting the plugin.

## Privacy and terms

- Privacy policy: https://frameos.studio/privacy
- Terms: https://frameos.studio/terms
- Support: support@frameos.studio

## Docs

- FrameOS plugin docs: https://frameos.studio/plugin
- Source: https://github.com/theSatvik/frameos-plugins
- Server URL: https://frameos.studio/mcp

Logo is FrameOS's official mark, as published on frameos.studio.

## License

MIT
