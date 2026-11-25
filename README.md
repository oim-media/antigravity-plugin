# OIM for Antigravity

Design, animate, and export signed Format 2.0 interactive `.oim.png` images directly from Antigravity using the official [OIM](https://oim.media) Model Context Protocol (MCP) server.

## What Is Included

- **Remote MCP Connector (`oim`)**: Connects to `https://mcp.oim.media/mcp` over Streamable HTTP with OAuth 2.1 authentication.
- **`oim-design` Skill**: Guides Antigravity through OIM's canvas composition, multilingual text layers, animations, previews, and signed `.oim.png` exports.

## Available MCP Tool Groups

- **Projects & Pages**: `oim_create_project`, `oim_add_page`, `oim_add_pages`, `oim_list_pages`, `oim_select_page`, `oim_rename_page`, `oim_set_languages`
- **Canvas**: `oim_set_canvas_size`, `oim_set_canvas_background`, `oim_set_canvas_texture`, `oim_apply_theme`, `oim_clear_canvas`
- **Layers**: `oim_create_shape`, `oim_create_artistic_text`, `oim_create_card`, `oim_create_mask`, `oim_update_shape`, `oim_batch_design`, `oim_auto_layout`, `oim_ungroup_layers`, `oim_convert_group_to_component`
- **Images & Motion**: `oim_upload_media`, `oim_crop_layer`, `oim_apply_filter`, `oim_set_animation`, `oim_configure_scene_loop`
- **Reading & Export**: `oim_get_canvas_summary`, `oim_inspect_layers`, `oim_search_elements`, `oim_design_guide`, `oim_preview`, `oim_export`, `oim_export_status`, `oim_export_to_blog`

## Setup & Prerequisites

1. **OIM Account**: Sign up for a free account at [oim.media/apply](https://oim.media/apply).
2. **OAuth 2.1 Sign-In**: When Antigravity connects to the `oim` MCP server for the first time, it opens the OIM consent screen in your browser (`https://oim.media/authorize`). No API keys or secrets need to be copied.
3. **Exporting Signed `.oim.png` Files**: Keep [studio.oim.media](https://studio.oim.media) open in your browser when running `oim_export` so your active editor session can package and sign the output.

## Support & Documentation

- MCP Documentation: [oim.media/docs/api/mcp](https://oim.media/docs/api/mcp)
- Support: [support@oim.media](mailto:support@oim.media)
- License: `Apache-2.0`
