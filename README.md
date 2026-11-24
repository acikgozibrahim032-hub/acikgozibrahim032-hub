# Formal Mathematics & Computational Number Theory

Independent student researcher working on **formal theorem proving (Lean 4 / Mathlib)**, **Diophantine equations**, **combinatorics**, and **high-performance computational number theory** (C++20 OpenMP, PARI/GP, Python/SymPy).

---

## Verified Lean 4 Contributions (`conjectures-io/conjectures-contribution`)

All proofs below are standalone, `sorry`-free, `native_decide`-free, compiled against the pinned `formal-conjectures` (Lean v4.33.1 / Mathlib) toolchain, and audited via `#print axioms` to depend strictly on standard Lean axioms (`[propext, Classical.choice, Quot.sound]`).

| Problem | Contribution & Key Theorems | Method / Techniques | Pull Request |
| :--- | :--- | :--- | :---: |
| **Erdős #686** ($N = 25$) | **Full unconditional exclusion for $k = 3$** *(first odd-$k$ Lean 4 closure)* | Thue–Mordell descent ($d \mid 15600$), continued-fraction bounds ($y_1 \le 10^{276}$), first-principles Padé/Euler-integral irrationality measure ($y_1 > 10^{276}$) | [#154](https://github.com/conjectures-io/conjectures-contribution/pull/154) |
| **Erdős #686** ($N = 25$) | **Universal even-$k$ sign theorem** ($\operatorname{lc}(R_r) < 0\;\forall r \ge 1$) & **super-quadratic bound** ($k^2 \lfloor\log_2 k\rfloor < 32n + 10k^2 + 24k$) | Upper half-plane Cauchy–Goursat contour integration, Erdős prime-removal, Chebyshev primorial bound | [#157](https://github.com/conjectures-io/conjectures-contribution/pull/157) |
| **Erdős #686** ($N = 25$) | Universal bounds ($k^2 < 14n$, prime-divisor transfer, $v_5$ shift), prime-removal ($k < 2\|P\|$), general even-$k$ framework, and $k \in \{18, 20\}$ exclusions | Polynomial square-completion, $d$-pinching, modular congruences | [#155](https://github.com/conjectures-io/conjectures-contribution/pull/155) |
| **Erdős #686** ($N = 25$) | Unconditional exclusions for $k \in \{6, 14, 16\}$ | Scaled polynomial square-completion, Taylor-shift positivity, $d$-pinching kernel certificates | [#153](https://github.com/conjectures-io/conjectures-contribution/pull/153) |
| **Erdős #686** ($N = 25$) | Unconditional exclusion for $k = 24$ | Exact integer square completion, congruence $21{,}233{,}664 \mid 5Q_{24}(v) - Q_{24}(u)$, kernel verification | [#158](https://github.com/conjectures-io/conjectures-contribution/pull/158) |
| **Erdős #672** | General coprime-AP reduction + **Euler ($k=4, l=2m$)** + **Obláth ($k=5, l=2m$ & $k=3, l=4m$)** *(first-mover)* | Pairwise GCD bounds, $p$-adic factor splitting, Fermat infinite descent | [#159](https://github.com/conjectures-io/conjectures-contribution/pull/159) |
| **Erdős #287** | **Erdős (1932) theorem**: $\sum 1/n_i = 1 \implies \max_i (n_{i+1} - n_i) \ge 2$ *(first-mover)* | 2-adic valuation of highest power of 2 in consecutive blocks (`rfl` bridge to pinned statement) | [#160](https://github.com/conjectures-io/conjectures-contribution/pull/160) |
| **Erdős #944** | **Dirac's conjecture ($k = 5, r = 1$)**: 5-vertex-critical graph with no critical edge *(first-mover)* | Explicit 17-vertex circulant $C_{17}(1,3,4,5)$, cyclic symmetry reduction to 1 vertex + 4 edge orbits (`rfl` bridge) | [#161](https://github.com/conjectures-io/conjectures-contribution/pull/161) |

---

## Computational Explorations & Tooling

- **Erdős #686 ($N=25$) deep search & genus-2 obstruction:** 16-thread C++20 OpenMP search verifying 0 solutions for $k = 5$ ($n \le 10^{11}$), $k \in \{7,9,11,13,15\}$ ($n \le 5\times 10^9$), and $k \in [21, 500]$ (480M pairs); PARI/GP 2-Selmer analysis showing $\operatorname{rank}(\operatorname{Jac}(H)(\mathbb{Q})) \ge 5$ for the $k=5$ genus-2 quotient.
- **Large-scale offline sieves:** Cleared Erdős #317 (claim 2) modular condition up to $n \le 2\times 10^8$, Erdős #287 ($\max\text{gap} \le 2$) forbidden-pair barriers up to $n_k \le 10^8$, and Erdős #128 triangle-free simulated annealing across $n \in [5, 100]$.
- **Toolchain:** Lean 4, Mathlib, PARI/GP, C++20 (OpenMP), Python (SymPy / mpmath), and AI-assisted formalization workflows with full kernel verification.
