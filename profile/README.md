<h1 align="center">PMWallets</h1>

<p align="center">
  Find profitable Polymarket traders and follow their trades in real time.<br>
  <a href="https://pmwallets.com">pmwallets.com</a> ·
  <a href="https://pmwallets.com/docs">Docs</a> ·
  <a href="https://pmwallets.com/docs/api">API</a> ·
  <a href="https://pmwallets.com/sdk">SDK</a> ·
  <a href="https://pmwallets.com/ai-agents">AI agents</a> ·
  <a href="https://discord.gg/Xy5uTTb3gN">Discord</a> ·
  <a href="https://pmwallets.com/zh">中文</a>
</p>

---

PMWallets maintains its own ledger of every Polymarket fill, split, merge, redemption and resolution on Polygon. It scores a signer, its Polymarket proxy and wallets proven to trade as one together.

- The smart-money leaderboard shows realised PnL over a stated window, win rates with a 95% confidence interval, profit without the single best market, maker/taker style and market categories. Published runs are never rewritten.
- Follow every fill from selected traders over WebSocket or signed webhooks, typically within a second of the block. Latency is [measured in public](https://pmwallets.com/latency).
- Signals & radar (Pro and Max) alert you when several top wallets buy the same side in a short time and show large taker fills across the whole market.
- Trader profiles show how a trader trades and their markets. Every fill is available in daily CSV files.
- The browser extension shows a trader's profile on their polymarket.com page.
- For AI agents, there is a remote MCP server (`https://api.pmwallets.com/mcp`), a CLI and an OpenAPI spec.

PMWallets provides data only. It never places orders or holds your funds or keys.

## Open source

| Repository | What it is |
|---|---|
| [pmwallets-node](https://github.com/polymarketwallets/pmwallets-node) | Official Node.js / TypeScript SDK and CLI: `npm install pmwallets` |
| [pmwallets-python](https://github.com/polymarketwallets/pmwallets-python) | Official Python SDK: `pip install pmwallets` |
| [polymarket-copy-trading-bot](https://github.com/polymarketwallets/polymarket-copy-trading-bot) | Ready-to-run Polymarket copy-trading bot (Node.js). Runs on your machine, with your account, and starts in dry-run. |
| [polymarket-copy-trading-bot-python](https://github.com/polymarketwallets/polymarket-copy-trading-bot-python) | The same bot in Python |
| [pmwallets-extension](https://github.com/polymarketwallets/pmwallets-extension) | Chrome extension: a trader profile on polymarket.com profile pages |
| [claude-plugin](https://github.com/polymarketwallets/claude-plugin) | Claude Code plugin: Polymarket smart money through the hosted PMWallets MCP server |

All MIT-licensed.

## Quick start

```ts
import { PmwClient } from 'pmwallets';

const pmw = new PmwClient({ apiKey: process.env.PMW_API_KEY! });   // key: https://pmwallets.com/keys

// who is making money on Polymarket, and how
const board = await pmw.leaderboard({ minWinLo: 0.55, minEligible: 30, status: 'active', limit: 50 });

// follow one of them in real time
await pmw.subscribe({ entityId: board.rows[0].entityId, channels: ['ws'] });
```

Install the copy-trading bot with one command. It starts in dry-run; nothing is traded until you switch it to live.

```bash
npm install -g pmwallets-copytrade
```

## Pricing

The top of the board is free without an account. The whole ranking is available with a free account. The fill feed costs $0.01 per trader per hour. Monthly plans start at $4.99 with a 7-day free trial (no card).

See [pmwallets.com/pricing](https://pmwallets.com/pricing).
