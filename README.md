# Shotbase Skills

Use Shotbase from an agent running on your Mac to capture a window, edit an existing project, or review and share a recording. The plugin connects the local MCP and includes three skills.

- [Shotbase Capture](skills/shotbase-capture/SKILL.md) captures and reframes macOS windows with an editable project and a PNG.
- [Shotbase Presentation](skills/shotbase-presentation/SKILL.md) helps stage, frame, and review instructional screenshots.
- [Shotbase Recording](skills/shotbase-recording/SKILL.md) records, finds, edits, reviews, exports, and shares recordings through the local app.

## Before connecting

Install a signed Shotbase build with MCP support in `/Applications`. Open Shotbase before browsing Base, editing, exporting, or sharing. For window capture or recording, enable Shotbase in **System Settings → Privacy & Security → Screen & System Audio Recording**, then reconnect the MCP server so it starts with the updated permission. To share, sign in to the intended account in Shotbase.

The plugin runs on the Mac that has Shotbase and recording permission. To test a separate Dev build, use a temporary configuration that points to its signed executable.

## Codex

From the cloned skills repo, run:

```sh
codex plugin marketplace add .
codex plugin add shotbase@shotbase
```

Start a new local Codex session and check `/mcp` for Shotbase. To register just the tools, use `codex mcp add shotbase -- /Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp`.

## Claude Code

Sign in to Claude Code before testing. The Code tab in Claude Desktop requires an account with Code access. The [Claude Code authentication](https://code.claude.com/docs/en/authentication) also describes how to connect an Anthropic Console account.

From the cloned skills repo, start a local session with `claude --plugin-dir "$PWD"`. Check `/mcp` for the Shotbase connection.

## Grok Build

In the Agents Window, open **Customize → Plugins → Add → From Local Repository** and choose the skills repo. Use a Git checkout with a commit so Grok Build can resolve the plugin version. In **Customize → MCPs**, wait for the Shotbase connection to load its tools, then start a new local agent session. To connect just the tools, add a command server for `/Applications/Shotbase.app/Contents/MacOS/Shotbase` with `--mcp` as its argument.

If Grok Build reports a screen recording permission error with Shotbase already enabled, check whether **Grok Build** is enabled in **System Settings → Privacy & Security → Screen & System Audio Recording**. Add the installed Grok Build app if it’s missing, then quit and reopen Grok Build before retrying.

## Verify the workflow

Open Calculator and ask: “Use Shotbase to record just the Calculator window, show me a frame, trim the end, and export an MP4 with the project’s saved appearance.” The agent should return an editable `.shotbase` project and an MP4. Export dimensions can change while the saved padding stays in effect. Supply a padding override when the export needs different padding.

To test the share flow, ask the agent to create a Shotbase link for a synthetic recording. Confirm the signed-in account before sharing. Anyone with the link can view it. To revise the video, ask the agent to update that same link after saving the edit.
