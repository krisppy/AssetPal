![AssetPal Banner](artworks/assetpal-banner.png)

# AssetPal (`v1.0.0`)

**Local-first 3D asset library and multi-DCC bridge by KP Labs.**

Browse PBR texture sets, HDRIs, 3D meshes, and native `.blend` libraries with instant SQLite FTS5 search, interactive 3D inspection, a built-in Poly Haven CC0 browser, a zero-dependency local AI MCP server, and live one-click bridges to **all 5 major DCCs**:

- **Blender** (`4.2 – 5.3+`) — Extension `.zip` with Explorer-thumbnail save pass
- **Autodesk Maya** (`2022 – 2027+`) — Plug-in Manager (`initializePlugin()`) & Script Editor, Arnold `aiStandardSurface` / `aiSkyDomeLight`
- **Cinema 4D** (`R25 – 2027+`) — Native `.pyp` plugin (registered Maxon Plugin ID `1076754`), Redshift-ready out of the box
- **SideFX Houdini** (`19.5 – 21+`) — Native Qt bridge dialog with minimize/close window controls
- **Autodesk 3ds Max** (`2022 – 2027+`) — Native Qt bridge dialog (`PhysicalMaterial`, `Normal_Bump`, HDRI environment)

> **Get AssetPal:** Commercial Windows installer (`.exe` / `.msi`) + all 5 DCC bridges & local MCP server included in one Unified Edition.
> - **Gumroad:** **[Get AssetPal on Gumroad](https://pkrisppy.gumroad.com/l/hqkxok)**
> - **Superhive:** *(link coming soon)*
>
> *This repository is the official showcase, documentation, and release-check hub for AssetPal. No source code or paid installer binaries are hosted here.*

---

## Screenshots

| Library Browser | Inspector & 3D Preview |
| :---: | :---: |
| ![AssetPal Library](artworks/assetpal_screenshot_01.png) | ![AssetPal Inspector](artworks/assetpal_screenshot_02.png) |

| Poly Haven CC0 Browser | Settings & DCC Setup |
| :---: | :---: |
| ![AssetPal Poly Haven](artworks/assetpal_screenshot_03.png) | ![AssetPal Settings](artworks/assetpal_screenshot_04.png) |

![AssetPal Overview](artworks/Local_3D_Asset_Manager_Overview.png)

---

## Key Highlights

- **Fast Local Indexing:** High-speed Rust scanner + SQLite FTS5 full-text search across names, paths, and custom tags (`/` shortcut).
- **Smart PBR Detection & Grouping:** Automatically groups `base_color`, `roughness`, `gloss`, `metallic`, `normal_gl`, `normal_dx`, `displacement`, `ao`, `emission`, `opacity`, and `orm` maps.
- **True-to-Life Thumbnails:** Pure-Rust `384×288` cache (`PNG`, `JPG`, `WEBP`, `BMP`, `TGA`, `TIFF`, `HDR`, and float32 `EXR`), headless Blender studio renders for `.blend` / meshes, and an **Explorer-thumbnail save pass** so Windows File Explorer shows real lit `.blend` thumbnails.
- **Interactive 3D Inspector:** Three.js viewport with `ACESFilmicToneMapping`, `Sphere` / `Cube` / `Plane`, UV tiling (`1x–6x`), wireframe, channel isolation, `normal_dx` Y-flip, HDRI and `.glb` preview.
- **Live HDRI Controls:** Adjust HDRI **Strength** (`0.1–5.0`) and **Rotation Z** (`0°–360°`) straight from AssetPal while connected to your DCC.
- **Built-in Poly Haven CC0 Browser:** Search, pick `1K` / `2K` / `4K`, and download HDRIs, PBR textures, and 3D models directly into your library.
- **Local AI MCP Server:** Zero-dependency Python `stdlib` server over JSON-RPC 2.0 `stdio` (`list_sources`, `search_assets`, `get_asset_details`, `check_dcc_bridge`, `send_asset_to_blender`).
- **Always-on-Top Pin & Built-in Update Check:** Float AssetPal over your viewport and get subtle bottom-right notifications when a new release is available.

---

## Quick DCC Setup Summary

All 5 bridges listen on `http://127.0.0.1:47821` and use **pure Python standard library** (zero `pip install` required). See the full guide in [`doc/AssetPal_v1.0.0_User_Manual.md`](doc/AssetPal_v1.0.0_User_Manual.md).

![AssetPal Blender Bridge](artworks/assetpal_blender_bridge.png)

| DCC | How to Launch |
| --- | --- |
| **Blender (`4.2 – 5.3+`)** | **Edit → Preferences → Extensions → Install from Disk…** → `dcc/AssetPal-Bridge-v1.0.0.zip` → `N` Panel → **AssetPal** |
| **Maya (`2022 – 2027+`)** | Load `dcc/maya/assetpal_maya_bridge.py` via **Plug-in Manager** (supports Auto-load) or import & call `show_panel()` |
| **Cinema 4D (`R25 – 2027+`)** | Add `dcc/c4d` in **Preferences → Plugins** → restart → **Extensions → AssetPal Bridge** (`PLUGIN_ID: 1076754`) |
| **Houdini (`19.5 – 21+`)** | Import `dcc/houdini/assetpal_houdini_bridge.py` in Python Shell / Shelf Tool and call `show_panel()` |
| **3ds Max (`2022 – 2027+`)** | Import `dcc/max/assetpal_max_bridge.py` via Scripting Listener / startup script and call `show_panel()` |

---

## System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Installers:** NSIS Setup (`.exe`) and MSI Installer (`.msi`)
- **Optional:** Blender 4.2+ installed locally for automatic headless `.blend` / mesh studio thumbnails

---

## Changelog

### `v1.1.0` (2026-12-29) — Google Filament PBR Preview Engine
- **New default 3D viewer powered by Google Filament `v1.82.0` (Web/WASM)** with real IBL lighting, improved metallic/leather/normal response, and full `gltfio` support (external `.bin` & texture resolution).
- **2 built-in Studio IBL presets (`LR` Lightroom / `GRG` Parking Garage)** with instant switching.
- **Look-dev controls:** Background toggle (`SKY` / `BG` dark Cinema Slate `#03080a`), tone-mapper switcher (`ACES` / `Filmic` / `Reinhard` / `Linear`), optional auto-spin turntable toggle, EV exposure slider, UV tiling slider, and PBR channel isolation (`Final` / `Base` / `Rough` / `Metal` / `Norm`).
- **`3JS | FLM` engine toggle** in the Inspector preview header (persisted; raw `.hdr`/`.exr` domes automatically use Three.js).
- Improved large 16-bit PNG decoding with mipmaps for fast, alias-free material previews.

### `v1.0.0` (2026-12-22) — Initial Unified Release
- Unified Windows release with **all 5 DCC bridges** (Blender, Maya, Cinema 4D, Houdini, 3ds Max) included.
- Live-verified across **Blender 5.3**, **Cinema 4D + Redshift**, **Houdini**, **Maya 2027 (Arnold)**, and **3ds Max 2027**.
- Registered official Maxon Plugin ID **`1076754`** (`AssetPalBridge`) for Cinema 4D.
- Added Maya `defaultLightSet` + `lightLinker1` linking for `aiSkyDomeLight` and Plug-in Manager (`initializePlugin()` / `uninitializePlugin()`) support.
- Added native minimize & close window buttons to Houdini and 3ds Max Qt bridge dialogs.
- Added bottom-right version badge (`v1.0.0`) with silent GitHub Releases update check.
- Bundled Poly Haven CC0 Browser, Explorer-thumbnail save pass, and zero-dependency local AI MCP server.

---

**Publisher:** KP Labs (`krisppy`) · © 2026 All rights reserved.
