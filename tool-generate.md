# Tool: Generate Create Tracks

> Entry: `Tools → Generate Create Tracks` (Action `create_track_gen.generate`)
> Source: `src/ui/dialog.ts`

## What it does

A single-page configuration dialog that collects the **left rail / right rail / tie** parts plus the
track gauge, track height, whole-model Y offset and a new workspace name, then automatically generates
Create's **9 track shapes** + the three curve-rendering base groups `tie` / `segment_left` /
`segment_right`, writes them into a **new standalone workspace** (model tab) and imports + applies the
three parts' textures to the matching groups.

The layout has **two columns**: the left holds the part sources and portal textures, the right the
parameter form.

## Left column: track parts

The three part sections (Left Rail / Right Rail / Tie) share the same structure: two (right: three)
buttons plus a status line.

| Element | Purpose |
| --- | --- |
| **Import File…** | Imports a `.bbmodel` from disk as this part (multiple files allowed; the first is used). Use a Create track part model (rail laid along Z, tie across X) |
| **Select a Tab…** | Extracts the **elements selected in one of the open tabs** as this part. Select all of the part's elements in the target tab first |
| **Mirror from First Model** (right rail only) | Instead of a right-rail file, **derives the right rail by mirroring the left rail** about its central YZ plane. Derived at generation time; shares the left rail's source texture (only the sampling direction flips) |
| Status line | Shows the current part: `✓ Selected: N elements · contains mesh · texture 64×64px`, or `Not selected` |

Part requirements: all three parts must share the **same texture resolution**, otherwise "OK" is
rejected with each part's size shown. If any part contains mesh groups, the new workspace is a **free
model**; otherwise a **Java block/item model**.

## Left column: portal textures

The two textures are **independently optional**, each with its own import button and status line.

| Element | Purpose |
| --- | --- |
| **Import portal_track…** | Imports `portal_track.png`, covering the **whole model** (track/ties) of the `teleport` / `teleport_x` shapes. When absent, the teleport shapes use the parts' own default textures |
| **Import portal_track_mip…** | Imports `portal_track_mip.png`, generating the two **overlay cubes** `teleport_left` / `teleport_right` for the teleport shapes (each wrapping half a tie, excluding the rails) textured with the mip. When absent, no overlays are generated |
| Status line | `portal_track: not imported (track/tie use default textures)` / `✓ portal_track: xxx.png`; same for the mip |

## Right column: parameter form

| Field | Default | Purpose |
| --- | --- | --- |
| **Track gauge (px)** | `25.6` | **Center distance** between the left and right rails (1/16 block; Create default 1600mm ≈ 25.6px). **Press Enter** to convert from this value and back-fill the mm / inch fields |
| **Track gauge (mm)** | `1600` | Enter mm and press Enter to convert to px and inch (1 block = 1 m = 1000 mm) |
| **Track gauge (in)** | `62.9921` | Enter inches and press Enter to convert to px and mm (1 inch = 25.4 mm) |
| **Track height (px)** | `2` | Height from the tie bottom / ground to the rail bottom; **ties are not lifted**, their bottoms sit on the xz plane |
| **Whole-model Y offset (px)** | `0` | Y offset of the whole model (ties + track), default 0 |
| **New workspace name** | `track` | The name of the new workspace the result goes into (also the default track id when exporting; the track parent group is named after it) |

The three gauge fields (px / mm / inch) are linked: **type a value in any of them and press Enter** —
that value becomes the basis and back-fills the other two plus the generation parameter (px is the
generation basis; mm = px×1000/16, in = mm/25.4).

## Bottom buttons

| Button | Purpose |
| --- | --- |
| **OK** | Validates and generates. Missing part / gauge ≤ 0 / height < 0 / non-numeric Y offset / empty name / mismatched texture resolutions pop an error box and **keep the dialog open** for fixing |
| **Cancel** | Abandons the generation |

## Result

After OK: a new workspace is created → textures imported → the 9 shape subgroups + 3 curve base groups
are generated (all under the track parent group, named after the workspace). Then a **Track Gauge
Result** message box shows the gauge (px/mm/inch), Y offset, Create curve scale constant, fit formula
and anchors.

The 9 generated shapes: `x_ortho / diag / diag_2 / ascending_south / teleport / cross_ortho /
cross_diag / cross_d1_xo / cross_d2_xo` (`z_ortho`, `ascending_n/e/w`, `teleport_x`, `cross_d1_zo` /
`cross_d2_zo` are not generated separately — those directions are expressed via blockstate `y`
rotations).

## Notes

- After choosing "Mirror from First Model" for the right rail, its file is cleared and the status shows
  "✓ Mirrored from the Left Rail along its central YZ plane".
- Rail parts should be clearly narrower than the gauge (Create's official segment is ~2.4px wide),
  otherwise the two rails overlap.
- A free-model workspace generated from mesh-containing parts **can only be exported as OBJ** (see
  [Export Track Models](tool-export)).

---

← [Home](Home) · [中文版](tool-generate-zh)
