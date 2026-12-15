---
name: shotbase-capture
description: Capture a public webpage or Mac window, find an earlier Shotbase still, or edit and review a screenshot. Use for foreground menus, custom frames, crops, annotations, PNGs, and editable projects.
---

# Shotbase Capture

For instructional or presentation screenshots, load [shotbase-presentation](../shotbase-presentation/SKILL.md) before staging or reframing.

Use the connected local Shotbase MCP. If its tools are unavailable, check whether the installed build supports MCP and help the user connect it. For Codex with that build installed in Applications, the setup command is:

```sh
codex mcp add shotbase -- /Applications/Shotbase.app/Contents/MacOS/Shotbase --mcp
```

If Shotbase reports missing Screen Recording access, direct the user to **System Settings → Privacy & Security → Screen & System Audio Recording**, then reconnect after they grant access.

## Choose the source

- For one viewport of a public page, call `capture_webpage` with `url`, `viewport_width`, and `viewport_height` in whole pixels. The provider receives the URL. Keep signed URLs, localhost, internal pages, and signed-in sessions local by capturing the open browser window. For a walkthrough, use [shotbase-recording](../shotbase-recording/SKILL.md).
- For an existing still, use `list_captures` with a distinctive search term. It searches Base and saved projects in this output directory. Resolve ambiguous matches with the user. Reopen by `project_path` across sessions.
- Before changing a saved project, keep Shotbase running and close its editor after preserving pending work. Use `inspect_project`, then `edit_project` with its revision as `expected_revision`, a fresh UUID as `request_id`, and ordered operations. Reuse that UUID only for an identical retry. On conflict, inspect again. Use `undo_project_edit` with the latest revision to restore the previous local edit once.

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

## Preserve editable copies

Check `in_base` on `list_captures` results. For an independent version use `duplicate_project` before editing with the inspected path, `expected_revision` and a new UUID as `request_id`. Reuse identical arguments for retries. To add an existing project to Base, call `save_to_base` on its current revision. Both tools return a Base project. Verify membership, reopen the returned path with `inspect_project` and check its frame and annotations. If these tools are missing, retain the editable package and explain the limitation. Never import a flat PNG to replace a project.

## Verify and hand off

Call `review_project` with the saved path and revision, omitting `timestamps_ms` for stills. Review images are for inspection only. If export is blocked, report the recovery step, preserve the project and never substitute an enlarged preview or alternate render. On success, verify the final exported PNG at its requested dimensions. Return the PNG and project paths, dimensions, and any deviation from the brief. Label incomplete results as drafts. Keep files local unless the user asks to share. For link lookup or publication follow [the sharing checks](../shotbase-recording/SKILL.md#deliver).
