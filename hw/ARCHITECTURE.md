## Overview

The `hw` directory contains the hardware implementation of the Vortex GPGPU. It holds the synthesizable RTL, vendor‑specific synthesis projects, and unit‑level hardware testbenches. Together these modules implement the SIMT execution model, cache/memory hierarchy, and interfaces used by simulators and FPGA flows.

The main consumers of `hw` are the simulators under `sim` (especially `sim/rtlsim`, `sim/opaesim`, and `sim/xrtsim`) and the FPGA synthesis flows (`hw/syn`) that are driven indirectly by CI scripts and developers.

## Internal layout

- **`rtl`**: Core RTL for the Vortex GPU.
  - **`rtl/core`**: Pipeline implementation (`VX_core`, `VX_schedule`, `VX_fetch`, `VX_decode`, `VX_issue`, `VX_execute`, `VX_commit`, `VX_mem_unit`, etc.). These modules implement warp scheduling, instruction fetch/decode, issue, execution, and commit stages described in `docs/microarchitecture.md`.
  - **`rtl/cache`**: Cache subsystem (e.g. `VX_cache_top`, `VX_cache_cluster`, replacement and flush logic), implementing the instruction and data caches and their clustering behavior. This corresponds to the design documented in `docs/cache_subsystem.md`.
  - **`rtl/mem`**: Memory subsystem and global barrier logic (`VX_mem_unit_top`, `VX_local_mem_top`, global barrier buses and arbiters) that connect cores and caches to memory models or FPGA memories.
  - **`rtl/fpu`**: Floating‑point unit (`VX_fpu_*`, classifiers, rounding units) and associated configuration headers. These implement the floating‑point parts of the RISC‑V ISA and Vortex extensions.
  - **`rtl/interfaces`**: SystemVerilog interfaces (`VX_*_if`) that define the communication between pipeline stages and subsystems (schedule, fetch, decode, issue, execute, commit, LSU, caches, global barriers). These are heavily reused to wire up the core, caches, and memory.
  - **`rtl/libs`**: Reusable RTL primitives and infrastructure (FIFOs, arbiters, RAM wrappers, mux/demux, stream crossbars, skid buffers, reset relays, encoders, counters, etc.) that are instantiated throughout the design.
  - **`rtl/afu`**: AFU integration shims for Intel OPAE and Xilinx XRT (`vortex_afu`, `ccip_std_afu`, AXI/CCIP adapters). These wrap the core and memory system in the protocols expected by each FPGA environment.
- **`syn`**: Synthesis and implementation projects for multiple toolchains.
  - **`syn/altera`**: Intel/Altera FPGA projects and scripts, including area/power report automation and OPAE AFU packaging.
  - **`syn/xilinx`**: Xilinx FPGA synthesis/implementation flows (Vivado, XRT kernels, sandbox simulations). These use the same RTL but different wrappers and constraint sets.
  - **`syn/synopsys`**: ASIC‑oriented synthesis collateral (memory compiler models, constraints, scripts) for flows built around Synopsys tools.
  - **`syn/modelsim`** and **`syn/yosys`**: Simulation and open‑source synthesis scaffolding for the Vortex design.
- **`unittest`**: Unit‑level testbenches and harnesses for RTL modules (e.g. cache tops, memory units, local memory, queues). These focus on verifying specific hardware blocks in isolation, complementing system‑level tests in `tests`.

## External dependencies & integration

- **Simulators**:
  - `sim/rtlsim` imports the top‑level RTL (e.g. `Vortex.sv`, `VX_core`) via Verilator and drives it using C++ harnesses and memory models from `sim/common`.
  - `sim/opaesim` and `sim/xrtsim` rely on the AFU wrappers under `rtl/afu` and synthesis projects under `syn/altera` and `syn/xilinx` to provide an FPGA‑like simulation image.
- **Runtime drivers**:
  - The OPAE and XRT runtime backends (`runtime/opae`, `runtime/xrt`) expect AFU bitstreams and RTL integration generated from `hw/syn` and controlled via `sim/opaesim` or actual FPGA hardware.
- **Configuration**:
  - Many microarchitectural parameters (numbers of cores, warps, cache ways, etc.) are configured by Verilog `defines` in files such as `VX_config.vh`. CI and scripts (for example, `ci/blackbox.sh` and `perf/cache/run.sh`) pass `CONFIGS` flags that propagate into these headers during synthesis or simulation builds.

## Typical workflows

- **Microarchitecture changes**: Modify `rtl/core`, `rtl/cache`, `rtl/mem`, or `rtl/fpu` modules and their associated interfaces, then re‑run simulations via `sim/simx` or `sim/rtlsim` and regression tests in `tests`.
- **FPGA bring‑up or targeting a new board**: Work primarily in `hw/syn/altera` or `hw/syn/xilinx`, adjusting project scripts, constraints, and AFU wrappers as needed, then exercise the resulting designs using the `runtime/opae` or `runtime/xrt` drivers.
- **Hardware unit testing**: Add or update unit tests in `hw/unittest` to validate new or modified RTL blocks before integrating them into the full core.

## Pointers to deeper docs

- **Codebase layout**: See `docs/codebase.md` for a concise mapping of `hw` subdirectories.
- **Pipeline and execution model**: See `docs/microarchitecture.md` for the SIMT execution model, pipeline stages, and clustering.
- **Cache subsystem**: See `docs/cache_subsystem.md` for detailed cache organization and configuration.
- **Simulation and FPGA flows**: See `docs/simulation.md` and `docs/fpga_setup.md` for how `hw` is used by simulators and FPGA boards.

