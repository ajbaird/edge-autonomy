# Embedded Autonomy

*Estimation, Planning, Learning, and Perception at the Edge*

An open, mathematically detailed online book about deploying advanced autonomy algorithms on embedded edge
hardware. It covers Kalman filters, route planning, learned policies, and perception models.

📖 **Read online:** https://austinbaird.dev/edge-autonomy/

## Structure

| Part | Theme |
|---|---|
| M | Mathematical background: linear algebra, calculus, probability, dynamical systems, optimization, ML basics |
| 0 | Foundations: edge hardware, numerics, Bayes filters and Lie groups, toolchain |
| I | Estimation and planning: Kalman filters (KF/EKF/UKF/ESKF), particle filters, factor graphs, A*, RRT*, MPC |
| II | Policy discovery and execution: MDPs, PPO/SAC, model-based RL, imitation, sim-to-real, quantization, safety filters |
| III | Perception and detection: camera geometry, VO, efficient CNNs, detection, event cameras, spiking networks / neuromorphic, depth, point clouds, tracking, TensorRT and Akida |

Every chapter goes **derivation → Python reference → C/C++ implementation → profiling on target**.

## Repository layout

```
myst.yml                 Book configuration, table of contents, shared math macros
content/                 Chapters (MyST Markdown / notebooks), including Python reference code
code/                    Deployable C++ for edge devices, one module per chapter
references.bib           Bibliography
.github/workflows/       GitHub Pages deployment
```

## Building locally

Requires Python ≥ 3.9 and Node.js 24 (LTS).

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter-book start        # live-reloading preview at http://localhost:3000
jupyter-book build --html # static site in _build/html
```

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub
Pages. In the repository settings, set **Pages → Source** to **GitHub Actions**.

## License

Text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code is licensed under MIT (see `LICENSE`).
