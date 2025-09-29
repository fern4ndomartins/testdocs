# Kirsh — Distributed ML Orchestrator

Kirsh iis a lightweight distributed machine learning orchestrator implemented in C++ with Python bindings. It is intended for small clusters, home labs, and academic settings where users want to distribute compute across multiple machines without the complexity of Kubernetes, Ray, or enterprise solutions.
(?)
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

