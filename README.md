# Formal Mathematics & Computational Number Theory

Student researcher interested in **computational number theory**, **real & complex analysis**, **chromatic graph theory**, **combinatorics on words**, and **formal theorem proving (Lean 4 / Mathlib4)**. I pair high-performance C++20/OpenMP solvers, PARI/GP, and AI-assisted agent workflows (Google Antigravity) with strict Lean 4 kernel verification.

---

## Featured Formal Proofs & Projects

- **Dirac's 1970 Conjecture (`k = 4, r = 1`, Erdős #944):** Independently discovered a **68-vertex, 204-edge triangle-free Cayley graph on $\mathbb{Z}_{17} \rtimes \mathbb{Z}_4$** using an offline C++20 OpenMP solver and proved 4-vertex-criticality with 0/204 critical edges inside the Lean 4 kernel (`rfl` bridge, 25.7s, 0 `sorry`, 0 `native_decide`) — [PR #171](https://github.com/conjectures-io/conjectures-contribution/pull/171).
- **Ben Green's Open Problem #15 (Independent Full Lean 4 Proof):** Self-contained 125-Lipschitz witness via a 4-uniform substitution, centered eigenvector, and 876-context kernel certificate discharging `Green15.green_15` by `rfl` — [`green15-lean4-proof`](https://github.com/acikgozibrahim032-hub/green15-lean4-proof).
- **Erdős Problem #686 ($N = 25$):** First unconditional **odd-$k$ Lean 4 closure (`k = 3`, 3,113 lines)** via Thue–Mordell descent, continued fractions, and Padé/Euler-integral bounds ([PR #154](https://github.com/conjectures-io/conjectures-contribution/pull/154)), plus universal even-$k$ sign theorem ($\operatorname{lc}(R_r) < 0$ via Cauchy–Goursat contour integration) and super-quadratic lower bound ([PR #157](https://github.com/conjectures-io/conjectures-contribution/pull/157)).
- **NASA Space Apps Challenge 2026 (Cambridge):** Collaborative computational project — [`keremsumer2010-tech/aseltech`](https://github.com/keremsumer2010-tech/aseltech).

---

## All Verified Lean 4 Contributions (18 Pull Requests)

Every contribution below is standalone, `sorry`-free, `native_decide`-free, verified against the pinned `formal-conjectures` (Lean v4.33.1 / Mathlib) toolchain, and audited via `#print axioms` to depend strictly on `[propext, Classical.choice, Quot.sound]`.

| PR | Target & Summary | Status |
| :---: | :--- | :---: |
| [#171](https://github.com/conjectures-io/conjectures-contribution/pull/171) | erdos-944 (Dirac conjecture k = 4, r = 1 via 68-vertex Z_17 ⋊ Z_4 Cayley graph) | `OPEN` |
| [#170](https://github.com/conjectures-io/conjectures-contribution/pull/170) | erdos-942 (powerful_limsup) | `OPEN` |
| [#169](https://github.com/conjectures-io/conjectures-contribution/pull/169) | erdos-317-variants-claim2 (claim2_inequality) | `OPEN` |
| [#168](https://github.com/conjectures-io/conjectures-contribution/pull/168) | erdos-889-variants-general (v0_gt_1) | `OPEN` |
| [#167](https://github.com/conjectures-io/conjectures-contribution/pull/167) | erdos-1056 (verified finite witnesses for k = 2..8) | `OPEN` |
| [#166](https://github.com/conjectures-io/conjectures-contribution/pull/166) | erdos-770-parts-i (h_eq_add_one & odd_h_unbounded) | `OPEN` |
| [#165](https://github.com/conjectures-io/conjectures-contribution/pull/165) | wikipedia-gausscircleproblem-error-isbigo (Gauss error bound & Jacobi floor formula) | `OPEN` |
| [#164](https://github.com/conjectures-io/conjectures-contribution/pull/164) | erdos-887-parts-ii (Rosenfeld infinite family) | `OPEN` |
| [#163](https://github.com/conjectures-io/conjectures-contribution/pull/163) | erdos-886 (Rosenfeld bound & infinite family) | `OPEN` |
| [#162](https://github.com/conjectures-io/conjectures-contribution/pull/162) | erdos-10 (two_pows covering system & grechuk_example) | `OPEN` |
| [#161](https://github.com/conjectures-io/conjectures-contribution/pull/161) | erdos-944 (Dirac conjecture k = 5, r = 1 via C_17(1,3,4,5)) | `OPEN` |
| [#160](https://github.com/conjectures-io/conjectures-contribution/pull/160) | erdos-287 (Erdos 1932 max_gap >= 2) | `OPEN` |
| [#159](https://github.com/conjectures-io/conjectures-contribution/pull/159) | erdos-672 (AP reduction, Euler k=4 l=2, Oblath k=5 l=2 & k=3 l=4) | `OPEN` |
| [#158](https://github.com/conjectures-io/conjectures-contribution/pull/158) | erdos-686-variants-twenty-five (k = 24 unconditional exclusion) | `OPEN` |
| [#157](https://github.com/conjectures-io/conjectures-contribution/pull/157) | erdos-686-variants-twenty-five (universal even-k lc(R_r) < 0 & super-quadratic n bound) | `OPEN` |
| [#155](https://github.com/conjectures-io/conjectures-contribution/pull/155) | erdos-686-variants-twenty-five (general bounds, prime-removal, even-k framework, k = 18, 20) | `OPEN` |
| [#154](https://github.com/conjectures-io/conjectures-contribution/pull/154) | erdos-686-variants-twenty-five (k = 3 full unconditional proof) | `OPEN` |
| [#153](https://github.com/conjectures-io/conjectures-contribution/pull/153) | erdos-686-variants-twenty-five (k = 6, 14, 16) | `OPEN` |

---

## Toolchain & Methodology

- **Formal Verification:** Lean 4, Mathlib4, `FormalConjectures`, automated axiom & forbidden-token auditing (`verify_lean.sh`).
- **Computation:** C++20 (OpenMP bit-parallel solvers & sieves), PARI/GP (Thue equations, elliptic curves, 2-Selmer bounds), Python (`SymPy`, `mpmath`, `SciPy`), and AI-assisted formalization workflows (Google Antigravity).
