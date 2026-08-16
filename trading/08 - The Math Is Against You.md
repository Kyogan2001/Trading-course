# 08 — The Math Is Against You

Not to discourage you — to make sure you're solving the right problem. Every strategy must clear this hurdle before it earns anything.

## What you pay on a round trip (Indian equities)

Approximate, as of writing — **verify current rates with your broker and on the NSE site, these change.**

**Delivery (CNC):**
- Brokerage: ₹0 at discount brokers, up to 0.5% at full-service
- STT: 0.1% on both buy and sell
- Exchange transaction charges: ~0.00297%
- SEBI charges, stamp duty, GST on brokerage: small but nonzero
- **All-in: roughly 0.25–0.30% per round trip**

**Intraday (MIS):**
- Brokerage: typically ₹20 or 0.03% per executed order, whichever is lower
- STT: 0.025% on the sell side only
- **All-in: roughly 0.05–0.12% per round trip, plus the spread**

**And always: the bid-ask spread**, which is a real cost that appears on no statement. See [[01 - How Markets Actually Work]].

## The frequency trap

Take 0.3% all-in cost per round trip:

| Round trips/year | Annual cost drag |
|---|---|
| 10 | 3% |
| 50 | 15% |
| 200 | 60% |
| 500 | 150% |

At 200 trades a year, your strategy must return **60% gross just to break even.** The Nifty's long-run average is roughly 12% annually.

This is the single strongest argument against frequent trading for beginners, and it's pure arithmetic — no opinion involved. Every trade must pay a toll. Most don't earn it back.

## Taxes (India)

Not advice — talk to a CA — but you need to know these exist:

- **Intraday equity** → speculative business income, taxed at your slab rate
- **F&O** → non-speculative business income, slab rate, and requires ITR-3 with a P&L statement
- **Short-term capital gains** (delivery, held < 12 months) → 20%
- **Long-term capital gains** (held > 12 months) → 12.5% above ₹1.25 lakh exemption per year
- **Advance tax** applies if liability exceeds ₹10,000 — trading income can trigger this
- Business income classification brings bookkeeping obligations and possible audit requirements

The gap between short-term and long-term rates is itself an argument for longer holding periods.

## What the data says about retail outcomes

- SEBI's study of individual equity F&O traders found roughly **89% made losses**, with average losses in the lakhs. Follow-up studies found the picture unchanged or worse.
- The 84%-lose figure from the Polymarket on-chain study points the same direction in a different market.
- Brazilian, Taiwanese, and US studies of day traders find consistently that a small single-digit percentage are persistently profitable after costs.

**These are not exceptions or bad-luck stories. This is the base rate.** Any plan that starts with "I'll be in the profitable few" needs to explain what specifically makes that true — see the edge discussion in [[06 - Trading Styles]].

## The reframe

None of this means don't trade. It means:

1. **Trade less frequently than feels natural** — costs scale with activity, edge usually doesn't
2. **Have a real edge, or accept you're paying for entertainment** — which is fine, if you budget it as such
3. **Consider that index funds are the honest benchmark.** If your trading returns less than a Nifty index fund over a few years, the index fund was strictly better — same or better return, no screen time, lower taxes, no stress. Measure against it.

Next: [[09 - Your First 90 Days]]
