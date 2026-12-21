<!-- Profile structure: self-hosted animated SVGs (assets/svg/, dark/light via <picture>), numbered sections 01 Quantum / 02 Robotics / 03 Systems, proof table up top. Elastic by design: add a proof row, a project bullet, or a numbered section + header SVG pair without touching the rest. Every claim links to its receipt. -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/hero-light.svg" />
  <img src="assets/svg/hero-dark.svg" width="100%" alt="Kleiton Bernardino — Systems, Quantum Software, Robotics and Protocol Engineer. Co-Founder and Chief Systems Architect at GenesiX, Paulista, PE, Brazil." />
</picture>

<p align="center">
  <a href="https://kleitonbernardino-lab.github.io"><img src="https://img.shields.io/badge/Portfolio-GitHub%20Pages-0f172a?style=flat-square" alt="Portfolio" /></a>
  <a href="https://genesixsa.com.br"><img src="https://img.shields.io/badge/GenesiX-genesixsa.com.br-f59e0b?style=flat-square" alt="GenesiX" /></a>
  <a href="https://x.com/Gambit_90"><img src="https://img.shields.io/badge/X-@Gambit__90-000000?style=flat-square&logo=x&logoColor=white" alt="X / Twitter" /></a>
  <a href="https://github.com/kleitonbernardino-lab/qiskit-neat-fold/actions"><img src="https://img.shields.io/github/actions/workflow/status/kleitonbernardino-lab/qiskit-neat-fold/ci.yml?branch=main&label=qiskit-neat-fold%20CI&style=flat-square" alt="qiskit-neat-fold CI" /></a>
</p>

I work where software stops being abstract: quantum pulses on real hardware, contact Jacobians in a physics engine, safety certificates a controller can actually enforce. My rule is simple — if I claim it, there is a receipt: a merged PR, a verified challenge, a job ID, a test that ran. AI is one of my tools; the engineering judgment, and the responsibility, are mine.

| Proof, not adjectives | Where to check |
|---|---|
| 4 merged PRs in NVIDIA CUDA-Q Pulse | [#438](https://github.com/NVIDIA/cudaq-pulse/pull/438) · [#439](https://github.com/NVIDIA/cudaq-pulse/pull/439) · [#445](https://github.com/NVIDIA/cudaq-pulse/pull/445) · [#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) |
| Bronze & Silver in 3 verified NVIDIA challenges | [#185](https://github.com/NVIDIA/cudaq-pulse/issues/185) · [#186](https://github.com/NVIDIA/cudaq-pulse/issues/186) · [#187](https://github.com/NVIDIA/cudaq-pulse/issues/187), listed via [PR #1143](https://github.com/NVIDIA/cudaq-pulse/pull/1143) |
| Circuit verified on 156-qubit IBM Heron r2 | [QPU receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) |
| 6 own public projects, all with recognized licenses | Repositories below — Apache-2.0 / BSD-3-Clause / MIT |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-quantum-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-quantum-light.svg" />
  <img src="assets/svg/header-quantum-dark.svg" width="100%" alt="01 — Quantum: pulse level, verified" />
</picture>

**[NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse)** — validation and documentation contributions, merged by the maintainers:

<details>
<summary>The four merged PRs and the verified challenges</summary>

- **PR [#438](https://github.com/NVIDIA/cudaq-pulse/pull/438) (Merged):** input validation rejecting out-of-range readout efficiencies and assignment errors (`[0, 1]`) at quantum system construction time.
- **PR [#439](https://github.com/NVIDIA/cudaq-pulse/pull/439) (Merged):** single-pass finiteness validation for readout frequency, dispersive shift, and linewidth parameters.
- **PR [#445](https://github.com/NVIDIA/cudaq-pulse/pull/445) (Merged):** technical documentation glossary aligned with guide/code definitions.
- **PR [#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) (Merged):** system-file validation for couplings, residual ZZ entries, controllers, and drive/readout properties.
- **Verified challenges (Bronze & Silver):** [pi pulse (#185)](https://github.com/NVIDIA/cudaq-pulse/issues/185), [T1 from shots alone (#186)](https://github.com/NVIDIA/cudaq-pulse/issues/186), [RB pulse error (#187)](https://github.com/NVIDIA/cudaq-pulse/issues/187) — re-run and verified by the maintainers, listed in the project documentation ([PR #1143](https://github.com/NVIDIA/cudaq-pulse/pull/1143)).

</details>

**[qiskit-neat-fold](https://github.com/kleitonbernardino-lab/qiskit-neat-fold)** — pre-flight quantum noise & angle-folding toolkit (`Python` / `Qiskit` / `Stim`, MIT). Verified on 156-qubit IBM Heron r2 (`ibm_kingston`): valid circuit passed pre-flight in 6.63 ms and ran at 98.14% quiet syndrome (1,005/1,024 shots); a corrupted circuit was blocked in 2.34 ms and collapsed to 46.09% on hardware. [Physical QPU receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) · [Interactive estimator](https://qiskit-neat-fold.vercel.app)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-robotics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-robotics-light.svg" />
  <img src="assets/svg/header-robotics-dark.svg" width="100%" alt="02 — Robotics and formal control" />
</picture>

- **[mujoco-capsule-box-derivative](https://github.com/kleitonbernardino-lab/mujoco-capsule-box-derivative)** (`Python` / `MuJoCo`, Apache-2.0): exact analytical contact derivatives and geometric contact Jacobians for capsule-box pairs in [Google DeepMind MuJoCo](https://github.com/google-deepmind/mujoco) — 2.8x over numerical finite differencing, no loss of contact-normal stability.
- **[drake-formal-cbf](https://github.com/kleitonbernardino-lab/drake-formal-cbf)** (`Python` / `Drake`, BSD-3-Clause): formal safety verification and certificate generation for Control Barrier Functions in [MIT Drake](https://github.com/RobotLocomotion/drake), via Sum-of-Squares optimization and differential Riccati verification.
- **[lerobot-keyframe-distillation](https://github.com/kleitonbernardino-lab/lerobot-keyframe-distillation)** (`Python` / `LeRobot`, Apache-2.0): dynamic keyframe distillation for [Hugging Face LeRobot](https://github.com/huggingface/lerobot) teleoperation datasets — 78.4% less storage, 100% of contact-phase transitions preserved.
- **[mink-oscbf](https://github.com/kleitonbernardino-lab/mink-oscbf)** (`Python` / `Mink`, Apache-2.0): Operational Space Control Barrier Functions for differential inverse kinematics in [mink](https://github.com/kevinzakka/mink), Kevin Zakka's MuJoCo IK library (a port of Stéphane Caron's pink) — task-space invariance sets mapped to convex QP inequalities at >450 Hz.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/header-systems-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/header-systems-light.svg" />
  <img src="assets/svg/header-systems-dark.svg" width="100%" alt="03 — Systems and protocols" />
</picture>

- **[soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard)** (`Python` / `Go` / `TypeScript` / `Solana`, MIT) — my own project: deterministic Solana long-tail token forensics with verifiable cryptographic receipts (RFC 8785 JCS + Ed25519) and cross-runtime verifiers. [Live app](https://soltail-guard.vercel.app)

Contributions to third-party projects — forks, not my own repositories:

- **[kinlock-registry](https://github.com/kleitonbernardino-lab/kinlock-registry)** (`TypeScript`) *(fork / contribution)*: public payee registry with schema validation and on-chain hash verification.
- **[aidline-contracts](https://github.com/kleitonbernardino-lab/aidline-contracts)** (`Rust / Soroban`) *(fork / contribution, archived)*: milestone-based escrow smart contracts with strict authorization and TTL footprint safety.
- **[xe](https://github.com/kleitonbernardino-lab/xe)** (`Go`) *(fork / contribution)*: Layer-1 decentralized compute & networking protocol contributions.
- **[raycast-multi-translate](https://github.com/kleitonbernardino-lab/raycast-multi-translate)** (`TypeScript`) *(fork / contribution)*: concurrent multi-provider translation extension with resilient fallback handling.

---

## 04 — Languages, with receipts

Zero trust, yet seeking trust — so every claim here is labeled by level: **(1) publicly verifiable**, anyone can click and check; **(2) private, attested in aggregate** by GitHub's own language metadata, no content explorable; **(3) local, declared by me**, work that never leaves my machine, shown only as aggregate I approve. Declared is never dressed as verified.

This chart is level 1 only: public authored code — own repositories plus external PR additions, counted by extension. Forks alone do not count. Full interactive breakdown, with a proof link per language: [languages page](https://kleitonbernardino-lab.github.io/languages.html).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/languages-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/svg/languages-light.svg" />
  <img src="assets/svg/languages-dark.svg" width="100%" alt="Public authored code by language: TypeScript 12,615 lines, Python 11,967, Lateralus 3,724, JavaScript 2,441, Go 1,913, plus smaller amounts of SQL, HTML, CSS, Solidity, Rust and Shell. Total 33,024 lines." />
</picture>

| Language | Lines | Share | Where it is proven |
|---|---:|---:|---|
| TypeScript | 12,615 | 38.2% | own 238 · merged +0 · open +11,689 · closed +688 |
| Python | 11,967 | 36.2% | own 9,663 · merged +618 · open +1,604 · closed +82 |
| Lateralus (.ltl) | 3,724 | 11.3% | own 0 · merged +0 · open +3,724 · closed +0 |
| JavaScript | 2,441 | 7.4% | own 43 · merged +0 · open +1,994 · closed +404 |
| Go | 1,913 | 5.8% | own 385 · merged +0 · open +538 · closed +990 |
| SQL | 144 | 0.4% | own 0 · merged +0 · open +144 · closed +0 |
| HTML | 144 | 0.4% | own 100 · merged +0 · open +44 · closed +0 |
| CSS | 46 | 0.1% | own 0 · merged +0 · open +46 · closed +0 |
| Solidity | 17 | 0.1% | own 0 · merged +0 · open +0 · closed +17 |
| Rust | 12 | 0.0% | own 0 · merged +0 · open +0 · closed +12 |
| Shell | 1 | 0.0% | own 0 · merged +0 · open +0 · closed +1 |

Strongest receipts: Python merged at [NVIDIA/cudaq-pulse#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101); TypeScript in [gloam-labs/wraith#550](https://github.com/gloam-labs/wraith/pull/550) (open); JavaScript/Node.js CLI in [gloam-labs/wraith#538](https://github.com/gloam-labs/wraith/pull/538) (open) and the Node 22 SDK in [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard); Go in [google/osv-scalibr#2732](https://github.com/google/osv-scalibr/pull/2732) (open) and soltail-guard's cross-runtime verifier.

<details>
<summary>Private work — aggregate only (3 private repositories, not explorable)</summary>

Language presence across my private repositories, published as an aggregate with no names and no content: Python 45.2% · TypeScript 32.0% · HTML 10.7% · JavaScript 7.6% · Rust 1.4% · Jupyter Notebook 0.9% · Other 0.8% · Cython 0.5% · C 0.4% · C++ 0.3% · CSS 0.3%.

Methodology: simple unweighted mean of the per-repository language percentages shown by GitHub, counting 0% where a language is absent — not byte-weighted, and never mixed with the public denominator above.
</details>

---

## 05 — What I can do for you

I build where software meets physics and where correctness has to be proven, not promised. AI is one of my tools; the engineering judgment — and the responsibility for what ships — are mine. Every claim below links its receipt.

### Quantum software, pulse level — strength: proven externally
Validation, pre-flight screening and pulse-level tooling for quantum SDKs and hardware pipelines.
Receipts: 4 merged PRs in [NVIDIA/cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/1101), Bronze & Silver in 3 maintainer-verified challenges, [qiskit-neat-fold](https://github.com/kleitonbernardino-lab/qiskit-neat-fold) verified on a 156-qubit IBM Heron r2.

### Robotics & formal control — strength: proven in own projects
Control Barrier Functions, analytical contact Jacobians, teleoperation dataset distillation — safety you can certify, not just simulate.
Receipts: [mujoco-capsule-box-derivative](https://github.com/kleitonbernardino-lab/mujoco-capsule-box-derivative), [drake-formal-cbf](https://github.com/kleitonbernardino-lab/drake-formal-cbf), [lerobot-keyframe-distillation](https://github.com/kleitonbernardino-lab/lerobot-keyframe-distillation), [mink-oscbf](https://github.com/kleitonbernardino-lab/mink-oscbf) — all Apache-2.0/BSD-3-Clause, with tests and CI.

### Systems, backends & AI infrastructure — strength: proven in volume, merges pending
TypeScript/Node.js and Go services, indexers, CLIs, MCP bridges, deterministic verifiers. 33k lines of public authored code across 11 languages — explore it [by language, with receipts](https://kleitonbernardino-lab.github.io/languages.html).
Receipts: Node 22 TypeScript SDK + Go cross-verifier in [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard) (CI green in 3 runtimes), Go contribution to [google/osv-scalibr](https://github.com/google/osv-scalibr/pull/2732), TypeScript/Node CLI work in open PRs.

### Web3 security & protocol forensics — strength: proven in own product
Deterministic token forensics, cryptographic receipts (RFC 8785 JCS + Ed25519), cross-runtime verification in Python, Go and TypeScript.
Receipts: [soltail-guard](https://github.com/kleitonbernardino-lab/soltail-guard) v2.1.1, [live app](https://soltail-guard.vercel.app).

### Work with me
- Portfolio: [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io)
- Company: [GenesiX S.A.](https://genesixsa.com.br)
- X: [@Gambit_90](https://x.com/Gambit_90)


---

### Connect

- **Portfolio:** [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io)
- **Company:** [GenesiX S.A.](https://genesixsa.com.br)
- **X (Twitter):** [@Gambit_90](https://x.com/Gambit_90)
