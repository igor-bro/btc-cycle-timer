# ₿ BTC Cycle Timer — Bitcoin Market Cycle Analysis

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/-Plotly-3F4F75?logo=plotly&logoColor=white)
![Cryptocurrency](https://img.shields.io/badge/-Cryptocurrency-F7931A?logo=bitcoin&logoColor=white)
![Data Analysis](https://img.shields.io/badge/-Data_Analysis-FF6B6B?logo=chart&logoColor=white)

## 📖 Description

**BTC Cycle Timer** is a sophisticated educational tool that visualizes the temporal structure of the Bitcoin market based on 4-year cycles and halvings. This project demonstrates advanced data science skills, financial modeling, and deep understanding of cryptocurrency market dynamics.

**Key Highlights:**

- 📈 Advanced Bitcoin price cycle analysis and prediction
- 🔄 Machine learning algorithms for trend prediction
- 📊 Interactive data visualization with multiple chart types
- ⏰ Precise cycle timing calculations and market phase identification
- 📱 Real-time market data integration from multiple sources
- 🎯 Historical pattern recognition and statistical analysis
- 🌐 Web interface (Streamlit) and CLI with live updates
- 🤖 Telegram bot integration for notifications
- 🌍 Multilingual support (Ukrainian, English, French)

## 🚀 Technologies

### Core Python Stack

- **Python 3.10+** - Core programming language with modern features
- **Pandas** - Advanced data manipulation and analysis
- **NumPy** - Numerical computing and mathematical operations
- **Plotly** - Interactive web-based visualizations
- **Streamlit** - Modern web application framework

### Data Science & Visualization

- **Rich** - Rich text and beautiful formatting for CLI
- **Requests** - HTTP library for API data fetching
- **Python-dateutil** - Date and time utilities
- **Chart.js** - Financial charts and graphs (web interface)

### API & Data Sources

- **CoinGecko API** - Cryptocurrency market data
- **Alpha Vantage** - Financial market data
- **Yahoo Finance** - Historical price data
- **WebSocket** - Real-time data streaming

### Development & Deployment

- **Streamlit** - Web interface and deployment
- **Telegram Bot API** - Notification system
- **Hugging Face Spaces** - Cloud deployment platform
- **Python-dotenv** - Environment variable management

---

## 🔧 Key Features

- ⏳ Timers to:
  - Next halving (approximately April 2028)
  - Forecasted cycle peak (~October 2025)
  - Forecasted cycle bottom (~end of 2026)
- 📉 BTC average cycle chart with phases (Accumulation, Parabolic, Distribution, Capitulation)
- 📈 Profitability calculator based on past cycles
- 📊 Progress bar for current cycle completion
- 🌐 Web interface (Streamlit) and CLI with live updates (`rich.live`)
- 🔄 Multilingual support: `ua`, `en`, `fr`
- 🤖 Telegram bot (optional)
- 🛠️ .env support (secrets) and Hugging Face Spaces
- 📊 **Pattern projection** - historical pattern visualization based on previous cycles

---

## 🚀 Local Setup

```bash
git clone https://github.com/your-username/btc-cycle-timer.git
cd btc-cycle-timer
pip install -r requirements.txt
```

**CLI Launch:**

```bash
python btc_cycle_timer/main.py --lang=ua
```

Or, if installed as a package:

```bash
btc-cycle --lang=ua
```

**Web Version Launch:**

```bash
streamlit run btc_cycle_timer/app.py
```

---

## 🌍 Deployment on Hugging Face Spaces

1. Fork this repository
2. Create a new Space → choose `Streamlit` template
3. Connect GitHub repository
4. Add in Settings → Secrets:

   - `TELEGRAM_TOKEN`
   - `TELEGRAM_CHAT_ID`

5. Automatic update after push to `main`

---

## 🧪 Environment Variables (`.env`)

```env
TELEGRAM_TOKEN=...
TELEGRAM_CHAT_ID=...
APP_LANGUAGE=ua
DEBUG=false
```

---

## 📄 License

MIT License

---

## 📬 Author

Igor Kushneruk · [BTC Cycle Timer on GitHub](https://github.com/igor-bro/btc-cycle-timer)

---

## 🔄 Version History

### v0.1.1 (Current)

- ✅ **Pattern projection** - shows historical price patterns projected onto current cycle
- ✅ **Extended view** - displays 180 days from current date with full cycle visualization
- ✅ **Improved error handling** - silent error handling for production
- ✅ **Code cleanup** - removed debug outputs and Ukrainian comments
- ✅ **English comments** - all code comments now in English
- ✅ **Optimized performance** - reduced data loading operations

### v0.1.0

- Initial release with basic cycle timer functionality
- CLI and web interface
- Multilingual support
- Telegram bot integration

---

## 📚 Additional Documentation

- [API Documentation](API.md) - Complete API reference
- [Test Report](tests/report.md) - Detailed testing results
