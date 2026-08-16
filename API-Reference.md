<p align="center">
  <img src="plugin_title.png" alt="Create Track Generator" width="360"/>
</p>

<h1 align="center">create_track_gen API Reference</h1>

<p align="center">
  <em>Source API reference (types / constants / functions), organized by module, in Chinese &amp; English.</em>
</p>

<p align="center">
  <a href="https://github.com/KasugaLibGroup/CreateTrackGen"><img src="https://img.shields.io/badge/GitHub-Repo-blue" alt="GitHub"/></a>
  <a href="API-Reference-zh"><img src="https://img.shields.io/badge/API-中文-green" alt="中文 API"/></a>
</p>

---

# create_track_gen API Reference (English)

A Blockbench plugin that generates Create Mod track model sets from three part models
(**left rail / right rail / tie**) plus track gauge, height, and whole-model Y offset,
producing the 9 track shapes and exporting them in 4 modes.

This document covers only the **exported API** of the source (types, constants, functions).
For usage instructions (each `Tools` menu entry, its buttons &amp; fields) see the [Tool Guides](tool-guides)
or the [GitHub repository](https://github.com/KasugaLibGroup/CreateTrackGen).

> **Note on this English reference:** entries whose behavior is fully inferable from the
> symbol name alone are omitted for brevity (e.g. unit-conversion helpers). The complete
> per-symbol reference is available in the [Chinese version](API-Reference-zh).

## Layered structure

| Layer | Directory | Purpose |
| --- | --- | --- |
| Pure logic | `src/logic/` | Zero-Blockbench pure functions & types, Node-testable |
| Assembly | `src/build/` | Turns logic output into real Blockbench Cube / Group / files |
| UI | `src/ui/` | Dialogs and part importing (depends on Blockbench globals) |
| Infra | `src/plugin_api.ts`, `src/i18n.ts`, `src/index.ts` | Plugin registration, i18n, entry |

## Table of Contents

### Pure logic layer `src/logic/`

- [types.ts — Pure type definitions](logic-types)
- [gauge.ts — Gauge conversion](logic-gauge)
- [parts.ts — Part parsing & normalization](logic-parts)
- [transform.ts — Geometric transforms](logic-transform)
- [generator.ts — Track shape assembly](logic-generator)
- [export.ts — Export conventions & serialization](logic-export)

### Assembly layer `src/build/`

- [assembly.ts — CubeSpec → Cube/Group](build-assembly)
- [workspace.ts — Workspace creation & texture import](build-workspace)
- [export.ts — Track model export](build-export)

### UI layer `src/ui/`

- [import.ts — Part acquisition](ui-import)
- [dialog.ts — Generate configuration dialog](ui-dialog)
- [gauge.ts — Gauge converter dialog](ui-gauge)

### Infrastructure

- [plugin_api.ts — Type-safe plugin registration](plugin-api)
- [i18n.ts — Internationalization](i18n)

## Data flow

```
Parts (.bbmodel / selected tab elements)
      │  ui/import.ts
      ▼
PartModel ──(normalized)──► src/logic/parts.ts
      │
      │  src/logic/transform.ts (translate/rotate/mirror/bake)
      │  src/logic/generator.ts (9 shape assembly)
      ▼
ShapeSpec[] / TrackConfig
      │  src/logic/export.ts (name mapping + blockstates + serialization)
      │  src/build/export.ts (write to disk)
      ▼
Minecraft model JSON / OBJ / Bedrock geometry + blockstates + texture PNGs
```
