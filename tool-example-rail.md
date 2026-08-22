# Tool: Generate Example Rail

> Entry: `Tools → Generate Example Rail` (Action `create_track_gen.example_rail`)
> Source: `src/logic/parts.ts` (`examplePartBox`) + `src/build/workspace.ts` (`createExampleCube`)

## What it does

Places an example rail box (cube) into the **currently open workspace**, sized after
`test/sample_parts/test_rail.bbmodel`, as a **size reference** or **generation part**. **There is no
dialog** — clicking the tool creates the cube immediately; it can be undone.

## The generated cube

| Property | Value |
| --- | --- |
| Name | `example_rail` |
| Shape | A single box (no face textures) |
| Size | **2.4 (wide) × 2.8 (tall) × 8 (long)** px, long axis along Z (Create's 8px half-block rail segment) |
| Position | Bottom face at y=0; horizontally centered on the format's symmetry point — **Java block/item (8,8)**, **free model (0,0)** |

## Uses

- **Size reference**: eyeball a Create rail segment's proportions before importing a real model.
- **Generation part**: extract it via "Select a Tab…" in "Generate Create Tracks" (a texture-less box
  picks up the workspace's texture size automatically).

## Notes

- No texture: the box renders in the default solid color.
- In a free-model workspace this box is a **cube** (not a mesh), so it doesn't trigger the OBJ-only
  export restriction.

---

← [Home](Home) · [中文版](tool-example-rail-zh)
