---
name: shotbase-recording
description: Record, find, edit, review, export, or explicitly share a macOS recording through the local Shotbase MCP. Use for walkthroughs, desktop demos, narrated clips, and versions of a Shotbase recording.
---

# Shotbase Recording

Use the signed Shotbase app and its local MCP. Check which tools the current client exposes. The matching app must be running for Base, saved-project edits, and sharing.

## Record or find a take

- For an existing recording, call `list_captures` with `kind: "screen_recording"` and the user's search term when available. Resolve ambiguous matches before editing or sharing.
- For a new take, discover the requested window or display. Start that target with `start_recording`. Use the saved capture defaults unless the user requests overrides.
- If the host can act on the target, report actual successful clicks with `record_cursor_clicks`. Use timestamps from the Mac's clock and coordinates normalized to the recording's top left. The host supplies the interaction. Shotbase records the pixels and synthesizes the editable cursor.
- Stop the take on the same connection. Keep its editable project path. For a still or foreground menu, use Shotbase Capture.

## Edit and verify

- Inspect the project before changing anything. Close the target editor window if it is open and keep Shotbase running. Use the inspected revision for `edit_project`. Reuse the same request ID and arguments for an identical retry. On a conflict, inspect again before deciding whether the edit still applies.
- For spoken content, generate a transcript when microphone audio is available. Cut or correct by block ID. Use playback timestamps for timeline edits and source timestamps when identifying transcript material. Within an ordered batch, each timeline edit changes the clock for later operations.
- After editing, inspect the saved revision and use `review_project` to see the key moments, including both sides of any important cut. Use preset IDs or exact dimensions for the requested exports. Keep the editable project with the result.

## Deliver

Return the local preview or export and the project path. Use `share_capture` only when the user explicitly asks for a Shotbase share. Verify the signed-in owner when one is specified. To revise an existing share, use `update_shared_capture` with the same project and exact link, then check the returned revision and link.
