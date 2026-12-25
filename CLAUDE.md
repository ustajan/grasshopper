# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is Grasshopper

Grasshopper is a Geant4 Monte Carlo particle physics simulation front-end. Users define geometry, materials, and beam parameters entirely in GDML (XML) files; no C++ changes are needed for typical physics experiments.

Citation: A. Danagoulian et al., "Grasshopper, a Geant4 Front End: Validation and Benchmarking," IEEE NSS/MIC 2021, doi: 10.1109/NSS/MIC44867.2021.9875720

## Build

CMake (see `CMakeLists.txt`). Key options:
- `-DWITH_GEANT4_UIVIS=ON` — enable UI and visualization (default ON). OFF links core Geant4 only; VRML `.wrl` output still works. The conda package uses OFF.
- `-DWITH_ROOT=ON` — enable ROOT output support (default OFF)

Geant4 must be built with `-DGEANT4_USE_GDML=ON` and `-DGEANT4_INSTALL_DATA=ON`. The `GNUmakefile` is the legacy geant4make build.

## Running

`grasshopper --help` documents the CLI. The GDML file drives everything: geometry, beam parameters, output options, and physics cuts. `input_spectrum.txt` in the working directory is used when `BeamEnergy` is negative (spectrum sampling mode).

## Tests

- Quick: `ctest` in the build directory, or `bash tests/smoke_test.sh <binary> <root-dir>` (500 events; also used by CI and the conda-forge recipe).
- Full regression: `cd exec/unit_test && bash unit_test.sh`. Runs three GDML scenarios (beta decay, gamma detection, 3He neutron capture), then validates output `.dat` files via MD5 checksums and `awk`-based numerical checks. A passing test means procedural changes haven't altered physics output.

## GDML Simulation Parameters

Key constants users set in GDML `<define>` block:

| Constant | Meaning |
|---|---|
| `EventsToRun` | Number of primary events |
| `ParticleNumber` | PDG code: 11=e⁻, 22=γ, 2112=n, 2212=p, 1000020040=α |
| `BeamEnergy` | MeV; negative = read spectrum from `input_spectrum.txt` |
| `BeamSize` | Beam radius (mm); -1=fan beam, -2=isotropic |
| `BeamOffset[X/Y/Z]` | Beam position (mm) |
| `LowEnergyCutoff` | Minimum tracking energy (MeV) |
| `LightProducingParticle` | PDG code to track (0=all) |
| `KeepOnlyMainParticle` | 1 = kill secondaries outside detector |
| `SaveSurfaceHitTrack` | Record tracks hitting detector surface |
| `SaveTrackInfo` | Record individual track data |
| `IsEdepositedTotalEntry` | Record total energy deposition per event |
| `VRMLvisualizationOn` | 1 = write `.wrl` geometry/track file |
| `TextOutputOn` | 1 = write ASCII `.dat` output |
| `BriefOutputOn` | 1 = abbreviated ASCII output |

## Python GUI frontend

Package `grasshopper_gui` under `gui/`; conventions for it live in `gui/CLAUDE.md`.

## Example GDML Files

Working examples live under `examples/` (installed to `<prefix>/share/grasshopper/examples`) (beta, gamma, neutron, alpha) and `exec/bremsstrahlung/`, `exec/neutrons/`, `exec/protons/`, etc. These are the best reference when writing new GDML inputs.
