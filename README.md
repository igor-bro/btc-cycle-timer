# BTC Cycle Timer

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

Educational Python package (**v0.1.1**) for exploring Bitcoin’s approximate 4-year market cycle: countdown timers, cycle progress and ROI figures from a shared config, Plotly charts, and optional Telegram summaries.

This is an educational visualization tool, not financial advice and not a price-prediction system.

## What it does

- **Halving and cycle countdowns** — days until the next halving, a configured cycle peak, and a configured cycle bottom (`btc_cycle_timer/config.py`)
- **Cycle progress and ROI** — progress from the last cycle bottom toward the configured peak, plus ROI figures derived from config prices and the live (or CSV-fallback) BTC price
- **Streamlit web app** — timers, progress bar, Plotly cycle-phase chart, optional historical pattern projection, multilingual UI (`ua` / `en` / `fr`)
- **Rich CLI** — table of timers, progress bar, and stats; optional prompt to send a Telegram summary
- **Live price** — current BTC close from the Binance klines API, with fallback to bundled yearly CSVs under `btc_cycle_timer/data/`
- **Plotly charts** — cycle phases (Accumulation, Parabolic, Distribution, Capitulation) overlaid on price history; optional projection of a previous-cycle price pattern onto the current cycle
- **Optional Telegram** — send a localized summary when `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID` are set
- **Tests** — `pytest` suite under `tests/`

### Configurable dates

Cycle peak, bottom, and related forecast values live in `btc_cycle_timer/config.py` (for example `CYCLE_PEAK`, `CYCLE_BOTTOM`, `NEXT_HALVING`, `FORECAST_PEAK_DATE`). Defaults currently include a peak around October 2025 and a bottom around October 2026. Update those constants to match the cycle window you want to study; the app and CLI read them at runtime. Past dates yield a countdown of zero days remaining in the UI (the underlying day delta can still be negative).

## Stack

| Dependency | Role |
| --- | --- |
| Python 3.10+ | Runtime |
| Streamlit | Web UI (`btc_cycle_timer/app.py`) |
| Plotly | Interactive charts |
| Pandas | CSV / price series handling |
| Rich | CLI formatting |
| Requests | Binance and Telegram HTTP calls |
| python-dotenv | Load `.env` for Telegram and app settings |
| python-dateutil | Date utilities |
| pytest | Tests |

## Requirements

See `requirements.txt` / `pyproject.toml`. There is no machine-learning stack, and no CoinGecko, Alpha Vantage, Yahoo Finance, WebSocket, Chart.js, or NumPy usage in this codebase.

## Local setup

```bash
git clone https://github.com/igor-bro/btc-cycle-timer.git
cd btc-cycle-timer
pip install -r requirements.txt
```

**CLI:**

```bash
python btc_cycle_timer/main.py --lang=en
```

Or, after installing the package:

```bash
pip install -e .
btc-cycle --lang=en
```

**Streamlit app:**

```bash
streamlit run btc_cycle_timer/app.py
```

Language codes: `ua`, `en`, `fr`.

## Environment variables

Copy `.env.example` to `.env` if you want Telegram or local defaults:

```env
TELEGRAM_TOKEN=
TELEGRAM_CHAT_ID=
APP_LANGUAGE=en
DEBUG=false
```

Telegram sending is optional; leave the tokens empty if unused.

## Tests

```bash
pytest
# or
python run_tests.py
```

## Documentation

- [API.md](API.md) — package function reference
- [tests/report.md](tests/report.md) — pytest markdown report (generated when using the configured report flags)

## License

MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 Igor Kushneruk.

## Author

Igor Kushneruk · [btc-cycle-timer on GitHub](https://github.com/igor-bro/btc-cycle-timer)
