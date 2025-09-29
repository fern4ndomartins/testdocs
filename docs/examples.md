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

