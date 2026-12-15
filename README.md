[⬅️ back to top repo](https://github.com/laplamgor/kantai3d)

# Kantai3D Patch Metadata & Depth Maps Archive

> **Notice (v5.0+):** Manual depth map contributions are **deprecated**.
> AI-generated **16-bit depth maps** created with **Apple Depth Pro 2** via [kantai3d-depth-gen](https://github.com/laplamgor/kantai3d-depth-gen) now far surpass hand-drawn depth maps in quality and cover virtually all ship CGs.
>
> Since Kantai3D v5.0, the primary active file in this repository is [`metadata2.md`](./metadata2.md), which provides the unified runtime patch definition (Perspective 3D shader, semi-transparent cliff blending, interactive jiggle physics, and per-CG 3D toggle) shared across the Chrome extension, poi plugin, and GotoBrowser. Legacy hand-drawn maps in `source/` are kept only as an archive.

Does not contain any original game content of Kancolle.

Does not include the AI-generated depth maps used by Kantai3D v5.0.

# Depth Map Format

All depth maps are in PNG format with RGB channels and 24-bit color depth. The depth map file does not contain any original game image data.

## v5.0 Format (16-bit AI depth maps from Apple Depth Pro 2)

- **RED channel (`0–255`)**: High byte of the 16-bit depth value.
- **GREEN channel (`0–255`)**: Low byte of the 16-bit depth value (`depth16 = R * 256 + G`, normalized to `0..1`; higher = closer to camera).
- **BLUE channel (`0–255`)**: Jiggle strength data (damping & springiness; `0` = stationary). Sampled on a 10px × 10px vertex grid in Kantai3D, with interactive cursor brush/drag support in v5.0.

<details>
<summary>Legacy v1–v4 hand-drawn format (Deprecated)</summary>

In the older hand-drawn format stored under `source/`:
- **RED channel (`0–255`)**: 8-bit depth value (`127–128` near the focal/pivot plane).
- **GREEN channel (`0–255`)**: Layering mask ID (`#0–#255`, editor-only).
- **BLUE channel (`0–255`)**: Jiggle strength (`1–5` avoided).

</details>

# ~~Downloading via jsdelivr CDN~~ (Deprecated Archive)

Legacy archived custom depth maps under `source/` remain accessible via jsdelivr CDN:

`https://cdn.jsdelivr.net/gh/laplamgor/kantai3d-depth-maps@master/source/0412/0412_7506_xjsgvmgfleuu_v45.png`

# ~~Progress Updates~~ (Deprecated)

Legacy custom ship list tracker (no longer actively updated since AI Depth Pro 2 maps cover all CGs):

https://github.com/users/laplamgor/projects/3/views/1
