# 03 — Reading a Chart

## What a candle is

Each candle covers a time period and shows four numbers: **open, high, low, close** (OHLC). Body = open-to-close. Wicks = the extremes it reached and got rejected from.

That's it. A candle is a compressed summary of a period's trading. It is *data*, not a signal.

## The honest take on technical analysis

Technical analysis (TA) is the study of price and volume patterns. Here's the balanced view, because you'll hear extreme claims in both directions:

**What TA is genuinely good for:**
- Defining **objective entry and exit levels** so your decisions are rule-based instead of emotional
- Identifying where **liquidity and prior interest** sit (support/resistance are real in the sense that many participants watch them)
- **Risk placement** — a chart gives you a non-arbitrary place to put your stop

**What TA is not:**
- Prediction. No pattern "works" at a rate that survives costs on its own.
- Physics. There's no law making a head-and-shoulders resolve downward.
- A substitute for an edge. Most published patterns have been tested to death and show little to no predictive power after costs.

The most defensible use of TA is as a **risk framework**, not a crystal ball. It tells you where you're wrong, which is more valuable than telling you where you're right.

## Core concepts worth knowing

**Trend** — higher highs + higher lows (up), or lower highs + lower lows (down). Trends persist more often than chance in some markets and timeframes, which is the basis of momentum strategies. They also reverse without warning.

**Support / resistance** — price levels where buying or selling previously clustered. Think of them as zones, not lines. They matter mostly because *other traders are watching them*, which becomes partly self-fulfilling — and also makes them a place where stop-hunting happens.

**Volume** — how many shares traded. A move on high volume reflects more participation than the same move on low volume. Volume confirms; it doesn't predict.

**Moving averages** — average price over N periods, smoothing the noise. The 20/50/200-day are widely watched. They lag by construction — that's not a flaw, it's the definition.

**Timeframe** — the same chart tells opposite stories on 5-minute vs daily vs weekly. Pick the timeframe matching your [[06 - Trading Styles]] and stop looking at the others. Flipping timeframes to find one that agrees with your position is a classic self-deception.

## Indicators: a warning

You will be tempted to stack RSI + MACD + Bollinger + stochastics + three more. Don't.

Almost every indicator is a mathematical transformation of the same OHLCV data. Six indicators do not give you six independent opinions — they give you one opinion, restated six times, and a false sense of confirmation. Pick at most two and know exactly what they compute.

## The thing that will burn you: overfitting

Look at enough history and you *will* find a rule that would have made a fortune. "Buy when RSI < 31.5 on Tuesdays in stocks starting with R." With enough parameters, you can fit any past. It means nothing about the future.

Guard against it:
- Prefer few parameters over many
- Test on data you didn't use to build the rule (out-of-sample)
- Be suspicious of any backtest with a beautiful equity curve
- Include realistic costs and slippage, or your backtest is fiction ([[08 - The Math Is Against You]])

This is exactly what makes fake "$5 → $5.7M bot" screenshots so easy to produce.  See [[11 - Red Flags]].

Next: [[04 - Risk Management]]
