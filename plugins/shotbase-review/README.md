# Shotbase Review

Find a recording you shared, see what changed between versions and leave feedback at the right moment. Open the Shotbase connector in Claude and sign in with your Shotbase account. You can use these skills without installing the Shotbase Mac app.

## Try it in Claude

- “Summarize my latest onboarding demo. Link each decision to the point where we discussed it.”
- “Find where I mention exporting a video and take me straight there.”
- “Draft a comment at 0:18 asking the presenter to slow down.”

## What Claude can access

Claude can search your published captures by title, open a share link you provide and check which versions viewers can see. It uses available transcripts to summarize speech and link to specific moments. Reviewing a recording requires access to the share. A recording without a transcript can still show its title and available versions.

When you ask for feedback on a recording, Claude can prepare a private draft. Review the text and timestamp in Shotbase within 15 minutes. The comment stays unpublished until you confirm it in Shotbase.

## How it works

The plugin contains three Markdown skills and a connection to Shotbase at `https://app.shotbase.com/api/mcp`. Depending on your request, Claude sends Shotbase a title query, share link, transcript search or time range, or the timestamp and text of a draft. Shotbase returns matching captures, version details, transcript excerpts or a private draft link to Claude. The plugin runs no local commands and has no access to your screen or local capture library.

[Setup and help](https://shotbase.com/agents/claude) · [Privacy](https://shotbase.com/privacy) · [Shotbase terms](https://shotbase.com/terms)
