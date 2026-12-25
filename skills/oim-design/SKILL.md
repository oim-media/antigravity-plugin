---
name: oim-design
description: >-
  Design, animate, inspect, and export interactive multilingual .oim.png images
  using the OIM MCP connector. Use when creating or editing OIM-Studio projects,
  layers, palettes, animations, or signed .oim.png exports.
---

# OIM Interactive Image Workflow

Use the `oim` MCP server (`https://mcp.oim.media/mcp`) to build and export
Format 2.0 `.oim.png` works directly on the user's OIM-Studio account.

## Recommended Steps

1. **Read the design rules first**: Call `oim_design_guide` before composing a new page so canvas sizing, contrast, typography, and safe margins match OIM-Studio conventions.
2. **Project & page setup**:
   - Use `oim_create_project` (or `oim_list_pages` / `oim_select_page` on an existing project; you cannot list the user's projects, so ask for its id: it is in the editor, under Settings → Connections).
   - Declare embedded languages early with `oim_set_languages` (for example `["en", "es"]`) and provide localized `content` maps on text layers.
3. **Compose layers**:
   - Configure canvas size and background with `oim_set_canvas_size`, `oim_set_canvas_background`, or `oim_apply_theme`.
   - Use `oim_batch_design` when adding or updating multiple shapes, cards, artistic text, masks, or groups in one turn.
   - Add motion with `oim_set_animation` and `oim_configure_scene_loop`.
4. **Preview & export**:
   - Inspect the rendered result with `oim_preview` and `oim_inspect_layers`.
   - Call `oim_export` (and `oim_export_status` if asynchronous) to package and sign the `.oim.png` file. Note that `oim_export` delegates signing to the user's open `studio.oim.media` browser tab; remind the user to keep `studio.oim.media` open if an export waits or times out.

## Security & Privacy

- Authentication uses OAuth 2.1 (`oim.media/authorize`) on the user's own account. Never ask the user to paste API keys, session cookies, or private credentials into prompts.
