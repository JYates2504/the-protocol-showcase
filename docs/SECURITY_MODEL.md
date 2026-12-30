# Security Model — The Protocol (Showcase)

## 1. Scope & Trust Boundaries
This document describes the security boundaries for the sanitized **The Protocol** showcase:
- **Untrusted / External Inputs:** Client requests, overlay events, and any future cross-platform memory ingestion payloads.
- **Orchestration Layer (`C.O.R.E.` & `MUTHER`):** Coordinates routing and response assembly; treated as untrusted with respect to side effects until policy approval.
- **Policy Boundary (`G.U.A.R.D.`):** Validates actions, enforces fail-closed checks, and records decisions.
- **Local Runtime (Docker + Ollama):** Keeps inference on the local Docker network to avoid sending prompts or context to external model APIs.

## 2. Key Assets & Threats
| Asset | Primary Risk | Mitigation |
| :--- | :--- | :--- |
| Prompts & local context | Data exfiltration to third parties | Local-first Ollama execution inside isolated Docker networking |
| Tool / routing actions | Prompt injection or unauthorized execution | Fail-closed `G.U.A.R.D.` checks before side effects |
| Audit history | Tampering or log truncation | Append-only JSONL with SHA-256 chaining/hashing |
| Public repository | Secret or PII leakage | `.gitignore` exclusions, `.env.example` only, no raw logs |

## 3. Fail-Closed Controls
- **Separation of duties:** Keep policy evaluation separate from model generation so a compromised completion cannot self-authorize actions.
- **Least privilege & network isolation:** Expose only the required FastAPI gateway surface; keep internal containers and volumes scoped.
- **Schema & bounds checking:** Validate payloads and enforce concurrency/rate limits before dispatching work.

## 4. Audit Integrity & Verification
- Emit structured JSONL records for policy decisions and boundary events.
- Chain each entry with a SHA-256 digest referencing the prior record so out-of-band edits or deletions are detectable during review.
- Keep live `.jsonl` exports, weights, and `.env` files out of Git.

### Illustrative `guard_events.jsonl` Schema (Planned)

> *Illustrative schema example showing the planned `G.U.A.R.D.` event format and SHA-256 chaining structure. Hashes are truncated placeholders, IDs are synthetic, and rule IDs / `MUTHER` actions reflect target design rather than live runtime captures.*

```json
{"seq":1,"event_id":"evt-0001","timestamp":"2026-12-30T15:00:00Z","source":"C.O.R.E.","action":"route_local_llm","policy_decision":"ALLOW","rule_id":"GUARD-001","payload_sha256":"a3f1...9c2e","prev_hash":"GENESIS","event_hash":"7b4d...11a8"}
{"seq":2,"event_id":"evt-0002","timestamp":"2026-12-30T15:00:04Z","source":"MUTHER","action":"external_network_call","policy_decision":"DENY","rule_id":"GUARD-004","payload_sha256":"d902...4e7b","prev_hash":"7b4d...11a8","event_hash":"e21c...8f03"}
```

- **`seq` / `event_id`:** Monotonic sequence number and synthetic identifier for spotting gaps, duplicates, or reordering.
- **`timestamp`:** UTC ISO-8601 timestamp for correlating `G.U.A.R.D.` decisions with container or SIEM logs.
- **`source` & `action`:** Identifies the requesting component (`C.O.R.E.`, `MUTHER`) and the boundary action checked.
- **`policy_decision` & `rule_id`:** Captures the fail-closed outcome (`ALLOW` or `DENY`) and the rule ID evaluated.
- **`payload_sha256`:** Hash of the canonicalized request payload so reviewers can verify integrity without storing raw prompts.
- **`prev_hash`:** Links to the prior `event_hash` (anchored by `"GENESIS"` on line 1) to expose out-of-band edits or deletions.
- **`event_hash`:** Digest computed over the current record including `prev_hash` to bind the chain together.

## 5. Residual Risks & Open Items
- Showcase docs do not prove runtime resistance against adaptive jailbreaks or supply-chain flaws.
- Planned work: reproducible `compose.example.yaml` health checks, schema/regression tests, and an offline hash-chain verifier example.
