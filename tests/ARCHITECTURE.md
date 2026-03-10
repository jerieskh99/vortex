## Overview

The `tests` directory contains the main functional and performance test suites for Vortex. It includes RISC‑V ISA conformance tests, kernel‑level tests, regression suites, and OpenCL benchmarks. Together these tests exercise the full stack: kernels built with `kernel`, launched through `runtime`, and executed on simulators or FPGA/RTL backends.

CI scripts in `ci` orchestrate these tests to guard against regressions and validate new features.

## Internal layout

- **Top‑level**
  - `Makefile`: Common targets for running subsets of the test suites, typically forwarding to subdirectory `make` commands (e.g., `run-simx`, `run-rtlsim`).

- **`riscv`**
  - RISC‑V ISA and vector conformance tests. These validate that the Vortex implementation of the base ISA and extensions behaves as expected at the instruction level.

- **`kernel`**
  - Small, focused kernel tests (e.g. `hello`, `vecadd`, `fibonacci`, `conform`) that demonstrate basic kernel execution and device–host interaction.
  - Each test has device code (`kernel.cpp` or similar) and a host driver that uses the `vortex.h` API to run on a chosen backend.

- **`regression`**
  - A suite of regression tests organized by behavior or kernel name (e.g. `basic`, `vecadd`, `sgemv`, `sgemm`, `stencil3d`, `dropout`, `conv3`, `demo`, `dogfood`, `sort`, `relu`, `cta`, `mstress`, etc.).
  - Each regression typically includes:
    - `kernel.cpp`: GPU kernel code using `kernel` headers and intrinsics.
    - `main.cpp`: Host code using `runtime` APIs to set up buffers, launch kernels, and verify results.
    - `Makefile`: Build rules for both host and device code, including `run-<driver>` targets.

- **`opencl`**
  - OpenCL‑based benchmarks and tests (e.g. `vecadd`, `sgemm`, `sgemm2`, `sgemm3`, `spmv`, `bfs`, `kmeans`, `blackscholes`, `stencil`, `lbm`, `guassian`, `nearn`, `sfilter`, `transpose`, `psum`, `saxpy`, `conv3`, etc.).
  - Each benchmark includes:
    - OpenCL kernels (`*.cl`) and host code.
    - Utility code for dataset generation, I/O, and timing.
    - `Makefile` targets that run the workload on different backends via the Vortex runtime.

- **`unittest`**
  - Higher‑level tests targeting specific runtime or system behaviors (e.g. memory allocators, device utilities) rather than microarchitectural RTL blocks (which are covered in `hw/unittest`).

## External dependencies & integration

- **Runtime (`runtime`)**:
  - All non‑OpenCL tests link against the Vortex runtime (`vortex.h` and its backends). OpenCL tests use the OpenCL stack that, in turn, relies on Vortex kernels and runtime support described in `docs/software.md`.
- **Kernel runtime (`kernel`)**:
  - Device code uses headers and helpers from `kernel/include` and is linked using `kernel/linker` scripts to produce Vortex kernel binaries.
- **Simulators and hardware (`sim`, `hw`)**:
  - The choice of execution engine (SimX, RTL sim, OPAE FPGA, XRT FPGA, or GPU) is controlled by build and CI options (e.g. via `ci/blackbox.sh --driver=simx|rtlsim|opae|xrt|gpu` and `make -C tests/... run-<driver>`).

## Typical workflows

- **Running a single test**:
  - Build and run a regression or kernel test directly via its `Makefile` (e.g. `make -C tests/regression/vecadd run-simx`), or via `ci/blackbox.sh` with appropriate `--driver` and `--app` arguments.
- **Running suites**:
  - Use high‑level commands such as:
    - `make -C tests/regression run-simx` / `run-rtlsim`.
    - `make -C tests/opencl run-simx` / `run-rtlsim`.
- **Adding new tests**:
  - Follow the pattern documented in `docs/testing.md`: create a new subdirectory under `tests/regression` or `tests/opencl`, add kernel and host code, a `Makefile`, and (if needed) integrate with CI by updating regression/CI scripts.

## Pointers to deeper docs

- See `docs/testing.md` for detailed instructions on running tests, creating new regression tests, and integrating them into CI.
- See `docs/simulation.md` for how tests are dispatched to different drivers via `ci/blackbox.sh`.
- See `docs/software.md` for how tests relate to the overall software stack and OpenCL support.

