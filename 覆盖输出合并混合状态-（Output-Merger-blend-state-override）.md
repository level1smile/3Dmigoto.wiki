
---

### 覆盖输出合并（Output Merger）混合状态

Radek Dutkiewicz 于2016年3月22日编辑了此页面 · 1次修订

自定义着色器会受到游戏当前绑定的OM混合状态的影响，这可能并不适合我们的需求。在`CustomShader`部分定义一些选项，以便可以创建自定义的混合状态。

最简单的形式是禁用混合状态，如下所示：

```ini
[CustomShader]
blend = disable
```

要进行更复杂的操作，您可以指定任意的混合模式（可以省略任何选项以使用MSDN文档中描述的默认值）：

```ini
[CustomShader]
blend = OP SRC DST
alpha = OP SRC DST
mask = 0xff
alpha_to_coverage = 1
blend_factor[0] = 0.5
blend_factor[1] = 1.2
blend_factor[2] = 3.25
blend_factor[3] = 5.0
sample_mask = 0xff00ff00
```

其中`OP`可以是：
- ADD, SUBTRACT, REV_SUBTRACT, MIN, MAX

`SRC` 和 `DST` 可以是：
- ZERO, ONE, SRC_COLOR, INV_SRC_COLOR, SRC_ALPHA, INV_SRC_ALPHA,
DEST_ALPHA, INV_DEST_ALPHA, DEST_COLOR, INV_DEST_COLOR,
SRC_ALPHA_SAT, BLEND_FACTOR, INV_BLEND_FACTOR, SRC1_COLOR,
INV_SRC1_COLOR, SRC1_ALPHA, INV_SRC1_ALPHA

有关这些参数的具体含义，请参考MSDN文档：
- [D3D11_BLEND](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476086(v=vs.85).aspx)
- [D3D11_BLEND_OP](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476088(v=vs.85).aspx)

当以上述方式指定时，`blend`、`alpha`和`mask`将为所有渲染目标设置混合模式。为了为特定的渲染目标设置混合模式，可以使用`blend[0]`、`blend[1]`、...、`blend[7]`等。两者都可以同时指定，没有显式设置的渲染目标将应用全局配置。

由于这些配置较为复杂，目前它们仅限于`CustomShader`部分，尽管可以通过调用自定义着色器并在原始着色器中添加**丢弃指令**来有效地替换原始行为。

---
