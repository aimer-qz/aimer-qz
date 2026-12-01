# Hi, I'm `aimer-qz` 👋

**New Energy Optimization (Microgrid / Spot Market / EV Fast-Charge) · Lean 4 Formal Mathematics · Multi-Cloud Distributed Compute**

[![Microgrid Studio v2.0](https://img.shields.io/badge/Live%20Demo-Microgrid%20Studio%20v2.0-10B981?style=for-the-badge)](https://aimer-qz.github.io/microgrid-optimizer/)
[![Battery Fast-Charge Studio](https://img.shields.io/badge/Live%20Demo-Battery%20Fast--Charge-0EA5E9?style=for-the-badge)](https://aimer-qz.github.io/battery-fastcharge-studio/)
[![Spot Power Market Studio](https://img.shields.io/badge/Live%20Demo-Spot%20Power%20Market-A855F7?style=for-the-badge)](https://aimer-qz.github.io/spot-power-market-studio/)
[![DeepMind PR #8675 Merged](https://img.shields.io/badge/DeepMind%20formal--conjectures-PR%20%238675%20Merged-8B5CF6?style=for-the-badge&logo=github)](https://github.com/google-deepmind/formal-conjectures/pull/8675)
[![Palomar Certified](https://img.shields.io/badge/Palomar%20Certified-PALOMAR--2026--11--29--000061-00C853?style=for-the-badge)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-29-000061&version=1)
[![DeepMind PR #8606](https://img.shields.io/badge/DeepMind%20formal--conjectures-PR%20%238606%20Approved-2563EB?style=for-the-badge&logo=github)](https://github.com/google-deepmind/formal-conjectures/pull/8606)
[![Three-Body Live Demo](https://img.shields.io/badge/Live%20Demo-Three--Body%20Orbit%20Hunter-00F5D4?style=for-the-badge)](https://aimer-qz.github.io/three-body-orbit-hunter/)

---

## Featured Work

### 1. [Microgrid Studio v2.0 — 24h PV + BESS Dispatch & Cloud Benchmark](https://github.com/aimer-qz/microgrid-optimizer)
- **Live Interactive Workbench**: **[https://aimer-qz.github.io/microgrid-optimizer/](https://aimer-qz.github.io/microgrid-optimizer/)** (Tesla-inspired dual-view dark UI, animated SVG energy topology, `< 10ms` in-browser 41-state DP solver, and interactive CAPEX payback calculator).
- **20,000-Scenario Cloud Stress Test (`300` distributed shards)**:
  - **Closed-Loop Rolling MPC (`10,000` scenarios)**: Cuts daily cost to **`5,727.30 RMB/day`** (`+742.2 RMB/day` vs. TOU rules) with only **`7.34%` regret** under ±20% PV forecast noise + sudden cloud drops, shaves peak grid demand by **`78.05 kW`**, and earns **`13.3x`** VPP emergency response bonus (`1,383.08` vs. `104.24 RMB/event` across `2,539` events).
  - **Monte Carlo BESS Sizing (`10,000` scenarios)**: Evaluates P10–P90 savings across `600 / 1000 / 1500 kWh` (`600 kWh / 200 kW` delivers **`4.04 yrs`** payback & **`147.2%` 10-yr ROI** at `1,200 RMB/kWh`).
- **Exact HiGHS LP Optimization (`v1.0` core)**: Cuts daily industrial energy bills by **180.1k–217.1k RMB/year** across Sunny (`-11.4%`), Cloudy (`-9.8%`), and Storm (`-8.5%`) regimes (`max residual = 5.7e-14 kW`).

<img src="https://raw.githubusercontent.com/aimer-qz/microgrid-optimizer/main/renders/v2_stress_benchmark.png" width="680" alt="Microgrid Studio 2.0 Cloud Stress Benchmark">

---

### 2. [Battery Fast-Charge Studio — 50 Ah Cell Electro-Thermal-Aging Pareto Engine](https://github.com/aimer-qz/battery-fastcharge-studio)
- **Live Interactive Workbench**: **[https://aimer-qz.github.io/battery-fastcharge-studio/](https://aimer-qz.github.io/battery-fastcharge-studio/)** (clickable 12,000-strategy Pareto front, `< 5ms` 1-RC ECM + lumped thermal + Arrhenius/plating ODE solver, and live over-temp `>45°C` / over-voltage `>4.25V` safety interlocks).
- **12,000-Strategy Cloud Sweep (`150` shards across `15°C / 25°C / 35°C`)**: Accelerates `10% → 80%` SOC charging to **`20.72 min`** at `25°C` (**`-50.7%`** vs. 1C CC `42.0m`), **`20.94 min`** at `15°C` (**`-50.1%`**), and **`26.19 min`** at `35°C` (**`-37.6%`**), while isolating ultra-low degradation fronts down to **`0.00207%` / cycle** (`15°C`) and **`0.00293%` / cycle** (`25°C`).

<img src="https://raw.githubusercontent.com/aimer-qz/battery-fastcharge-studio/main/renders/fastcharge_pareto_analysis.png" width="680" alt="Battery Fast-Charge Cloud Pareto Analysis">

---

### 3. [Spot Power Market Studio — 1,000,000-Scenario Negative-Price BESS Arbitrage Engine](https://github.com/aimer-qz/spot-power-market-studio)
- **Live Interactive Workbench**: **[https://aimer-qz.github.io/spot-power-market-studio/](https://aimer-qz.github.io/spot-power-market-studio/)** (zero-dependency HTML5 Canvas workbench running an exact 41-state Bellman DP solver `< 2ms` in-browser under negative-price & day-ahead deviation penalties).
- **1,000,000-Scenario Cloud Stress Test (`1,000` shards × `1,000` scenarios)**:
  - Evaluates **`450,439`** midday negative-price trading days (`45.04%`): reduces daily cost from `4,411.35` (No-BESS) and `3,717.85` (TOU rules) down to **`3,425.38 RMB/day`** (**`985.97 RMB/day`** average savings, **`+292.47 RMB/day`** over fixed rules).
  - Delivers **`732.38 / 985.45 / 1,240.96 RMB/day`** across P10/P50/P90 quantiles, cuts solar curtailment from **`4.57%` to `3.45%`** (`-24.5%`), and absorbs **`842.11 kWh/day`** during negative-price windows (`3.33 yrs` payback at `1,200 RMB/kWh`).

<img src="https://raw.githubusercontent.com/aimer-qz/spot-power-market-studio/main/renders/spot_market_1m_analysis.png" width="680" alt="Spot Power Market 1,000,000-Scenario Analysis">

---

### 4. [Lean 4 Formal Mathematics & Google DeepMind Contributor](https://github.com/aimer-qz/erdos-406-lean4-certified)
- **Google DeepMind `formal-conjectures`**:
  - **PR [#8675](https://github.com/google-deepmind/formal-conjectures/pull/8675) Merged into `main`** (`dae518d`, approved & merged by `@mo271`): Integrated Palomar-verified proof links for **4 research-level Erdős problems** (`#1`, `#30`, `#329`, `#350` strengthening).
  - **PR [#8606](https://github.com/google-deepmind/formal-conjectures/pull/8606) Approved (`LGTM` from `@bocowgill`)**: Pinned formal proof links for Erdős `#44`, `#282`, and `#295`.
- **Zero-Sorry Formalizations**: Built **17 sorry-free Lean 4.36.0** proofs (including `Erdos340.lean`), depending strictly on standard axioms (`propext`, `Classical.choice`, `Quot.sound`) with zero `native_decide`.
- **Palomar Registry (`PALOMAR-2026-11-29-000061`)**: Independently verified by Lean's kernel, **`nanoda`**, **`con-ron`**, and **`lake comparator`** across **5 research-level Erdős problems (8 theorems)**: `#1`, `#30`, `#329`, `#350`, and `#470`.

---

### 5. [Three-Body Periodic Orbit Hunter](https://github.com/aimer-qz/three-body-orbit-hunter)
- **Live Interactive Web Simulator**: **[https://aimer-qz.github.io/three-body-orbit-hunter/](https://aimer-qz.github.io/three-body-orbit-hunter/)** (zero-dependency HTML5 Canvas + native JS with real-time energy drift HUD & chaos perturbation trigger).
- **Adaptive Yoshida-4 Symplectic Engine**: Dynamically scales close-encounter sub-steps via Keplerian timescale $\Delta t \propto r_{\min}^{3/2}$, cutting energy drift by **5–8 orders of magnitude** (`2.41e-12` on Figure-8; preventing divergence on Butterfly I & Dragonfly).
- **Multi-Threaded C++17 Cloud Blind Search**: Scanned **1.25M initial velocity pairs** across two sharded waves (Wave 1: 500k; Wave 2: 750k, $T \le 45$), capturing fundamental long-period orbits ($T = 28.68, 38.07$) embedded directly into the web simulator.

| Figure-8 (`max \|ΔE/E0\| = 2.41e-12`) | Butterfly I (`max \|ΔE/E0\| = 2.13e-06`) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/aimer-qz/three-body-orbit-hunter/main/renders/figure8.gif" width="320" alt="Figure-8 Three-Body Orbit"> | <img src="https://raw.githubusercontent.com/aimer-qz/three-body-orbit-hunter/main/renders/butterfly1.gif" width="320" alt="Butterfly I Three-Body Orbit"> |

---

### 6. [Distributed Number Theory & Chemical Graph Benchmarks](https://github.com/aimer-qz/alkane-erdos-benchmarks)
- **Cross-Cloud Sharded Compute Cluster**: Lightweight Git-coordinated worker pool running across Aliyun, Tencent Cloud, and local nodes with checkpoint recovery.
- **Open Research Datasets**:
  - **Erdős `#727`**: Complete exact solutions up to `800,000` (`k=2`: **8,951**; `k=3`: **714**)
  - **Erdős `#1135` / `#324`**: Milestone logs covering **259B+** Collatz verifications with zero counterexamples
  - **Chemical Graph & `#1094`**: C5–C20 alkane extremal topological indices and all **14** Erdős `#1094` exceptions

---

## Tech Stack
`SciPy HiGHS / DP / MPC` · `1-RC ECM & Thermal ODE` · `Python` · `Lean 4 / Mathlib4` · `C++17` · `HTML5 Canvas / JavaScript` · `GitHub Actions`
