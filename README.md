# Shotbase Skills

- [Shotbase Capture](skills/shotbase-capture/SKILL.md) uses local Shotbase MCP to capture and reframe macOS windows, with an editable project and a PNG.
- [Shotbase Presentation](skills/shotbase-presentation/SKILL.md) stages, frames, and visually reviews instructional screenshots. It uses Shotbase Capture for the MCP workflow.

## Install locally in Codex

Use a Shotbase build with local MCP support. Follow the connection steps in Shotbase Capture to set it up.

From this repository, copy both folders into your Codex skills directory. Other skills-compatible clients use the same two folders in their own skill directories.

```sh
shotbase_skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$shotbase_skills_dir"
cp -R skills/shotbase-capture skills/shotbase-presentation "$shotbase_skills_dir/"
```

For an ordinary window capture, try “Use $shotbase-capture to capture Shotbase’s Captures settings and return the PNG and project.”

For a Guide image, try “Use $shotbase-presentation to stage and frame an Annotation Layers still focused on Bring Forward.”
