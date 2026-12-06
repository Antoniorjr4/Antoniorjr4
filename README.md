<h1 align="center">Antonio Rufino</h1>
<p align="center"><strong>Independent Researcher & Software Builder</strong><br/>AI Systems · Programming Languages · Model Efficiency · Verifiable Infrastructure</p>

<p align="center">
  <a href="https://github.com/Antoniorjr4/Aletheia">Aletheia</a> ·
  <a href="https://github.com/Antoniorjr4/commitment-based-knowledge-distillation">Knowledge Distillation</a>
</p>

## About

I build and investigate systems at the intersection of **AI, software engineering, and verifiable execution**. My work spans programming-language design for AI agents, knowledge distillation and model fidelity, and, previously, blockchain-based accountability infrastructure.

My background also includes more than two decades of industrial operations and maintenance leadership, shaping a practical approach to reliability, risk, and engineering.

## Featured work

### 01 · [Aletheia](https://github.com/Antoniorjr4/Aletheia)
**A programming language and execution system for accountable AI agents.**

Aletheia explores how integrity, capabilities, effects, linear obligations, refinements, resource budgets, and transactions can be checked together before agent execution.

**Marco Zero v0.4 (November 2026)** documents:
- Bounded lists and loops, with static worst-case budget accounting.
- Versioned model contracts (Δ), including provider identity, context overhead, and runtime drift detection.
- A Rust-based compiler/runtime and a Python backend with 29 differential test cases requiring byte-identical execution journals.
- Simulated and live prompt-injection evaluations, with explicit limits on what has been formally proved.

Website and documentation: [Λletheia](https://antoniorjr4.github.io/Web_Aletheia/) ([source](https://github.com/Antoniorjr4/Web_Aletheia)).

*Research prototype in active development. Tests and runtime checks should not be confused with mechanized proofs.*

### 02 · Knowledge Distillation & Model Fidelity
**Exploring smaller, more efficient AI systems and auditable teacher–student learning.**

- [Commitment-Based Knowledge Distillation](https://github.com/Antoniorjr4/commitment-based-knowledge-distillation) — experiments and methods around knowledge transfer.
- [Auditable Teacher–Student Fidelity](https://github.com/Antoniorjr4/auditable-teacher-student-fidelity) — studying evidence and verification of student behavior.

I also experiment with local inference and fine-tuning on modest hardware:

- [moe-nvme-limits](https://github.com/Antoniorjr4/moe-nvme-limits) — a measured post-mortem of two attempts to run large models on small home hardware (ternary sparse models and NVMe-streamed Mixture-of-Experts), with raw evidence.

## Archived projects

These projects are no longer maintained. Their repositories remain public for reference.

### [ANNΛ Protocol](https://github.com/AnnaProtocol) · 2025–2026
**Infrastructure for AI accountability, identity, reputation, and attestations.**

An experiment in recording and verifying AI-related attestations with cryptographic commitments and smart contracts. Archived in December 2026.

- [Core system](https://github.com/AnnaProtocol/annaprotocol)
- [Website](https://github.com/AnnaProtocol/annaprotocol.com)
- [Dashboard](https://github.com/AnnaProtocol/dashboard.annaprotocol.online)

### [AvalonCert](https://github.com/Antoniorjr4/AvalonCertMVP) · 2025
Blockchain-backed certificate issuance and verification (Next.js MVP); an early precursor of ANNΛ Protocol.

## Connect

- [LinkedIn](https://www.linkedin.com/company/annaprotocol/) — ANNΛ Protocol organization
- [GitHub organization](https://github.com/AnnaProtocol)

---

<sub>Independent research and engineering. Project maturity, test coverage, and guarantees are described in each repository.</sub>
