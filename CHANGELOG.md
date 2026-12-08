# Changelog

## v0.0.2 - Cross-platform release

### Platforms
- **Supported:** Windows 10/11 x64 (zip), Linux x64 (AppImage), macOS Apple silicon arm64 (dmg, not notarized). Each was built, started, and converted a `.polypop` file with a non-ASCII name to FBX on a real build runner.
- **Experimental:** macOS Intel x64 (dmg) and Linux ARM64 (AppImage). Both were built but not run on a real device.
- macOS packages are not notarized by Apple. See the README for how to open them.

### Changed
- File names are normalized to Unicode NFC, so Korean, Chinese and Japanese names match on file systems that return decomposed names (for example macOS).
- The Windows executable is now `PolyPop Converter.exe` (it was `PolyPopConverter.exe`).
- Zstandard decompression uses the Node.js built-in on every platform. No extra decoder is shipped.
- Version number is 0.0.2.

### Known issues
- The "About" text in Settings still shows version 0.0.1 in this release.

## v0.0.1 - First public release

First release of PolyPop! Converter, a standalone Windows program that converts PolyPop! `.polypop` projects to FBX.

### Added
- `.polypop` to FBX conversion (binary FBX 7400), written directly by the converter. No Blender or other tool is needed to convert.
- Reads `.polypop` file format 1 with project schema 1 (Zstandard or uncompressed payload). Both SHA-256 checksums are verified. Other versions are rejected with a clear message.
- Exports mesh vertices, triangle indices, saved normals, per-corner UV mapping, object names, position, rotation, size, pivot, groups and hierarchy, object colors, per-face colors, materials and RGBA textures (PNG, original resolution).
- Output folder layout: `ProjectName/ProjectName.fbx`, `Textures/Material_001.png`, `conversion_report.json`.
- Drag and drop or Browse Files, real 3D preview (orbit, pan, zoom, automatic framing, wireframe, Reset Camera) and model information taken from the file.
- Nine progress steps, cancel, elapsed time, Open Output Folder and Convert Another File. Conversion runs in a background worker.
- Output is verified after writing (FBX read back, textures, vertex colors, source file unchanged). Failed or cancelled conversions leave no output.
- Overwrite confirmation before replacing an earlier export.
- Six languages: Korean, Simplified Chinese, Japanese, English, Spanish and French. The language follows Windows on first start and can be changed in Settings without a restart.

### Known limitations
- Up Axis (Y), Forward Axis (-Z), Texture Format (PNG) and Texture Resolution (Original) are fixed. Triangulate is always on and Embed Textures is not available. These controls are shown disabled.
- Only `.polypop` format 1 / schema 1 is supported.
- Erase-baseline textures are not exported as separate images.
- Blender converts FBX vertex colors from sRGB to linear when importing. The values stored in the FBX are the original values.
