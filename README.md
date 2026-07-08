# Unified Linux and ARM Build Workspace

This workspace provides a consistent development and build environment for:

- browsing and editing code in VS Code
- building native Linux binaries inside a container
- cross-compiling Linux ARM64 and ARM32 binaries
- using the same toolchain on any computer with Docker and VS Code

## What is included

- Dev Container based on Ubuntu 24.04
- GCC, G++, CMake, Ninja, GDB, Clang, Python 3
- cross toolchains for `aarch64-linux-gnu` and `arm-linux-gnueabihf`
- VS Code tasks for native Linux, ARM64, and ARM32 builds

## Quick start

1. Install Docker Desktop.
2. Install VS Code.
3. Install the Dev Containers extension.
4. Open this workspace in VS Code.
5. Run `Dev Containers: Reopen in Container`.
6. Inside the container, run one of the build tasks.

## Build commands inside the container

### Native Linux

```bash
cmake -S . -B build/linux-native -G Ninja
cmake --build build/linux-native
```

### ARM64

```bash
cmake -S . -B build/arm64 -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/aarch64-linux-gnu.cmake
cmake --build build/arm64
```

### ARM32

```bash
cmake -S . -B build/arm32 -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/arm-linux-gnueabihf.cmake
cmake --build build/arm32
```

## Recommended workflow

- Keep source code in this workspace or mount your existing project here.
- Do all compilation inside the container.
- Add project-specific dependencies into `.devcontainer/Dockerfile` so every machine stays consistent.

## Next extension points

- add project libraries and headers under `src/` and `include/`
- add project-specific sysroots if your ARM target depends on vendor SDKs
- add CI using the same Docker image for reproducible builds