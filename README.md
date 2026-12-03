# İbrahim Açıkgöz

Independent mathematical researcher focusing on **formal verification in Lean 4 / Mathlib**, **combinatorics & number theory**, and **high-performance C++20/OpenMP computational search**.

> **Google DeepMind [`formal-conjectures`](https://github.com/google-deepmind/formal-conjectures):** 1 Approved PR awaiting merge ([#8934](https://github.com/google-deepmind/formal-conjectures/pull/8934) — Erdős #80) & 1 open PR under review ([#9201](https://github.com/google-deepmind/formal-conjectures/pull/9201) — Erdős #688).

---

## Standalone Lean 4 Formalizations (All 4 CI-Verified)

- **[erdos686-lean4-proof](https://github.com/acikgozibrahim032-hub/erdos686-lean4-proof)** [![CI](https://github.com/acikgozibrahim032-hub/erdos686-lean4-proof/actions/workflows/ci.yml/badge.svg)](https://github.com/acikgozibrahim032-hub/erdos686-lean4-proof/actions/workflows/ci.yml) — Modular Lean 4 formalization & solved/open sub-lemma roadmap for **Erdős Problem #686 ($N = 25$)** (15,617 lines across 17 verified modules: **unconditional finiteness for all even $k = 2r \ge 2$**, explicit exclusions `k = 2, 3, 6, 14, 16, 18, 20, 22, 24, 26, 28`, universal `lc(R_r) < 0`, super-quadratic bound, 0 `sorry`, 0 `native_decide`).
- **[erdos688-lean4-proof](https://github.com/acikgozibrahim032-hub/erdos688-lean4-proof)** [![CI](https://github.com/acikgozibrahim032-hub/erdos688-lean4-proof/actions/workflows/ci.yml/badge.svg)](https://github.com/acikgozibrahim032-hub/erdos688-lean4-proof/actions/workflows/ci.yml) — Standalone, CI-verified Lean 4 formalizations for **Erdős Problem #688**: unconditional lower bound $\epsilon_n \gg \frac{\log\log\log n}{\log\log n}$ (1,947 lines; upstream [google-deepmind/formal-conjectures#9201](https://github.com/google-deepmind/formal-conjectures/pull/9201)) and self-contained Mertens upper bound $\limsup \epsilon_n \le e^{-1}$ (848 lines; [conjectures-contribution#177](https://github.com/conjectures-io/conjectures-contribution/pull/177)).
- **[green15-lean4-proof](https://github.com/acikgozibrahim032-hub/green15-lean4-proof)** [![CI](https://github.com/acikgozibrahim032-hub/green15-lean4-proof/actions/workflows/ci.yml/badge.svg)](https://github.com/acikgozibrahim032-hub/green15-lean4-proof/actions/workflows/ci.yml) — Complete, kernel-checked Lean 4 proof of **Ben Green's Open Problem #15** (125-Lipschitz 4-uniform substitution, 876-context kernel certificate, 1,325 lines, 0 `sorry`, 0 `native_decide`).
- **[erdos80-fox-loh-lean4](https://github.com/acikgozibrahim032-hub/erdos80-fox-loh-lean4)** [![CI](https://github.com/acikgozibrahim032-hub/erdos80-fox-loh-lean4/actions/workflows/ci.yml/badge.svg)](https://github.com/acikgozibrahim032-hub/erdos80-fox-loh-lean4/actions/workflows/ci.yml) — Standalone, derandomized Lean 4 formalization of the **Fox–Loh (2012)** disproof of **Erdős Problem #80** (`Erdos80.erdos_80.parts.i`, 1,026 lines, 0 `sorry`, 0 `native_decide`, `rfl` bridge; upstream [google-deepmind/formal-conjectures#8934](https://github.com/google-deepmind/formal-conjectures/pull/8934) — Approved).

---

## Open-Problem Lean 4 Contributions (`conjectures-io/conjectures-contribution`)

**25 verified Lean 4 Pull Requests** across **15 open problems** — all `sorry`-free, `native_decide`-free, using strictly `[propext, Classical.choice, Quot.sound]`:
([View all open PRs](https://github.com/conjectures-io/conjectures-contribution/pulls?q=is%3Apr+state%3Aopen+author%3Aacikgozibrahim032-hub))

| Problem | PRs | Summary |
| :--- | :--- | :--- |
| **Erdős #686** ($N = 25$) | [#153](https://github.com/conjectures-io/conjectures-contribution/pull/153), [#154](https://github.com/conjectures-io/conjectures-contribution/pull/154), [#155](https://github.com/conjectures-io/conjectures-contribution/pull/155), [#157](https://github.com/conjectures-io/conjectures-contribution/pull/157), [#158](https://github.com/conjectures-io/conjectures-contribution/pull/158), [#176](https://github.com/conjectures-io/conjectures-contribution/pull/176), [#178](https://github.com/conjectures-io/conjectures-contribution/pull/178), [#179](https://github.com/conjectures-io/conjectures-contribution/pull/179), [#180](https://github.com/conjectures-io/conjectures-contribution/pull/180) | Unconditional finiteness for all even $k = 2r \ge 2$, `k = 3` Padé/Euler-integral closure (3,121 lines), `k = 6, 14, 16, 18, 20, 22, 24, 26, 28`, universal `lc(R_r) < 0` via Cauchy–Goursat contour integration, super-quadratic bound |
| **Erdős #688** (Part II) | [#177](https://github.com/conjectures-io/conjectures-contribution/pull/177) | First-mover formalization: self-contained Mertens' First & Second Theorems and unconditional `Filter.limsup epsilonFunction atTop ≤ Real.exp (-1)` |
| **Erdős #944** (Dirac) | [#161](https://github.com/conjectures-io/conjectures-contribution/pull/161), [#171](https://github.com/conjectures-io/conjectures-contribution/pull/171) | `k = 5, r = 1` via $C_{17}(1,3,4,5)$ and `k = 4, r = 1` via 68-vertex triangle-free Cayley graph on $\mathbb{Z}_{17} \rtimes \mathbb{Z}_4$ |
| **Erdős #1056** | [#167](https://github.com/conjectures-io/conjectures-contribution/pull/167), [#173](https://github.com/conjectures-io/conjectures-contribution/pull/173) | In-kernel prime witnesses for `k = 2..8` and `k = 9..12` (`p = 4093, 3011, 109379, 52163`) |
| **Erdős #85** | [#172](https://github.com/conjectures-io/conjectures-contribution/pull/172) | Reiman cherry-counting upper bound, exact $f(1..6)$, drop $f(4) < f(3)$, and in-kernel $C_4$-free extremal witnesses $f(10)=4, f(15)=5, f(16)=5$ |
| **Erdős #672** | [#159](https://github.com/conjectures-io/conjectures-contribution/pull/159) | Arithmetic progression reduction, Euler (`k=4, l=2m`) and Obláth (`k=5, l=2m`, `k=3, l=4m`) cases |
| **Additional Open Targets** | [#160](https://github.com/conjectures-io/conjectures-contribution/pull/160), [#162](https://github.com/conjectures-io/conjectures-contribution/pull/162), [#163](https://github.com/conjectures-io/conjectures-contribution/pull/163), [#164](https://github.com/conjectures-io/conjectures-contribution/pull/164), [#165](https://github.com/conjectures-io/conjectures-contribution/pull/165), [#166](https://github.com/conjectures-io/conjectures-contribution/pull/166), [#168](https://github.com/conjectures-io/conjectures-contribution/pull/168), [#169](https://github.com/conjectures-io/conjectures-contribution/pull/169), [#170](https://github.com/conjectures-io/conjectures-contribution/pull/170) | First-mover verified pieces on Erdős `#287`, `#10`, `#886`, `#887(ii)`, Gauss Circle Problem, `#770(i)`, `#889`, `#317`, and `#942` |

---

## Competitions & Projects

- **NASA Space Apps Challenge 2026 (Cambridge):** Team project repository — [keremsumer2010-tech/aseltech](https://github.com/keremsumer2010-tech/aseltech)
