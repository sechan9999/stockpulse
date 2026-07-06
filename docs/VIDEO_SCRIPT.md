# Demo Video Script — Macro Pulse (≤ 5 minutes, YouTube)

Judging: video quality is worth 10/100 points. Keep it under 5:00, screen-record the live app, speak over it. Suggested timing below.

## 0:00–0:30 — Hook & Problem
> "Retail traders look at a 14-day RSI. Hedge funds look at credit spreads, yield curves, and macro regimes. Macro Pulse closes that gap: a free, live, hedge fund-grade macro dashboard with a Gemini-powered AI analyst on top."

Show: landing page of https://hf-macro-dashboard.streamlit.app

## 0:30–1:30 — Quant Engine Tour (fast)
- Performance tab: tear sheet (Sharpe, Sortino, Calmar), drawdown chart — 10s
- Macro & Rates: 10Y yield, credit spread, curve slope — 10s
- Regime tab: Risk-On/Neutral/Risk-Off classification, per-regime stats — 15s
- Expected Returns: Ridge model with ±1σ bands — 10s
- Risk Sim: Monte Carlo fan chart, VaR/CVaR table — 15s

> "Every number here is computed live from yfinance — no API key, no CSVs."

## 1:30–3:30 — The Agent (centerpiece — spend the most time here)
1. Open the ✨ Gemini AI Analyst tab
2. Expand "View Macro Context Sent to Gemini" — show the structured live context (regime score, yields, vol, drawdown, momentum)
> "This is what makes it an agent, not a chatbot: its entire worldview is assembled from the live quantitative state of the platform, and you can inspect every byte of it."
3. Select **Full Macro Briefing** → Generate → scroll the structured output
4. Switch to **Risk Assessment** or **Custom Q&A**, ask something like "Should I be overweight equities given the current regime?" → show the answer referencing live data

## 3:30–4:15 — Architecture & Key Concepts
Show the architecture diagram from the README. Say:
> "Three course concepts in production: an **agent** with a perceive-contextualize-reason-act loop; **deployability** — this exact repo auto-deploys to Streamlit Cloud and runs containerized on Google Cloud Run with Cloud Build CI/CD; and **security** — keys via secrets or masked session-only input, keyless public data, and the agent is read-only by design: it can analyze markets but never trade."

## 4:15–4:45 — Findings
> "Biggest learning: with a well-structured context prompt, Gemini Flash produces analysis comparable to institutional research notes. And the regime signal gates everything — Risk-Off months look statistically like a different market."

## 4:45–5:00 — Close
> "Macro Pulse — institutional macro intelligence, free for everyone. Links to the live app and repo are in the description."

## Recording checklist
- [ ] 1080p screen recording, dark theme visible
- [ ] Under 5:00 total
- [ ] Upload to YouTube as **Public** or **Unlisted**
- [ ] Put live-app + repo links in the video description
- [ ] Paste the YouTube URL into the Kaggle writeup before submitting
