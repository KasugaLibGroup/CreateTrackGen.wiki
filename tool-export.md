# Tool: Export Track Models

> Entry: `Tools → Export Track Models` (Action `create_track_gen.export`)
> Source: `src/build/export.ts`

## What it does

Exports the groups under the **current workspace's** track parent group (named after the workspace,
created by "Generate Create Tracks") in the selected export mode to a user-chosen folder, along with the
matching **blockstates** and **texture PNGs**.

The layout has **two columns**: the left holds the export config (mode / namespace / track id / root /
model resource path), the right one texture resource path per texture.

## Left column: export config

| Element | Purpose |
| --- | --- |
| **Export Mode** (dropdown) | Choose one of four modes: `1.21.11+ New Java` (`format_version: "1.21.11"`, multi-axis rotation `{x,y,z}`), `1.21.11- Classic Java` (no `format_version`, single-axis `{angle,axis}` only), `Bedrock Block Model` (one `minecraft:geometry` + `blocks.json` per shape), `Export Everything as OBJ` (all cubes/meshes baked into one merged mesh, Forge-readable). **Shapes that can't be exported fall back to OBJ** (classic: multi-axis rotation / mesh groups; Bedrock: multiple textures / mesh groups). **When the current workspace is a free/generic model this dropdown is disabled and locked to "Export Everything as OBJ"** — the free model's origin-centered geometry can't be expressed with the Java / Bedrock block formats |
| **Namespace** | The resource pack namespace (model / blockstates path prefix), e.g. `kuayue`, `create`, `mymod`. Lowercase letters / digits / underscores only |
| **Track ID** | The model folder name and blockstates file name (e.g. `standard` / `track` / `meter`); defaults to the current workspace name |
| **Export Root Directory** (text box + **Browse…**) | The folder containing `assets/{namespace}` — all files are exported here, organized into `models/` `textures/` `blockstates/`. "Browse…" opens a folder picker; the first access requests "folder access" permission |
| **Model Resource Path** (text box + **Reset**) | The resource path used to reference models from blockstates (`{namespace}:path/file`); defaults to `block/track/{track id}`. Models are written to `root/models/{path}/`. "Reset" restores the default |

## Right column: texture resource paths

One row per texture: the texture file name (e.g. `rail.png`) + a resource path text box + a **Reset**
button.

| Element | Purpose |
| --- | --- |
| Texture resource path | The resource path used to reference that texture from models (`{namespace}:path/file`); defaults to `block/track/{track id}`. Textures are written to `root/textures/{path}/`. Each texture can be set independently |

> **Note**: these "resource paths" are the paths **written inside the model / blockstate files** (e.g.
> `kuayue:block/track/standard/…`), not the export directory. The on-disk location is decided by the
> export root (`models/{path}/`, `textures/{path}/`, `blockstates/`). Resource paths may only contain
> lowercase letters, digits and `/ _ . -`, and must not start/end with a slash or contain `..`.

## Bottom buttons

| Button | Purpose |
| --- | --- |
| **Export** | Validates and exports. An empty or invalid namespace / track id / resource path pops an error box and keeps the dialog open |
| **Cancel** | Abandons the export |

## Output structure

- Java / OBJ modes: `models/{model resource path}/{shape}.json` (or `.obj` / `.mtl` / `forge:obj` reference JSON) + `blockstates/{trackId}_track.json` + `textures/` PNGs.
- Bedrock mode: `minecraft:geometry` JSON under `models/blocks/{trackId}/` + root `blocks.json` + `textures/blocks/{trackId}/`; multi-texture / mesh-containing shapes fall back to OBJ.
- After the export, a **widened summary dialog** (640px) shows the mode, number of files written, resource paths, eligibility conditions, and each warning/notice in its own box.

## Prerequisites

- The current workspace must have a track parent group (named after the workspace). If "Track Group Not
  Found" appears, run "Tools → Generate Create Tracks" first and export again.

---

← [Home](Home) · [中文版](tool-export-zh)
