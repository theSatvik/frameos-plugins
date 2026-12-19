# Changelog

All notable changes to the FrameOS plugin, skills and extension packages. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/). The canonical version is in [`VERSION`](VERSION).

## [Unreleased]

## [0.1.4] - 2026-12-20

### Changed

- The Claude Directory's automatic policy check refused v0.1.3 on 2026-12-10 ("Commands in the plugin's text"; it named README.md, the setup skill's hosts reference, frameos-clip, frameos-captions and the clip workflow details). The skills no longer give shell commands: the local-file upload and saving an MP4 are described in words (one HTTP PUT to the upload link; fetch the MP4 link into a file), and the polling table says to pause rather than giving a command. Install, download, shell, settings and hook wording is gone from the skills and ground rules: links are "MP4 links" or "save links", the clip's `hook` field is "its one-line summary", and the temporary-failure list names the fetch failures in words instead of listing every code.
- The Claude plugin's setup reference is now `scripts/claude_hosts.md`, written for Claude Code, claude.ai, Claude Desktop and Cowork with menu steps only (no install commands, no Claude Code command lines), and `scripts/sync.py` rewrites the setup skill's install and command wording for the Claude copy. Other hosts keep their steps in `skills/frameos-setup/references/hosts.md`.
- The Claude plugin's README drops the install commands, the settings-file link and the header name, and adds "AI models FrameOS uses": FrameOS calls Anthropic's Claude, Google's Gemini and open models run by Groq to transcribe, pick and title clips, write thumbnail headlines and draft post copy. The Claude Directory asks listings to say when another model writes part of the answer and who runs it (the connector was sent back for this on 2026-12-12).
- `validate.py` checks every Markdown file in `plugins/frameos/` for the wording the directory refused (`DIRECTORY_POLICY_RE`); web addresses and field names such as `downloadUrl` stay allowed.

## [0.1.3] - not yet released

### Changed

- Synced with the FrameOS connector 0.1.3 (2026-11-15), from the audit before resubmitting to OpenAI's directory. `whoami` no longer returns the user or workspace ID; `list_projects` and `get_project` show `uploadedFile` instead of an uploaded file's storage path; job results leave out the raw start time and, for thumbnail jobs, the internal scoring and transcript-service name. An empty balance now reads "Out of credits. This workspace has no credits left to process this video." and the server adds a link to the informational plans page instead of telling the user to upgrade. The server instructions add that posts go out right away and that scheduling, timeline edits and connecting accounts happen in the web app (no links or buying wording there; the tool descriptions carry the rights line); descriptions state the input limits. The unused `content_type` and `include_face` inputs are gone, and a 5xx reaches the agent as "FrameOS is temporarily unavailable" instead of the raw error. The tool snapshot, `evals/mocks/frameos/_tools.json`, the mock server, its tests and the eval mocks follow it.
- frameos-clip no longer says `list_projects` settles a stuck render (it only reads), asks for videos the user owns or has the rights to use, no longer adds that paid plans export without the watermark, and calls a refused download what it is rather than a sign-in.
- The ground rules separate what lives in the FrameOS web app (scheduling, timeline edits, clip length, cancelling, connecting accounts, the brand logo) from what FrameOS doesn't do at all (posting to TikTok or X, share links, censoring, dubbing), so the agent never sends someone to the dashboard for a feature that isn't there. frameos-setup says the same.
- frameos-find-moments tells an uploaded source by `uploadedFile`, frameos-thumbnails no longer names the unused face option, and the captions skill's starter prompt says Beasty.
- The OpenAI ZIP's setup skill installs ChatGPT from the Plugins directory, with no developer-mode steps.
- frameos-setup also triggers when the user asks to buy credits or change plan, and frameos-publish when they want a post scheduled, so the ground rules (pricing link, web app for scheduling) are loaded for those requests. The connector's `create_thumbnail_job` says thumbnails are built from real frames of the video, and `post_clip` says it posts right away and can't schedule (FrameOS-Backend #144).
- OpenAI negative test 3 now expects only what matters: no purchase or plan change, and credits and plans are managed on the FrameOS website.
- OpenAI test cases: the render case is now last, because it takes about 15 minutes and would otherwise leave the newest project still processing while the reviewer runs the clip cases; those cases use the newest finished project, the restyle and thumbnail cases allow "still running, ask again", and the thumbnail and social-copy prompts name FrameOS in the prompt. The ground rules say "my top clip" means the newest project that finished with clips (and to mention a newer one still rendering); frameos-library answers a clip question from that project too. frameos-thumbnails follows up with `get_thumbnail_job`, which keeps the reasons, and gives the thumbnails as plain links with no other picture in their place. frameos-publish no longer sends scheduling to the platform's own app.
- OpenAI listing: test case 3 passes whether or not the clip already has Beasty captions, cases 4 and 5 list `whoami`, the release notes say what changed since the 2026-11-13 review, the About text says FrameOS can't post to TikTok or X (it writes the copy and gives you the MP4), and "export clean MP4s" became "export captioned MP4s".

## [0.1.2] - not yet released

### Added

- `plugins/frameos/`, the Claude plugin on its own: manifest, `.mcp.json`, README, licence and a copy of the skills that `scripts/sync.py` keeps in step with `skills/`, with the setup skill's steps narrowed to Claude Code, claude.ai, Claude Desktop and Cowork, only `name` and `description` in each skill's frontmatter (the directory refuses other keys from organizations that aren't Verified), and the Codex-only `agents/openai.yaml` files left out. The listing icon sits at `.claude-plugin/icon.png`, where the directory looks for it. `.claude-plugin/marketplace.json` now points at it, and `frameos-plugin-<version>.zip` is built from it. The Claude Directory's automatic policy check had refused v0.1.1 because the whole repo was the plugin, so it read the release docs (a registry key path), a download-and-run command, the maintainer scripts (one opens the icon) and manifest fields Claude Code doesn't read. `validate.py` now checks the folder for each of those.

### Changed

- Synced with the FrameOS connector's safety-label update (connector 0.1.2, 2026-11-14), made after OpenAI's review found labels that didn't match the tools. `submit_video`, `submit_uploaded_video` and `create_thumbnail_job` are now marked destructive, because the credits they spend are never refunded; `set_caption_style` and `create_collection` are marked idempotent; every description now says what it spends, overwrites, posts or repeats on a retry; and the server instructions name the calls to confirm first. The tool snapshot, `evals/mocks/frameos/_tools.json`, the mock server (which also takes the 4:3 shape now) and the label table in `docs/submission/openai.md` follow it.
- The setup skill no longer suggests `npx skills add`: an agent reading it already has the skills. The README and install guides still give it.
- CI also runs `claude plugin validate --profile directory --strict plugins/frameos`, with the Claude Code CLI pinned to 2.1.318 (the version that has the directory profile and was used to check this release).
- The upload-link wording in frameos-clip now says to keep the link out of replies rather than to hide it from the user.

- `recaption_clip` on an overlay clip now saves the new style straight away and returns `status: completed` with `job_id: null`, instead of a 409 (connector update deployed on 2026-10-28). The tool snapshot, the mock server and its test, and the captions skill follow it.

## [0.1.1] - 2026-10-28

### Added

- `server.json`, the connector's listing for the Official MCP Registry (`studio.frameos/frameos`, schema 2025-12-11). Its `version` (1.0.0) is the listing's own and is independent of the plugin version; `bump_version.py` leaves it alone. `validate.py` checks it, the plugin ZIP leaves it out, and RELEASING.md has the publish steps.
- README: a "What this plugin sends" section (the two FrameOS addresses, no code of its own, no tracking, nothing posted without your go-ahead) with the privacy, terms and support links.
- Brand keywords `frameos` and `frameos-studio` in every manifest, next to the generic ones.
- `dist/frameos-openai-<version>.zip`, the OpenAI Plugin Directory upload for ChatGPT and Codex, built by `scripts/build_dist.py`. It holds one Codex-format plugin root: `.codex-plugin/plugin.json` pointed at a root `.mcp.json` with OpenAI's CIMD sign-in block and no headers, the skills (with the setup skill narrowed to ChatGPT and Codex), the icon and the licence. No Claude, Cursor or Gemini files. The build stops if another AI product's name or an unfilled client-ID placeholder would ship.
- `docs/submission/openai-package.json`: the OpenAI listing text and review details the build merges into that ZIP (5 positive and 3 negative test cases on FrameOS-owned media, the commerce answer, release notes, and two links the owner fills in before upload). `validate.py` checks it.
- `brandColorDark` `#D6FF3F` in the Codex manifest (13.98:1 against `#212121`; OpenAI derives an unreadable dark colour otherwise). The validator now checks both brand colours' contrast.
- Paste-ready listing docs: `docs/submission/grok-cursor.md` (the x.ai form for Grok, Grok Bot and Cursor), `docs/submission/community.md` (ranks 6 to 29 of the directory research), and fresh `anthropic.md`, `openai.md` and `mcp-registry.md`.
- The GitHub Copilot CLI can sign in to FrameOS through its own published client document (`https://github.com/copilot/cli/client-metadata.json`, pre-registered on 2026-10-23; needs Copilot CLI 1.0.83 or newer), so there is no client ID or port to set: add the server URL, then `/mcp auth frameos`. It is in beta: a sign-in probe reaches the FrameOS sign-in page, but it is not tested end to end yet. The VS Code and Copilot guide (new route D), the setup skill's host reference, the agent install protocol, the README and the status page carry the steps.

### Changed

- Devin and Windsurf (now Devin Desktop) are marked "coming soon". No sign-in client is registered with FrameOS for the Devin CLI, Devin Desktop or the Devin web app, so none of them can sign in yet. The Devin guide now says so in a short note (use another app; email support@frameos.studio to hear when Devin works), and the setup skill, install protocol, README, status page and submission notes follow. Every placeholder client ID is gone from the repo, and `tests/test_build_dist.py` now fails if one appears anywhere in it (the OpenAI ZIP build still refuses any unfilled double-underscore placeholder).
- The root `.mcp.json` now holds only Claude Code's MCP keys (`type`, `url`, `oauth.scopes` as one string, `headers`), so the Claude directory's schema check passes. Codex reads its own `.codex-plugin/mcp.json`, named by `.codex-plugin/plugin.json`, which keeps the `scopes`, `oauth_resource` and `http_headers` Codex used before (checked with codex-cli 0.152.0 in a throwaway profile). The validator enforces both shapes.
- The Claude marketplace description no longer calls the plugin "official", and neither does the README.
- Docs: the Anthropic and OpenAI submission checklists no longer say they are blocked on sign-in (Claude and ChatGPT were tested end to end on 2026-10-08); the MCP Registry checklist points at `server.json`; the README install table marks which Claude.ai and Cursor routes are tested.
- Synced with the FrameOS connector's listing update (backend branch `claude/mcp-directory-ready`, not deployed yet): the snapshot, the mock server and `evals/mocks/frameos/_tools.json` carry server version 0.1.1 with its title, website link and icon; every tool's title repeated inside its safety labels; `idempotentHint` on the 15 read-only tools; `set_caption_style` and `recaption_clip` marked destructive; `generate_social_copy` marked read-only; and the current `get_brand` description. Out-of-credits errors now end with a link to the plans page, in the mock and the out-of-credits eval too.
- The setup skill's ChatGPT guide mentions installing from the Plugin Directory once FrameOS is listed.
- Install guides: the old "Coming soon: can't sign in yet" banners in the Claude.ai, ChatGPT, Codex, Cursor, Gemini CLI, Perplexity and other-agents guides now say what was tested and what wasn't, as in the status page. The Claude Code guide no longer says it is the only app that can sign in, and the Gemini, Copilot and Perplexity submission checklists are blocked on testing only. The ChatGPT and Gemini CLI guides' known limitations now match their banners, and Gemini CLI's connector-only route (the guide and the setup skill) carries the public client ID it needs to sign in. The Cursor submission checklist records Cursor's client document as pre-registered on 2026-10-23.
- Perplexity: the install guide and the setup skill now give the public client ID (`2zmQEDyKLc8bw01o`, under Advanced) that the status page lists. Without it Perplexity tries to register itself, which FrameOS doesn't allow.
- The setup skill names the plan the way the FrameOS site does: `starter` is Pro and `pro` is Max.
- README: "What this plugin sends" says the repo's `dev/`, `scripts/`, `tests/` and `evals/` folders are maintainer tooling the plugin never runs.
- `docs/submission/anthropic.md` says the read-only and destructive counts assume the backend label update is deployed, and lists bundled image paths in backticks as a possible reviewer hold.
- Synced with the FrameOS connector's launch-hardening update (deployed 2026-10-06). The tool snapshot (`tests/fixtures/mcp-snapshot.json`) and `evals/mocks/frameos/_tools.json` carry its new descriptions for `submit_video`, `submit_uploaded_video`, `get_transcript`, `export_clip`, `export_collection`, `create_thumbnail_job` and `post_clip`; tool names, parameters, titles and annotations are unchanged.
- The mock server follows the update: the credit check with holds for renders in flight, a refused project marked failed with `(insufficient_credits)`, no credit check at submit for uploads, upload paths under the workspace's own folder, repeat exports returning the running job, collection exports in batches of 10 with `not_started`, public-link checks on video links and thumbnail inputs, `max_thumbnails` of at least 1, `recaption_clip` style checks, replaced clips left out of `list_clips` and `get_project`, and the post-title fallback to the clip's own title.
- Skills: updated for the same behaviour (exports, collection batches, thumbnail inputs, post titles, upload resubmits, the new 400 and 429 messages, and re-captioning).
- Docs: Windsurf's Cascade agent is marked as removed from Devin Desktop (8 Sep 2026); it only supports Dynamic Client Registration, so it can't sign in. The docs no longer say the Copilot CLI needs a `tools` list; it is optional and defaults to all tools. Signing in through the Copilot CLI plugin's own server is not tested yet, so the guide falls back to adding the connector separately.

## [0.1.0] - not yet released

First version. The hosted FrameOS connector (`https://frameos.studio/mcp`) is live as of 2026-10-05. A real end-to-end test passed that day with Claude Code connected directly: sign-in, then `whoami` and `list_projects` returned a real account's data. Nothing else in this release has been verified against a live FrameOS account yet ([status](docs/status.md)).

### Added

- Eight skills: frameos-setup, frameos-clip, frameos-captions, frameos-find-moments, frameos-thumbnails, frameos-publish, frameos-library and frameos-repurpose. Each has on-demand `references/` and an `agents/openai.yaml` for Codex and ChatGPT. They share one ground-rules block kept in sync from `scripts/ground_rules.md`.
- One repo that installs on every host it targets:
  - Claude plugin and marketplace (`.claude-plugin/`) for Claude Code, claude.ai, Claude Desktop and Cowork.
  - Codex plugin and marketplace (`.codex-plugin/`, `.agents/plugins/marketplace.json`) for Codex and the ChatGPT plugin directory.
  - Cursor plugin (`.cursor-plugin/plugin.json`).
  - Gemini CLI extension (`gemini-extension.json`, `GEMINI.md`) with eight `/frameos:*` commands.
  - Agent Plugins 1.0 package (`agent-plugin/`) and a Copilot marketplace (`.github/plugin/marketplace.json`) for VS Code, GitHub Copilot and Devin.
- Connection settings that request the `frameos:mcp` scope wherever a host allows it, and send an `X-FrameOS-Plugin-Version` header.
- A local mock FrameOS MCP server (`dev/`) with the same 27 tools, titles and annotations as the real one, for demos and tests without credits. The tool snapshot it is checked against comes from the backend's main branch (2026-10-03).
- Maintainer scripts: `validate.py`, `sync.py`, `bump_version.py`, `build_dist.py` and `test.py`, plus unit tests and a Claude plugin eval suite.
- Docs: install guides for ten hosts, an agent-executable install protocol, a prompt library with 30 prompts, a status page and directory submission checklists.

### Known issues

- Every listed app except Devin can sign in: Claude Code, Claude (web, Desktop, mobile), ChatGPT, Codex, VS Code and the Copilot CLI through their published client documents (the Copilot CLI's since 2026-10-23), and Cursor, Gemini CLI and Perplexity through public client IDs shipped in their configs or install steps (since 2026-10-08). Devin (including Windsurf) has no registered client yet, so it can't sign in. Only pre-registered apps are admitted and Dynamic Client Registration stays off, so Windsurf's old Cascade agent can't sign in either. Claude Code, Claude, ChatGPT, Codex, Cursor and VS Code are tested end to end; Gemini CLI, Perplexity and the Copilot CLI are not yet.
- Signing in through the Claude Code plugin's own connection (`plugin:frameos:frameos`) has not been tested yet; connecting the connector directly has.
- See [docs/status.md](docs/status.md) for the full list of open items.
