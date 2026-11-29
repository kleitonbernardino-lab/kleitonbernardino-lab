# Kleiton Bernardino

**Quantum Software & Distributed Systems Engineer**  
Building pre-flight verification tooling for quantum error correction (`Qiskit`, `Stim`, `IBM Quantum`) and deterministic backend/protocol infrastructure (`Rust`, `Go`, `TypeScript`, `Python`, `C++17`).

[![Portfolio](https://img.shields.io/badge/Portfolio-GitHub%20Pages-0f172a?style=flat-square)](https://kleitonbernardino-lab.github.io)
[![qiskit-neat-fold CI](https://img.shields.io/github/actions/workflow/status/kleitonbernardino-lab/qiskit-neat-fold/ci.yml?branch=main&label=qiskit-neat-fold%20CI&style=flat-square)](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/actions)
[![Live Estimator](https://img.shields.io/badge/App-QEC%20Pre--Flight%20Calculator-2563eb?style=flat-square)](https://qiskit-neat-fold.vercel.app)

---

### Quantum Error Correction & Compiler Tooling
- **[`qiskit-neat-fold`](https://github.com/kleitonbernardino-lab/qiskit-neat-fold)** — Pre-flight Clifford noise-survival estimator, topological $R_{ZZ}(\theta)$ folding, and stabilizer syndrome readout-conflict guard designed for `0.0 RU` screening before QPU dispatch.
  - **Hardware Verification (`156-qubit IBM Heron r2` — `ibm_kingston`, Job `dc5o8c6q4uuc73aajg9g`):**
    - Valid 2-round Z-stabilizer circuit (pre-flight `PASS` in `6.63 ms`): **`98.14%`** quiet syndrome (`1,005 / 1,024` shots) and `99.51%` data survival.
    - Corrupted reset/basis circuit (pre-flight `BLOCKED` in `2.34 ms`): collapsed to **`46.09%`** quiet syndrome (`52.93%` defect rate) on hardware.
  - **Artifacts:** [Physical QPU Receipt](https://github.com/kleitonbernardino-lab/qiskit-neat-fold/blob/main/PROVA_FISICA_QPU_HERON_R2.md) | [Interactive Estimator](https://qiskit-neat-fold.vercel.app)

---

### Systems, Protocols & Backend Engineering
- **Smart Contracts & Web3 Infrastructure:** Soroban smart contracts (`soroban-sdk`, `no_std`, state TTL lifecycle, ledger footprinting), Stellar Horizon/RPC integrations, and multi-auth verification.
- **High-Reliability Backends:** Bounded pagination, LRU rate limiting, idempotent transactional state machines, and deterministic regression test suites in `Go`, `Rust`, `TypeScript`, and `Python`.

---

*Open to technical collaboration in quantum error correction, compiler verification, and systems infrastructure — [kleitonbernardino-lab.github.io](https://kleitonbernardino-lab.github.io).*
