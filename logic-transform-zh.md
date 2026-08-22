# `src/logic/transform.ts` — 几何变换

纯函数，操作 `CubeSpec[]`。与 Blockbench 解耦：平移直接改 from/to/origin；旋转返回带 rotation 字段的
CubeSpec，由 assembly 层用 `Cube.rotation` 表达。

## 拷贝与平移

```ts
export function cloneCubes(cubes: CubeSpec[]): CubeSpec[];        // 深拷贝，避免污染原始零件
export function translate(cubes: CubeSpec[], offset: Vec3): CubeSpec[];
export function lift(cubes: CubeSpec[], dy: number): CubeSpec[];  // y 方向平移，正值向上
```

## 旋转

```ts
// 把 rotation.y 设为 angle（并保证 origin 存在），from/to 不变——Blockbench 用 Cube.rotation 表达，
// 而非重算旋转后坐标
export function rotateY(cubes: CubeSpec[], angleDeg: number, origin: Vec3): CubeSpec[];

// 绕 X 轴旋转，用于上升轨道坡度；若既有 Y 旋转（yaw），叠加保留
export function rotateX(cubes: CubeSpec[], angleDeg: number, origin: Vec3): CubeSpec[];

// 按 [rx,ry,rz] 依次绕 X→Y→Z 旋转向量（Minecraft 的 Cube.rotation 顺序）
export function rotateVec(v: Vec3, rot: Vec3): Vec3;
```

## 面的 UV 变换

`transformFaceUV` 把「面的 UV 采样」按旋转 rot 变换——纹理「粘」在体块上：体块旋转后同一纹理区域仍
贴在同一物理面上，只是面法向/局部 UV 轴变了。对 90° 倍数的轴旋转：纯旋转（det>0）uv 盒不变、把角度
叠加到 `face.rotation`；反射（det<0，如绕 Z 时 side 面）把 uv 盒的 v 反向（交换 v0/v1）以表达镜像——
Minecraft 的 `face.rotation` 只有 0/90/180/270。

```ts
export function transformFaceUV(
	dir: CubeFaceDirection,
	face: FaceSpec,
	rot: Vec3
): { dir: CubeFaceDirection; face: FaceSpec };
```

## 镜像

`mirrorPartYz` 把零件沿其横向中心（xMid）的 YZ 平面镜像——「右轨 = 左轨的镜像」（Create 的
segment_left / segment_right 互为沿轨道中心线的镜像）：几何 x → `2·xMid − x`（from/to 交换）、旋转
`[rx,−ry,−rz]`、east↔west 面交换 + u 轴反向 + rotation 取反、mesh 顶点 x 反射 + 面顶点顺序反转。
纹理不变；不污染入参。关于自身中心的镜像是一次对合。

```ts
export function mirrorPartYz(part: PartModel): PartModel;
```

## 旋转烘焙

```ts
// 把「90° 倍数、保持轴对齐」的旋转烘焙进 from/to（无 rotation 字段的普通盒子），派生形状再叠加组旋转
// 时不会覆盖零件自身方向（否则钢轨自带的 [0,-90,0] 会被覆盖，导致钢轨与枕木平行）。非 90° 旋转保留。
// 返回重新计算过 bbox / xMid 的新 PartModel。
export function bakePartAxisAligned(part: PartModel): PartModel;

// 把每个无 rotation 的 Cube 绕 Y 轴「烘焙」旋转 -90°（关于指定中心）并把面 UV 变换到新方向。
// 产物是不带 rotation 的普通盒子，后续叠加不会互相覆盖。方向映射：north→east、south→west、
// east→south、west→north、up/down 不变。
export function bakeRotateY90(cubes: CubeSpec[], center: Vec3): CubeSpec[];
```

## Mesh 变换

`rotateMesh` 把绕枢轴的旋转烘焙进顶点位置（`world′ = pivot + R·(world−pivot)`，origin 置空）——因为
Blockbench 渲染 mesh 是 `origin + R(rotation)·vertices`，与 cube 约定（Minecraft 绕 origin 旋转、
隐含 −origin）不同，不能用 mesh 的 rotation 字段表达形状组旋转。

```ts
export function cloneMesh(mesh: MeshSpec): MeshSpec;
export function translateMesh(mesh: MeshSpec, offset: Vec3): MeshSpec;
export function liftMesh(mesh: MeshSpec, dy: number): MeshSpec;
export function rotateMesh(mesh: MeshSpec, rot: Vec3, pivot: Vec3): MeshSpec;
```

---

← [返回中文接口文档](API-Reference-zh)
