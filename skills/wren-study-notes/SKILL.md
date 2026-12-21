---
name: wren-study-notes
description: Create structured study notes in the user's Wren notebook with the Wren MCP tools. Use when the user asks for study notes, revision pages, a summary of a topic, or worked solutions written into Wren.
---

# Wren study notes

The Wren MCP server writes into the user's own Wren notebook as ink. Use it when the user wants study material saved in Wren, not just shown in chat.

## Workflow

1. Make sure the Wren tools are connected. If they are not available, tell the user to connect the Wren server from this plugin's Connectors tab and sign in with their Wren account.
2. Before composing any figure, call `get_drawing_guide` once to get the exact fields for the figure kinds you plan to use.
3. Pick the figure kind that fits the material:
   - `study_page` for structured study content: headings, key ideas, examples.
   - `worked_solution` for step-by-step problem solving.
   - `annotation` for plain text, with the exact words in `content.text`.
4. Call `create_handwritten_note` with a clear `title` and the `figure`. A prompt alone is not accepted, always send a figure.
5. For longer material, add pages with `add_page` using the returned `noteId`, in batches of at most 8 study_page sections per call.
6. Verify the result with `get_note` and give the user the returned `noteUrl` so they can open the note in Wren.

## Rules

- Write the content the user asked for; do not pad notes with material they did not request.
- One topic per note unless the user asks to combine topics.
- If a write call fails or times out, check `list_notes` before retrying, the note may already have been created.
