# AssetPal v1.0.0 — User Manual & Architecture Guide

**Publisher:** KP Labs  
**Edition:** Unified Edition (v1.0.0) — All 5 DCC Bridges + Local MCP Server + Built-in Poly Haven CC0 Browser  
**Platform:** Windows (x64) · NSIS Setup (`.exe`) & MSI Installer (`.msi`)  
**Stack:** Tauri v2 (Rust) · React 19 · TypeScript · Three.js · SQLite FTS5

---

## 1. What Is AssetPal?

**AssetPal** is a fast, local-first 3D asset library and manager designed for artists who work with large collections of PBR texture sets, HDRIs, 3D meshes, and native DCC files (such as `.blend`).

Unlike cloud-locked asset managers or complex watch-folder tools, AssetPal indexes your existing folders directly on disk using a high-speed Rust scanner and SQLite FTS5 full-text search, previews assets interactively in 2D and 3D (Three.js), browses and downloads free CC0 assets from **Poly Haven**, and sends materials, HDRIs, and models directly into your open 3D app over a lightweight localhost bridge (`127.0.0.1:47821`).

### Key Highlights (Unified Edition)
- **One Edition, All 5 DCC Bridges Included:** Blender (4.2–5.3+), Autodesk Maya (2022–2026+), Cinema 4D (R25–2026+), SideFX Houdini (19.5–21+), and Autodesk 3ds Max (2022–2026+).
- **Zero External Python Dependencies:** All 5 DCC bridges and the local AI MCP server use pure Python standard library (`stdlib`) — no `pip install` required.
- **Built-in Poly Haven CC0 Browser:** Search, pick resolution (`1K` / `2K` / `4K`), and download HDRIs, PBR Textures, and 3D Models directly into your local library.
- **Smart PBR Detection & Grouping:** Automatically groups texture maps (`base_color`, `roughness`, `gloss`, `metallic`, `normal_gl`, `normal_dx`, `displacement`, `ao`, `emission`, `opacity`, `orm`), strips resolution/UDIM tags, and flags DirectX vs. OpenGL normals.
- **True-to-Life Thumbnails:**
  - Pure-Rust generator (`384×288` PNG cache) supporting `PNG`, `JPG`, `WEBP`, `BMP`, `TGA`, `TIFF`, `HDR`, and high-memory float32 **`EXR`** (`4 GiB` decode limit for 8K–16K HDRIs).
  - Automatic headless Blender studio thumbnail rendering for `.blend` files and 3D meshes (with 3-point Cinema Slate lighting when no scene lights/HDRI exist).
  - **Explorer-Thumbnail Save Pass:** Exporting a `.blend` from Blender via AssetPal Bridge renders a real `128×128` RGBA thumbnail straight into the `.blend` `TEST` block so **Windows File Explorer** displays the real lit object.
- **Live 3D Inspector:** Interactive Three.js viewport with `OrbitControls`, `ACESFilmicToneMapping`, `Sphere` / `Cube` / `Plane` preview meshes, UV tiling (`1x–6x`), wireframe toggle, channel isolation, `normal_dx` Y-flip, `RGBELoader`, `EXRLoader`, and `GLTFLoader`.
- **Live HDRI Controls:** Adjust HDRI **Strength (`0.1–5.0`)** and **Rotation Z (`0°–360°`)** right from AssetPal's Inspector while connected to your DCC.
- **Always-on-Top Pin:** Toggle the **Pin** icon in the top bar to float AssetPal over your 3D viewport (persisted across restarts).
- **Local AI MCP Server:** Read-only SQLite FTS5 search and one-click DCC bridge actions over JSON-RPC 2.0 `stdio` for Claude Desktop, Cursor, or Antigravity.

---

## 2. Installing AssetPal (Windows)

1. Run **`AssetPal_1.0.0_x64-setup.exe`** (or `AssetPal_1.0.0_x64_en-US.msi`).
2. If upgrading from an earlier build, keep **Uninstall before installing** selected — leave **Delete application data** unchecked to preserve your existing database, tags, favorites, and thumbnail cache.
3. Launch **AssetPal** from your Start Menu or Desktop shortcut.

Your library database and cached thumbnails are stored locally at:
```text
%APPDATA%\com.kplabs.assetpal\
├── assetpal.db
└── thumbnails\
```

---

## 3. Adding & Scanning Local Asset Folders

1. Click **Add Folder** in the **Sources** section of the left sidebar.
2. Select a folder on your drive.
3. Choose the **Smart Category** that best matches the folder:
   - **`MIXED`** — General folders containing textures, HDRIs, meshes, or `.blend` files (automatically skips `models/**/textures/` clutter).
   - **`HDRI`** — Dedicated `.hdr` / `.exr` sky and studio lighting packs (ignores preview JPGs/PNGs).
   - **`TEXTURES`** — PBR texture sets and standalone texture images.
   - **`MODELS`** — Standalone mesh files (`.glb`, `.gltf`, `.fbx`, `.obj`, `.usd`, `.abc`).
   - **`DCC`** — Native 3D application files (use **`DCC`** for `.blend` libraries!).
4. Click **Add & Scan**. AssetPal scans incrementally (tracking file size and modification time) and automatically generates thumbnails in the background with a live bottom-right progress bar.
5. **Auto-Resume:** If you close AssetPal before all thumbnails finish generating, it automatically resumes where it left off on the next launch.
6. **Manual Regenerate:** Select any asset in the grid and click the **↻ Regenerate** icon in the Inspector preview header to rebuild its thumbnail on demand.

---

## 4. Searching, Tagging & Inspecting Assets

- **Instant Search (`/` shortcut):** Press `/` anywhere to focus the FTS5 search bar. Searches asset names, tags, and file paths.
- **Card Size Slider:** Adjust thumbnail grid density smoothly between `140px` and `280px`.
- **Categories & Favorites:** Filter by `All Assets`, `Favorites`, `PBR Sets`, `Meshes`, `HDRIs`, `DCC Files`, or `Textures`.
- **Tags:** Select an asset and add/remove custom tags in the Inspector panel.
- **2D / 3D Preview Toggle:** Switch to `3D` in the Inspector to inspect PBR sets on a `Sphere`, `Cube`, or `Plane` with live UV tiling, wireframe, and map channel isolation, or inspect HDRIs and `.glb` meshes interactively.

---

## 5. Built-in Poly Haven CC0 Browser

1. Click **Poly Haven** under **Online CC0** in the left sidebar.
2. Switch between **HDRIs**, **Textures**, and **Models**.
3. Choose your preferred resolution (**`1K`**, **`2K`**, or **`4K`**).
4. Click **Choose Folder** to set your root download directory (remembered across sessions).
   - Pick a clean root folder such as `F:\3D Resources\Assets\AssetPal Poly Haven` — AssetPal automatically creates `hdris/`, `textures/`, and `models/` subfolders inside it.
5. Click **Download**. AssetPal downloads the asset, auto-registers/scans the **Poly Haven** source in your sidebar, and generates its thumbnail automatically.

---

## 6. Settings & DCC Setup Modal

Click the **⚙ Gear Icon** in the top-left header next to **AssetPal** to open **Settings & DCC Setup**:
- **Detected Blender Executable:** Shows the auto-detected Blender path used for headless studio thumbnails (can be overridden with the `ASSETPAL_BLENDER_PATH` environment variable).
- **Bundled DCC Bridges (5 Included):** Displays the exact local path, quick launch instructions, and a **Copy Path** button for each bridge.
- **Local AI MCP Server:** Displays the ready-to-paste JSON snippet and a one-click **Copy MCP Config** button.

---

## 7. Connecting Your 3D Applications (`127.0.0.1:47821`)

All 5 bridges listen on `http://127.0.0.1:47821` with two endpoints:
- `GET /health` — Reports bridge status, DCC name, bridge version, and host version.
- `POST /action` — Executes `import_pbr_material`, `import_standalone_texture`, `setup_hdri`, `update_hdri_params`, or `import_model` safely on the DCC's main UI thread.

### Blender (4.2–5.3+)
1. Open **Edit → Preferences → Extensions → ▾ → Install from Disk...**
2. Select **`dcc/AssetPal-Bridge-v1.0.0.zip`** (bundled inside AssetPal's install directory).
3. Enable **AssetPal Bridge**, open the **3D Viewport Sidebar (`N`) → AssetPal** tab, and click **Start Bridge**.
4. **Export to Library:** Select your object(s), pick your AssetPal library folder, enter a name, choose **`GLB`** or **`BLEND`** (toggle **Pack Textures** on if desired), and click **Save Selected to Library**.
   - `.blend` exports automatically run a headless **Explorer-thumbnail save pass** that renders a real `128×128` lit thumbnail into the `.blend` `TEST` block so both **Windows File Explorer** and **AssetPal** display your asset properly.
   - Prefers your active scene camera when framing the thumbnail; falls back to an auto-framed 3/4 camera if no camera exists.

### Autodesk Maya (2022–2026+)
In Maya's **Script Editor (Python)**:
```python
import sys
sys.path.append(r"<AssetPalInstallDir>\dcc\maya")
import assetpal_maya_bridge
assetpal_maya_bridge.show_panel()
```
Supports `aiStandardSurface` / `standardSurface` / `blinn`, `aiSkyDomeLight` for HDRIs, and safe `executeDeferred` main-thread execution.

### Cinema 4D (R25–2027+)
1. Open **Edit → Preferences → Plugins → Add Folder...** and select **`<AssetPalInstallDir>\dcc\c4d`**.
2. Restart Cinema 4D and launch **Extensions → AssetPal Bridge** (registered via `assetpal_bridge.pyp`).
3. **Redshift Compatible Out of the Box:** Modern Cinema 4D + Redshift renders both AssetPal PBR materials (`BaseMaterial`) and HDRI sky domes (`Osky`) natively with **zero manual conversion required** (and the Inspector automatically updates to **`Cinema 4D Connected`** / **`Send to Cinema 4D`**).
   *(Alternatively, you can still open `dcc/c4d/assetpal_c4d_bridge.py` in **Extensions → Script Manager** and run `show_panel()`.)*

### SideFX Houdini (19.5–21+)
In Houdini's **Python Shell** or a **Shelf Tool**:
```python
import sys
sys.path.append(r"<AssetPalInstallDir>\dcc\houdini")
import assetpal_houdini_bridge
assetpal_houdini_bridge.show_panel()
```
Creates `principledshader` nodes in `/mat`, `envlight` (`AssetPal_HDRI`) in `/obj`, and `geo` nodes with `file`/`alembic`/`usdimport`/`gltf` loaders.

### Autodesk 3ds Max (2022–2026+)
Via **Scripting → Run Script** (or Python listener):
```python
import sys
sys.path.append(r"<AssetPalInstallDir>\dcc\max")
import assetpal_max_bridge
assetpal_max_bridge.show_panel()
```
Builds `PhysicalMaterial` with `Normal_Bump` (`flipgreen` for DirectX normals), configures `environmentMap` + `Output` RGB level for HDRIs, and imports models with `rt.importFile(..., #noPrompt)`.

---

## 8. Local AI MCP Server (`assetpal_mcp.py`)

Connect Claude Desktop, Cursor, or Antigravity to your local AssetPal library using **Settings → Copy MCP Config**:

```json
{
  "mcpServers": {
    "assetpal": {
      "command": "python",
      "args": ["<AssetPalInstallDir>\\mcp\\assetpal_mcp.py"]
    }
  }
}
```

### Exposed MCP Tools
1. `list_sources` — Lists linked library folders and categories.
2. `search_assets` — Fast read-only SQLite FTS5 search with optional category/tag filters.
3. `get_asset_details` — Returns full metadata, PBR map paths, colorspaces, and tags.
4. `check_dcc_bridge` — Pings `127.0.0.1:47821/health` to verify which DCC is connected.
5. `send_asset_to_blender` — Sends an asset directly to the active DCC bridge.

---

## 9. Troubleshooting

| Issue | Fix |
| --- | --- |
| Folder scan finds `0` assets | Check the source **Category**. `.blend` files require **`DCC`** or **`MIXED`** (not `MODELS`). |
| Poly Haven downloaded into `textures/textures/` | Choose a clean root folder (e.g. `AssetPal Poly Haven`), not the `textures` subfolder itself. |
| Exported `.blend` shows a generic icon or cube in Windows Explorer | Reinstall the latest `AssetPal-Bridge-v1.0.0.zip`, re-export, and press `F5` in Explorer. |
| Bridge shows **Bridge Offline** | Click **Start Bridge** inside your DCC panel, then click the bridge pill in AssetPal's top bar to refresh. |
| Headless `.blend`/mesh thumbnails don't generate | Confirm Blender 4.2+ is shown in **Settings & DCC Setup**, or set `ASSETPAL_BLENDER_PATH`. |
