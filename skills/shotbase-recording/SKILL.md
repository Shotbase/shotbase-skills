---
name: shotbase-recording
description: Record, find, edit, review, export, or explicitly share a macOS recording through the local Shotbase MCP. Use for walkthroughs, desktop demos, narrated clips, and versions of a Shotbase recording.
---

# Shotbase Recording

Reuse the current MCP connection and keep the user’s editor open. If the matching Mac app is closed and a tool needs it, open it once. Do not start a new process per tool call. Check which tools the client exposes. Base, project edits, exports and sharing require the running Mac app.

## Record or find a take

- To find a saved recording by name, call `list_captures` with `kind: "screen_recording"` and the user's search term when available. Resolve ambiguous matches before editing or sharing.
- Discover the requested window or display. Start the window, area or display with `start_recording`. Use saved defaults unless the user requests overrides. The default stop limit is 120 seconds and the maximum is 600. A stationary take needs no interaction. For a demo, agree on who performs the actions. The recorder itself cannot operate the target.
- If the host can act on the target, report actual successful clicks with `record_cursor_clicks`. Use timestamps from the Mac's clock and coordinates normalized to the recording's top left. The host supplies the interaction. Shotbase records the pixels and synthesizes the editable cursor.
- Use `stop_recording` on the same connection. Pair the window-specific start and stop tools if using those instead. Keep the editable project path. Stop previews and `review_recording` show original media. Use `review_project` for the styled result and cursor.

## Keep projects editable in Base

- `list_captures` also finds projects outside Base. Check `in_base` before claiming library membership. Keep the saved `.shotbase` path and inspect its revision.
- For a separate version, call `duplicate_project` before editing. Supply `project_path`, `expected_revision`, a fresh UUID as `request_id` and an optional `title`. Reuse the same arguments on a retry. The copy is already in Base. Edit only the returned path.
- For “add it to Base”, use `save_to_base` on the edited project with its current revision and optional title. Saving an existing Base project returns it unchanged. Continue from the returned path. Verify `in_base`, reopen with `inspect_project` and compare the frame, duration, clips and zooms with the intended edit.
- Reserve `import_recording` for starting from an existing video file. Reimporting an export flattens the timeline. Never rebuild a project from a preview or write into Base by hand. If the required tool is missing, keep the editable project and explain which step needs a newer Shotbase build.

## Edit and verify

- When the user means the current project, call `inspect_project` without `project_path` if the tool allows it. For a named project, pass its exact path. Clarify ambiguous targets. If the editor is busy, wait for the user’s current action to finish and inspect again.
- Send one ordered `edit_project` batch using the returned path and revision as `project_path` and `expected_revision`. Generate a UUID for `request_id`. Reuse it only for an identical retry. On conflict, inspect again and reassess the edit.
- When `editor_open` is true, use `review_project` on the live revision. Tell the user that ⌘Z undoes the batch and Done saves it. Leave saving to them. Before source transforms (`transform_capture`), copying, export or sharing, wait for Done and inspect the saved path again. If an older build rejects an open editor, leave the window open and explain the limitation.
- If inspection lacks `editor_open`, check the installed version. On 1.13.0 an effects edit can bring back excluded footage. Leave trimmed, split or retimed projects untouched on that build and explain why.
- Preserve the cuts, speeds, zooms and appearance unless asked to change them. For auto zooms use `generate_click_zooms` without `reset`. Confirm that new zooms were actually added. If no clicks remain or existing zooms already cover them, explain why and offer a manual adjustment.
- For a whole-video tilt use `set_editor_settings` with just the requested axes (`rotation_x`, `rotation_y` or `rotation_z`). Keep timed tilts on the requested effect.
- For `transcribe_project` and `import_background_audio`, wait until the user has saved and closed the project. On a supported Mac, use `transcribe_project` when the saved project has a microphone track. The MCP recorder can capture system audio. It has no microphone or camera selector. Imported audio alone does not establish a microphone track. Check the available tracks before promising speech or camera edits.
- Inspect with `include_transcript` to cut or correct by block ID. Use milliseconds on the edited timeline for cuts and previews, and the original source clock for transcript material. Earlier cuts change later edit times. Clip speed supports 0.05–24× and volume ranges from 0 to 1.
- Inspect the result. For effects-only edits, compare source ranges, speeds, duration and existing effects with the original inspection. Use `review_project` to check the changed frames and both sides of important cuts. Stop before delivery if excluded footage reappears. For exports use the requested preset or exact dimensions and keep the editable project.

## Deliver

For a final MP4, call `export_project` with the reviewed revision and the requested target pixels. Omit `preview_ms`. Check the returned file dimensions and use `review_recording` on that MP4 to verify the decoded dimensions and duration. Return the MP4 and the editable project path separately.

Review frames and short previews are only for inspection. If export fails, report Shotbase’s error and recovery step, keep the project and complete any requested Base save independently. Never stitch frames, upscale a preview, use another renderer or import a substitute. Retry the requested export once access is restored.

Closed projects save automatically. To undo the most recent saved MCP edit once, call `undo_project_edit` with the path and current saved revision. Verify the restored project. Published media stays unchanged.

1. For a link lookup, call `inspect_share` on the saved project. Return the existing link or report that none exists. Stop there.
2. Before an explicitly requested publication, run the same check. Verify the owner, access, project ID, and that `project_revision` matches the reviewed revision. Stop on a mismatch. Anyone with the link can view it.
3. Use `share_capture` for a new link. Supply `project_path`, `expected_owner_handle`, and `expected_revision`. For an approved replacement call `update_shared_capture` on the same project with those fields plus the exact `share_url` and published revision as `expected_share_revision`. Verify the returned URL and revision. If the result is uncertain, inspect again before retrying.
