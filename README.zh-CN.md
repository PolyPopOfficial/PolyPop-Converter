[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

一款轻量的 3D 项目转换工具，可将 PolyPop! 的 `.polypop` 项目导出为包含网格、UV、材质和贴图的 FBX 文件。

- **版本：** 0.0.2
- **输入 / 输出：** `.polypop`（格式 1，架构 1）→ `.fbx`（二进制 7400）

![截图](docs/screenshot.png)

## 1. 关于 PolyPop! Converter

PolyPop! Converter 可将 PolyPop! 项目（`.polypop`）转换为真正的 FBX 文件，供 Blender 等 3D 工具打开。它完全在您的电脑上离线运行，不会编辑或上传您的项目。

## 2. 支持的平台与下载

| 平台 | 文件 | 状态 |
| --- | --- | --- |
| Windows 10 / 11，64 位（x64） | `PolyPop-Converter-v0.0.2-Windows-x64.zip` | **正式支持** |
| Linux，64 位（x64） | `PolyPop-Converter-v0.0.2-Linux-x64.AppImage` | **正式支持** |
| macOS，Apple 芯片（arm64） | `PolyPop-Converter-v0.0.2-macOS-arm64.dmg` | **正式支持**（未经过公证） |
| macOS，Intel（x64） | `PolyPop-Converter-v0.0.2-macOS-x64.dmg` | Experimental（已构建，尚未在真实设备上运行） |
| Linux，ARM64（arm64） | `PolyPop-Converter-v0.0.2-Linux-arm64.AppImage` | Experimental（已构建，尚未在真实设备上运行） |

**正式支持**表示该安装包已在真实构建运行器上构建、启动，并成功把包含非 ASCII 文件名的 `.polypop` 转换为 FBX。**Experimental** 表示已构建但未运行。Experimental 安装包可能无法正常工作，转换前请备份您的 `.polypop` 项目。

请从 [Releases 页面](../../releases/latest)下载。`SHA256SUMS.txt` 列出了每个文件的 SHA-256 校验值。

## 3. 功能

- 直接写出真正的二进制 FBX（版本 7400）。转换无需 Blender、FBX SDK 或其他工具。
- 读取 `.polypop` 格式 1 / 架构 1（Zstandard 或未压缩），并校验两个 SHA-256 校验值。其他版本会被拒绝并给出明确提示。
- 导出网格顶点、三角形、已保存的法线、逐角 UV、对象名称、位置、旋转、尺寸、轴心、分组与层级、对象颜色、逐面颜色、材质和 RGBA 贴图。
- 贴图以原始分辨率写为 PNG，使用直通 Alpha，并在 FBX 中以相对路径引用。
- 实时 3D 预览，支持轨道旋转、平移、缩放、自动取景、线框显示和重置相机。模型信息来自文件本身。
- 后台转换，含九个进度步骤、取消、已用时间和错误信息。写入后会验证输出；失败或取消的转换不会留下任何输出。
- 替换先前的导出前会询问。不会修改源项目。
- 六种语言：한국어、简体中文、日本語、English、Español、Français。

## 4. 系统要求

- **Windows：** Windows 10 或 Windows 11，64 位
- **macOS：** 在 macOS 15 上测试（arm64 文件用于 Apple 芯片，x64 文件用于 Intel）。更早版本未经测试。
- **Linux：** 带桌面环境的 64 位发行版，运行 AppImage 需要 FUSE 2（见下文）
- 程序约需 400 MB 可用磁盘空间
- 转换无需联网，也无需其他软件
- 不需要 Blender。仅在打开结果时使用 Blender（或其他 FBX 导入工具）

## 5. 安装

### Windows

1. 下载 `PolyPop-Converter-v0.0.2-Windows-x64.zip`，如需可将其 SHA-256 与 `SHA256SUMS.txt` 对比（`Get-FileHash .\file.zip`）。
2. 将 ZIP 解压到任意文件夹。
3. 运行 `PolyPop Converter.exe`。没有安装程序。
4. 程序未经代码签名，Windows SmartScreen 可能显示"Windows 已保护你的电脑"。请点击"更多信息"，然后点击"仍要运行"。

### macOS

1. 打开与您的 Mac 对应的 `.dmg` 文件（Apple 芯片选 arm64，Intel 选 x64）。可在苹果菜单 > 关于本机中查看芯片类型。
2. 将 **PolyPop Converter** 拖入"应用程序"文件夹。
3. 该应用未经过 Apple 公证。首次打开时，请按住 Control 点击应用，选择**打开**，再次点击**打开**。如果 macOS 仍提示应用已损坏，请在终端中运行以下命令后重试：
   `xattr -dr com.apple.quarantine "/Applications/PolyPop Converter.app"`

### Linux

1. 下载适合您电脑的 `.AppImage`（大多数 PC 选 x64，ARM 电脑选 arm64）。
2. 添加执行权限并启动：
   `chmod +x PolyPop-Converter-v0.0.2-Linux-x64.AppImage`，然后运行 `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage`
3. 如果提示缺少 FUSE，请安装 FUSE 2（Ubuntu 22.04 使用 `sudo apt install libfuse2`，Ubuntu 24.04 使用 `sudo apt install libfuse2t64`），或不使用 FUSE 运行：`./PolyPop-Converter-v0.0.2-Linux-x64.AppImage --appimage-extract-and-run`

## 6. 快速开始

1. 启动程序。
2. 将 `.polypop` 文件拖入窗口，或选择"浏览文件"。
3. 查看预览和模型信息。
4. 选择输出文件夹和文件名，并按需调整设置。
5. 点击"转换为 FBX"。显示"已完成"后，选择"打开输出文件夹"。
6. 在 Blender 中选择 文件 > 导入 > FBX，然后选择 `ProjectName/ProjectName.fbx`。请将 `Textures` 文件夹保留在 FBX 旁边。

## 7. 导出设置

| 设置 | 默认值 | 说明 |
| --- | --- | --- |
| 输出格式 | FBX | 固定。二进制 FBX 7400。 |
| 输出文件夹 | 文档\PolyPop Converter | 其中会创建一个以文件名命名的文件夹。 |
| 文件名 | 项目名称 | `.fbx` 及其文件夹的名称。文件名中不允许的字符会被替换。 |
| 缩放 | 1 | 乘以位置值。1 表示 1 个 stud = 1 个 FBX 单位。 |
| 向上轴 / 向前轴 | Y / -Z | 固定为 Roblox 约定。显示为禁用。 |
| 保留层级 | 开 | 分组成为父节点。 |
| 保留轴心 | 开 | 每个对象的轴心保存为 FBX 旋转轴心。几何体不会移动。 |
| 导出法线 | 开 | 写入已保存的逐角法线。 |
| 导出 UV | 开 | 写入逐角 UV 坐标（为 FBX 翻转一次 V）。 |
| 导出材质 | 开 | 每个对象一个材质，包含颜色和透明度，并带逐面顶点颜色。 |
| 导出贴图 | 开 | 将 PNG 文件写入 `Textures/` 并与材质关联。 |
| 三角化 | 开 | 始终开启。显示为禁用。 |
| 嵌入贴图 | 关 | 本版本不可用。显示为禁用。 |
| 贴图格式 / 分辨率 | PNG / 原始 | 固定。 |

输出结构：`ProjectName/ProjectName.fbx`、`ProjectName/Textures/Material_001.png` ...、`ProjectName/conversion_report.json`。

## 8. 支持的语言

韩语、简体中文、日语、英语、西班牙语和法语。若系统语言受支持则使用该语言，否则使用英语。可在设置中更改，立即生效，并保存在您的电脑上。

## 9. 已知限制

- 仅支持 `.polypop` 格式 1、架构 1。其他版本会被拒绝。
- 轴向（Y 向上，-Z 向前）、PNG 贴图和原始分辨率是固定的。三角化始终开启。不支持嵌入贴图。
- 擦除基准贴图保留在项目中，不会导出为图像。
- Blender 导入 FBX 顶点颜色时会从 sRGB 转换为线性，因此在 Blender 中可能看起来更暗。FBX 中保存的是原始值。
- 程序未经代码签名或公证（见安装部分）。
- 3D 预览显示对象颜色和贴图，但不显示逐面颜色。
- 本版本设置中的"关于"文字仍显示版本号 0.0.1。程序本身为 0.0.2。

## 10. 故障排除

- **"不支持的文件格式版本"**：该文件由其他 PolyPop! 格式版本生成。仅支持版本 1。
- **"文件已损坏"或校验错误**：文件被修改或被截断。请在 PolyPop! 中重新导出项目。
- **Blender 中缺少贴图**：请将 `Textures` 文件夹保留在 FBX 旁边，且不要重命名 PNG 文件。
- **3D 预览为空或黑屏**：请更新显卡驱动。预览需要 WebGL。
- **Windows SmartScreen 警告**：程序未签名。请参见安装部分。
- **macOS 提示应用已损坏**：请参见安装部分中的 macOS 步骤。
- **Linux AppImage 无法启动**：安装 FUSE 2 或使用 `--appimage-extract-and-run`。请参见安装部分。

## 11. 错误报告

请提交 [issue](../../issues)，并附上程序版本、操作系统、您的操作步骤、显示的错误信息，以及（如可以）`conversion_report.json`。除非您愿意分享，否则请勿附上私人项目。

## 12. 许可与第三方声明

Copyright (c) PolyPop!. All rights reserved. 转换器源代码不公开。第三方组件列于 `THIRD_PARTY_NOTICES.txt`。
