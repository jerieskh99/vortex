## Overview

The `perf` directory contains performance‑oriented experiments and scripts for Vortex. At present it focuses on cache behavior under representative workloads, using the main build and CI infrastructure to vary microarchitectural configuration parameters and collect performance counters.

## Internal layout

- **`cache`**
  - `run.sh`: A script that builds the project and runs a series of cache sensitivity experiments using the `sgemm` regression test under the RTL simulator backend.
    - It ensures the build is up to date (`make -s`).
    - It then runs `./ci/blackbox.sh --driver=rtlsim --app=sgemm --args="-n64" --perf=1` multiple times with different `CONFIGS` values (e.g. `-DICACHE_NUM_WAYS`, `-DDCACHE_NUM_WAYS`) to explore the impact of varying cache associativity.
    - Each run filters performance output lines (`grep 'PERF'`) and appends them to `cache_perf.log`, separating configurations with clear delimiters.

## External dependencies & integration

- **CI and tooling (`ci`)**:
  - The script relies on `ci/blackbox.sh` to manage configuration macros and to drive builds and runs of the `sgemm` regression test against the `rtlsim` backend.
- **Hardware and simulators (`hw`, `sim`, `runtime`)**:
  - Cache configuration macros passed via `CONFIGS` propagate into the RTL (`hw/rtl`) and simulators through the build system, altering cache parameters used by `runtime/rtlsim` and `sim/rtlsim`.
- **Tests (`tests`)**:
  - Uses the `tests/regression/sgemm` workload as a representative application to stress the cache hierarchy.

## Typical workflows

- **Running cache performance experiments**:
  - From the project root (or inside `perf/cache`), run `./perf/cache/run.sh` to build Vortex and execute the predefined set of cache experiments.
  - Inspect `cache_perf.log` to compare performance counters across different cache configurations.
- **Extending performance studies**:
  - Add new experiments by:
    - Modifying `run.sh` to include additional `CONFIGS` combinations, workloads (`--app`), or drivers (`--driver=simx`).
    - Parsing and visualizing `cache_perf.log` with external tools or scripts.

## Pointers to deeper docs

- See `docs/microarchitecture.md` and `docs/cache_subsystem.md` for background on the cache hierarchy and configurable cache parameters.
- See `docs/simulation.md` and `docs/testing.md` for context on how `blackbox.sh`, performance counters, and tests are used.

