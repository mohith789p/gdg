# QAOA.py — Quantum Approximate Optimization Algorithm

Overview

`QAOA.py` provides a compact QAOA pipeline: construct the problem Hamiltonian from a `Graph` instance, define a parameterized circuit (kernel), perform classical optimization (COBYLA by default), and sample/score the final circuit.

Prerequisites

- A CUDA-Q backend or the included mock (`gdg_vit/cudaq.py`). Optional: a CUDA-enabled machine for accelerated sampling.

Quickstart

```python
from gdg_vit.src.QAOA import qaoa
from gdg_vit.src.utilities import generate_regular_3_graph, Graph

G_nx, edges = generate_regular_3_graph(8, seed=1)
graph = Graph(v=list(G_nx.nodes()), edges=edges)
best_cut, bitstring = qaoa(graph, shots=1000, layer_count=1)
print(best_cut, bitstring)
```

API (selected)

```python
def get_hamiltonian(edges):
	"""Return a Hamiltonian operator constructed from `edges` (CUDA-Q operator).
	"""

def qaoa(G: Graph, shots: int = 1000, layer_count: int = 1, const = 0, save_file = False):
	"""Run the QAOA pipeline on `G`.
	Returns `(best_cut_value, best_bitstring)` and optionally writes results when `save_file=True`.
	"""
```

Notes

- The optimizer and sampler are pluggable: you can replace the optimizer with a different classical routine or switch to the real CUDA-Q runtime by installing its package and adjusting imports.
- Results are stochastic; for reproducibility seed the mock or the real backend where applicable.

Source

- [gdg_vit/src/QAOA.py](gdg_vit/src/QAOA.py)

- Utilities: `gdg_vit/src/utilities.py`
