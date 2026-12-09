---
name: shotbase-capture
description: Capture a real macOS window through Shotbase MCP and deliver a local PNG and editable Shotbase project. Use for window screenshots, staged documentation scenes, or captures with custom framing.
---

# Shotbase Capture

Use the connected local Shotbase MCP. If its tools are unavailable, check whether the installed build supports MCP and help the user connect it. For Codex with that build installed in Applications, the setup command is:

```sh
codex mcp add shotbase -- /Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp
```

If Shotbase reports missing Screen Recording access, direct the user to **System Settings → Privacy & Security → Screen & System Audio Recording**, then reconnect after they grant access.

## Capture the requested window

1. Call `list_windows` first. Use `bundle_id` when you know it and select the target by app and window title. If the correct window or dialog is missing, use Computer Use when available to open just the requested state. Prefer the accessibility tree when it gives enough information. Ask the user to open the window if you cannot reach it. If several windows still match, ask which to use before capturing.
2. Use `list_presets` when the request calls for a saved look and you need its ID. Pass the matched `preset_id` to preserve the styling. Use `frame: {"width": 1920, "height": 1280}` for an exact 3:2 canvas, or use the requested pixel dimensions. Supply both dimensions as positive integers. A custom frame overrides only the preset's frame and also works on its own. For a ratio-only request, use dimensions suited to the destination and report them.
3. After any UI setup, follow the window-controls check below and refresh `list_windows`. Call `capture_window` with the target's `window_handle` from the current MCP connection and the optional styling arguments. Keep handles within their session. If a window closes or the handle goes stale, refresh the list and resolve the target again.

## Stage and frame a scene

Identify the one control, field, or result the image should teach. Use Computer Use to prepare the real app state when needed. Fill only the requested fields using safe example data, and keep drafts unsent. For an email scene, put the requested address in **To** and add a short subject and example body if they help. Verify that the sender and inbox are out of frame. If Mail reports a sender or alias error, preserve the current account settings and review whether the draft can still be shown accurately.

Capture the actual app window when the brief calls for a window. Narrow the source window or Shotbase editor before capture when there is excess blank space, then check that the necessary controls remain visible. Release any sharing started by scene setup before the MCP takes the final image. When the connected build advertises `zoom`, use the existing editor transform in `capture_window`. For example, `zoom: {"scale": 1.1, "anchor_x": 0.17, "anchor_y": 0.10}` emphasizes a target near the upper-left. Measure the anchor in source-window coordinates normalized from the top-left. Keep the approved canvas and padding setting, then check the visible wallpaper and window edges in the PNG. The MCP renders the transform and saves it in the editable project without opening the editor.

For a detail shot, aim for the relevant control, field, or group and its immediate context to occupy about one third of the usable width. Treat this as a framing target and keep enough surrounding UI to orient the reader. In an offset composition, match the visible wallpaper margins on the two adjacent edges that fit the subject. For example, use the bottom and left when they give a selection in the lower part of the window more room. Check the finished export.

For screenshots, start with a visible Wedge about 7% of the final image width, roughly 130 px on a 1920 px export. Measure the black shape and white outline, excluding its shadow and transparent edges. Place the tip at a clear edge of the target and use a soft shadow. Check the export at its intended display size. Keep the pointer body and shadow clear of every label and the part of the control readers need to see. Shift the pointer or adjust the framing if there is overlap.

When the image teaches an editor annotation, select it before capture. Frame the selection itself as the subject. Keep the entire native border and all handles inside the export with room around them, and preserve enough of the underlying app to show what the annotation covers.

## Clean up staged scenes

Track which tabs, windows, and temporary UI states you open for the shot. Once you have verified the capture, close the tabs and windows you opened and restore temporary settings you changed for staging, unless the user asks to keep them. Leave tabs and windows that were already open in place. If a staged window contains a draft or an unexpected save prompt, preserve any user work and verify the window before dismissing it.

## Preserve native window controls

When Computer Use starts sharing the window, release **that session** via the client's supported action before capture, leaving the target open. If the client cannot release it and the badge matters, ask the user to end the relevant sharing session and leave the window open. Leave other sharing sessions and macOS privacy settings in place. A completed Computer Use activity does not by itself confirm that sharing has stopped. Verify the exported window controls.

Inspect the PNG for the app's own controls. An inactive gray close button is normal. If the active red button is required, keep the target window focused until capture. If a sharing badge replaced the controls, retry once after the sharing state changes. If the badge persists, report it and keep the result as a draft when clean window controls are required.

## Review and hand off

- Check the actual PNG and project paths, the pixel dimensions, and the visible window state. If you cannot inspect the image, say what you verified.
- For Guide images, follow the brief and current media style guide. Use the approved wallpaper, visible padding, a soft shadow, and real UI with its exact labels. Use synthetic or blank data. If the brief requires a demo account, confirm that a suitable demo window can be prepared before opening a personal inbox or workspace. Keep that asset pending if the required fixture is unavailable. For skill testing, choose another Guide brief that can be captured safely and report the substitution. If the brief calls for a Wedge pointer or annotation, use a supported editing tool within the requested workflow. Flag the gap if none is available.
- Return the PNG path, editable `.shotbase` path, dimensions, and any relevant exception. Provide concise alt text for Guide images. Keep files local unless the user asks for an external handoff. Keep updates brief and group any questions that block capture.
