# Tool: Generate Example Rail

> Entry: `Tools → Generate Example Rail` (Action `create_track_gen.example_rail`)
> Source: `src/logic/parts.ts` (`examplePartBox`) + `src/build/workspace.ts` (`createExampleCube`)

## What it does

Places an example rail box (cube) into the **currently open workspace**, sized after
`test/sample_parts/test_rail.bbmodel`, as a **size reference** or as a **generation part**.

**There is no dialog** — clicking the tool creates the cube immediately; it can be undone via the
undo history.

## The generated cube

| Property | Value |
| --- | --- |
| Name | `example_rail` |
| Shape | A single box (no face textures) |
| Size | **2.4 (wide) × 2.8 (tall) × 8 (long)** px, long axis along Z (matching Create's 8px half-block rail segment) |
| Position | Bottom face at y=0; horizontally centered on the current format's symmetry point — **Java block/item (8,8)**, **free model (0,0)** |

## Uses

- **Size reference**: eyeball the actual proportions of a Create rail segment before importing a real
  rail model.
- **Generation part**: extract it as the left/right rail or tie in "Generate Create Tracks" via
  "Select a Tab…" (when the example box has no texture, extraction applies the current workspace's
  texture size automatically, so generation works).

## Notes

- No texture: the box renders in the default solid color; assign one via the face properties if needed.
- If the current workspace is a free model, this box is a **cube** (not a mesh), so it doesn't trigger
  the free-model OBJ export restriction.

---

← [Home](Home) · [中文版](tool-example-rail-zh)
