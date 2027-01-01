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
  - [Related lists](#related-lists)
- [Contributing](#contributing)

## Libraries

- [ccxt](https://github.com/ccxt/ccxt) - #javascript, #python, #php
- [zipline](https://github.com/quantopian/zipline) - #python
- [LumiBot](https://github.com/Lumiwealth/lumibot) - #python, backtesting and live trading with the same strategy code; crypto exchanges through ccxt, plus stock, options and futures brokers.
- [Siebly](https://siebly.io) - #typescript, #javascript SDKs for crypto exchange REST and WebSocket APIs (Hyperliquid, Binance, Bybit, OKX, Bitget, KuCoin, Gate.io, Coinbase, Kraken, and HTX).

## Trading bot
- [freqtrade](https://github.com/freqtrade/freqtrade) - #python, #telegram
- [Hummingbot](https://github.com/hummingbot/hummingbot) - Open-source framework for building automated market-making and trading bots. #python
- [Darkbot](https://darkbot.io/) - Cloud crypto trading bots with grid, DCA, a visual strategy designer, backtesting, and paper trading.
- [ZenBot](https://github.com/DeviaVir/zenbot) - A command-line cryptocurrency trading bot using Node.js and MongoDB.
- [Titan](https://github.com/exdx/Titan) - Based on python, flask, postgres.
- [Python-crypto-Bot](https://github.com/L0GYKAL/Python-crypto-Bot)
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
- [Auto-Trade-Crypto-Bot](https://github.com/dev4Fun/Auto-Trade-Crypto-Bot) - Crypto trading #bot in #python with #telegram.
- [CryptoTrading-Desktop](https://github.com/KandyYe/CryptoTrading-Desktop) - Open-source (GPLv3) desktop app in #python: candlestick charts, order placement on OKX, Binance, Bybit and Bitget, grid and DCA bots, and a trade journal. No backend, API keys stay on your machine.

## Analytics platforms

- [Chartyon](https://chartyon.com/?src=gh_suenot) - Browser crypto charting workspace with multi-chart layouts, indicators, drawing tools and price alerts.
- [DepthPrime](https://depthprime.trade/) - Browser crypto order book liquidity heatmap with liquidation clusters, funding, open interest and Deribit options gamma.
- [INDICIA DESK](https://indiciadesk.com/en/) - BTC and ETH liquidation map built from real positions of the top 200 Hyperliquid wallets, plus a fear and greed index computed from options data.
- [Moon Catcher Wire](https://www.mooncatcherwire.com) - Free crypto news board that scores stories by sentiment and likely market impact, with a daily digest and a read-only MCP server that needs no API key.
- [Movo Market](https://movo.market/terminal/btc-usd) - Free browser-based Hyperliquid L2 whale wall tracker, Binance taker CVD, cross-venue perp basis, live funding rate leaderboard, and open-source [CLI](https://github.com/movomarket/hyperliquid-l2-whale-monitor) (no login).
- [Sharpe](https://www.sharpe.ai) - Crypto market intelligence for derivatives positioning, arbitrage opportunities, narratives, and news.
- [SnowSignals TrendVane](https://snowsignals.io) - Multi-timeframe market-phase (regime) API: 12 phase states per timeframe, both closed-bar and intra-bar, plus a BTC-derived resolution model (transition probabilities, trend-continuation, MFE/MAE, with sample counts). Phase labels, not trade signals. Free metadata and resolution tools; only live phase reads are metered.

## API

- [cryptocompare](https://min-api.cryptocompare.com/documentation)
- [ccxt-rest](https://github.com/ccxt-rest/ccxt-rest) - Unified REST API on #javascript
- [ccxt-microservice](https://github.com/xeno14/ccxt-microservice) - Unified REST API on #python
- [ccxt-server](https://github.com/mpakus/ccxt-server) - #javascript
- [Hydromancer](https://hydromancer.xyz/orderbook-streaming) - Hyperliquid market data API: L2 and L4 order book WebSocket streams, trades, liquidations and historical archives in Parquet.
- [ChartScout](https://chartscout.io) - Free crypto chart pattern scanner with automated detection for 20+ patterns, real-time alerts, and multi-exchange support.
- [Crypto Pump Scanner](https://github.com/stefanoviana/crypto-pump-scanner) - Real-time pump detection, 500+ pairs.
- [DexPaprika API](https://docs.dexpaprika.com/introduction) - REST API for DEX pools, token prices and OHLCV candles on 30+ chains, with price streams over SSE.
- [Sardaukar Data](https://sardaukar.ai) - Historical tick, trade, and L2 order book Parquet archives for Hyperliquid (HIP-4, HIP-3, perps, spot), Polymarket, Kalshi, and PopDEX, with an open-source MIT Python replayer ([preddata-sdk](https://github.com/sardaukardsb/preddata-sdk)). Keyless 1st-of-month samples; full history requires a paid key. #hyperliquid, #parquet, #python

## AI

- [Mira](https://mirafinance.xyz) - Copies selected Hyperliquid traders as a portfolio of strategies run from your own account. #hyperliquid
- [Taurus](https://github.com/OptimalPandemic/taurus) - A cryptocurrency trading platform using deep reinforcement learning.

## Utils

- [binance-liquidation-alert](https://github.com/axeautomate1-ui/binance-liquidation-alert) - #python script that watches the Binance futures mark price and sends a Telegram alert at 10%, 5% and 2% from your liquidation price. Read-only, works without an API key.
- [bitcoin-chart-cli](https://github.com/madnight/bitcoin-chart-cli) by [madnight](https://github.com/madnight) – a command-line console util that draws Bitcoin, Ether, Litecoin and many altcoin charts right in the terminal!
- [node-red-contrib-ccxt](https://github.com/masalinas/node-red-contrib-ccxt) - Node-red integration.
- [PerpLog Hyperliquid Calculator](https://perplog.app/tools/hyperliquid-pnl-calculator) - Free calculator for Hyperliquid perpetual trading fees, net PnL and break-even prices.
- [RektCalc](https://rektcalc.com) - Free browser calculators for liquidation price, position size, PnL, DCA and funding rates. No sign-up.

## Related lists

- [Awesome Trading Bots](https://github.com/suenot/awesome-trading-bots) - Trading bots for crypto, stocks, options and prediction markets.
- [Awesome Copy Trading](https://github.com/suenot/awesome-copy-trading) - Copy trading platforms, trade copiers and trader analytics.
- [Awesome Trading Terminal](https://github.com/suenot/awesome-trading-terminal) - Trading terminals for crypto, stocks and futures.

## Contributing

Please see [CONTRIBUTING](https://github.com/suenot/awesome-crypto-trading/blob/master/CONTRIBUTING.md) for details.
