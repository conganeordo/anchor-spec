# 图层效果接口 1

Godot 宿主在打开文件前可注册自有 GDScript 回调。项目文件只保存参数，不自动加载脚本。编辑器与播放器需要注册相同 ID。缺失的扩展会保留参数并跳过，在属性栏显示缺失。

```gdscript
const FX = preload("res://effects.gd")

func _ready():
    FX.register("例子·水平振动", shake)

func shake(vertices, uv, params, frame, fps):
    for i in vertices.size():
        vertices[i].x += params.amount * uv[i].y * sin(TAU * frame / fps)
```

vertices 为世界空间 PackedVector2Array，请直接修改位置并保持数组长度。uv 为归一化只读坐标。params 包括 amount、cycles、damping、x、y、enabled。frame 为浮点帧，fps 为帧率。回调应为确定性运算，避免维护依赖播放顺序的状态。

内置风力先执行，然后按堆栈从上到下处理，最后应用顶点权重与防翻转。弹簧、头发和裙摆采用周期外力下的阻尼振子稳态解。重力提供静态下垂。碰撞为世界空间圆形区域的顶点排斥。仅在启动代码中注册可信模块，接口不提供脚本沙箱。

## 参数动画

每个效果可包含 tracks[片段名][参数名]，轨道键为 t、value 和 curve。数值参数包括 amount、cycles（1–100）、damping（0.01–5）、x、y。按片段帧号采样，未设轨道使用静态配置，曲线与标量轨道一致。周期数直接作用于当前归一化相位，改变周期数可以改变相位。预览、倒放、随机定位和烘焙使用同一采样方式。

Godot 保留未知效果并在导出体检中提示，未注册的效果不参与变形。Rust 对启用的未知效果返回错误。需要自定义效果时请在已注册对应插件的环境中烘焙。
