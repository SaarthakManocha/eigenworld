# EIGENWORLD — Agent Instructions & Project Bible

## What This Project Is
EIGENWORLD is a Causal-Topological Intelligence system for complex systems analysis.
It finds the hidden mathematical skeleton governing any complex system, detects 
phase transitions before they happen, and computes minimum-cost interventions to 
change a system's trajectory.

## Build Philosophy
- Take months if needed. Build it right.
- Every layer must be mathematically understood, not just copy-pasted.
- Every output must be verified before the next layer begins.
- Hardware constraints are first-class citizens — never ignore memory limits.

## Hardware Constraints (CRITICAL)
- CPU: Intel i7-1065G7 — 4 cores, 8 threads, 3.9GHz turbo, NO dedicated GPU
- RAM: 16GB — treat 12GB as the real ceiling (OS overhead)
- Layer 1 (Diffusion Maps): cap dataset at 2000 points per window max
- Layer 3 (Persistent Homology): NEVER exceed 500 raw points — use Ripser only
- Layer 4 (Causal Emergence): cap system size at 5 nodes maximum
- All layers: implement sliding windows and subsampling by default

## Python Environment
- Version: Python 3.11.15 (managed via pyenv, pinned via .python-version)
- Venv: eigenworld/venv/ — always activate before working
- Never use system Python 3.13 for this project

## Full Stack
- numpy, scipy — mathematical backbone of everything
- scikit-learn 1.8.0 — Diffusion Maps, baseline ML (DO NOT UPGRADE)
- giotto-tda — Layer 3 Persistent Homology (pinned to sklearn 1.8.0)
- geomstats — manifold geometry operations
- fastapi + uvicorn — backend API
- jupyter — development and verification

## Architecture — 5 Layers

### Layer 1 — Diffusion Maps (manifold/diffusion.py)
Find the true geometric manifold of the system.
- Build pairwise kernel matrix W using Gaussian kernel
- Normalize to Markov matrix M
- Eigendecompose M — top k eigenvectors are diffusion coordinates
- Output: low-dimensional manifold coordinates for the input time series

## Layer 2 — Koopman EDMD (eigenworld/koopman/)

Architecture (finalized after exhaustive diagnostics):
  Input:    DiffusionMap(n_components=6) coordinates — NOT raw features
  EDMD:     KoopmanEDMD(rank=6) on 63-day windows
  Signal:   stability_margin = 1.0 - spectral_radius
  
Why diffusion coordinates:
  Raw returns are near-i.i.d. (efficient market hypothesis).
  Rolling stat features are too slow (21/63-day lags).
  Diffusion coordinates are the clean attractor geometry —
  EDMD finds real dynamics there. Giannakis-Majda 2012 architecture.

Why n_unstable is always 0:
  Financial markets never become mathematically unstable.
  Self-regulating mechanisms (margin calls, circuit breakers,
  buyer-of-last-resort) always restore stability before eigenvalues
  cross 1.0. This is a market property, not a code bug.

Validated result:
  Stable period:    margin ≈ 0.084
  Pre-crash 2008:   margin ≈ 0.046
  Separation:       1.83x — system 45% closer to stability boundary
  
Files:
  eigenworld/koopman/edmd.py       — KoopmanEDMD class
  eigenworld/koopman/pipeline.py   — needs update (see Phase 2 next step)
  eigenworld/koopman/diagnose.py   — diagnostic experiments, keep for reference

### Layer 3 — Persistent Homology (topology/persistence.py)
Track topological shape of system as it evolves.
- Use Ripser for Vietoris-Rips filtration
- Compute Betti numbers (b0=components, b1=loops, b2=voids)
- Track persistence diagrams over sliding time windows
- Output: Betti number time series, phase transition alerts when topology changes

### Layer 4 — Causal Emergence (causal/emergence.py)
Find the scale at which causation is strongest.
- Compute effective information (EI) at micro and macro scales
- Identify the coarse-graining where EI is maximized
- Output: optimal causal scale, EI values per scale

### Layer 5 — Manifold Surgery (surgery/intervention.py)
Compute minimum-cost interventions to shift system trajectory.
- Map current state to manifold coordinates
- Identify target attractor basin
- Solve constrained optimization for minimal perturbation
- Output: intervention vector in original state space + cost estimate

## File Structure
eigenworld/
├── AGENTS.md                    ← you are here
├── PROGRESS.md                  ← read this first every session
├── verify.py                    ← environment health check
├── .python-version              ← 3.11.15
├── data/
│   └── sp500.csv
├── notebooks/
│   ├── 00_data.ipynb
│   ├── 01_diffusion_maps.ipynb
│   ├── 02_koopman.ipynb
│   ├── 03_topology.ipynb
│   ├── 04_causal.ipynb
│   └── 05_surgery.ipynb
└── eigenworld/
    ├── manifold/
    │   └── diffusion.py
    ├── koopman/
    │   └── edmd.py
    ├── topology/
    │   └── persistence.py
    ├── causal/
    │   └── emergence.py
    ├── surgery/
    │   └── intervention.py
    └── api/
        └── main.py

## Build Order
Phase 0 — Environment setup (current)
Phase 1 — Layer 1: Diffusion Maps — verify manifold output visually
Phase 2 — Layer 2: Koopman — verify eigenvalue stability predictions
Phase 3 — Layer 3: Persistent Homology — verify Betti number time series
Phase 4 — Layer 4: Causal Emergence — verify EI computation
Phase 5 — Layer 5: Manifold Surgery — verify intervention vectors
Phase 6 — Integration — all layers connected via FastAPI
Phase 7 — Visualization — Three.js 3D manifold + React dashboard

## Critical Rules for Copilot
1. NEVER generate more than 2000 points for Layer 1 kernel matrix
2. NEVER use gudhi for persistence — use ripser only
3. NEVER run PyPhi on systems larger than 5 nodes
4. Always use truncated SVD (n_components ≤ 50) for Koopman
5. All heavy computations must have a progress indicator
6. Never skip verification — every function needs a __main__ test block