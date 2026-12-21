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

### Connect

- **Portfolio:** [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io)
- **Company:** [GenesiX S.A.](https://genesixsa.com.br)
- **X (Twitter):** [@Gambit_90](https://x.com/Gambit_90)
