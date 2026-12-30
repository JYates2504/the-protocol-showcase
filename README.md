# The Protocol — Local Multi-Agent AI Collective (Showcase)

**Status:** In Progress (Architecture & Security Showcase)  
**Tech Stack:** Python, FastAPI, Docker, Ollama, SHA-256 JSONL Audit Logging

## Overview

A sanitized portfolio showcase documenting **The Protocol**, a local multi-agent AI collective designed to keep inference, orchestration, and policy enforcement inside a containerized environment. This repository focuses on system boundaries, auditability, and operational trade-offs rather than publishing raw internal prompts or runtime logs.

## Component Architecture

* **C.O.R.E.:** Core orchestration layer coordinating task routing and agent responses over local FastAPI/Ollama services.
* **G.U.A.R.D.:** Policy enforcement and guardrail boundary responsible for validating actions and writing tamper-evident SHA-256 JSONL audit logs.
* **MUTHER:** Higher-level coordination and planned integration surface (voice/TTS output, cross-platform memory ingestion, and UI overlays).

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
