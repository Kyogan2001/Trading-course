
# 02 — Order Types

The buttons you'll actually press. Getting these wrong is a common and expensive beginner mistake.

## The core four

**Market order** — "fill me now, at whatever the price is."
Guarantees execution, not price. Fine in a liquid large-cap during normal hours. Dangerous at the open, at the close, in illiquid names, or during news — you can get filled far from where you expected (this is **slippage**).

**Limit order** — "fill me at this price or better, otherwise don't."
Guarantees price, not execution. Your order may never fill. This is the default you should reach for as a beginner.

**Stop-loss order** — "if price reaches X, get me out."
Your seatbelt. Two flavours:
- *SL-M (stop-loss market)* — triggers a market order. Will definitely exit, price uncertain.
- *SL-L (stop-loss limit)* — triggers a limit order. Price certain, but **may not fill at all if the market gaps past your limit** — leaving you in a losing position with no protection. Understand this tradeoff before choosing.

**Stop-loss is not optional.** See [[04 - Risk Management]].

## Product types (Zerodha / Indian broker terminology)

- **CNC** (Cash & Carry) — delivery. You actually own the shares. No leverage. Can hold indefinitely.
- **MIS** (Margin Intraday Square-off) — intraday only, with leverage. **Your broker auto-squares off around 3:20 PM whether you like it or not.** If you forget, the broker closes your position at whatever the market says at that moment.
- **NRML** — for F&O positions held overnight.

Beginners should stay in **CNC**. MIS gives you leverage, and leverage is how small mistakes become account-ending ones.

## Leverage, plainly

Leverage means trading with borrowed money. 5x leverage means a 20% move against you wipes out 100% of your capital. It amplifies gains and losses *symmetrically*, but your account has a floor at zero and your emotions don't scale linearly. Beginners who blow up almost always blew up with leverage.

**Futures and options are leveraged by construction.** SEBI's own studies have repeatedly found that the large majority of individual F&O traders lose money — the FY22 study put it around 89%, with average losses well into six figures. Do not start there. Get competent in cash equity delivery first.

## Order mechanics worth knowing

- **GTT** (Good Till Triggered) — a standing instruction that sits for up to a year. Useful for setting exits you won't babysit.
- **Bracket / cover orders** — bundle entry + target + stop in one. Convenient, but understand each leg before using.
- **AMO** (After Market Order) — queued for the next session's open. Queued orders execute into the opening auction, which is often the least predictable price of the day.

## A habit to build now

**Decide your exit before you enter.** Both exits: where you take the loss, and where you take the profit. Write them down *before* clicking buy. Once you're in a position, your judgment is compromised — you're no longer analysing, you're defending a decision. See [[07 - The Psychology Part]].

Next: [[03 - Reading a Chart]]
