# 05 — Position Sizing

Most beginners decide "I'll put ₹20,000 into this one." That's backwards. Position size is an *output*, not an input.

## The formula

```
Position size (shares) = (Account × Risk %) ÷ (Entry price − Stop price)
```

## Worked example

- Account: ₹1,00,000
- Risk per trade: 1% → ₹1,000
- Entry: ₹250
- Stop: ₹240 → risk per share = ₹10

**Position size = ₹1,000 ÷ ₹10 = 100 shares** (₹25,000 of capital deployed)

Now the same account, a more volatile stock:

- Entry: ₹250, Stop: ₹225 → risk per share = ₹25
- **Position size = ₹1,000 ÷ ₹25 = 40 shares** (₹10,000 deployed)

Same account, same 1% risk, very different position. The wider stop *forces* a smaller position. This is the mechanism that automatically makes you trade volatile instruments smaller — without you having to have a feeling about it.

## Why this matters more than entries

Beginners obsess over entries. Entry quality has surprisingly modest impact on long-run results compared to sizing and exits. Two traders with identical entry signals will have wildly different outcomes if one sizes consistently and the other sizes by conviction.

**"Conviction sizing" — betting bigger when you feel more sure — is a trap.** Your confidence is not calibrated. Feeling certain correlates with having a compelling story, and compelling stories are exactly what markets are best at generating right before they reverse.

Size by the maths. Every time. Boring is the point.

## Practical notes

- Round *down* to whole shares. Never round up to "make it neat."
- If the calculated size is under 1 share, **skip the trade.** The stop is too wide for your account. This is the system correctly telling you that instrument is too big for you right now.
- Recalculate as your account changes. Sizing off a number from three months ago defeats the purpose.
- Account for costs: on very small positions, brokerage and charges can exceed your intended risk ([[08 - The Math Is Against You]]).

## A note on scaling in and out

*Scaling in* (building a position in pieces) and *scaling out* (taking partial profits) are legitimate, but they add complexity and make your record-keeping harder to interpret. As a beginner: **one entry, one stop, one target.** Get 100 trades of clean data first. Add complexity once you have a baseline to compare against.

## Averaging down

Buying more of a losing position to lower your average cost. It feels rational — "same stock, better price."

It is the single most reliable way retail accounts die. It converts a small planned loss into an unplanned large one, and it violates your risk limit by definition (you had a stop; you're now past it and *adding*).

There are legitimate strategies built on pre-planned scaling into weakness. What kills people is the *unplanned* version — the one invented after the position went against them. If it wasn't in the plan before entry, it isn't a strategy, it's a rescue attempt.

Next: [[06 - Trading Styles]]
