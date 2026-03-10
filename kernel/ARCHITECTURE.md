## Overview

The `kernel` directory contains the GPU‑side runtime support for code that runs on Vortex cores. It provides headers, intrinsics, and small runtime helpers that kernel authors use when writing device code, as well as linker scripts and configuration needed to produce Vortex kernel binaries.

Kernel code produced using these components is launched by the host runtime (from `runtime`) and executed on either simulators (`sim`) or FPGA/RTL backends (`hw` + `hw/syn`).

## Internal layout

- **`include`**
  - **`vx_intrinsics.h`**: Declares low‑level, Vortex‑specific intrinsics implemented via RISC‑V custom instructions and CSR access. These include:
    - Thread and warp control (`vx_tmc`, `vx_tmc_zero`, `vx_tmc_one`, `vx_wspawn`, `vx_barrier`).
    - Control‑flow divergence and reconvergence (`vx_split`, `vx_split_n`, `vx_join`, predicate operations).
    - Warp‑wide vote and shuffle operations (`vx_vote_all`, `vx_vote_any`, `vx_vote_uni`, `vx_vote_ballot`, `vx_shfl_*`).
    - Introspection of hardware configuration (`vx_thread_id`, `vx_warp_id`, `vx_core_id`, `vx_num_threads`, `vx_num_warps`, `vx_num_cores`, `vx_active_threads`, `vx_active_warps`).
  - Other headers (e.g. `vx_print.h`, `vx_spawn.h`, `vx_tensor.h`) expose higher‑level helpers such as device‐side printing, cooperative launch helpers, and tensor operations.

- **`src`**
  - C implementations backing the headers: device‑side printing (`vx_print.c` and `tinyprintf.*`), spawn utilities (`vx_spawn.c`), performance helpers (`vx_perf.c`), and syscall or system‑level helpers (`vx_syscalls.c`, `common.h`).
  - These functions are linked into every kernel binary to provide a consistent runtime environment on the device.

- **`linker`**
  - Linker scripts and related configuration that control memory layout, section placement, and startup behavior of Vortex kernels. These ensure kernels are placed at the addresses and sections expected by the simulators and runtime when loading binaries.

## External dependencies & integration

- **Runtime (`runtime`)**:
  - Host applications upload kernel binaries (produced using the headers and linker scripts here) via `vx_upload_kernel_file` or similar APIs, and start them using `vx_start`. Kernel argument structures (e.g., `kernel_arg_t` in tests) are shared contracts between host and device.
- **Simulators and hardware (`sim`, `hw`)**:
  - The kernel binaries target the instruction set and microarchitecture implemented in `hw/rtl` and modeled in `sim/simx` and `sim/rtlsim`. Intrinsics map directly to Vortex ISA extensions described in `docs/microarchitecture.md`.
- **Tests (`tests`)**:
  - Regression and benchmark kernels under `tests/kernel` and `tests/regression` are written using these headers and helpers. They compile into `.vxbin` images that the runtime launches.

## Typical workflows

- **Writing a new kernel**: Include `vx_intrinsics.h` (plus any helper headers), write the device function(s), and use the linker scripts in `linker` to build a Vortex kernel binary. The corresponding host test uses `runtime` to upload and run it.
- **Extending the kernel API**: Add new intrinsics or device‑side helpers in `include` and `src`, making sure they are backed by appropriate ISA extensions or microarchitectural support in `hw/rtl`.
- **Porting applications**: When porting an existing GPU or SIMD program, map its threading and synchronization model to the Vortex SIMT constructs provided by these intrinsics.

## Pointers to deeper docs

- **Software stack and OpenCL**: See `docs/software.md` for how the kernel runtime integrates with the host runtime and OpenCL support.
- **Execution model and ISA extensions**: See `docs/microarchitecture.md` for details on threads, warps, and the custom ISA operations that these intrinsics wrap.

