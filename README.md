# GAIA Plugins

Public distribution repository for GAIA desktop GIS engine plugins (`qgis`, `research`, `whitebox`) and their signed/checksummed release index (`plugins-index.json`).

## Online Plugin Index

- **Latest release index**: `https://github.com/liujiayuGIS/gaia-plugin/releases/latest/download/plugins-index.json`
- **v0.7.0 release index**: `https://github.com/liujiayuGIS/gaia-plugin/releases/download/v0.7.0/plugins-index.json`

## Supported Platforms

| Engine | macOS ARM64 (`darwin/arm64`) | Windows x64 (`win32/x64`) |
|---|---|---|
| QGIS (`qgis`) | `GAIA-qgis-<version>-darwin-arm64.tar.zst` | `GAIA-qgis-<version>-win32-x64.tar.zst` |
| Scientific / PySAL (`research`) | `GAIA-research-<version>-darwin-arm64.tar.zst` | `GAIA-research-<version>-win32-x64.tar.zst` |
| WhiteboxTools (`whitebox`) | `GAIA-whitebox-<version>-darwin-arm64.tar.zst` | `GAIA-whitebox-<version>-win32-x64.tar.zst` |

Each `.tar.zst` archive is paired with a `.tar.zst.json` manifest containing its SHA-256 checksum, compressed/extracted byte counts, and ABI metadata for offline import verification.
