# Raksha AI — Your Personal AI Fraud Protection Assistant

Built for the **ET AI Hackathon 2026**, Problem Statement 6: *AI for Digital Public Safety —
Defeating Counterfeiting, Fraud & Digital Arrest Scams.*

Raksha AI is a single-page, frontend-only prototype that turns five ideas from the challenge
statement into a working, demoable tool — no backend, no API keys, no install.

## Run it

Just open `index.html` in any modern browser. That's the whole setup.

## What's inside

| Tab | Feature | Challenge area it addresses |
|---|---|---|
| Scam Message Scanner | Risk-scores pasted SMS / WhatsApp / Email / Telegram text | Citizen Fraud Shield |
| Digital Arrest Check | Classifies a call/video transcript as scam, suspicious, spam or safe | Digital Arrest Scam Detection & Alerting |
| Currency Check | Guided RBI security-feature checklist → genuineness score | Counterfeit Currency Identification |
| Fraud Network | Illustrative graph linking victims, mule accounts, a scam number, a shell entity and an exit wallet | Fraud Network Graph Intelligence |
| Fraud Heat Map | Sample city-level fraud hotspot map | Geospatial Crime Pattern Intelligence |

Every tool runs entirely in the browser: nothing you type or click is uploaded anywhere.

## Why it's built this way

The brief asks for a *proactive, predictive* platform, but also has to be judged in a short demo
slot. So instead of standing up ML pipelines that can't be verified live, every feature uses a
transparent, weighted rule-based engine (regex pattern matching for text, a checklist scorer for
currency, a structured dataset for the graph and map) — real, working logic that a judge can poke
at and immediately understand, and that is intentionally isolated behind a single function per
feature so it's a drop-in swap for a trained model / LLM / computer-vision pipeline / graph
database later. See `architecture.md`, Sections 2 and 5, for the reasoning and the upgrade path.

## Files

```
.
├── index.html                     ← the prototype — open this
├── architecture.md                ← full architecture write-up
├── architecture-diagram.mermaid   ← rendered system diagram
├── Raksha-AI-Architecture.docx    ← Word version of architecture.md
├── README.md                      ← this file
└── docs/
    └── problem-statement.md       ← challenge statement mapped to each feature
```

## Suggested demo order

1. Hero + stats strip — set the scale of the problem
2. Scam Message Scanner — load the sample fake SBI KYC message
3. Digital Arrest Check — load the sample CBI impersonation script
4. Currency Check — tick a few security features live, watch the score move
5. Fraud Network — click through the sample cluster, export a lead summary
6. Fraud Heat Map — click 2–3 city markers
7. Emergency Help panel — 1930 call button + downloadable complaint summary
8. Close on the production-architecture section of `architecture.md`
