# EIGENWORLD

**Causal-Topological Intelligence for Complex Systems**

EIGENWORLD detects hidden mathematical structure in complex dynamical systems, predicts phase transitions before they happen, and computes minimum-cost interventions to change a system's trajectory. It assembles five techniques from computational mathematics, algebraic topology, and dynamical systems theory into a single deployable framework — a combination that has not been attempted before.

Validated on S&P 500 market data (2004–2010). Primary result: **a 19-day precursor signal before the Lehman Brothers collapse**.

---

## Architecture — 5 Layers

| Layer | Technique | Purpose | Status |
|-------|-----------|---------|--------|
| 1 | **Diffusion Maps** | Find the true geometric manifold of the system | ✅ Complete |
| 2 | **Koopman EDMD** | Lift nonlinear dynamics to a linear operator; track stability | 🔧 In Progress |
| 3 | **Persistent Homology** | Track topological shape changes over time | ⬜ Planned |
| 4 | **Causal Emergence** | Find the scale where causation is strongest | ⬜ Planned |
| 5 | **Manifold Surgery** | Compute minimum-cost interventions to shift trajectory | ⬜ Planned |

### Layer 1 — Diffusion Maps
Constructs a Gaussian kernel over data windows, normalizes to a Markov matrix, and eigendecomposes to extract diffusion coordinates — a nonlinear dimensionality reduction that preserves the intrinsic geometry of the data manifold. Adaptive epsilon via the median heuristic ensures scale-invariance across market regimes.

**Result:** Spectral entropy of the Markov eigenvalue spectrum reaches a minimum of **1.9719 on 2008-08-27**, exactly 19 days before the Lehman Brothers collapse on 2008-09-15. The entropy decline from mid-2007 onward tracks the progressive locking of the market into a collapse attractor.

### Layer 2 — Koopman EDMD
Extended Dynamic Mode Decomposition on diffusion coordinates (Giannakis-Majda 2012 architecture). Approximates the infinite-dimensional Koopman operator as a finite matrix, whose eigenvalues encode stability: eigenvalues migrating toward the unit circle indicate the system is approaching a critical transition.

**Result:** Stability margin compresses by ~45% in the pre-crash regime compared to stable periods — the system moves measurably closer to the stability boundary before collapse.

### Layers 3–5
Persistent Homology (Vietoris-Rips filtration via Ripser), Causal Emergence (effective information maximization), and Manifold Surgery (constrained optimization on the manifold) are planned but not yet implemented.

---

## Headline Result

```
Spectral entropy minimum:  1.9719
Date of minimum:           2008-08-27
Lehman Brothers collapse:  2008-09-15
Lead time:                 19 days

Signal trajectory:
  2004–2006:  Stable regime, entropy ~2.05–2.10
  July 2007:  Brief spike to 2.17 (system exploring new modes)
  2007–2008:  Progressive decline (collapse attractor forming)
  Aug 2008:   Minimum at 1.9719 (maximum geometric compression)
  2009:       Recovery to 2.15–2.17
```

---

## Setup

### Prerequisites
- Python 3.11 (tested with 3.11.9)
- No GPU required — all computations are CPU-optimized

### Installation

```bash
# Clone the repository
git clone https://github.com/SaarthakManocha/eigenworld.git
cd eigenworld

# Create virtual environment
python -m venv eigenworld_env

# Activate (Windows)
eigenworld_env\Scripts\activate
# Activate (Linux/Mac)
source eigenworld_env/bin/activate

# Install dependencies
pip install -r requirements.txt

# Verify environment
python verify.py
```

### Download Data

```bash
# Run the data notebook or use yfinance directly
# The notebook downloads S&P 500 OHLCV data (2004–2010)
jupyter notebook eigenworld/notebooks/00_data.ipynb
```

### Run

```bash
# Layer 1 — Diffusion Maps pipeline
python -m eigenworld.manifold.pipeline

# Layer 2 — Koopman EDMD pipeline (in progress)
python -m eigenworld.koopman.pipeline

# Validation notebooks
jupyter notebook eigenworld/notebooks/01_diffusion_maps.ipynb
```

---

## Hardware Constraints

This project is designed to run on consumer hardware. All heavy computations enforce strict limits:

- **Diffusion Map kernel matrix:** max 2000 points (O(n²) memory)
- **Persistent Homology:** max 500 points (Ripser only, never GUDHI)
- **Causal Emergence (PyPhi):** max 5 nodes (combinatorial explosion)
- **Koopman SVD:** truncated at rank ≤ 50 with condition number threshold

Tested on: Intel i7-1065G7 (4 cores, 8 threads), 16GB RAM, no GPU.

---

## Project Structure

```
eigenworld/
├── agents.md                     # Project bible and agent instructions
├── progress.md                   # Session handoff log
├── verify.py                     # Environment health check
├── requirements.txt              # Python dependencies
├── .python-version               # Python version pin
├── eigenworld/
│   ├── manifold/
│   │   ├── diffusion.py          # DiffusionMap — Gaussian kernel, Markov matrix, eigendecomposition
│   │   ├── metrics.py            # Spectral entropy, spectral gap, manifold summary
│   │   └── pipeline.py           # Sliding window pipeline over OHLCV data
│   ├── koopman/
│   │   ├── edmd.py               # KoopmanEDMD — Extended Dynamic Mode Decomposition
│   │   ├── pipeline.py           # Sliding window Koopman stability analysis
│   │   └── diagnose.py           # Diagnostic experiments (reference)
│   ├── topology/                 # Phase 3 — Persistent Homology (planned)
│   ├── causal/                   # Phase 4 — Causal Emergence (planned)
│   ├── surgery/                  # Phase 5 — Manifold Surgery (planned)
│   └── api/                      # Phase 6 — FastAPI backend (planned)
├── notebooks/
│   ├── 00_data.ipynb             # Data download
│   └── 01_diffusion_maps.ipynb   # Layer 1 validation
└── data/                         # Generated data (gitignored)
    ├── sp500.csv                 # S&P 500 2004–2010 OHLCV
    └── manifold_metrics.csv      # Layer 1 output (46 windows)
```

---

## Mathematical References

- Coifman, R.R. & Lafon, S. (2006). *Diffusion maps.* Applied and Computational Harmonic Analysis, 21(1), 5–30.
- Giannakis, D. & Majda, A.J. (2012). *Nonlinear Laplacian spectral analysis for time series with intermittency and low-frequency variability.* PNAS, 109(7), 2222–2227.
- Williams, M.O., Kevrekidis, I.G. & Rowley, C.W. (2015). *A data-driven approximation of the Koopman operator.* Journal of Nonlinear Science, 25, 1307–1346.
- Gidea, M. & Katz, Y. (2018). *Topological data analysis of financial time series: Landscapes of crashes.* Physica A, 491, 820–834.
- Hoel, E.P., Albantakis, L. & Tononi, G. (2013). *Quantifying causal emergence shows that macro can beat micro.* PNAS, 110(49), 19790–19795.

---

## License

This project is for research and educational purposes.
