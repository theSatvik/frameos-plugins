# Cursor Marketplace listing (for Cursor staff)

`frameos/` is a ready-to-copy folder for `third_party/frameos/` in [cursor/plugins](https://github.com/cursor/plugins). It replaces the auto-generated draft PR cursor/plugins#1036, which copied v0.1.1 and can't sign in as copied.

What's different from #1036:

- `mcp.json` declares `"placement": "server"`, so Grok Bot shows the connect card and signs in through the hosted MCP path.
- No `X-FrameOS-Plugin-Version` header. Cursor hosts treat servers with custom headers as non-OAuth, and FrameOS needs OAuth. Nothing on FrameOS's side reads that header.
- MCP only for v1, with no skills. Skills can follow in a later re-sync.
- House style: author Cursor, version 1.0.0, a CHANGELOG, and a README that says what spends FrameOS credits.

Marketplace entry for `.cursor-plugin/marketplace.json`:

```json
{ "name": "frameos", "source": "third_party/frameos", "description": "Turn long videos into captioned short clips with FrameOS: submit a link or upload, track the render, restyle captions, export MP4s, make thumbnails, draft social copy, and post to connected accounts." }
```
