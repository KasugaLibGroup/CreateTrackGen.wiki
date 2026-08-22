# `src/ui/import.ts` — 零件获取

从磁盘导入 `.bbmodel` 或从当前项目提取零件。

## 类型

```ts
// 导入文件结果的轻量结构（与 Filesystem.FileResult 兼容）
export interface ImportedFile {
	name: string;
	content: string | ArrayBuffer;
}
```

## 文件导入

```ts
// 从磁盘打开文件选择对话框导入 .bbmodel；用户取消则 resolve null
export function pickBbModels(): Promise<ImportedFile[] | null>;

// 解析单个 .bbmodel 文件内容为零件。对称点由 meta.model_format 决定
// （java_block/java_item → (8,8)，其他 → (0,0)）。失败时抛错（由调用方捕获提示）。
export function parseImportedBbModel(file: ImportedFile): PartModel;
```

## 传送门纹理导入

```ts
// 导入 portal_track.png（可选，铺轨道/枕木）；SourceTexture key 'track'；取消/读不到返回 null
export function pickPortalTrackTexture(): Promise<SourceTexture | null>;

// 导入 portal_track_mip.png（可选，贴覆层块）；SourceTexture key 'mip'
export function pickPortalMipTexture(): Promise<SourceTexture | null>;
```

## 标签页提取

```ts
// 从某个标签页（项目）选中的元素提取零件，对称点由该项目格式决定。project 缺省为当前项目。同时收集
// 这些元素面（cube + mesh）引用的纹理（按 UUID 去重）作为源纹理与分辨率。
export function extractSelectedPart(project?: ModelProject): PartModel;

// 从当前打开的标签页中选一个；取消 / 无标签页时返回 null
export function pickTabProject(): Promise<ModelProject | null>;
```

---

← [返回中文接口文档](API-Reference-zh)
