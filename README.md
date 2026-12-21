# Will Lucas

**Python is my strongest language.** I use it for research, data pipelines and testing trading systems. I write Rust for real-time market data and TypeScript for the products people use.

I started automating trades with my own capital in 2018, went on to co-found MYMO and founded [Omni Terminal](https://omniterminal.app/). Today I’m also bringing that experience into music production.

**UK · Open to engineering roles in trading systems, data infrastructure and applied AI**

[Hyperliquid Rattle](https://github.com/InTheta/hyperliquid-rattle) · [Omni SDKs](https://github.com/InTheta/omni-universe-sdks) · [MUJS for Claude](https://mujs.wildoakdigital.uk/connect) · [Pressure One](https://github.com/InTheta/suhina-daw/tree/pressure)

[![Merged public PRs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%26per_page%3D1&query=%24.total_count&label=public%20PRs%20merged&color=55e3c1&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic&type=pullrequests) [![Merged PRs outside InTheta](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%2520-user%253AInTheta%26per_page%3D1&query=%24.total_count&label=merged%20outside%20InTheta&color=b4a1ff&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic%20-user%3AInTheta&type=pullrequests)

![Market ticks, a drum break and an agent approval path](./assets/signals.svg)

## [Hyperliquid Rattle](https://github.com/InTheta/hyperliquid-rattle) · Can you trust a replay?

Two order books can show the same volume at every price and disagree about who gets filled first. I built an offline replay engine in Rattle that checks both the order queue (L4) and the totals at each price (L2). I wrote an [independent queue model in Python](https://github.com/InTheta/hyperliquid-rattle/blob/main/model.py) to test it.

On a historical BTC recording, the checked build matched my Rust reference across **141,337 consecutive block transitions**. In a separate, smaller benchmark, reusing one output buffer cut full snapshot replay time by **59–63%**.

[Run the synthetic demo](https://github.com/InTheta/hyperliquid-rattle#see-an-order-move-through-the-queue) · [What the proof covers](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md) · [Benchmark charts](https://github.com/InTheta/hyperliquid-rattle/blob/main/docs/BENCHMARKS.md)

## HFT and options market making

At MYMO I built our Kyan SDK and live options market maker. An order can still fill while a cancellation is in flight, so the maker had to account for that risk when sizing a hedge.

For Deribit, I built a Rust order book handler that combines two multicast feeds so one can fill gaps in the other. In live comparisons at Equinix LD4, all three services recorded fewer resets with both feeds. A single interruption can reset several books.

![Deribit book resets with feed B alone versus both feeds over separate 121–122 second windows on 14 December 2026. Recorder 89 versus 11, options 61 versus 7, prediction 63 versus 15.](./assets/deribit-resets.svg)

[How the Rust handler recovers a missing update, and when it stops publishing](./feed-recovery.md)

## Omni Universe

- **[Omni Terminal](https://omniterminal.app/terminal)** connects a SvelteKit trading interface to Rust services. When two markets share a ticker, I carry the venue and instrument together so a restored chart and order ticket still agree. [Stream BTC trades with the SDK](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts)
- **Market data warehouse** brings recent Hyperliquid data and archived Parquet files together through ClickHouse. I checked **501 days of candles** against the archive manifests and tested queries across the boundary for missing or duplicated bars.
- **Ohnode** gives developers access to order books without running a node. In two controlled failover tests, the client kept its subscription and resumed from a fresh snapshot on the standby server in about a second.

## AI agents and products

**[Mega Ultimate Job Search](https://mujs.wildoakdigital.uk/) (MUJS)** grew out of my own job search. I built an [MCP connector for Claude](https://mujs.wildoakdigital.uk/connect) that searches employer listings, merges duplicate adverts and flags gaps in coverage. Public search is free. My application history stays private. [Try a live search for UK remote Rust roles](https://mujs.wildoakdigital.uk/?query=Rust&country=GB&require_country=true&work_mode=remote&days=7#results)

**[Ohnode ACM](https://github.com/InTheta/agent-capability-middleware)** lets a person authorise an agent to buy one specific API resource without giving it a wallet key. The gateway returns a receipt. Payments run on Base Sepolia testnet. [Try the local MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md)

**Weekaway** is a private group travel planner. A cheaper flight can land after the car hire desk closes. I built a shared pricing model so the phone app and AI assistant can compare the whole trip, including the cost of a late arrival.

## Pressure One · From trading systems to music

I’ve spent over a decade DJing and producing music. In trading, a quote goes stale when the book changes. In the studio, a mix suggestion goes stale the moment I move a fader.

I brought that idea into my Rust fork of Suhina. Pressure lets me switch between two mixes while the track plays, so I can judge a change by ear without restarting the loop.

![Illustrative drum track at the same playhead position, original versus a 2 dB quieter preview. Apply creates one undo step, discard keeps the original, and editing the project invalidates the analysis.](./assets/pressure-preview.svg)

[See the 2 dB limit and stale fader checks](https://github.com/InTheta/suhina-daw/blob/8e34496fc2c73d687bee5a4a7c2e01ec1ea1bccd/crates/ui/src/app/pressure.rs#L628-L657) · [Explore the playback design](https://github.com/InTheta/suhina-daw/blob/pressure/docs/spec/pressure.md) · [Drag Suno audio onto a track](https://github.com/InTheta/suhina-daw/commit/8e34496f)

## Options research

- [Reinforcement learning](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) — How I constrained an options simulator so the policy could only choose feasible trades.
- [Neural networks for options pricing](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a) — How I used point-in-time data to train a network to estimate implied volatility in batches for historical portfolios.

## Merged upstream

- [T3 Code](https://github.com/pingdotgg/t3code/pull/43504) — Fixed a restart bug so a worker can resume a waiting Codex goal while manually paused goals stay paused.
- [Interactive Brokers in Rust](https://github.com/wboayue/rust-ibapi/pull/625) — Fixed daily bars landing in 1970 when the decoder treated a calendar date as Unix seconds.
- [DefiLlama](https://github.com/DefiLlama/dimension-adapters/pull/7627) — Added the Omni Terminal adapter for Hyperliquid builder activity.
