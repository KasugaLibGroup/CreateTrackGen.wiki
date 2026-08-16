# Tool Guides

The plugin registers five tools under Blockbench's `Tools` menu. Each page explains what the tool does,
plus the purpose and usage of every button and input field.

## Tools

| Tool | Entry | Purpose |
| --- | --- | --- |
| [Generate Example Rail](tool-example-rail) | `Tools → Generate Example Rail` | Drop an example rail box into the current workspace (sized after test_rail.bbmodel) |
| [Generate Example Tie](tool-example-tie) | `Tools → Generate Example Tie` | Drop an example tie box into the current workspace (sized after test_tie.bbmodel) |
| [Generate Create Tracks](tool-generate) | `Tools → Generate Create Tracks` | Single-page config of three parts + gauge/height/offset, generates all 9 track shapes into a new workspace |
| [Track Gauge Converter](tool-gauge) | `Tools → Track Gauge Converter` | Linked inch / mm / px conversion plus the Create curve scale constant |
| [Export Track Models](tool-export) | `Tools → Export Track Models` | Export the current workspace's track group in 4 modes + blockstates + textures (free-model workspace: OBJ only) |

## General notes

- Each tool is one `Tools` menu entry, cleaned up automatically on plugin unload.
- Generation-style tools (Generate Create Tracks, Generate Example Rail/Tie) create or modify workspace
  content and can be undone; the converter and export change nothing in the workspace (export only
  writes files to disk).
- Generation and export have prerequisites on the **current workspace** (see each page).

---

← [Home](Home) · [中文工具指南](tool-guides-zh)
