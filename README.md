<div align="center">

# FiftyOne

**The open-source tool for building high-quality datasets and visual AI models**

[![Version](https://img.shields.io/badge/version-1.23.0-ff6d04)](https://github.com/jamalsherazi07-commits/fiftyone)
[![Python](https://img.shields.io/badge/python-3.10%20--%203.13-blue)](https://www.python.org/)
[![Frontend](https://img.shields.io/badge/app-React%20%7C%20Vite%20%7C%20Relay-61dafb)](./app)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](./LICENSE)

[Overview](#overview) •
[Features](#key-features) •
[Repository Structure](#repository-structure) •
[Prerequisites](#prerequisites) •
[Building from Source](#building-from-source) •
[Usage](#usage) •
[Windows Notes](#windows-troubleshooting-notes) •
[License](#upstream-attribution--license)

</div>

---

## Overview

This repository contains **FiftyOne `v1.23.0`** (based on upstream [`voxel51/fiftyone`](https://github.com/voxel51/fiftyone) at commit `39b19ec`), along with verified source build instructions for Windows (PowerShell), macOS, and Linux.

FiftyOne is a Python SDK, CLI, and React web application for curating visual datasets, visualizing annotations and model predictions, exploring embeddings, evaluating model performance, and automating data workflows.

## Key Features

- **Multi-modal Dataset Exploration**: Inspect images, videos, 3D point clouds, grouped multi-view scenes, and multimodal/MCAP datasets in an interactive App.
- **Native 2D & 3D Annotation**: Create, edit, and QA labels directly inside the App using configurable label schemas.
- **Model Evaluation & Error Analysis**: Compute classification, detection, and segmentation metrics, inspect false positives/negatives, and slice datasets with powerful view expressions.
- **Embeddings & Data Curation (`fiftyone-brain`)**: Visualize high-dimensional embeddings, identify duplicates, outliers, and likely annotation mistakes.
- **Extensible Plugin System**: Build custom Python operators and React panels under [`plugins/`](./plugins) and [`app/`](./app).
- **Flexible Database Backend**: Ships with embedded MongoDB via `fiftyone-db` by default, or connects to an existing MongoDB deployment.

## Repository Structure

| Path | Description |
| --- | --- |
| `fiftyone/` | Core Python SDK, CLI (`fiftyone`), Starlette/GraphQL server, Zoo, and utilities |
| `app/` | React / TypeScript / Relay / Vite monorepo for the FiftyOne App frontend |
| `plugins/` | Built-in Python plugins (e.g., `label_schemas`) |
| `package/` | Packaging helpers and distribution assets |
| `requirements/` | Pinned development, testing, docs, and extra dependency lists |
| `schemas/` | Shared data and configuration schemas |
| `tests/` | Python unit, integration, and isolated test suites |
| `e2e-pw/` | Playwright end-to-end tests for the FiftyOne App |
| `docs/` | Sphinx documentation sources, tutorials, and recipes |
| `tools/` | Developer and repository maintenance utilities |

## Prerequisites

- **Python**: `3.10` – `3.13` (64-bit; tested with Python `3.12.10` on Windows)
- **Node.js**: `22+` (used to build the frontend App)
- **Yarn**: `4.17.1` (managed via `corepack` to match `app/package.json`)
- **Git**: for cloning and managing source updates
- **FFmpeg** *(optional)*: required only when working with video datasets

## Quick Start (Pre-built Package)

If you just want to use FiftyOne without building the frontend from source:

```bash
pip install fiftyone
```

## Building from Source

### Windows (PowerShell) — Verified Source Build

1. **Clone this repository**:

   ```powershell
   git clone https://github.com/jamalsherazi07-commits/fiftyone.git
   cd fiftyone
   ```

2. **Enable Yarn `4.17.1` via Corepack (no Admin required)**:

   ```powershell
   npm install -g corepack
   corepack enable --install-directory "$env:APPDATA\npm" yarn
   $env:COREPACK_ENABLE_DOWNLOAD_PROMPT = "0"
   $env:COREPACK_NPM_REGISTRY = "https://registry.npmjs.org"
   Push-Location app
   corepack prepare yarn@4.17.1 --activate
   yarn --version   # should output 4.17.1
   Pop-Location
   ```

3. **Install dependencies and build the FiftyOne App frontend**:

   ```powershell
   Push-Location app
   yarn install
   yarn relay-compiler
   $env:NODE_OPTIONS = "--max-old-space-size=8192"
   yarn workspace @fiftyone/app exec vite build
   Pop-Location

   # Copy compiled bundle into the Python server static directory
   if (Test-Path fiftyone\server\static) {
       Remove-Item -Recurse -Force fiftyone\server\static
   }
   Copy-Item -Recurse app\packages\app\dist fiftyone\server\static
   ```

4. **Create a Python virtual environment, build the wheel, and install**:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install --upgrade pip setuptools wheel build
   .\.venv\Scripts\python.exe -m build --wheel --no-isolation .
   .\.venv\Scripts\python.exe -m pip install dist\fiftyone-1.23.0-py3-none-any.whl
   ```

5. **Verify the installation**:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   fiftyone --version
   ```

### macOS / Linux

```bash
git clone https://github.com/jamalsherazi07-commits/fiftyone.git
cd fiftyone

# Standard source install (builds App + installs Python package)
bash install.sh

# Developer install (adds dev/test tools and pre-commit hooks)
bash install.sh -d
```

You can also use the provided [`Makefile`](./Makefile) targets:

```bash
make app      # Build the frontend App
make python   # Build the frontend App and Python wheel/sdist
```

## Usage

### Python SDK

```python
import fiftyone as fo
import fiftyone.zoo as foz

# Create a dataset manually
dataset = fo.Dataset("my-dataset")
dataset.add_sample(fo.Sample(filepath="path/to/image.jpg"))
print(len(dataset))

# Or load the quickstart Zoo dataset and launch the App
quickstart = foz.load_zoo_dataset("quickstart")
session = fo.launch_app(quickstart)
session.wait()
```

### CLI

```bash
fiftyone --version
fiftyone datasets list
fiftyone plugins list
fiftyone app launch
```

### Frontend App Development

```bash
cd app
yarn dev        # Start Vite dev server with hot reload (port 5173)
yarn dev:py     # Start backend server configured for local dev origin
yarn dev:wpy    # Run both client dev server and backend together
yarn test       # Run Vitest unit tests
```

## Windows Troubleshooting Notes

<details>
<summary>Common Windows build & runtime details</summary>

- **Corepack permissions**: Pass `--install-directory "$env:APPDATA\npm"` to `corepack enable` so it does not try to write into `C:\Program Files\nodejs` without Administrator privileges.
- **Avoid `yarn build:win32` on modern Node**: On Windows with Node `20.12+` / `26.x`, `yarn check:strict` spawns `yarn.cmd` without `shell: true` (`EINVAL`), and `robocopy` returns exit code `1` on successful copies. Running `yarn relay-compiler`, `vite build`, and `Copy-Item` directly (as shown above) avoids both issues cleanly.
- **Namespace-package shadowing with `-e` editable installs**: Because `fiftyone-brain` and `fiftyone-db` install subpackages under `site-packages/fiftyone/` without an `__init__.py`, setuptools' strict PEP-660 editable finder can be shadowed by `PathFinder`. Installing the built wheel (or `pip install .`) merges `fiftyone/` cleanly alongside `fiftyone-brain` and `fiftyone-db`.
- **Windows Smart App Control / Application Control**: Strict policies may block newly released unsigned `.pyd` extensions in third-party wheels (for example, `scikit-learn==1.10.0`'s `_argkmin` DLL — pinning `scikit-learn==1.7.2` satisfies `fiftyone`'s `scikit-learn<2` requirement and resolves it — or `python-neo-lzf`'s `lzf.cp312-win_amd64.pyd` when importing `fiftyone.server.app` via `pypcd4`). If your system policy blocks `lzf.cp312-win_amd64.pyd`, either allow it in your policy or run the App server inside WSL2 / Docker.

</details>

## Upstream Attribution & License

FiftyOne is created and maintained by **Voxel51, Inc.** — see the [official repository](https://github.com/voxel51/fiftyone), [documentation](https://docs.voxel51.com), and [community Discord](https://discord.gg/fiftyone-community).

Licensed under the **Apache License 2.0**. See [`LICENSE`](./LICENSE) for details.

If you use FiftyOne in your research, you can cite:

```bibtex
@article{moore2020fiftyone,
  title={FiftyOne},
  author={Moore, B. E. and Corso, J. J.},
  journal={GitHub. Note: https://github.com/voxel51/fiftyone},
  year={2020}
}
```
