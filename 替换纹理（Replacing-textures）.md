---

### 替换纹理

Radek Dutkiewicz 于2016年4月4日编辑了此页面 · 2次修订

要将游戏中的纹理替换为您自己的文件中的纹理，需要在`d3dx.ini`中添加以下行：

```ini
[ResourceReplaceTexture1]
filename = ReplacementTextures\foo.jpg
```

匹配用于绘制要替换的纹理的着色器（可以是顶点着色器VS或像素着色器PS），并在包含要替换的纹理的纹理槽上使用`checktextureoverride`命令，这将启用`TextureOverride`部分中的某些命令。

```ini
[ShaderOverride1]
Hash = xxx
checktextureoverride = ps-t0
```

`TextureOverride`部分会匹配要替换的纹理，并将像素着色器纹理槽0（ps-t0）中的纹理替换为自定义资源。`ps-t0`行仅在`ShaderOverride`部分中使用`checktextureoverride`匹配此纹理的情况下运行（出于性能考虑）。

```ini
[TextureOverride1]
Hash = yyy
ps-t0 = ResourceReplaceTexture1
```

纹理的哈希值（yyy）可以在`ShaderUsage.txt`中找到，或者通过执行帧分析并将`analyse_options`设置为`dump_tex_*`值之一来转储纹理文件名中找到。

---
