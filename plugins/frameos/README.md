# FrameOS for Claude

Turn a long video into captioned vertical shorts without leaving Claude. Paste a link to a podcast, stream, interview or webinar, and FrameOS finds the moments worth sharing, cuts them into clips that keep the speaker in frame, and adds captions people can read with the sound off. Then ask Claude to restyle the captions, export MP4s, make thumbnails from real frames of your video, draft a title and caption for each platform, or post a clip to an account you connected in FrameOS.

This folder is the whole Claude plugin: eight skills and the FrameOS connector.

## What's inside

- **Skills:** frameos-setup, frameos-clip, frameos-captions, frameos-find-moments, frameos-thumbnails, frameos-publish, frameos-library and frameos-repurpose.
- **Connector:** the hosted FrameOS MCP server at https://frameos.studio/mcp. You sign in once with your FrameOS account in your browser.

## Getting started

Add FrameOS from the Claude Directory, then connect your FrameOS account when Claude asks. Steps for other apps are at https://frameos.studio/plugin.

## AI models FrameOS uses

FrameOS uses AI models on its own servers to do some of the work, so part of what it returns is written by those models, not by the Claude you're chatting with. FrameOS calls Anthropic's Claude, Google's Gemini, and open models run by Groq to transcribe the audio, pick and title clips, write thumbnail headlines and draft post copy.

## What this plugin sends

- **Two addresses, nothing else.** The plugin points Claude at the FrameOS connector, https://frameos.studio/mcp, and at FrameOS sign-in, https://clerk.frameos.studio, which you see once when you connect your account. Links the connector hands back for uploads and finished files point at FrameOS's own file storage and expire.
- **No code of its own.** The plugin is written instructions (skills) and the connector's address. It contains no scripts or programs, and nothing runs when you add it. Claude makes every request.
- **No tracking.** No analytics or telemetry. The only extra detail is the plugin's version number, sent with each request to FrameOS.
- **Nothing goes public without you.** The skills ask you to confirm every post, every time, before anything is published.

Making clips and thumbnails uses credits from your FrameOS account; plans are on https://frameos.studio/pricing.

[Privacy policy](https://frameos.studio/privacy) · [Terms](https://frameos.studio/terms) · [Support](https://frameos.studio/contact) · support@frameos.studio
