# The Protocol — Local Multi-Agent AI Collective (Showcase)

**Status:** In Progress (Architecture & Security Showcase)  
**Tech Stack:** Python, FastAPI, Docker, Ollama, SHA-256 JSONL Audit Logging

## Overview

A sanitized portfolio showcase documenting **The Protocol**, a local multi-agent AI collective designed to keep inference, orchestration, and policy enforcement inside a containerized environment. This repository focuses on system boundaries, auditability, and operational trade-offs rather than publishing raw internal prompts or runtime logs.

## Component Architecture

* **C.O.R.E.:** Core orchestration layer coordinating task routing and agent responses over local FastAPI/Ollama services.
* **G.U.A.R.D.:** Policy enforcement and guardrail boundary responsible for validating actions and writing tamper-evident SHA-256 JSONL audit logs.
* **M.U.T.H.E.R.:** Higher-level coordination and planned integration surface (voice/TTS output, cross-platform memory ingestion, and UI overlays).

```text
[Client / Overlay]
        │
        ▼
[FastAPI Gateway] ──▶ [G.U.A.R.D. Policy & SHA-256 JSONL Ledger]
        │
        ▼
  [C.O.R.E. Router] ──▶ [MUTHER Coordinator]
        │
        ▼
[Ollama Local Runtime (Docker Network)]
```
### System Component Glossary

| Service | Expansion | Engineering & Security Role | Status |
| --- | --- | --- | --- |
| **C.O.R.E.** | Central Orchestration & Routing Engine | Request routing, Ollama LLM calls, and multi-agent handoffs | Active |
| **G.U.A.R.D.** | Governance, User Approval & Risk Defense | Deterministic policy checks, human-in-the-loop gates, and SHA-256 JSONL audit logs | Active |
| **M.U.T.H.E.R.** | Memory, Unified Trace & Historical Entity Retrieval | Local read-only knowledge/RAG indexing (Obsidian/Graphify) with source citations | Planned |
| **S.C.O.U.T.** | Secured Collection, OSINT & Untrusted Triage | External ingestion boundary; quarantines untrusted data prior to inspection | Planned |
| **F.O.R.G.E.** | Fabrication, Operations & Remediation Generation Engine | Drafts code, configs, and runbooks behind explicit approval gates | Planned |
| **A.L.P.H.A.** | Adversarial Logging, Policy Harness & Audit | Automated purple-team eval suite, prompt-injection tests, and drift tracking | Planned |


## Security & Engineering Controls

* **Local-First Inference:** Keeps model execution inside Docker/Ollama to reduce third-party data exposure.
* **Fail-Closed Policy Boundaries:** Separates agent routing from policy checks so unverified actions can be blocked or logged.
* **Verifiable Audit Trail:** Append-only JSONL records with SHA-256 chaining/hashing to support incident review and integrity checks.
* **Sanitized Public Surface:** Excludes `.env`, model weights, local volumes, and live audit exports.

### Trust Boundaries & Status

| Boundary / Risk | Control | Status |
| --- | --- | --- |
| Prompt / tool injection | Fail-closed policy gate (`G.U.A.R.D.`) before `C.O.R.E.` routing | Documented (design) |
| Audit log tampering | Append-only JSONL + SHA-256 chaining | Sample fixture added (`examples/audit_record.sample.json`) |
| Secret / PII exposure | Local Ollama runtime; `.env`, weights, and live logs excluded | Enforced in showcase |
| Cross-service blast radius | Internal Docker network isolation | Planned |

### Repository Scope & Artifacts

* **`examples/audit_record.sample.json`** — Sanitized two-line JSONL audit log fixture showing `G.U.A.R.D.` → `C.O.R.E.` SHA-256 hash chaining.
* **`docs/`** — Architecture and security design documentation.
* **`.env.example`** — Template configuration with zero real tokens, credentials, or local paths.
* **Planned / Not in this repo:** `MUTHER` TTS voice output, cross-platform memory ingestion, and cassette-futurism visual overlays.

## Roadmap & Next Milestones

* **Voice & Memory:** Integrate local text-to-speech output and controlled memory ingestion pipelines.
* **Hardening:** Add schema validation tests, rate/concurrency limits, and reproducible `compose.example.yaml` health checks.
* **Observability:** Pair audit logs with lightweight red-team/prompt-injection regression checks.
