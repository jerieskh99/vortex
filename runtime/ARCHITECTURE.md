## Overview

The `runtime` directory implements the host‑side driver API for Vortex. It exposes a stable C interface (in `include/vortex.h`) that host applications and tests use to allocate device memory, upload kernels, launch execution, and query performance counters. Multiple backend implementations live here (software simulators, RTL simulators, and FPGA drivers), all hidden behind the same API.

From the rest of the project’s perspective, `runtime` is the primary bridge between user applications/tests (`tests/*`) and the execution engines implemented in `sim` and `hw`.

## Internal layout

- **`include`**
  - Contains the public header `vortex.h`, which defines device and buffer handles (`vx_device_h`, `vx_buffer_h`), capability queries (`vx_dev_caps`), memory management (`vx_mem_alloc`, `vx_mem_free`, `vx_copy_to_dev`, `vx_copy_from_dev`), kernel upload helpers (`vx_upload_kernel_file`, `vx_upload_bytes`), execution control (`vx_start`, `vx_ready_wait`), and performance utilities (`vx_dump_perf`).
  - This header is the main entry point for host applications and benchmarks in `tests`.

- **`common`**
  - Shared utilities used by multiple backends: logging and scoping helpers (`scope.*`), callback mechanisms, and JSON helpers (`nlohmann_json.hpp`) for configuration and tracing.
  - Encapsulates cross‑backend functionality so that backend implementations can stay focused on their specific transport/simulation details.

- **Backends**
  - **`stub`**: Minimal “no‑hardware” backend used for quick builds and tooling. It typically implements the API using dummy behavior and is also used by CI bootstrap steps (e.g. building a stub driver before building full backends).
  - **`simx`**: Backend that links against the cycle‑approximate C++ simulator (`sim/simx`). For example, `runtime/simx/vortex.cpp` wraps simulator objects (`Processor`, `RAM`, etc.) and wires them to the driver API exposed in `include/vortex.h`.
  - **`rtlsim`**: Backend that interfaces with the RTL simulator (`sim/rtlsim`), usually via Verilator‑generated models and the common DRAM/memory models in `sim/common`.
  - **`opae`**: Backend that talks to Intel FPGA accelerators using the OPAE API. Uses `opae/driver.*` to manage device enumeration, bitstream loading, and MMIO or DMA transactions, targeting AFUs synthesized from `hw/syn/altera`.
  - **`xrt`**: Backend for Xilinx FPGAs using the XRT API. Wraps XRT contexts and kernels to run Vortex bitstreams generated from `hw/syn/xilinx`.

## External dependencies & integration

- **Simulators (`sim`)**:
  - `runtime/simx` calls directly into the C++ simulation classes under `sim/simx` to create processors, attach RAM, load program images, and run until completion.
  - `runtime/rtlsim` interfaces with Verilator/RTL simulation harnesses in `sim/rtlsim` and uses `sim/common` for DRAM and softfloat modeling.
- **FPGA hardware (`hw/syn`, `sim/opaesim`, `sim/xrtsim`)**:
  - `runtime/opae` and `runtime/xrt` depend on bitstreams and AFU interfaces built from `hw/rtl` and packaged via `hw/syn/*` scripts. They are also used by FPGA‑oriented simulators (`sim/opaesim`, `sim/xrtsim`) that mimic these hardware interfaces.
- **Tests (`tests`)**:
  - Host applications in `tests/regression`, `tests/opencl`, and `tests/kernel` include `vortex.h` and link against one of the runtime backends when they run via `make run-<driver>` targets. The `ci/blackbox.sh` script selects which backend to build and run.

## Typical workflows

- **Running applications**: Test applications call the `vortex.h` API to open a device, allocate buffers, upload kernels, launch execution, and verify results. Which backend is used is determined by build configuration and CI options (`--driver=simx|rtlsim|opae|xrt|gpu`).
- **Adding a new backend**: Developers implement a new subdirectory analogous to `simx` or `rtlsim`, reuse `include/vortex.h` and `common` helpers, and wire the backend into the build system and `ci/blackbox.sh` driver selection logic.
- **Tuning performance and debugging**: Use `vx_mpm_query` and `vx_dump_perf` combined with backend‑specific tracing options (e.g., debug flags, scope dumps) to examine pipeline and memory behavior across hardware and simulators.

## Pointers to deeper docs

- **Software stack overview**: See `docs/software.md` for how the runtime fits into the broader Vortex software stack and OpenCL integration.
- **Simulation methods**: See `docs/simulation.md` for how each backend (simx, rtl, FPGA) is built and used.
- **Testing**: See `docs/testing.md` for how tests use the runtime via `ci/blackbox.sh` and `make` targets.

