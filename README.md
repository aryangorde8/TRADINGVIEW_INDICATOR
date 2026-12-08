# NSE trend-system research, and the audit that broke part of it

Systematic-trading research on NSE (Indian) equities, run on one rule: try to
break every result before believing it. Each test gets a pass/fail bar written
down before it runs. Costs are charged on every trade. The figures are
committed next to the code and the pinned price data that produce them. When
an audit of my own backtest found a bug, I withdrew the affected figures
rather than quietly replacing them.

**Nothing here is a track record.** No strategy in this repo has traded real
money. Every figure below is a backtest on survivorship-biased universes.

## What's here

| Part | What it is | Start at |
|---|---|---|
| **Stage-2 weekly trend system** | A Weinstein Stage-2 trend follower. It buys a weekly close at a new 52-week high above a rising 30-week average, and sells on a weekly close below that average. It comes with a Pine strategy, a completed-bars Nifty 500 scanner, and a Python replication harness (0.25% per side costs, bootstrap confidence intervals, hashed and pinned price snapshot). | [`results/README.md`](results/README.md) |
| **Rejection log** | Seven ideas that were tested and closed. Most failed a bar written down before the test ran. | [below](#rejection-log) |
| **[`fallacy-auditor/`](fallacy-auditor/)** | A Python package that audits trading reasoning and backtests. An LLM pass flags five named fallacies (survivorship, look-ahead, overfitting, base-rate neglect, unfalsifiable claims), and a grounding gate drops any finding not quoted verbatim from the input. It also has a rule-based Pine look-ahead linter and profit-factor fragility checks. 83 tests, CI. | [`fallacy-auditor/README.md`](fallacy-auditor/README.md) |

## What I found when I audited my own backtest

The replication harness pools trades from 39 stocks into one profit factor.
The audit ([`docs/STAGE2_BACKTEST_RECON.md`](docs/STAGE2_BACKTEST_RECON.md))
found that the simulator resets equity to ₹10,00,000 for every stock
(`tools/research/replicate_stage2.py:73`). The 39 names were therefore 39
accounts compounding independently. A late trade in a stock that had grown
50× produced a rupee P&L two orders of magnitude larger than an early trade
elsewhere, so the pooled rupee figures weighted trades by *when* they
happened, not by how good they were.

What I did:

1. Withdrew every pooled rupee figure ([`results/README.md`](results/README.md) §0).
2. Recomputed every statistic per trade in percent space, from the committed
   entry and exit prices. That doesn't depend on position size:
   `r = Exit·(1 − 0.0025) / (Entry·(1 + 0.0025)) − 1`.
3. Pinned the price data: 39 parquet files, each SHA-256 hashed in
   [`data_cache/MANIFEST.md`](data_cache/MANIFEST.md). Yahoo's adjusted
   prices restate history on every split or dividend, so re-downloading would
   silently move old results.

What changed, on the second universe (U2, 355 trades):

| | Rupee (withdrawn) | Percent (current) |
|---|---|---|
| Profit factor | 3.77 | 5.12 |
| Profit factor without the top 3 trades | 1.57 | 4.01 |
| Top 3 trades' share of gross gain | 58.3% | 21.8% |
| Profit factor, first half → second half | 15.00 → 1.99 | 6.30 → 3.55 (−44%) |

- **What turned out to be the bug:** the "fragile edge" alarm. The top three
  trades looked enormous because they came late in a large compounded
  account, not because their returns were extreme.
- **What survived the fix:** the decay. Both universes lose 37–44% of their
  profit factor from the first half of trades to the second. It's the one
  fragility signal that isn't an artifact.
- **What the fix exposed:** the median trade is about zero (U1 +0.3%,
  U2 −1.0%). Half the trades do roughly nothing, and all the expectancy sits
  in the right tail. That's normal for trend following, but it isn't a smooth
  edge.

The same audit caught two more things:

- **The auditor failed its own audit.** fallacy-auditor's profit-factor check
  passed this backtest with "no fragility warnings", even though PF fell
  3.77 → 1.57 without three of 355 trades. Both numbers were above its
  absolute floor of 1.0. The checks now use relative thresholds, and
  `fallacy-auditor/tests/test_profit.py` feeds that exact backtest to make
  sure the warnings fire.
- **A wrong period label.** The portfolio run's "~29 years" was a hardcoded
  string. The real period is 30.5 years, and the script now derives it from
  the dates.

**Still open:** the per-name reset is still in the simulator. The fix so far
is in how results are measured, not in the simulator itself (see
[Known open issues](#known-open-issues)).

## Results (percent space, 0.25% per side)

There are two universes of NSE large caps (19 and 20 names), tested over the
same years. To reproduce, run `python3 tools/research/percent_audit.py` (full
output: [`results/backtests/stage2_percent_audit.txt`](results/backtests/stage2_percent_audit.txt)).

| | U1 (383 trades) | U2 (355 trades) |
|---|---|---|
| Profit factor | 6.43 | 5.12 |
| Bootstrap 95% CI (seed 7) | 4.28 – 9.66 | 3.51 – 7.55 |
| PF without the top 1 / 3 / 5 trades | 5.43 / 4.67 / 4.20 | 4.63 / 4.01 / 3.73 |
| PF, first half → second half | 7.70 → 4.87 (−37%) | 6.30 → 3.55 (−44%) |
| Median / mean return per trade | +0.3% / +26.3% | −1.0% / +22.0% |
| Win rate | 50.7% | 48.5% |
| Mean hold, winners / losers | 321 / 86 days | 317 / 97 days |

The bar was registered before the first run (`tools/research/replicate_stage2.py`,
module docstring): pooled PF ≥ 1.5 on both universes, a CI lower bound above
1.0, and survival after removing the top 3 trades. Both universes cleared it
in rupees, and they still clear it in percent space.

**Portfolio** (10 equal slots across the 39 names, 1996-01-05 → 2026-07-10,
from `python3 tools/research/stage2_portfolio.py`): CAGR 25.3%, max drawdown
38.3%. One year carries the modern record. 2020 returned +147%. Complete
years 2013–2025 compound at 26.6%, and at 19.7% without 2020.

### Read these before any number above

These come from [`results/README.md`](results/README.md) §3.

- **No temporal out-of-sample test.** U1 and U2 are different stocks over the
  same years. That's a cross-sectional split, and nothing was held back in
  time.
- **Survivorship bias.** Both universes are today's large caps. Delisted and
  failed companies are missing, and trend systems gain the most from that.
- **Fills at the signal bar's own weekly close.** No future data is read, but
  you can't trade at a price you only see once the bar has closed. Live, the
  fill would be at the next open, so every return is optimistic by one gap.
- **Alphabetical portfolio slots.** When more than 10 names signal in the same
  week, slots fill in ticker order. That choice is arbitrary and untested.
- **No stops, and simple costs.** The only exit is the 30-week average.
  Slippage beyond 0.25% per side is not modelled.
- **Parameters not provably untuned.** The 52-week high, 30-week average and
  4-week slope are Weinstein's published values, chosen before testing. But
  nothing in the code can prove they weren't tuned.

## Rejection log

These ideas are closed, and none was re-tuned after it failed. The "Bar" column
gives the bar as written before the test; where none was written, it says so.

| # | Idea | Bar | Result | Where it's recorded |
|---|---|---|---|---|
| 1 | NIFTY intraday (5m/15m futures) | Positive expectancy at ≥ 1:2 reward-to-risk, i.e. PF > 1 | 5 entries × 3 exits × 2 timeframes. None reached PF 1.0. | [`docs/FINDINGS.md`](docs/FINDINGS.md) ¹ |
| 2 | Short side (mirror of the long swing system, on futures) | None written beforehand; compared with the long side (11 of 15 names profitable) | Profitable on 2 of 5 downtrending names, both weakly | [`docs/FINDINGS_STOCKS.md`](docs/FINDINGS_STOCKS.md) §2 ¹ |
| 3 | Runner and level-based exits | Level exit: adopt only if PF is consistently better than fixed 2R. Runner: none written. | The runner made results worse. Level exits raised the win rate but cut PF on most names, two of them below 1. | [`docs/FINDINGS_STOCKS.md`](docs/FINDINGS_STOCKS.md) §3–4 ¹ |
| 4 | RSI-2 dip buying | Most names PF > 1, aggregate PF ≥ 2, CI lower bound > 1, PF > 1 without the top 3 (`src/stock_swing_rsi2_dip.pine` header) | Missed the aggregate-PF bar. That run had a bug (the disaster stop was never armed). The header allows one clean re-test, and no re-test result is recorded. | Pine header ¹ |
| 5 | 52-week daily breakout, fixed 2R | Most names PF > 1, aggregate PF ≥ 1.5, CI lower bound > 1, PF > 1 without the top 3 (`src/stock_swing_52wk_breakout.pine` header) | Out-of-sample PF 1.41: a real edge, below the bar | `tools/research/replicate_52wk.py` ² |
| 6 | Pyramiding into Stage-2 winners | Must beat plain Stage-2 terminal equity on both universes | Roughly halved terminal wealth | `tools/research/replicate_stage2_pyramid.py` ² |
| 7 | NIFTY futures weekly trend | PF ≥ 1.5, and no forced liquidation over the history at the minimum capital | 15 trades in 19 years, CI 0.46–9.95, PF without the top 3: 0.38 | `tools/research/nifty_fut_trend.py` ² |

¹ Read off TradingView's Strategy Tester by hand. The trade lists aren't
committed yet, so these figures can't be re-derived from this repo.
² The script is committed, but its output isn't. The script fetches live
Yahoo data, so a re-run may drift. The figures are as recorded in
[`docs/MASTER_GUIDE.md`](docs/MASTER_GUIDE.md) §1.6.

## Known open issues

- **Equity reset per name.** The simulator still does it
  (`replicate_stage2.py:73`). The published figures are right only because
  they are recomputed in percent space.
- **Completed-week check uses the wall clock.** It compares against
  `pd.Timestamp.now()`, not the data (`tools/stage2_scan.py:84`,
  `replicate_stage2.py:48`, `stage2_portfolio.py:74`, `nifty_fut_trend.py:38`).
  Weekly bars are labelled by their Friday:
  - A scan run during Friday's session treats the still-forming week as
    complete.
  - The backtests keep the week labelled 2026-07-10, although the snapshot's
    last session is Thursday 2026-07-09. The code never checks the exchange
    calendar.
- **Arbitrary slot order.** Portfolio slots are allocated alphabetically.
- **No config file.** Parameters are module-level constants.
- **Weak eval statistics.** The fallacy-auditor eval set has 44 examples, so
  the single-pass and verified precision intervals overlap
  ([`results/README.md`](results/README.md) §4). The Ollama model isn't pinned
  by digest.

## Reproduce offline

```bash
pip install -r requirements.txt
pip install -e "./fallacy-auditor[dev]"
python3 tools/research/pin_data.py --verify     # the 39 hashes match MANIFEST.md
python3 tools/research/percent_audit.py         # the percent-space table above
python3 tools/research/stage2_portfolio.py      # the portfolio run and equity curve
cd fallacy-auditor && pytest -q                 # 82 offline tests (+1 opt-in live eval)
```

## Further reading

- [`results/README.md`](results/README.md): the figures, the withdrawals and the caveats. Start here.
- [`docs/STAGE2_BACKTEST_RECON.md`](docs/STAGE2_BACKTEST_RECON.md): the Stage-2 audit, with each finding marked fixed, disclosed or open.
- [`TRADING_SYSTEM_RECON.md`](TRADING_SYSTEM_RECON.md): a code-grounded audit of the whole repo, including what not to claim from it.
- [`docs/FINDINGS.md`](docs/FINDINGS.md): NIFTY intraday, a negative result.
- [`docs/FINDINGS_STOCKS.md`](docs/FINDINGS_STOCKS.md): daily swing tests (long side, short side, exits).
- [`docs/INTERROGATION_QUESTIONS.md`](docs/INTERROGATION_QUESTIONS.md): 28 hostile questions about this code, with no answers.
- [`fallacy-auditor/README.md`](fallacy-auditor/README.md): the auditor, its eval and its own failure.

## Layout

```
src/               Pine strategies. stock_stage2_trend_weekly.pine is the Stage-2 system;
                   the rest are tested or rejected research.
tools/             stage2_scan.py (the scanner), watchlists, trade journal
tools/research/    replication, portfolio and percent-audit scripts
results/           committed figures and their README
data_cache/        pinned price snapshot (parquet + SHA-256 manifest)
fallacy-auditor/   the auditor package (MIT)
docs/              findings, recon reports, question bank
```
