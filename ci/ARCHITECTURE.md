## Overview

The `ci` directory provides scripts and tooling for continuous integration and automated testing of Vortex. It handles toolchain installation, environment setup, dataset generation, and the orchestration of builds and test runs across different backends (simulators and FPGAs).

From the perspective of the rest of the project, `ci` is the layer that turns the build and test capabilities of `hw`, `runtime`, `sim`, and `tests` into reproducible, scriptable workflows.

## Internal layout

- **`blackbox.sh`**
  - Main test driver script used throughout the docs and CI.
  - Responsibilities:
    - Parses command‑line options (driver selection, application name, configuration macros, debug/scope flags, performance class, temporary build directory, etc.).
    - Builds the appropriate runtime backend in `runtime/<driver>` (e.g. `simx`, `rtlsim`, `opae`, `xrt`) and ensures a stub driver exists.
    - Selects an application directory under `tests` (`tests/regression`, `tests/opencl`, `tests/hip`, or custom path) and runs its `make run-<driver>` target with the correct environment variables.
    - Manages temporary build directories for isolated runs and optionally collects waveform/scope output (e.g. `trace.vcd`, `scope.vcd`).

- **Toolchain and environment scripts**
  - `toolchain_install.sh.in`, `toolchain_prebuilt.sh.in`, `toolchain_env.sh.in`, `install_dependencies.sh`:
    - Install or configure the required RISC‑V toolchains, Verilator, and any other build dependencies.
    - Provide environment setup logic reused in CI and by developers setting up local environments.

- **Regression and data generation helpers**
  - `regression.sh.in`:
    - Wrapper for running predefined regression suites, typically combining calls to `blackbox.sh` with specific sets of applications and configurations.
  - `datagen.py`:
    - Scripts for generating input datasets used by some tests/benchmarks.

- **Tracing and analysis**
  - `trace_csv.py`:
    - Converts or post‑processes simulation traces into CSV or other formats useful for analysis and debugging.

- **CI entrypoint**
  - `travis_run.py`:
    - Example CI entry script used by Travis CI (or similar services) to sequence toolchain setup, builds, and regression runs as part of a CI job.

## External dependencies & integration

- **Tests (`tests`)**:
  - `blackbox.sh` and regression scripts are thin orchestration layers around `make` and the test `Makefile`s. They discover and call into `tests/*` directories based on the `--app` argument and available `run-<driver>` targets.
- **Runtime (`runtime`)**:
  - `blackbox.sh` builds the chosen backend in `runtime` using parameters such as `CONFIGS` (microarchitectural defines) and debug/scope flags.
  - CI can vary configurations (clusters, cores, warps, threads, cache options, performance counters) by passing compile‑time macros through `CONFIGS`.
- **Hardware and simulators (`hw`, `sim`)**:
  - CI uses the scripts here to ensure that `hw` configuration targets (e.g. `make -C hw config`) and simulators (`sim`, `runtime` backends) are correctly built before running tests.

## Typical workflows

- **Developer test runs**:
  - Use `./ci/blackbox.sh --driver=simx --app=sgemm --args="..."` or similar commands from the project root to build the appropriate runtime backend and run a specific test.
- **Automated regression**:
  - CI services invoke `travis_run.py`, `regression.sh`, or direct `blackbox.sh` calls to execute suites under `tests/regression` and `tests/opencl` with multiple backends and configurations.
- **Environment setup**:
  - On a new machine or CI worker, run `install_dependencies.sh` and the toolchain scripts to install compilers, simulators, and other prerequisites before building Vortex.

## Pointers to deeper docs

- See `docs/continuous_integration.md` for a higher‑level description of CI flows, what is run automatically, and how contributors should integrate tests.
- See `docs/testing.md` for how `blackbox.sh` is used to run applications and regression tests.
- See `docs/simulation.md` for examples of using `blackbox.sh` with different drivers and configurations.

