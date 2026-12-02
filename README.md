# İbrahim Açıkgöz

Independent mathematical researcher focusing on **formal verification in Lean 4 / Mathlib**, **combinatorics & number theory**, and **high-performance C++20/OpenMP computational search**.

---

## Standalone Lean 4 Formalizations

- **[erdos686-lean4-proof](https://github.com/acikgozibrahim032-hub/erdos686-lean4-proof)** — Modular Lean 4 formalization & solved/open sub-lemma roadmap for **Erdős Problem #686 ($N = 25$)** (11,757 lines across 12 verified modules: unconditional `k = 3`, universal `lc(R_r) < 0`, `k = 6, 14, 16, 18, 20, 24`, 0 `sorry`, 0 `native_decide`).
- **[green15-lean4-proof](https://github.com/acikgozibrahim032-hub/green15-lean4-proof)** — Complete, kernel-checked Lean 4 proof of **Ben Green's Open Problem #15** (125-Lipschitz 4-uniform substitution, 876-context kernel certificate, 1,325 lines, 0 `sorry`, 0 `native_decide`).
- **[erdos80-fox-loh-lean4](https://github.com/acikgozibrahim032-hub/erdos80-fox-loh-lean4)** — Standalone, derandomized Lean 4 formalization of the **Fox–Loh (2012)** disproof of **Erdős Problem #80** (`Erdos80.erdos_80`, 1,026 lines, 0 `sorry`, 0 `native_decide`, `rfl` bridge; upstream [google-deepmind/formal-conjectures#8934](https://github.com/google-deepmind/formal-conjectures/pull/8934)).

---

## Open-Problem Lean 4 Contributions (`conjectures-io/conjectures-contribution`)

**20 verified Lean 4 Pull Requests** across **14 open problems** — all `sorry`-free, `native_decide`-free, using strictly `[propext, Classical.choice, Quot.sound]`:
([View all open PRs](https://github.com/conjectures-io/conjectures-contribution/pulls?q=is%3Apr+state%3Aopen+author%3Aacikgozibrahim032-hub))

| Problem | PRs | Summary |
| :--- | :--- | :--- |
| **Erdős #686** ($N = 25$) | [#153](https://github.com/conjectures-io/conjectures-contribution/pull/153), [#154](https://github.com/conjectures-io/conjectures-contribution/pull/154), [#155](https://github.com/conjectures-io/conjectures-contribution/pull/155), [#157](https://github.com/conjectures-io/conjectures-contribution/pull/157), [#158](https://github.com/conjectures-io/conjectures-contribution/pull/158) | Unconditional `k = 3` Padé/Euler-integral closure (3,113 lines), `k = 6, 14, 16, 18, 20, 24`, universal `lc(R_r) < 0` via Cauchy–Goursat contour integration, super-quadratic bound |
| **Erdős #944** (Dirac) | [#161](https://github.com/conjectures-io/conjectures-contribution/pull/161), [#171](https://github.com/conjectures-io/conjectures-contribution/pull/171) | `k = 5, r = 1` via $C_{17}(1,3,4,5)$ and `k = 4, r = 1` via 68-vertex triangle-free Cayley graph on $\mathbb{Z}_{17} \rtimes \mathbb{Z}_4$ |
| **Erdős #1056** | [#167](https://github.com/conjectures-io/conjectures-contribution/pull/167), [#173](https://github.com/conjectures-io/conjectures-contribution/pull/173) | In-kernel prime witnesses for `k = 2..8` and `k = 9..12` (`p = 4093, 3011, 109379, 52163`) |
| **Erdős #85** | [#172](https://github.com/conjectures-io/conjectures-contribution/pull/172) | Reiman cherry-counting upper bound, exact $f(1..6)$, drop $f(4) < f(3)$, and in-kernel $C_4$-free extremal witnesses $f(10)=4, f(15)=5, f(16)=5$ |
| **Erdős #672** | [#159](https://github.com/conjectures-io/conjectures-contribution/pull/159) | Arithmetic progression reduction, Euler (`k=4, l=2m`) and Obláth (`k=5, l=2m`, `k=3, l=4m`) cases |
| **Additional Open Targets** | [#160](https://github.com/conjectures-io/conjectures-contribution/pull/160), [#162](https://github.com/conjectures-io/conjectures-contribution/pull/162), [#163](https://github.com/conjectures-io/conjectures-contribution/pull/163), [#164](https://github.com/conjectures-io/conjectures-contribution/pull/164), [#165](https://github.com/conjectures-io/conjectures-contribution/pull/165), [#166](https://github.com/conjectures-io/conjectures-contribution/pull/166), [#168](https://github.com/conjectures-io/conjectures-contribution/pull/168), [#169](https://github.com/conjectures-io/conjectures-contribution/pull/169), [#170](https://github.com/conjectures-io/conjectures-contribution/pull/170) | First-mover verified pieces on Erdős `#287`, `#10`, `#886`, `#887(ii)`, Gauss Circle Problem, `#770(i)`, `#889`, `#317`, and `#942` |

---

## Competitions & Projects

- **NASA Space Apps Challenge 2026 (Cambridge):** Team project repository — [keremsumer2010-tech/aseltech](https://github.com/keremsumer2010-tech/aseltech)
