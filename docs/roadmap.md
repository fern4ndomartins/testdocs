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

