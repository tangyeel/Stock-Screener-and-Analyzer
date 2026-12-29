# Stock Screener and Analyzer

A Python swing-trade screener for the Nifty 100 universe. It screens stocks daily, ranks setups, calculates trade levels, backtests the rules, and tracks how picks perform after fees.

## The problem

Reading charts for 100 stocks every evening takes time and is easy to do inconsistently. This project applies the same checks every day: market regime, liquidity, trend, setup pattern, sector strength and scoring. It then sends the highest-ranked setups to Telegram and keeps a record of the outcomes.

> This is a personal research tool, not financial advice. Confirm price action before trading.

## Tech Stack

- Python 3.11, SQLite
- pandas, numpy, yfinance, NSE Bhavcopy CSV data
- Streamlit and Plotly dashboard, Gradio status app
- Telegram Bot API
- FastAPI/uvicorn, httpx, rapidfuzz for the bot and analysis helpers
- GitHub Actions daily schedule, Docker and Render config
- Optional LLM keys (Groq / Gemini) for analysis features

## Features

### Version 1: daily screening pipeline

- Ingests daily prices from NSE Bhavcopy with a yfinance fallback, and stores them in local SQLite.
- Computes technical indicators, IBD-style relative strength rating, sector strength, India VIX and market breadth.
- Checks market regime in tiers, then applies liquidity and trend-template filters.
- Detects pullback and breakout setups, cross-checks the sector trend, scores and ranks candidates.
- Calculates entry, stop-loss, target and position size, and sends the picks to Telegram.
- Logs each run and why every symbol passed or failed each stage.
- Backtest engine with metrics, walk-forward windows and reports.
- Jobs that track outcomes and send a weekly health summary.

### Version 2: workbook-based trading tracker

- `stock screener v2/` contains a Streamlit dashboard, an engine that reads and writes an Excel trade tracker (`tracker.xlsx`), a Telegram bot, and saved watchlist/query notes.
- Tracks positions and realized P&L with brokerage deducted, and reports live net P&L after buy fees.
- Includes news feed and market status in the dashboard.

## How It Works

`stock screener v1/main.py` runs the pipeline end to end: init database, ingest prices, compute indicators, check regime, filter, detect patterns, score, size trades, send Telegram, and log the run. Each stage lives in its own module under `screener/` and `indicators/`. The backtest package reads the stored price history.

`stock screener v2/` works from an Excel workbook instead of SQLite. `v2_engine.py` reads capital, risk percent and brokerage settings, updates trades, and writes the log. `dashboard.py` renders the Streamlit UI.

The root `app.py` is a small Gradio wrapper for cloud status display.

## Getting Started

### Version 1

```bash
cd "stock screener v1"
pip install -r requirements.txt
cp .env.example .env
python scripts/seed_constituents.py
python main.py --dry-run --force
```

Edit `.env` and set the Telegram bot token, chat ID, capital and database path. A normal run:

```bash
python main.py
```

The GitHub workflow `.github/workflows/daily-screener.yml` runs the screener at 08:00 IST on weekdays. The Telegram token and chat ID must be set as repository secrets.

### Version 2 dashboard

```bash
pip install -r requirements.txt
streamlit run "stock screener v2/dashboard.py"
```

## Project Structure

```text
stock screener v1/       Full screening pipeline
  main.py                Pipeline entry point
  config.py              Configuration and constants
  db/                    SQLite connection and schema
  data/                  Bhavcopy and yfinance ingestion
  indicators/            Indicators, RS rating, breadth
  screener/              Regime, filters, patterns, scoring, trade params
  backtest/              Engine, metrics, walk-forward, reports
  notifications/         Telegram formatting and sending
  jobs/                  Outcome tracker and weekly health check
  dashboard/             Streamlit pages
  telegram_bot/          Bot commands and analysis helpers
  scripts/               Constituent seeding and backfill
stock screener v2/       Workbook-based engine, dashboard, Telegram bot
app.py                   Gradio status app
.github/workflows/       Daily scheduled run
Dockerfile, render.yaml  Deployment config
```

## Environment Variables

Version 1: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `CAPITAL`, `DB_PATH`, `LOG_LEVEL`

Version 2 / bot helpers also read: `GEMINI_API_KEY`, `GROQ_API_KEY`, `BOT_PORT`, `TELEGRAM_WEBHOOK_SECRET`

## Highlights

- Built a multi-stage screening pipeline with a full audit log of each filter result.
- Added a walk-forward backtest so the screening rules can be checked on past data before use.
- Kept the v2 trade tracker honest about costs by deducting brokerage from realized and unrealized P&L.

## Status

Active personal project. Both versions are in the repo; version 1 is the main pipeline and version 2 is the workbook dashboard.
