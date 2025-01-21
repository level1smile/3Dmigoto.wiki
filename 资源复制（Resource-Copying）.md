
---

### 资源复制

Ian Munsie 于2015年11月16日编辑了此页面 · 1次修订

level1smile 于2025年1月21日使用通义翻译成中文

3DMigoto 1.2.4版本中添加了任意资源复制的支持。

从1.2.5版本开始，它支持以下资源的复制：

- 常量缓冲区（Constant Buffers, s-cb）
- 顶点缓冲区（Vertex Buffers, vb）
- 索引缓冲区（Index Buffers, ib）
- 流输出缓冲区（Stream Output Buffers, so）
- 纹理（Textures, s-t）
- 渲染目标（Render Targets, o）
- 深度目标（Depth Targets, oD）
- 无序访问视图（Unordered Access Views, ps-u / cs-u）

利用这一支持，有无数的可能性。以下是几个实用的例子来帮助您入门。

#### 将像素着色器中的常量缓冲区1复制到顶点着色器作为常量缓冲区13（用于Mad Max以获取光照深度修正辉光效果）：

```ini
[ShaderOverrideBloomVS]
; 顶点着色器无法访问光照深度，而我们需要准确修正辉光位置。
; 像素着色器确实有这个深度值，它用它来计算辉光不透明度。
; 将相关常量缓冲区从像素着色器绑定到顶点着色器，以便我们可以获得正确的深度并修复位置。
Hash=e9849e745227d124
vs-cb13 = ps-cb1
```
[参考](https://github.com/DarkStarSword/3d-fixes/commit/565daab56d5b4d52aa6aaa9e1b45cf37d03e2492)

#### 使用中间资源将一个着色器中的常量缓冲区复制到另一个着色器（用于修复Unity 5游戏中镜面高光和环境反射的问题）：

```ini
; 定义一个中间资源以在不同着色器之间复制。自定义资源如以下所示：
[ResourceUnityPerCameraRare]

; 将方向光着色器中的常量缓冲区1复制到中间资源：
[ShaderOverrideDirectional]
Hash = b78925705424e647
ResourceUnityPerCameraRare = vs-cb1

; 将中间资源（实际上是引用）复制到物理光照着色器作为常量缓冲区13：
[ShaderOverridePhysical]
Hash = ca5cfc8e4d8b1ce5
vs-cb13 = ResourceUnityPerCameraRare
```
[参考](https://github.com/DarkStarSword/3d-fixes/commit/cacec95fe30661194ef014e1b386bb346dc10118)

#### 将当前活动的深度缓冲区复制到顶点着色器（例如自动调整准心深度）——这取代了已被移除的实验性`depth_input`功能：

```ini
[ShaderOverrideCrosshair]
Hash = 07e0f4c1eb997ee1
vs-t110 = oD
```

#### 将顶点缓冲区复制到着色器作为常量缓冲区（可能可以查找其他顶点的位置？）：

```ini
[ShaderOverrideClippedLight]
Hash = 1234
vs-cb12 = vb0
```

#### 将活动渲染目标复制到着色器作为纹理：

```ini
[ShaderOverrideClippedTransparency]
Hash = abcd
ps-t108 = o0
```

还有一些关键字用于控制一些高级特性。例如，默认情况下，3DMigoto会尝试猜测是否应该对资源进行完整复制或仅创建轻量级引用，但也许您想覆盖这种行为：

```ini
[ResourceTempStorage]
[ShaderOverrideFoo]
Hash = foo
; 向临时资源赋值默认为复制，但我们可能实际上想要的是引用，
; 以便获取游戏对原始纹理所做的任何更新，或者因为我们知道该资源在使用之前不会改变：
ResourceTempStorage = reference ps-t0

[ShaderOverrideBar]
Hash = bar
; 从临时资源赋值默认为引用，但如果临时资源没有正确的绑定标志，或者我们希望在该槽位保留它而不允许游戏更新原始资源，则需要显式复制：
ps-t110 = copy ResourceTempStorage
```

默认情况下，如果尝试复制未绑定的资源，3DMigoto也会解除目标的绑定。但是，如果要复制的资源有时绑定有时不绑定，并且在未绑定时希望保持目标的先前绑定状态不变，可以这样做：

```ini
[ShaderOverrideBaz]
Hash = baz
ps-t50 = o2 unless_null
```

或者，也许您只是想从管线中解除某些资源的绑定（例如影响驱动程序启发式算法）：

```ini
[ShaderOverrideRubbish]
Hash = rubbish
o0 = null
```

下面是一个结合了3DMigoto 1.2.5中多个新特性的示例：

- `[Present]`部分用于在每一帧开始时清除临时资源（以防止如果某帧中复制源不可用时使用陈旧信息，例如防止在菜单中UI被深度缓冲区调整）
- `post`关键字表示应在绘制调用之后而不是之前复制`o0`（以获取绘制操作的结果）
- `max_copies_per_frame`用于限制每帧内可写入临时资源的次数为1
- `unless_null`确保一旦临时资源被分配后就不会再被清除（虽然在此特定场景下可能是不必要的，但作为演示）

```ini
[ResourceWBuffer]
max_copies_per_frame = 1

[Present]
ResourceWBuffer = null

[ShaderOverrideZToWBuffer]
Hash = ...
post ResourceWBuffer = o0 unless_null

[ShaderOverrideCrosshair]
Hash = ...
vs-t110 = ResourceWBuffer
```

---

