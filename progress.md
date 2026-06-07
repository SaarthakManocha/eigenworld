# EIGENWORLD — Session Progress Log

## Current Status
Phase: 2 — Koopman EDMD (not started)
Last Updated: 19/05/2026

## Phase 1 — COMPLETE AND SEALED ✅
DO NOT REVISIT. All files verified. Notebook clean.

Files:
  eigenworld/manifold/diffusion.py  — DiffusionMap, adaptive epsilon, 
                                      Nystrom extension, 2000pt cap
  eigenworld/manifold/metrics.py    — spectral_entropy, spectral_gap,
                                      eigenvalue_decay, manifold_summary
  eigenworld/manifold/pipeline.py   — ManifoldPipeline sliding window,
                                      saves to data/manifold_metrics.csv
  data/manifold_metrics.csv         — 46 windows, 2004-2010
  data/phase1_validation.png        — validation plot

Verified result:
  Spectral entropy minimum: 1.9719 on 2008-08-27
  Lehman collapse: 2008-09-15
  Lead time: 19 days
  Signal: entropy declines progressively from mid-2007, 
          bottoms at Lehman, recovers through 2009

Pipeline settings (never change these):
  n_components=10, window_size=500, step_size=21
  epsilon_method=median, features always StandardScaled

## Phase 2 — Koopman EDMD (next)
File to build: eigenworld/koopman/edmd.py
Notebook: notebooks/02_koopman.ipynb

Goal: 
  Decompose S&P 500 dynamics into linear Koopman modes.
  Track eigenvalues over time — eigenvalues migrating toward/outside 
  the unit circle = instability nucleating before crash.

Input: raw sp500.csv + data/manifold_metrics.csv
Output: Koopman eigenvalue time series, dominant mode decomposition

Mathematics to implement (pure numpy/scipy, no pykoopman):
  EDMD — Extended Dynamic Mode Decomposition
  1. Build observable matrix Theta(X) — delay embeddings + monomials
  2. Construct data matrices G = Theta(X).T @ Theta(X)
                              A = Theta(X).T @ Theta(X')
  3. Koopman matrix K = pinv(G) @ A via truncated SVD (rank ≤ 50)
  4. Eigendecompose K → eigenvalues (stability), eigenfunctions (modes)
  5. Track |eigenvalue| over sliding windows — crossing 1.0 = instability

## Layer Verification Checklist
- [x] Layer 1: Diffusion map — 19-day precursor signal confirmed
- [ ] Layer 2: Koopman — eigenvalue instability signal in 2007-2008
- [ ] Layer 3: Persistent Homology — topological phase transition
- [ ] Layer 4: Causal Emergence — optimal scale identification  
- [ ] Layer 5: Manifold Surgery — minimum cost intervention

## Known Constraints (Never Violate)
- sklearn must stay at 1.8.0
- pykoopman must never be installed
- Layer 1 kernel matrix: max 2000 points
- Layer 3 persistence: max 500 points, Ripser only
- Layer 4 PyPhi: max 5 nodes
- Koopman SVD: truncated at rank ≤ 50