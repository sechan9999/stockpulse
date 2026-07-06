# Macro Pulse â€” AI-Powered Institutional Macro Stock Market Dashboard

> **Kaggle Writeup â€” AI Agents: Intensive Vibe Coding Capstone Project**
> **Track:** Freestyle
> Copy everything below this block into the Kaggle Writeup editor.

---

**Title:** Macro Pulse â€” AI-Powered Institutional Macro Stock Market Dashboard

**Subtitle:** A hedge fund-grade macro intelligence agent that combines quantitative regime modeling, machine learning, and a Gemini-powered analyst copilot â€” free, live, and open source.

---

## Track: Freestyle

Macro Pulse doesn't fit neatly into Agents for Good, Business, or Concierge â€” it's an experimental bridge between institutional quantitative finance and retail accessibility, which is exactly what the Freestyle track is for.

## ðŸ’¡ Inspiration

In a world of "meme stocks" and noise, I noticed a gap between retail technical analysis (simple charts) and institutional macro-risk management. Most retail traders look at a 14-day RSI, while hedge funds look at credit spreads, yield curves, and macro regimes. I wanted to build a bridge â€” a tool that combines high-level economic data with granular technical signals to give a "full-spectrum" view of the US market, with an AI analyst agent sitting on top that interprets all of it the way a senior strategist would.

## ðŸŽ¯ What It Does

Most retail investors lack access to the macro analytical tools used by hedge funds â€” regime classifiers, factor models, Monte Carlo risk engines, and AI analyst copilots. Macro Pulse bridges that gap by integrating **8 analytical modules** into a single, free, live dashboard:

1. **Performance** â€” Cumulative returns vs SPY benchmark, rolling drawdown, monthly return distribution, full tear sheet (Sharpe, Sortino, Calmar, Win Rate, Profit Factor)
2. **Macro & Rates** â€” 10Y Treasury yield, credit spreads, yield curve slope, realized volatility (3M/12M)
3. **Regime Classification** â€” Rule-based macro regime engine classifying markets into Risk-On / Neutral / Risk-Off using credit + volatility z-scores; per-regime Sharpe and win-rate statistics
4. **Expected Returns** â€” Expanding-window Ridge Regression model trained live on yfinance macro data; outputs 12-month forward return estimates with Â±1Ïƒ confidence bands and realized return overlay
5. **Stock Screener** â€” Parallel multi-ticker screener using ThreadPoolExecutor (~70% faster than sequential); real YTD calculation, RSI, SMA200 guard, CSV export
6. **Technical Analysis** â€” Candlestick + SMA20/50/200, Bollinger Bands, VWAP, RSI, MACD, OBV, Rate-of-Change for any ticker with custom date range
7. **Risk Simulation** â€” Monte Carlo engine (up to 10,000 paths), fan chart, VaR/CVaR table
8. **âœ¨ Gemini AI Analyst** â€” the agentic core: feeds live macro state into Gemini Flash and generates structured, hedge fund-style briefings across 5 analysis modes

There is also a **walk-forward Strategy Backtest** tab (regime filter + 12-1 momentum + Faber 10-month SMA gates, no lookahead, transaction costs included) and an **NVDA Danger Zone** panel with a composite real-time risk index.

## ðŸ§  The Agent: How Gemini Is Used

The Gemini AI Analyst is not a chatbot bolted onto a dashboard â€” it is a **context-grounded analyst agent** whose entire worldview is assembled from the live quantitative state of the platform at request time:

1. **Perception** â€” the agent pulls the current regime score, 10Y yield, credit spread, realized volatility, drawdown, Sharpe ratio, and momentum signal directly from the dashboard's live data pipeline.
2. **Context construction** â€” these values are serialized into a structured financial context prompt (fully inspectable in the UI via "View Macro Context Sent to Gemini" â€” transparency by design).
3. **Reasoning** â€” the context is sent to **Gemini Flash via the unified Google GenAI SDK** with a system instruction defining the agent as a *senior quantitative macro analyst* with strict output structure.
4. **Action** â€” the agent returns institutional-quality analysis with specific positioning recommendations, rendered as a formatted briefing.

The agent operates in **5 analysis modes**: Full Macro Briefing, Regime Deep-Dive, Risk Assessment, Investment Outlook, and Custom Q&A â€” making it a conversational, context-aware financial copilot whose answers change as the market data changes.

## ðŸ”‘ Key Course Concepts Demonstrated (3+)

**1. Agents** â€” The Gemini AI Analyst implements the perceive â†’ contextualize â†’ reason â†’ act loop described above. It is grounded in live tool output (the quant engine) rather than free-form generation, uses a role-scoped system instruction, and exposes its full input context to the user for auditability.

**2. Deployability** â€” The project ships two independent production deployments:
- **Streamlit Community Cloud** â€” auto-deploys from GitHub on every push: https://hf-macro-dashboard.streamlit.app
- **Google Cloud Run** â€” containerized (Dockerfile, python:3.11-slim, port 8080) with CI/CD via Cloud Build â†’ Artifact Registry â†’ Cloud Run, plus a one-command `gcloud run deploy --source` PowerShell script: https://macro-pulse-xu76sksloq-uc.a.run.app

**3. Security** â€” No credentials are ever hardcoded or logged. The Gemini API key is resolved through a fallback chain: Streamlit secrets â†’ environment variable â†’ password-masked user input (session-only, never persisted). Market data comes from keyless public sources (yfinance), so the app holds zero user PII and performs read-only operations â€” it analyzes markets but can never execute trades.

**4. Vibe coding workflow** â€” The entire platform (~4,000+ lines across app + src modules) was built through iterative AI-assisted development: describing analytical intent in natural language, generating module code, and hardening it through review and live-data testing â€” the exact loop this course teaches.

## ðŸ› ï¸ Technologies Used

| Layer | Technology |
|---|---|
| AI Model | Google Gemini Flash (unified `google-genai` SDK) |
| Cloud | Google Cloud Run (serverless, auto-scaling) + Streamlit Cloud |
| CI/CD | Google Cloud Build + Artifact Registry |
| Frontend | Streamlit 1.32+ |
| Data | yfinance (live market data â€” no API key required), FRED (optional) |
| ML Engine | scikit-learn Ridge Regression (expanding-window CV) |
| Simulation | NumPy Monte Carlo (10,000 paths) |
| Visualization | Plotly (interactive dark-theme charts) |
| Concurrency | Python ThreadPoolExecutor (parallel screener) |
| Container | Docker (python:3.11-slim, port 8080) |

## ðŸ“¡ Data Sources

- **yfinance** â€” S&P 500 (^GSPC), VIX (^VIX), 10Y Treasury (^TNX), Gold (GLD), Oil (USO), individual equities â€” all fetched in real time, no API key required
- **FRED API (optional)** â€” real BAA-AAA credit spread and T10Y2Y yield-curve slope when a `FRED_API_KEY` is provided; deterministic proxy fallback otherwise (the UI reports which source is active)
- **Google Gemini Flash** â€” language model for macro interpretation and investment insight generation

## ðŸ—ï¸ Architecture

```
                        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                        â”‚        User (Browser)        â”‚
                        â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                       â”‚
                        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                        â”‚    Streamlit Frontend        â”‚
                        â”‚  8 tabs Â· Plotly dark theme  â”‚
                        â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”˜
                               â”‚               â”‚
              â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
              â”‚   Quant Engine     â”‚   â”‚   Gemini AI Analyst    â”‚
              â”‚ regimes.py         â”‚   â”‚  live macro context â†’  â”‚
              â”‚ exp_return.py      â”œâ”€â”€â–¶â”‚  structured prompt â†’   â”‚
              â”‚ risk.py (MC/VaR)   â”‚   â”‚  google-genai SDK â†’    â”‚
              â”‚ backtest.py        â”‚   â”‚  5-mode briefing       â”‚
              â”‚ features.py        â”‚   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
              â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                        â”‚
              â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â–¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
              â”‚   Data Layer       â”‚
              â”‚ yfinance (live)    â”‚
              â”‚ FRED (optional)    â”‚
              â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

  Deployment: GitHub push â†’ Streamlit Cloud (auto)
              GitHub push â†’ Cloud Build â†’ Artifact Registry â†’ Cloud Run
```

## ðŸ’¡ Findings & Learnings

- **Gemini as a financial analyst works remarkably well** â€” with a well-structured macro context prompt and the right system instruction, Gemini Flash produces analysis comparable to institutional research notes.
- **Regime classification gates everything** â€” the Risk-On/Off signal materially changes asset allocation recommendations and monthly return distributions.
- **yfinance `fast_info` vs `info`** â€” switching to `fast_info` for the screener cut per-ticker latency by ~300ms; combined with ThreadPoolExecutor, screener performance improved ~70%.
- **Ridge regression on macro factors** â€” even a simple expanding-window Ridge model using yield, credit, vol, and momentum captures meaningful equity return signal (directionally correct ~60% of months).
- **Cloud Run + `--source` flag** â€” deploying directly from source via Cloud Build, with zero local Docker infrastructure, was a revelation for rapid iteration.

## âš ï¸ Disclaimer

Macro Pulse is an educational and research tool. Nothing it outputs is financial advice, and the agent is deliberately read-only â€” it can analyze markets but never execute trades.

## ðŸ”— Links

- **Live App (Streamlit Cloud):** https://hf-macro-dashboard.streamlit.app
- **Live App (Google Cloud Run):** https://macro-pulse-xu76sksloq-uc.a.run.app
- **GitHub Repository (capstone):** https://github.com/sechan9999/stockpulse
- **Demo Video (YouTube):** _[ADD YOUR â‰¤5-MINUTE YOUTUBE LINK HERE BEFORE SUBMITTING]_
