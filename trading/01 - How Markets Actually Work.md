# 01 — How Markets Actually Work

## The order book

A stock doesn't have "a price." It has two prices at any instant:

- **Bid** — the highest price someone is currently willing to buy at
- **Ask** (or offer) — the lowest price someone is currently willing to sell at
- **Spread** — the gap between them

If a stock shows bid ₹100.00 / ask ₹100.05, and you market-buy, you pay ₹100.05. If you immediately market-sell, you get ₹100.00. **You are down 0.05 the instant you enter.** That gap is a real cost, paid on every single round trip. Liquid large-caps have tiny spreads; illiquid small-caps can have spreads of 1% or more, which will quietly eat you alive.

The "last traded price" (LTP) you see on a chart is just the price of the most recent transaction. It's history, not an offer.

## Who is on the other side

Every time you buy, someone sold. Ask yourself who, and why they were happy to.

The counterparty is often:
- A **market maker** — a firm whose whole business is capturing the spread, thousands of times a second
- An **institution** executing a large order, with research you don't have
- A **prop / HFT firm** with co-located servers measuring latency in microseconds
- Another retail trader — the only participant you're actually on even footing with

You are not going to beat the HFT firm on speed. You are not going to beat the hedge fund on information. Whatever edge you have has to come from somewhere else: a longer time horizon, a niche too small for them to care about, or better discipline than the retail trader on the other side.

## Liquidity

Liquidity = how easily you can get in and out without moving the price. Check average daily volume before trading anything. In an illiquid stock you can be *right about direction and still lose*, because you can't exit at a sane price when it matters.

A useful reflex: before entering, ask **"if this goes wrong, who will buy this from me?"**

## Volatility

Volatility is how much price swings. It is not the same as risk of loss, but it determines:
- How wide your stop needs to be (see [[04 - Risk Management]])
- How big your position can be (see [[05 - Position Sizing]])
- How much your account value will bounce around, and therefore how much psychological pressure you're under ([[07 - The Psychology Part]])

## Indian market specifics

- **Exchanges:** NSE and BSE. Most equity volume is NSE.
- **Hours:** 9:15 AM – 3:30 PM IST, Mon–Fri. Pre-open auction 9:00–9:15.
- **Settlement:** T+1 for equities — shares/cash hit your account the next working day.
- **Circuit limits:** individual stocks have daily price bands (2%/5%/10%/20%). If a stock hits its band, trading effectively freezes at that level. **You cannot exit a stock locked at the lower circuit.** This is a real way to get trapped.
- **Regulator:** SEBI. Your broker must be SEBI-registered. Verify on the SEBI site, not on the broker's own claims.

Next: [[02 - Order Types]]
