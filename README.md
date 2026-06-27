# Systematic Quantitative Research Pipeline

> **Signal Discovery → Strategy Construction → Validation → Deployment**

A structured, reproducible framework for discovering and validating statistically robust trading strategies — built from the ground up on research-first principles.

---

## Philosophy

Most systematic traders build backwards: pick an indicator, optimize it until the backtest looks good, then wonder why it breaks in live markets. This pipeline flips that process.

Signals originate from academic literature, market microstructure research, and empirical price action observation — not arbitrary indicator combinations. Every signal is stress-tested across market regimes before it touches a strategy. Every strategy survives three layers of validation before it ever sees live capital.

**Core principles:**

| Principle | What it means in practice |
|---|---|
| Research-First | Signals come from structured research — papers, anomalies, microstructure — not gut feel |
| Regime-Aware | Every signal is evaluated within specific market regimes, not pooled globally |
| Gate-Based Progression | Strategies only advance when metrics are robust across all layer tests |
| Modular & Reproducible | Each layer is independent but sequential; outputs are structured and version-controlled |
| Automation-First | Python handles all computation; human review is reserved for interpretation |
| Scalable | New signal sources, instruments, or timeframes can be added at any layer without redesign |

---

## Pipeline Overview

```
[Raw OHLC / Tick / Orderflow Data]
              ↓
[Layer 1: Signal Research]         →  Signal Profile Dossiers
              ↓
[Layer 2: Strategy Construction]   →  Candidate Strategy Library
              ↓
[Layer 3: Validation & Risk]       →  Deployable Strategy Reports
              ↓
[Forward Test / Live Deployment]
```

The pipeline has three sequential layers, each with defined inputs, processes, and structured outputs. A signal or strategy does not advance until it meets the criteria of its current layer.

---

## Layer 1 — Signal Research & Edge Discovery

**Goal:** Identify and quantify statistically or structurally genuine edges.

Before building any strategy, the first question is: *does this signal have any standalone edge at all?* Layer 1 exists entirely to answer that question rigorously.

### Step 1 — Idea Generation & Signal Formulation

Signal ideas are sourced from:

- **Academic literature** — momentum (Jegadeesh & Titman 1993), PEAD, ORB/gap studies, Order Flow Imbalance (OFI), intraday seasonality research
- **Market microstructure** — order flow imbalance, absorption patterns, liquidity sweeps, volume profile
- **Regime-driven anomalies** — volatility clustering, mean reversion in range-bound environments
- **Empirical observation** — session behavior (Asia/London/NY), overnight drift, gap statistics, day-of-week effects

Each idea is formalized into a **testable signal definition** with three components:
1. Entry condition (precise, unambiguous)
2. Directionality hypothesis (long bias, short bias, or symmetric)
3. Relevant regime context (when is this signal expected to work?)

### Step 2 — Regime Classification

Signals are never evaluated globally. Markets behave differently across regimes, and a signal that looks flat in aggregate may carry a strong edge in a specific sub-environment.

**Regime dimensions used:**

| Dimension | Method |
|---|---|
| Volatility | ATR-based classification (Low / Medium / High) |
| Trend vs. Range | ADX + market structure (HH/HL analysis) |
| Expansion vs. Compression | Bollinger Band Width, squeeze identification |
| Liquidity Context | Session classification (Asia, London, New York), event windows |

### Step 3 — Parameter Sensitivity Analysis

- Test signal parameters **within each regime**, not across the full dataset
- Identify **stable, robust parameter zones** — flat regions, not spiky peaks
- Detect sensitivity decay and performance degradation across instruments and timeframes

A signal that only performs well at one specific parameter value is not robust — it's overfit. The goal is parameter zones where performance degrades gradually, not cliffs.

### Step 4 — Statistical Event Study (SES)

For every signal event, measure forward return distributions:

- Average return after event (decay curves, holding periods)
- Win rate and directional drift by regime
- t-statistic, effect size, and statistical significance
- Failure modes and adverse regime behavior

The SES is the core evidence for whether a signal has genuine predictive content — not just in-sample backtest metrics.

### Step 5 — Layer 1 Validation

Before a signal advances, it must pass:

- **Out-of-sample testing** on held-out periods
- **Walk-forward optimization** to verify temporal stability
- **Monte Carlo robustness simulations**
- **Multi-instrument and multi-timeframe consistency checks**

A signal that only works on one instrument in one time period is noise. A signal that shows consistent behavior across instruments and time has a structural basis.

### Layer 1 Output

| Item | Details |
|---|---|
| **Deliverable** | Signal Profile Dossier |
| **Contents** | Tested parameters, raw edge metrics, regime-specific performance tables, SES plots |
| **Storage** | `results/layer1_signal_reports/` (CSV / JSON / PNG) |

---

## Layer 2 — Strategy Construction

**Goal:** Combine validated Layer 1 signals into coherent, multi-signal strategies with defined multi-timeframe logic, entry/exit rules, and regime filters.

No new signal research happens at this layer. Layer 2 only uses signals that have already survived Layer 1.

### Steps

**1. Role Assignment**

Each signal is given a specific function within the strategy:

| Role | Purpose |
|---|---|
| Primary Entry Trigger | Generates the trade candidate |
| Confirmation Signal | Must agree before entry is taken |
| Trend Filter (HTF) | Higher timeframe context gate |
| Volatility Filter | Regime suitability check |
| Exit Signal | Defines when edge has decayed |

**2. Parameter Selection**

Use only the robust parameter zones identified in Layer 1. No re-optimization at this stage — if you're adjusting parameters to make the strategy backtest look better, you're overfitting, not building.

**3. Logic Construction**

- AND/OR gating between signals
- Multi-timeframe alignment (HTF context + LTF entry)
- Regime-conditional execution (strategy only runs in regimes where signals are validated)

**4. Backtesting**

Metrics tracked for every candidate strategy:

| Metric | Minimum Threshold |
|---|---|
| Sharpe Ratio | > 1.0 (standalone); > 0.8 (portfolio component) |
| Max Drawdown | Defined per account risk parameters |
| Win Rate | Context-dependent (must align with R:R) |
| Signal Frequency | Sufficient sample size for statistical confidence |
| Expectancy | Positive across all evaluated regimes |

**5. Ranking & Filtering**

Only strategies with stable, interpretable edges advance to Layer 3. A strategy with a great Sharpe but no explainable reason for its edge does not advance.

### Layer 2 Output

| Item | Details |
|---|---|
| **Deliverable** | Candidate Strategy Library |
| **Contents** | Strategy definitions, parameter sets, MTF logic, performance metrics, equity curves |
| **Storage** | `results/layer2_strategy_reports/` |

---

## Layer 3 — Validation & Risk Assessment

**Goal:** Confirm that strategies generalize beyond in-sample data, survive realistic risk scenarios, and are ready for live deployment.

This is where most strategies die — and correctly so.

### Steps

**1. Monte Carlo Permutations**

Trade sequence shuffling to test whether performance is path-dependent. If shuffling trade order produces similar equity curves, the edge is in the individual trades. If performance collapses, the strategy is riding a lucky sequence.

**2. Monte Carlo Markov Chains**

Survival probability modeling under drawdown limits and account constraints. Key question: given realistic consecutive loss sequences, what is the probability of breaching a defined risk limit?

**3. Walk-Forward Optimization (WFO)**

- Anchored WFO: expanding in-sample window, fixed OOS window
- Rolling WFO: rolling in-sample window, fixed OOS window

Both are required. A strategy that only passes one form of WFO has not demonstrated temporal stability.

**4. Position Sizing Optimization**

- Volatility-adjusted sizing (ATR-based or realized vol-based)
- Account-level risk budgeting
- Multi-signal weighting for portfolio strategies

**5. Forward / Broker Test**

Validate that Python backtest logic produces results consistent with real broker execution data. Discrepancies here reveal fill assumptions, slippage modeling errors, or commission accounting issues that must be resolved before live deployment.

### Layer 3 Output

| Item | Details |
|---|---|
| **Deliverable** | Deployable Strategy Report |
| **Contents** | Risk-adjusted parameters, robustness scores, live-ready logic, deployable flag |
| **Storage** | `results/layer3_validation_reports/` |

---

## Report Formats

All outputs are structured for both programmatic consumption and human review:

- **Layer 1:** Signal parameters, Hit Rate, R:R, Failure Rate, regime-specific metrics, SES charts
- **Layer 2:** Strategy performance metrics, equity curves, drawdown analysis
- **Layer 3:** Robustness metrics (Monte Carlo, Markov, Walk-Forward), position sizing tables, deployable flag

File formats: `CSV` / `JSON` for data, `PNG` / `PDF` for plots. Optional automated Excel/Word summaries generated from Python for human review.

---

## Contact

**Zeel** — Aspiring Quantitative Researcher  
[LinkedIn](www.linkedin.com/in/zeel-kadvani-328512240)

---

*Built on the principle that edges come from understanding markets, not fitting parameters.*
