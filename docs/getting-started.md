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

