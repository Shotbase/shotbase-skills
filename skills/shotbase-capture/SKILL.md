---
name: shotbase-capture
description: Capture or reframe a real macOS window through local Shotbase MCP and deliver an editable Shotbase project and PNG. Use for window snapshots, foreground menus, custom canvas sizes, crops, or editable callouts. For Shotbase Guide stills, also load shotbase-presentation.
---

# Shotbase Capture

For Shotbase Guide stills or product documentation screenshots, load [shotbase-presentation](../shotbase-presentation/SKILL.md) before staging or reframing. Use this file for the MCP workflow.

Use the connected local Shotbase MCP. If its tools are unavailable, check whether the installed build supports MCP and help the user connect it. For Codex with that build installed in Applications, the setup command is:

```sh
codex mcp add shotbase -- /Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp
```

If Shotbase reports missing Screen Recording access, direct the user to **System Settings → Privacy & Security → Screen & System Audio Recording**, then reconnect after they grant access.

## Capture the requested window

1. Call `list_windows` first. Use `bundle_id` when you know it and select the target by app and window title. The window or dialog must be open in the state the user requested. If the required state is unavailable, state what is missing. If several windows still match, ask which to use before capturing.
2. Use `list_presets` when the request calls for a saved look and you need its ID. Pass the matched `preset_id` to preserve the styling. Use `frame: {"width": 1920, "height": 1280}` for a requested 1920 × 1280 canvas, or use the requested pixel dimensions. Supply both dimensions as positive integers. A custom frame overrides only the preset's frame and also works on its own. For a ratio-only request, use dimensions suited to the destination and report them.
3. After any UI setup, follow the window-controls check below and refresh `list_windows`. Call `capture_window` with the target's `window_handle` from the current MCP connection and the optional styling arguments. Keep handles within their session. If a window closes or the handle goes stale, refresh the list and resolve the target again.

## Frame and reframe

- Capture the requested surface through `capture_window`. To include a real menu or panel, use `foreground_window_handle` if the server advertises it. It must come from the same process and MCP session as the base window. Verify the panel is present in the export.
- When the server advertises `zoom`, measure the focal point in the uncropped source including any composited panel. Pass `zoom: {"scale": 1.8, "anchor_x": 0.60, "anchor_y": 0.42}` with `anchor_x` and `anchor_y` normalized from that source’s top-left. Inspect the render and iterate. Use `crop` for transparent inset or an intentional excerpt when the requested surface permits it. Preserve the full source in the project.
- Use `reframe_capture` on a previously captured source when the app state is already correct. Supply the intended frame, preset, zoom, and any callouts for the new export. If the underlying scene or menu is unclear, change the app state and capture again.
- If the server supports `wedge`, place its tip with normalized uncropped-source coordinates. Its `width` is in source pixels and includes transparency. Check the visible pointer size and tip in the final PNG.

## Clean up staged scenes

Track which tabs, windows, and temporary UI states you open for the shot. Once you have verified the capture, close the tabs and windows you opened and restore temporary settings you changed for staging, unless the user asks to keep them. Leave tabs and windows that were already open in place. If a staged window contains a draft or an unexpected save prompt, preserve any user work and verify the window before dismissing it.

## Preserve native window controls

If the capture needs clean native window controls, verify that the target window is free of a sharing indicator before capture. Keep existing sharing sessions and macOS privacy settings intact. Verify the exported window controls.

Inspect the PNG for the app's own controls. An inactive gray close button is normal. If the active red button is required, keep the target window focused until capture. If a sharing badge replaced the controls, retry once after the sharing state changes. If the badge persists, report it and keep the result as a draft when clean window controls are required.

## Verify and hand off

Open the actual rendered PNG and verify the requested contents and dimensions. Confirm the editable Shotbase project exists and corresponds to the PNG. Return both paths, the dimensions, and any deviation from the brief. If an exact state could not be captured, label the result as a draft. Keep files local unless the user asks for an external handoff.
