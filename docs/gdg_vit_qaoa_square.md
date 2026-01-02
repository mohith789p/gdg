# QAOA_square.py — Hierarchical / divide-and-conquer QAOA

Overview

`QAOA_square.py` implements a pragmatic scaling strategy for QAOA: recursively partition the problem, solve subproblems with QAOA, and stitch solutions to produce a global approximate solution. This is useful when full-size QAOA is infeasible.

Quick example

```python
from gdg_vit.src.QAOA_square import qaoa_square
from gdg_vit.src.utilities import generate_regular_3_graph, Graph

G_nx, edges = generate_regular_3_graph(36, seed=0)
graph = Graph(v=list(G_nx.nodes()), edges=edges)
cost, solution = qaoa_square(graph, depth=2, sub_size=9)
```

API

```python
def qaoa_square(G: Graph, depth: int = 1, sub_size: int = 10, partition_method: str = 'random'):
	"""Hierarchical QAOA flow: partition until sub_size and solve each part with QAOA.
	Returns an aggregated cost and the merged solution structure.
	"""
```

Notes

- The method trades optimality for scalability; tuning `depth` and `sub_size` affects both runtime and solution quality.
- Use `partition_method='modularity'` for community-aware splits when structure exists.

Source

- [gdg_vit/src/QAOA_square.py](gdg_vit/src/QAOA_square.py)

- `gdg_vit/src/QAOA.py` and `gdg_vit/src/utilities.py`
