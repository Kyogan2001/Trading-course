# 11 — Red Flags

The trading education and "signals" space is thick with scams. Pattern-matching them is a survival skill.

## Instant disqualifiers

- **Guaranteed returns.** No legitimate participant guarantees anything. Markets are uncertain by definition; a guarantee means either fraud or a hidden catastrophic risk.
- **Screenshots of profits.** Trivially faked — browser dev tools, thirty seconds. Verified, audited, multi-year track records are the only meaningful evidence, and almost nobody selling to retail has one.
- **Urgency.** "Only 5 spots left", "market opens in 2 hours". Manufactured scarcity exists to prevent you thinking.
- **"DM me for the bot / repo / terminal."** This is the payload. The viral post is bait; the link is the business.
- **Unregistered advisers.** In India, anyone giving investment advice for a fee must be **SEBI-registered (RIA)**. Check the registration number against SEBI's own database, not their website's claim.
- **Anything that needs your broker credentials, API keys with trade permissions, or wallet seed phrase.** No exceptions, ever.

## The specific pattern behind viral trading bots

Well-documented and industrialised:

1. Viral post with an absurd return: "$5 → $5,700,000"
2. A slick video of a "trading terminal" as proof — fabricated
3. Link to Telegram, Discord, or a GitHub repo
4. The actual product: a paid group, a subscription, a wallet-drainer, or malware

The claim itself is engineered to be *just* plausible enough. If it worked, why would they tell you? A genuine money-printer gets run quietly, not advertised — capacity is finite, and publicising an edge destroys it.

## Survivorship bias

For every "I turned ₹50,000 into ₹50 lakh" story, thousands did the same thing and lost. They don't post about it. You're seeing the winning tail of a distribution and mistaking it for the distribution.

With enough participants, someone wins big through pure chance. That person will be certain it was skill, and will be sincerely, confidently wrong.

## Backtest red flags

- No costs or slippage included ([[08 - The Math Is Against You]])
- Suspiciously smooth equity curve
- Many tunable parameters ([[03 - Reading a Chart]] — overfitting)
- No out-of-sample or walk-forward testing
- Period conveniently excluding 2008, March 2020, or other stress events
- **Look-ahead bias** — the strategy uses data unavailable at decision time. Extremely common and often unintentional.

## Ponzi tells

- Returns paid from new investors' money, not from strategy
- Consistent returns regardless of market conditions (real strategies have drawdowns)
- Pressure to recruit others
- Difficulty withdrawing — delays, new fees, "verification" requirements
- Opaque or unexplainable strategy ("proprietary algorithm")

Recent large-scale examples in this space: the Ezubao P2P fraud in China, and Guo Wengui's ~$1bn scheme sentenced in 2026. Both looked credible to thousands of people.

## Two questions that filter most of it

1. **"If this worked, why are they selling it to me?"**
2. **"What's the failure mode, and who eats it?"**

Anyone with a real edge scales it with their own capital. They don't need your ₹5,000 subscription.

Next: [[12 - Quant Trading]] · Back to [[00 - Start Here]]
