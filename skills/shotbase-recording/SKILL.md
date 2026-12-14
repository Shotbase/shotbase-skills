---
name: shotbase-recording
description: Record, find, edit, review, export, or explicitly share a macOS recording through the local Shotbase MCP. Use for walkthroughs, desktop demos, narrated clips, and versions of a Shotbase recording.
---

# Shotbase Recording

Use the signed Shotbase app and its local MCP. Check which tools the current client exposes. The matching app must be running for Base, saved-project edits, and sharing.

## Record or find a take

- For an existing recording, call `list_captures` with `kind: "screen_recording"` and the user's search term when available. Resolve ambiguous matches before editing or sharing.
- Discover the requested window or display. Start the window, area or display with `start_recording`. Use saved defaults unless the user requests overrides. The default stop limit is 120 seconds and the maximum is 600. A stationary take needs no interaction. For a demo, agree on who performs the actions. The recorder itself cannot operate the target.
- If the host can act on the target, report actual successful clicks with `record_cursor_clicks`. Use timestamps from the Mac's clock and coordinates normalized to the recording's top left. The host supplies the interaction. Shotbase records the pixels and synthesizes the editable cursor.
- Use `stop_recording` on the same connection. Pair the window-specific start and stop tools if using those instead. Keep the editable project path. Stop previews and `review_recording` show original media. Use `review_project` for the styled result and cursor.

## Edit and verify

- Inspect the project before changing anything. Close the target editor window if it is open and keep Shotbase running. Use the inspected revision for `edit_project`. Reuse the same request ID and arguments for an identical retry. On a conflict, inspect again before deciding whether the edit still applies.
- On a supported Mac, use `transcribe_project` when the saved project has a microphone track. The MCP recorder can capture system audio. It has no microphone or camera selector. Imported audio alone does not establish a microphone track. Check the available tracks before promising speech or camera edits.
- Inspect with `include_transcript` to cut or correct by block ID. Use milliseconds on the edited timeline for cuts and previews, and the original source clock for transcript material. Earlier cuts change later edit times. Clip speed supports 0.05–24× and volume ranges from 0 to 1.
- After editing, inspect the saved revision and use `review_project` to see the key moments, including both sides of any important cut. Use preset IDs or exact dimensions for the requested exports. Keep the editable project with the result.

## Deliver

Return the local preview or export and project path. To undo the most recent local edit once, call `undo_project_edit` with the path and current `expected_revision`. Verify the restored project. Published media stays unchanged.

1. For a link lookup, call `inspect_share` on the saved project. Return the existing link or report that none exists. Stop there.
2. Before an explicitly requested publication, run the same check. Verify the owner, access, project ID, and that `project_revision` matches the reviewed revision. Stop on a mismatch. Anyone with the link can view it.
3. Use `share_capture` for a new link. Supply `project_path`, `expected_owner_handle`, and `expected_revision`. For an approved replacement call `update_shared_capture` on the same project with those fields plus the exact `share_url` and published revision as `expected_share_revision`. Verify the returned URL and revision. If the result is uncertain, inspect again before retrying.
