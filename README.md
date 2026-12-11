# Affirmative Resolution of Dilworth–Girardi Problem 5.9: Original Tsirelson Space Has Property $(D_1)$ (`arXiv:1607.07787`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4734](https://img.shields.io/badge/unsolved--science-PR%20%234734-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4734)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990784.svg)](https://doi.org/10.5281/zenodo.24990784)
[![Verify Lean 4](https://github.com/sntntHb/tsirelson-dual-d1-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/tsirelson-dual-d1-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) affirmative resolution of **Problem 5.9 (Dilworth–Girardi, 2001)** in J. Rodríguez, *Open problems in Banach spaces and measure theory* (`arXiv:1607.07787`, `ARXM-30107`).

## Main Result

Problem 5.9 asks whether there exist infinite-dimensional reflexive Banach spaces with property $(D_1)$ (every $L^1([0,1], X)$-bounded, scalarly-null-in-measure sequence has a scalarly-null-a.e. subsequence).

**Theorem:** The original Tsirelson space $T^{\ast}$ (dual of Figiel–Johnson's Tsirelson space $T$) is an infinite-dimensional reflexive Banach space enjoying property $(D_1)$ (and hence $(D_p)$ for all $1 \le p \le \infty$).

The proof combines gliding-hump block reduction, the Brooks–Chacon Biting Lemma, fast subsequence extraction matched to the uniform tail modulus $\eta(M)$, Schreier-admissible sorted-block pigeonhole bounds, and Borel–Cantelli summability. All core combinatorial-analytic theorems are formalized in [`DilworthGirardiD1.lean`](DilworthGirardiD1.lean) (1,726 lines, 6 main exported theorems audited to standard axioms only).

*Scope note:* Completely disjoint from Kadets–Kadets Problem 3.3 (open PR `#2847`).

## Files

- [`DilworthGirardiD1.lean`](DilworthGirardiD1.lean) — 1,726-line standalone pure Lean 4 (`Init`-only) formalization.
- [`verify_all.py`](verify_all.py) — portable stdlib-only exact rational Tsirelson norm, Schreier admissibility, sorted-block summability, biting-lemma tail, and Lean purity verifier.
- [`REPORT.md`](REPORT.md) — complete self-contained mathematical proof and formalization report.

## Verification

```bash
lean DilworthGirardiD1.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
