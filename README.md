# XGBoost: Watch the Machine Think

An interactive 3D visualization of how XGBoost trains, built to make gradient boosting intuitive.

![Three.js](https://img.shields.io/badge/Three.js-black?logo=threedotjs) ![D3.js](https://img.shields.io/badge/D3.js-F9A03C?logo=d3dotjs&logoColor=white) ![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)

## What is this?

XGBoost builds an ensemble of decision trees, one at a time, where each new tree corrects the mistakes of all previous trees. It uses a **second-order Taylor expansion** of the loss function to efficiently find optimal corrections — using both the slope (gradient) and curvature (hessian) to estimate the best step.

This visualization lets you **watch that process happen** in real time, in 3D.

## Features

**3D Training View** — 64 glowing data points sampled from a wavy surface. A translucent prediction surface starts flat and morphs to fit the data as trees are added. Orbit, zoom, and rotate freely.

**Residual Beams** — Vertical lines connecting each data point to the prediction surface. Blue = under-predicting, red = over-predicting. Brighter = bigger error. Watch them shrink as the model improves.

**Taylor Lens** — Click any data point to see the math. The actual loss curve (cyan) vs. the Taylor approximation (orange parabola), with the optimal correction step (green dot). This is the core of how XGBoost decides what each tree should predict.

**Animated Tree Splits** — Watch orange planes sweep through the feature space as the algorithm searches for the best partition. Data points flash to show which side of the split they fall on.

**Train vs. Test Loss** — 50 held-out test points track generalization. When the test loss diverges from train loss, you're overfitting — a lesson you can see in real time by cranking up tree depth.

**Leaderboard** — Save runs with custom names and compete for the lowest test loss. Persists across sessions via localStorage. Medals for top 3.

**Educational Hovers** — Hover any element for an explanation. A toggleable guide panel breaks down every visual component.

## Getting Started

No build step. Just open `index.html` in a browser.

```
open index.html
```

Or serve it:

```
npx serve .
```

### Controls

| Input | Action |
|-------|--------|
| `Space` | Step (add one tree) |
| `P` | Play / Pause |
| `R` | Reset |
| Click a point | Open Taylor Lens |
| Drag | Orbit camera |
| Scroll | Zoom |

### Sliders

- **Learning Rate** — How much each tree contributes (lower = more conservative)
- **Max Depth** — Tree complexity (deeper = more specific but risk overfitting)
- **Speed** — Animation pace

## How XGBoost Works (the short version)

1. Start with a flat prediction (the mean)
2. Compute the **gradient** (slope of loss) and **hessian** (curvature) at each data point
3. Build a decision tree on these values, splitting the feature space to group similar errors
4. Each leaf's prediction: `w = -G/(H+λ)` — the minimum of the Taylor approximation
5. Update predictions: `ŷ += learning_rate × tree_prediction`
6. Repeat

The Taylor expansion trick means XGBoost never needs to evaluate the full loss function during tree building — just simple arithmetic on g and h values.

## Tech

Single `index.html` file, no dependencies beyond CDN:

- [Three.js](https://threejs.org/) — 3D rendering, bloom post-processing, orbit controls
- [D3.js](https://d3js.org/) — Taylor Lens charts, loss sparklines
- Vanilla JS — XGBoost algorithm, UI

## License

MIT
