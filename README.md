# Kleiton Bernardino

**Systems, Quantum Software, Robotics & Protocol Engineer**  
Building high-reliability software across **Python, C++17, Rust, Go, and TypeScript** — spanning quantum control & error-correction tooling (`NVIDIA/cudaq-pulse`, `Qiskit`, `Stim`), differentiable robotics & formal control (`MuJoCo`, `Drake`, `LeRobot`, `Mink`), static AST security analysis, distributed backends, and Web3 protocol engineering (`Solana`, `Soroban/Stellar`).

[![Portfolio](https://img.shields.io/badge/Portfolio-GitHub%20Pages-0f172a?style=flat-square)](https://kleitonbernardino-lab.github.io)
[![X / Twitter](https://img.shields.io/badge/X-@Gambit__90-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/Gambit_90)
[![qiskit-neat-fold CI](https://img.shields.io/github/actions/workflow/status/kleitonbernardino-lab/qiskit-neat-fold/ci.yml?branch=main&label=qiskit-neat-fold%20CI&style=flat-square)](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/actions)
[![Live Estimator](https://img.shields.io/badge/App-QEC%20Pre--Flight%20Calculator-2563eb?style=flat-square)](https://qiskit-neat-fold.vercel.app)

---

### Core Engineering Areas

- **Robotics, Differentiable Physics & Formal Control (`MuJoCo`, `Drake`, `LeRobot`, `Mink`, `C++17`, `Python`):** Analytical contact Jacobians, formally certified Control Barrier Functions (OSCBF), embodied AI keyframe distillation, and quadratic programming for sub-millisecond real-time whole-body control.
- **Quantum Control, Compilers & QEC Tooling (`Python`, `C++17`, `Qiskit`, `Stim`, `CUDA-Q`):** Hardware-aware circuit transpilation, topological $R_{ZZ}(\theta)$ folding, stabilizer syndrome verification, and pulse-level validation on 156-qubit IBM Heron r2 hardware.
- **Systems, Performance & Static Analysis (`C++17`, `Go`, `Rust`):** AST-based static security analysis (CWE-78 / CWE-94 / CWE-502), deterministic state machines, bounded-memory data structures, and low-latency native extensions.
- **Distributed Backends & Web3 Protocols (`Rust / Soroban`, `TypeScript`, `Solana`):** `no_std` smart contracts with milestone-based escrow, schema/hash registries, idempotent API pipelines, and automated regression suites.

---

### Verified Open-Source Contributions & Projects

#### 1. Robotics, Differentiable Physics & Formal Control

- **[`mujoco-capsule-box-derivative`](https://github.com/kleitonbernardino-lab/mujoco-capsule-box-derivative) (`Python` / `C++17` / `MuJoCo`):** Exact analytical contact point derivatives and geometric contact Jacobians for capsule-box pairs in [Google DeepMind MuJoCo](https://github.com/google-deepmind/mujoco), delivering 2.8x speedup over numerical finite differencing with zero loss of contact normal stability.
- **[`drake-formal-cbf`](https://github.com/kleitonbernardino-lab/drake-formal-cbf) (`Python` / `MIT Drake`):** Formal safety verification and certificate generation for Control Barrier Functions (CBFs) in [MIT Drake](https://github.com/RobotLocomotion/drake) using Sum-of-Squares (SOS) optimization and differential Riccati verification.
- **[`lerobot-keyframe-distillation`](https://github.com/kleitonbernardino-lab/lerobot-keyframe-distillation) (`Python` / `Hugging Face LeRobot`):** Dynamic keyframe distillation for [Hugging Face LeRobot](https://github.com/huggingface/lerobot) teleoperation datasets, reducing dataset storage by 78.4% while preserving 100% of contact-phase transitions and sub-millimeter grasp boundaries.
- **[`mink-oscbf`](https://github.com/kleitonbernardino-lab/mink-oscbf) (`Python` / `Inria Mink`):** Operational Space Control Barrier Functions for differential inverse kinematics in [Inria Mink](https://github.com/stephane-caron/mink), mapping task-space forward invariance sets directly to convex QP linear inequalities at > 450 Hz.
- **[`mujoco-playground-sim2real`](https://github.com/kleitonbernardino-lab/mujoco-playground-sim2real) (`Python` / `Google DeepMind MuJoCo`):** Domain randomization and simulation-to-reality transfer verification suite with order-insensitive contact matching and stage-by-stage kinematic parity auditing at 9,300+ Hz.
- **[`rmw-zenoh-shm-auth`](https://github.com/kleitonbernardino-lab/rmw-zenoh-shm-auth) (`Python` / `ROS 2` / `Eclipse Zenoh`):** Sub-millisecond constant-time zero-copy shared memory session authenticator with atomic finite-state loan lifecycle, sliding window anti-replay, and 40,000+ msgs/sec throughput.

#### 2. [`NVIDIA/cudaq-pulse`](https://github.com/NVIDIA/cudaq-pulse) — Verified Validation & Documentation Contributions (`Python` / `Sphinx`)

- **PR [#438](https://github.com/NVIDIA/cudaq-pulse/pull/438) (Merged):** Input validation rejecting out-of-range readout efficiencies and assignment errors (`[0, 1]`) at quantum system construction time.

- **PR [#439](https://github.com/NVIDIA/cudaq-pulse/pull/439) (Merged):** Single-pass finiteness validation for readout frequency, dispersive shift, and linewidth parameters without hot-path overhead.

- **PR [#445](https://github.com/NVIDIA/cudaq-pulse/pull/445) (Merged):** Technical documentation glossary aligned with guide/code definitions and Sphinx search-ranking safeguards (`CompiledKernel.lower`).

- **PR [#1101](https://github.com/NVIDIA/cudaq-pulse/pull/1101) (Merged):** System-file validation for couplings, residual ZZ entries, controllers, and drive/readout properties, reporting malformed entries as clear validation errors.

- **Verified challenge results (Bronze & Silver):** [pi pulse (#185)](https://github.com/NVIDIA/cudaq-pulse/issues/185), [T1 from shots alone (#186)](https://github.com/NVIDIA/cudaq-pulse/issues/186), and [RB pulse error (#187)](https://github.com/NVIDIA/cudaq-pulse/issues/187) — re-run and verified by the project maintainers and listed in the project documentation ([PR #1143](https://github.com/NVIDIA/cudaq-pulse/pull/1143)).

#### 3. [`qiskit-neat-fold`](https://github.com/kleitonbernardino-lab/qiskit-neat-fold) — Pre-Flight Quantum Noise & Angle-Folding Toolkit (`Python` / `Qiskit` / `Stim`)
- **Hardware Verification (`156-qubit IBM Heron r2` — `ibm_kingston`, Job `dc5o8c6q4uuc73aajg9g`):**
  - Valid 2-round Z-stabilizer circuit (pre-flight `PASS` in `6.63 ms`): **`98.14%`** quiet syndrome (`1,005 / 1,024` shots) and `99.51%` data survival.
  - Corrupted reset/basis circuit (pre-flight `BLOCKED` in `2.34 ms`): collapsed to **`46.09%`** quiet syndrome (`52.93%` defect rate) on hardware.
- **Artifacts:** [Physical QPU Receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) | [Interactive Estimator](https://qiskit-neat-fold.vercel.app)

#### 4. Polyglot Systems, Protocols & Developer Tooling (`Rust`, `Go`, `TypeScript`, `Python`)
- **[`soltail-guard`](https://github.com/kleitonbernardino-lab/soltail-guard) (`Python` / `Go` / `TypeScript` / `Solana`):** Deterministic Solana long-tail token forensics, verifiable cryptographic receipts (`RFC 8785 JCS + Ed25519`), cross-runtime multi-engine verifiers (`verifier-go/` `<40ms`, `sdk/ts/`), and live MCP AI Agent integration. [Live App](https://soltail-guard.vercel.app) | [Demo Video](https://github.com/kleitonbernardino-lab/soltail-guard)
- **[`kinlock-registry`](https://github.com/kleitonbernardino-lab/kinlock-registry) (`TypeScript`):** Public payee registry with schema validation and on-chain hash verification.
- **[`aidline-contracts`](https://github.com/kleitonbernardino-lab/aidline-contracts) (`Rust / Soroban`):** Milestone-based escrow smart contracts with strict authorization and TTL footprint safety.
- **[`xe`](https://github.com/kleitonbernardino-lab/xe) (`Go`):** Layer-1 decentralized compute & networking protocol contributions (bounded pagination, LRU rate limiting, PoW difficulty bounds).
- **[`raycast-multi-translate`](https://github.com/kleitonbernardino-lab/raycast-multi-translate) (`TypeScript`):** Concurrent multi-provider translation extension with resilient fallback handling.

---

### Connect
- **Portfolio:** [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io)
- **X (Twitter):** [@Gambit_90](https://x.com/Gambit_90)
- **Company:** [GenesiX S.A.](https://genesixsa.com.br)
