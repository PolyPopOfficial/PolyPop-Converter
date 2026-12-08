[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

A lightweight 3D project converter for PolyPop!. Export `.polypop` projects to FBX with meshes, UVs, materials, and textures.

- **Version:** 0.0.2
- **Input / output:** `.polypop` (format 1, schema 1) to `.fbx` (binary 7400)

![Screenshot](docs/screenshot.png)

## 1. About PolyPop! Converter

PolyPop! Converter turns a PolyPop! project (`.polypop`) into a real FBX file you can open in Blender and other 3D tools. It works fully offline on your computer. It does not edit or upload your project.

## 2. Platforms and Downloads

| Platform | File | Status |
| --- | --- | --- |
| Windows 10 / 11, 64-bit (x64) | `PolyPop-Converter-v0.0.2-Windows-x64.zip` | **Supported** |
| Linux, 64-bit (x64) | `PolyPop-Converter-v0.0.2-Linux-x64.AppImage` | **Supported** |
| macOS, Apple silicon (arm64) | `PolyPop-Converter-v0.0.2-macOS-arm64.dmg` | **Supported** (not notarized) |
| macOS, Intel (x64) | `PolyPop-Converter-v0.0.2-macOS-x64.dmg` | Experimental (built, not yet run on a real device) |
| Linux, ARM64 (arm64) | `PolyPop-Converter-v0.0.2-Linux-arm64.AppImage` | Experimental (built, not yet run on a real device) |

**Supported** means the package was built, started, and converted a `.polypop` file with a non-ASCII name to FBX on a real build runner. **Experimental** means it was built but not run. Experimental packages may fail, so keep a copy of your `.polypop` projects before converting.

Download the files from the [Releases page](../../releases/latest). `SHA256SUMS.txt` lists the SHA-256 checksum of each file.

## 3. Features

- Writes a real binary FBX (version 7400) directly. No Blender, FBX SDK or other tool is needed to convert.
- Reads `.polypop` format 1 / schema 1 (Zstandard or uncompressed) and checks both SHA-256 checksums. Other versions are rejected with a clear message.
- Exports mesh vertices, triangles, saved normals, per-corner UVs, object names, position, rotation, size, pivots, groups and hierarchy, object colors, per-face colors, materials and RGBA textures.
- Textures are written as PNG at their original resolution with straight alpha and referenced from the FBX by relative path.
- Real 3D preview with orbit, pan, zoom, automatic framing, Wireframe and Reset Camera. Model information comes from the file.
- Background conversion with nine progress steps, cancel, elapsed time and error messages. Output is verified after writing. A failed or cancelled run leaves no output.
- Asks before replacing an earlier export. Never modifies the source project.
- Six languages: 한국어, 简体中文, 日本語, English, Español, Français.

## 4. System Requirements

- **Windows:** Windows 10 or Windows 11, 64-bit
- **macOS:** tested on macOS 15 (Apple silicon for the arm64 file, Intel for the x64 file). Older versions are not tested.
- **Linux:** a 64-bit distribution with a desktop environment, and FUSE 2 to run AppImages (see below)
- About 400 MB of free disk space for the program
- No internet connection and no other software are needed to convert
- Blender is not required. Use Blender (or any FBX importer) only to open the result

## 5. Installation

### Windows

1. Download `PolyPop-Converter-v0.0.2-Windows-x64.zip` and, if you like, compare its SHA-256 with `SHA256SUMS.txt` (`Get-FileHash .\file.zip`).
2. Extract the ZIP to any folder.
3. Run `PolyPop Converter.exe`. There is no installer.
4. The program is not code-signed. Windows SmartScreen may show "Windows protected your PC". Choose "More info" and then "Run anyway".

### macOS

1. Open the `.dmg` file for your Mac (arm64 for Apple silicon, x64 for Intel). Check your chip under Apple menu > About This Mac.
2. Drag **PolyPop Converter** into the Applications folder.
3. The app is not notarized by Apple. The first time, Control-click the app, choose **Open**, then **Open** again. If macOS still says the app is damaged, run this in Terminal and try again:
   `xattr -dr com.apple.quarantine "/Applications/PolyPop Converter.app"`

### Linux

1. Download the `.AppImage` for your computer (x64 for most PCs, arm64 for ARM computers).
2. Make it executable and start it:
   `chmod +x PolyPop-Converter-v0.0.2-Linux-x64.AppImage` then `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage`
3. If it says FUSE is missing, install FUSE 2 (`sudo apt install libfuse2` on Ubuntu 22.04, `sudo apt install libfuse2t64` on Ubuntu 24.04), or run it without FUSE: `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage --appimage-extract-and-run`

## 6. Quick Start

1. Start the program.
2. Drag a `.polypop` file into the window or choose Browse Files.
3. Check the preview and the model information.
4. Choose the Output Folder and File Name, and adjust the settings if needed.
5. Press Convert to FBX. When it says Completed, choose Open Output Folder.
6. In Blender use File > Import > FBX and pick `ProjectName/ProjectName.fbx`. Keep the `Textures` folder next to the FBX.

## 7. Export Settings

| Setting | Default | Description |
| --- | --- | --- |
| Output Format | FBX | Fixed. Binary FBX 7400. |
| Output Folder | Documents\PolyPop Converter | A folder named after the file is created inside it. |
| File Name | Project name | Name of the `.fbx` and its folder. Characters not allowed in file names are replaced. |
| Scale | 1 | Multiplies positions. 1 keeps 1 stud = 1 FBX unit. |
| Up Axis / Forward Axis | Y / -Z | Fixed to the Roblox convention. Shown disabled. |
| Preserve Hierarchy | On | Groups become parent nodes. |
| Preserve Pivot | On | Each object pivot is stored as the FBX rotation pivot. Geometry does not move. |
| Export Normals | On | Writes the saved corner normals. |
| Export UV | On | Writes per-corner UV coordinates (V flipped once for FBX). |
| Export Materials | On | One material per object with color and transparency, plus per-face vertex colors. |
| Export Textures | On | Writes PNG files into `Textures/` and links them to materials. |
| Triangulate | On | Always on. Shown disabled. |
| Embed Textures | Off | Not available in this version. Shown disabled. |
| Texture Format / Resolution | PNG / Original | Fixed. |

Output layout: `ProjectName/ProjectName.fbx`, `ProjectName/Textures/Material_001.png` ..., `ProjectName/conversion_report.json`.

## 8. Supported Languages

Korean, Simplified Chinese, Japanese, English, Spanish and French. The program uses your system language when it is supported, otherwise English. Change it in Settings; it applies immediately and is saved on your computer.

## 9. Known Limitations

- Only `.polypop` format 1 with schema 1 is supported. Other versions are rejected.
- Axes (Y up, -Z forward), PNG textures and original resolution are fixed. Triangulate is always on. Embed Textures is not available.
- Erase-baseline textures stay in the project and are not exported as images.
- Blender converts FBX vertex colors from sRGB to linear when importing, so they can look darker there. The FBX stores the original values.
- The program is not code-signed or notarized (see Installation).
- The 3D preview shows object colors and textures but not per-face colors.
- The Settings "About" text in this release still shows the version number 0.0.1. The program itself is 0.0.2.

## 10. Troubleshooting

- **"Unsupported file format version"**: The file was made by a different PolyPop! format version. Only version 1 is supported.
- **"The file is damaged" or checksum errors**: The file was changed or cut off. Export the project again from PolyPop!.
- **Textures are missing in Blender**: Keep the `Textures` folder next to the FBX and do not rename the PNG files.
- **The 3D preview is empty or black**: Update your graphics driver. The preview needs WebGL.
- **Windows SmartScreen warning**: The program is unsigned. See Installation.
- **macOS says the app is damaged**: See the macOS steps in Installation.
- **Linux AppImage does not start**: Install FUSE 2 or use `--appimage-extract-and-run`. See Installation.

## 11. Bug Reports

Please open an [issue](../../issues) and include the program version, your operating system, what you did, the message shown and, if you can, `conversion_report.json`. Do not attach private projects unless you are happy to share them.

## 12. License & Third-party Notices

Copyright (c) PolyPop!. All rights reserved. The converter source code is not published. Third-party components are listed in `THIRD_PARTY_NOTICES.txt`.
