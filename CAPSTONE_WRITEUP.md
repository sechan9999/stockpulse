# Macro Pulse — AI-Powered Institutional Macro Stock Market Dashboard

> **Kaggle Writeup — AI Agents: Intensive Vibe Coding Capstone Project**
> **Track:** Freestyle
> Copy everything below this block into the Kaggle Writeup editor.

---

**Title:** Macro Pulse — AI-Powered Institutional Macro Stock Market Dashboard

**Subtitle:** A hedge fund-grade macro intelligence agent that combines quantitative regime modeling, machine learning, and a Gemini-powered analyst copilot — free, live, and open source.

---

## Track: Freestyle

Macro Pulse doesn't fit neatly into Agents for Good, Business, or Concierge — it's an experimental bridge between institutional quantitative finance and retail accessibility, which is exactly what the Freestyle track is for.

## 💡 Inspiration

In a world of "meme stocks" and noise, I noticed a gap between retail technical analysis (simple charts) and institutional macro-risk management. Most retail traders look at a 14-day RSI, while hedge funds look at credit spreads, yield curves, and macro regimes. I wanted to build a bridge — a tool that combines high-level economic data with granular technical signals to give a "full-spectrum" view of the US market, with an AI analyst agent sitting on top that interprets all of it the way a senior strategist would.

## 🎯 What It Does

Most retail investors lack access to the macro analytical tools used by hedge funds — regime classifiers, factor models, Monte Carlo risk engines, and AI analyst copilots. Macro Pulse bridges that gap by integrating **8 analytical modules** into a single, free, live dashboard:

1. **Performance** — Cumulative returns vs SPY benchmark, rolling drawdown, monthly return distribution, full tear sheet (Sharpe, Sortino, Calmar, Win Rate, Profit Factor)
2. **Macro & Rates** — 10Y Treasury yield, credit spreads, yield curve slope, realized volatility (3M/12M)
3. **Regime Classification** — Rule-based macro regime engine classifying markets into Risk-On / Neutral / Risk-Off using credit + volatility z-scores; per-regime Sharpe and win-rate statistics
4. **Expected Returns** — Expanding-window Ridge Regression model trained live on yfinance macro data; outputs 12-month forward return estimates with ±1σ confidence bands and realized return overlay
5. **Stock Screener** — Parallel multi-ticker screener using ThreadPoolExecutor (~70% faster than sequential); real YTD calculation, RSI, SMA200 guard, CSV export
6. **Technical Analysis** — Candlestick + SMA20/50/200, Bollinger Bands, VWAP, RSI, MACD, OBV, Rate-of-Change for any ticker with custom date range
7. **Risk Simulation** — Monte Carlo engine (up to 10,000 paths), fan chart, VaR/CVaR table
8. **✨ Gemini AI Analyst** — the agentic core: feeds live macro state into Gemini Flash and generates structured, hedge fund-style briefings across 5 analysis modes

There is also a **walk-forward Strategy Backtest** tab (regime filter + 12-1 momentum + Faber 10-month SMA gates, no lookahead, transaction costs included) and an **NVDA Danger Zone** panel with a composite real-time risk index.

## 🧠 The Agent: How Gemini Is Used

The Gemini AI Analyst is not a chatbot bolted onto a dashboard — it is a **context-grounded analyst agent** whose entire worldview is assembled from the live quantitative state of the platform at request time:

1. **Perception** — the agent pulls the current regime score, 10Y yield, credit spread, realized volatility, drawdown, Sharpe ratio, and momentum signal directly from the dashboard's live data pipeline.
2. **Context construction** — these values are serialized into a structured financial context prompt (fully inspectable in the UI via "View Macro Context Sent to Gemini" — transparency by design).
3. **Reasoning** — the context is sent to **Gemini Flash via the unified Google GenAI SDK** with a system instruction defining the agent as a *senior quantitative macro analyst* with strict output structure.
4. **Action** — the agent returns institutional-quality analysis with specific positioning recommendations, rendered as a formatted briefing.

The agent operates in **5 analysis modes**: Full Macro Briefing, Regime Deep-Dive, Risk Assessment, Investment Outlook, and Custom Q&A — making it a conversational, context-aware financial copilot whose answers change as the market data changes.

## 🔑 Key Course Concepts Demonstrated (3+)

**1. Agents** — The Gemini AI Analyst implements the perceive → contextualize → reason → act loop described above. It is grounded in live tool output (the quant engine) rather than free-form generation, uses a role-scoped system instruction, and exposes its full input context to the user for auditability.

**2. Deployability** — The project ships two independent production deployments:
- **Streamlit Community Cloud** — auto-deploys from GitHub on every push: https://hf-macro-dashboard.streamlit.app
- **Google Cloud Run** — containerized (Dockerfile, python:3.11-slim, port 8080) with CI/CD via Cloud Build → Artifact Registry → Cloud Run, plus a one-command `gcloud run deploy --source` PowerShell script: https://macro-pulse-xu76sksloq-uc.a.run.app

**3. Security** — No credentials are ever hardcoded or logged. The Gemini API key is resolved through a fallback chain: Streamlit secrets → environment variable → password-masked user input (session-only, never persisted). Market data comes from keyless public sources (yfinance), so the app holds zero user PII and performs read-only operations — it analyzes markets but can never execute trades.

**4. Vibe coding workflow** — The entire platform (~4,000+ lines across app + src modules) was built through iterative AI-assisted development: describing analytical intent in natural language, generating module code, and hardening it through review and live-data testing — the exact loop this course teaches.

## 🛠️ Technologies Used

| Layer | Technology |
|---|---|
| AI Model | Google Gemini Flash (unified `google-genai` SDK) |
| Cloud | Google Cloud Run (serverless, auto-scaling) + Streamlit Cloud |
| CI/CD | Google Cloud Build + Artifact Registry |
| Frontend | Streamlit 1.32+ |
| Data | yfinance (live market data — no API key required), FRED (optional) |
| ML Engine | scikit-learn Ridge Regression (expanding-window CV) |
| Simulation | NumPy Monte Carlo (10,000 paths) |
| Visualization | Plotly (interactive dark-theme charts) |
| Concurrency | Python ThreadPoolExecutor (parallel screener) |
| Container | Docker (python:3.11-slim, port 8080) |

## 📡 Data Sources

- **yfinance** — S&P 500 (^GSPC), VIX (^VIX), 10Y Treasury (^TNX), Gold (GLD), Oil (USO), individual equities — all fetched in real time, no API key required
- **FRED API (optional)** — real BAA-AAA credit spread and T10Y2Y yield-curve slope when a `FRED_API_KEY` is provided; deterministic proxy fallback otherwise (the UI reports which source is active)
- **Google Gemini Flash** — language model for macro interpretation and investment insight generation

## 🏗️ Architecture

```
                        +-----------------------------+
                        |        User (Browser)       |
                        +--------------+--------------+
                                       |
                        +--------------v--------------+
                        |    Streamlit Frontend       |
                        |  8 tabs / Plotly dark theme |
                        +------+---------------+------+
                               |               |
              +----------------v---+   +-------v----------------+
              |   Quant Engine     |   |   Gemini AI Analyst    |
              | regimes.py         |   |  live macro context -> |
              | exp_return.py      +-->|  structured prompt ->  |
              | risk.py (MC/VaR)   |   |  google-genai SDK ->   |
              | backtest.py        |   |  5-mode briefing       |
              | features.py        |   +------------------------+
              +---------+----------+
                        |
              +---------v----------+
              |   Data Layer       |
              | yfinance (live)    |
              | FRED (optional)    |
              +--------------------+

  Deployment: GitHub push -> Streamlit Cloud (auto)
              GitHub push -> Cloud Build -> Artifact Registry -> Cloud Run
```

## 💡 Findings & Learnings

- **Gemini as a financial analyst works remarkably well** — with a well-structured macro context prompt and the right system instruction, Gemini Flash produces analysis comparable to institutional research notes.
- **Regime classification gates everything** — the Risk-On/Off signal materially changes asset allocation recommendations and monthly return distributions.
- **yfinance `fast_info` vs `info`** — switching to `fast_info` for the screener cut per-ticker latency by ~300ms; combined with ThreadPoolExecutor, screener performance improved ~70%.
- **Ridge regression on macro factors** — even a simple expanding-window Ridge model using yield, credit, vol, and momentum captures meaningful equity return signal (directionally correct ~60% of months).
- **Cloud Run + `--source` flag** — deploying directly from source via Cloud Build, with zero local Docker infrastructure, was a revelation for rapid iteration.

## ⚠️ Disclaimer

Macro Pulse is an educational and research tool. Nothing it outputs is financial advice, and the agent is deliberately read-only — it can analyze markets but never execute trades.

## 🔗 Links

- **Live App (Streamlit Cloud):** https://hf-macro-dashboard.streamlit.app
- **Live App (Google Cloud Run):** https://macro-pulse-xu76sksloq-uc.a.run.app
- **GitHub Repository (capstone):** https://github.com/sechan9999/stockpulse
- **Demo Video (YouTube):** _[ADD YOUR ≤5-MINUTE YOUTUBE LINK HERE BEFORE SUBMITTING]_
