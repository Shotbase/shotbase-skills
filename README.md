# Shotbase Skills

- [Shotbase Capture](skills/shotbase-capture/SKILL.md) captures and reframes macOS windows with an editable project and a PNG.
- [Shotbase Presentation](skills/shotbase-presentation/SKILL.md) helps stage, frame, and review instructional screenshots.
- [Shotbase Recording](skills/shotbase-recording/SKILL.md) records, finds, edits, reviews, exports, and shares recordings through the local app.

## Before connecting

Use a signed Shotbase build with MCP support installed in Applications. Open Shotbase before browsing Base, editing, exporting, or sharing. Select the intended account in Shotbase before a share test. macOS Screen & System Audio Recording permission is required for capture. Reconnect MCP after granting it.

The plugin starts `/Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp`. For a separate local build, supply its signed executable path when adding the MCP server manually. The local process runs on the Mac that has the app and recording permission.

## Codex

Register the stdio server with `codex mcp add shotbase -- /Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp`. Copy the three skill folders from this repo to your Codex skills directory. The root manifest also supports local Agent Plugins installation on clients with a local plugin source.

## Claude Code

Start a local session with `claude --plugin-dir /absolute/path/to/shotbase-skills`. The plugin includes the skills and their Shotbase server. Check `/mcp` to confirm that the server connected.

## Grok Build

Use the repo folder as a local Agent Plugins package. In Grok Build, add it from the plugin manager. To connect the MCP server manually, use a command server in the Agents Window with the executable and arguments in `mcp.json`, or configure the same stdio command under `[mcp_servers.shotbase]` in the Terminal UI.

## Verify the workflow

Try “Find my latest Calculator recording, show a frame at 1 second, trim the end, and export an MP4.” Confirm the client has `list_captures`, `edit_project`, `review_project`, and `export_project`, and check the returned project and export locally. When creating a new recording, the client can use its own Mac interaction tools where available. To verify sharing, use a synthetic test capture on your approved account.
