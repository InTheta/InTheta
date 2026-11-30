<p align="center">
  <img src="https://raw.githubusercontent.com/InTheta/InTheta/main/assets/omni-christo.png" width="104" height="104" alt="Omni Redeemer">
</p>

<h1 align="center">I build agent tooling and trading systems</h1>

<p align="center">
  I’m working on local model integration in T3 Code and run accounting in Symphony. I also build Omni Terminal and its market data tooling.
</p>

<p align="center">
  <a href="https://github.com/InTheta/t3code/tree/integration/prime-acp-base">T3 Code + Prime Agent</a> &nbsp;·&nbsp;
  <a href="https://github.com/InTheta/symphony">Symphony fork</a> &nbsp;·&nbsp;
  <a href="https://omniterminal.app/">Omni Terminal</a>
</p>

---

### Agent orchestration

![T3 Code connects to Ollama via Prime Agent over ACP. Symphony records per-issue token usage in a persistent ledger.](./assets/agent-orchestration.svg)

#### T3 Code + Prime Agent · TypeScript

I documented how to run Prime Agent as a local ACP provider backed by Ollama. In a Windows smoke test, Qwen read a disposable file and its checksum stayed the same. [Integration branch](https://github.com/InTheta/t3code/tree/integration/prime-acp-base) · [Setup and smoke test](https://github.com/InTheta/t3code/pull/1)

I also added opt-in validation for explicit MCP launch options. For example, a Codex launch with a Claude-only effort option fails before creating a thread. Both affected MCP suites passed all 87 tests, and server type checking passed. [Merged in my fork](https://github.com/InTheta/t3code/pull/2)

#### Symphony · Elixir

I added a durable per-issue token ledger in my Symphony fork so usage totals can survive an orchestrator restart. The change includes ledger and orchestrator status tests. [Implementation and tests](https://github.com/InTheta/symphony/commit/46b7b9120beb648b78629fa75bab02a516e1c189) · [Token accounting design](https://github.com/InTheta/symphony/blob/46b7b9120beb648b78629fa75bab02a516e1c189/elixir/docs/token_accounting.md)

### Ohnode ACM

<img src="./assets/ohnode-acm.svg" width="48" height="48" alt="Ohnode ACM receipt mark">

[Ohnode ACM](https://github.com/InTheta/agent-capability-middleware) is an Apache-2.0 SDK for agents that consume paid APIs. A human operator issues a scoped grant for an exact x402 resource. The agent requests the purchase through a protected Base Sepolia gateway, which holds the payment key and returns a receipt. Try the [synthetic MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md) with one BTC market-risk tool, a mock receipt and no wallet or payment.

### Explore the code

| If you're interested in… | Start here |
| --- | --- |
| **Market data and trading integrations** | [Omni Universe SDKs](https://github.com/InTheta/omni-universe-sdks) has public SDKs, market-data examples and guarded trading agent examples. |
| **Onchain strategy vaults** | [HL Vault SDK](https://github.com/InTheta/hl-vault-sdk) is a TypeScript SDK for Hyperliquid, HIP-3 and HIP-4 strategy vaults. |

### Options research on Substack

- 📝 [Building an Options RL Trading System That Doesn't Learn the Wrong Game](https://omniterminal.substack.com/p/building-an-options-rl-trading-system?r=8n9982). How I built a crypto options simulator for reinforcement learning, constrained the policy to feasible trades, and scaled reward terms so one input wouldn't dominate training.
- 📈 [Replacing IV Interpolation With a Point-in-Time Neural Pricer](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a?r=8n9982). How I replaced repeated volatility-surface interpolation with batched neural IV estimates, using point-in-time training data and analytical guardrails to reprice historical options portfolios.

### Merged upstream contributions

- **IBKR daily bars were landing in 1970.** The Rust protobuf decoder read an eight-digit trading date as Unix seconds. I added calendar-date handling and a regression test, then checked the result with live MU daily bars from IB Gateway. [Merged upstream · rust-ibapi #625](https://github.com/wboayue/rust-ibapi/pull/625)
- **Omni needed an adapter for DefiLlama's Hyperliquid builder data.** I contributed the Omni Terminal builder adapter to the public dimension-adapters repository. [Merged upstream · DefiLlama #7627](https://github.com/DefiLlama/dimension-adapters/pull/7627)
- **Deribit options and combo support in C#.** I contributed nullable Greeks, option and instrument types, and fixes for combo parsing and nullable trade data. [DeriSock #27](https://github.com/psollberger/DeriSock/pull/27) · [DeriSock #44](https://github.com/psollberger/DeriSock/pull/44)
- **Binance futures funding in C#.** I added the futures funding stream to the WebSocket client. [Merged upstream](https://github.com/Marfusios/binance-client-websocket/pull/1)
