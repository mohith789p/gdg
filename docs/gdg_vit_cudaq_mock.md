# cudaq.py — Mock CUDA-Q runtime (development shim)

Overview

`cudaq.py` is a lightweight, deterministic shim of CUDA Quantum primitives included to let the project run on Windows or systems without the official CUDA-Q runtime. It provides the minimal API surface used by the codebase (kernels, sampling, basic optimizer hooks).

When to use this mock

- Local development on machines without CUDA-Q.
- Demos, CI runs, and unit tests where deterministic output is useful.

Behavioral differences vs real CUDA-Q

- The mock simplifies quantum sampling and noise modeling; it returns heuristic or seeded outcomes rather than physically accurate distributions.
- Optimizers produce synthetic/traced histories useful for plotting but not for benchmarking real hardware.

API (high-level)

```python
@kernel
def my_kernel(params, q):
	# kernel body — mock decorator is a no-op for local runs

q = qvector(n)
result = sample(my_kernel, params, shots_count=1000)

# Mock optimizer example (COBYLA-like API)
opt = optimizers.COBYLA()
best_val, best_params = opt.optimize(dimensions, objective_function)
```

Notes

- Use the mock to iterate quickly; switch to the real CUDA-Q backend for performance and realistic sampling.

Source

- [gdg_vit/cudaq.py](gdg_vit/cudaq.py)
