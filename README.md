# ETH Arbitrage Monitor

> Live Ethereum price monitor across 17 exchanges that highlights cross-exchange arbitrage spreads. Node.js · Express · AngularJS.

<p>
<img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
<img src="https://img.shields.io/badge/AngularJS-E23237?style=flat-square&logo=angularjs&logoColor=white" alt="AngularJS" />
</p>

Compares live ETH bid/ask prices across exchanges and surfaces the best buy-low / sell-high pair at any moment. It was the ETH counterpart of the BTC [price-index-dashboard](https://github.com/warbuxx87/price-index-dashboard).

## How it works

- `exchanges/` holds 17 exchange adapters (Binance, Bitfinex, BitMEX, Bittrex, GDAX, Gemini, HitBTC, Kraken, Poloniex and others).
- `eth_index.js` polls each venue and computes spreads between every pair of exchanges.
- An AngularJS front end in `public/` refreshes the market table and the best-spread pair continuously.

## Stack

Node.js, Express, AngularJS

## Running locally

```bash
npm install
node eth_index.js
```

## Credits

Built by me, 2017–2018.

---
<sub>Part of <a href="https://github.com/warbuxx87">Ryan Breen's</a> work · <a href="https://www.linkedin.com/in/breen-ryan/">LinkedIn</a></sub>
