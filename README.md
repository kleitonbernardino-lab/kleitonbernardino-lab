<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/hero-dark.svg?v=2" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/hero-light.svg?v=2" />
  <img src="assets/svg/hero-dark.svg?v=2" width="100%" alt="Kleiton Bernardino — GenesiX Systems & Security Lab. Systems, Quantum Software, Robotics and Protocol Engineering, Paulista, PE, Brazil." />
</picture>
<p align="center"><sub><i>In the beginning, matter and antimatter met in the dark and annihilated — leaving one surviving spark in a billion. That lone photon threads the labyrinth, crosses GenesiX, and illuminates the path of verified systems engineering.</i><br />Simulation legend: deterministic 2px matter (gold) vs. antimatter (cyan) annihilation (baryon asymmetry &eta; &approx; 6&times;10<sup>&minus;10</sup>); the surviving photon traces a 90&deg; labyrinth to the diamond vertex — self-hosted SMIL SVG (zero JS).</sub></p>

<p align="center">
  <a href="https://kleitonbernardino-lab.github.io"><img src="https://img.shields.io/badge/Portfolio-GitHub%20Pages-0e7490?style=flat-square&labelColor=090c12&color=0e7490" alt="Portfolio" /></a>
  <a href="https://genesixsa.com.br"><img src="https://img.shields.io/badge/GenesiX-genesixsa.com.br-92400e?style=flat-square&labelColor=090c12&color=92400e" alt="GenesiX" /></a>
  <a href="https://genesixsa.com.br/origens"><img src="https://img.shields.io/badge/Profile%20%26%20Origins-Kleiton%20Bernardino-b45309?style=flat-square&labelColor=090c12&color=b45309" alt="Kleiton Bernardino Profile" /></a>
  <a href="mailto:kleiton@genesixsa.com.br"><img src="https://img.shields.io/badge/Contact-kleiton%40genesixsa.com.br-1e293b?style=flat-square&labelColor=090c12&color=1e293b" alt="Email Kleiton Bernardino" /></a>
  <a href="https://github.com/kleitonbernardino-lab/qiskit-neat-fold/actions"><img src="https://img.shields.io/github/actions/workflow/status/kleitonbernardino-lab/qiskit-neat-fold/ci.yml?branch=main&label=qiskit-neat-fold%20CI&style=flat-square&labelColor=090c12&color=047857" alt="qiskit-neat-fold CI" /></a>
</p>

At **GenesiX Systems & Security Lab**, we engineer where software stops being abstract: quantum pulses on real hardware, contact Jacobians in a physics engine, safety certificates a controller can actually enforce, lock-free queues, AST-level compiler optimizations, and hybrid post-quantum handshakes with deterministic tests. Our operating rule is simple — if we claim it, there is an empirical receipt: a merged PR, a verified challenge, a job ID, or a test that ran. AI assists our workflows; engineering judgment, formal validation, and production responsibility are strictly ours.

| Proof, not adjectives | Where to check |
|---|---|
| 4 merged PRs in NVIDIA CUDA-Q Pulse | [#438](https://github.com/NVIDIA/cudaq-pulse/pull/438) · [#439](https://github.com/NVIDIA/cudaq-pulse/pull/439) · [#445](https://github.com/NVIDIA/cudaq-pulse/pull/445) · [#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) |
| 4 merged PRs in gloam-labs/wraith (TypeScript & SQL) | [#518](https://github.com/gloam-labs/wraith/pull/518) · [#519](https://github.com/gloam-labs/wraith/pull/519) · [#520](https://github.com/gloam-labs/wraith/pull/520) · [#554](https://github.com/gloam-labs/wraith/pull/554) |
| Bronze & Silver in 3 verified NVIDIA challenges | [#185](https://github.com/NVIDIA/cudaq-pulse/issues/185) · [#186](https://github.com/NVIDIA/cudaq-pulse/issues/186) · [#187](https://github.com/NVIDIA/cudaq-pulse/issues/187), listed via [PR #1143](https://github.com/NVIDIA/cudaq-pulse/pull/1143) |
| Circuit verified on 156-qubit IBM Heron r2 | [QPU receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) (`38/38` strict `-W error` tests across Python 3.10–3.12) |
| C++17 lock-free SPSC queue & 64-bit SimHash filter | [cpp17-simhash-ringbuf](https://github.com/kleitonbernardino-lab/cpp17-simhash-ringbuf) (`g++` & `clang++` `-Werror` CI · `336.02 Mops/s`) |
| Hybrid post-quantum KEM (`X25519 + ML-KEM-768` FIPS 203) | [pqc-hybrid-kem-handshake](https://github.com/kleitonbernardino-lab/pqc-hybrid-kem-handshake) (Node 22 CI · determinism & fail-closed tamper tests) |
| Web performance & AST bundling (-43.5% gzip) | 758 kB &rarr; 428 kB gzip with 305 passing unit tests ([Rollup/Vite AST diagnostics](https://github.com/ketchalegend/gocalma/issues/5)) |
| Cross-module taint tracking & static analysis | Windows runner stream buffering and reachability regression suite ([NVIDIA/SkillSpector#1495](https://github.com/NVIDIA/SkillSpector/pull/1495#pullrequestreview-6479563203)) |
| 8 own public projects, all with green CI & SPDX licenses | Repositories below — Apache-2.0 / BSD-3-Clause / MIT |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-quantum-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-quantum-light.svg" />
  <img src="assets/svg/header-quantum-dark.svg" width="100%" alt="01 — Quantum: pulse level, verified" />
</picture>

- **[NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse)** — validation and documentation contributions, merged by the maintainers:

<details>
<summary>The four merged PRs and the verified challenges</summary>

- **PR [#438](https://github.com/NVIDIA/cudaq-pulse/pull/438) (Merged):** input validation rejecting out-of-range readout efficiencies and assignment errors (`[0, 1]`) at quantum system construction time.
- **PR [#439](https://github.com/NVIDIA/cudaq-pulse/pull/439) (Merged):** single-pass finiteness validation for readout frequency, dispersive shift, and linewidth parameters.
- **PR [#445](https://github.com/NVIDIA/cudaq-pulse/pull/445) (Merged):** technical documentation glossary aligned with guide/code definitions.
- **PR [#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) (Merged):** system-file validation for couplings, residual ZZ entries, controllers, and drive/readout properties.
- **Verified challenges (Bronze & Silver):** [pi pulse (#185)](https://github.com/NVIDIA/cudaq-pulse/issues/185), [T1 from shots alone (#186)](https://github.com/NVIDIA/cudaq-pulse/issues/186), [RB pulse error (#187)](https://github.com/NVIDIA/cudaq-pulse/issues/187) — re-run and verified by the maintainers, listed in the project documentation ([PR #1143](https://github.com/NVIDIA/cudaq-pulse/pull/1143)).

</details>

- **[qiskit-neat-fold](https://github.com/kleitonbernardino-lab/qiskit-neat-fold)** — pre-flight quantum attenuation, fractional `RZZ` angle canonicalization & static stabilizer syndrome determinism toolkit (`Python` / `Qiskit`, MIT, `38/38` `-W error` tests). Verified on 156-qubit IBM Heron r2 (`ibm_kingston`): valid 2-round stabilizer passed `SyndromeDeterminismVerifier` at 0.0 RU and ran at 98.14% quiet syndrome (`1,005/1,024` shots, `98.83%` joint two-qubit data survival); a corrupted reset/basis circuit was blocked (`BLOCKED: NON_DETERMINISTIC_DETECTOR`) and collapsed to 46.09% quiet syndrome (`53.91%` defect rate) on hardware. [Physical QPU receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) · [Interactive estimator](https://qiskit-neat-fold.vercel.app)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-robotics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-robotics-light.svg" />
  <img src="assets/svg/header-robotics-dark.svg" width="100%" alt="02 — Robotics and formal control" />
</picture>

- **[mujoco-capsule-box-derivative](https://github.com/kleitonbernardino-lab/mujoco-capsule-box-derivative)** (`Python` / `MuJoCo`, Apache-2.0): analytical contact Jacobians and exact $C^1$ odd-symmetric mollified capsule-box contact normal derivatives for [Google DeepMind MuJoCo](https://github.com/google-deepmind/mujoco) workflows — ~1.9x faster than geometry-only 6-point centered finite differencing (`< 1e-6` parity across faces, edges, corners, and transition bands).
- **[mink-oscbf](https://github.com/kleitonbernardino-lab/mink-oscbf)** (`Python` / `mink`, Apache-2.0): Operational Space Control Barrier Functions with closed-form 6-DOF Jacobian and fail-closed QP inequalities for differential inverse kinematics in [mink](https://github.com/kevinzakka/mink) at >500 Hz.
- **[drake-formal-cbf](https://github.com/kleitonbernardino-lab/drake-formal-cbf)** (`Python` / `Drake`, BSD-3-Clause): sampled numerical prescribed-stability backward Differential Riccati Equation (DRE) Lyapunov contraction and High-Order Control Barrier Function certificate exporter for [MIT Drake](https://github.com/RobotLocomotion/drake) manipulator trajectories.
- **[lerobot-keyframe-distillation](https://github.com/kleitonbernardino-lab/lerobot-keyframe-distillation)** (`Python` / `LeRobot`, Apache-2.0): vectorized keyframe distillation (including stationary discrete apex reversals) and tactile-free contact-stall grasp verification for [Hugging Face LeRobot](https://github.com/huggingface/lerobot) teleoperation streams.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-systems-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-systems-light.svg" />
  <img src="assets/svg/header-systems-dark.svg" width="100%" alt="03 — Systems and protocols" />
</picture>

- **[soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard)** (`Python` / `Go` / `TypeScript` / `Solana`, MIT, `v2.1.2`) — my own project: deterministic Solana SPL & Token-2022 long-tail forensics with verifiable cryptographic receipts (RFC 8785 JCS + Ed25519) and cross-runtime verifiers. [Live app](https://soltail-guard.vercel.app)
- **[cpp17-simhash-ringbuf](https://github.com/kleitonbernardino-lab/cpp17-simhash-ringbuf)** (`C++17` / `CMake`, Apache-2.0) — my own module: zero-dependency cache-line-aligned lock-free SPSC ring buffer (`336.02 Mops/s`) and deterministic 64-bit Charikar SimHash sliding near-duplicate filter, compiled under `g++` and `clang++` with `-Wall -Wextra -Wpedantic -Werror`.
- **[pqc-hybrid-kem-handshake](https://github.com/kleitonbernardino-lab/pqc-hybrid-kem-handshake)** (`TypeScript` / `Node.js 22`, MIT) — educational reference demo: fail-closed `X25519 + ML-KEM-768` (NIST FIPS 203) hybrid post-quantum key encapsulation handshake using `node:crypto` and `@noble/post-quantum` with transcript-bound `HKDF-SHA256` combiner, deterministic seed checks, and tamper tests (`4.08 ms` full round-trip).

Merged upstream backend & protocol contributions:

- **[gloam-labs/wraith](https://github.com/gloam-labs/wraith)** (`TypeScript` / `PostgreSQL` / `Node.js`) — 4 merged PRs: Postgres OHLC aggregate & column-mapping repair ([#518](https://github.com/gloam-labs/wraith/pull/518)), fee floor-above-cap safeguard ([#519](https://github.com/gloam-labs/wraith/pull/519)), per-bucket OHLC telemetry & startup refresh ([#520](https://github.com/gloam-labs/wraith/pull/520)), and dead parser/schema cleanup ([#554](https://github.com/gloam-labs/wraith/pull/554)).

Contributions to third-party projects — forks, not my own repositories:

- **[kinlock-registry](https://github.com/kleitonbernardino-lab/kinlock-registry)** (`TypeScript`) *(fork / contribution)*: public payee registry with schema validation and on-chain hash verification.
- **[aidline-contracts](https://github.com/kleitonbernardino-lab/aidline-contracts)** (`Rust / Soroban`) *(fork / contribution, archived)*: milestone-based escrow smart contracts with strict authorization and TTL footprint safety.
- **[xe](https://github.com/kleitonbernardino-lab/xe)** (`Go`) *(fork / contribution)*: Layer-1 decentralized compute & networking protocol contributions.
- **[raycast-multi-translate](https://github.com/kleitonbernardino-lab/raycast-multi-translate)** (`TypeScript`) *(fork / contribution)*: concurrent multi-provider translation extension with resilient fallback handling.

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-languages-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-languages-light.svg" />
  <img src="assets/svg/header-languages-dark.svg" width="100%" alt="04 — Languages, with receipts" />
</picture>

Zero trust, yet seeking trust — so every claim here is labeled by level: **(1) publicly verifiable**, anyone can click and check; **(2) private, attested in aggregate** by GitHub's own language metadata, no content explorable; **(3) local, declared by me**, work that never leaves my machine, shown only as aggregate I approve. Declared is never dressed as verified.

This chart is level 1 only: public authored code — own repositories plus external PR additions, counted by extension. Forks alone do not count. Full interactive breakdown, with a proof link per language: [languages page](https://kleitonbernardino-lab.github.io/languages.html).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/languages-dark.svg?v=20261230" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/languages-light.svg?v=20261230" />
  <img src="assets/svg/languages-dark.svg?v=20261230" width="100%" alt="Public authored code by language: TypeScript 14,556 lines, Python 12,744, Lateralus 3,724, JavaScript 2,441, Go 1,913, C++ 477, plus HTML, SQL, CSS, Solidity, Rust and Shell. Total 36,252 lines across 12 languages." />
</picture>

| Language | Lines | Share | Where it is proven |
|---|---:|---:|---|
| TypeScript | 14,556 | 40.2% | own 714 · merged +828 · open +1,852 · closed +11,162 |
| Python | 12,744 | 35.2% | own 10,440 · merged +618 · open +184 · closed +1,502 |
| Lateralus (.ltl) | 3,724 | 10.3% | own 0 · merged +0 · open +0 · closed +3,724 |
| JavaScript | 2,441 | 6.7% | own 43 · merged +0 · open +0 · closed +2,398 |
| Go | 1,913 | 5.3% | own 385 · merged +0 · open +309 · closed +1,219 |
| C++ | 477 | 1.3% | own 477 · merged +0 · open +0 · closed +0 |
| HTML | 177 | 0.5% | own 133 · merged +0 · open +0 · closed +44 |
| SQL | 144 | 0.4% | own 0 · merged +144 · open +0 · closed +0 |
| CSS | 46 | 0.1% | own 0 · merged +0 · open +0 · closed +46 |
| Solidity | 17 | 0.0% | own 0 · merged +0 · open +0 · closed +17 |
| Rust | 12 | 0.0% | own 0 · merged +0 · open +0 · closed +12 |
| Shell | 1 | 0.0% | own 0 · merged +0 · open +0 · closed +1 |

*Shares sum to 100.0% across 12 languages.*

Strongest receipts (verified 2026-12-30): Python merged at [NVIDIA/cudaq-pulse#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) (`#438`, `#439`, `#445`, `#1101`) and 6 own scientific/verification repos; TypeScript & PostgreSQL SQL merged at [gloam-labs/wraith#518](https://github.com/gloam-labs/wraith/pull/518), [#519](https://github.com/gloam-labs/wraith/pull/519), [#520](https://github.com/gloam-labs/wraith/pull/520), and [#554](https://github.com/gloam-labs/wraith/pull/554) plus [pqc-hybrid-kem-handshake](https://github.com/kleitonbernardino-lab/pqc-hybrid-kem-handshake) (Node 22 CI) and [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard); C++17 in [cpp17-simhash-ringbuf](https://github.com/kleitonbernardino-lab/cpp17-simhash-ringbuf) (`g++`/`clang++` `-Werror` CI); Go in [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard), [gloam-labs/wraith#549](https://github.com/gloam-labs/wraith/pull/549) (open), and [google/osv-scalibr#2732](https://github.com/google/osv-scalibr/pull/2732) (open).

<details>
<summary>Level 2 — Private work: GitHub-attested aggregate only (4 private repositories, not explorable)</summary>

Language presence across my 4 private repositories, published as an aggregate with no names and no content: Python 33.9% · C++ 25.3% · TypeScript 24.1% · HTML 8.0% · JavaScript 5.7% · Rust 1.1% · Jupyter Notebook 0.7% · Cython 0.4% · C 0.3% · CSS 0.3% · Other 0.3%.

Methodology: simple unweighted mean of the per-repository language percentages reported by GitHub, counting 0% where a language is absent — not byte-weighted, rounded to 1 decimal place (sum = 100.1%), and never mixed with the public denominator above.
</details>

<details>
<summary>Level 3 — Local engineering reserve: declared aggregate (never uploaded)</summary>

Behind our public open-source contributions lies an indexed engineering archive of over 50,000 authored modules, test harnesses, and internal tools built over years of continuous systems engineering across Python (75.5%), JavaScript/TypeScript (23.8%), plus Rust, Go, C/C++17, SQL, and Shell. Rather than publishing uncurated bulk code or speculative repositories, we distill focused, standalone production components into MIT/Apache-2.0 public references with deterministic CI, strict compilation flags (`-Werror`), and reproducible benchmarks. This level is explicitly self-declared and excluded from the public verified chart above.
</details>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-terrains-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-terrains-light.svg" />
  <img src="assets/svg/header-terrains-dark.svg" width="100%" alt="05 — Terrains already crossed" />
</picture>

Our approach to complex engineering bottlenecks is empirical and diplomatic: we focus on the technical pathology, never on personal critique. We clone the environment, isolate root causes with deterministic tests, eliminate regressions, and leave an auditable receipt trail. AI assists our workflows; engineering judgment, formal validation, and production responsibility are strictly ours.

### High-performance web architecture & compiler optimization
AST-level tree-shaking, bundler pass tuning, and memory-efficient runtime optimization for production Web apps.
Receipts: 43.5% bundle reduction (758 kB to 428 kB gzip) with 100% test preservation (305 passing unit tests), Rollup/Vite AST diagnostics on [gocalma#5](https://github.com/ketchalegend/gocalma/issues/5).

### Enterprise static analysis & runtime security
Data-flow taint tracking, cross-module reachability analysis, and cross-platform CI stream stabilization.
Receipts: Verification and regression tests for cross-module taint tracking and Windows runner I/O buffering on [NVIDIA/SkillSpector#1495](https://github.com/NVIDIA/SkillSpector/pull/1495#pullrequestreview-6479563203).

### Quantum software, pulse level
Validation, pre-flight screening, angle canonicalization, and pulse-to-QEC leakage tooling for quantum SDKs and hardware pipelines — merged upstream, verified on hardware.
Receipts: 4 merged PRs in [NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/1101), Bronze & Silver in 3 maintainer-verified challenges, [qiskit-neat-fold](https://github.com/kleitonbernardino-lab/qiskit-neat-fold) verified on a 156-qubit IBM Heron r2.

### Robotics & formal control
Control Barrier Functions, prescribed-decay Riccati Lyapunov certificates, analytical contact Jacobians, and teleoperation dataset distillation — safety certified, not just simulated.
Receipts: [mujoco-capsule-box-derivative](https://github.com/kleitonbernardino-lab/mujoco-capsule-box-derivative), [mink-oscbf](https://github.com/kleitonbernardino-lab/mink-oscbf), [drake-formal-cbf](https://github.com/kleitonbernardino-lab/drake-formal-cbf), [lerobot-keyframe-distillation](https://github.com/kleitonbernardino-lab/lerobot-keyframe-distillation) — all Apache-2.0/BSD-3-Clause, with Python 3.10–3.12 CI.

### High-reliability systems, C++17 & hybrid post-quantum security
Lock-free C++17 primitives, fail-closed hybrid post-quantum key establishment (`X25519 + ML-KEM-768`), and TypeScript/Node.js & Go services, CLIs, and MCP bridges. 36,252 lines of public authored code across 12 languages — explore it [by language, with receipts](https://kleitonbernardino-lab.github.io/languages.html).
Receipts: [cpp17-simhash-ringbuf](https://github.com/kleitonbernardino-lab/cpp17-simhash-ringbuf) (`g++`/`clang++` `-Werror` CI), [pqc-hybrid-kem-handshake](https://github.com/kleitonbernardino-lab/pqc-hybrid-kem-handshake) (Node 22 CI), Node 22 SDK + Go cross-verifier in [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard), Go PR in [google/osv-scalibr#2732](https://github.com/google/osv-scalibr/pull/2732).

### Web3 security & protocol forensics
Deterministic token forensics, cryptographic receipts (RFC 8785 JCS + Ed25519), cross-runtime verification in Python, Go, and TypeScript — running live, replayable offline.
Receipts: [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard) `v2.1.2`, [live app](https://soltail-guard.vercel.app).

### Contact
- Direct email: [kleiton@genesixsa.com.br](mailto:kleiton@genesixsa.com.br)
- Portfolio: [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io)
- Profile & Origins: [genesixsa.com.br/origens](https://genesixsa.com.br/origens)
- Company: [GenesiX S.A.](https://genesixsa.com.br) (Paulista, PE, Brazil · Remote worldwide, `UTC-3`)
