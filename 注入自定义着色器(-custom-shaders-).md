

---

### 注入自定义着色器

Ian Munsie 于2018年3月17日编辑了此页面 · 8次修订

level1smile 于2025年1月21日使用通义翻译成中文

这在`d3dx.ini`中添加了新的`CustomShader`部分，可用于加载自定义着色器（任何类型）。

这些着色器可以从实现命令列表的任何其他部分调用，例如`ShaderOverride`（在其他着色器之前或之后运行自定义着色器）、`Present`（例如实现自定义覆盖层或调试可视化），或者其他`CustomShaders`（可以将多个相关着色器链接在一起，它们都使用相同的顶点着色器）。

当它们被调用时，会保存当前绑定的着色器并绑定自己的着色器（注意——它们目前不会解除未替换的着色器的绑定——如果尝试在可能存在曲面细分着色器、域着色器或几何着色器的地方注入，请记住这一点）。它们将在运行后恢复原始着色器。

应在`CustomShader`部分指定绘制/调度调用的类型以实际绘制着色器（实际上，这些可以从任何命令列表中调用，如果需要的话）。支持所有类型的直接绘制调用，除了间接绘制调用。

资源（例如要在着色器之间传递的渲染目标或UAV）可以通过任意资源复制支持进行分配，并且如果在它们的`[Resource]`部分中提供了足够的细节，可以创建自定义资源，或者从磁盘文件加载。最大的缺失功能是设置顶点缓冲区布局的能力——创建自定义顶点缓冲区是可能的，但如果没有这个功能，其用途有限。然而，顶点着色器可以从`SV_VertexID`生成自己的坐标来弥补这一点。

我们还希望能够控制输出合并状态，以使其最具实用性，这部分内容在此处进行了介绍。3DMigoto还支持深度/模板、光栅化器和输入拓扑覆盖。

例如：

```ini
[CustomShaderDebugOverlay]
vs = ShaderFixes/my_custom_vs.hlsl
ps = ShaderFixes/my_custom_ps.hlsl
ps-t100 = ResourceThatIAmDebugging
Draw = 6, 0
post ps-t100 = null
```

```ini
[CustomShaderInjectedCS]
cs = ShaderFixes/my_custom_cs.hlsl
Dispatch = 8, 4, 1
```

```ini
[ShaderOverrideFoo]
Hash = ...
run = CustomShaderInjectedCS
```

```ini
[Present]
run = CustomShaderDebugOverlay
```

```hlsl
// my_custom_vs.hlsl
void main(
  out float4 pos : SV_Position0,
  out float2 texcoord : TEXCOORD0,
  uint vertex : SV_VertexID)
{
	// 不使用顶点缓冲区，所以自己生成坐标。
	// 根据游戏是否使用顺时针或逆时针作为正面表面，您可能需要调整以下代码：
	switch(vertex) {
		case 0:
			pos.xy = float2(-1, -1);
			break;
		case 1:
			pos.xy = float2(1, -1);
			break;
		case 2:
			pos.xy = float2(-1, 1);
			break;
		case 3:
			pos.xy = float2(-1, 1);
			break;
		case 4:
			pos.xy = float2(1, -1);
			break;
		case 5:
			pos.xy = float2(1, 1);
			break;
		default:
			pos.xy = float2(2, 2);
			break;
	};
	pos.zw = float2(0, 1);
	// 注意，各位3D着色器黑客——这就是光环的来源：
	texcoord = pos.xy / 2 + 0.5;
}
```

```hlsl
// my_custom_ps.hlsl
void main(
  float4 pixel_pos : SV_Position0,
  float2 texcoord : TEXCOORD0,
  out float4 result : SV_Target0)
{
	// 在这里执行您的操作
	result = float4(1,0,0,1); // 红色
}
```

---
