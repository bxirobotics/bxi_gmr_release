<div align="center">

# GMR Optimizer

**Humanoid Motion Retargeting, Post-Processing, Simulation Preview & Frame-Level Trajectory Editor**

Self-contained Linux Desktop Web App · Bundled runtime, zero Conda or Python setup required

[中文](README.md) · [English](README.en.md) · [User Guide (ZH)](USER-GUIDE.md) · [AI Debugging Guide](AI-GUIDE.md) · [**Download Latest Release**](https://github.com/bxirobotics/bxi_gmr_release/releases/latest)

<br/>

<img src="docs/images/ui-editor-dark.png" alt="GMR Optimizer Motion Editor (Dark Mode)" width="100%" />

</div>

---

## Interface Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/ui-workspace-light.png" alt="Single-File Retargeting Workspace (Light Mode)" width="100%" />
      <sub><b>Single-File Workspace</b> · Low-glare Light Theme</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/ui-batch-dark.png" alt="Batch Queue Workspace (Dark Mode)" width="100%" />
      <sub><b>Batch Retargeting Queue</b> · Dark Mode</sub>
    </td>
  </tr>
</table>

---

## Highlights

- **Multi-Source Motion Input**: Auto-detects `HMR / FlowHMR SMPL-H (.npz / .bvh)`, `GVHMR (.pt)`, `AMASS / SMPL-X (.npz)`, `Xsens / Lafan1 / Nokov / SOMA (.bvh)`, and offline FBX files.
- **Curated Robot Assets**: Ships with **`ELF3 (With Hands)`**, **`ELF3 (No Hands)`**, and **`Unitree G1`**, paired with editable external IK configs (`config/ik_configs/`).
- **Frame-Level Motion Editor**: Native `robot_motion.pkl` & ELF3 `.npz` editing with crisp live playback, COM / support-polygon overlay, purple self-collision highlighting, spike smoothing, and one-click COM stabilization.
- **Modern Dual-Theme UI**: Streamlined Single-File, Batch, and Motion Editor views with instant Light / Dark switching and token-protected LAN mode.

| Bundled Robot | ID | DoF | Notes |
| :--- | :--- | :---: | :--- |
| **ELF3 (With Hands)** | `elf3` | 29 DoF | Default recommended model with hand collision avoidance |
| **ELF3 (No Hands)** | `elf3_no_hands` | 29 DoF | Lightweight handless variant for all ELF3 workflows |
| **Unitree G1** | `unitree_g1` | 29 DoF | Standard 29-DoF whole-body retargeting & preview |

---

## Quick Start

> **Requirements**: Linux `x86_64` (Ubuntu 22.04 recommended) · ~3 GB free disk space · Modern browser (Chrome / Chromium) · Desktop OpenGL for MuJoCo simulation windows.

### 1. Download & Verify

Download `GMR-Optimizer-linux-x86_64.tar.gz` and `GMR-Optimizer-linux-x86_64.tar.gz.sha256` from [Releases](https://github.com/bxirobotics/bxi_gmr_release/releases/latest):

```bash
sha256sum -c GMR-Optimizer-linux-x86_64.tar.gz.sha256
```

### 2. Extract & Launch

```bash
tar -xzf GMR-Optimizer-linux-x86_64.tar.gz
cd GMR-Optimizer-Protected-linux-x86_64-20261221
./GMR-Optimizer
```

The first launch initializes the bundled runtime and opens GMR Web automatically. Do not move the extracted directory afterward; to relocate, re-extract the original archive at the target path.

<details>
<summary><b>Launchers, LAN Mode, IK Tuning & SMPL-X Setup</b></summary>

#### Launchers
- `./GMR-Optimizer` — Start local Web UI (`127.0.0.1:7870`)
- `./GMR-Optimizer --lan` — Start in LAN mode with a token-authenticated URL
- `./Stop-GMR-Optimizer` — Stop the running service
- `./Open-User-Data` — Open jobs, logs, and database directory (defaults to `user_data/`; override before first launch via `GMR_PORTABLE_DATA_DIR`)

#### Editable IK Configurations
Editable IK JSON files live in `config/ik_configs/`. Changes apply immediately to newly submitted jobs without restarting; deleting an external file falls back to the embedded default.

#### SMPL-X Model (Optional)
Due to licensing terms, `SMPLX_NEUTRAL.npz` is not bundled. BVH, FlowHMR, PKL/NPZ editing, post-processing, and simulation work out of the box. For SMPL-X / AMASS / GVHMR inputs, install your licensed model via:

```bash
./Install-SMPLX-Model /path/to/SMPLX_NEUTRAL.npz
```

</details>

---

## Changelog

### `v2026.12.21`
- **Redesigned UI & Dark Mode**: Rebuilt single-file and batch workspaces with a refined low-glare layout and instant Light / Dark theme toggle.
- **Motion Editor Upgrades**: High-clarity playback rendering, improved SONIC / RGMT orientation & joint-order handling, COM stabilization, and self-collision overlay.
- **FlowHMR Support**: Added dedicated `BVH FlowHMR (SMPL-H)` input support and automatic upright-stance global height compensation to eliminate floating offsets.
- **Performance & Curated Assets**: Bundled core IK, post-processing, and editor performance improvements; curated robot assets to `ELF3 (With Hands)`, `ELF3 (No Hands)`, and `Unitree G1`.
