# Awesome crypto trading

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

Suggestions and contributions are always welcome! Make sure to read the [contribution guidelines](https://github.com/suenot/awesome-crypto-trading/blob/master/CONTRIBUTING.md) for more information before submitting a pull request.

Thanks to all the [contributors](https://github.com/suenot/awesome-crypto-trading/graphs/contributors), this wouldn't be possible without you!

- [Awesome crypto trading](#awesome-crypto-trading)
  - [Libraries](#libraries)
  - [Trading bot](#trading-bot)
  - [Signals](#signals)
  - [Trading toolkits](#trading-toolkits)
  - [Trading terminals](#trading-terminals)
  - [Analytics platforms](#analytics-platforms)
  - [API](#api)
  - [AI](#ai)
  - [Utils](#utils)
- [Contributing](#contributing)

## Libraries

- [quantopian](https://www.quantopian.com/home) - #python
- [ccxt](https://github.com/ccxt/ccxt) - #javascript, #python, #php
- [zipline](https://github.com/quantopian/zipline) - #python
- [LumiBot](https://github.com/Lumiwealth/lumibot) - #python, backtesting and live trading with the same strategy code; crypto exchanges through ccxt, plus stock, options and futures brokers.
- [Siebly](https://siebly.io) - #typescript, #javascript SDKs for crypto exchange REST and WebSocket APIs (Hyperliquid, Binance, Bybit, OKX, Bitget, KuCoin, Gate.io, Coinbase, Kraken, and HTX).

## Trading bot
- [zenbot](https://github.com/DeviaVir/zenbot)
- [freqtrade](https://github.com/freqtrade/freqtrade) - #python, #telegram
- [CryptoMon Bot](https://github.com/jchristov/cryptomon-bot) - Helps tracking of your cryptocurrency investments and making smart, informed buy/sell decisions.
- [Darkbot](https://darkbot.io/) - Cloud crypto trading bots with grid, DCA, a visual strategy designer, backtesting, and paper trading.
- [ZenBot](https://github.com/carlos8f/zenbot) - A command-line cryptocurrency trading bot using Node.js and MongoDB.
- [Titan](https://github.com/Denton24646/Titan) - Based on python, flask, postgres.
- [Python-crypto-Bot](https://github.com/Seigneur774/Python-crypto-Bot)
- [TrendRider](https://trendrider.net) - Multi-timeframe algo trading bot for Bybit with 67.9% win rate, dynamic position sizing, 15+ altcoins. #python, #freqtrade, #bybit
- [DeepAlpha](https://github.com/stefanoviana/deepalpha) - AI crypto trading bot + TradingView webhook executor. 70.9% accuracy, 6 exchanges, pump scanner, open source MIT.
- [TV-Hub](https://www.tv-hub.org/) - Hosted service that turns TradingView alerts and Telegram signals into orders on Binance, Bybit, OKX and other exchanges, with DCA and grid bots. Free on demo and testnet accounts. #tradingview, #webhook
- [Nyria](https://nyria.io) - Hosted service that turns TradingView, Discord, Telegram, MCP or webhook alerts into orders on your own Binance, Coinbase, Kraken, Hyperliquid or other exchange account. Free paper account to test first. #tradingview, #webhook
- [Anello](https://anello.app) - Hosted app for Hyperliquid with grid, DCA and DCA+Grid spot bots, backtests, and a terminal for spot and perps. Funds stay in your own Hyperliquid account. No subscription; fees are 0.02% on spot sells and 0.01% on perps. #hyperliquid, #grid, #dca


## Signals

- [Peregrine](https://github.com/wardbradt/peregrine) - Arbitrage on python.
- [ccxt-arbitrage](https://github.com/ArthurAnanda/ccxt-arbitrage-v1)

## Trading toolkits

- [The Coinbase Pro trading toolkit (CPTT)](https://github.com/coinbase/coinbase-pro-trading-toolkit) – a trading toolkit developed by the coinbase team that integrates with ccxt, bitfinex, bitmex, bittrex, coinbasePro, gemini, poloniex.
- [bt-ccxt-store](https://github.com/Dave-Vallance/bt-ccxt-store) – Store with backtesting. #python
- [ZTOM](https://github.com/ztomsy/ztom) - #python, #backtesting, #rest, orders manager, loggin, reporting, throttling control.
- [backtrader](https://github.com/sandroboehme/backtrader) - #backtesting

## Trading terminals

- [Profitmaker](https://github.com/suenot/profitmaker) - Customized, extendable trading platform based on js, vue, react, express (rest api), mongo. Can: plot OHLCV, buy/sell, show balances, history balances, orders, trades, my orders, my trades.
- [ccxt-trading-cp](https://github.com/michnovka/ccxt-trading-cp) - Trading terminal in console: plot OHLCV, find arbitrage signals, buy/sell, show balances.
- [Auto-Trade-Crypto-Bot](https://github.com/dev4Fun/Auto-Trade-Crypto-Bot) - Crypto trading #bot in #python with #telegram.
- [CryptoTrading-Desktop](https://github.com/KandyYe/CryptoTrading-Desktop) - Open-source (GPLv3) desktop app in #python: candlestick charts, order placement on OKX, Binance, Bybit and Bitget, grid and DCA bots, and a trade journal. No backend, API keys stay on your machine.

## Analytics platforms

- [Chartyon](https://chartyon.com/?src=gh_suenot) - Browser crypto charting workspace with multi-chart layouts, indicators, drawing tools and price alerts.
- [INDICIA DESK](https://indiciadesk.com/en/) - BTC and ETH liquidation map built from real positions of the top 200 Hyperliquid wallets, plus a fear and greed index computed from options data.
- [Moon Catcher Wire](https://www.mooncatcherwire.com) - Free crypto news board that scores stories by sentiment and likely market impact, with a daily digest and a read-only MCP server that needs no API key.
- [Sharpe](https://www.sharpe.ai) - Crypto market intelligence for derivatives positioning, arbitrage opportunities, narratives, and news.
- [SnowSignals TrendVane](https://snowsignals.io) - Multi-timeframe market-phase (regime) API: 12 phase states per timeframe, both closed-bar and intra-bar, plus a BTC-derived resolution model (transition probabilities, trend-continuation, MFE/MAE, with sample counts). Phase labels, not trade signals. Free metadata and resolution tools; only live phase reads are metered.

## API

- [cryptocompare](https://min-api.cryptocompare.com/documentation)
- [ccxt-rest](https://github.com/franz-see/ccxt-rest) - Unified REST API on #javascript
- [ccxt-microservice](https://github.com/xeno14/ccxt-microservice) - Unified REST API on #python
- [ccxt-server](https://github.com/mpakus/ccxt-server) - #javascript
- [Hydromancer](https://hydromancer.xyz/orderbook-streaming) - Hyperliquid market data API: L2 and L4 order book WebSocket streams, trades, liquidations and historical archives in Parquet.
- [ChartScout](https://chartscout.io) - Free crypto chart pattern scanner with automated detection for 20+ patterns, real-time alerts, and multi-exchange support.
- [Crypto Pump Scanner](https://github.com/stefanoviana/crypto-pump-scanner) - Real-time pump detection, 500+ pairs.

## AI

- [Taurus](https://github.com/OptimalPandemic/taurus) - A cryptocurrency trading platform using deep reinforcement learning.

## Utils

- [binance-liquidation-alert](https://github.com/axeautomate1-ui/binance-liquidation-alert) - #python script that watches the Binance futures mark price and sends a Telegram alert at 10%, 5% and 2% from your liquidation price. Read-only, works without an API key.
- [bitcoin-chart-cli](https://github.com/madnight/bitcoin-chart-cli) by [madnight](https://github.com/madnight) – a command-line console util that draws Bitcoin, Ether, Litecoin and many altcoin charts right in the terminal!
- [Cryptocurrency Dashboard](https://dashboard.nbshare.io/apps/reddit/top-crypto-subreddits/) - A live dashboard of top cryptocurrencies discussed on Reddit.
- [node-red-contrib-ccxt](https://github.com/masalinas/node-red-contrib-ccxt) - Node-red integration.
- [RektCalc](https://rektcalc.com) - Free browser calculators for liquidation price, position size, PnL, DCA and funding rates. No sign-up.

## Contributing

Please see [CONTRIBUTING](https://github.com/suenot/awesome-crypto-trading/blob/master/CONTRIBUTING.md) for details.
