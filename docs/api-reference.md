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

