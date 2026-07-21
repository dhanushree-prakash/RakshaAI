# Challenge Statement → Raksha AI Feature Map

**Challenge:** Build an AI-powered Digital Public Safety Intelligence platform that equips law
enforcement agencies, financial institutions, and citizens with proactive tools to detect,
disrupt, and respond to digital fraud networks, counterfeit currency circulation, and organised
scam operations — shifting from reactive case investigation to predictive threat neutralisation.

## What the brief suggested, and what Raksha AI built instead (simplified, demoable)

| Suggested area | Full production ask | Raksha AI prototype (deliberately simplified) |
|---|---|---|
| Digital Arrest Scam Detection & Alerting | Real-time classifier on call flow, spoofing signatures, video metadata + automated MHA alerts | Digital Arrest Scam Detector — transcript-based rule classifier with confidence + advice, ready to swap in a speech-to-text + ML pipeline |
| Counterfeit Currency Identification Agent | On-device computer vision across microprint, UV features, all denominations | Counterfeit Currency Checklist — guided RBI security-feature checklist with a live genuineness score, ready to swap in a CV model |
| Fraud Network Graph Intelligence | Graph AI over transaction metadata, call records, device fingerprints, court-admissible packages | Fraud Network Graph (illustrative) — sample victim/mule/number/shell/wallet cluster, click-through detail panel, exportable lead summary, ready to swap in a real graph database |
| Geospatial Crime Pattern Intelligence | Live command-centre map of complaints, seizures, hotspots | National Fraud Heat Map — sample city-level hotspot view with severity, case count and loss detail |
| Citizen Fraud Shield (multi-channel) | WhatsApp / IVR / app conversational AI in 12 languages | AI Scam Message Scanner — instant risk score and plain-language advice for pasted text, the core "citizen verdict" experience in browser form |

## Why this scope

The suggested technologies (computer vision, graph AI, NLP/LLMs, geospatial intelligence, speech
AI) are all valid production directions, but a hackathon demo slot is minutes long and needs to be
verifiable live, in front of a judge, without cloud credentials or trained models. Raksha AI
implements every feature as a transparent, explainable, weighted-scoring engine that runs entirely
client-side — genuine working logic, not a mockup — while being architected (see
`architecture.md`, Section 5) so each engine is a single, isolated function that can be replaced by
the corresponding production technology without any UI rewrite.
