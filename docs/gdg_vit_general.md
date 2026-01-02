# general.py — Plotting helpers & style

Overview

`general.py` contains Matplotlib rcParam presets and helpers to produce consistent, publication-quality figures used across the repository. Use these helpers to standardize DPI, fonts, and sizing.

Usage

```python
from gdg_vit.src.general import apply_formatting, save_plot

apply_formatting(dpi=300, one_column=True)
# ... create matplotlib figure `fig`
save_plot(fig, 'my_figure', format='pdf')
```

API (selected)

```python
def apply_formatting(dpi=1000, one_column=True, font_size=10, third_height=False):
	"""Apply a set of rcParams for consistent visuals. Adjust `dpi` and layout for publications."""

def save_plot(plot, filename, format='pdf'):
	"""Save `plot` (matplotlib.Figure or axes) into `img/` with `filename.format`."""
```

Best practices

- Use `apply_formatting` at the top of scripts that produce figures.
- Prefer vector formats (PDF, SVG) for publication and PNG for web previews.

Source

- [gdg_vit/src/general.py](gdg_vit/src/general.py)
