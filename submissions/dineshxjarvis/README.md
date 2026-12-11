# ANCHOR (Signal Desk)

## Participant
- **Name:** Dinesh
- **GitHub:** @dineshxjarvis
- **Team:** Codebinders
- **Teammates:** @iniyan8885, @poornima2006188

## Project
- **Repository:** https://github.com/iniyan8885/Anchor-Promptwaves-
- **Demo / video:** https://youtu.be/6dGqp8Nglik

### Problem
Financial research assistants built on LLMs often make up numbers, fall for prompt injections or unverified social-media rumours, and sound very confident even when the evidence is thin or contradictory. We wanted a research desk that keeps only what signed sources can prove, and says "I don't know" when the evidence isn't enough.

### Approach
ANCHOR is an evidence-gated AI research and paper-portfolio desk with four layers:

- **Admissibility and provenance gate:** blocks prompt-injection patterns, verifies HMAC signatures on trusted documents, enforces cutoff dates, and clusters independent sources so duplicated or doctored figures get quarantined. Each item is marked ADMIT, QUARANTINE or REJECT.
- **4-agent debate with a rule-based judge:** Bull, Bear, Macro and Quant agents argue over the admitted passages using LangGraph and cross-examine each other. A deterministic judge then drops any claim whose quoted span, numbers, direction or period can't be traced back to its cited passage.
- **Conformal abstention and a risk-capped paper portfolio:** split-conformal prediction sets abstain when evidence is thin or conflicting instead of forcing a call. A bounded exposure signal (0.5x to 1.0x) and hard caps (10% per company, 25% per sector, 20% cash) keep risk under control.
- **Tamper-evident audit trail and judge workspace:** every run is stored in a SHA-256 hash-chained SQLite ledger, and judges can compare before/after results side by side when a single feed item is injected.

### Tech stack
Python, FastAPI, LangGraph, React, Vite, scikit-learn, pandas, NumPy, SQLite, Docker, Google Cloud Run, yfinance. Platform: Web.

## My contribution
I built the reasoning core of ANCHOR. I set up the Bull, Bear, Macro and Quant agents in LangGraph and wrote the cross-examination step, then worked on the rule-based judge that throws out any claim it can't trace back to its cited passage. I also worked on the conformal abstention logic and the risk-capped paper portfolio, and on the frontend and deployment so the whole thing runs as a web app.

## What I learned
Getting four agents to disagree usefully was easier than making the judge strict enough to catch weak claims. Letting the system abstain turned out to be better than forcing a prediction when the evidence was thin. Next, I'd test the portfolio caps on more real market data.
