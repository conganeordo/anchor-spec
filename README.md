# Anchor 格式规范

三种文件均使用 UTF-8 JSON。先按用途选格式，再用对应 Schema 检查结构。

|用途|文件|Schema|读取入口|
|---|---|---|---|
|编辑、重新求解锚点与切换片段|.anchor.json|[工程](schemas/project.schema.json)|Godot AnchorPlayer、Rust Project|
|播放已烘焙的单个片段|.motion.json|[动作](schemas/motion.schema.json)|Godot MotionPlayer、Rust Player|
|按帧矩形读取纹理页|sheet.json 与 PNG|[图集](schemas/sheet.schema.json)|Godot SheetLoader 或宿主精灵系统|

- [文件字段与坐标](FORMAT.md) · [片段切换与事件边界](PLAYBACK.md)
- [局部坐标、网格与接触](CONSTRAINTS.md) · [效果扩展](EFFECTS.md)

[共享 Rust 核心](https://github.com/conganeordo/anchor-rust)负责采样与约束。[Godot 插件](https://github.com/conganeordo/anchor-godot)处理资源、绘制和引擎回调。Schema 不验证跨数组索引和解码后的图片尺寸，这些检查与宿主对照测试见[编辑器验证指南](https://github.com/conganeordo/anchor-editor/blob/main/docs/Development.md)。

MIT

## 片段整体位移

可编辑工程的片段可包含 `in_place`，由锚点索引 `pin` 和轴开关 `x`、`y` 组成。至少选择一个轴。播放时取所选锚点在当前帧和第 0 帧的坐标差，只在所选轴抵消此差值。修正发生在姿势与形变求值后，同时用于画面和挂点。缺省时保留作者绘制的位移。请使用支持此字段的播放器。

导出 Motion 时，顶点和挂点已经包含修正，播放烘焙包无需读取项目中的字段。裁切导出仍以原片段第 0 帧为参考。
