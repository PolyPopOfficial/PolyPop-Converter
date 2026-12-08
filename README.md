[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

A lightweight 3D project converter for PolyPop!. Export `.polypop` projects to FBX with meshes, UVs, materials, and textures.

- **Version:** 0.0.1
- **Operating system:** Windows 10 / 11 (64-bit)
- **Input / output:** `.polypop` (format 1, schema 1) to `.fbx` (binary 7400)

### [**Download for Windows**](../../releases/latest)

![Screenshot](docs/screenshot.png)

## 1. About PolyPop! Converter

PolyPop! Converter is a standalone Windows program that turns a PolyPop! project (`.polypop`) into a real FBX file you can open in Blender and other 3D tools. It works fully offline on your computer. It does not edit or upload your project.

## 2. Features

- Writes a real binary FBX (version 7400) directly. No Blender, FBX SDK or other tool is needed to convert.
- Reads `.polypop` format 1 / schema 1 (Zstandard or uncompressed) and checks both SHA-256 checksums. Other versions are rejected with a clear message.
- Exports mesh vertices, triangles, saved normals, per-corner UVs, object names, position, rotation, size, pivots, groups and hierarchy, object colors, per-face colors, materials and RGBA textures.
- Textures are written as PNG at their original resolution with straight alpha and referenced from the FBX by relative path.
- Real 3D preview with orbit, pan, zoom, automatic framing, Wireframe and Reset Camera. Model information comes from the file.
- Background conversion with nine progress steps, cancel, elapsed time and error messages. Output is verified after writing. A failed or cancelled run leaves no output.
- Asks before replacing an earlier export. Never modifies the source project.
- Six languages: 한국어, 简体中文, 日本語, English, Español, Français.

## 3. Download

Download the latest `PolyPop-Converter-vX.Y.Z-Windows-x64.zip` from the [Releases page](../../releases/latest). The release also lists `SHA256SUMS.txt` so you can check the download.

## 4. System Requirements

- Windows 10 or Windows 11, 64-bit
- About 400 MB of free disk space for the program
- No internet connection and no other software are needed to convert
- Blender is not required. Use Blender (or any FBX importer) only to open the result

## 5. Installation

1. Download the ZIP and, if you like, compare its SHA-256 with `SHA256SUMS.txt` (`Get-FileHash .\file.zip`).
2. Extract the ZIP to any folder.
3. Run `PolyPopConverter.exe`. There is no installer.
4. The program is not code-signed. Windows SmartScreen may show "Windows protected your PC". Choose "More info" and "Run anyway" if you downloaded it from the official Releases page.

## 6. Quick Start

1. Start `PolyPopConverter.exe`.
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
| File Name | Project name | Name of the `.fbx` and its folder. Invalid Windows characters are replaced. |
| Scale | 1 | Multiplies positions. 1 keeps 1 stud = 1 FBX unit. |
| Up Axis / Forward Axis | Y / -Z | Fixed to the Roblox convention. Shown disabled. |
| Preserve Hierarchy | On | Groups become parent nodes. |
| Preserve Pivot | On | Each object pivot is stored as the FBX rotation pivot. Geometry does not move. |
| Export Normals | On | Writes the saved corner normals. |
| Export UV | On | Writes per-corner UV coordinates (V flipped once for FBX). |
| Export Materials | On | One material per object with color and transparency, plus per-face vertex colors. |
| Export Textures | On | Writes PNG files into `Textures/` and links them to materials. |
| Triangulate | On | Always on. Shown disabled. |
| Embed Textures | Off | Not available in v0.0.1. Shown disabled. |
| Texture Format / Resolution | PNG / Original | Fixed. |

Output layout: `ProjectName/ProjectName.fbx`, `ProjectName/Textures/Material_001.png` ..., `ProjectName/conversion_report.json`.

## 8. Supported Languages

Korean, Simplified Chinese, Japanese, English, Spanish and French. On first start the Windows display language is used when supported, otherwise English. Change it in Settings; it applies immediately and is saved on your computer.

## 9. Known Limitations

- Only `.polypop` format 1 with schema 1 is supported. Other versions are rejected.
- Axes (Y up, -Z forward), PNG textures and original resolution are fixed. Triangulate is always on. Embed Textures is not available.
- Erase-baseline textures stay in the project and are not exported as images.
- Blender converts FBX vertex colors from sRGB to linear when importing, so they can look darker there. The FBX stores the original values.
- The program is not code-signed (see Installation).
- The 3D preview shows object colors and textures but not per-face colors.

## 10. Troubleshooting

- **"Unsupported file format version"**: The file was made by a different PolyPop! format version. Only version 1 is supported.
- **"The file is damaged" or checksum errors**: The file was changed or cut off. Export the project again from PolyPop!.
- **Textures are missing in Blender**: Keep the `Textures` folder next to the FBX and do not rename the PNG files.
- **The 3D preview is empty or black**: Update your graphics driver. The preview needs WebGL.
- **Windows SmartScreen warning**: The program is unsigned. See Installation.

## 11. Bug Reports

Please open an [issue](../../issues) and include the program version, what you did, the message shown and, if you can, `conversion_report.json`. Do not attach private projects unless you are happy to share them.

## 12. License & Third-party Notices

Copyright (c) PolyPop!. All rights reserved. The converter source code is not published. Third-party components are listed in `THIRD_PARTY_NOTICES.txt`.
