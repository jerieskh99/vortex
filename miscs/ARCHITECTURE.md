## Overview

The `miscs` directory contains auxiliary resources that support building, packaging, and running Vortex in containerized or specialized environments, as well as patches for external dependencies. While not part of the core hardware or software stack, these files are important for reproducible setups and portability.

## Internal layout

- **`docker`**
  - Container definitions for Docker‑based environments:
    - `Dockerfile.prod`: Image for building and/or running Vortex in a controlled production‑like environment (toolchains, simulators, dependencies pre‑installed).
    - `README.md`: Usage instructions for building images, running containers, and integrating with development or CI workflows.
  - Typically used when you want a consistent environment across machines or to avoid local toolchain installation.

- **`apptainer`**
  - Container definitions and helpers for Apptainer/Singularity:
    - `vortex.def`: Definition file specifying base image, packages, mounts, and environment needed to run Vortex within an Apptainer container.
    - `install_boost_openssl.sh`: Helper script to install additional libraries (e.g. Boost, OpenSSL) inside the container.
    - `run_apptainer.sh`: Convenience script to build/run the Apptainer container and drop into a shell or execute commands.
    - `README.md`: Documentation on how to use Apptainer with Vortex.

- **`patches`**
  - Patches applied to third‑party projects or tests used by Vortex:
    - `riscv-tests.patch`, `riscv-test-env.patch`: Adjustments for RISC‑V test suites used under `tests/riscv` to better integrate with the Vortex environment.
    - `musl_libc.patch`: Modifications to musl libc to support Vortex’s toolchain or runtime assumptions.
  - These are typically applied during toolchain setup or third‑party code integration steps.

- **Top level**
  - `vortex.cmake`: CMake configuration fragment or helper for external integration, allowing other projects or build systems to locate and use Vortex components.

## External dependencies & integration

- **CI (`ci`)**:
  - CI pipelines may reference the container definitions here to run builds and tests inside Docker or Apptainer, ensuring consistent environments.
- **Toolchains and third‑party code (`third_party`, external repos)**:
  - Patches in `patches` are applied to external projects (RISC‑V tests, musl, etc.) during toolchain installation or project setup.

## Typical workflows

- **Reproducible environment**:
  - Build and run the Docker or Apptainer images when you want a fully specified environment for Vortex development, testing, or benchmarking without polluting the host system.
- **Updating dependencies**:
  - When upgrading external test suites or libc versions, adjust and re‑validate the patches in `patches` to keep them compatible.

## Pointers to deeper docs

- See `miscs/docker/README.md` and `miscs/apptainer/README.md` for concrete usage instructions and examples.
- See `docs/install_vortex.md` and `docs/environment_setup.md` for how containerized workflows fit into the recommended installation and environment setup paths.

