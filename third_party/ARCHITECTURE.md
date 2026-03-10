## Overview

The `third_party` directory manages external libraries and tools that Vortex depends on for simulation and hardware modeling. Rather than embedding entire third‑party codebases elsewhere in the tree, this directory centralizes their build orchestration.

## Internal layout

- **`Makefile`**
  - Orchestrates building or cleaning integrated third‑party components:
    - **SoftFloat** (`softfloat`): A high‑precision floating‑point library used by Vortex’s simulation and DRAM/FP units. The Makefile configures build options (e.g. `SOFTFLOAT_ROUND_ODD`, inlining levels, fast division flags) appropriate for RISC‑V and Vortex.
    - **Ramulator** (`ramulator`): A DRAM simulator (`libramulator.so`) used by Vortex’s simulation infrastructure to model realistic memory system timing.
  - Provides convenience targets:
    - `all`: Build all third‑party components needed by the project.
    - `softfloat`: Build the SoftFloat library with Vortex‑specific options.
    - `ramulator`: Configure and build Ramulator via CMake into a shared library.
    - `clean`: Remove generated artifacts to reset the third‑party builds.

## External dependencies & integration

- **Simulators (`sim/common`, `sim/simx`, `sim/rtlsim`)**:
  - Use the SoftFloat and Ramulator libraries for floating‑point computations and DRAM timing models, respectively.
- **Build and CI (`ci`)**:
  - CI and developer workflows may call `make -C third_party` (or its targets) as part of environment setup to ensure required third‑party binaries are available before building and running simulators.

## Typical workflows

- **Initial setup**:
  - Run `make -C third_party` to build all third‑party components after cloning Vortex or when setting up a new environment.
- **Updating or debugging third‑party libraries**:
  - When upgrading SoftFloat or Ramulator or adjusting build flags, modify the `Makefile` here and re‑run the corresponding targets, then re‑build simulators that depend on them.

## Pointers to deeper docs

- See `docs/codebase.md` for a high‑level mention of third‑party dependencies.
- See `docs/environment_setup.md` and `docs/install_vortex.md` for guidance on when and how to build or install these external components in the broader setup process.

