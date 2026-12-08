# conda-forge deployment: status report

**Date:** 2026-10-23, updated 2026-12-08
**Overall state:** **published on conda-forge, all platforms.** staged-recipes #35332 was approved (by wolfv) and merged on 2026-12-07; `conda-forge/grasshopper-feedstock` builds `grasshopper` 11.4.3 for linux-64, linux-aarch64, osx-64 and osx-arm64, plus `grasshopper-gui` 11.4.3 (noarch). Nothing is outstanding.
Companion page with the full plan and background: [Conda-Forge-Packaging](Conda-Forge-Packaging.md).

## Summary

grasshopper is being made installable with `conda install -c conda-forge grasshopper grasshopper-gui`.
Homebrew and Debian/Ubuntu were ruled out because neither carries Geant4 (license questions on their
side, Debian ITP stalled since 2020), whereas conda-forge already ships Geant4 11.4.3 with GDML support
and all datasets for Linux (x86_64, aarch64) and macOS (Intel, Apple silicon).

The recipe was reviewed and merged 45 days after submission (2026-10-23 to 2026-12-07), after three bot
re-pings and a post in the conda-forge Zulip `review-requests` channel.

## What was delivered

| Item | Where |
|---|---|
| Repository changes (build system, CLI flags, examples move, GUI package, CI, hygiene) | [PR #25](https://github.com/ustajan/grasshopper/pull/25), merged into `master` as `3f893b9` |
| Release tag and GitHub Release | [v11.4.3](https://github.com/ustajan/grasshopper/releases/tag/v11.4.3) |
| Source tarball checksum used by the recipe | `644dee6b0b9f65cc9b6fb19851d86ee267adbc92535b43dec34b39b4e9a6c34d` |
| conda-forge recipe (copy kept in the repo) | `packaging/conda-forge/recipes/grasshopper/` |
| conda-forge submission | [staged-recipes #35332](https://github.com/conda-forge/staged-recipes/pull/35332), from the fork `ustajan/staged-recipes`, branch `grasshopper` |
| Continuous integration | `.github/workflows/ci.yml`, builds against the conda-forge Geant4 on four runners |

### Repository changes in brief

- Version lives in `VERSION` (11.4.3, tracking the Geant4 release validated against). CMake and
  `pyproject.toml` read it. `grasshopper --version` and `--help` were added; `--help` points to the
  examples on GitHub and to the installed copy.
- `make install` now installs `share/grasshopper/{schema,examples}` next to the binary and keeps the
  Geant4 library path in the binary's RPATH.
- `exec/Examples` became top-level `examples/`; schema references are `../../schema/gdml.xsd` everywhere.
- `-DWITH_GEANT4_UIVIS=OFF` links core Geant4 only; VRML `.wrl` output still works. This is what the
  conda package uses, so it needs no OpenGL/X11/Qt.
- The GUI is the installable package `grasshopper-gui` (`gui/grasshopper_gui/`), with console scripts
  `grasshopper-gui`, `grasshopper-gui-novis`, `grasshopper-vtk-viewer`. Settings moved to the per-user
  config directory.
- `tests/smoke_test.sh` runs a 500-event simulation; it is used by `ctest`, by CI and by the recipe test.
- Editor settings, `.DS_Store`, byte-code and unit-test scratch outputs are no longer tracked.

## Verification performed

| Check | Result |
|---|---|
| Build, `ctest`, install, smoke test against the local Geant4 11.3.2 | pass |
| Build, `ctest`, install, smoke test against conda-forge Geant4 11.4.3 (micromamba env) | pass |
| `pip install` of `grasshopper-gui` into a venv and into the conda env; `pip check` | pass |
| `rattler-build` of both outputs with the conda-forge pinning, embedded package tests | pass (osx-arm64) |
| Fresh env from the local build channel; installed example run with VRML output; GUI entry points | pass |
| GitHub Actions on PR #25: ubuntu-latest, ubuntu-24.04-arm, macos-14, macos-15-intel | all green (run 39908163846) |
| conda-forge CI on staged-recipes #35332: linter, linux_64 (both packages), osx_64; win skipped by design | all green |
| Install from the live conda-forge channel (osx-64 build under Rosetta on an Apple-silicon Mac, 2026-12-07): `grasshopper --version`, `grasshopper-gui --version`, 2000-event `beta_lite.gdml` run with VRML on, 81 output rows, no validation errors, two `.wrl` files written | pass |
| Feedstock PR #1 CI (linux_64, linux_aarch64, osx_64, osx_arm64 native, linter) | all green |
| Install of the native osx-arm64 build from the live channel on an Apple-silicon Mac (2026-12-08), same example run | pass: arm64 Mach-O binary, `grasshopper 11.4.3 (geant4-11-04-patch-03 [MT])`, `grasshopper-gui 11.4.3`, 2000-event beta_lite run exits 0 with 77 rows and two `.wrl` files, no validation errors. Note: the channel index took about 80 min after upload to list the osx-arm64 build, and a stale local sharded-repodata cache had to be cleared (`micromamba clean -i`) before the solver saw it |

Two problems were found and fixed along the way:

- The installed binary initially had no RPATH and could not find `libG4*.dylib`; fixed with
  `CMAKE_INSTALL_RPATH_USE_LINK_PATH` in `CMakeLists.txt`.
- On the Apple-silicon GitHub runner, CMake read an old `expat.h` from the macOS SDK and rejected
  Geant4's dependency check; fixed in CI by passing `EXPAT_ROOT`, `ZLIB_ROOT`, `XercesC_ROOT` and
  `Freetype_ROOT` set to the conda prefix. The conda-forge build itself was unaffected.

## conda-forge review status (resolved 2026-12-07)

- **Merged.** Approved by `wolfv` and merged 2026-12-07 17:31 UTC. Feedstock created at 17:43, first
  packages uploaded within the hour (`grasshopper-11.4.3-h1c8baf5_0` linux-64, `grasshopper-11.4.3-hbdd8ced_0`
  osx-64, `grasshopper-gui-11.4.3` noarch).
- `ustajan` was added to the feedstock maintainer team; the conda-forge **organization invitation is pending**
  and must be accepted at https://github.com/conda-forge (or the email) to get push rights on the feedstock.

History of the review wait:

- PR #35332 is labeled `review-requested`; the conda-forge bot pinged the staged-recipes team and a
  comment mentions `conda-forge/help-c-cpp`.
- The author (`ustajan`) posted the required maintainer confirmation.
- Watch progress on the PR page or with `gh pr view 35332 --repo conda-forge/staged-recipes`.
- Re-pinged via the bot on 2026-11-04 and 2026-11-10; the recipe was also updated on 2026-11-04 to run the
  GUI import test on both the minimum and latest Python (a linter suggestion). CI green after each push.
- Posted in the conda-forge Zulip channel `review-requests` on 2026-11-16:
  [topic grasshopper (#35332)](https://conda-forge.zulipchat.com/#narrow/channel/622631-review-requests/topic/grasshopper.20.28.2335332.29/with/641037851).
- If there is still no response after about a week, repeat the bot comment `@conda-forge-admin, please ping team`
  and follow up in the Zulip topic.

## After the merge

1. Done: `conda-forge/grasshopper-feedstock` created, `ustajan` listed as maintainer.
2. Done: packages on the channel. Verify on a Mac or Linux box:
   `micromamba create -n x -c conda-forge grasshopper grasshopper-gui`, run an example from
   `$CONDA_PREFIX/share/grasshopper/examples`, open the `.wrl` with `grasshopper-vtk-viewer`
   (after `micromamba install vtk`).
3. Done 2026-12-08: `linux_aarch64` and `osx_arm64` enabled via
   [feedstock PR #1](https://github.com/conda-forge/grasshopper-feedstock/pull/1). Lesson: cross-compiling
   `osx_arm64` on the Intel macOS agent fails the package test ("Bad CPU type in executable"); the working
   `conda-forge.yml` mirrors geant4-feedstock:
   ```yaml
   build_platform:
     linux_aarch64: linux_64
   provider:
     osx_arm64: azure        # native arm64 macOS agents
   test: native_and_emulated
   ```
4. Update the status table in [Conda-Forge-Packaging](Conda-Forge-Packaging.md) and the README badge, if any.

## How to release the next version

1. Validate grasshopper against the target Geant4 release (update the `geant4=` pin in
   `.github/workflows/ci.yml` and let CI run).
2. Set `VERSION` (for example `11.4.4`, or `11.4.3.1` for a grasshopper-only fix), add a section to
   `ReleaseNotes.md`, merge to `master`.
3. `git tag -a vX.Y.Z && git push origin vX.Y.Z`, then `gh release create vX.Y.Z`.
4. The conda-forge bot opens a version-bump PR on the feedstock. If the Geant4 version changed, edit
   `geant4_version` in that PR's `recipe.yaml`. Merge once its CI is green.
5. Keep `packaging/conda-forge/recipes/grasshopper/` in sync with the feedstock for reference.

## Open items and known limitations

- The conda package has no ROOT support (ASCII `.dat` output only). Users who need `.root` files build
  from source with `-DWITH_ROOT=ON`.
- GDML files copied away from the examples tree print non-fatal `G4GDML: VALIDATION ERROR` lines unless
  their schema path is adjusted. A `--no-validate` flag is a possible later addition.
- `gui/grasshopper_gui/novis.py` duplicates most of `app.py`; it ships as a second entry point and
  should be consolidated eventually.
- The feedstock will pin each grasshopper build to the exact Geant4 patch release it was built against,
  so every Geant4 patch bump on conda-forge calls for a new grasshopper tag and rebuild.
