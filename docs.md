>>>>>>> index.md
# Kirsh — Distributed ML Orchestrator

Kirsh is a lightweight distributed machine learning orchestrator implemented in C++ with Python bindings. It is intended for small clusters, home labs, and academic settings where users want to distribute compute across multiple machines without the complexity of Kubernetes, Ray, or enterprise solutions.

## Key principles
- Simplicity: small surface area, clear CLI, quick startup.
- Language-agnostic: usable from Python, C++, and C.
- Minimal deps: no heavy orchestration frameworks or massive Docker images.
- Educational: easy to inspect and understand the distribution behavior.

## Who is this for?
- Students and researchers with a handful of machines.
- Hobbyists running experiments on personal servers.
- Developers who want a low-friction tool to scale small ML workloads locally.

## Status
This project is **alpha**. Expect frequent interface changes and limited fault tolerance in early releases. Use it for learning and prototyping; production readiness will be gated by features like checkpointing, robust retries, and stronger testing.

>>>>>>> getting-started.md
# Getting Started

This page explains how to build Kirsh from source and run a minimal distributed example.

## Prerequisites
- CMake ≥ 3.15
- C++17-compatible compiler (GCC or Clang recommended)
- Python ≥ 3.9 (for Python bindings and CLI usage)
- Git

## Build from source
```bash
git clone https://github.com/fern4ndomartins/kirsh.git
cd kirsh
mkdir build && cd build
cmake ..
make -j$(nproc)
```

This builds the project binaries. If you want Python bindings:

```bash
# from repo root or bindings/python
pip install -e bindings/python
```

## Minimal example (LAN, two machines)

1. On machine A (master):

```bash
kirsh master --host 192.168.1.10 --port 9000
```

2. On machine B (worker):

```bash
kirsh worker --master 192.168.1.10 --port 9000
```

3. From your local dev machine or master, submit a job:

```bash
kirsh run train.py dataset.csv --workers 192.168.1.11
```

## Notes

* Default port is 9000; pick another if needed.
* For convenience, use a `nodes.txt` file listing worker IPs for repeated runs.

>>>>>>> user-guide.md
# User Guide

## Concepts

**Master**: coordinates tasks, assigns data chunks, merges results.  
**Worker**: fetches tasks from master, executes compute, reports status and results.  
**Dataset splitting**: the master splits CSVs into chunks and distributes them.  
**Communication**: currently TCP sockets with a custom message format.

## Workflow
1. Start master.
2. Start workers (they register with master).
3. Submit jobs (scripts or binaries).
4. Master splits dataset, schedules tasks to workers.
5. Workers process and return results; master aggregates.

## CLI overview

Start master:
```
kirsh master --host <ip> --port <port> [--workers <list>]
```

Start worker:
```
kirsh worker --master <ip> --port <port>
```

Submit job:
```
kirsh run --script train.py --dataset dataset.csv --workers 192.168.1.11,192.168.1.12
```

## Common patterns
- Use `--dry-run` to verify task splitting and scheduling without executing compute.
- For Python scripts, Kirsh runs a worker subprocess that executes `python <script>` with environment variables indicating chunk path and other metadata.
- For C/C++ binaries, use the C API to integrate directly and receive chunks from the master via the network API.

## Logging and monitoring
- Kirsh prints logs to stdout and optionally to a file via `--log-file`.
- Verbosity levels: `--verbose` or `--quiet`.
- Future: basic web UI and job list.

>>>>>>> api-reference.md
# API Reference

This page lists the primary user-facing CLI and Python functions. C++ API reference is generated via Doxygen and linked separately.

## CLI

`kirsh master [--host HOST] [--port PORT] [--workers ip1,ip2]`

`kirsh worker [--master MASTER_IP] [--port PORT]`

`kirsh run [--script SCRIPT] [--dataset DATASET] [--workers ip1,ip2] [--config file]`

Parameters:
- `--host`: IP address of master.
- `--port`: Port for master/worker communication (default 9000).
- `--workers`: Comma-separated worker IP list.

## Python API (bindings)

```python
import kirsh

# simple run wrapper
kirsh.run(script="train.py", dataset="dataset.csv", workers=["192.168.1.11"])

# MLP usage
mlp = kirsh.MLP([128, 64, 10])
mlp.train("dataset.csv")
```

### Python function signatures

* `kirsh.run(script: str, dataset: str, workers: Optional[List[str]] = None, options: Optional[dict] = None) -> JobHandle`
* `kirsh.MLP(layers: List[int], lr: float = 0.01)`

## C++ API (high-level)

```cpp
// Master
Master master("0.0.0.0", 9000);
master.start();

// Worker
Worker worker("192.168.1.10", 9000);
worker.run();

// MLP
MLP mlp({128, 64, 10});
mlp.train("dataset.csv");
```

For a detailed generated reference of classes and functions, see /docs/api/ (Doxygen-generated).

>>>>>>> developer-guide.md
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

>>>>>>> examples.md
# Examples

## Python training script
(train.py)
```python
import numpy as np

def train(data):
    weights = np.zeros(data.shape[1])
    for epoch in range(10):
        pred = data @ weights
        loss = ((pred - np.mean(pred)) ** 2).mean()
        print(f"Epoch {epoch}: loss={loss}")

if __name__ == "__main__":
    data = np.loadtxt("dataset.csv", delimiter=",")
    train(data)
```

Run:

```
kirsh run --script train.py --dataset dataset.csv --workers 192.168.1.11
```

## C++ compute example

(simple worker that sums a chunk)

```cpp
#include "kirsh/api.h"
int main() {
    kirsh::Worker worker("192.168.1.10", 9000);
    worker.run([](const std::vector<double>& chunk){
        double sum = 0;
        for (double v : chunk) sum += v;
        return sum;
    });
    return 0;
}
```

## Hybrid Python-C++ example

```python
# hybrid_train.py
import kirsh
import numpy as np

def main():
    # Use C++ backend for heavy compute
    mlp = kirsh.MLP([784, 128, 64, 10])
    
    # Python for data preprocessing
    data = np.loadtxt("mnist.csv", delimiter=",")
    data = (data - data.mean()) / data.std()  # normalize
    
    # Distributed training via C++ core
    results = kirsh.run(
        script="cpp_train_kernel", 
        dataset="normalized_data.csv",
        workers=["192.168.1.11", "192.168.1.12"]
    )
    
    print(f"Final accuracy: {results.accuracy}")

if __name__ == "__main__":
    main()
```

>>>>>>> benchmarks.md
# Benchmarks

These are sample numbers from local experiments. Real results will vary based on hardware, network, and dataset characteristics.

## Test Setup
- Dataset: 1,000,000 rows, 10 columns (CSV format)
- Network: Gigabit Ethernet LAN
- Machines: Intel i5-8400, 16GB RAM
- Task: Simple matrix multiplication and aggregation

## Scaling Results

| Workers | Time (s) | Speedup | Efficiency |
|---------|----------|---------|------------|
| 1       | 120      | 1.0x    | 100%       |
| 2       | 65       | 1.85x   | 92%        |
| 4       | 35       | 3.43x   | 86%        |
| 8       | 22       | 5.45x   | 68%        |

## Network Overhead Analysis
- Startup overhead: ~2-3 seconds for cluster initialization
- Data distribution: ~5% of total runtime for typical datasets
- Result aggregation: ~2% of total runtime

## Comparison with Alternatives

| Framework | Setup Time | 2-node Time | 4-node Time |
|-----------|------------|-------------|-------------|
| Kirsh     | 30s        | 65s         | 35s         |
| Ray       | 5min       | 58s         | 28s         |
| MPI       | 2min       | 52s         | 25s         |

**Notes:**
- Overhead compared to raw MPI is typically <15% for compute-intensive tasks
- The value proposition is developer time saved and simplicity; raw performance at scale is not the primary goal
- Ray shows better performance but requires significantly more setup complexity
- These benchmarks focus on small-scale clusters (2-8 nodes) which is Kirsh's target use case

## Performance Tips
- Use larger chunk sizes for network-bound workloads
- Minimize data serialization overhead by using binary formats when possible
- Consider data locality when distributing workers across machines

>>>>>>> roadmap.md
# Roadmap

## Current Status (Alpha)
Kirsh is in active development. The core functionality is working but expect interface changes and limited fault tolerance.

## Short-term Goals (v0.1 - v0.3)
- [x] Basic master/worker TCP communication
- [x] Dataset splitting & simple scheduling
- [x] Python bindings with pybind11
- [x] CLI interface for common operations
- [ ] Heartbeats & fault detection
- [ ] Basic checkpointing & resume functionality
- [ ] Improved error handling and logging
- [ ] Unit and integration test suite

## Medium-term Goals (v0.4 - v0.6)
- [ ] GPU-aware scheduling and task assignment
- [ ] Pluggable network backends (gRPC, MPI integration)
- [ ] Lightweight web UI for job monitoring
- [ ] Performance optimizations and profiling tools
- [ ] Docker containerization support
- [ ] Package distribution (pip wheels, conda packages)

## Long-term Vision (v1.0+)
- [ ] Advanced scheduling algorithms (priority queues, resource-aware)
- [ ] Integration with popular ML frameworks (PyTorch, JAX)
- [ ] Cloud provider integration (AWS, GCP spot instances)
- [ ] Federated learning primitives
- [ ] Advanced fault tolerance (worker migration, dynamic scaling)
- [ ] Monitoring and observability stack integration

## Research Areas
- Adaptive chunk sizing based on network and compute characteristics
- Auto-discovery of optimal worker configurations
- Integration with SLURM and other HPC job schedulers
- Support for heterogeneous hardware (CPU + GPU clusters)

## Community & Ecosystem
- Documentation improvements and tutorials
- Example projects and case studies
- Plugin architecture for custom compute kernels
- Integration with Jupyter notebooks and data science workflows

**Note**: Timeline and priorities may change based on community feedback and contributions. See GitHub issues for detailed progress tracking.

>>>>>>> contributing.md
# Contributing

Welcome! To keep the project healthy and maintainable, please follow these guidelines.

## Commit Messages
Use **Conventional Commits** format to maintain a clean, readable history:

**Format**: `<type>(<scope>): <description>`

**Types:**
- `feat`: new features
- `fix`: bug fixes  
- `docs`: documentation changes
- `style`: formatting, no code changes
- `refactor`: code restructuring without feature changes
- `test`: adding or updating tests
- `chore`: maintenance tasks, dependency updates

**Examples:**
```
feat(network): add TCP discovery mechanism
fix(compute): handle edge case in dataset splitting  
docs(getting-started): update installation instructions
refactor(worker): extract task execution into separate class
test(master): add integration tests for job scheduling
chore(ci): update GitHub Actions to use Node 18
```

**Guidelines:**
- Keep first line ≤ 50 characters
- Use present tense ("add" not "added")
- Don't capitalize first letter of description
- Include body for complex changes (after blank line)

## Development Workflow

### Branching Strategy
- `main`: stable releases only, protected branch
- `dev`: integration branch for ongoing development
- `feature/<name>`: individual features and improvements  
- `fix/<issue>`: bug fixes
- `docs/<topic>`: documentation updates

### Setting Up Development Environment
```bash
# Clone and set up
git clone https://github.com/fern4ndomartins/kirsh.git
cd kirsh

# Install development dependencies
pip install pre-commit clang-format
pre-commit install

# Set up build environment
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j$(nproc)
```

### Before Committing
1. **Run tests**: `ctest --output-on-failure`
2. **Check formatting**: `clang-format` should run via pre-commit
3. **Update docs** if you changed user-facing behavior
4. **Write atomic commits**: one logical change per commit

## Pull Request Process

### Before Opening PR
- [ ] Fork the repository
- [ ] Create feature branch from `dev`
- [ ] Make focused, incremental commits
- [ ] Write/update tests for new functionality
- [ ] Update documentation if needed
- [ ] Ensure CI passes locally

### PR Description Template
```markdown
## Summary
Brief description of changes and motivation.

## Changes Made
- List key changes
- Include any breaking changes
- Note new dependencies

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing performed

## Documentation
- [ ] Updated relevant docs
- [ ] Added code comments for complex logic

## Checklist
- [ ] Follows coding standards
- [ ] No merge conflicts with target branch
- [ ] CI checks pass
```

### Review Process
- All PRs require at least one review
- Address review feedback promptly
- Keep PR scope focused and reviewable
- Be open to suggestions and iteration

## Code Standards

### C++ Guidelines
- Follow C++17 standards
- Use RAII principles
- Prefer smart pointers over raw pointers
- Keep functions focused and testable
- Use meaningful variable names
- Add Doxygen comments for public APIs

### Python Guidelines  
- Follow PEP 8 style guide
- Use type hints where appropriate
- Write docstrings for public functions
- Keep bindings thin - logic should be in C++

### Testing
- Write unit tests for new functionality
- Include integration tests for cross-component features
- Use descriptive test names that explain what's being tested
- Mock external dependencies appropriately

## Documentation Standards
- Keep README concise and up-to-date
- Use MkDocs format for detailed documentation
- Include code examples in docs
- Update API reference when adding public interfaces

## Getting Help
- Check existing GitHub issues before creating new ones
- Use discussions for questions and design proposals  
- Join development chat (link in README) for real-time help
- Tag maintainers if you need guidance on architectural decisions

## Code of Conduct
- Be respectful and inclusive
- Focus on constructive feedback
- Help newcomers learn the codebase
- Celebrate contributions of all sizes

Thank you for contributing to Kirsh! 🚀