# Polymarket Trading Bot API

Programmable trading infrastructure for Polymarket. Automate, Hedge, and Scale your predictions.

## Features

- **Unified API**: Access all Polymarket order books through a single, clean JSON API.
- **Real-time Webhooks**: Get notified of price moves, order fills, and market resolutions instantly.
- **Automated Liquidity**: Deploy market-making strategies with ease.

## Installation

```bash
npm install polymarket-bot-api
```

## Quick Start

```javascript
const Polymarket = require('polymarket-bot-api');

const client = new Polymarket('YOUR_API_KEY');

// Place a trade
client.placeOrder({
  market: 'will-bitcoin-hit-100k-in-2025',
  side: 'buy',
  amount: 100,
  outcome: 'Yes'
}).then(console.log);
```

## Documentation

Visit [docs.polymarket-api.com](https://docs.polymarket-api.com) for full documentation.
