# Tool: Generate Example Tie

> Entry: `Tools → Generate Example Tie` (Action `create_track_gen.example_tie`)
> Source: `src/logic/parts.ts` (`examplePartBox`) + `src/build/workspace.ts` (`createExampleCube`)

## What it does

Places an example tie box (cube) into the **currently open workspace**, sized after
`test/sample_parts/test_tie.bbmodel`, as a **size reference** or as a **generation part**.

**There is no dialog** — clicking the tool creates the cube immediately; it can be undone via the
undo history.

## The generated cube

| Property | Value |
| --- | --- |
| Name | `example_tie` |
| Shape | A single box (no face textures) |
| Size | **32 (wide) × 4 (tall) × 3.5 (deep)** px, long axis across X (perpendicular to the track direction, matching Create's ties) |
| Position | Bottom face at y=0; horizontally centered on the current format's symmetry point — **Java block/item (8,8)**, **free model (0,0)** |

## Uses

- **Size reference**: eyeball the actual width / thickness of a Create tie (track bed).
- **Generation part**: extract it as the left/right rail or tie in "Generate Create Tracks" via
  "Select a Tab…" (when the example box has no texture, extraction applies the current workspace's
  texture size automatically, so generation works).

## Notes

- No texture: the box renders in the default solid color; assign one via the face properties if needed.
- If the current workspace is a free model, this box is a **cube** (not a mesh), so it doesn't trigger
  the free-model OBJ export restriction.

---

← [Home](Home) · [中文版](tool-example-tie-zh)
