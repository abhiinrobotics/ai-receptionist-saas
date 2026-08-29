# AI Receptionist SaaS — Project Context

Read this file in full before doing any planning or implementation work. This is a real business, not a demo — every architecture decision should be evaluated for production reliability, cost-per-call, and multi-tenant scalability, not just "does it work once."

## What this is

Multi-tenant SaaS: AI phone receptionist for restaurants. A restaurant connects a phone number; customers call and an AI answers questions, takes reservations, records special requests/allergies, and transfers to a human when it can't safely handle something. Beachhead market is Pune, India. Long-term direction is a general AI customer-communication platform (restaurants → clinics, hotels, real estate, services), but do not build for that generality yet — restaurant-only for now.

Founder: solo, working part-time around a full-time internship. Near-term target ~₹1L/month profit; long-term target 50–100+ paying restaurants (~₹8–12L MRR) as a business worth building toward acquisition. Moat is NOT the LLM — it's reservation workflow, restaurant-specific config, call/customer data, dashboard, and reliability. Never justify an architecture choice by "the model is smart enough" — justify it by workflow integration and reliability.

## Locked-in stack decisions

- **LLM**: Gemini via Google AI Studio API (has Google AI Pro plan). No local LLM hosting.
- **Backend**: Python + FastAPI
- **Database**: PostgreSQL
- **Cloud**: Oracle Cloud (Always Free tier)
- **No vector DB** unless restaurant knowledge actually outgrows structured Postgres data — don't add one preemptively.
- **No microservices split** — one deployable backend + Postgres + voice agent + reverse proxy, until there's an actual operational reason to split.
- **Jetson Nano (4GB, JetPack R32.7.6, Python 3.6.9)** is dev/edge experimentation only — never the LLM/STT/TTS host. Do not propose running inference on it.

## Explicitly NOT decided yet — do not silently pick one

- Telephony provider (must support Indian numbers, realtime audio, webhooks, human transfer)
- STT provider
- TTS provider
- Exact Gemini model
- Voice-agent framework: AIReceptionist-derived / LiveKit Agents / Pipecat / custom
- Final Postgres schema (conceptual entities exist: Restaurant, Customer, PhoneNumber, Reservation, Call, RestaurantConfig — see 05_Database/)
- Restaurant phone number model (platform-provided vs restaurant's existing number)
- Pricing model (flat vs base+usage+premium)

When a task touches any of these, flag it as an open decision rather than assuming — surface options with tradeoffs (cost, latency, India support, multi-tenant fit) instead of picking silently.

## Current phase — do not skip ahead

```
Business understanding → Market validation → Repo study → Tech decisions
→ Voice POC → Reservation MVP → Multi-restaurant platform
```

We are at **repo study → tech decisions**. Do NOT start building the full SaaS, dashboard, billing, multi-language support, WhatsApp automation, or any "Out of Scope" item below. The next concrete milestone is a single working loop:

```
Real phone call → AI answers → STT → Gemini → TTS → AI speaks
```
then
```
"Book a table" → collect date/time/party size/name/phone/requests/allergies
→ reservation tool → PostgreSQL → confirmation
```

One restaurant, one working reservation loop, end to end — before anything else.

## Explicitly out of scope for now

Local LLM/Whisper/neural TTS, vector DB without demonstrated need, microservices, full CRM, analytics, multi-vertical support, outbound campaigns, WhatsApp automation, multi-location enterprise features, full billing system, polished dashboard before the core call loop is proven.

## Repo structure

Numbered folders `01_Product_Requirements` through `21_Docs` — each folder maps to one concern (architecture, database, backend, voice pipeline, telephony, LLM, docker, deployment, testing, API docs, UI/UX, prompts, sales, legal). Full mapping is in `21_Docs/project_decisions.md`. **Always write decisions to the matching numbered folder**, not just to chat output — `21_Docs/project_decisions.md` is the running architecture-decision log, especially important since multiple AI tools (ChatGPT, Claude Code, Claude.ai) touch this project.

## Working style

- Plan before coding. Don't generate implementation until a decision is confirmed.
- Terse technical communication preferred — skip preamble, get to the point.
- This person is an experienced embedded/robotics engineer (PX4, MAVLink, companion computers) but new to voice-agent/SaaS backend patterns — explain telephony/voice-pipeline-specific concepts, don't over-explain general software engineering.
- Full repo: `~/abhiinrobotics/ai-receptionist-saas`, GitHub `abhiinrobotics/ai-receptionist-saas`, branch `main`.
