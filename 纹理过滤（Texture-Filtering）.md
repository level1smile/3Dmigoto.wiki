### 纹理过滤（Texture Filtering）

Rime 于 2024 年 8 月 25 日编辑了此页面 · 7 次修订

在3DMigoto v1.1.34及之后的版本中使用纹理过滤功能。
请注意，这可能会有所变化，且反映的是截至2015年7月20日的状态。

#### 最新发布

目前有两种方法来查找纹理哈希值：

##### 方法一：使用ShaderUsage.txt文件
你可以通过查看`ShaderUsage.txt`文件来找到在像素着色器中使用寄存器ID=0的纹理（请记住，这个文件仅在导出着色器时更新）：

```xml
<VertexShader hash="58eb4d71f0a77dc3">
<CalledPixelShaders>7ff9e9526ba34616 </CalledPixelShaders>
</VertexShader>

<PixelShader hash="7ff9e9526ba34616">
<ParentVertexShaders>58eb4d71f0a77dc3 </ParentVertexShaders>
<Register id=0 handle=1C8C4790>713b30ee2f686ce5</Register>
<Register id=0 handle=1CA64D10>09a07adfa246f434</Register>
<Register id=0 handle=1CA64E50>0cec4ef0bd9d4d0a</Register>
<Register id=1 handle=1C8B2C50>4b95ceca040a2593</Register>
<Register id=1 handle=1C8B3690>e65ac41a42ad94af</Register>
<Register id=1 handle=1C92FA10>c4bdb2760060fa02</Register>
<Register id=1 handle=1CA64FD0>c4bdb2760060fa02</Register>
<Register id=2 handle=1C7C1E10>e19d2d8058ec32b4</Register>
<Register id=2 handle=1C92FB90>c4bdb2760060fa02</Register>
<Register id=2 handle=1CA65150>c4bdb2760060fa02</Register>
<Register id=4 handle=1C674550>2bc785aaa191d311</Register>
<Register id=5 handle=1C8C4610>b338c87979e9b177</Register>
<Register id=120 handle=0897ADD0>0000000000000000</Register>
<Register id=125 handle=1A8B27D0>24a83fdae0465bcc</Register>
<RenderTarget id=0 handle=1C673B10>713b30ee2f686ce5</RenderTarget>
<RenderTarget id=0 handle=1C673C90>713b30ee2f686ce5</RenderTarget>
<RenderTarget id=0 handle=1C89CA90>713b30ee2f686ce5</RenderTarget>
<DepthTarget handle=1A9E73D0>71ce2f5e04f8ac95</DepthTarget>
</PixelShader>
```

其他ID对应其他的纹理槽位编号，所以如果你需要根据槽位1中的纹理进行过滤，你会使用`x2=ps-t1`。

##### 方法二：使用帧分析
```ini
[Hunting]
analyse_frame = VK_F8
analyse_options = filename_reg

[ShaderOverrideHUD]
Hash=58eb4d71f0a77dc3
analyse_options = filename_reg dump_tex
```
重新加载配置文件，启用追踪然后按下F8键，你应该会得到一些文件，文件名中包含哈希值，例如：

`ps-t0-xxxxxx=713b30ee2f686ce5-vs=58eb4d71f0a77dc3-ps=7ff9e9526ba34616.dds`

如果你有能够处理这些DDS格式文件的工具，你甚至可以打开它们以检查它们是哪种纹理。我一直在遇到不同的格式时将它们添加到`ddsinfo.py`中，以便将它们转换为`.png`文件。

DHR 发现当前重要的一点是：

使用3DMigoto时，有必要在哈希部分使用PS（像素着色器），例如：
```ini
[ShaderOverrideHUD1]
Hash=7ff9e9526ba34616  ;<---- 使用 PS，而不是 VS
x2=ps-t0
```
我只用这个方法来推送《孤岛危机3》中的准星和目标图标，其余的HUD元素则不作处理。
