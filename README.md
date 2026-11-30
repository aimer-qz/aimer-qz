# Hi, I'm `aimer-qz` 👋

**Lean 4 Formal Mathematics · Symplectic Scientific Computing · Multi-Cloud Distributed Compute**

[![Palomar Certified](https://img.shields.io/badge/Palomar%20Certified-PALOMAR--2026--11--29--000061-00C853?style=for-the-badge)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000061&version=1)
[![DeepMind PR #8606](https://img.shields.io/badge/DeepMind%20formal--conjectures-PR%20%238606%20Approved-2563EB?style=for-the-badge&logo=github)](https://github.com/google-deepmind/formal-conjectures/pull/8606)
[![DeepMind PR #8675](https://img.shields.io/badge/DeepMind%20formal--conjectures-PR%20%238675%20Approved-2563EB?style=for-the-badge&logo=github)](https://github.com/google-deepmind/formal-conjectures/pull/8675)
[![Three-Body Live Demo](https://img.shields.io/badge/Live%20Demo-Three--Body%20Orbit%20Hunter-00F5D4?style=for-the-badge)](https://aimer-qz.github.io/three-body-orbit-hunter/)

---

## Featured Work

### 1. [Lean 4 Formal Mathematics & Zero-Hallucination AI Loop](https://github.com/aimer-qz/erdos-406-lean4-certified)
- **Zero-Sorry Formalizations**: Built **17 sorry-free Lean 4.36.0** modules (**16 published** on `main` + `Erdos340` verified locally), depending strictly on standard axioms (`propext`, `Classical.choice`, `Quot.sound`) with zero `native_decide`.
- **Palomar Registry (`PALOMAR-2026-11-29-000061`)**: Independently verified by Lean's kernel, **`nanoda`**, **`con-ron`**, and **`lake comparator`** across **5 research-level Erdős problems (8 theorems)**:
  - **Erdős `#1`**: Erdős–Moser (1956) exact variance lower bound & asymptotic form
  - **Erdős `#30`**: Lindström (1969) Sidon upper bound `h(N) ≤ √N + N^(1/4) + 1`
  - **Erdős `#329`**: Erdős–Turán (1941) upper density `≤ 1` & Erdős constructive lower bound `≥ 1/2`
  - **Erdős `#350`**: Ryavec (1970) reciprocal bound `< 2` & Hanson–Steele–Stenger (1977) strengthening (`s > 0`)
  - **Erdős `#470`**: Abundancy index `< 4` for weird numbers (assuming no odd weird numbers)
- **Google DeepMind `formal-conjectures`**: Reviewer-approved (`LGTM` from `@bocowgill`) PRs **[#8606](https://github.com/google-deepmind/formal-conjectures/pull/8606)** and **[#8675](https://github.com/google-deepmind/formal-conjectures/pull/8675)**.

---

### 2. [Three-Body Periodic Orbit Hunter](https://github.com/aimer-qz/three-body-orbit-hunter)
- **Live Interactive Web Simulator**: **[https://aimer-qz.github.io/three-body-orbit-hunter/](https://aimer-qz.github.io/three-body-orbit-hunter/)** (zero-dependency HTML5 Canvas + native JS with real-time energy drift HUD & chaos perturbation trigger).
- **Adaptive Yoshida-4 Symplectic Engine**: Dynamically scales close-encounter sub-steps via Keplerian timescale $\Delta t \propto r_{\min}^{3/2}$, cutting energy drift by **5–8 orders of magnitude** (`2.41e-12` on Figure-8; preventing divergence on Butterfly I & Dragonfly).
- **Multi-Threaded C++17 Cloud Blind Search**: Scanned **1.25M initial velocity pairs** across two sharded waves (Wave 1: 500k; Wave 2: 750k, $T \le 45$), capturing fundamental long-period orbits ($T = 28.68, 38.07$) embedded directly into the web simulator.

| Figure-8 (`max \|ΔE/E0\| = 2.41e-12`) | Butterfly I (`max \|ΔE/E0\| = 2.13e-06`) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/aimer-qz/three-body-orbit-hunter/main/renders/figure8.gif" width="320" alt="Figure-8 Three-Body Orbit"> | <img src="https://raw.githubusercontent.com/aimer-qz/three-body-orbit-hunter/main/renders/butterfly1.gif" width="320" alt="Butterfly I Three-Body Orbit"> |

---

### 3. [Distributed Number Theory & Chemical Graph Benchmarks](https://github.com/aimer-qz/alkane-erdos-benchmarks)
- **Cross-Cloud Sharded Compute Cluster**: Lightweight Git-coordinated worker pool spanning **10,217 shards** across Aliyun, Tencent Cloud, and an idle-priority local node with checkpoint recovery.
- **Open Research Datasets**:
  - **Erdős `#727`**: Complete exact solutions up to `800,000` (`k=2`: **8,951**; `k=3`: **714**)
  - **Erdős `#1135` / `#324`**: Milestone logs covering **259B+** Collatz verifications with zero counterexamples
  - **Chemical Graph & `#1094`**: C5–C20 alkane extremal topological indices and all **14** Erdős `#1094` exceptions

---

## Tech Stack
`Lean 4 / Mathlib4` · `C++17` · `Python` · `HTML5 Canvas / JavaScript` · `GitHub Actions` · `Linux / PowerShell 7`
