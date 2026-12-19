# Bitcoin Holding Difficulty Index™ (live) — MCP server, JSON API, RSS

**How hard is it to hold bitcoin right now?** One live number from 0 (easy) to 100 (extreme), compared with every month since 2011. Built from 22 public market, on-chain, miner and sentiment factors with open, dynamic weights.

[![Bitcoin Holding Difficulty](https://mcp.hollandparkcap.com/badge.svg)](https://hollandparkcap.com/holding-difficulty-index)

[![Live index card](https://mcp.hollandparkcap.com/card.svg)](https://hollandparkcap.com/holding-difficulty-index)

- Live page, method and full history: https://hollandparkcap.com/holding-difficulty-index
- Free, no key, CORS enabled. Data licence: CC BY 4.0 (credit "Holland Park Holding Difficulty Index™, hollandparkcap.com").

## Use it

| What | URL |
|---|---|
| MCP server (streamable HTTP, no auth) | `https://mcp.hollandparkcap.com/mcp` |
| Live reading (JSON) | https://mcp.hollandparkcap.com/api/latest |
| Daily RSS feed | https://mcp.hollandparkcap.com/feed.xml |
| Live badge (SVG) | https://mcp.hollandparkcap.com/badge.svg |
| Live share card (SVG, 600×315) | https://mcp.hollandparkcap.com/card.svg |
| Weekly history since 2013 (CSV / JSON) | https://hollandparkcap.com/data/holding-difficulty-index.csv · https://hollandparkcap.com/data/holding-difficulty-index.json |
| OpenAPI | https://hollandparkcap.com/openapi.json |

### MCP client config

```json
{
  "mcpServers": {
    "holding-difficulty": {
      "type": "http",
      "url": "https://mcp.hollandparkcap.com/mcp"
    }
  }
}
```

Tools:

- `get_holding_difficulty` — the live reading, computed on request: index, level, bitcoin price, drawdown, distance from the power-law trend and 200-day average, Fear & Greed, every factor's weight and score, and what bitcoin did 12 months after past readings at the same level.
- `get_holding_difficulty_history` — weekly readings since September 2013, optional `from` / `to` dates.
- `explain_holding_difficulty` — the method in plain words.

### Embed

```markdown
[![Bitcoin Holding Difficulty](https://mcp.hollandparkcap.com/badge.svg)](https://hollandparkcap.com/holding-difficulty-index)
```

```html
<a href="https://hollandparkcap.com/holding-difficulty-index"><img src="https://mcp.hollandparkcap.com/card.svg" width="600" height="315" alt="Bitcoin Holding Difficulty Index, live"></a>
```

## Method

- **22 factors**: time below and drawdown from the all-time high, distance from the long-term power-law trend, price vs 200-day and 200-week averages, 1-year and 90-day returns, halving cycle, MVRV and MVRV Z-score, Puell Multiple, fees as a share of miner revenue, hash ribbon and hash-rate growth, active and funded addresses, transactions, exchange balances and flows, 30-day volatility, Crypto Fear & Greed.
- Each factor is scored as a **percentile of its own history** (no hand-set thresholds).
- **Weights**: half a fixed structure (largest: time below the high, power-law trend, halving cycle), half re-learned every month from each factor's rolling 4-year rank correlation with bitcoin's next-12-month return, using only data known at the time.
- The result is shown as a **percentile of all month-end readings since 2011**: 74 means holding is harder than in 74% of months.
- Out-of-sample test, monthly 2016–2025: rank correlation with bitcoin's next-12-month return **0.72**. About three bitcoin cycles; the halving cycle is the largest single driver.

Levels: 0–19 Easy · 20–39 Calm · 40–59 Hard · 60–79 Very hard · 80–100 Extreme.

Sources: CoinGecko and Coinbase (spot price), [Coin Metrics Community Data](https://coinmetrics.io/community-network-data/) (on-chain, miners, addresses, exchanges), [alternative.me](https://alternative.me/crypto/fear-and-greed-index/) (Fear & Greed).

## Notes

The index describes market conditions. It is not a forecast, an offer or investment advice. History covers bitcoin prices only; the sample is small.

Holding Difficulty Index™ is a trademark of Holland Park Capital Ltd. Data © Holland Park Capital, CC BY 4.0.
