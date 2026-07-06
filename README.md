# âš¡ Macro Pulse â€” AI-Powered Institutional Macro Stock Market Dashboard

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://hf-macro-dashboard.streamlit.app/)

**Capstone submission â€” [AI Agents: Intensive Vibe Coding Capstone Project](https://www.kaggle.com/competitions/vibecoding-agents-capstone-project) (Freestyle Track)**

Macro Pulse is a real-time, hedge fund-grade macro intelligence platform that combines quantitative financial modeling with a **Gemini-powered AI analyst agent** to deliver institutional-quality investment analysis to anyone with a browser.

- ðŸŒ **Live App (Streamlit Cloud):** https://hf-macro-dashboard.streamlit.app
- â˜ï¸ **Live App (Google Cloud Run):** https://macro-pulse-xu76sksloq-uc.a.run.app
- ðŸ“ **Capstone Writeup:** [CAPSTONE_WRITEUP.md](CAPSTONE_WRITEUP.md)

---

## ðŸŽ¯ What It Does

Most retail investors lack access to the macro analytical tools used by hedge funds â€” regime classifiers, factor models, Monte Carlo risk engines, and AI analyst copilots. Macro Pulse integrates **8 analytical modules** into a single free, live dashboard:

| Module | What it gives you |
|---|---|
| ðŸ“ˆ Performance | Cumulative returns vs SPY, rolling drawdown, monthly distribution, full tear sheet (Sharpe, Sortino, Calmar, Win Rate, Profit Factor) |
| ðŸ¦ Macro & Rates | 10Y Treasury yield, credit spreads, yield-curve slope, realized vol (3M/12M) |
| ðŸš¦ Regime Classification | Rule-based Risk-On / Neutral / Risk-Off engine from credit + volatility z-scores, with per-regime Sharpe & win-rate stats |
| ðŸ”® Expected Returns | Expanding-window Ridge Regression trained live on macro data; 12-month forward estimates with Â±1Ïƒ bands |
| ðŸ“Š Stock Screener | Parallel multi-ticker screener (ThreadPoolExecutor, ~70% faster); YTD, RSI, SMA200 guard, CSV export |
| ðŸ“‰ Technical Analysis | Candlestick + SMA20/50/200, Bollinger Bands, VWAP, RSI, MACD, OBV, ROC for any ticker |
| ðŸŽ² Risk Simulation | Monte Carlo engine (up to 10,000 paths), fan chart, VaR/CVaR table |
| âœ¨ Gemini AI Analyst | Context-grounded agent generating hedge fund-style briefings in 5 modes |

Plus: a **walk-forward Strategy Backtest** tab (regime / momentum / SMA gates, no lookahead, transaction costs) and an **NVDA Danger Zone** panel with a composite real-time risk index.

## ðŸ§  The AI Agent

The **Gemini AI Analyst** tab is the agentic core. On every request it:

1. **Perceives** â€” pulls live regime score, yields, credit spread, volatility, drawdown, Sharpe, and momentum from the quant engine
2. **Contextualizes** â€” serializes them into a structured financial prompt (inspectable in the UI: *"View Macro Context Sent to Gemini"*)
3. **Reasons** â€” calls Gemini Flash via the unified `google-genai` SDK with a *senior quantitative macro analyst* system instruction
4. **Acts** â€” returns a structured briefing with positioning recommendations

Five analysis modes: **Full Macro Briefing Â· Regime Deep-Dive Â· Risk Assessment Â· Investment Outlook Â· Custom Q&A**.

## ðŸ“‹ Quick Start

### Run locally

```bash
git clone https://github.com/sechan9999/stockpulse.git
cd stockpulse
pip install -r requirements.txt
streamlit run app.py
```

The app opens at `http://localhost:8501`. All market data loads live from Yahoo Finance â€” **no API key required** for the quant modules.

### Activate the Gemini AI Analyst

Get a free key at https://aistudio.google.com/app/apikey, then either:

- paste it into the password-masked field in the **âœ¨ Gemini AI Analyst** tab (session-only, never stored), or
- set it as an environment variable / Streamlit secret:

```toml
# .streamlit/secrets.toml
GEMINI_API_KEY = "your_key_here"
```

### Optional: real FRED macro data

```toml
# .streamlit/secrets.toml
FRED_API_KEY = "your_key_here"
```

With a key, the app pulls the real **BAA-AAA credit spread** and **T10Y2Y curve slope** from FRED; without one it falls back to a deterministic proxy and reports which source is active.

### Run with Docker

```bash
docker build -t macro-pulse .
docker run -p 8080:8080 -e GEMINI_API_KEY=your_key macro-pulse
```

## ðŸ—ï¸ Architecture

```
User â”€â”€â–¶ Streamlit Frontend (8 tabs, Plotly dark theme)
              â”‚                        â”‚
              â–¼                        â–¼
        Quant Engine            Gemini AI Analyst
        src/regimes.py          live macro context
        src/exp_return.py  â”€â”€â–¶  â†’ structured prompt
        src/risk.py             â†’ google-genai SDK
        src/backtest.py         â†’ 5-mode briefing
        src/features.py
              â”‚
              â–¼
        Data Layer: yfinance (live, keyless) + FRED (optional)

Deploy: GitHub push â”€â”€â–¶ Streamlit Cloud (auto)
        GitHub push â”€â”€â–¶ Cloud Build â”€â”€â–¶ Artifact Registry â”€â”€â–¶ Cloud Run
```

## ðŸ›  Tech Stack

- **Frontend:** [Streamlit](https://streamlit.io/) Â· **Charts:** [Plotly](https://plotly.com/python/)
- **AI:** Google Gemini Flash via the unified [google-genai](https://pypi.org/project/google-genai/) SDK
- **ML:** [scikit-learn](https://scikit-learn.org/) Ridge Regression (expanding-window CV)
- **Simulation:** NumPy Monte Carlo Â· **Data:** [yfinance](https://pypi.org/project/yfinance/), FRED (optional)
- **Cloud:** Google Cloud Run + Streamlit Community Cloud Â· **Container:** Docker (python:3.11-slim)

## ðŸ” Security Notes

- No credentials are hardcoded or logged; key resolution order is Streamlit secrets â†’ env var â†’ masked session-only input
- Market data sources are keyless and public; the app stores no user PII
- The agent is **read-only by design** â€” it analyzes markets, it cannot trade

## ðŸ“Š Strategy Backtest (walk-forward, no lookahead)

SPY/cash (optionally SPY/-SPY) strategy gated by three independently-toggleable signals: **regime filter**, **12-1 momentum**, and **Faber 10-month SMA**. Position is decided at month *T* and applied to the *T+1* return via `.shift(1)`. Linear transaction costs (default 5 bps per unit turnover) are configurable. Output: equity curves vs buy-and-hold, drawdowns, position-through-time, side-by-side tear sheet, and a live signal snapshot.

## âš ï¸ Disclaimer

Macro Pulse is an educational and research tool. Nothing it outputs is financial advice.

---
*Â© 2026 HF Research & Antigravity AI*
