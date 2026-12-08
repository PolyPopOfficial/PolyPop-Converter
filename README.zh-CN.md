[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

PolyPop! 的轻量级 3D 项目转换器。将 `.polypop` 项目导出为包含网格、UV、材质和贴图的 FBX。

- **版本:** 0.0.1
- **操作系统:** Windows 10 / 11（64 位）
- **输入 / 输出:** `.polypop`（格式 1，架构 1）→ `.fbx`（二进制 7400）

### [**下载 Windows 版**](../../releases/latest)

![截图](docs/screenshot.png)

## 1. 关于 PolyPop! Converter

PolyPop! Converter 是一个独立的 Windows 程序，可将 PolyPop! 项目（`.polypop`）转换为能在 Blender 等 3D 软件中打开的真实 FBX 文件。所有操作都在你的电脑上离线完成，不会修改或上传你的项目。

## 2. 功能

- 直接写出真实的二进制 FBX（版本 7400）。转换不需要 Blender、FBX SDK 或其他工具。
- 读取 `.polypop` 格式 1 / 架构 1（Zstandard 或未压缩），并校验两个 SHA-256 校验和。其他版本会被拒绝并给出明确提示。
- 导出网格顶点、三角形、已保存的法线、每个角点的 UV、对象名称、位置、旋转、大小、轴心、分组与层级、对象颜色、面颜色、材质和 RGBA 贴图。
- 贴图以原始分辨率的 PNG（非预乘 Alpha）保存，并在 FBX 中使用相对路径引用。
- 真实的 3D 预览：旋转、平移、缩放、自动取景、线框和重置相机。模型信息来自文件本身。
- 后台转换，包含九个进度步骤、取消、耗时和错误信息。写入后会验证输出；失败或取消时不会留下任何输出。
- 替换之前的导出结果前会先询问，并且绝不修改源项目。
- 六种语言：한국어、简体中文、日本語、English、Español、Français。

## 3. 下载

请在 [Releases 页面](../../releases/latest) 下载最新的 `PolyPop-Converter-vX.Y.Z-Windows-x64.zip`。发布页还提供 `SHA256SUMS.txt`，用于校验下载文件。

## 4. 系统要求

- Windows 10 或 Windows 11，64 位
- 程序约需 400 MB 可用磁盘空间
- 转换无需联网，也无需其他软件
- 不需要 Blender。仅在打开结果时使用 Blender（或任何 FBX 导入工具）

## 5. 安装

1. 下载 ZIP，可选：将其 SHA-256 与 `SHA256SUMS.txt` 对比（`Get-FileHash .\文件.zip`）。
2. 将 ZIP 解压到任意文件夹。
3. 运行 `PolyPopConverter.exe`。没有安装程序。
4. 程序未经代码签名，Windows SmartScreen 可能显示“Windows 已保护你的电脑”。若来自官方 Releases 页面，请选择“更多信息”和“仍要运行”。

## 6. 快速开始

1. 启动 `PolyPopConverter.exe`。
2. 将 `.polypop` 文件拖入窗口，或点击“浏览文件”。
3. 查看预览和模型信息。
4. 选择输出文件夹和文件名，必要时调整设置。
5. 点击“转换为 FBX”。显示“完成”后，点击“打开输出文件夹”。
6. 在 Blender 中使用 文件 > 导入 > FBX，选择 `项目名/项目名.fbx`。请把 `Textures` 文件夹放在 FBX 旁边。

## 7. 导出设置

| 设置 | 默认值 | 说明 |
| --- | --- | --- |
| 输出格式 | FBX | 固定。二进制 FBX 7400。 |
| 输出文件夹 | 文档\PolyPop Converter | 会在其中创建以文件名命名的文件夹。 |
| 文件名 | 项目名称 | `.fbx` 及其文件夹的名称。Windows 不允许的字符会被替换。 |
| 缩放 | 1 | 乘以所有位置。1 表示 1 Stud = FBX 1 单位。 |
| 向上轴 / 向前轴 | Y / -Z | 固定为 Roblox 约定，显示为禁用。 |
| 保留层级 | 开 | 分组成为父节点。 |
| 保留轴心 | 开 | 将每个对象的轴心保存为 FBX 旋转轴心，几何体位置不变。 |
| 导出法线 | 开 | 写入已保存的角点法线。 |
| 导出 UV | 开 | 写入每个角点的 UV 坐标（为适配 FBX 仅翻转一次 V）。 |
| 导出材质 | 开 | 每个对象一个带颜色和透明度的材质，以及面顶点色。 |
| 导出贴图 | 开 | 将 PNG 写入 `Textures/` 并连接到材质。 |
| 三角化 | 开 | 始终开启，显示为禁用。 |
| 嵌入贴图 | 关 | v0.0.1 中不可用，显示为禁用。 |
| 贴图格式 / 分辨率 | PNG / 原始 | 固定。 |

输出结构：`项目名/项目名.fbx`、`项目名/Textures/Material_001.png` …、`项目名/conversion_report.json`。

## 8. 支持的语言

한국어、简体中文、日本語、English、Español、Français。首次启动时使用受支持的 Windows 显示语言，否则使用英语。可在设置中随时更改，立即生效并保存在本机。

## 9. 已知限制

- 仅支持 `.polypop` 格式 1 与架构 1，其他版本会被拒绝。
- 坐标轴（Y 向上，-Z 向前）、PNG 贴图和原始分辨率是固定的。三角化始终开启，嵌入贴图不可用。
- 擦除基线（erase-baseline）贴图保留在项目中，不会导出为图像。
- Blender 导入 FBX 顶点色时会从 sRGB 转换为线性，因此看起来可能更暗。FBX 中保存的是原始值。
- 程序未经代码签名（见安装）。
- 3D 预览显示对象颜色和贴图，但不显示面颜色。

## 10. 故障排除

- **“不支持的文件格式版本”**: 该文件由其他版本的 PolyPop! 格式生成。仅支持版本 1。
- **“文件已损坏”或校验和错误**: 文件被修改或被截断。请在 PolyPop! 中重新导出项目。
- **Blender 中缺少贴图**: 请把 `Textures` 文件夹放在 FBX 旁边，且不要重命名 PNG 文件。
- **3D 预览为空或全黑**: 请更新显卡驱动。预览需要 WebGL。
- **Windows SmartScreen 警告**: 程序未签名，见“安装”。

## 11. 提交 Bug

请创建 [Issue](../../issues)，并附上程序版本、你的操作、显示的提示，以及（如可能）`conversion_report.json`。除非你愿意公开，否则请勿附上私人项目。

## 12. 许可与第三方声明

Copyright (c) PolyPop!. All rights reserved。转换器源代码不公开。第三方组件列于 `THIRD_PARTY_NOTICES.txt`。
