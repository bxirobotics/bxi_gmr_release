# GMR Optimizer Demo

[中文](README.md) | [English](README.en.md)

GMR Optimizer is a Linux desktop Web tool for robot motion retargeting, post-processing, simulation preview, and trajectory editing. The release package includes its runtime environment, so customers do not need to install Conda or Python separately.

Before using an AI assistant to import files, troubleshoot problems, or adjust IK weights, ask it to read the [AI operation and debugging guide](AI-GUIDE.md).

First-time users can follow the [complete user tutorial (Chinese)](USER-GUIDE.md), which explains all four pages and their common controls.

## Download

Download the latest version from the [Releases](https://github.com/bxirobotics/bxi_gmr_release/releases) page:

- `GMR-Optimizer-linux-x86_64.tar.gz`: application package
- `GMR-Optimizer-linux-x86_64.tar.gz.sha256`: SHA256 checksum file

Verify the download:

```bash
sha256sum -c GMR-Optimizer-linux-x86_64.tar.gz.sha256
```

## System Requirements

- Linux x86_64; Ubuntu 22.04 is recommended
- Approximately 3 GB of free disk space for extraction and task data
- Chromium, Chrome, or another modern browser
- A desktop display and OpenGL environment for MuJoCo simulation windows

## Quick Start

```bash
tar -xzf GMR-Optimizer-linux-x86_64.tar.gz
cd GMR-Optimizer-Protected-linux-x86_64-20260902
./GMR-Optimizer
```

On first launch, the application prepares its bundled runtime environment and then opens GMR Web automatically. Do not move the extracted directory after the first launch. To relocate the application, extract the original archive again at the new location.

Main launchers:

- `GMR-Optimizer`: start GMR Web
- `Stop-GMR-Optimizer`: stop GMR Web
- `Open-User-Data`: open the directory containing tasks, logs, and the database
- `Install-SMPLX-Model`: install a customer-licensed SMPL-X model

## Editing IK Configurations

Editable IK JSON files are located in `config/ik_configs/` inside the extracted directory. After changing retargeting targets, weights, or constraints, submit a new conversion task. Recompilation and service restart are not required.

Back up the original JSON file before editing it. The application also contains embedded default configurations. An external JSON file always takes priority; if an external JSON file is deleted, that configuration falls back to its embedded default.

Start in LAN mode:

```bash
./GMR-Optimizer --lan
```

The terminal displays a URL containing an access token. Do not share this URL with untrusted devices.

## SMPL-X Model

Due to model licensing restrictions, the release package does not include `SMPLX_NEUTRAL.npz`. Features that do not depend on SMPL-X, including BVH conversion, PKL/NPZ editing, post-processing, and simulation, can be used without this model.

To process SMPL-X, AMASS, or GVHMR input, obtain the model under the appropriate license and run:

```bash
./Install-SMPLX-Model /path/to/SMPLX_NEUTRAL.npz
```

## Data Location

Tasks, logs, and the database are stored in `user_data/` by default. Do not manually modify `app/` or `runtime_env/`. The editable `config/ik_configs/` directory is the exception.

To store user data on another disk, set the following before the first launch:

```bash
export GMR_PORTABLE_DATA_DIR=/path/to/gmr-data
./GMR-Optimizer
```

## Current Version

`v2026.09.04` fixes an issue where batch processing submitted only the first file. All files in a batch can now create tasks in sequence, and temporary upload data is removed after submission completes.
