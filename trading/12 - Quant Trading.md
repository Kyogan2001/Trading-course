# 12 — Quant Trading

Quant trading means your decisions are made by **rules you wrote down and tested on data**, not by how the chart feels this morning. The trade is decided before the market opens; you just execute it.

That's the whole idea. Everything below is about how to actually get there.

## What it is, and what it isn't

**It is:** turning a hypothesis into a formula, testing that formula on historical data, measuring whether it survives costs, and — only then — trading it small.

**It isn't** a shortcut past [[04 - Risk Management]]. A bad strategy automated is a bad strategy that loses money faster and at 3am. Every rule in this course still applies: position sizing, stops, and the cost hurdle from [[08 - The Math Is Against You]] don't care that a script placed the order.

**Two things get conflated under "quant":**

| | HFT / market making | Systematic retail trading |
|---|---|---|
| Edge from | speed, microseconds | patience, discipline, ignored corners |
| Infrastructure | colocated servers, C++, FPGAs | a laptop and a broker API |
| Realistic for you? | no | yes |

You are not going to win a latency race. Stop reading anything that implies you might. What *is* available to a retail systematic trader is the boring middle: daily-timeframe rules, executed without emotion, sized correctly, for years. That's the [[06 - Trading Styles]] recommendation with the discretion removed.

## The honest prerequisite

**Learn what a trade actually is before automating one.** You cannot encode rules you don't have. People who jump straight to backtesting end up curve-fitting noise, because they have no economic intuition to sanity-check the output against.

Minimum before writing a line of strategy code: you've worked through [[09 - Your First 90 Days]] and can state an edge in one sentence.

## The four skills

Quant trading sits on four legs. Weak in any one and the table falls over.

**1. Market structure** — you have the base from [[01 - How Markets Actually Work]] and [[02 - Order Types]]. Add: how corporate actions (splits, bonuses, dividends) distort raw price history, and why your data has to be adjusted for them before it means anything.

**2. Statistics** — the part people skip and the part that kills them.
- Distributions, mean and variance, and why returns are *not* normally distributed (fat tails — big moves happen far more often than a bell curve says)
- Correlation vs. causation, and correlations breaking exactly when you need them
- Hypothesis testing, p-values, and **multiple testing**: test 100 random strategies and ~5 will look "significant" at p<0.05 by pure chance
- Stationarity — the assumption that tomorrow's market resembles yesterday's. Usually false, mildly.

**3. Programming** — enough to manipulate data correctly. Not enough to build a startup.

**4. Software discipline** — version control, tests, logging. A silent bug in a live strategy is indistinguishable from a losing strategy until you check the logs. Most people find out which one it was after the money's gone.

## Languages, and what they're actually for

| Language | Use it for | Verdict for you |
|---|---|---|
| **Python** | research, backtesting, data wrangling, execution | **Start here. Only here.** |
| SQL | storing and querying your own price history | Learn once you have data worth keeping |
| C++ / Rust | latency-critical execution, HFT | Not your problem |
| R | statistics-heavy research | Fine, but Python's ecosystem is bigger |
| Pine Script | TradingView-only strategy sketching | Handy for a quick look; a dead end for real work |
| Excel | your first backtest ever, 20 rows, by hand | Genuinely useful once, as a teaching exercise |

**Python, and it isn't close.** Every data source, broker API, and stats library you'll want has a Python client. Choosing anything else means writing plumbing instead of strategies.

### The Python you actually need

Not "learn Python" as a general goal. Learn this specific slice:

- **Core language** — variables, `if`/`for`, functions, lists and dicts, files, exceptions. About a week.
- **`pandas`** — DataFrames, `.loc` indexing, resampling, `groupby`, rolling windows, joins. **This is 80% of the job.** Budget a month; you'll keep learning it for years.
- **`numpy`** — vectorised arithmetic, mostly used through pandas.
- **`matplotlib`** or `plotly` — plot the equity curve. Non-negotiable: summary numbers lie, pictures of equity curves lie less.
- **`scipy` / `statsmodels`** — the actual statistics.
- **`requests`** plus a broker SDK — getting data in and orders out.

The single most common beginner bug: **off-by-one / lookahead errors**. Using today's close to decide today's trade. Your backtest returns 400% a year and the strategy is secretly "buy things that already went up today." If a backtest looks amazing, assume lookahead bias until you have proven otherwise.

## Tools

**Environment**
- Jupyter notebooks for research and exploration
- VS Code for anything that will run unattended
- `git` from day one — you *will* want to know which version of the strategy produced that equity curve

**Backtesting** — pick one, don't collect them:
- **Write your own first.** A 50-line loop over daily bars tracking position, cash, and costs. You will not understand what a library is doing until you have done this once by hand.
- `vectorbt` — fast, vectorised, good for scanning many parameter sets
- `backtrader` — event-driven, more realistic, older
- `zipline-reloaded` — heavier, US-centric

**Data (India)**
- **Zerodha Kite Connect** — you already have the account. Historical OHLC candles at most intervals, via a paid API subscription. This is the primary source.
- **NSE / BSE official data** — daily bhavcopy files, free, needs cleaning
- `yfinance` — free, convenient, and *unreliable for Indian tickers* (gaps, bad adjustments). Fine for practising pandas, not for decisions.
- Paid tick-data vendors — only once you know why you need tick data

**Execution (India)**
- **Kite Connect** REST API with the `kiteconnect` Python SDK: orders, positions, holdings
- Alternatives with APIs: Upstox, Angel One SmartAPI, Dhan, Fyers
- **Regulatory reality:** SEBI and exchange rules govern retail algos routed through a broker — registration/approval requirements and order-rate limits apply, and the rules have changed repeatedly. "I'll just run my bot from my laptop" is a compliance question, not only a technical one. **Confirm the current position with your broker before going live**; anything you read on a forum is probably out of date.

**Not tools, traps:** anything sold as a "no-code algo platform" with a returns figure in the headline. See [[11 - Red Flags]].

## The backtest is where you'll fool yourself

A backtest is not evidence. It's a filter for removing obviously bad ideas. The failure modes, in the order they get people:

1. **Lookahead bias** — using information the strategy couldn't have had at that moment.
2. **Overfitting** — tuning parameters until history looks perfect. A strategy with 8 tunable knobs can fit anything and predict nothing. Fewer parameters, always.
3. **Survivorship bias** — testing on today's Nifty 50 constituents ignores every company that dropped out. Your universe has to be the universe *as it was on that date*.
4. **Ignoring costs** — brokerage, STT, stamp duty, exchange fees, GST, *and slippage*. Add them all, then add more slippage than you think. Re-read [[08 - The Math Is Against You]].
5. **Ignoring liquidity** — a backtest will happily buy ₹10 lakh of a stock that trades ₹2 lakh a day. Real fills won't.
6. **Multiple testing** — you tried 300 variants and reported the best one. That's a lottery result, not a discovery.

**Defences:** hold out a slice of history you never look at until the very end. Prefer walk-forward testing (fit on 2018–2020, test on 2021, roll forward) over a single static split. And demand the strategy make *economic sense* — if you can't say why the money is there and who is on the other side losing it, you found a coincidence.

## Metrics worth reading

Return alone tells you nothing. Look at:

- **Max drawdown** — the biggest peak-to-trough fall. The number that decides whether you'd actually have stuck with it ([[07 - The Psychology Part]]).
- **Sharpe ratio** — return per unit of volatility. Retail-realistic and honest is roughly 0.7–1.5. Above 2 on a daily-bar strategy means look for the bug first.
- **Hit rate and average win/loss** — either can be poor if the other compensates. Both poor is fatal.
- **Number of trades** — 20 trades is an anecdote, not a sample.
- **Turnover** — drives your cost drag directly.

Compare all of it against simply buying and holding the index. That's the real bar, and most strategies don't clear it.

## A learning path that actually works

**Month 1 — Python and pandas.** Load a year of one stock's daily candles. Compute returns, a moving average, rolling volatility. Plot them. No strategies yet.

**Month 2 — your first hand-written backtest.** One rule, say a moving-average crossover, on one stock. 50 lines, an explicit loop. Add costs. It will probably lose money — naive crossovers mostly do. **That's the lesson: the tooling works and the obvious idea doesn't.**

**Month 3 — do it properly.** Same strategy across 50 stocks. Add sizing from [[05 - Position Sizing]], a stop, and a cap on open positions. Benchmark against buy-and-hold.

**Month 4 — research a real hypothesis.** Pick one with a documented economic story — cross-sectional momentum, or mean reversion after an extreme move. Walk-forward test it. Keep a written log of every variant you tried, so you know how much multiple testing you've done to yourself.

**Month 5+ — paper trade the code live.** Run it daily against live data, log the orders it *would* send, place nothing. Compare that log against the backtest. The gap between them is your real slippage and your real bugs, and it is always wider than expected.

**Only then**, and only if the paper record holds up over enough trades to mean anything, consider trading it at the smallest size the market allows — with a manual kill switch you can reach in seconds.

## Worth reading

- *Advances in Financial Machine Learning* — López de Prado. Hard, and specifically brutal about backtest overfitting.
- *Quantitative Trading* — Ernie Chan. The most practical starting point for a retail systematic trader.
- *Evidence-Based Technical Analysis* — Aronson. On data-mining bias, and why most published indicator studies are noise.
- Zerodha Varsity plus the Kite Connect docs — free, and India-specific on the regulatory and cost side.

Skip: anything promising a strategy, anything with a Lamborghini in the thumbnail, and any course that shows you an equity curve before it shows you a drawdown.

## The one-line summary

Quant trading replaces "I think" with "I tested" — and the hardest skill isn't the coding, it's being honest enough to throw away a beautiful backtest you know is overfit.

Back to [[00 - Start Here]] · Previous: [[11 - Red Flags]]
