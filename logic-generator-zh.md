# `src/logic/generator.ts` — 轨道形状组装

核心纯逻辑：输入 `TrackConfig`（三零件 + 轨距 + 高度），输出全部 `TrackShape` 的 `CubeSpec` 集合。
纯函数，可在 Node 中单测。

组装规则：

- 直轨默认沿 Z 铺设在 xz 平面，左右钢轨中心在 x = ±轨距/2，整体抬升高度。
- 轨道默认一个完整方块（16px）的长度，钢轨零件不足时沿 Z 平铺补足（Create 的钢轨段是 8px 半块段，
  一个方块需要两块）。
- 其余形状由直轨经 rotation 派生（参考 Kuayue 的 diag_template/ascending_template，用
  `Cube.rotation` + origin 表达，而非重算坐标）。

## 配置

```ts
export interface GeneratorOptions {
	length?: number;       // 轨道沿铺设方向的总长度（px），缺省 16（一个完整方块）
	tieInterval?: number;  // 枕木间距（px）
}

export type TrackAxis = 'x' | 'z';  // 轨道铺设方向
```

## 基础铺设

```ts
// 左轨中心 x=-g/2、右轨 x=+g/2，抬升 heightPx，以零件归一化后的横向中心（xMid）对齐。先烘焙零件的
// 轴对齐旋转（如 [0,-90,0]），使钢轨成为沿 Z 的普通盒子。
export function placeRails(cfg: TrackConfig, opts: GeneratorOptions = {}): CubeSpec[];

// 确保枕木长轴跨 X（与沿 Z 的钢轨垂直）；带自身旋转的零件信任其朝向。供 placeTies 与 buildBaseParts 共用。
export function orientTiePerpendicular(tie: PartModel): CubeSpec[];

// 沿 Z 从起点到终点按 tieInterval 循环铺枕木，横向居中；枕木不抬升（heightPx 是「钢轨距底面高度」，只作用于钢轨）
export function placeTies(cfg: TrackConfig, opts: GeneratorOptions = {}): CubeSpec[];

export function centerOf(cubes: CubeSpec[]): Vec3;  // 包围盒中心
```

## 各形状

```ts
// x_ortho / z_ortho 直轨（axis 缺省 'z'）
export function straightZ(cfg: TrackConfig, opts: GeneratorOptions = {}): CubeSpec[];
export function straightX(cfg: TrackConfig, opts: GeneratorOptions = {}): CubeSpec[];
export function straight(cfg: TrackConfig, axis: TrackAxis = 'z', opts: GeneratorOptions = {}): ShapeSpec;

// 45° 斜轨：Z 直轨绕整组中心绕 Y 旋转 ±45°。diag = +45°（PD），diag_2 = -45°（ND）。斜轨覆盖方块对角，
// 需要 3 段钢轨 / 3 根枕木（24px），而非直轨的 2 段 / 2 根（16px）。
export function diagonal(cfg: TrackConfig, mirror: boolean, opts: GeneratorOptions = {}): ShapeSpec;

// 上升轨道：Z 直轨绕 X 轴旋转 -45°，枢轴在轨道中心（xz 平面即 Java 模型的方块中心 (8,8)），而非前缘
// (8,0)。yaw 决定朝向（south=0 / north=180 / east=270 / west=90）。绕中心倾斜后下端沉入 xz 平面以下，
// 这里抬升到「整体 Y 偏移生效之后」最低点恰好落在平面上：偏移 ≥0 抬到 0；偏移 <0 多抬 -wholeY 顶回平面。
// lift 同时平移 from/to 与 origin，倾斜形状不变。
export function ascending(
	cfg: TrackConfig,
	dir: 'south' | 'north' | 'east' | 'west',
	opts: GeneratorOptions = {}
): ShapeSpec;

// 传送门轨道：portal_track 重映射轨道/枕木面（保留 UV）；portal_track_mip 生成两个覆层块
// teleport_left / teleport_right 包住枕木左/右半边（不含钢轨），尺寸 = 枕木包围盒 + 包覆余量。
// 两者都缺省时退化为纯直轨。
export function teleport(cfg: TrackConfig, axis: TrackAxis = 'z', opts: GeneratorOptions = {}): ShapeSpec;

// 十字交叉：kind 'ortho'（Z + X 直轨）、'diag'（PD + ND 斜轨）、'pd_zo'（PD 斜轨 + Z 直轨）、
// 'nd_zo'（ND 斜轨 + Z 直轨）。命名与参考 Kuayue 一致——d1 = 正对角、d2 = 负对角；zo 为基础「对角 +
// Z 直轨」不旋转，xo 为另一基础绕交叉中心顺时针转 90°（旋转使对角符号翻转：cross_d1_xo = 正对角 + X
// 来自 nd_zo、cross_d2_xo = 负对角 + X 来自 pd_zo；由 crossXo / rotateCross90 生成，-90° Y 旋转叠加到
// 每个 cube 现有旋转上，对角得以保留）。
export function cross(
	cfg: TrackConfig,
	kind: 'ortho' | 'diag' | 'pd_zo' | 'nd_zo',
	opts: GeneratorOptions = {}
): ShapeSpec;
```

## 形状表与总入口

```ts
export interface ShapeDef {
	id: string;
	name: string;
	build: (cfg: TrackConfig, opts?: GeneratorOptions) => ShapeSpec;
}
```

`allShapes` 生成全部 11 种轨道形状——只生成 blockstates 需要引用的模型，其余由旋转表达：不生成
`z_ortho`（shape=zo = `x_ortho` 旋转 90°）、`ascending_north/east/west`（blockstates 的 y 旋转）、
`teleport_x`（teleport 的 4 方向经 y 旋转），四个交叉模型全部生成。每种形状同时带 `cubes` 与（零件
含 mesh 组时的）`meshes`——mesh 几何与 cube 一样摆放/旋转（`rotateMesh`），纯 mesh 零件因此出现在
所有方向形状里。弯道基础分组 `tie` / `segment_left` / `segment_right` 由 buildBaseParts 单独创建。
整体 Y 偏移在此统一施加（连旋转枢轴一起平移，cube 与 mesh 一起抬升）。

```ts
export function allShapes(cfg: TrackConfig, opts: GeneratorOptions = {}): ShapeSpec[];
```

---

← [返回中文接口文档](API-Reference-zh)
