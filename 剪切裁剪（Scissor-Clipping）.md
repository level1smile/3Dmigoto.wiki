### 剪切裁剪（Scissor Clipping）

llyzs 于 2017 年 7 月 11 日编辑了此页面 · 1 次修订

剪切裁剪对于立体3D渲染通常是不利的，但在某些游戏中渲染2D元素时又常常需要。有两种不同的方式来控制游戏想要使用剪切裁剪时应如何启用或禁用它。选择哪种方式取决于你和你尝试修复的游戏，哪种方式更简单，以及禁用剪切裁剪是否会对性能产生影响。

#### 方法一：全局禁用剪切裁剪，但为某些着色器可选地启用
这是默认方法：
```ini
[Rendering]
rasterizer_disable_scissor = 1
```
```ini
[ShaderOverrideLighting]
hash = xxxx
disable_scissor = 0
```

#### 方法二：不全局禁用剪切裁剪，只为某些着色器禁用
```ini
[Rendering]
rasterizer_disable_scissor = 0
```
```ini
[ShaderOverrideLighting]
hash = xxxx
disable_scissor = 1
```

简而言之，如果你在一个`[ShaderOverride*]`部分中指定了`disable_scissor`，那么该着色器将使用这个设置来覆盖`[Rendering]`部分中的全局`rasterizer_disable_scissor`设置。否则，将使用全局的`rasterizer_disable_scissor`设置。

这意味着你可以根据具体的需求灵活调整剪切裁剪的行为，既可以在全局范围内禁用它以确保立体3D效果，也可以为特定的着色器重新启用它，以便正确渲染2D元素。选择最适合你当前项目的配置。