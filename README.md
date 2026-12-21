# Will Lucas

I build trading systems, financial AI and tools for agents. I started automating trades with my own capital in 2018, co-founded MYMO and built [Omni Terminal](https://omniterminal.app/terminal). After a decade behind the decks, I’m applying the same engineering to music production.

**Python** is my strongest language. I used it to build [Omni AI News](#omni-ai-news) and to test my trading systems. I also work in **Rust** and **TypeScript**.

**UK · Open to roles in trading systems, data infrastructure and applied AI**

[Try a Python experiment](https://github.com/InTheta/InTheta/blob/main/queue.ipynb) · [Explore Omni](https://github.com/InTheta/omni-universe-sdks) · [Search jobs with Claude](https://mujs.wildoakdigital.uk/connect) · [Explore Pressure One](https://github.com/InTheta/suhina-daw/tree/pressure)

## [Hyperliquid Rattle](https://github.com/InTheta/hyperliquid-rattle) · Who gets the next fill?

My replay engine reconstructs individual orders (L4) and totals at each price (L2). Here’s a bug a price chart would miss. Order 4 belongs ahead of order 2. Put it at the back and the price, size and order count still look right.

[![Synthetic example at price 99. A sale of 1.5 fills order 1 and then 0.5 of order 4. Appending order 4 incorrectly gives that half-unit to order 2.](./assets/queue.svg)](https://github.com/InTheta/InTheta/blob/main/queue.ipynb)

[Read the Python notebook](https://github.com/InTheta/InTheta/blob/main/queue.ipynb) · [Change the sell size in Colab](https://colab.research.google.com/github/InTheta/InTheta/blob/main/queue.ipynb) · [Inspect the independent queue model](https://github.com/InTheta/hyperliquid-rattle/blob/main/model.py)

On a historical BTC recording, the checked Rattle build matched my Rust reference across [**141,337 consecutive block transitions**](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md#historical-validation). In a smaller benchmark, reusing one output buffer [cut full snapshot replay time by **59–63%**](https://github.com/InTheta/hyperliquid-rattle/blob/main/docs/BENCHMARKS.md).

## Omni AI News

I built a proprietary Python pipeline that turns financial headlines into a timeline of what changed and which instruments are affected.

Imagine a company says it’s **considering** a buyback. Ten outlets repeat the story. Two days later, the board **approves** it. A trader needs to see the approval without wading through ten copies of the proposal.

**Why this matters for model training** · I can replay what was known at each point in time. The same story can yield two supervised learning examples with different correct answers. A model that calls the buyback approved on day one is wrong, even if its prediction comes true. That makes the examples useful for testing whether a model sticks to the evidence. Training use depends on quality and rights review.

[Explore a synthetic news event in the public SDK](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-news.ts)

## HFT and options market making

At MYMO I built our Kyan SDK and live options market maker. A cancellation request can cross a fill on the wire. The maker had to account for that exposure when sizing a hedge.

For Deribit, I built a Rust handler that combines two multicast feeds. When one drops an update, the other can supply it. In a live comparison at Equinix LD4, the recorder saw **11 resets with both feeds versus 89 on feed B alone**.

[How the handler recovers a missing update](./feed-recovery.md) · [Compare all three services](./assets/deribit-resets.svg)

## Omni Universe

**[Omni Terminal](https://omniterminal.app/terminal)** connects SvelteKit to Rust market data services. Two markets can share a ticker, so I carry the venue and instrument together through the chart, order book and order ticket. [Stream five BTC trades in TypeScript](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts)

- **Historical data** · I reconciled 501 days of Hyperliquid candles against Parquet manifests and checked ClickHouse queries for gaps and duplicates where recent data meets the archive.
- **Ohnode** · In two controlled failover tests, the client kept its order book subscription and resumed from a fresh snapshot on the standby server in about a second.

## AI agents and products

**[Mega Ultimate Job Search](https://mujs.wildoakdigital.uk/)** grew out of my own job search. I built an MCP connector for Claude that merges duplicate vacancies and flags gaps in coverage. Public search is free and application history stays private.

> [Try this search](https://mujs.wildoakdigital.uk/?query=Python&country=GB&require_country=true&work_mode=remote&days=7#results) or [ask Claude](https://mujs.wildoakdigital.uk/connect) to find remote Python jobs posted this week that explicitly list the UK. Show the evidence and link to the original advert.

**[Ohnode ACM](https://github.com/InTheta/agent-capability-middleware)** lets a person approve one specific API purchase while the gateway keeps the wallet key. The agent gets a receipt. [Try the mock MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md) or inspect the Base Sepolia testnet payment flow.

**Weekaway** is a private group travel planner. A cheap flight can land after the car hire desk closes. I built one Python pricing model for the phone app and AI assistant so both show how a later arrival affects the whole group’s budget.

## [Pressure One](https://github.com/InTheta/suhina-daw/tree/pressure) · From trading systems to music

A quote goes stale when the book changes. In the studio, a mix suggestion goes stale when I move a fader. In my Rust fork of Suhina, I check the measured levels again before applying an edit. If a fader has moved, Pressure asks for a fresh measurement.

![Example drum track at the same playback position, original versus a 2 dB quieter preview. Apply creates one undo step, discard keeps the original, and editing the project invalidates the analysis.](./assets/pressure-preview.svg)

[Read the Rust checks](https://github.com/InTheta/suhina-daw/blob/8e34496fc2c73d687bee5a4a7c2e01ec1ea1bccd/crates/ui/src/app/pressure.rs#L628-L657) · [Explore A/B playback](https://github.com/InTheta/suhina-daw/blob/pressure/docs/spec/pressure.md) · [Drag Suno audio onto a track](https://github.com/InTheta/suhina-daw/commit/8e34496f)

## Options research

- [What can an RL agent learn to exploit in a simulator?](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) I constrained the policy to feasible trades and balanced the reward terms.
- [How do you reprice a historical options portfolio?](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a) I trained a neural network on point-in-time data to estimate implied volatility in batches.

## Merged upstream

[![Merged public PRs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%26per_page%3D1&query=%24.total_count&label=public%20PRs%20merged&color=55e3c1&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic&type=pullrequests) [![Merged PRs outside InTheta](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%2520-user%253AInTheta%26per_page%3D1&query=%24.total_count&label=merged%20outside%20InTheta&color=b4a1ff&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic%20-user%3AInTheta&type=pullrequests)

- [T3 Code](https://github.com/pingdotgg/t3code/pull/43504) · Fixed a restart bug so a worker can resume a waiting Codex goal while manually paused goals stay paused.
- [Interactive Brokers in Rust](https://github.com/wboayue/rust-ibapi/pull/625) · Fixed daily bars landing in 1970 when the decoder treated a calendar date as Unix seconds.
- [DefiLlama](https://github.com/DefiLlama/dimension-adapters/pull/7627) · Added the Omni Terminal adapter for Hyperliquid builder activity.

![Market ticks, a drum break and an agent approval path](./assets/signals.svg)
