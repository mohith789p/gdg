# app.py — Streamlit dashboard

Overview

`app.py` implements the project's interactive dashboard. It lets you create graphs, run classical and quantum solvers (Gurobi / QAOA), and visualize results with interactive Plotly/Matplotlib figures.

Prerequisites

- Python 3.9+ and the project's dependencies. Install from the project root:

```powershell
pip install -r gdg_vit/requirements_win.txt
```

- Optional: Gurobi (for exact Max-Cut) and a CUDA-Q backend. The repo includes a local mock `cudaq` for demo runs.

Quickstart

```powershell
# from the repository root
pip install -r gdg_vit/requirements_win.txt
streamlit run gdg_vit/app.py
```

The dashboard runs on the default Streamlit port (8501). Open http://localhost:8501 in your browser.

UI walkthrough

- Graph controls: choose topology (Random 3-regular, Ring, Star, Erdos-Renyi), number of nodes, and seed.
- Solver controls: run `Max-Cut (Gurobi)` or `QAOA` (uses the configured CUDA-Q backend or the included mock).
- Visualizations: 3D graph view, QAOA landscape, optimization trace, and final partition plot.

API (important functions)

```python
def generate_graph(g_type: str, n: int, s: int) -> Tuple[networkx.Graph, int]:
	"""Create a graph of type `g_type` with ~`n` nodes and seed `s`.
	Returns the created NetworkX graph and the final node count used.
	"""

def plot_graph_3d(G, partition_sets, title: str):
	"""Return a Plotly 3D figure visualizing `G` with nodes colored by `partition_sets`.
	"""

def plot_landscape(n_layers: int):
	"""Return a synthetic Plotly surface for visualizing a QAOA-like cost landscape.
	"""
```

Examples

- Demo: select `Random 3-Regular`, `n = 12`, `p = 1`, run QAOA — inspect the 3D graph and optimization trace.
- To reproduce a published figure, use the `Results` CSV files under `gdg_vit/results/` with the plotting utilities in `gdg_vit/src/general.py`.

Troubleshooting

- If Gurobi calls fail, ensure Gurobi is installed and licensed. Fall back to heuristic solvers in `gdg_vit/src/utilities.py`.
- If CUDA-Q isn't available, the bundled mock (`gdg_vit/cudaq.py`) will run. See the CUDA-Q mock docs for behavioral differences.

Source

- Implementation: [gdg_vit/app.py](gdg_vit/app.py)
- Graph utilities: [gdg_vit/src/utilities.py](gdg_vit/src/utilities.py)

Contributing

- Small doc fixes, additional examples, and self-contained demos are welcome. Open an issue or PR with a focused change.
