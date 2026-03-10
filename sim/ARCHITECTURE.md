## Overview

The `sim` directory implements software simulators and simulation glue for Vortex. It contains a fast cycle‑approximate simulator (`simx`), RTL simulation harnesses (`rtlsim`), and FPGA‑oriented simulators (`opaesim`, `xrtsim`), along with common utilities such as DRAM models and soft‑float support.

These simulators are the primary execution engines for most development and CI workflows. They are driven either directly (e.g. `simx/main.cpp`) or indirectly via the host runtime backends in `runtime`.

## Internal layout

- **`simx`** (cycle‑approximate C++ simulator)
  - Implements a C++ model of the Vortex microarchitecture: cores, sockets, clusters, pipeline stages, functional units, memory hierarchy, and DRAM interaction.
  - Key components include:
    - `core.*`, `cluster.*`, `socket.*`, `processor.*`: structural composition of the simulated GPU.
    - `pipeline.h`, `execute.cpp`, `decode.cpp`, `ibuffer.h`, `scoreboard.h`, `func_unit.*`, `vec_unit.*`, `tensor_unit.*`: pipeline, buffering, and execution units corresponding to the stages described in `docs/microarchitecture.md`.
    - `mem.*`, `mem_sim.*`, `mem_coalescer.*`, `cache_sim.*`, `local_mem.*`, `cache_cluster.*`: memory/coalescing, cache, and local memory models.
    - `instr.*`, `instr_trace.h`, `dcrs.*`: instruction representation, tracing, and device control registers.
    - `main.cpp`: a standalone command‑line driver for running binary images under SimX without going through the `runtime` API.

- **`rtlsim`**
  - C++ harness and processor wrapper for RTL simulation (e.g. using Verilator). It connects Verilog modules from `hw/rtl` to software DRAM and configuration models from `sim/common`.
  - Provides an execution backend that closely mirrors the actual hardware RTL behavior.

- **`opaesim`**
  - Intel OPAE AFU RTL simulation environment wrapping the Vortex AFU (from `hw/rtl/afu/opae`). This allows running the AFU in a simulated FPGA environment using OPAE tooling, mirroring how `runtime/opae` will interact with real hardware.

- **`xrtsim`**
  - Xilinx XRT‑based simulation environment (e.g. Verilator plus XRT shim) for running Vortex designs in a Xilinx‑oriented flow, corresponding to how `runtime/xrt` interacts with actual Xilinx FPGAs.

- **`common`**
  - Shared simulation utilities:
    - DRAM and memory models (`mem.*`, `dram_sim.*`, `mem_alloc.*`, `mempool.*`).
    - Floating‑point utilities and extensions (`softfloat_ext.*`, `rvfloats.*`).
    - Support infrastructure (`simobject.*`, `bitvector.h`, `bitmanip.h`, `stringutil.h`, `util.*`, `tensor_cfg.h`).
  - These components are reused across multiple simulators and sometimes by `runtime` backends.

## External dependencies & integration

- **Hardware RTL (`hw`)**:
  - `rtlsim`, `opaesim`, and `xrtsim` all depend on the RTL under `hw/rtl` and the synthesis or wrapper logic in `hw/syn`. They either link in Verilator‑generated C++ or attach to simulator harnesses provided by vendor tools.
- **Runtime (`runtime`)**:
  - The `runtime/simx` backend uses the `simx` classes to run kernels launched through the `vortex.h` API.
  - The `runtime/rtlsim`, `runtime/opae`, and `runtime/xrt` backends use the `rtlsim`, `opaesim`, and `xrtsim` flows respectively to control simulated or real hardware.
- **CI and tests (`ci`, `tests`)**:
  - `ci/blackbox.sh` uses driver selection (`--driver=simx|rtlsim|opae|xrt`) to choose which simulator or hardware target to use for running tests under `tests`.

## Typical workflows

- **Local simulation**: Run `simx/main.cpp` directly with a program image, or use `ci/blackbox.sh --driver=simx` or `--driver=rtlsim` to run regression tests and benchmarks through the runtime.
- **Debugging microarchitecture**: Use the tracing and debug options in `simx` (e.g. instruction traces, statistics, and internal logging) or RTL waveforms in `rtlsim`/FPGA simulators to understand pipeline behavior.
- **Performance studies**: Combine `simx` runs with performance counters and experiments under `perf/cache` to investigate cache and memory hierarchy behavior.

## Pointers to deeper docs

- See `docs/simulation.md` for an overview of all simulation methods and quick‑start scenarios.
- See `docs/microarchitecture.md` for how the simulated structures map to the hardware pipeline and clustering.
- See `docs/testing.md` for how CI and regression suites use these simulators.

