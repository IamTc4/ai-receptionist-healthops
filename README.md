# ai-receptionist-healthops

> **Architecture & Specification Repository** — Reference design for a **HealthOps / Clinic Ops Agent** covering appointment scheduling, automated waitlist backfill, and WhatsApp/Voice patient intake. No application source code is stored in this repository.

Aligned with [DeveloperBee](https://developerbee.online/) (**HealthOps / DentaFlow** and **BizBot** vertical AI patterns) and maintained by [IamTc4](https://github.com/IamTc4).

---

## Table of Contents
1. [Scope & Repository Policy](#scope--repository-policy)
2. [Target System Architecture](#target-system-architecture)
3. [Operational Capabilities](#operational-capabilities)
4. [Security, Privacy & Compliance](#security-privacy--compliance)
5. [Tool & Interface Contracts](#tool--interface-contracts)
6. [Planned Documentation Artifacts](#planned-documentation-artifacts)
7. [Attribution](#attribution)

---

## Scope & Repository Policy
- **Purpose:** Defines system boundaries, MCP tool contracts, guardrail policies, compliance controls, and deployment topology for clinic reception automation.
- **Code Policy:** Application source code, credentials, and runtime binaries are intentionally excluded from this repository; production builds reside in separate private or client-owned repositories.

---

## Target System Architecture
1. **Ingress & Telephony Plane**
   - WhatsApp Business API webhook ingestion with signature verification, idempotency keys, and per-tenant rate limits.
   - Telephony/SIP gateway with real-time STT/TTS turn-taking, multilingual and Hinglish dialogue trees, inbound intake, and outbound no-show recovery.
2. **Guardrail & Policy Layer**
   - Prompt-injection sanitization and instruction isolation on untrusted messages and transcripts.
   - Gateway PII/PHI masking, DLP filtering, MCP RBAC enforcement, and DPDP Act 2023 audit logging.
3. **Multi-Agent Orchestration Layer**
   - **Intake & Triage Agent:** Extracts visit intent, urgency cues, and structured intake fields; falls back to cost-optimized small or open-weight models where suitable.
   - **Scheduling & Waitlist Agent:** Resolves doctor, chair, and room constraints; executes conflict-checked bookings and prioritized waitlist backfill on cancellations.
   - **HITL Escalation Agent:** Enforces mandatory human-in-the-loop handoff for clinical emergencies, ambiguous triage, or billing disputes.
4. **Tool, State & Telemetry Plane**
   - Scoped MCP tools for calendar queries, atomic reservations, backfill notifications, and handoffs.
   - Clinic knowledge-base RAG, transactional booking state, Redis locks/queues, and a telemetry console.

---

## Operational Capabilities
- **Omnichannel Intake:** 24/7 WhatsApp (`BizBot` pattern) + inbound/outbound voice with Hinglish support and low-latency scoped lookups (~140 ms hot-path budget).
- **Smart Scheduling & Waitlist Fill-Up:** Doctor/chair/room constraint matching, atomic slot locking, real-time cancellation detection, and automated backfill outreach.
- **Deterministic State Sync:** Cross-checks calendar availability, CRM/EHR records, and notification logs prior to confirming appointments.

---

## Security, Privacy & Compliance
- **MCP RBAC:** Least-privilege scopes (`read:calendar`, `write:booking`, `write:notify`, `write:hitl`) with strict tenant isolation.
- **DLP & PII Redaction:** Strips sensitive identifiers before LLM context assembly and blocks unauthorized exports.
- **DPDP Act 2023 Readiness:** Consent/retention metadata, outbound rate guardrails, and tamper-evident audit trails.
- **HITL Gates:** Pauses autonomous execution on emergency keywords, clinical risk, or billing disputes.

---

## Tool & Interface Contracts
- `POST /webhooks/whatsapp` (Signed) — Inbound WhatsApp events and intake trigger.
- `POST /webhooks/voice` (Signed) — Telephony STT/TTS turn-taking events.
- `mcp://slots/query` (`read:calendar`) — Real-time doctor/chair/room availability.
- `mcp://appointments/book` (`write:booking`) — Conflict-checked slot reservation.
- `mcp://waitlist/backfill` (`write:notify`) — Prioritized waitlist outreach on cancellation.
- `mcp://handoff/escalate` (`write:hitl`) — Escalation to front-desk staff.

---

## Planned Documentation Artifacts
- `docs/architecture.md` — Sequence flows, failover modes, and SLA budgets.
- `docs/mcp-contracts.md` — JSON schemas, error codes, and RBAC matrices.
- `docs/compliance-dpdp.md` — Masking rules, retention policies, and audit event formats.
- `docs/eval-rubric.md` — Red-team prompt-injection suites and escalation benchmarks.

---

## Attribution
- **Maintainer:** Sharvil More ([IamTc4](https://github.com/IamTc4))
- **Reference Ecosystem:** [DeveloperBee](https://developerbee.online/) (`HealthOps / DentaFlow`, `BizBot`, MCP & Guardrail patterns)
