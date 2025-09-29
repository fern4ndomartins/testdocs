# Developer Guide

## Project structure
The project follows a modular C++ architecture with clear separation of concerns:

```
.
├── .github/
│   └── workflows/           # CI and docs deployment
├── ci/
│   ├── docker/              # optional lightweight images
│   └── scripts/
├── common/                  # utilities: logging, config, parsing
│   ├── utils.h
│   └── utils.cc
├── src/
│   ├── compute/             # ML primitives, dataset splitters
│   │   ├── mlp.h
│   │   └── mlp.cc
│   ├── master/              # master node logic
│   │   ├── master.h
│   │   └── master.cc
│   ├── worker/              # worker node logic
│   │   ├── worker.h
│   │   └── worker.cc
│   └── network/             # network (TCP), messages, serialization
│       ├── network.h
│       └── server.cc
├── bindings/                # Python bindings (pybind11)
│   └── python/
├── kirsh.cc                 # top-level binary / entrypoint
├── CMakeLists.txt
├── docs/                    # mkdocs-generated docs
└── README.md
```

## Build system
- CMake config at `CMakeLists.txt`.
- Target: C++17.
- Tests via `ctest`.

## Coding style
- Use `clang-format` (repo contains `.clang-format`).
- Keep commits focused and atomic.
- Use Conventional Commits for consistency.

## Adding a new network backend
1. Add `src/network/<backend>/`.
2. Implement interface from `network.h`.
3. Add tests and CI job to ensure basic connectivity.

## Running tests locally
```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
ctest --output-on-failure
```

## Python bindings

* `bindings/python` contains setup for pybind11 integration.
* Expose core interfaces: `kirsh.run`, `kirsh.MLP`, and `kirsh.client` helpers.

## How to extend

* Add compute kernels in `src/compute/`.
* Expose kernels in both C++ and Python.
* Write integration tests that spin up a master and two local workers (use loopback IP or separate processes).

