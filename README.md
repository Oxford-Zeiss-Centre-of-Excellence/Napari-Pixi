# napari Pixi Workspace

Shared team environment for running napari with multiple plugin stacks, managed by [pixi](https://pixi.sh).

---

## Prerequisites

Install pixi (one-time, no admin rights required):

```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

Then clone this repo and you are ready to go — pixi handles all environments automatically.

---

## Quick Start

```bash
# Core napari (fastest, minimal dependencies)
pixi run napari

# Deep learning stack (PyTorch + CUDA/MPS)
pixi run napari-dl

# Motile tracking plugin
pixi run napari-motile
```

The first run will resolve and install the environment. Subsequent launches are instant.

---

## Environments

| Command | Environment | Key extras |
|---|---|---|
| `pixi run napari` | `default` | Core napari only |
| `pixi run napari-dl` | `dl` | PyTorch, CUDA (Linux/Win) or MPS (macOS) |
| `pixi run napari-motile` | `motile` | motile-plugin, Gurobi solver |

---

## Gurobi License Setup

The `motile` environment uses the [Gurobi](https://www.gurobi.com/) ILP solver. Academic users can obtain a **free Named-User Academic License** from [https://www.gurobi.com/academia/academic-program-and-licenses/](https://www.gurobi.com/academia/academic-program-and-licenses/).

### Steps

1. Register with your institutional email at gurobi.com and request a Named-User Academic License.
2. Run `grbgetkey <your-key>` (available inside the pixi environment) to download `gurobi.lic` to your home directory.
3. Set the license path if it is not in the default location (`~/gurobi.lic`):

```bash
export GRB_LICENSE_FILE=/path/to/gurobi.lic
```

Add this line to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.) to make it permanent. Alternatively, set it in `pixi.toml` under `[envs.motile.env-variables]` to scope it to the workspace.

---

## Adding a New Plugin

Copy the pattern of an existing feature environment in `pixi.toml`.

1. Add a new `[feature.<my-plugin>]` section with the required dependencies.
2. Add a `[environments]` entry that includes `["default", "<my-plugin>"]`.
3. Add a task under `[feature.<my-plugin>.tasks]`:

```toml
[feature.my-plugin.tasks]
napari-my-plugin = "napari"
```

4. Run `pixi run napari-my-plugin` to test.
5. Commit `pixi.toml` and `pixi.lock` together — the lockfile ensures everyone gets identical environments.

---

## Platform Notes

### CUDA (Linux and Windows)

The `dl` environment includes CUDA-enabled PyTorch automatically on Linux and Windows. No manual CUDA toolkit installation is needed — pixi pulls the correct CUDA libraries from conda-forge.

Verify GPU is detected inside the environment:

```bash
pixi run -e dl python -c "import torch; print(torch.cuda.is_available())"
```

### Apple Silicon (MPS)

On macOS with Apple Silicon, PyTorch uses the MPS (Metal Performance Shaders) backend instead of CUDA. The `dl` environment selects the correct macOS-native PyTorch variant automatically.

Verify MPS is available:

```bash
pixi run -e dl python -c "import torch; print(torch.backends.mps.is_available())"
```

---

## Troubleshooting

### napari window does not open on Linux (Qt platform error)

If you see an error like `could not connect to display` or `qt.qpa.plugin: Could not load the Qt platform plugin`, set the platform explicitly:

```bash
export QT_QPA_PLATFORM=xcb   # X11 session
export QT_QPA_PLATFORM=wayland  # Wayland session
```

On headless systems (HPC login nodes, CI), use the offscreen backend:

```bash
export QT_QPA_PLATFORM=offscreen
```

### Pixi environment is out of sync

If a colleague updated `pixi.toml` and `pixi.lock`, re-install all environments with:

```bash
pixi install
```

### Environment solve fails or conflicts

Run the solver with verbose output to identify the conflicting package:

```bash
pixi install -e <env-name> -v
```

---

## Repository Layout

```
.
├── pixi.toml        # Environment and task definitions — edit this
├── pixi.lock        # Lockfile — commit this, do not edit manually
└── README.md
```

---

For questions, open an issue or ping the team channel.
