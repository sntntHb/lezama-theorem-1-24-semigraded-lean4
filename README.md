# Refutation of Theorem 1.24 and Corollary 1.25 (ii) in Lezama (2021)

[![Verify Lean 4](https://github.com/sntntHb/lezama-theorem-1-24-semigraded-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/lezama-theorem-1-24-semigraded-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264767.svg)](https://doi.org/10.5281/zenodo.25264767)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234958-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4958)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a complete, machine-verified disproof of **Theorem 1.24** (`theorem16.7.13`, claimed as the solution to **Problem 1**) and **Corollary 1.25 (ii)** (`corollary17.5.14`) in:

> Oswaldo Lezama, *"Some Open Problems in the Context of Skew PBW Extensions and Semi-graded Rings"*, Communications in Mathematics and Statistics **9**(3): 347–378 (2021), DOI: `10.1007/s40304-021-00238-7` (preprint: `arXiv:1908.04880`).

## Main Results

1. **Counterexample 1 (refutes BOTH Theorem 1.24 and Corollary 1.25 (ii) over ANY field $K$, instantiated over $\mathbb{Q}$):**
   Let $B = K[t]$ with the finitely semi-graded ($FSG$) decomposition
   $$B_0 = K, \qquad B_1 = K(t+1), \qquad B_n = K t^n \quad (n \ge 2).$$
   - $B$ is a commutative integral domain, a PID, an $FSG$ ring, and satisfies all four conditions (C1)–(C4).
   - $`\underline{B} = \bigoplus_{d=0}^\infty \operatorname{Hom}_{\mathrm{sgr}\text{-}B}(B, B(d)) \cong K`$ (concentrated in degree $0$), which is left Noetherian and satisfies Artin–Zhang's condition $`\chi_1`$.
   - $Gr(B) \cong K[t]$ and $`\Gamma(\pi(B))_{\ge 0} \cong K[t]`$ (standard $\mathbb{N}$-grading), both left Noetherian and satisfying $`\chi_1`$.
   - The quotient category $\operatorname{qgr}\text{-}\underline{B} = \operatorname{qgr}\text{-}K$ is the **zero category** (every endomorphism set is a singleton), whereas $`\operatorname{qgr}\text{-}Gr(B) \simeq \operatorname{qgr}\text{-}\Gamma(\pi(B))_{\ge 0} \simeq \operatorname{qgr}\text{-}K[t]`$ is **nonzero** ($0 \neq 1$ in $`\operatorname{End}_{\operatorname{qgr}\text{-}K[t]}(\pi(K[t]))`$).
   - Consequently:
     - **Theorem 1.24 is false:** $`\operatorname{qgr}\text{-}\underline{B} \not\simeq \operatorname{qgr}\text{-}\Gamma(\pi(B))_{\ge 0}`$ (`refute_Theorem_1_24`, `refute_Theorem_1_24_Q`).
     - **Corollary 1.25 (ii) is false:** $\operatorname{qgr}\text{-}Gr(B) \not\simeq \operatorname{qgr}\text{-}\underline{B}$ (`refute_Corollary_1_25_ii`, `refute_Corollary_1_25_ii_Q`).
     - Neither $`\operatorname{coker}(\rho: \underline{B} \to \Gamma(\pi(B))_{\ge 0})`$ nor $\operatorname{coker}(\eta: \underline{B} \to Gr(B))$ is right bounded (`coker_rho_not_right_bounded`, `coker_eta_not_right_bounded`).

2. **Counterexample 2 (canonical noncommutative skew PBW extension, refutes Corollary 1.25 (ii)):**
   For the first Weyl algebra $`A_1(\mathbb{Q}) = \mathbb{Q}\langle x, y \rangle / (yx - xy - 1)`$ with its canonical skew PBW semi-graduation $`B_d = \bigoplus_{i+j=d} \mathbb{Q} x^i y^j`$, every element of $`\underline{A_1(\mathbb{Q})}_d`$ lies in $\mathbb{Q} y^d$, so $`\dim_{\mathbb{Q}} \underline{A_1(\mathbb{Q})}_d = 1`$ while $`\dim_{\mathbb{Q}} Gr(A_1(\mathbb{Q}))_d = d + 1`$. Thus $`\operatorname{coker}(\eta: \underline{A_1(\mathbb{Q})} \to Gr(A_1(\mathbb{Q})))`$ is nonzero in every degree $d \ge 1$ (`weyl_Q_coker_eta_not_right_bounded`).

## Files

- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `SemiGradedCounterexample.lean`: standalone `Init`-only Lean 4 formalization (zero external imports, standard axioms only).
- `verify_all.py`: portable Python 3 stdlib-only verification script (exact rational arithmetic checks, hygiene audit, Lean compilation, and axiom verification).
- `REPORT.md`: detailed mathematical exposition, source-paper audit, literature audit through December 2026, and formalization summary.

## Verification

Run the independent verification script:

```bash
python3 verify_all.py
```

Or compile the Lean 4 proof directly:

```bash
lean SemiGradedCounterexample.lean
```
