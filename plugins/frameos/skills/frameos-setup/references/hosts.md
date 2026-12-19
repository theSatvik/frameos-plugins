# Connecting FrameOS in Claude

Reference for the frameos-setup skill. Every Claude app connects to the same FrameOS server, `https://frameos.studio/mcp`, and the user signs in with their FrameOS account in their own browser.

The proof in every app is the same: ask "What is my FrameOS credit balance?" and Claude should answer with the workspace name and credits from `whoami`. Menu names can move between versions; if a label differs, look for the app's Connectors or MCP servers page.

## Claude Code (terminal and the Desktop Code tab)

- Add FrameOS from the Claude Directory in the plugin menu, then start a new session so the FrameOS tools appear.
- Sign in, or sign in again: open the MCP servers menu, choose FrameOS (listed as `plugin:frameos:frameos`) and finish the sign-in in the browser.
- Sign out: in the same menu, choose FrameOS and clear its sign-in. For a 403 permission error, sign out this way and then sign in again.
- A run that can't open a browser can't sign in, so sign in once in an interactive session first. If FrameOS was also added as a claude.ai connector with the same address, Claude Code uses its own copy and hides the connector.

## Claude.ai web, Claude Desktop, Cowork

- Add FrameOS from the Claude Directory, then connect your FrameOS account when asked.
- Team and Enterprise: an Owner adds FrameOS for the organization on the admin Connectors page; then each member clicks Connect.
- Is it connected: FrameOS shows as connected in Customize > Connectors. Then ask for the credit balance.
- Sign in again: Customize > Connectors > FrameOS > Connect. For a 403 permission error, remove FrameOS and add it again.
- Chat apps usually can't send a local video file to FrameOS. Use a public link, or upload the file in the FrameOS web app at https://frameos.studio/dashboard.

## Any other app

Steps for every other app are at https://frameos.studio/plugin.
