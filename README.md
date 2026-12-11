# AI Trader Skill Website — v0.1

A mobile-responsive, static web prototype based on the AI Trader Skill Android project and its described feature set.

## Run
- Open `index.html` in a modern browser, or
- Upload the folder to GitHub and enable GitHub Pages (Settings → Pages → Deploy from branch → `main` → `/ (root)`).

## Included in this first build
- Guest workspace (no Google sign-in)
- Binance public spot ticker and historical candle fetch
- BTC/USDT overview and market watchlist
- 11 agent workspace panels (rule-based demo placeholders)
- Local paper portfolio, simulated market orders, positions and history
- Basic EMA/RSI signal panel
- Simplified EMA/RSI, Bollinger and Donchian historical backtests
- Historical candle replay / Time Machine view
- Risk settings and paper-trading kill switch
- Browser localStorage for paper data and risk settings

## Important limitations
- This is a first usable frontend prototype, not a production trading platform.
- The 11 agents are currently transparent UI/rule-based placeholders; they are not 11 autonomous AI services.
- Gemini integration, news sentiment feed, full indicator suite (MACD/ATR/Bollinger/ADX/OBV), server-side user accounts, cloud synchronization, robust database/audit infrastructure, and automated tests are not yet implemented.
- Paper trading only. No Binance order placement or real-money execution exists.
- Public Binance API access may be blocked or rate-limited in some networks/regions.
- Backtests are simplified and omit fees, slippage, funding, latency and realistic order fills. Do not use their results as a basis for real trades.

## Security
Never place Binance secret keys or Gemini API keys in this static website or public GitHub repository. A secure backend is required before adding private credentials or AI API access.
