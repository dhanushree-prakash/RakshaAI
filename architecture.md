# Raksha AI — Architecture & Project Documentation

**Project:** Raksha AI — Your Personal AI Fraud Protection Assistant
**Hackathon:** ET AI Hackathon 2026
**Problem Statement 6:** AI for Digital Public Safety — Defeating Counterfeiting, Fraud & Digital Arrest Scams

---

## 1. Overview

Raksha AI is a prototype public-safety assistant that helps citizens recognize fraud in real time,
across three core surfaces:

| # | Feature | What it does |
|---|---------|---------------|
| 1 | **AI Scam Message Scanner** | Analyzes pasted SMS / WhatsApp / Email / Telegram text and returns a risk score, flagged signals, and a recommended action. |
| 2 | **Digital Arrest Scam Detector** | Classifies a call/video transcript as *Digital Arrest Scam*, *Suspicious*, *Spam*, or *Safe*, with confidence and reasoning. |
| 3 | **National Fraud Heat Map** | Geospatial view of sample fraud hotspots across Indian cities — type, case count, and estimated loss. |

Supporting elements: a live-style stats dashboard, an always-visible **Emergency Help** panel
(Call 1930 / Cyber Crime Portal / downloadable complaint summary).

---

## 2. Prototype Scope (what's built now vs. what's simulated)

This is a **single-page, frontend-only prototype** — no backend server is required to run or demo it.

- **Real, working logic:** the scam-message and digital-arrest analyzers use a genuine
  rule-based scoring engine (regex pattern matching against known scam vocabulary: impersonation
  terms, urgency phrases, OTP/CVV requests, unverified links, threat-of-arrest language, etc.),
  computed live in the browser as you type.
- **Simulated for demo:** the heat map uses sample/illustrative city data rather than a live
  complaints database, and there is no persistent storage or authentication layer.
- **Why this is a legitimate architecture, not a shortcut:** the rule-based engine is intentionally
  isolated behind a single scoring function so it can be swapped for a real model (fine-tuned
  classifier or an LLM API call) without touching any UI code — see Section 5.

---

## 3. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│                                                                   │
│   ┌───────────────┐   ┌───────────────────┐   ┌───────────────┐ │
│   │ Scam Message  │   │  Digital Arrest    │   │  Fraud Heat   │ │
│   │   Scanner UI  │   │  Classifier UI     │   │   Map UI      │ │
│   └───────┬───────┘   └─────────┬──────────┘   └───────┬───────┘ │
│           │                     │                       │        │
│           ▼                     ▼                       ▼        │
│   ┌─────────────────────────────────────────┐   ┌───────────────┐│
│   │      Detection Engine (JS, client-side)   │   │ Sample Geo   ││
│   │  • Pattern library (impersonation, OTP,   │   │ Dataset      ││
│   │    urgency, links, payment pressure...)   │   │ (10 cities)  ││
│   │  • Weighted scoring → risk % + verdict    │   └───────────────┘│
│   └─────────────────────────────────────────┘                     │
│                                                                   │
│   ┌───────────────────────────────────────────────────────────┐ │
│   │  Emergency Help: tel:1930 · cybercrime.gov.in · report .txt│ │
│   └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

See `architecture-diagram.mermaid` for the rendered version of this diagram, and Section 5 below
for the recommended production architecture.

---

## 4. Tech Stack (current prototype)

| Layer | Technology |
|---|---|
| Structure | Single-file HTML5 |
| Styling | Hand-written CSS (custom design system — no framework) |
| Interactivity | Vanilla JavaScript (ES6) |
| Fonts | Space Grotesk (display), Inter (body), IBM Plex Mono (data/scores) — Google Fonts |
| Detection logic | Rule-based weighted regex scoring engine |
| Data | In-memory sample dataset (10 Indian cities) |
| Hosting need | None — opens directly in any browser, or served as a static file |

No build tools, package manager, database, or API keys are required to run this prototype —
this was a deliberate choice so it can be opened and demoed instantly.

---

## 5. Recommended Production Architecture (future scope)

The prototype is structured so each piece below is a drop-in replacement, not a rewrite:

```
Client (React/Vite)
   │
   ▼
API Gateway (Django REST Framework / FastAPI)
   │
   ├── /analyze-message   → LLM (e.g. Gemini) + fine-tuned scam classifier
   ├── /analyze-call      → Speech-to-text + digital-arrest classifier
   ├── /verify-currency   → Computer vision model (OpenCV/CNN)
   ├── /heatmap           → PostGIS-backed complaints database, live aggregation
   ├── /chatbot           → RAG pipeline over cybercrime advisory content
   └── /report            → PDF generation + NCRP portal integration
   │
   ▼
PostgreSQL + PostGIS (complaints, users, fraud reports, chat history)
```

**Future scope features (not built in this prototype):** fake currency computer-vision detector,
conversational chatbot, live complaints database, JWT authentication, admin dashboard,
voice-based scam detection, deepfake detection, and blockchain-verified complaint trails.

---

## 6. Demo Flow (suggested)

1. **Hero + stats strip** — set context: scale of the problem (digital arrest losses, cybercrime stats).
2. **Scam Message Scanner** — paste the pre-loaded fake SBI KYC message → show live risk score + flags.
3. **Digital Arrest Detector** — paste the CBI impersonation script → show classification + advice.
4. **Fraud Heat Map** — click 2–3 city markers → show type/cases/loss detail panel.
5. **Emergency Help** — show the 1930 call button and downloadable complaint summary.
6. Close on the "Recommended Production Architecture" slide to show scalability thinking.

---

## 7. Files in this submission

| File | Purpose |
|---|---|
| `index.html` | The working prototype (open directly in a browser) |
| `architecture.md` | This document |
| `architecture-diagram.mermaid` | Rendered architecture diagram |
