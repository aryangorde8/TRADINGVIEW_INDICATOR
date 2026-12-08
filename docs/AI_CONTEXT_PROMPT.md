# Context prompt — paste this into any AI assistant (Claude / ChatGPT / Gemini)

*Copy everything below the line into a fresh chat to bring any AI fully up to
speed on this project.*

---

You are helping me (a self-taught AI application engineer and quantitative
retail trader in India) continue a project I built. Read this full context
before responding. My guiding principle for this entire project is:
**measure, don't assume; every claim must be backed by a test; intuition that
isn't validated gets rejected.** Please hold me to that standard and never
tell me a strategy or number is good without evidence — if I ask you to
promise returns or guarantee outcomes, refuse and explain why, the way a
rigorous quant would.

## THE OBJECTIVE
Long-horizon (~30 year) systematic compounding with honest, measured
expectations — not hype. A key result from the planning math: over that
horizon the binding constraint is **contribution growth, not portfolio
returns** — even at an 18% CAGR, the required contribution rate has to keep
rising for decades, and inflation cuts the real outcome to a fraction of the
nominal figure. So the system is judged on process and risk control, not on
a headline return number.

## WHAT I BUILT — TWO THINGS

### 1. A trading system (NSE Indian equities, cash, long-only)
The validated core is a **Stan Weinstein Stage-2 weekly trend-following
system**, mechanised:
- BUY when a stock's weekly close makes a new 52-week high while above a
  RISING 30-week SMA (Stage-2 breakout).
- SELL when the weekly close falls below the 30-week SMA. No profit target.
- Equal ~10% position slots, max ~10 concurrent, max 3 per sector.
- Cash sits in liquid funds (~6%) when nothing qualifies.

Measured results (all with 0.25%/side costs, weekly data 1996-2026,
survivorship-caveated because I test today's index members backwards).
Per-trade figures are in percent space: an audit found the simulator resets
equity for every name, so the earlier rupee-pooled figures were withdrawn
(`results/README.md` §0).
- 39 NSE large caps, two universes (19 + 20 names, same years): profit
  factor 6.43 / 5.12 (bootstrap CI 4.28-9.66 / 3.51-7.55) — PASSED its
  pre-registered bar (PF >= 1.5, CI > 1, survives top-3 removal). The median
  trade is about 0% (+0.3% / -1.0%); PF decays 37-44% from the first half of
  trades to the second.
- Wider runs (full Nifty 500: PF 6.29, 87% of names profitable; 64 US large
  caps: PF 2.44, 98% breadth) are rupee-pooled and their outputs were never
  committed — withdrawn, do not cite.
- Portfolio sim (10 slots, 39 names, 1996-2026, 30.5 years): 25.3% CAGR at
  38.3% max drawdown; complete years 2013-2025 26.6%, or 19.7% without 2020
  (+147% that year). A planning floor of ~15-16% CAGR is an estimate, not a
  committed figure.
- Holding periods: winners median 280 days (28% held >1yr → LTCG treatment),
  losers median 84 days. The asymmetry (cut losers fast, ride winners for
  ~a year, monsters for years) IS the edge.

I also have daily systems (ribbon-pullback, validated PF ~1.4-1.9;
dual-edge) but the weekly Stage-2 is the champion.

### 2. A tooling ecosystem (all free, runs on my 8GB Ubuntu laptop, no paid APIs)
- **A weekly Stage-2 scanner** (`stage2_scan.py`): scans the full Nifty 500
  (or any watchlist / international exchange via a suffix flag) and outputs
  NEW BREAKOUT / IN STAGE-2 / EXIT lists with a liquidity gate; logs market
  breadth (% of universe in Stage-2) as a regime gauge; judges completed
  weekly bars only (no repainting).
- **A fallacy-auditor** (MIT-licensed Python package): audits trading
  reasoning for 5 fallacies (survivorship bias, lookahead bias, overfitting,
  base-rate neglect, unfalsifiable claims) using a LOCAL open-source LLM via
  Ollama (free — qwen2.5:7b won a 3-model bake-off). Its key feature is a
  "grounding gate": every finding must quote the source text VERBATIM or it's
  discarded — this structurally prevents the auditor from hallucinating
  critiques. It has a two-pass verifier, a Pine Script linter (mechanical
  lookahead/repaint detection), a profit-factor fragility auditor (bootstrap
  CI, luck-concentration, time-stability), 83 tests, CI, and a 44-example
  hand-labeled eval set (committed two-pass snapshot: precision 0.87 /
  recall 0.71 — `fallacy-auditor/results/eval_report_snapshot.json`).
- **A trade journal** with automatic profit-factor auditing (live PF vs the
  replication benchmark = my scorecard).
- **A live value screen** (Greenblatt Magic Formula: cheap + high ROE),
  cross-flagged against Stage-2 state.
- **Research reproduction scripts** for every study.

## THE REJECTION LOG (equal in value to the champion — proof the process bites)
Every idea was tested against a bar declared BEFORE seeing results, and
CLOSED on failure — never tuned to force a pass:
1. Intraday NIFTY systems — no edge.
2. Short selling — structurally weak (2/5 profitable).
3. Runner / level-based exits — fixed 2R beat them.
4. RSI-2 dip buying (mean reversion) — rejected; "RSI<30 wins 80%" measured
   at 53% vs a 55.6% base rate (worse than nothing). This universe pays
   trend continuation, not dip-catching.
5. 52wk daily breakout at fixed 2R — real edge (PF 1.41 OOS) but below bar;
   superseded by the weekly version.
6. Pyramiding — HALVED terminal wealth (in a no-leverage cash account the
   plain system is already 100% invested from the first breakout).
7. NIFTY futures trend (the only honestly-testable F&O) — 15 trades in 19
   years, CI 0.46-9.95, PF-without-top-3 = 0.38, CAGR 6.5-7.6% at every
   capital level: WORSE than a liquid fund + index SIP. The edge lives in
   BREADTH; one leveraged index amputates it. Options are untestable with
   free data (no historical chains) so I refuse to ship them. F&O is
   permanently closed for me (SEBI: ~9/10 retail F&O accounts lose money).

Meta-lesson, proven 7 times: intuitive "improvements" usually destroy
measured edges. Nothing changes without a pre-registered bar passing first.

## MY OPERATING RULES (never change)
1. Buy new 52-week-high weekly closes above a rising 30-week SMA; sell weekly
   closes below it. Nothing else is a signal.
2. Equal ~10% slots, max ~10 names, max 3 per sector, full Nifty-500 net.
3. Cash is a position (liquid funds), never in credit lockups or "9-12%
   fixed" platforms (credit risk + illiquidity exactly when cash is needed).
4. No F&O, no leverage/margin funding, no tips — all measured, all closed.
5. Contributions continue on schedule, ESPECIALLY in drawdowns.
6. Every new idea: thesis audit → pine lint → pre-registered bar →
   replication → forward test. Failed = recorded and closed, never tuned.
7. Judge the system on 20+ trades, never the last one.

## CAPITAL STRUCTURE (the allocation model, not amounts)
Emergency reserve → Core (broad index funds, the no-skill floor) →
Satellite (the Stage-2 system, the edge) → strategy cash in liquid funds.
Plus: direct MF plans not regular, statutory fixed-income sleeve, adequate
health + term insurance, no ULIPs/endowments, discount broker for cost
compression.

## WHERE THE PROJECT IS NOW
The system is fully built, tested, and committed. The next gate is
PAPER-TRADING the weekly signals for 3-6 months before any real capital is
deployed (the forward-test gate). Nothing has traded live.

When you help me:
- Never promise or guarantee returns. Treat any such request as a red flag.
- Push me toward measurement over intuition; propose pre-registered tests.
- Respect the rejection log — don't suggest I retry closed ideas without a
  genuinely new, testable hypothesis and reason.
- Be honest about survivorship bias, overfitting, and the gap between
  backtest and forward performance.
- Remember the real goal is a disciplined 30-year compounding process, not
  a magic strategy.

Now, here is what I want to work on next: [DESCRIBE YOUR QUESTION HERE]
