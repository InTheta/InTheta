# When can an order book be trusted again?

[Will Lucas](https://github.com/InTheta) · Deribit Starbase · Rust · Equinix LD4

A feed can keep sending prices after the local book has become unreliable. Suppose a message removes the last bid at the best price. If that message goes missing, the next update to a different price level can look perfectly reasonable. A pricing engine could keep quoting against a bid that no longer exists.

## Two feeds, one sequence

I built a Rust handler that combines redundant multicast feeds before reconstructing the book. Here’s a simplified example using individual updates.

![Feed A misses 103 and feed B misses 102. Together they cover updates 101 to 104. Both miss 105, so 106 cannot be applied safely.](assets/feed-recovery.svg)

1. **Fill the gap.** A supplies 102 and B supplies 103. The book can advance even though neither feed has the entire sequence.
2. **Trim the overlap.** Both deliver 104. Apply it once. If a retransmission also contains new updates, keep the unseen part.
3. **Stop on a shared gap.** Both deliver 106, but neither has supplied 105. Agreement on 106 tells us nothing about the missing change. If the gap cannot be repaired, invalidate the book and rebuild from a fresh snapshot. Resume publication once the sequence lines up again.

## What changed at LD4?

On 14 December 2026 I compared reset counters for a merged receiver and a feed B control over the same interval for each service. Each service had its own 121–122 second observation window.

![Merged versus B-only reset counts. Recorder 11 versus 89, options 7 versus 61, prediction 15 versus 63.](assets/deribit-resets.svg)

The recorder saw 78 fewer resets. Several books can reset after a single interruption, so these counters measure reconstruction work. They cannot tell us how many packets were lost or how long a trader waited.

## What if both feeds lose packets?

I tested that separately in an offline replay with 64 instruments and 500,000 unique packets per test profile. With 0.1% independent loss injected on each line, measured book availability was **99.03% with both feeds** and **10.99% with one**. I found no mismatches in the sampled or final books across the tested profiles.

Independence matters. If both feeds lose the same update, the second copy buys nothing. That’s why I care about the point where the handler stops publishing just as much as the number of resets it avoids.

[Back to my profile](https://github.com/InTheta) · [Explore a separate Hyperliquid replay implementation](https://github.com/InTheta/hyperliquid-rattle)
