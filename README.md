# Will Lucas

I’m the founder of [Omni Terminal](https://omniterminal.app/terminal) and co-founder of MYMO. I started automating trades with my own capital in 2018. These days I build market data systems, financial AI and tools for agents.

**Python** is my strongest language. I use it to [replay financial news](#omni-ai-news) and [check who gets filled](https://github.com/InTheta/InTheta/blob/main/queue.ipynb). I write **Rust** for real-time systems and **TypeScript** for [developer tools](https://github.com/InTheta/omni-universe-sdks).

**UK · Open to roles in trading systems, data infrastructure and applied AI**

[Trading](#hft-and-options-market-making) · [Portfolio research](#portfolio-construction-and-statistical-arbitrage) · [Omni Universe](#omni-universe) · [AI agents](#ai-agents-and-products) · [Music](#pressure-studio--an-agentic-daw-in-rust) · [Options](#options-research) · [Open source](#merged-upstream)

## [Rust vs Rattle](https://github.com/InTheta/hyperliquid-rattle) · Which is faster on Hyperliquid?

I wanted to see if I could prove a fill calculation correct in Anthropic’s Rattle and still keep up with Rust. I ran the same algorithm in both languages over **12,234 historical BTC order book changes**.

**Rattle took 19% less time** when I saved just the opening and closing snapshots. When I saved the book after every block, **Rust took 17% less time** and won all 15 runs.

[![Median offline replay time. Two snapshots took 13.44 ms in Rattle and 16.59 ms in Rust. All 314 took 125.44 ms in Rattle and 104.01 ms in Rust.](https://raw.githubusercontent.com/InTheta/hyperliquid-rattle/acadcc3536c66f453abd5785ae867eda1f3d6f91/docs/charts/btc-replay.png)](https://github.com/InTheta/hyperliquid-rattle/blob/main/docs/BENCHMARKS.md)

The [proof](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md) covers one rule. A fill takes the smaller of the maker and taker quantities. In a separate replay, the checked Rattle build matched my Rust reference across [**141,337 consecutive BTC block transitions**](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md#historical-validation).

### Who gets the next fill?

My replay engine reconstructs individual orders (L4) and totals at each price (L2). In this example, order 4 belongs ahead of order 2. Put it at the back and the wrong order gets filled, even though every price and total still matches.

[![Synthetic example at price 99. A sale of 1.5 fills order 1 and then 0.5 of order 4. Appending order 4 incorrectly gives that half-unit to order 2.](./assets/queue.svg)](https://github.com/InTheta/InTheta/blob/main/queue.ipynb)

[Change the sell size in Colab](https://colab.research.google.com/github/InTheta/InTheta/blob/main/queue.ipynb) · [Rattle matching code](https://github.com/InTheta/hyperliquid-rattle/blob/3d88a8055cc182509018209cd43c0327ce3bfe3c/book.rt#L46-L89) · [Independent Python model](https://github.com/InTheta/hyperliquid-rattle/blob/main/model.py)

## Omni AI News

I built a proprietary Python pipeline that helps traders see what changed in a developing story and which instruments it affects. Ten headlines repeating a proposal can bury the one that confirms a decision.

**One story can provide three different training examples.** Ask the same question on Monday, Wednesday and Friday. Each answer has to reflect what was public that day.

![Fictional buyback timeline. On Monday the board considers a buyback. On Wednesday it approves a £50 million limit. Only on Friday does the company report buying £2 million of shares on Thursday.](./assets/news-timeline.svg)

<details>
<summary><strong>How much had the company spent by Wednesday evening? Show answer</strong></summary>

**Unknown.** The £50 million figure was a limit. Friday’s report describes a later purchase. Even a claim of zero spending would need evidence.

</details>

I can replay the news as it appeared at each point in time. After quality and rights checks, those snapshots could support supervised training. They also let me test whether a model can tell the difference between permission to spend and evidence of spending.

[Explore a synthetic news event in the public SDK](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-news.ts)

## HFT and options market making

At MYMO I built our Kyan SDK and live options market maker. An order can still fill while a cancellation is in flight, so the maker had to account for that risk when sizing a hedge.

For Deribit, I built a Rust handler that combines two multicast feeds. When one drops an update, the other can supply it. In a live comparison at Equinix LD4, the recorder saw **11 resets with both feeds versus 89 on feed B alone**.

[How the handler recovers a missing update](./feed-recovery.md) · [Compare all three services](./assets/deribit-resets.svg)

## Portfolio construction and statistical arbitrage

**Does a learned rebalancing policy beat simply holding the portfolio?** I built a backtester in Python and PyTorch and ran it on Hyperliquid perpetuals and a separate set of 18 ETFs from Interactive Brokers (IBKR). A CNN–Transformer set long/short target weights. I used proximal policy optimisation (PPO) to learn how far to rebalance.

I started each strategy with the same positions and charged 10 basis points per dollar traded. Each chart shows cumulative net return above drawdown. The markets cover different periods and use different scales.

![Hyperliquid backtest. The fixed stat-arb rule recovered from its August drawdown to finish at +7.06%. PPO finished at +1.83% and holding at +0.71%.](./assets/hl-curves.svg)

**Hyperliquid** · PPO reduced maximum drawdown from 2.07% to 1.28% but gave up 5.23 percentage points of return versus the fixed rule. The replay recorded stale prices on some holdings, so flat stretches can mask risk. These dates overlap earlier research.

![IBKR ETF backtest. PPO and holding tracked each other closely, finishing at −0.14% and −0.15%. The fixed rule fell to −1.49%.](./assets/ibkr-curves.svg)

**IBKR** · PPO beat the fixed rule by 1.35 percentage points. But it held on 152 of 153 hourly decisions and finished just **one basis point** ahead of holding throughout. That short test gave me little evidence of a repeatable advantage.

<details>
<summary>Compare final returns and check the backtest assumptions</summary>

Returns include trading costs and, for perpetuals, recorded funding. I calculated returns and peak-to-trough losses from every hourly mark. The charts show daily or session samples plus the final mark, so a drawdown can reach its maximum between plotted points.

| Historical net return | Fixed stat-arb rule | PPO | Hold starting positions |
| --- | ---: | ---: | ---: |
| Hyperliquid · 1 Jul–21 Nov 2026 | +7.06% | +1.83% | +0.71% |
| IBKR ETFs · 22 Oct–20 Nov 2026 | −1.49% | −0.14% | −0.15% |

[View the final returns side by side](./assets/portfolio-returns.svg)

</details>

<details>
<summary><strong>What if PPO also chooses the portfolio weights?</strong></summary>

In a separate IBKR simulation from January 2024 to November 2026, I combined three PPO policies to allocate across five ETFs and cash. I explored a further adjustment after seeing the results. A simple two-ETF portfolio still had a higher Sharpe ratio (0.96 versus 0.78) and a smaller maximum drawdown (22.6% versus 32.0%).

</details>

## Omni Universe

I built different ways to use the same market data. Traders can compare a live order book with historical prices in [Omni Terminal](https://omniterminal.app/terminal). Developers can build with the [Omni SDKs](https://github.com/InTheta/omni-universe-sdks) or use the Ohnode pilot for managed access to node feeds.

![Hyperliquid nodes supply live order books to the Ohnode pilot and feed the data warehouse. Omni SDKs and Omni Terminal give developers and traders access to live and historical market data.](./assets/omni-universe.svg)

- **Omni Terminal** · Two markets can share a ticker. I carry the venue and instrument together from the Rust services to the SvelteKit chart, order book and order ticket.
- **Historical data** · I reconciled 501 days of Hyperliquid candles against Parquet manifests and checked ClickHouse queries for gaps and duplicates where recent data meets the archive.
- **Ohnode** · In two controlled failover tests, the client kept its order book subscription and resumed from a fresh snapshot on the standby server in about a second.

[Stream five BTC trades in TypeScript](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts)

## AI agents and products

**[Mega Ultimate Job Search](https://mujs.wildoakdigital.uk/)** grew out of my own job search. I built an MCP connector for Claude that merges duplicate vacancies and flags gaps in coverage. Public search is free and application history stays private.

> [Try this search](https://mujs.wildoakdigital.uk/?query=Python&country=GB&require_country=true&work_mode=remote&days=7#results) or [ask Claude](https://mujs.wildoakdigital.uk/connect) to find remote Python jobs posted in the last seven days that explicitly list the UK. Show the evidence and link to the original advert.

**[Ohnode ACM](https://github.com/InTheta/agent-capability-middleware)** lets a person approve one specific API purchase while the gateway keeps the wallet key. The agent gets a receipt. [Try the mock MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md) or inspect the Base Sepolia testnet payment flow.

**Weekaway** is a private group travel planner. A cheap flight can land after the car hire desk closes. I built one Python pricing model for the phone app and AI assistant so both show how a later arrival affects the whole group’s budget.

## [Pressure Studio](https://github.com/InTheta/suhina-daw/tree/pressure) · An agentic DAW in Rust

I’m building **Pressure Studio**, a digital audio workstation where AI agents can mix and master music alongside me. It’s a native Rust fork of [Suhina](https://github.com/suhina-daw/suhina-daw) with an **Ableton Live**–style workflow for launching clips and arranging tracks.

> “Bring the bass down 1.4 dB, push the drums up 0.7 dB and leave the other tracks alone.”

After more than a decade of DJing and producing, I wanted to make changes like this without breaking the flow of a session. I can ask **Codex or Claude Code** while the track plays. Through MCP, the agent reads the open session, moves the faders and checks the result. I can hear the changes as they happen and undo them in the DAW.

![Pressure Studio mix session with 12 Suno stems. Codex lowered bass and raised drums. Claude Code raised vocals and synth and lowered percussion.](./assets/pressure-studio-mix.svg)

- **Generation and arrangement.** I can import Suno stems as separate tracks aligned at bar one, or prompt Google Lyria 4 through OpenRouter to generate new audio.
- **Agent-assisted mastering.** An agent can build and adjust a mastering chain using the built-in EQ, stereo width, multiband compression and limiter. On the same 12-stem mix, I compared Pressure’s limiter with Ozone 11 Maximizer by matching both versions to −12 LUFS for listening.

[Explore the Studio workspaces](https://github.com/InTheta/suhina-daw/blob/pressure/docs/spec/pressure.md#native-studio-mode) · [See the MCP controls](https://github.com/InTheta/suhina-daw/blob/pressure/pressure-runtime/src/agents.rs) · [Explore audio generation](https://github.com/InTheta/suhina-daw/blob/pressure/pressure-runtime/src/library.rs)

## Options research

- [What can an RL agent learn to exploit in a simulator?](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) I constrained the policy to feasible trades and balanced the reward terms.
- [How do you reprice a historical options portfolio?](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a) I trained a neural network on point-in-time data to estimate implied volatility in batches.

## Merged upstream

[![Merged public PRs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%26per_page%3D1&query=%24.total_count&label=public%20PRs%20merged&color=55e3c1&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic&type=pullrequests) [![Merged PRs outside InTheta](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%2520-user%253AInTheta%26per_page%3D1&query=%24.total_count&label=merged%20outside%20InTheta&color=b4a1ff&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic%20-user%3AInTheta&type=pullrequests)

- [T3 Code](https://github.com/pingdotgg/t3code/pull/43504) · Fixed a restart bug so a worker can resume a waiting Codex goal while manually paused goals stay paused.
- [Interactive Brokers in Rust](https://github.com/wboayue/rust-ibapi/pull/625) · Fixed daily bars landing in 1970 when the decoder treated a calendar date as Unix seconds.
- [DefiLlama](https://github.com/DefiLlama/dimension-adapters/pull/7627) · Added the Omni Terminal adapter for Hyperliquid builder activity.

## Open upstream PRs · Suhina

- [Mixer Undo · #1907](https://github.com/suhina-daw/suhina-daw/pull/1907) · Prevent an older pan change from overriding Undo when both arrive between audio callbacks.
- [Timeline zoom · #1908](https://github.com/suhina-daw/suhina-daw/pull/1908) · Keep the beat under the pointer in place while dragging vertically to zoom.
- [View controls · #1909](https://github.com/suhina-daw/suhina-daw/pull/1909) · Give Launcher and Arrangement distinct icons while preserving drag-to-switch behaviour.

![Market ticks, a drum break and an agent approval path](./assets/signals.svg)
