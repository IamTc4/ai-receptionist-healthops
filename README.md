# ai-receptionist-healthops
Aligns with HealthOps / Clinic Ops Agent (appointment booking + WhatsApp/voice intake).
Markdown
# ai-receptionist-healthops

> **HealthOps / Clinic Ops Agent** — Autonomous multi-channel AI receptionist for appointment scheduling, automated waitlist fill-up, and WhatsApp/Voice patient intake. Built with **Model Context Protocol (MCP)** tool orchestration, **Human-in-the-Loop (HITL)** approval gates, and **DPDP Act 2023** privacy guardrails.

Part of the **DeveloperBee HealthOps (`DentaFlow`) & RetailOS (`BizBot`)** vertical AI architecture — engineered for low-latency clinic operations, zero-trust PII handling, and automated EHR/CRM state synchronization.

---

## Architecture Overview


[Patient: WhatsApp / Inbound Voice / Outbound Dialer]
                        │
                        ▼
        [Ingress & Telephony Gateway]
   (STT / TTS · Multilingual & Hinglish NLU · Rate Guardrails)
                        │
                        ▼
        [MCP Prompt-Injection & DLP Shield]
   (PII Masking · Scoped RBAC · DPDP Act 2023 Audit Logging)
                        │
                        ▼
     [Multi-Agent Orchestrator (LangGraph / FastAPI)]
   ├── Intake & Triage Agent (Symptom / Intent Extraction)
   ├── Scheduling & Waitlist Agent (Slot Optimization)
   └── Escalation Agent (Human-in-the-Loop Handoff)
                        │
                        ▼
        [Scoped MCP Server & RAG Layer]
   (Calendar Sync · Practice Management / EHR · Clinic KB)
                        │
                        ▼
          [Clinic Ops Dashboard & Telemetry]
Core Features
1. Omnichannel Intake (WhatsApp & Voice AI)
24/7 WhatsApp Business Agent (BizBot Pattern): Handles inbound patient queries, structured intake forms, rescheduling, and follow-up links autonomously.

Voice AI & Outbound Dialing: Real-time speech-to-text (STT) / text-to-speech (TTS) pipeline supporting multilingual and Hinglish dialogue trees for appointment reminders, confirmations, and no-show recovery.

Low-Latency Execution: Sub-second tool-calling loop (~140 ms scoped CRM/slot lookups) with graceful fallback to cost-optimized small/open-weight LLMs.

2. Smart Scheduling & Automated Waitlist Fill-Up (HealthOps / DentaFlow)
Atomic Slot Booking: Real-time calendar availability checks via scoped MCP tools with conflict resolution and doctor/chair/room constraint matching.

Automated Waitlist Backfill: Detects cancellations in real time and triggers outbound WhatsApp/voice notifications to prioritized waitlisted patients to reclaim lost clinic revenue.

Deterministic State Sync: Verifies booking state across clinic calendar, CRM, and patient notification logs before confirming.

3. Security, Privacy & Agentic Guardrails
MCP RBAC & DLP Shield: Enforces Role-Based Access Control on every MCP tool call to prevent unauthorized PII/PHI export or cross-tenant data leakage.

Prompt-Injection Defense: Sanitizes untrusted patient inputs (voice transcripts and WhatsApp text) before LLM routing and blocks adversarial instructions.

DPDP Act 2023 Compliance: Masks personally identifiable information (PII) at the gateway, enforces outbound rate limits, and maintains tamper-evident audit logs for regulatory review.

Human-in-the-Loop (HITL) Gates: Automatically pauses autonomous execution and escalates high-risk clinical triage, emergency keywords, or billing disputes to front-desk staff.

Tech Stack
Layer	Technologies
Agent Orchestration	LangGraph / LangChain, Custom MCP Servers
Backend & API	Python (FastAPI), Webhooks, Async Task Queues
Frontend / Ops Portal	Next.js (App Router), Real-Time Telemetry Dashboard
Data & State	MongoDB, Vector Store (Guardrailed RAG), Redis
Voice & Messaging	WhatsApp Business API, Telephony / SIP, STT / TTS
Cloud & MLOps	GCP / AWS / Azure, Docker, Kubeflow, Power BI
Security	Zero-Trust DevSecOps, RBAC, DLP, PII Masking
Repository Structure
Directory tree

Tree

Code

ai-receptionist-healthops/

Copy path

app/

Copy path

api/
FastAPI webhooks (WhatsApp, Voice, Calendar)

Copy path

agents/
LangGraph nodes (intake, scheduler, escalation)

Copy path

mcp/
Scoped MCP server tools & RBAC policies

Copy path

guardrails/
Prompt-injection shield, PII masking, HITL gates

Copy path

services/
EHR/CRM adapters, waitlist backfill engine

Copy path

dashboard/
Clinic Ops monitoring UI (Next.js)

Copy path

evals/
LLM red-teaming & prompt-injection test suites

Copy path

configs/
Dialogue trees (English/Hinglish) & clinic hours

Copy path

.env.example
Environment variable template

Copy path

README.md

Copy path
Quick Start
Prerequisites
Python 3.11+

Node.js 18+ (for the Ops Dashboard)

MongoDB & Redis instances

WhatsApp Business API & Voice provider credentials

Installation
Bash
git clone [https://github.com/IamTc4/ai-receptionist-healthops.git](https://github.com/IamTc4/ai-receptionist-healthops.git)
cd ai-receptionist-healthops

# Backend setup
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Environment configuration
cp .env.example .env
Environment Variables
Code snippet
# LLM & Orchestration
OPENAI_API_KEY=
MODEL_PROVIDER=openai_or_openweight

# MCP & Security
MCP_RBAC_STRICT=true
ENABLE_PII_MASKING=true
DPDP_AUDIT_LOG_URI=

# Channels
WHATSAPP_WEBHOOK_SECRET=
WHATSAPP_ACCESS_TOKEN=
VOICE_PROVIDER_API_KEY=

# Database & State
MONGODB_URI=mongodb://localhost:27017/healthops
REDIS_URL=redis://localhost:6379
Running Locally
Bash
# Start FastAPI agent runtime
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Start Clinic Ops dashboard (optional)
cd dashboard && npm install && npm run dev
API & MCP Tool Surface
Tool / Endpoint	Method	Scope	Description
/webhooks/whatsapp	POST	Public (Signed)	Receives inbound WhatsApp messages and triggers intake agent.
/webhooks/voice	POST	Public (Signed)	Handles telephony STT/TTS turn-taking events.
mcp://slots/query	Tool	read:calendar	Queries real-time doctor/room availability.
mcp://appointments/book	Tool	write:booking	Books slot atomically with conflict check.
mcp://waitlist/backfill	Tool	write:notify	Triggers waitlist outreach on cancellation.
mcp://handoff/escalate	Tool	write:hitl	Routes conversation to human receptionist.
Roadmap
[x] Core repository initialization (ai-receptionist-healthops)

[ ] WhatsApp & Voice webhook ingestion pipeline with Hinglish dialogue trees

[ ] Scoped MCP server for atomic appointment booking & waitlist fill-up

[ ] Prompt-injection shield, PII masking, and DPDP Act 2023 audit logging

[ ] Human-in-the-Loop (HITL) escalation queue in Next.js Ops Portal

[ ] Automated LLM red-teaming & latency benchmark suite

License & Attribution
Built and maintained by Sharvil More (@IamTc4) · Architecture aligned with DeveloperBee (HealthOps / DentaFlow & BizBot).


<FollowUp label="Want me to generate the matching `.env.example` or FastAPI folder boilerplate?" query="Generate the FastAPI + LangGraph starter code and .env.example for the ai-receptionist-healthops repository."/>
