# Shotbase Skills

The [Shotbase Capture skill](skills/shotbase-capture/SKILL.md) helps compatible agents capture a macOS window through Shotbase MCP and return a PNG and an editable Shotbase project.

## Install locally in Codex

Use a Shotbase build with local MCP support. If your client is not connected yet, follow the setup in the skill.

From this repository, copy the skill into your Codex skills directory.

```sh
shotbase_skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/shotbase-capture"
mkdir -p "$shotbase_skill_dir"
cp skills/shotbase-capture/SKILL.md "$shotbase_skill_dir/SKILL.md"
```

On your next Codex turn, try “Use $shotbase-capture to capture Shotbase’s Captures settings window at 1920 × 1280 and return the PNG and editable project.”

For a staged scene, try “Prepare an unsent support email, capture it in Shotbase, and zoom toward the To field.”

For other compatible agents, copy the `skills/shotbase-capture` folder into your client’s skills directory.
