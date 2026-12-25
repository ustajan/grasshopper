# gui/CLAUDE.md

Python GUI for grasshopper: package `grasshopper_gui` (console script `grasshopper-gui`; `novis.py` is the variant without the Visualization tab, `vtk_viewer.py` the standalone WRL viewer). Build config is the root `pyproject.toml`.

```bash
pip install .            && grasshopper-gui    # or: python -m grasshopper_gui.app with gui/ on PYTHONPATH
pip install matplotlib numpy   # for histogram support; see gui/requirements.txt
```

The GDML generator uses `<quantity>` for `BeamEnergy`, `BeamSize`, `BeamOffset*`, and `ProductionLowLimit` (matching Grasshopper's parser expectations) and `<constant>` for all other parameters. Custom materials (Air, Iron, etc.) get full element+material definitions; G4 NIST names (`G4_AIR`, `G4_Pb`, …) are referenced directly without definition.

`novis.py` duplicates most of `app.py`; changes to shared behaviour must be made in both until they are consolidated.
