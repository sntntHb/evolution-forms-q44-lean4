# Complete Resolution of Question 44 (Forms of Perfect Evolution Algebras)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5012](https://img.shields.io/badge/unsolved--science-PR%20%235012-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5012) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542705.svg)](https://doi.org/10.5281/zenodo.25542705)

**Target Open Problem:** Question 44 (`q:forms`) from I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026):

> **Question 44 (Forms).** Compute $H^1(\Bbbk, \mathbf{Aut}(A))$ for perfect $A$ in terms of the graph and the groups $\Bbbk^\times / (\Bbbk^\times)^N$. Which twisted forms of a perfect evolution algebra are again evolution algebras?

## Main Results

Let $A$ be a finite-dimensional perfect evolution $\Bbbk$-algebra with natural basis $`B = \{e_1, \dots, e_n\}`$, directed graph $\Gamma = \Gamma(A, B)$, weakly connected components $`\Gamma_1, \dots, \Gamma_m`$ of balances $`h_1, \dots, h_m \ge 1`$, and Elduque–Labra short exact sequence
$$1 \longrightarrow \mathbf{D} \xrightarrow{\;\iota\;} \mathbf{Aut}(A) \xrightarrow{\;\rho\;} \Pi \longrightarrow 1,$$
where $`\mathbf{D} \cong \prod_{j=1}^m \mu_{N_j}`$ ($`N_j = 2^{h_j} - 1`$) and $`\Pi \subseteq \operatorname{Aut}(\Gamma) \subseteq S_n`$ is a finite constant group scheme (trivial Galois action).

1. **Exact Characterization of Evolution Twisted Forms (Part 2):**
   A twisted form $`A_\alpha`$ of $A$ (classified by $[\alpha] \in H^1(\Bbbk, \mathbf{Aut}(A))$) is again an evolution algebra over $\Bbbk$ **if and only if**
   $$\rho(\alpha_\sigma) = \mathrm{id} \quad (\forall \sigma \in G_\Bbbk) \quad \Longleftrightarrow \quad \rho_*([\alpha]) = [1] \in H^1(\Bbbk, \Pi) \quad \Longleftrightarrow \quad [\alpha] \in \operatorname{im}\!\big(H^1(\Bbbk, \mathbf{D}) \to H^1(\Bbbk, \mathbf{Aut}(A))\big).$$
   Moreover, every evolution twisted form $`A_\alpha`$ is again **perfect** and has the **exact same directed graph** $`\Gamma(A_\alpha, B') = \Gamma(A, B)`$.

2. **Exact Computation of $H^1(\Bbbk, \mathbf{Aut}(A))$ via Fibers and Norm-Twisted Kummer Quotients (Part 1):**
   Decompose $H^1(\Bbbk, \mathbf{Aut}(A))$ along $`\rho_* : H^1(\Bbbk, \mathbf{Aut}(A)) \to H^1(\Bbbk, \Pi) = \operatorname{Hom}_{\mathrm{cont}}(G_\Bbbk, \Pi) / \text{conj}`$:
   - **Trivial fiber** $`\rho_*^{-1}([1]) = \operatorname{im}(\iota_*)`$ (= all evolution twisted forms): canonically isomorphic to the quotient of $`H^1(\Bbbk, \mathbf{D}) \cong \prod_{j=1}^m \Bbbk^\times / (\Bbbk^\times)^{2^{h_j} - 1}`$ by the twisted monomial-power action of $\Pi$ (via conjugation and the connecting map $\delta : \Pi \to H^1(\Bbbk, \mathbf{D})$).
   - **General fiber** $`\rho_*^{-1}([\psi])`$ over $[\psi] \in H^1(\Bbbk, \Pi)$: non-empty iff the lifting obstruction $\Delta([\psi]) \in H^2(\Bbbk, \mathbf{D}^\psi)$ vanishes (always satisfied when the Elduque–Labra sequence splits over $\Bbbk$, and genuinely non-trivial in general, e.g., for $`1 \to \mu_3 \to \mathbb{Z}/9 \to \mathbb{Z}/3 \to 1`$). When non-empty, $`\rho_*^{-1}([\psi])`$ is the quotient of $H^1(\Bbbk, \mathbf{D}^\psi)$ by the centralizer $`C_\Pi(\psi)`$.
   - **Explicit formula for $H^1(\Bbbk, \mathbf{D}^\psi)$:** Grouping components into $\psi$-orbits $O$ with fixed fields $`L_O`$, balances $`h_O`$, and cyclic shift characters of order $`d_O \mid h_O`$ (giving cyclic extensions $`K_O / L_O`$ with generator $`\tau_O`$),
     $$H^1(\Bbbk, \mathbf{D}^\psi) \;\cong\; \prod_O K_O^\times \big/ \big\{ x^{2^{h_O / d_O}} \tau_O(x)^{-1} : x \in K_O^\times \big\},$$
     which reduces to $`\prod_O L_O^\times / (L_O^\times)^{2^{h_O} - 1}`$ whenever $`d_O = 1`$.

## Deliverables

- `EvolutionForms.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms, 2,657 lines) proving Dedekind's lemma, Hilbert's Theorem 90, uniqueness of natural bases, Galois invariance of $\rho$, non-abelian $H^1$ exact sequences and Serre twisting, the exact evolution twisted-form characterization, graph preservation, the Mersenne GCD identity, Kummer theory, the norm-twisted Kummer formula, and concrete certified examples ($\Bbbk \times \Bbbk$ and $`C_2`$).
- `lean-toolchain` — `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python verification script.
- `REPORT.md` — Full technical report with theorem inventory, axiom audit, and verification details.

## Verification

```bash
lean EvolutionForms.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542705](https://doi.org/10.5281/zenodo.25542705)
- **Concept DOI (all versions):** [10.5281/zenodo.25542704](https://doi.org/10.5281/zenodo.25542704)
- **Zenodo Record:** https://zenodo.org/record/25542705
