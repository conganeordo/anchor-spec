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
