## Overview

Vortex is a SIMT RISC‑V GPGPU architecture that combines configurable hardware (`hw`), simulators (`sim`), a host‑side runtime (`runtime`), kernel‑side support libraries (`kernel`), and extensive tests (`tests`) orchestrated by CI tooling (`ci`). This document describes how the major directories fit together and how data and control flow between them.

At a high level, user applications or benchmarks are written against the runtime API, compiled together with GPU kernels, and then run either on software simulators or on FPGA/RTL deployments built from the same RTL sources.

## High‑level architecture

Conceptually, the stack looks like this:

```mermaid
flowchart LR
  hostApp[HostApp] --> runtime[Runtime]
  runtime --> simxBackend[Simx]
  runtime --> rtlsimBackend[RTLSim]
  runtime --> opaeBackend[OPAE]
  runtime --> xrtBackend[XRT]
  simxBackend --> hwModel[HWModel_in_Sim]
  rtlsimBackend --> hwRtl[HW_RTL]
  opaeBackend --> fpgaIntel[FPGA_Intel]
  xrtBackend --> fpgaXilinx[FPGA_Xilinx]
  kernels[Kernels] --> hwModel
  kernels --> hwRtl
```

- **Host applications** (in `tests` or external projects) link against the **runtime** (`runtime/include/vortex.h`).
- The **runtime** selects a backend (`simx`, `rtlsim`, `opae`, `xrt`, or `stub`) that:
  - Calls into **simulators** (`sim/simx`, `sim/rtlsim`, `sim/opaesim`, `sim/xrtsim`), or
  - Talks to **FPGA hardware** programmed with bitstreams synthesized from `hw/rtl` via `hw/syn`.
- **Kernels** built with the `kernel` headers and linker scripts run on the simulated or hardware cores, using Vortex intrinsics that match the ISA and microarchitecture described in `docs/microarchitecture.md`.
- **Tests** under `tests` exercise this entire stack, driven by scripts in `ci` and performance experiments in `perf`.

For a more detailed textual overview of the codebase layout, see `docs/codebase.md`. The sections below focus on how each top‑level directory is used and how it connects to others.

## Directory‑level roles and connections

### `hw` — hardware RTL and synthesis

- Implements the core Vortex GPGPU microarchitecture and cache/memory hierarchy in SystemVerilog (`hw/rtl`), including:
  - Core pipeline (`VX_core`, schedule/fetch/decode/issue/execute/commit, LSU).
  - Caches and memory (`VX_cache_*`, `VX_mem_*`, local memory, global barriers).
  - Floating‑point units and other accelerators.
  - AFU/wrapper logic for Intel OPAE and Xilinx XRT.
- Provides synthesis projects and scripts in `hw/syn` for different vendors/tools (Altera/Intel, Xilinx, Synopsys, Modelsim, Yosys), and hardware unit tests in `hw/unittest`.
- **Used by**:
  - `sim/rtlsim`, `sim/opaesim`, and `sim/xrtsim` (via Verilator or vendor simulators).
  - FPGA flows targeted by `runtime/opae` and `runtime/xrt`.
- See `hw/ARCHITECTURE.md` and `docs/microarchitecture.md` / `docs/cache_subsystem.md` for more detail.

### `sim` — simulators and glue

- Contains multiple simulation backends:
  - `sim/simx`: C++ cycle‑approximate simulator modeling cores, caches, and memory at a higher level of abstraction.
  - `sim/rtlsim`: C++ harness for RTL simulation of the Verilog design from `hw/rtl`.
  - `sim/opaesim` and `sim/xrtsim`: FPGA‑oriented RTL simulation environments that mimic Intel OPAE and Xilinx XRT flows.
- Reuses shared utilities in `sim/common` (DRAM models, softfloat, infrastructure) across simulators.
- **Used by**:
  - `runtime/simx` and `runtime/rtlsim` backends, which drive these simulators via the `vortex.h` API.
  - CI scripts in `ci` when running regression suites under different drivers.
- See `sim/ARCHITECTURE.md` and `docs/simulation.md` for simulator‑specific behavior.

### `runtime` — host‑side driver API

- Defines the public host API in `runtime/include/vortex.h` for:
  - Device and buffer management.
  - Kernel upload.
  - Execution control.
  - Performance counter querying.
- Implements multiple backends under `runtime/*`:
  - `simx` and `rtlsim` for software simulation backends.
  - `opae` and `xrt` for Intel and Xilinx FPGA backends.
  - `stub` for minimal builds and CI/bootstrap use.
- **Used by**:
  - Tests and applications in `tests`, which include `vortex.h` and call the API.
  - CI scripts (`ci/blackbox.sh`) that build the appropriate backend and run tests with it.
- See `runtime/ARCHITECTURE.md` and `docs/software.md` for the software stack and OpenCL integration.

### `kernel` — device‑side runtime and intrinsics

- Provides kernel‑side headers and support code in `kernel/include` and `kernel/src`:
  - Vortex‑specific intrinsics (`vx_intrinsics.h`) that map to custom RISC‑V instructions and CSRs.
  - Utility functions (printing, spawning, perf, syscalls).
- Supplies linker scripts in `kernel/linker` to produce Vortex kernel binaries with the expected memory layout.
- **Used by**:
  - Kernel and regression tests in `tests/kernel` and `tests/regression`.
  - Any external application that builds Vortex kernel binaries to be launched by `runtime`.
- See `kernel/ARCHITECTURE.md` and `docs/microarchitecture.md` (for ISA extensions) for more context.

### `tests` — functional and performance tests

- Houses RISC‑V conformance tests, kernel tests, regression suites, and OpenCL benchmarks.
- Each regression or benchmark typically consists of:
  - Device code (kernels built with `kernel` headers).
  - Host code (using `vortex.h` from `runtime`).
  - A `Makefile` exposing `run-<driver>` targets.
- **Used by**:
  - CI scripts in `ci` (through `blackbox.sh` and regression helpers).
  - Developers running tests locally with different backends and configurations.
- See `tests/ARCHITECTURE.md`, `docs/testing.md`, and `docs/simulation.md` for usage patterns.

### `ci` — continuous integration tooling

- Provides scripts to:
  - Install and configure toolchains and dependencies (`toolchain_*`, `install_dependencies.sh`).
  - Drive builds and test runs (`blackbox.sh`, `regression.sh`, `travis_run.py`).
  - Generate or transform data (`datagen.py`, `trace_csv.py`).
- **Connects**:
  - `hw`, `sim`, `runtime`, and `tests` into automated pipelines that run on CI infrastructure or developer machines.
- See `ci/ARCHITECTURE.md` and `docs/continuous_integration.md` / `docs/testing.md` for more detail.

### `miscs` — containers and patches

- Defines Docker and Apptainer/Singularity environments in `miscs/docker` and `miscs/apptainer`, used to create reproducible development and CI environments.
- Contains patches in `miscs/patches` for external projects (RISC‑V tests, musl libc) that Vortex depends on.
- **Supports**:
  - `ci` and developer workflows that prefer containerized toolchains.
- See `miscs/ARCHITECTURE.md`, `docs/install_vortex.md`, and `docs/environment_setup.md` for how these are used.

### `perf` — performance experiments

- Currently focused on cache performance studies under `perf/cache`:
  - Uses `perf/cache/run.sh` to run `sgemm` regression tests via `ci/blackbox.sh` with different cache configuration macros and to log performance counters.
- **Builds on**:
  - The existing simulators (`sim`) and runtime backends (`runtime/rtlsim`) plus tests (`tests/regression/sgemm`).
- See `perf/ARCHITECTURE.md` and `docs/microarchitecture.md` / `docs/cache_subsystem.md` for relevant background.

### `third_party` — external simulation libraries

- Manages builds of third‑party components such as SoftFloat and Ramulator via `third_party/Makefile`.
- These libraries are used by the simulation infrastructure in `sim/common` and related code.
- See `third_party/ARCHITECTURE.md`, `docs/codebase.md`, and `docs/environment_setup.md` for more detail.

## Typical end‑to‑end flow

1. **Write or select a kernel and host test** in `tests/regression` or `tests/opencl`, using `kernel` headers and the `vortex.h` runtime API.
2. **Choose a backend and configuration** using `ci/blackbox.sh` options (e.g., driver type, cluster/core/warp/thread counts, cache settings, perf/debug flags).
3. **CI or the developer** runs the test:
   - `blackbox.sh` builds the appropriate runtime backend in `runtime` with any requested configuration macros and builds the test under `tests`.
   - The backend invokes the selected simulator or FPGA environment from `sim` (and indirectly `hw`), or runs on actual hardware.
4. **Results and performance data** are collected:
   - The test’s host code validates functional correctness.
   - Performance counters and traces can be captured and analyzed (sometimes via `perf` scripts or `ci/trace_csv.py`).

This flow is the backbone that ties together the per‑directory architecture described in each `ARCHITECTURE.md` file and the conceptual documentation under `docs/`.

