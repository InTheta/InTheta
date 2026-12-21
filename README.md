# Will Lucas

I build **trading systems, AI agent tools and music software** in Rust and TypeScript. I’m based in the UK and open to engineering roles in applied AI, developer tools and real-time systems.

[Omni Terminal](https://omniterminal.app/) · [Pressure One](https://github.com/InTheta/suhina-daw/tree/pressure) · [Ohnode ACM](https://github.com/InTheta/agent-capability-middleware) · [Research](https://omniterminal.substack.com/)

![Market ticks, a drum break and an agent approval path](./assets/signals.svg)

### Omni Terminal · Market data and execution

Two markets can share a ticker. When a trader restores a workspace, the chart, order book and order ticket all need to agree on which one they’re looking at. I carry the market’s full identity from the SvelteKit interface through the Rust backend and market data feeds.

[Open the terminal](https://omniterminal.app/terminal) · [Stream five BTC trades in TypeScript](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts) · [Trading agent examples](https://github.com/InTheta/omni-universe-sdks/tree/main/packages/typescript/examples/agents)

### Pressure One · Music production in Rust

As a DJ and producer, I want to hear what a suggested mix change does while the track is playing. In my fork of Suhina, I built a mixer panel that lets you switch between the original and a preview, then discard the changes or apply them in one undoable step. Edit the project and the old analysis expires.

[See the mixer code](https://github.com/InTheta/suhina-daw/blob/pressure/crates/ui/src/app/pressure.rs) · [Review and playback design](https://github.com/InTheta/suhina-daw/blob/pressure/docs/spec/pressure.md) · [Drag Suno audio onto a track](https://github.com/InTheta/suhina-daw/commit/8e34496f)

### Ohnode ACM · Permissions for AI agents

How do you let an agent buy one market-risk report without handing it a wallet key? I built a gateway that checks the requested resource against a human approval, handles the x402 payment and returns an auditable receipt. The payment flow runs on Base Sepolia testnet.

[Try the local MCP demo with a mock receipt](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md) · [Explore the SDK](https://github.com/InTheta/agent-capability-middleware)

## Engineering notes

- **Why did a daily candle land in 1970?** The Interactive Brokers decoder treated a calendar date as Unix seconds. I fixed the Rust parser, added a regression test and checked live daily bars through IB Gateway. [Merged upstream in rust-ibapi](https://github.com/wboayue/rust-ibapi/pull/625)
- **What survives an interrupted coding session?** In my [T3 Code fork](https://github.com/InTheta/t3code/commit/105fd3ddd16f5a90df5a6527c6dccd38b89c3349), I adapted [steve-cooks’ retry work](https://github.com/pingdotgg/t3code/pull/56042) to keep unsent requests available on resume. In [Symphony](https://github.com/InTheta/symphony/commit/46b7b9120beb648b78629fa75bab02a516e1c189), I added a per-issue token ledger that survives restarts.
- **What can an options simulator accidentally teach a model?** I wrote about [constraining an RL policy to feasible trades](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) and [training a neural pricer with point-in-time data](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a).

More upstream work · [DefiLlama’s Omni adapter](https://github.com/DefiLlama/dimension-adapters/pull/7627) · [Deribit options](https://github.com/psollberger/DeriSock/pull/27) · [Combo parsing](https://github.com/psollberger/DeriSock/pull/44)
