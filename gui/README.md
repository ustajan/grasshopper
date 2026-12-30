# Grasshopper GUI

A Python/Tkinter frontend for the [Grasshopper](https://github.com/ustajan/grasshopper) Geant4 simulation toolkit.  
The GUI lets you define a simulation, generate the GDML input file, run Grasshopper, and inspect the results — all without touching the command line or editing XML by hand.

## Requirements

| Dependency | Purpose | How to install |
|---|---|---|
| Python 3.9+ | runtime | — |
| **tkinter** | GUI framework (stdlib, but needs system lib) | see below |
| matplotlib ≥ 3.5 | Analysis tab histograms | `pip install matplotlib` |
| numpy ≥ 1.21 | Analysis tab histograms | `pip install numpy` |
| platformdirs ≥ 3 | locating the per-user settings directory | `pip install platformdirs` |
| vtk ≥ 9.0 *(optional)* | 3D WRL preview | conda: `conda install -c conda-forge vtk`; otherwise `pip install vtk` (see the note below) |

The conda package pulls in everything except vtk, including Tk, so with conda there is nothing else to set up. `pip install .` pulls in matplotlib, numpy and platformdirs; tkinter must then come from your Python distribution (next section). In both cases vtk is optional and installed separately.

### Installing vtk (optional)

In a conda environment, install vtk from conda-forge rather than with pip, so that it comes with matching graphics libraries:

```bash
conda install -c conda-forge vtk
```

Outside conda, use `pip install vtk`. On Linux the pip package relies on the system's OpenGL libraries. If it fails with a message that `libOSMesa` is missing (seen on Ubuntu under Windows WSL), install it and try again:

```bash
sudo apt install libosmesa6-dev      # Debian / Ubuntu
```

Note: this WSL fix has not been fully tested. It made the vtk error go away on one Ubuntu/WSL setup, but the conda route and the 3D preview itself have not yet been checked there. Please [open an issue](https://github.com/ustajan/grasshopper/issues) if you run into problems.

The GUI works without vtk; only the embedded 3D preview is unavailable, and **Open in viewer** still passes the `.wrl` file to an external program.

### Installing tkinter

Skip this if you installed with conda. Otherwise, tkinter ships with Python but requires a native library that some distributions omit:

```bash
# macOS (Homebrew) — match the version to your Python
brew install python-tk@3.13

# Debian / Ubuntu
sudo apt install python3-tk

# Fedora / RHEL
sudo dnf install python3-tkinter
```

### Install

From conda-forge (recommended, alongside the `grasshopper` package):

```bash
conda create -n grasshopper -c conda-forge grasshopper grasshopper-gui   # add vtk for the 3D viewer
conda activate grasshopper
grasshopper-gui
```

In an existing environment use `conda install -c conda-forge grasshopper-gui`. The package depends on `grasshopper`, so the simulation executable is installed with it and the Run tab finds it on `PATH` automatically.

To uninstall, see the [uninstall instructions in the main README](../README.md#install-with-conda-recommended). The settings file described under [Running](#running) is not removed by an uninstall; delete it by hand if you want a clean slate. A pip install is removed with `pip uninstall grasshopper-gui`.

From a source checkout — run this in the **repository root** (where `pyproject.toml` lives), not in `gui/`:

```bash
pip install .            # or: pip install -e ".[vtk]" for an editable install with VTK
```

Running it inside `gui/` fails with "Neither 'setup.py' nor 'pyproject.toml' found"; use `pip install ..` from there instead.

`gui/requirements.txt` lists matplotlib, numpy and vtk for a manual `pip install -r` (it does not include platformdirs, which the GUI can run without).

## Running

```bash
grasshopper-gui            # full GUI
grasshopper-gui-novis      # without the Visualization tab
grasshopper-vtk-viewer g4_00.wrl   # standalone VRML viewer (needs vtk)
grasshopper-gui --version  # check the install without opening a window
```

Start the GUI from the directory where you want the output: `default.gdml`, the `.dat` file and the `g4_*.wrl` files are written to, and looked up in, the current working directory.

From a checkout without installing:

```bash
cd gui && python -m grasshopper_gui.app        # or, from the repository root:
PYTHONPATH=gui python -m grasshopper_gui.app
```

The GUI saves all settings when you close the window and restores them on the next launch. The settings file lives in the per-user config directory: `~/Library/Application Support/grasshopper/gui_settings.json` on macOS, `$XDG_CONFIG_HOME/grasshopper/gui_settings.json` (default `~/.config/grasshopper/`) on Linux. Use **File → Save Settings As…** and **File → Open Settings…** to keep several configurations.

## Tabs

### 1 · Beam & Physics
Define the primary particle (electron, gamma, neutron, proton, alpha), beam energy, number of events, random seed, beam size and offsets, and physics production cuts.

### 2 · Output Options
Toggle ASCII text output (`.dat`), brief vs. full column format, VRML visualization output, the three data-filter flags (`SaveSurfaceHitTrack`, `SaveTrackInfo`, `SaveEdepositedTotalEntry`), and the number of events accumulated in the VRML file.

### 3 · Geometry
Define the world volume (box dimensions + material) and add an arbitrary number of sub-volumes (Box, Tube, or Sphere) with material, position, rotation, and an optional "is detector" flag.  Volumes flagged as detectors receive a `det_phys` physvol name, which is required for Grasshopper to register them as sensitive volumes.  Double-click a row to edit it.

### 4 · GDML
Click **Generate GDML** to build the GDML file from the current form values and save it automatically to `default.gdml` in the working directory (the Run tab's GDML field is updated automatically).  Use **Save as…** to write to a different path.  The text widget shows the full generated XML for review.

### 5 · Run
Set the path to the `grasshopper` executable (pre-filled when it is on `PATH`), the GDML input file, the output file name, and an optional seed override.  The output field is labelled "ROOT output file"; the ASCII output is written next to it with the extension `.dat`, and a `.root` file is produced only if grasshopper was built with ROOT (the conda package is not).  Click **▶ Run simulation** to launch the process; stdout/stderr stream into the log window in real time.  **■ Stop** sends SIGTERM.  After a successful run the WRL and `.dat` output files are loaded automatically.

### 6 · Visualization
Inspect the VRML geometry/track file produced by Grasshopper (`VRMLvisualizationOn = 1`).

- **Find latest** scans the working directory for `g4_*.wrl` files and selects the most recently modified one.
- **Open in viewer** passes the file to a configurable external program (`open` on macOS, `xdg-open` on Linux, `start` on Windows, or any custom path such as `paraview`).
- **3D preview** — if `vtk` is installed and was built with Tk rendering support, an interactive viewport is embedded directly in the tab (trackball-camera mouse navigation), with **Load / Reload**, **Reset camera** and **Export image…** buttons.  Without `vtk` the tab shows an install hint and **Open in viewer** still works.  If `libvtkRenderingTk` is unavailable (e.g. the ROOT-bundled VTK build), a **Open 3D view (VTK window)** button launches the `grasshopper_gui.vtk_viewer` module as a subprocess instead, opening a standalone VTK window.

### 7 · Analysis
Load a `.dat` output file (auto-loaded after each run) and plot any column as a histogram.

| Control | Description |
|---|---|
| **Column** | Column to histogram (auto-detected from file; brief and full formats supported) |
| **Bins** | Number of histogram bins |
| **Log Y** | Toggle logarithmic Y axis |
| **Filter 1 / 2 / 3** | Row filters: select a column and min/max values; only rows passing all filters are plotted.  Leave column or limits blank to disable.  For text columns, put the value(s) to match in Min and/or Max (comma-separated = any of).  `grasshopper-gui-novis` has two filters. |

The navigation toolbar below the plot (pan, zoom, save) is provided by matplotlib.

## GDML notes

The generator writes `<quantity>` tags (with units) for `BeamEnergy`, `BeamSize`, `BeamOffset*`, and `ProductionLowLimit`, matching the format that Grasshopper's GDML parser expects.  All other simulation constants use `<constant>` tags.

Materials labelled `G4_*` (e.g. `G4_AIR`, `G4_Pb`) are referenced by name without a definition block — Geant4's GDML parser resolves them from the NIST database automatically.  Custom materials (Air, Iron, NaI, etc.) have full element and material definitions generated automatically.

## Files

| File | Purpose |
|---|---|
| `grasshopper_gui/app.py` | Main application (`grasshopper-gui`) |
| `grasshopper_gui/novis.py` | Same, but without the Visualization tab (`grasshopper-gui-novis`) |
| `grasshopper_gui/vtk_viewer.py` | Standalone VTK window (`grasshopper-vtk-viewer`), also launched as a subprocess when embedded Tk/VTK is unavailable |
| `grasshopper_gui/_paths.py` | Locations of the settings file and bundled icon |
| `grasshopper_gui/assets/` | Application icon |
| `requirements.txt` | Python dependencies for a manual install |
| `../pyproject.toml` | Package build configuration (in the repository root) |

The session settings file (`gui_settings.json`) is auto-generated in the per-user config directory described above, not in this directory.
