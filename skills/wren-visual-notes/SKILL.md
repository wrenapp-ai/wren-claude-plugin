---
name: wren-visual-notes
description: Create graphs, formulas and diagrams in the user's Wren notebook with the Wren MCP tools. Use when the user asks for a graph, chart, formula, flowchart, mind map, timeline or labelled diagram drawn into Wren.
---

# Wren visual notes

The Wren MCP server draws figures as ink in the user's own Wren notebook. Use it when the user wants a visual, something drawn, plotted or diagrammed, saved in Wren rather than only described in chat.

## Workflow

1. Make sure the Wren tools are connected. If they are not available, tell the user to connect the Wren server from this plugin's Connectors tab and sign in with their Wren account.
2. Before composing a figure, call `get_drawing_guide` once to get the exact fields for the kind you plan to use.
3. Pick the figure kind that matches the request:
   - `graph_2d` for a function graph, pass the function as the content prompt, e.g. `y = x^2 - 4`.
   - `formula` for a typeset formula or equation.
   - `labelled_diagram` for a diagram with named parts.
   - `flowchart` for a process or decision flow.
   - `mindmap` or `concept_map` for ideas around a central topic.
   - `bar_chart` for comparing quantities, `number_line` for values on a line, `timeline` for events in order.
   - `table` for rows and columns, `checklist` for a to-do style list.
4. Call `create_handwritten_note` with a clear `title` and the `figure`, or `add_page` to add the figure to an existing note by `noteId`.
5. Verify with `get_note` and give the user the returned `noteUrl`.

## Rules

- One figure per page unless the user asks for several on one page.
- Use `annotation` figures for plain text labels or captions, with the exact words in `content.text`.
- If a write call fails or times out, check `list_notes` before retrying, the page may already have been added.
