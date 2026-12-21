# Will Lucas

I’m a software engineer, co-founder of MYMO and founder of [Omni Terminal](https://omniterminal.app/). I started automating trades with my own capital in 2018. Since then I’ve built options market makers, market data infrastructure and tools for AI agents. Now I’m taking that engineering experience into the studio.

**UK · Rust, Python and TypeScript · Open to roles in trading systems, data infrastructure and applied AI**

[Omni SDKs](https://github.com/InTheta/omni-universe-sdks) · [MUJS for Claude](https://mujs.wildoakdigital.uk/connect) · [Pressure One](https://github.com/InTheta/suhina-daw/tree/pressure) · [Options research](https://omniterminal.substack.com/)

![Market ticks, a drum break and an agent approval path](./assets/signals.svg)

## HFT and options market making

At MYMO I built our Kyan SDK and live options market maker. An order can still fill while a cancellation is in flight, so the maker had to account for that risk when sizing a hedge.

For Deribit, I built a Rust order book handler that combines two multicast feeds so one can fill gaps in the other. In live comparisons at Equinix LD4, all three services recorded fewer resets with both feeds. A single interruption can reset several books.

![Deribit book resets with feed B alone versus both feeds over separate 121–122 second windows on 14 December 2026. Recorder 89 versus 11, options 61 versus 7, prediction 63 versus 15.](./assets/deribit-resets.svg)

## Omni Universe

- **[Omni Terminal](https://omniterminal.app/terminal)** connects a SvelteKit trading interface to Rust services. When two markets share a ticker, I carry the venue and instrument together so a restored chart and order ticket still agree. [Stream BTC trades with the SDK](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts)
- **Market data warehouse** brings recent Hyperliquid data and archived Parquet files together through ClickHouse. I checked **501 days of candles** against the archive manifests and tested queries across the boundary for missing or duplicated bars.
- **Ohnode** gives developers access to order books without running a node. In two controlled failover tests, the client kept its subscription and resumed from a fresh snapshot on the standby server in about a second.

## AI agents and products

**[Mega Ultimate Job Search](https://mujs.wildoakdigital.uk/) (MUJS)** grew out of my own job search. I built an [MCP connector for Claude](https://mujs.wildoakdigital.uk/connect) that searches employer listings, merges duplicate adverts and flags gaps in coverage. Public search is free. My application history stays private.

**[Ohnode ACM](https://github.com/InTheta/agent-capability-middleware)** lets a person authorise an agent to buy one specific API resource without giving it a wallet key. The gateway returns a receipt. Payments run on Base Sepolia testnet. [Try the local MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md)

**Weekaway** is a private group travel planner. A cheaper flight can land after the car hire desk closes. I built a shared pricing model so the phone app and AI assistant can compare the whole trip, including the cost of a late arrival.

## Pressure One · From trading systems to music

I’ve spent over a decade DJing and producing music. In trading, a quote goes stale when the book changes. In the studio, a mix suggestion goes stale the moment I move a fader.

I brought that idea into my Rust fork of Suhina. Pressure lets me switch between two mixes while the track plays, so I can judge a change by ear without restarting the loop.

![Illustrative drum track at the same playhead position, original versus a 2 dB quieter preview. Apply creates one undo step, discard keeps the original, and editing the project invalidates the analysis.](./assets/pressure-preview.svg)

[Read the mixer code](https://github.com/InTheta/suhina-daw/blob/pressure/crates/ui/src/app/pressure.rs) · [Explore the playback design](https://github.com/InTheta/suhina-daw/blob/pressure/docs/spec/pressure.md) · [Drag Suno audio onto a track](https://github.com/InTheta/suhina-daw/commit/8e34496f)

## Options research

- [Reinforcement learning](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) — How I constrained an options simulator so the policy could only choose feasible trades.
- [Neural networks for options pricing](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a) — How I used point-in-time data to train a network to estimate implied volatility in batches for historical portfolios.

**Selected contributions** · [Interactive Brokers date decoding in Rust](https://github.com/wboayue/rust-ibapi/pull/625) · [DefiLlama’s Omni adapter](https://github.com/DefiLlama/dimension-adapters/pull/7627) · [Codex session recovery in my T3 fork](https://github.com/InTheta/t3code/commit/105fd3ddd16f5a90df5a6527c6dccd38b89c3349)
