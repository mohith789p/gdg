# utilities.py — Graph data structures & solvers

Overview

`utilities.py` provides a compact Graph container, graph generation utilities, partitioning helpers, classical solvers (Gurobi), and helpers used across the experiments and demos.

Prerequisites

- `networkx`, `numpy` and (optionally) `gurobipy` for the exact solver. Install project requirements:

```powershell
pip install -r gdg_vit/requirements_win.txt
```

Quick examples

```python
from gdg_vit.src.utilities import Graph, generate_regular_3_graph, get_cost

# generate a 3-regular graph with 10 nodes
G_nx, edges = generate_regular_3_graph(10, seed=42)
graph = Graph(v=list(G_nx.nodes()), edges=edges)

# evaluate a binary partition string
cost = get_cost([0,1,0,1,0,1,0,1,0,1], graph)
print('cut edges:', cost)
```

API (selected)

```python
class Graph:
	def __init__(self, v: list = None, edges: list = None, adjoint = None):
		"""Container with `v`, `n_v`, `e`, `adj` and `v2i` (vertex->index).
		Use `graph_partition(n, policy='random')` to split into subgraphs.
		"""

def generate_regular_3_graph(n_nodes: int, seed: int):
	"""Return (networkx_graph, edges) for a random 3-regular graph."""

def get_cost(x_vec, graph):
	"""Compute number of cut edges for binary vector `x_vec` on `graph`."""

def max_cut_gurobi(graph):
	"""Solve Max-Cut with Gurobi. Returns `(objVal, (group0, group1))` or raises if Gurobi not available."""
```

Notes & best practices

- When Gurobi is unavailable, prefer using heuristic partitions or the QAOA pipeline for approximate solutions.
- `Graph.graph_partition` supports `random` and modularity-based policies; use modularity for community-aware partitions.

Source

- [gdg_vit/src/utilities.py](gdg_vit/src/utilities.py)
