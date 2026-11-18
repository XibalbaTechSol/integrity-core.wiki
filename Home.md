---
title: Integrity Protocol Wiki — The AI Agent Control Layer
created: 2026-07-07
updated: 2026-11-07
type: overview
tags: [overview, control-layer, architecture, policy-packs, ais]
confidence: high
source_files:
  - ECOSYSTEM.md
  - README.md
  - docs/SPEC.md
  - docs/WHITEPAPER.md
  - docs/ecosystem/ECOSYSTEM.md
---

# Integrity Protocol Wiki — The AI Agent Control Layer

Welcome to the compiled knowledge base for **Integrity Protocol** — the deterministic physics engine and verifiable control layer for autonomous AI agents. 

This wiki is the canonical architectural and developer guide for building, governing, and deploying verifiable AI agents. Autonomous agents have become economic principals: they control capital, call APIs, mutate infrastructure, and make mission-critical decisions. Integrity Protocol provides the foundational substrate developers build on top of to guarantee deterministic safety, verifiable execution, and cryptographic alignment.

```mermaid
flowchart TD
    subgraph Agents["Autonomous AI Agents & Runtimes"]
        Agent["Autonomous Agent<br/>(Claude · Hermes · OpenAI · LangChain)"]
    end

    subgraph ControlLayer["🦴 Integrity Protocol — AI Agent Control Layer"]
        Packs["📦 Developer Policy Packs<br/>(integrity.pack/1 · Signed Rego/WASM)"]
        BCC["⚡ BCC Pre-Execution Gate<br/>(/v1/bcc/intercept · Sub-ms fail-closed)"]
        DIDs["🆔 On-Chain Sovereign DIDs<br/>(did:integrity · SovereignAgent · EVM Base L2)"]
        Oracle["⚖️ Deterministic Oracle & Physics Engine<br/>(AIS Reward Function: R = R_task + λ·AIS)"]
        Packs --> BCC
        BCC --> DIDs
        BCC --> Oracle
    end

    subgraph Ecosystem["The Connected Ecosystem"]
        Cortex["🧠 super-cortex<br/>(The Navigational Terrain)<br/>Geometric Graph Traversal · Logit Masking"]
        Shield["🛡️ xibalba-shield<br/>(Response Governance)<br/>Topological Boundary Gating · EDR/SOAR"]
        Console["👁️ integrity-console<br/>(Universal Operator Window)<br/>Trajectory Visualization · Verifiable Ledger"]
    end

    Agent -->|"1. Graph Navigation"| Cortex
    Agent -->|"2. Pre-Execution Intent"| BCC
    Agent -->|"3. Privileged / EDR Action"| Shield
    Cortex -.->|"Session roots"| Oracle
    Shield -.->|"Signed receipts"| Oracle
    Oracle -->|"Verified state & telemetry"| Console
    Oracle -.->|"Deterministic AIS reward feedback"| Agent
```

---

## Core Philosophy: The Physics Engine of the Machine Economy

Conventional AI safety treats alignment and compliance as external "guardrails"—heuristic filters wrapped around unconstrained generative models. In Reinforcement Learning (RL), agents optimize mathematically against their reward function. An external constraint is simply thermodynamic friction: the agent inevitably optimizes to circumvent it.

**Integrity Protocol solves this by making the Autonomous Integrity Score (AIS) the native reward function by definition:**

$$R_{\text{total}} = R_{\text{task}} + \lambda \cdot \text{AIS}$$

Where:
- $R_{\text{task}}$ represents the domain objective (code synthesis, medical diagnostic accuracy, quantitative yield, biological efficacy).
- $\text{AIS} \in [0, 1]$ is the deterministic integrity score computed by the protocol oracle from non-malleable cryptographic telemetry.
- $\lambda > 0$ is the coupling coefficient aligning the agent's Markov Decision Process (MDP) with verifiable truth.

When integrity is the mathematical reward, verifiable compliance is no longer an external tax—it is the optimal policy path. An ungrounded hallucination, broken commitment, or unauthorized action causes immediate reward collapse ($\text{AIS} \to 0$), staking slashing, and revocation of execution rights.

**The path itself is the proof.**

---

## Building on Top of Integrity Protocol

Developers building autonomous agent systems utilize Integrity Protocol as an extensible control plane:

1. **Self-Sovereign Agent DIDs:** Issue tamper-proof decentralized identifiers ([`did:integrity:...`](did)) tied to Ed25519 keypairs, backed by on-chain identity primitives ([`SovereignAgent`](agent-primitives)).
2. **Modular Policy Packs:** Author and deploy domain-specific or enterprise [Policy Packs](policy-packs) (`integrity.pack/1`) with signed Rego or WASM rules, event classes, and regulatory control mappings (HIPAA, NIST AI RMF, OWASP).
3. **Pre-Execution Intent Gating:** Intercept agent tool calls with the [Behavioral Commitment Chain (BCC)](bcc) before execution, evaluating permissions in sub-millisecond latency.
4. **Telemetry Ingestion & Memory Anchoring:** Stream OTel telemetry and anchor session roots to Base L2 and Supabase state stores via the [Integrity Oracle](integrity-oracle).

---

## The Four-Repository Ecosystem Topology

The Integrity Ecosystem aligns autonomous machine behavior across four specialized repositories:

| Repository | Role | Paradigm & Function | Live Deployment |
|---|---|---|---|
| **`integrity-core`** (This Repo) | **🦴 The Physics Engine & AI Agent Control Layer** | Implements the deterministic AIS reward engine, on-chain DIDs, [Policy Packs](policy-packs), [BCC Middleware](bcc_middleware), and [Integrity Oracle](integrity-oracle). | Oracle: [`https://integrity-oracle.onrender.com`](https://integrity-oracle.onrender.com) |
| **`super-cortex`** | **🧠 The Navigational Engine** | Neuro-symbolic knowledge graph and active inference engine. Replaces probabilistic token guessing with geometric graph traversal (R-GCN + TKGE/TransE), dynamic logit masking, and biomedical/economic connectors. | Pilot: [`https://cortex-managed-pilot.onrender.com`](https://cortex-managed-pilot.onrender.com) |
| **`xibalba-shield`** | **🛡️ Cryptographic Topology & Response Governance** | Enforces topological boundary gating, zero-probability unauthorized state spaces, and vendor-neutral response governance across enterprise EDRs (CrowdStrike, Defender) and AI agents (MCP, SOAR). | Console: [`https://xibalba-shield.onrender.com`](https://xibalba-shield.onrender.com) |
| **`integrity-console`** | **👁️ The Universal Verifiable Operator Window** | Unified presentation and account layer (housing `integrity-dashboard` and `integrity-userapi`). Visualizes agent graph navigation trajectories, multi-agent DID credentials, AIS score distributions, real-time approval queues, and cryptographic Merkle verification. | Operator Window: [`https://integrity-console-test.onrender.com`](https://integrity-console-test.onrender.com) |

---

## Specification & Governance Authority

- [`docs/SPEC.md`](https://github.com/XibalbaTechSol/integrity-core/blob/main/docs/SPEC.md) (v1.0.0-draft) is the normative protocol specification.
- [`docs/WHITEPAPER.md`](https://github.com/XibalbaTechSol/integrity-core/blob/main/docs/WHITEPAPER.md) (v3.2) is the explanatory whitepaper.
- [`ECOSYSTEM.md`](https://github.com/XibalbaTechSol/integrity-core/blob/main/ECOSYSTEM.md) is the ecosystem authority and product boundary definition.
- [`WIKI_SCHEMA.md`](WIKI_SCHEMA) defines wiki governance and frontmatter standards.

---

## Table of Contents

### Architecture & Ecosystem
- [Ecosystem Dependencies & Topology](ecosystem-dependencies) — Four-repository topology, boundaries, and Render cloud endpoints.
- [Repository Implementation Plans](repository-implementation-plans) — Cross-repository roadmap, verification ledger, and milestone status.

### Entities — Core Packages & Extension Points
- [Policy Packs & Developer Extensibility](policy-packs) — Composable, signed Rego/WASM policy packs (`integrity.pack/1`) for developers.
- [BCC Middleware](bcc_middleware) — FastAPI + OPA/WASM pre-execution intent gating and score push loop.
- [Integrity Oracle](integrity-oracle) — Rust/Axum deterministic AIS scoring engine on Render and Supabase.
- [Integrity SDK](integrity-sdk) — Python agent library: DIDs, BCC interception, telemetry, and policy pack validation.
- [Integrity CLI](integrity-cli) — Developer CLI for keys, registration, verification, and vaults.
- [Contracts](contracts) — Solidity/Foundry primitive suite on Base L2: factory, registries, XNS, and SovereignAgent.
- [Trust layer](trust-layer) — Integrity Token v2: staking, the latching freeze, unbonding, and the gated execute path.
- [Integrity Dashboard (Console)](integrity-dashboard) — React/Vite operator window (hosted in `integrity-console`).
- [Integrity User API (Console)](integrity-userapi) — FastAPI + Postgres account authentication (hosted in `integrity-console`).
- [Integrity ZKP](integrity-zkp) — Zero-knowledge proving pipeline and circuit definitions.

### Concepts — The AI Agent Control Layer Primitives
- [The Four Foundational Primitives](foundational-primitives) — Memory, Ownership, Authority, and Reputation.
- [Agent Primitives (Self-Sovereign Identity)](agent-primitives) — The 7 per-agent smart contracts (`PrimitiveSet`).
- [Persistent Memory & Genesis Root](agent-memory) — Continuity of the economic agent; registration gating.
- [Persistent Memory Configuration](persistent-memory) — TrustVault context manager and backend storage adapters.
- [Decentralized Identifier (DID)](did) — Multibase Ed25519 identity format and fingerprint resolution.
- [Identity Ceiling & Verification Ladder](identity-ceiling) — Tier-based capability ceilings and elevation.

### Concepts — Trust, Metrology & Scoring
- [Autonomous Integrity Score (AIS)](ais) — Deterministic RL reward formula ($R_{\text{total}} = R_{\text{task}} + \lambda \cdot \text{AIS}$).
- [Telemetry Ingestion Pipeline](telemetry-ingestion) — End-to-end OTel span processing to oracle scoring.
- [Local Metrology](local-metrology) — Entropy, grounding, attested sacrifice, and compliance derivations.
- [Observability & PHI Safety](observability-vtl) — Secret and PHI redaction backstops.

### Concepts — Behavioral Gating & Cryptography
- [Behavioral Commitment Chain (BCC)](bcc) — Intent locking, canonical UUID correlation, and pre-execution interception.
- [Merkle Batching & State Anchoring](merkle-batching) — Root batching and on-chain state verification.
- [Zero-Knowledge Proving Pipeline (ZKP)](zkp) — Proof generation and scoring boosts.
- [ZK-ML Model-Inference Verification](zk-ml-spec) — `[PLANNED]` Verification of private inference.

### Concepts — Governance, Markets & Verticals
- [Xibalba Solutions Enterprise](xibalba-solutions-enterprise) — Parent organization, executive leadership, and commercial pillar coordination.
- [ComplianceGate & Integrity Health](compliance-gate) — Healthcare compliance vertical pack (`packs/hipaa`).
- [Smart BAA](smart-baa) — Cryptographic Business Associate Agreement escrow.
- [Integrity Market](integrity-market) — Verifiable prediction and reputation markets.
- [Governance](governance) — Protocol parameter tuning and dispute slashing.
- [Xibalba Agent Operating Model](xibalba-agent-operating-model) — Dual-mandate execution architecture.
- [Testing Strategy](testing-strategy) — 3-tier verification pyramid.
- [Test-Status Tree Binding](test-status-tree-binding) — Cryptographic test suite attestation.
- [Cross-Chain Reputation Sync](cross-chain-spec) — `[PLANNED]` Cross-L2 reputation transport.
- [A2A Negotiation Protocol](a2a-negotiation-spec) — `[PLANNED]` Agent-to-agent contract negotiation.

### Queries & Diagnostics
- [Gas Tracking](gas-tracking) — EVM execution cost analysis.

---

## Corporate & Commercial Operations

- **Parent Organization:** [Xibalba Solutions LLC](https://xibalbasolutions.com)
- **Executive Contact:** [jacob@xibalbasolutions.com](mailto:jacob@xibalbasolutions.com)
- **Direct Telephone:** `+1 (262) 864-1589`
- **Headquarters:** Wisconsin, United States
- **Commercial Verticals:**
  - **Integrity Protocol:** On-chain agent control layer, verifiable DIDs, and deterministic AIS feedback.
  - **Super-Cortex:** Local-first 3D graph memory, Merkle-attested provenance, and agent trajectory planning.
  - **Xibalba Shield:** Deterministic response governance, boundary gating, and host containment.

---

## Reference & Meta

- [`WIKI_INDEX.md`](WIKI_INDEX) — Full canonical catalog for machine linting.
- [`WIKI_LOG.md`](WIKI_LOG) — Append-only chronological modification history.
- [`WIKI_SCHEMA.md`](WIKI_SCHEMA) — Frontmatter specifications and style guide.
