# Napari-Wavu

> **Archived, reference only.** This prototype is not maintained. It shows how
> a Python viewer can drive Wavu workers through `wavu.client`; it was
> previously the Napari-Pixi workspace.

Run Python scripts from [napari](https://napari.org), each in **its own
isolated [pixi](https://pixi.sh) environment**, through
[Wavu](https://github.com/Oxford-Zeiss-Centre-of-Excellence/Wavu). This is the
napari sibling of Wavu's Fiji client: the **same script folders** work in
both.

```mermaid
flowchart LR
    N["napari<br/>Plugins › Wavu"]:::host
    W["wavu-worker"]:::worker
    S["your script.py<br/>in its OWN pixi env<br/>(cellpose, torch, …)"]:::script
    N -- "HTTP/JSON on 127.0.0.1 + token" --> W --> S
    S -- "Image / Labels / Shapes layers, tables" --> N

    classDef host   fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef worker fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef script fill:#fff3e0,stroke:#ef6c00,color:#e65100
```

napari itself runs in a small environment. Heavy stacks such as PyTorch or
Cellpose live in the script folders, so they never clash with napari or with
each other.

## Install and start

You need [pixi](https://pixi.sh) and git.

```bash
git clone https://github.com/Oxford-Zeiss-Centre-of-Excellence/Napari-Wavu.git
cd Napari-Wavu
pixi run napari
```

The first start installs napari (a few minutes, once).

## Run a script

1. Open an image in napari.
2. **Plugins › Wavu › Run Python Script** opens the Wavu panel.
3. Pick a **script folder** (one with a `pixi.toml`, e.g. Wavu's
   [template](https://github.com/Oxford-Zeiss-Centre-of-Excellence/Wavu/tree/main/templates/wavu-script))
   and press **Start worker**. The first start builds that folder's
   environment; the panel's log shows pixi's progress.
4. Choose a script, fill in the form (built from its `PARAMS`), press **Run**.
   **Cancel** asks the script to stop.

Results come back as layers:

| the script returns | napari shows |
|---|---|
| a numpy array | an Image layer (pixel size from the input) |
| an integer array named like `labels`, `mask` or `seg`, or `wavu.Image(..., extra={"napari": "labels"})` | a Labels layer |
| `wavu.Image(arr, axes="CYX", channel_names=[...])` | one Image layer per channel |
| `wavu.RoiSet(zip)` | a Shapes layer of polygons |
| a DataFrame or list of dicts | a table panel |
| a number or string | a line in the log |

Writing scripts: see the
[Wavu script contract](https://github.com/Oxford-Zeiss-Centre-of-Excellence/Wavu/blob/main/docs/script-contract.md).

<details>
<summary>Debugging with VS Code, or a worker you started yourself</summary>

In the script folder run `pixi run debug` (worker with debugpy on port 5678),
attach VS Code with **Attach to Wavu worker**, then press **Connect to running
worker** in the napari panel. It reads `~/.wavu/worker.json`.

</details>

## Environments

| command | what you get |
|---|---|
| `pixi run napari` | napari + the Wavu panel |
| `pixi run napari-motile` | the same, plus [motile-plugin](https://github.com/funkelab/motile_plugin) for cell tracking (Gurobi) |

PyTorch and other analysis stacks are no longer napari environments here:
put them in a Wavu script folder's `pixi.toml` instead.

<details>
<summary>Gurobi licence (motile only)</summary>

Academic users can get a free Named-User Academic Licence from
<https://www.gurobi.com/academia/academic-program-and-licenses/>.

1. Register with your institutional email and request the licence.
2. Run `pixi run -e motile grbgetkey <your-key>`; it writes `gurobi.lic` to
   your home folder.
3. If the file is elsewhere, set `GRB_LICENSE_FILE` in `pixi.toml` under
   `[feature.motile.activation.env]`.

</details>

<details>
<summary>Troubleshooting</summary>

- **napari does not open on Linux** (`could not connect to display`, Qt
  platform plugin errors): `export QT_QPA_PLATFORM=xcb` (X11) or `wayland`.
  On headless machines use `offscreen`.
- **The first Start worker takes long**: it installs the script's own
  environment. Watch the panel's log.
- **pixi not found** when starting a worker: napari started outside pixi.
  Install pixi or set `WAVU_PIXI` to its path.

</details>

## Development

Clone Wavu next to this repository (`../Wavu`), then:

```bash
pixi run -e dev test               # conversion + widget tests (Qt offscreen)
pixi run -e dev test-integration   # a real worker in Wavu's template env, through pixi
```

The `dev` environment installs `../Wavu` in editable mode; `default` and
`motile` install Wavu from GitHub.

## Licence

GPL-3.0-or-later, like Wavu. See [LICENSE](LICENSE).
