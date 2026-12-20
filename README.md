# Shotbase Skills

The Model Context Protocol (MCP) server runs inside Shotbase for Mac. This repository provides the launcher, client configuration and skills.

Local MCP requires [Shotbase for Mac 1.13.0 (build 36)](https://github.com/notnotDudu/shotbase-releases/releases/tag/v1.13.0) or later. Check your version in About Shotbase.

Use Shotbase from an agent running on your Mac to capture a window, edit an existing project, or review and share a recording. The plugin connects the local MCP and includes three skills.

- [Shotbase Capture](skills/shotbase-capture/SKILL.md) captures public webpages or macOS windows and reviews editable screenshots. Public Web Capture sends the URL to the rendering provider. Use a local window for private pages.
- [Shotbase Presentation](skills/shotbase-presentation/SKILL.md) helps stage, frame, and review instructional screenshots.
- [Shotbase Recording](skills/shotbase-recording/SKILL.md) records, finds, edits, reviews, exports, and shares recordings through the local app.

## Before connecting

Install a signed Shotbase build with MCP support in `/Applications`. Open Shotbase before browsing Base, editing, exporting, or sharing. For window capture or recording, check **System Settings → Privacy & Security → Screen & System Audio Recording**. macOS can attribute capture to the agent that launched Shotbase. If the agent reports a permission error with Shotbase already enabled, check the client or its local runtime, then restart the client and reconnect the MCP. To share, sign in to the intended account in Shotbase.

The plugin runs on the Mac that has Shotbase and recording permission. To test a separate Dev build, use a temporary configuration that points to its signed executable.

To use the local plugin, clone the repository and follow the instructions for your assistant.

```sh
git clone https://github.com/shotbase/shotbase-skills.git
cd shotbase-skills
```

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

When using the Code tab in Claude Desktop, select **This computer**. If the window-listing call reports a recording permission error, macOS may require access for the local Claude Code runtime even when Claude Desktop already has access.

## Claude Desktop Chat

In **Settings → Desktop app → Extensions → Advanced settings**, choose **Install Extension** and open the Shotbase `.mcpb`. Start a new Chat conversation and check that Shotbase is available. The extension runs the signed Shotbase app from `/Applications`.

To package it from this checkout, run the following from the repository root:

```sh
bundle_stage=$(mktemp -d)
install -d "$bundle_stage/bin"
cp claude-desktop/manifest.json "$bundle_stage/manifest.json"
install -m 755 bin/shotbase-mcp "$bundle_stage/bin/shotbase-mcp"
npx --yes @anthropic-ai/mcpb@2.1.2 pack "$bundle_stage" "$PWD/shotbase.mcpb"
```

## Grok Build

In the Agents Window, open **Customize → Plugins → Add → From Local Repository** and choose the skills repo. Use a Git checkout with a commit so Grok Build can resolve the plugin version. In **Customize → MCPs**, wait for the Shotbase connection to load its tools, then start a new local agent session. To connect just the tools, add a command server for `/Applications/Shotbase.app/Contents/MacOS/Shotbase` with `--mcp` as its argument.

If Grok Build reports a screen recording permission error with Shotbase already enabled, check whether **Grok Build** is enabled in **System Settings → Privacy & Security → Screen & System Audio Recording**. Add the installed Grok Build app if it’s missing, then quit and reopen Grok Build before retrying.

## VS Code with GitHub Copilot

Open a local folder and select **Copilot** in Chat. Use **Open Customizations → MCP Servers** to add a command server for `/Applications/Shotbase.app/Contents/MacOS/Shotbase` with `--mcp` as its argument. Use the `shotbase` server name. The Copilot harness also accepts this `.mcp.json` at the root of a local workspace:

```json
{
  "mcpServers": {
    "shotbase": {
      "type": "stdio",
      "command": "/Applications/Shotbase.app/Contents/MacOS/Shotbase",
      "args": ["--mcp"]
    }
  }
}
```

If Copilot reports a managed policy block after sign-in, run **Developer: Policy Diagnostics** in the Command Palette. If it shows no active managed MCP restriction, run **Developer: Sync Account Policy**, then **Developer: Reload Window** and start a fresh local Copilot chat. If an active restriction blocks Shotbase, ask the policy administrator to allow the Shotbase server.

Test `list_frame_presets` first. Once that succeeds, test `list_windows` on the intended app. If macOS denies window listing, check **Screen & System Audio Recording** for Visual Studio Code itself, then quit and reopen VS Code after any permission change.

## Gemini CLI

With an MCP-enabled Shotbase build in Applications, run:

```sh
gemini extensions install https://github.com/Shotbase/shotbase-skills
gemini extensions list
```

Review the extension permissions. Start a new Gemini CLI session, check `/mcp`, and ask for Shotbase's available frame presets. The extension includes all three skills.

## Verify the workflow

Open Calculator and ask: “Use Shotbase to record just the Calculator window, show me a frame, trim the end, and export an MP4 with the project’s saved appearance.” The agent should return an editable `.shotbase` project and an MP4. Export dimensions can change while the saved padding stays in effect. Supply a padding override when the export needs different padding.

On builds that offer `duplicate_project` and `save_to_base`, try “Make a 9:16 copy in Base, keep the original and export the copy at 1080 × 1920.” Reopen the copy to check the timeline. The MP4 is a separate deliverable. A review image is only a preview. An export access error should leave the editable project available.

Try “Find my Calculator recording and preview the first second.” Ask for an edit and review it before publishing. On builds that support live editing, open a recording with captured clicks and ask “Add auto zooms to this recording.” Press ⌘Z to undo the batch or choose Done to save. For a closed project, the MCP saves automatically and can undo the latest edit once.

Ask “Does this already have a share link?” to check the account and link without publishing. To publish, explicitly request a share. Anyone with the link can view it. To revise the video, ask the agent to update that same link after reviewing the edit.

## OpenCode V1

Merge this entry into the `mcp` section of your `opencode.json`, keeping any other servers. Run `opencode mcp list` to check the connection.

```json
{
  "mcp": {
    "shotbase": {
      "type": "local",
      "command": ["/Applications/Shotbase.app/Contents/MacOS/Shotbase", "--mcp"],
      "enabled": true
    }
  }
}
```

Ask OpenCode to list Shotbase frame presets. For a bug report, try “Record the Calculator window while I reproduce the bug. Show me a preview before sharing.”

## Kilo Code and Cline

Use the local Shotbase entry below in your client's MCP settings. Keep any existing servers and approval rules. Reconnect and ask for Shotbase's available frame presets.

```json
{
  "mcpServers": {
    "shotbase": {
      "command": "/Applications/Shotbase.app/Contents/MacOS/Shotbase",
      "args": ["--mcp"]
    }
  }
}
```

## Kiro

Install Shotbase in `/Applications` and open it. [Add Shotbase to Kiro](https://kiro.dev/launch/mcp/add?name=shotbase&config=%7B%22command%22%3A%22%2FApplications%2FShotbase.app%2FContents%2FMacOS%2FShotbase%22%2C%22args%22%3A%5B%22--mcp%22%5D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Check the executable and the `--mcp` argument in Kiro’s confirmation dialog before you install. This configuration leaves automatic approvals empty.

For manual setup, merge the `mcpServers` example above into `~/.kiro/settings/mcp.json`. Check the MCP Servers view and ask Kiro to list the available Shotbase frame presets.

## Hermes Agent

Install the portable plugin from this repository with `hermes plugins install Shotbase/shotbase-skills`. Review the requested access and enable the plugin in a local Mac session. The package uses Agent Plugins v1 with three skills and one stdio MCP server.

By default, Hermes asks for approval before calling a Shotbase tool that can make changes, including publishing a capture or replacing the media at an existing share link.

## Access and privacy

The local launcher runs the installed Shotbase executable with `--mcp` for the client session. The server requires a logged-in macOS desktop. The package does not download the Mac app, store credentials or add telemetry. The app supplies the tools at runtime, so the tools available depend on the installed build.

Requested actions can list open windows, capture screen contents with macOS permission, read and change Shotbase projects, and write files to your Mac. Web Capture sends the supplied URL to a rendering service. Sharing uploads media to Shotbase using the app's signed-in account. Anyone with the link can view it. Check the destination account and preview the result before asking your agent to share or replace a capture.

[Privacy policy](https://shotbase.com/privacy) · [Contact support](mailto:support@shotbase.com)
