# Will Lucas

I’m the founder of [Omni Terminal](https://omniterminal.app/terminal) and co-founder of MYMO. I started automating trades with my own capital in 2018. These days I build market data systems, financial AI and tools for agents.

**Python** is my strongest language. I use it to [replay financial news](#omni-ai-news) and [check who gets filled](https://github.com/InTheta/InTheta/blob/main/queue.ipynb). I write **Rust** for real-time systems and **TypeScript** for [developer tools](https://github.com/InTheta/omni-universe-sdks).

**UK · Open to roles in trading systems, data infrastructure and applied AI**
[Omni Universe](#omni-universe) · [Pressure One](#pressure-one-studio) · [Portfolio research](#portfolio-statistical-arbitrage-and-reinforcement-learning-with-ppo) · [AI News](#omni-ai-news) · [HFT](#hft-in-rust) · [Rust vs Rattle](#rust-vs-rattle--which-is-faster-on-hyperliquid)

[Weekaway](#weekaway) · [MUJS](#mega-ultimate-job-search) · [IncorpSignal](#incorpsignal) · [ACM](#ohnode-acm) · [Options](#options-research) · [Open source](#open-source-contributions)

## Omni Universe

I built different ways to use the same market data. Traders can compare a live order book with historical prices in [Omni Terminal](https://omniterminal.app/terminal). Developers can build with the [Omni SDKs](https://github.com/InTheta/omni-universe-sdks) or use the Ohnode pilot for managed access to node feeds.

![Hyperliquid nodes supply live order books to the Ohnode pilot and feed the data warehouse. Omni SDKs and Omni Terminal give developers and traders access to live and historical market data.](./assets/omni-universe.svg)

- **Omni Terminal** · Two markets can share a ticker. I carry the venue and instrument together from the Rust services to the SvelteKit chart, order book and order ticket.
- **Historical data** · I reconciled 501 days of Hyperliquid candles against Parquet manifests and checked ClickHouse queries for gaps and duplicates where recent data meets the archive.
- **Ohnode** · In two controlled failover tests, the client kept its order book subscription and resumed from a fresh snapshot on the standby server in about a second.

[Stream five BTC trades in TypeScript](https://github.com/InTheta/omni-universe-sdks/blob/main/packages/typescript/examples/ws-market.ts)

## <img src="./assets/pressure-one.svg" width="39" height="32" alt="" align="absmiddle">[Pressure One Studio](https://github.com/InTheta/pressure-one-studio)

After more than a decade of DJing and producing, I wanted to try an idea for a break while the track was still playing. So I’m building **Pressure One Studio**, an open-source digital audio workstation in Rust based on [Suhina](https://github.com/suhina-daw/suhina-daw).

**[Watch Codex edit Sunshine Motel with sound · 1:34](https://www.pressureone.app/#deck)**

[![Watch the Sunshine Motel demo. Codex cuts the drums and fades four vocal repeats on the timeline.](https://raw.githubusercontent.com/InTheta/pressure-one-studio/958b31e81f20e46cc336aae93cffb29a5b65218c/assets/pressure-one/session.gif)](https://www.pressureone.app/#deck)

In the demo, Codex loads 12 separate tracks, drops the drums for two bars and repeats half a beat of the vocal four times, fading each repeat. **Listen at 0:49** for the break, then **at 1:15** for the mix and master at matched loudness. I recorded this in the first Windows beta, when it was called Pressure Studio.

Codex and Claude Code use the Model Context Protocol (MCP) to read the open session and edit clips, fades and mixer settings. I can move a cut, adjust a fade or undo an edit in the same session. The studio also includes local stem separation and a mastering chain with EQ, multiband compression and a limiter.

[Explore the Rust source](https://github.com/InTheta/pressure-one-studio) · [Try the Windows beta](https://github.com/InTheta/pressure-one-studio/releases/tag/pressure-one-v0.1.0-beta.2) · [Hear two more sessions](https://www.pressureone.app/#sessions)

## Portfolio statistical arbitrage and reinforcement learning with PPO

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

## HFT in Rust

At MYMO I built our Kyan SDK and live options market maker. An order can still fill while a cancellation is in flight, so the maker had to account for that risk when sizing a hedge.

### From a market tick to signed orders

How quickly can the maker update 16 options after one price change? I replayed 90,000 synthetic ticks through the Rust SDK with concurrent account updates. Each tick produced 25 signatures across three requests to cancel, edit and place orders.

![Rust tick-to-trade benchmark. From decoded tick to the last signed request on localhost, median latency was 351 microseconds and p99 was 562 microseconds. Median throughput was 1,997 ticks per second.](./assets/tick-to-trade.svg)

The clock includes two local round trips and stops when the last request reaches the mock server. Feed decoding, exchange latency, the final acknowledgement and fills are outside that measurement.

### Live market data at Equinix LD4

For Deribit, I built a Rust handler that combines two multicast feeds. When one drops an update, the other can supply it. In a live comparison at Equinix LD4, the recorder saw **11 resets with both feeds versus 89 on feed B alone**.

[How the handler recovers a missing update](./feed-recovery.md) · [Compare all three services](./assets/deribit-resets.svg)

## [Rust vs Rattle](https://github.com/InTheta/hyperliquid-rattle) · Which is faster on Hyperliquid?

I wanted to see if I could prove a fill calculation correct in Anthropic’s Rattle and still keep up with Rust. I ran the same algorithm in both languages over **12,234 historical BTC order book changes**.

**Rattle took 19% less time** when I saved just the opening and closing snapshots. When I saved the book after every block, **Rust took 17% less time** and won all 15 runs.

[![Median offline replay time. Two snapshots took 13.44 ms in Rattle and 16.59 ms in Rust. All 314 took 125.44 ms in Rattle and 104.01 ms in Rust.](https://raw.githubusercontent.com/InTheta/hyperliquid-rattle/acadcc3536c66f453abd5785ae867eda1f3d6f91/docs/charts/btc-replay.png)](https://github.com/InTheta/hyperliquid-rattle/blob/main/docs/BENCHMARKS.md)

The [proof](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md) covers one rule. A fill takes the smaller of the maker and taker quantities. In a separate replay, the checked Rattle build matched my Rust reference across [**141,337 consecutive BTC block transitions**](https://github.com/InTheta/hyperliquid-rattle/blob/main/VERIFICATION.md#historical-validation).

### Who gets the next fill?

My replay engine reconstructs individual orders (L4) and totals at each price (L2). In this example, order 4 belongs ahead of order 2. Put it at the back and the wrong order gets filled, even though every price and total still matches.

[![Synthetic example at price 99. A sale of 1.5 fills order 1 and then 0.5 of order 4. Appending order 4 incorrectly gives that half-unit to order 2.](./assets/queue.svg)](https://github.com/InTheta/InTheta/blob/main/queue.ipynb)

[Change the sell size in Colab](https://colab.research.google.com/github/InTheta/InTheta/blob/main/queue.ipynb) · [Rattle matching code](https://github.com/InTheta/hyperliquid-rattle/blob/3d88a8055cc182509018209cd43c0327ce3bfe3c/book.rt#L46-L89) · [Independent Python model](https://github.com/InTheta/hyperliquid-rattle/blob/main/model.py)

## Weekaway

I’m building **Weekaway** for holiday search, planning, booking and sharing. Share a week in Bansko with friends and they can open the link, choose their own airport and dates, and see what the same holiday would cost their family.

You can search flights and stays, plan around a group budget and compare the full trip, down to transfers and ski hire. I’ve tested booking, cancellation and refund flows in a private sandbox.

<p align="center">
  <img src="./assets/weekaway-family.png" width="29%" alt="Planning a family ski holiday from Gatwick">
  <img src="./assets/weekaway-choices.png" width="29%" alt="Comparing the cost of a stay with the family budget">
  <img src="./assets/weekaway-share.png" width="26%" alt="A shared Bansko holiday with an option to reprice it for another group">
</p>

## [Mega Ultimate Job Search](https://mujs.wildoakdigital.uk/)

I built **MUJS** when I kept finding the same vacancies on different boards. It groups duplicate listings, links back to the employer and shows which sources it couldn’t check. Anyone can search for free. Your application history stays private.

[Find remote Python jobs that list the UK this week](https://mujs.wildoakdigital.uk/?query=Python&country=GB&require_country=true&work_mode=remote&days=7#results) · [Connect Claude or Codex via MCP](https://mujs.wildoakdigital.uk/connect)

## [IncorpSignal](https://incorpsignal.com/)

I built **IncorpSignal** to help people find companies to work with. You can start with a question like “Which UK software companies are hiring in Manchester?” and check the evidence behind each match. It brings together company records, vacancies, funding announcements and public tenders.

<p align="center">
  <a href="./assets/mujs.png"><img src="./assets/mujs.png" width="46%" alt="MUJS results for remote Python jobs listing the UK, with source coverage and employer links"></a>
  <a href="./assets/incorp.png"><img src="./assets/incorp.png" width="46%" alt="IncorpSignal showing a search for software companies in Manchester"></a>
</p>

<p align="center"><a href="./assets/mujs.png">MUJS job results</a> · <a href="./assets/incorp.png">IncorpSignal company search</a></p>

## [Ohnode ACM](https://github.com/InTheta/agent-capability-middleware)

I built **Agent Capability Middleware** so an AI agent can request a paid API call while the operator keeps control of the wallet. The dashboard shows the seller, network, fee and total before you approve one specific quote. The agent gets a receipt.

![Ohnode ACM dashboard showing a simulated request for BTC market risk data with options to approve or deny the quote.](./assets/acm.png)

This is the dashboard’s payment rehearsal with sample data. [Try the mock MCP demo](https://github.com/InTheta/agent-capability-middleware/blob/main/docs/mcp-stdio.md) · [Explore the gateway](https://github.com/InTheta/agent-capability-middleware)

## Options research

- [What can an RL agent learn to exploit in a simulator?](https://omniterminal.substack.com/p/building-an-options-rl-trading-system) I constrained the policy to feasible trades and balanced the reward terms.
- [How do you reprice a historical options portfolio?](https://omniterminal.substack.com/p/replacing-iv-interpolation-with-a) I trained a neural network on point-in-time data to estimate implied volatility in batches.

## Open source contributions

[![Merged public PRs](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%26per_page%3D1&query=%24.total_count&label=public%20PRs%20merged&color=55e3c1&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic&type=pullrequests) [![Merged PRs outside InTheta](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dauthor%253AInTheta%2520is%253Apr%2520is%253Amerged%2520is%253Apublic%2520-user%253AInTheta%26per_page%3D1&query=%24.total_count&label=merged%20outside%20InTheta&color=b4a1ff&labelColor=192638&style=flat-square&cacheSeconds=21600)](https://github.com/search?q=author%3AInTheta%20is%3Apr%20is%3Amerged%20is%3Apublic%20-user%3AInTheta&type=pullrequests)

### Merged upstream

**Suhina** · I contribute fixes and editing tools back to the audio workstation behind Pressure One.

- [#1918](https://github.com/suhina-daw/suhina-daw/pull/1918) · Fixed a Windows stack overflow when opening a second project with EQ.
- [#1908](https://github.com/suhina-daw/suhina-daw/pull/1908) · Kept the beat under the pointer while dragging the ruler to zoom.
- [#1909](https://github.com/suhina-daw/suhina-daw/pull/1909) · Added compact view icons while keeping text labels as the default.
- [#1959](https://github.com/suhina-daw/suhina-daw/pull/1959) · Added tests for half-time tempo detection at 128 and 140 BPM.
- [#1990](https://github.com/suhina-daw/suhina-daw/pull/1990) · Matched the settings switch thumb to the curve of its track.

**Other projects**

- [T3 Code](https://github.com/pingdotgg/t3code/pull/43504) · Fixed a restart bug so a worker can resume a waiting Codex goal while manually paused goals stay paused.
- [Interactive Brokers in Rust](https://github.com/wboayue/rust-ibapi/pull/625) · Fixed daily bars landing in 1970 when the decoder treated a calendar date as Unix seconds.
- [DefiLlama](https://github.com/DefiLlama/dimension-adapters/pull/7627) · Added the Omni Terminal adapter for Hyperliquid builder activity.

[All merged contributions outside InTheta](https://github.com/search?q=author%3AInTheta+is%3Apr+is%3Amerged+is%3Apublic+-user%3AInTheta&type=pullrequests)

<details>
<summary>Open Suhina pull requests</summary>

- [#1992](https://github.com/suhina-daw/suhina-daw/pull/1992) · Close MCP consent prompts on disconnect and cancel pending connections when MCP is disabled.
- [#1991](https://github.com/suhina-daw/suhina-daw/pull/1991) · Route dropped samples to the plug-in above the arrangement on Windows.
- [#1979](https://github.com/suhina-daw/suhina-daw/pull/1979) · Keep the visible list position stable when rows grow.
- [#1978](https://github.com/suhina-daw/suhina-daw/pull/1978) · Match audio editor zoom to the arrangement ruler.
- [#1920](https://github.com/suhina-daw/suhina-daw/pull/1920) · Fit all clips from the ruler and disable looping from the loop brace.
- [#1919](https://github.com/suhina-daw/suhina-daw/pull/1919) · Show elapsed time as the tempo changes.
- [#1907](https://github.com/suhina-daw/suhina-daw/pull/1907) · Stop a queued pan change from overriding Undo.

</details>
