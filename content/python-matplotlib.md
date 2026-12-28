---
title: "matplotlib"
slug: python-matplotlib
lang: python
category: visualization
tags: [matplotlib, pyplot, plt, subplots, axes, figure, plot, scatter, imshow, colorbar, spines, ticks, annotate, savefig]
level: beginner
order: 1
source_slides: "CursP_2.pdf 17-19, 46, 51-62"
packages:
  - name: matplotlib
    version: "3.10.8"
language_version: "Python 3.14"
last_verified: "2026-12-28"
summary: "Lines, points, images and grids of plots; ticks, spines, annotations and export, using the Axes interface."
sources:
  - title: "Matplotlib: Quick start guide"
    url: "https://matplotlib.org/stable/users/explain/quick_start.html"
  - title: "Matplotlib: Axes API"
    url: "https://matplotlib.org/stable/api/axes_api.html"
---

## TL;DR
- Start with `fig, ax = plt.subplots()`: `ax` draws, `fig` holds the size and saves the file.
- Setters start with `set_`: `ax.set_xlim()`, `ax.set_xticks()`, `ax.set_title()`.
- Call `fig.savefig()` before `plt.show()`.
- Looking for a `plt.*` command? See [Pyplot ↔ Axes](#/python/python-matplotlib/pyplot-axes).

## Install and import
```bash
pip install matplotlib
```
```python
import matplotlib.pyplot as plt
```

## Draw
### Lines, points & styles
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 256)
fig, ax = plt.subplots(figsize=(8, 4), dpi=100)
ax.plot(x, np.cos(x), color="royalblue", linewidth=2.5, label="cos")
ax.plot(x, np.sin(x), color="tomato", linestyle="--", label="sin")
ax.plot(x[::16], np.sin(x[::16]), "o", color="tomato", markersize=4)
ax.set(title="Sine and cosine", xlabel="x", ylabel="f(x)")
ax.legend(loc="upper left", ncols=2)
ax.grid(alpha=0.2)
plt.show()
```

| Parameter | Values |
|---|---|
| `linestyle` / `ls` | `"-"` solid, `"--"` dashed, `":"` dotted, `"-."` dash-dot |
| `marker` | `"o"` circle, `"s"` square, `"^"` triangle, `"x"` cross |
| `linewidth` / `lw` | line width in points |
| `markersize` / `ms` | marker size in points, for `plot` |
| `s` | marker size in points squared, for `scatter` |
| `alpha` | opacity from 0 to 1 |
| `"o"` / `"o-"` | points only / points with a line |

### Images: imshow & colorbar
`origin="lower"` puts row 0 at the bottom, `"upper"` at the top. `vmin` and `vmax` set the limits of the color scale.
```python plot
import numpy as np
import matplotlib.pyplot as plt

image = np.random.default_rng(42).random((30, 30))
fig, ax = plt.subplots(figsize=(5, 4))
im = ax.imshow(image, cmap="hot", origin="lower", vmin=0, vmax=1)
fig.colorbar(im, ax=ax, label="Intensity")
ax.set(title="30 × 30", xlabel="Column", ylabel="Row")
plt.show()
```

### Curve fitting: points + fitted line
For a smooth line, evaluate the fit on an ordered grid `t`, not on the observed `x`.
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 1, 20)
y = np.cos(x) + np.random.default_rng(42).normal(0, 0.05, x.size)
fit = np.poly1d(np.polyfit(x, y, deg=3))
t = np.linspace(x.min(), x.max(), 200)

fig, ax = plt.subplots(figsize=(6, 3))
ax.plot(x, y, "o", label="Observed")
ax.plot(t, fit(t), "-", label="Cubic fit")
ax.legend()
plt.show()
```
How `polyfit` and `poly1d` work: [numpy, Polynomials & fitting](#/python/python-numpy/polynomials-fitting).

## Axes and annotations
### Axis limits, ticks & labels
Text between `$` signs is MathText; the `r` prefix keeps the backslashes.
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 256)
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(x, np.sin(x))
ax.set_xlim(x.min() * 1.1, x.max() * 1.1)
ax.set_ylim(-1.15, 1.15)
ticks = [-np.pi, -np.pi/2, 0, np.pi/2, np.pi]
labels = [r"$-\pi$", r"$-\pi/2$", "0", r"$\pi/2$", r"$\pi$"]
ax.set_xticks(ticks, labels=labels)
ax.set_yticks([-1, 0, 1], labels=["-1", "0", "+1"])
ax.tick_params(axis="both", labelsize=11)
plt.show()
```

### Spines: axes through zero
Spines are the four border lines. Hide two, move two to `0`.
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 256)
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(x, np.sin(x))
ax.set_xticks([-2, -1, 1, 2])
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
ax.spines["bottom"].set_position(("data", 0))
ax.spines["left"].set_position(("data", 0))
ax.xaxis.set_ticks_position("bottom")
ax.yaxis.set_ticks_position("left")
ax.set_yticks([-1, -0.5, 0.5, 1])
for label in ax.get_xticklabels() + ax.get_yticklabels():
    label.set_fontsize(10)
    label.set_bbox(dict(facecolor="white", edgecolor="none", alpha=0.7))
plt.show()
```

### Scatter, guides & annotations
`xy` is the point; `xytext` here shifts the text from it, in points.
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 256)
t = 2 * np.pi / 3
y = np.sin(t)
fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(x, np.sin(x), color="tomato", label="sin")
ax.plot([t, t], [0, y], "--", color="gray")
ax.scatter([t], [y], s=55, color="tomato", zorder=3)
ax.annotate(
    r"$\sin(2\pi/3)=\sqrt{3}/2$",
    xy=(t, y), xycoords="data",
    xytext=(-96, -72), textcoords="offset points",
    arrowprops=dict(arrowstyle="->", connectionstyle="arc3,rad=.2")
)
ax.legend(loc="upper left")
plt.show()
```
`ax.axvline(t)` draws a line over the full height; `ax.plot([t, t], [0, y])` draws a segment.

## Layout and export
### Subplots: 2 × 2
`axes[row, column]`, counted from 0.
```python plot
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 60)
fig, axes = plt.subplots(2, 2, figsize=(7, 5))
axes[0, 0].plot(x, np.sin(x))
axes[0, 1].plot(x, np.cos(x), "--")
axes[1, 0].scatter(x, np.sin(x), s=8)
axes[1, 1].imshow(np.arange(16).reshape(4, 4), cmap="viridis")
for i, ax in enumerate(axes.flat, start=1):
    ax.set_xticks([])
    ax.set_yticks([])
    ax.text(0.5, 1.04, f"Panel {i}", transform=ax.transAxes,
            ha="center", va="bottom")
fig.tight_layout()
plt.show()
```
`plt.subplot(2, 2, 3)` selects the bottom-left panel, which is `axes[1, 0]` here. A 1 × 2 grid is one-dimensional: use `axes[0]`, `axes[1]`, or pass `squeeze=False` to keep two indices.

### Figure & export
`figsize` is width and height in inches, `dpi` the resolution of raster images. Creates or overwrites two files in the working folder.
```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(8, 4), dpi=100, facecolor="white")
ax.plot([1, 2, 3], [4, 2, 5], "o-")
ax.set(xlabel="Visit", ylabel="Score")
fig.tight_layout()
fig.savefig("scores.png", dpi=300, bbox_inches="tight")
fig.savefig("scores.svg", bbox_inches="tight")
plt.show()
plt.close(fig)
```

## Lookup
### Pyplot ↔ Axes
| pyplot | Axes / Figure |
|---|---|
| `plt.figure(num=1, figsize=(8, 4), dpi=100)` | `fig, ax = plt.subplots(num=1, figsize=(8, 4), dpi=100)`, axes included |
| `plt.gca()` | the current axes; if you have `ax`, use it directly |
| `plt.plot(x, y)` | `ax.plot(x, y)` |
| `plt.scatter(x, y)` | `ax.scatter(x, y)` |
| `plt.imshow(image)` | `ax.imshow(image)` |
| `plt.xlim(lo, hi)`, `plt.ylim(lo, hi)` | `ax.set_xlim(lo, hi)`, `ax.set_ylim(lo, hi)` |
| `plt.xticks(pos, labels)`, `plt.yticks(pos, labels)` | `ax.set_xticks(pos, labels)`, `ax.set_yticks(pos, labels)` |
| `plt.title(title)` | `ax.set_title(title)` |
| `plt.xlabel(name)`, `plt.ylabel(name)` | `ax.set_xlabel(name)`, `ax.set_ylabel(name)` |
| `plt.legend(loc="upper left")` | `ax.legend(loc="upper left")` |
| `plt.annotate(text, xy=(x, y))` | `ax.annotate(text, xy=(x, y))` |
| `plt.text(x, y, text)` | `ax.text(x, y, text)` |
| `plt.tight_layout()` | `fig.tight_layout()` |
| `plt.savefig("plot.png")` | `fig.savefig("plot.png")` |

## Common pitfalls
- **Empty saved file**: `savefig()` was called after `show()` closed the figure.
- **`ax.xlim()` does not exist**: on `ax` the name is `set_xlim()`.
- **Legend is empty**: the lines need `label=...`, then `ax.legend()`.
- **Many figures in a loop** stay in memory; finish with `plt.close(fig)`.

## Further reading
- [Quick start guide](https://matplotlib.org/stable/users/explain/quick_start.html): parts of a figure and both interfaces.
