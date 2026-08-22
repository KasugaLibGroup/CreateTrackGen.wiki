# `src/ui/import.ts` — Part acquisition

Imports `.bbmodel` files from disk or extracts parts from the current project.

## Types

```ts
// lightweight imported-file result (compatible with Filesystem.FileResult)
export interface ImportedFile {
	name: string;
	content: string | ArrayBuffer;
}
```

## File import

```ts
// opens the disk file picker for .bbmodel files; null when cancelled
export function pickBbModels(): Promise<ImportedFile[] | null>;

// parses one .bbmodel file into a part. Symmetry point from meta.model_format
// (java_block/java_item → (8,8), others → (0,0)). Throws on failure.
export function parseImportedBbModel(file: ImportedFile): PartModel;
```

## Portal texture import

```ts
// imports portal_track.png (optional; covers the track/ties); SourceTexture key 'track'; null when cancelled
export function pickPortalTrackTexture(): Promise<SourceTexture | null>;

// imports portal_track_mip.png (optional; textures the overlay cubes); SourceTexture key 'mip'
export function pickPortalMipTexture(): Promise<SourceTexture | null>;
```

## Tab extraction

```ts
// extracts a part from the elements selected in a tab (project), symmetry point from that project's
// format. `project` defaults to the current project. Also collects the faces' referenced textures
// (cube + mesh, deduplicated by UUID) as the part's source textures and resolution.
export function extractSelectedPart(project?: ModelProject): PartModel;

// lets the user pick one of the currently open tabs (projects); null when cancelled / no tabs open
export function pickTabProject(): Promise<ModelProject | null>;
```

---

← [Back to English API Reference](API-Reference)
