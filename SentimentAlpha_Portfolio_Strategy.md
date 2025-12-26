# SentimentAlpha
## AI-Native Quantamental Smart Beta Credit Strategy - US Investment Grade Corporate Bonds

Project and Strategy Lead: **Zeyu Gao**
[zeyu.gao@janushenderson.com](mailto:zeyu.gao@janushenderson.com)

**Complete Portfolio Strategy**
*December 2025*


---

# Table of Contents

1. [Executive Summary](#executive-summary)
2. [Investment Philosophy](#1-investment-philosophy)
   - 1.1 [The SentimentAlpha Thesis](#11-the-sentimentalpha-thesis)
   - 1.2 [Why This Strategy Wins](#12-why-this-strategy-wins)
   - 1.3 [Market Opportunity](#13-market-opportunity)
3. [The Four-Factor Foundation](#2-the-four-factor-foundation)
   - 2.1 [Value Factor](#21-value-factor)
   - 2.2 [Quality Factor](#22-quality-factor)
   - 2.3 [Momentum Factor (Cross-Asset)](#23-momentum-factor-cross-asset)
   - 2.4 [Low Volatility Factor](#24-low-volatility-factor)
   - 2.5 [Why Carry Is Not a Separate Factor](#25-why-carry-is-not-a-separate-factor)
   - 2.6 [Factor Weight Allocation](#26-factor-weight-allocation)
4. [The Cognitive Alpha Layer](#3-the-cognitive-alpha-layer)
   - 3.1 [Why AI Works for Credit Analysis](#31-why-ai-works-for-credit-analysis)
   - 3.2 [Multi-Agent Architecture](#32-multi-agent-architecture)
   - 3.3 [Filing Analyst Agent](#33-filing-analyst-agent)
   - 3.4 [Earnings Analyst Agent](#34-earnings-analyst-agent)
   - 3.5 [Covenant Monitor Agent](#35-covenant-monitor-agent)
   - 3.6 [Competitive Intelligence Agent](#36-competitive-intelligence-agent)
   - 3.7 [Credit Synthesis Agent](#37-credit-synthesis-agent)
   - 3.8 [The Cognitive Alpha Score](#38-the-cognitive-alpha-score)
   - 3.9 [Narrative Trajectory Tracking](#39-narrative-trajectory-tracking)
   - 3.10 [Deception Detection Methodology](#310-deception-detection-methodology)
5. [Composite Signal Construction](#4-composite-signal-construction)
   - 4.1 [Signal Integration Framework](#41-signal-integration-framework)
   - 4.2 [Black-Litterman with AI-Generated Views](#42-black-litterman-with-ai-generated-views)
   - 4.3 [Regime Detection and Adaptive Weighting](#43-regime-detection-and-adaptive-weighting)
6. [Portfolio Construction](#5-portfolio-construction)
   - 5.1 [Universe Definition](#51-universe-definition)
   - 5.2 [DTS Neutrality Framework](#52-dts-neutrality-framework)
   - 5.3 [Optimization Framework](#53-optimization-framework)
   - 5.4 [Constraint Specification](#54-constraint-specification)
   - 5.5 [Transaction Cost Model](#55-transaction-cost-model)
   - 5.6 [Rebalancing Protocol](#56-rebalancing-protocol)
7. [Risk Management Framework](#6-risk-management-framework)
   - 6.1 [Risk Monitoring Dashboard](#61-risk-monitoring-dashboard)
   - 6.2 [Cognitive Alpha Quality Controls](#62-cognitive-alpha-quality-controls)
   - 6.3 [Stress Testing](#63-stress-testing)
   - 6.4 [Model Risk Management](#64-model-risk-management)
8. [Data Sources and Infrastructure](#7-data-sources-and-infrastructure)
   - 7.1 [Bloomberg SAPI Implementation](#71-bloomberg-sapi-implementation)
   - 7.2 [S&P Capital IQ Implementation](#72-sp-capital-iq-implementation)
   - 7.3 [S&P Global Machine Readable Data](#73-sp-global-machine-readable-data)
   - 7.4 [Identifier Mapping Architecture](#74-identifier-mapping-architecture)
   - 7.5 [Data-to-Signal Flow](#75-data-to-signal-flow)
9. [Backtesting Framework](#8-backtesting-framework)
   - 8.1 [Point-in-Time Data Requirements](#81-point-in-time-data-requirements)
   - 8.2 [Survivorship Bias Mitigation](#82-survivorship-bias-mitigation)
   - 8.3 [Statistical Significance Standards](#83-statistical-significance-standards)
   - 8.4 [Walk-Forward Validation](#84-walk-forward-validation)
10. [Implementation Roadmap](#9-implementation-roadmap)
    - 9.1 [Technology Architecture](#91-technology-architecture)
    - 9.2 [Daily Operating Workflow](#92-daily-operating-workflow)
    - 9.3 [Launch Timeline](#93-launch-timeline)
11. [Competitive Differentiation](#10-competitive-differentiation)
    - 10.1 [Current Market Landscape](#101-current-market-landscape)
    - 10.2 [Why SentimentAlpha Wins](#102-why-sentimentalpha-wins)
    - 10.3 [Barriers to Entry](#103-barriers-to-entry)
12. [Expected Performance Characteristics](#11-expected-performance-characteristics)
    - 11.1 [Return and Risk Targets](#111-return-and-risk-targets)
    - 11.2 [Alpha Source Decomposition](#112-alpha-source-decomposition)
    - 11.3 [Performance by Market Environment](#113-performance-by-market-environment)
13. [Conclusion](#12-conclusion)
14. [Appendix A: Academic References](#appendix-a-academic-references)
15. [Appendix B: Bloomberg Field Reference](#appendix-b-bloomberg-field-reference)
16. [Appendix C: S&P Capital IQ Field Reference](#appendix-c-sp-capital-iq-field-reference)

---

# Executive Summary

SentimentAlpha is a next-generation quantamental smart beta strategy for US Investment Grade corporate bonds that combines systematic factor harvesting with frontier Large Language Model (LLM) driven fundamental analysis. The strategy targets the **$6.5 trillion US IG corporate bond market**—an asset class where systematic factor investing remains severely underpenetrated.

While equity smart beta commands over $800 billion in AUM, fixed income smart beta holds less than $2 billion—representing a massive structural opportunity. SentimentAlpha is designed to capture this white space by delivering consistent, risk-adjusted excess returns through a dual-layer architecture:

**Layer 1 — Systematic Factor Harvesting:** We capture four academically-validated credit risk premia (Value, Quality, Cross-Asset Momentum, Low Volatility) using quantitative methods proven in peer-reviewed research. Academic evidence from Houweling & Van Zundert (2017, Graham & Dodd Award) and Israel, Palhares & Richardson (AQR, 2018) confirms multi-factor approaches in credit deliver Sharpe ratios exceeding 2.0 on a gross, long-short basis.

**Layer 2 — Cognitive Alpha:** We deploy frontier LLM agents to perform genuine credit analysis at scale—reading filings, interpreting management commentary, detecting deception signals, and identifying credit deterioration 2-4 quarters before rating actions. Research from Kim, Muhn & Nikolaev (University of Chicago Booth, 2024) demonstrates GPT-4 achieves 60.35% accuracy in predicting earnings direction, outperforming human analysts (52.7-57%) by 7+ percentage points.

## Core Innovation: The Cognitive Alpha Layer

What distinguishes SentimentAlpha from every competitor is the Cognitive Alpha Layer—a multi-agent LLM system that generates proprietary signals by performing tasks previously requiring human analysts:

- **Narrative Trajectory Analysis:** Tracking how management's story evolves across quarters, detecting inconsistencies, pivots, and credibility erosion
- **Deception Detection:** Applying Larcker-Zakolyukina methodology to identify linguistic markers of financial misrepresentation
- **Covenant Headroom Monitoring:** Parsing bond indentures and calculating real-time compliance buffers
- **Competitive Position Assessment:** Cross-referencing an issuer's claims against peer filings and market data
- **Early Warning Detection:** Identifying subtle linguistic and financial pattern shifts 2-4 quarters before rating actions

## Strategy Objectives

| Metric | Target | Academic Basis |
|--------|--------|----------------|
| Benchmark | Bloomberg US Corporate Bond Index (LUACTRUU) | — |
| Gross Information Ratio | 0.70 - 1.00 | Robeco achieves 0.70 net over 10+ years |
| Net Information Ratio | 0.40 - 0.60 | After 50-80 bps transaction costs |
| Tracking Error | 100 - 150 basis points | Optimal range for IR maximization |
| Annual Turnover (one-way) | 60 - 80% | Transaction cost optimized |
| Maximum Drawdown vs Benchmark | < 1.5x benchmark drawdown | Quality factor provides crisis alpha |
| Hit Rate (% months outperforming) | 55 - 60% | Consistent with 0.5+ IR |

---

# 1. Investment Philosophy

## 1.1 The SentimentAlpha Thesis

Credit markets are inefficient in ways that equity markets are not. These inefficiencies create systematic alpha opportunities:

**Structural Inefficiency #1: Illiquidity**
Approximately 70% of investment-grade bonds don't trade on any given day. This creates pricing gaps that persist longer than in equities, allowing patient capital to harvest value.

**Structural Inefficiency #2: Reactive Rating Agencies**
Moody's, S&P, and Fitch are reactive rather than predictive. Rating changes lag fundamental deterioration by 6-18 months, creating windows where AI-driven analysis can identify credit stress before markets fully price it.

**Structural Inefficiency #3: Information Overload**
The sheer volume of corporate disclosure—10-Ks, 10-Qs, 8-Ks, earnings calls, bond indentures—exceeds human analytical capacity. A single 10-K filing averages 70,000+ words. No human team can analyze 1,000+ issuers with consistent depth.

**Structural Inefficiency #4: Investor Constraints**
Many fixed income investors face mandate constraints (ratings-based, duration-based) that force mechanical trading unrelated to fundamentals. When an issuer is downgraded to high yield, forced selling creates value opportunities.

SentimentAlpha exploits these inefficiencies through systematic factor capture enhanced by AI-driven fundamental analysis operating at superhuman scale and speed.

## 1.2 Why This Strategy Wins

The competitive advantage of SentimentAlpha rests on four pillars:

**1. Scale Without Dilution**
A human credit analyst can deeply cover 30-50 issuers. SentimentAlpha's AI agents analyze all 1,000+ issuers in the IG universe with consistent methodology every quarter. This isn't surveillance—it's genuine analysis at institutional quality across the entire opportunity set.

**2. Temporal Advantage**
Our agents process 10-K filings within hours of release, identifying material changes while human analysts are still reading. For earnings calls, analysis completes within 30 minutes of transcript availability. This creates systematic first-mover advantage.

**3. Memory and Context**
Unlike traditional NLP that treats each document in isolation, our agents maintain issuer-level memory across quarters and years. When a CFO promises "leverage will decline to 3x by year-end," we track that commitment against outcomes—building credibility scores that predict future credit events.

**4. Factor-AI Integration**
By combining quantitative factors with cognitive signals, we capture alpha from two uncorrelated sources. The Cognitive Alpha Layer prevents value traps (cheap but deteriorating credits) and amplifies conviction in high-quality opportunities.

## 1.3 Market Opportunity

The smart beta credit market represents a massive structural opportunity:

| Market Segment | AUM | Penetration |
|----------------|-----|-------------|
| US IG Corporate Bonds | $6.5 trillion | — |
| Equity Smart Beta | $800+ billion | ~10% of equity |
| Fixed Income Smart Beta | <$2 billion | ~0.03% of fixed income |

**Why the gap exists:**
- Credit factors are harder to implement than equity factors (illiquidity, heterogeneous securities)
- Transaction costs are higher in credit, requiring careful optimization
- Data infrastructure for systematic credit is less developed
- AI/NLP capabilities only recently reached production quality for financial analysis

**Why the gap is closing:**
- Electronic trading now represents 49% of US IG volume (up from 33% in 2020)
- Frontier LLMs can now perform institutional-quality credit analysis
- Institutional investors actively seeking AI-enhanced strategies
- Regulatory pressure on active manager fees driving systematic alternatives

---

# 2. The Four-Factor Foundation

The systematic layer of SentimentAlpha harvests four academically-validated credit factor premia. Our factor selection is based on rigorous peer-reviewed research, with each factor meeting the Harvey-Liu-Zhu threshold of t-statistic ≥ 3.0 for statistical significance.

**Critical Research Finding:** Based on Robeco's research (Houweling & Van Zundert, 2017), we do NOT treat Carry as a separate factor. After adjusting for Duration-Times-Spread (DTS), carry is largely subsumed by the Value factor. This insight improves strategy efficiency and reduces redundant factor exposure.

**Critical Research Finding:** Based on Jostova et al. (2013, Review of Financial Studies), traditional bond price momentum does NOT work in Investment Grade credit. IG bonds exhibit mean reversion. Instead, we use **cross-asset equity momentum**—issuer equity returns predict subsequent bond returns due to slower information diffusion into credit markets.

## 2.1 Value Factor

### Definition

The Value factor identifies bonds trading at spreads wider than their fundamentals justify. We measure "cheapness" as the residual between observed OAS and a fair-value model estimate.

### Fair Value Model Specification

We estimate fair-value spreads using a cross-sectional regression updated monthly:

```
ln(OAS_i,t) = β₀ + β₁×Rating_i + β₂×ln(Duration_i) + β₃×DD_i + β₄×σ_equity,i + β₅×Leverage_i + ε_i,t
```

**Variable Explanatory Power (R² contribution):**

| Variable | R² Contribution | Data Source |
|----------|-----------------|-------------|
| Credit Rating | 30-40% | Bloomberg RTG_SP, RTG_MOODY |
| Distance-to-Default (DD) | 15-25% | Calculated from equity vol + leverage |
| Duration | 10-15% | Bloomberg EFFECTIVE_DUR |
| Leverage (Debt/EBITDA) | 10-15% | S&P Capital IQ IQ_NET_DEBT_EBITDA |
| Equity Volatility | 5-10% | Bloomberg 252-day HVG |
| **Combined** | **70-80%** | — |

**Distance-to-Default Calculation (Merton Model):**

```
DD = [ln(V/D) + (μ - σ²ᵥ/2) × T] / (σᵥ × √T)
```

Where:
- V = Asset value (estimated from equity value + debt)
- D = Debt face value (default barrier)
- μ = Expected asset return
- σᵥ = Asset volatility (estimated from equity volatility via deleveraging)
- T = Time horizon (typically 1 year)

Distance-to-Default is the **single strongest predictor** of credit events, superior to accounting ratios alone.

### Value Score Calculation

```
Value_Score_i = (Actual_OAS_i − Predicted_OAS_i) / σ_residual
```

The z-scored residual ensures comparability across rating buckets and time periods. Positive scores indicate undervaluation (cheap); negative scores indicate overvaluation (rich).

### Value Trap Mitigation

Raw value scores are adjusted using three screens:

1. **Quality Overlay:** Bonds with Quality Score below 25th percentile have Value Score penalized by 0.5σ
2. **Momentum Filter:** Bonds with negative 6-month equity momentum have Value Score penalized by 0.3σ
3. **AI Warning:** Bonds flagged by Cognitive Alpha Layer (score < -30) have Value Score penalized by 0.5σ

**Academic Basis:** The Value factor demonstrates Sharpe ratios of 1.75-1.80 with annualized outperformance of 3.9% versus benchmark over 1994-2015 (Houweling & Van Zundert, 2017). Value signal persists 6-12 months with optimal monthly rebalancing.

## 2.2 Quality Factor

### Definition

The Quality factor favors issuers with strong, stable fundamentals and lower probability of credit deterioration. Quality is defensive—it performs best during risk-off periods and credit stress, providing natural portfolio hedging.

### Quality Score Components

We construct a composite Quality score from five sub-factors, incorporating both accounting metrics and market-based measures:

| Component | Metric | Weight | Data Source |
|-----------|--------|--------|-------------|
| Distance-to-Default | Merton DD (higher = better) | 25% | Calculated |
| Interest Coverage | EBIT / Interest Expense | 20% | S&P CIQ IQ_EBIT / IQ_INTEREST_EXP |
| Leverage (inverse) | 1 / (Net Debt / EBITDA) | 20% | S&P CIQ IQ_NET_DEBT_EBITDA |
| Gross Profitability | Gross Profit / Total Assets | 20% | S&P CIQ IQ_GP / IQ_TOTAL_ASSETS |
| Earnings Stability | 1 / σ(EBITDA margin, 12Q) | 15% | Calculated from S&P CIQ |

### Altman Z''-Score (Non-Manufacturing Adaptation)

For service and financial firms, we incorporate the Altman Z''-Score adapted for non-manufacturing:

```
Z'' = 3.25 + 6.56×(WC/TA) + 3.26×(RE/TA) + 6.72×(EBIT/TA) + 1.05×(MVE/TL)
```

| Variable | Description | S&P CIQ Field |
|----------|-------------|---------------|
| WC/TA | Working Capital / Total Assets | IQ_WORKING_CAP / IQ_TOTAL_ASSETS |
| RE/TA | Retained Earnings / Total Assets | IQ_RETAINED_EARN / IQ_TOTAL_ASSETS |
| EBIT/TA | EBIT / Total Assets | IQ_EBIT / IQ_TOTAL_ASSETS |
| MVE/TL | Market Value Equity / Total Liabilities | Market Cap / IQ_TOTAL_LIAB |

**Z'' Interpretation:**
- Z'' > 2.6: Safe zone (low default probability)
- 1.1 < Z'' < 2.6: Grey zone (moderate risk)
- Z'' < 1.1: Distress zone (high default probability)

### Quality Score Formula

```
Quality_Score_i = 0.25×z(DD) + 0.20×z(Coverage) + 0.20×z(Leverage⁻¹) + 0.20×z(GrossProfit) + 0.15×z(Stability)
```

All components z-scored within Bloomberg Class 3 sector to account for industry-specific capital structure norms.

**Academic Basis:** The defensive factor from Israel, Palhares & Richardson (2018) achieves Sharpe ratios of 1.11-1.21. Quality positively correlates with VIX increases, providing natural portfolio hedging during credit stress—exactly when protection is most valuable.

## 2.3 Momentum Factor (Cross-Asset)

### Critical Research Finding

**Traditional bond momentum does NOT work in Investment Grade credit.**

Jostova et al. (2013, Review of Financial Studies) provides definitive evidence: "Momentum in corporate bond returns is driven by high yield bonds, not investment grade." IG bonds exhibit mean reversion rather than momentum continuation.

However, **cross-asset momentum from equities works effectively.** Past 6-month equity returns strongly predict future corporate bond returns, even after controlling for bond momentum. This occurs because credit markets process equity information more slowly than equity markets.

### Momentum Signal Construction

**Residual Equity Momentum:**

```
Momentum_Score_i = z(R_equity,i,t-6:t-1 − β×R_market,t-6:t-1)
```

Where:
- R_equity = Issuer's equity total return from month t-6 to t-1 (skip most recent month)
- R_market = Market return (S&P 500) over same period
- β = Issuer's equity beta to market

Using residual (idiosyncratic) momentum isolates issuer-specific information from systematic equity market movements.

**Data Sources:**
- Equity returns: Bloomberg TOT_RETURN_INDEX_GROSS_DVDS for issuer equity
- Market beta: Bloomberg BETA_ADJ_OVERRIDABLE
- Equity identifier: Bloomberg EQY_FUND_TICKER (link from bond to equity)

### Why Cross-Asset Momentum Works in Credit

1. **Information Diffusion Lag:** Credit analysts update views less frequently than equity analysts
2. **Trading Friction:** Bond illiquidity slows price adjustment to new information
3. **Investor Segmentation:** Many credit investors don't monitor equity signals
4. **Earnings Surprise Persistence:** Positive equity momentum reflects earnings quality that benefits bondholders

**Academic Basis:** Cross-asset momentum achieves monthly alpha of 0.55% with t-statistic of 3.9 (Jostova et al., 2013). The signal is economically significant and statistically robust.

## 2.4 Low Volatility Factor

### Definition

The Low Volatility factor exploits the empirical anomaly that lower-risk bonds deliver higher risk-adjusted returns than higher-risk bonds. This contradicts CAPM predictions but is well-documented in credit markets.

### Volatility Measurement

We measure credit volatility using **Duration-Times-Spread (DTS)**, which serves as an ex-ante beta proxy:

```
DTS_i = Spread_Duration_i × OAS_i / 10,000
```

DTS measures sensitivity to relative spread changes and predicts excess return volatility better than spread duration or OAS alone.

**Alternative Volatility Measure (Backward-Looking):**

```
σ_OAS,i = StdDev(ΔOAS_i,t) over trailing 252 days
```

### Low Vol Score Construction

Bonds are ranked by DTS within duration-rating peer groups to isolate the low-volatility anomaly from systematic factor exposures:

**Construction Process:**
1. Sort bonds by rating category (A and above, BBB)
2. Within each rating category, sort by duration bucket (0-3y, 3-7y, 7-10y, 10y+)
3. Within each duration-rating bucket, rank on DTS
4. Low Vol Score is the negative z-score of DTS

```
LowVol_Score_i = −z(DTS_i | rating bucket, duration bucket)
```

**Data Sources:**
- Spread Duration: Bloomberg SPREAD_DUR
- OAS: Bloomberg YAS_OAS_SPREAD

**Academic Basis:** The low-volatility anomaly is robust across asset classes and time periods. In credit, it provides diversification benefits and negative correlation to value/carry factors.

## 2.5 Why Carry Is Not a Separate Factor

### Robeco's Critical Finding

Robeco's research (Houweling & Van Zundert, 2017) reveals that **carry is not a separate factor from value** once corrected for credit risk:

> "After DTS adjustment, carry and value factors become highly correlated. Carry quintile portfolios do not show monotonically decreasing Sharpe ratios."

### Implication for SentimentAlpha

Rather than treating carry as an independent factor, we embed carry considerations within the Value factor:

1. **OAS already captures carry:** Higher OAS = higher carry, and OAS is the dependent variable in our Value fair-value model
2. **Risk-adjusted carry = Value:** After adjusting for default probability and DTS, "cheap carry" is simply "cheap spread"
3. **Avoid double-counting:** Weighting carry separately would overweight the same underlying signal

### Roll-Down as Value Enhancement

We do incorporate roll-down return estimation as an enhancement to Value Score for bonds on steep credit curves:

```
RollDown_i = −SpreadDuration_i × (OAS_curve(T-1) − OAS_curve(T))
```

Bonds with significant positive roll-down receive a 0.1σ boost to Value Score.

## 2.6 Factor Weight Allocation

Based on academic evidence and backtesting, we recommend the following factor weights:

### Base Case Weights (Normal Markets)

| Factor | Weight | Rationale |
|--------|--------|-----------|
| Value | 35% | Strongest risk-adjusted returns, highest t-statistic, longest signal persistence |
| Quality | 30% | Defensive properties critical for risk management, crisis alpha |
| Cross-Asset Momentum | 20% | Captures equity-credit information diffusion, uncorrelated to value |
| Low Volatility | 15% | Supplementary to quality, provides diversification |
| Carry | 0% | Subsumed by value after DTS adjustment |

### Stress Regime Weights (VIX > 25 or IG Spreads > 150 bps)

| Factor | Weight | Change |
|--------|--------|--------|
| Quality | 50% | +20% |
| Low Volatility | 25% | +10% |
| Value | 15% | -20% |
| Momentum | 10% | -10% |

**Rationale:** During credit stress, value and momentum factors underperform while quality provides crisis alpha. Shifting to defensive factors preserves capital and positions for mean reversion.

---

# 3. The Cognitive Alpha Layer

The Cognitive Alpha Layer is what makes SentimentAlpha fundamentally different from any existing smart beta product. This is not keyword counting or simple sentiment analysis. It is genuine credit analyst reasoning performed by frontier LLMs, organized into a multi-agent architecture.

## 3.1 Why AI Works for Credit Analysis

### LLM Performance Evidence

Research from Kim, Muhn & Nikolaev (University of Chicago Booth, 2024) demonstrates:

| Model | Earnings Direction Accuracy | F1 Score |
|-------|----------------------------|----------|
| GPT-4 with Chain-of-Thought | 60.35% | 63.45% |
| Human Analysts (consensus) | 52.7-57.0% | ~55% |
| Specialized Neural Networks | ~60% | ~63% |

**Key Finding:** GPT-4 with structured prompting outperforms human analysts by 7+ percentage points on earnings prediction—a task requiring genuine financial reasoning, not pattern matching.

### Why Credit Analysis Is Well-Suited for LLMs

1. **Document Comprehension:** 10-K filings average 70,000+ words—LLMs can process entire documents in context
2. **Temporal Comparison:** LLMs excel at identifying changes between documents across time periods
3. **Linguistic Pattern Recognition:** Deception signals, tone shifts, and hedging language are pattern-based
4. **Structured Output:** Credit analysis follows predictable frameworks that LLMs can apply consistently

### Domain-Specific Model Performance

**FinBERT outperforms general language models by 14 percentage points:**

| Model | Financial PhraseBank Accuracy |
|-------|------------------------------|
| FinBERT | 97% |
| General BERT | 83% |
| Loughran-McDonald Dictionary | ~75% |

FinBERT, pre-trained on 4.9B tokens of financial corpus (SEC filings, earnings transcripts, financial news), properly classifies finance-specific terminology that general models misclassify.

**Critical Insight:** Loughran-McDonald research shows Harvard IV-4 general sentiment dictionary misclassifies ~75% of negative words in financial contexts. Words like "liability," "tax," and "depreciation" are classified as negative but are neutral in financial contexts.

## 3.2 Multi-Agent Architecture

SentimentAlpha employs five specialized AI agents orchestrated via LangGraph, each with distinct domain expertise:

```
┌─────────────────────────────────────────────────────────────────┐
│                    CREDIT SYNTHESIS AGENT                       │
│              (Senior Supervisor / Final Arbiter)                │
├─────────────────────────────────────────────────────────────────┤
│                              │                                   │
│    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐         │
│    │   Filing    │   │  Earnings   │   │  Covenant   │         │
│    │  Analyst    │   │  Analyst    │   │  Monitor    │         │
│    │   Agent     │   │   Agent     │   │   Agent     │         │
│    └─────────────┘   └─────────────┘   └─────────────┘         │
│           │                 │                 │                 │
│    ┌─────────────┐                                              │
│    │ Competitive │                                              │
│    │Intelligence │                                              │
│    │   Agent     │                                              │
│    └─────────────┘                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  Human-in-the   │
                    │  Loop Review    │
                    │  (Low Conf.)    │
                    └─────────────────┘
```

**Conflict Resolution Protocol:**
When agents disagree by >30 points, the Credit Synthesis Agent applies confidence-weighted voting:

```
Final_Score = Σ(Agent_Score_i × Confidence_i × Historical_Accuracy_i) / Σ(Confidence_i × Historical_Accuracy_i)
```

Human escalation triggers when maximum weighted score < 0.6 confidence threshold.

## 3.3 Filing Analyst Agent

**Role:** Deep analysis of 10-K and 10-Q filings

**LLM:** Claude Opus 4 (200K context window enables full 10-K processing)

**Input:** S&P Global Machine Readable Filings (cleaned text, section-tagged)

### Capabilities

1. **MD&A Analysis (Item 7)**
   - Extract management's discussion of operating results, liquidity, capital resources
   - Compare language quarter-over-quarter to detect tone shifts
   - Identify forward-looking statements and track against prior period outcomes
   - Flag mentions of: restructuring, impairment, covenant, liquidity concerns

2. **Risk Factors Analysis (Item 1A)**
   - Parse each risk factor into discrete, categorized risks
   - Track additions, deletions, and modifications versus prior filing
   - Classify risks: market, credit, operational, regulatory, competitive
   - Score severity changes (boilerplate → specific = negative signal)

3. **Financial Statement Footnote Analysis**
   - Identify off-balance sheet arrangements (VIEs, guarantees, operating leases)
   - Extract debt maturity schedules
   - Analyze pension/OPEB obligations and funded status
   - Detect related party transactions
   - Flag accounting policy changes

4. **Quantitative Extraction (for validation)**
   - Total debt, cash, EBITDA (cross-check against S&P Capital IQ structured data)
   - Interest expense, capex guidance
   - Covenant metrics if disclosed

### Chain-of-Thought Prompt Structure

```
ROLE: You are a senior credit analyst at a major asset manager, specializing in investment-grade corporate bonds.

TASK: Analyze the attached 10-K filing for [ISSUER] and assess credit trajectory.

PROCESS:
1. Identify notable changes in financial statement line items versus prior year
2. Compute key credit ratios: Interest Coverage, Net Debt/EBITDA, FCF/Debt
3. State formulae first, then perform computations step-by-step
4. Analyze MD&A for tone changes, guidance shifts, and risk factor updates
5. Identify any new risk disclosures or severity changes in Item 1A
6. Review footnotes for off-balance sheet exposures or accounting changes
7. Synthesize findings into credit trajectory assessment
8. Report confidence score (0.0-1.0) and predicted direction (-100 to +100)

OUTPUT FORMAT:
{
  "issuer": "[TICKER]",
  "filing_date": "[DATE]",
  "filing_score": [-100 to +100],
  "confidence": [0.0-1.0],
  "key_findings": ["...", "...", "..."],
  "risk_factor_changes": ["added: ...", "removed: ...", "modified: ..."],
  "red_flags": ["...", "..."],
  "citations": [{"section": "Item 7", "quote": "...", "interpretation": "..."}]
}
```

**Output:** Filing Analysis Score (-100 to +100) with structured rationale and mandatory citations

## 3.4 Earnings Analyst Agent

**Role:** Analysis of quarterly earnings calls and management guidance

**LLM:** Claude Opus 4 with FinBERT for sentiment scoring

**Input:** S&P Global Machine Readable Transcripts (speaker-attributed, timestamped)

### Capabilities

1. **Management Tone Analysis**
   - Evaluate confidence level in prepared remarks
   - Compare CEO tone vs CFO tone (divergence = red flag)
   - Track tone trajectory across quarters
   - Identify hedging language: "approximately," "we believe," "challenging environment"

2. **Guidance Extraction and Tracking**
   - Extract specific numerical guidance (revenue, EBITDA, leverage targets)
   - Store in Narrative Memory for future comparison
   - Flag guidance cuts, raises, or withdrawals
   - Track guidance accuracy over time (credibility score)

3. **Q&A Analysis (Critical Section)**
   - Identify questions that received non-answers or deflections
   - Detect topics management avoids
   - Analyze analyst sentiment from question framing
   - Flag repeated questions on same topic (indicates concern)

4. **Deception Detection (see Section 3.10)**
   - Apply Larcker-Zakolyukina linguistic markers
   - Flag excessive use of third-person pronouns
   - Detect unusual verbal patterns

### Output Format

```
{
  "issuer": "[TICKER]",
  "call_date": "[DATE]",
  "earnings_score": [-100 to +100],
  "confidence": [0.0-1.0],
  "ceo_tone": [-100 to +100],
  "cfo_tone": [-100 to +100],
  "tone_divergence": [0-100],
  "guidance_extracted": [
    {"metric": "EBITDA", "value": "$X", "timeframe": "FY2026", "change_vs_prior": "+5%"}
  ],
  "evasion_flags": ["Q: ...", "A: [non-responsive]"],
  "key_quotes": [{"speaker": "CFO", "quote": "...", "sentiment": -0.7}]
}
```

**Output:** Earnings Call Score (-100 to +100) with key quotes flagged

## 3.5 Covenant Monitor Agent

**Role:** Bond indenture analysis and covenant compliance tracking

**LLM:** Claude Opus 4 (legal document comprehension)

**Input:** Bond indentures (EDGAR/Bloomberg), S&P Capital IQ financials for calculation

### Capabilities

1. **Covenant Definition Extraction**
   - Parse bond indentures for financial covenant definitions
   - Extract calculation methodology for each covenant
   - Identify carve-outs, add-backs, and permitted adjustments

2. **Covenant Metric Calculation**
   - Calculate current covenant metrics from latest financials
   - Apply issuer-specific calculation methodology from indenture
   - Compare to covenant thresholds

3. **Headroom Analysis**
   - Estimate headroom to covenant breach (in percentage and quarters)
   - Project trajectory under stress scenarios
   - Flag issuers with <15% headroom on any covenant

4. **Cross-Default Identification**
   - Identify cross-default provisions
   - Map interconnected obligations across capital structure
   - Assess cascade risk

5. **Restricted Payments Analysis**
   - Calculate restricted payment capacity
   - Assess dividend and buyback sustainability
   - Flag constraints on shareholder returns

### Common Covenant Types Monitored

| Covenant Type | Definition | Typical Threshold |
|---------------|------------|-------------------|
| Interest Coverage | EBITDA / Interest Expense | > 2.0-3.0x |
| Leverage | Total Debt / EBITDA | < 4.0-5.0x |
| Secured Leverage | Secured Debt / EBITDA | < 2.0-3.0x |
| Fixed Charge Coverage | (EBITDA - Capex) / Fixed Charges | > 1.0-1.5x |
| Minimum Liquidity | Cash + Availability | > $X million |

**Output:** Covenant Health Score (0-100) with breach probability estimate and headroom metrics

## 3.6 Competitive Intelligence Agent

**Role:** Cross-issuer analysis and industry positioning

**LLM:** Claude Opus 4 with retrieval augmentation from peer filing database

**Input:** Current issuer filings + peer group filings from S&P Global

### Capabilities

1. **Claim Verification**
   - Cross-reference issuer claims against peer disclosures
   - Identify market share trends from segment reporting
   - Verify competitive positioning statements

2. **Industry Dynamics**
   - Detect supply chain dependencies and concentration risks
   - Assess competitive moat durability
   - Identify disruptive threats from peers

3. **Relative Performance**
   - Compare margin trends versus peers
   - Assess market share trajectory
   - Evaluate pricing power indicators

**Output:** Competitive Position Score (-50 to +50)

## 3.7 Credit Synthesis Agent

**Role:** Integration of all signals into final credit assessment

**LLM:** Claude Opus 4 (supervisor agent)

### Capabilities

1. **Signal Integration**
   - Receives outputs from all specialist agents
   - Applies confidence-weighted aggregation
   - Resolves conflicts using evidence quality and recency

2. **Institutional Credit Memo Generation**
   - Produces full credit memo suitable for investment committee
   - Includes all supporting citations and evidence
   - Highlights key risks and mitigants

3. **Human Escalation**
   - Flags issuers for human PM review when confidence < 0.6
   - Identifies conflicting signals requiring judgment
   - Recommends focus areas for human analysis

### Conflict Resolution Protocol

When specialist agents disagree by >30 points:

1. Credit Synthesis Agent requests additional evidence from disagreeing agents
2. Applies recency-weighted evidence (recent filings > older filings)
3. Applies source quality weighting (audited financials > press releases)
4. If conflict persists, escalates to human PM with full context

**Output:** Cognitive Alpha Score (-100 to +100) with full reasoning chain

## 3.8 The Cognitive Alpha Score

The Cognitive Alpha Score is SentimentAlpha's proprietary, AI-generated assessment of an issuer's credit trajectory. Unlike ratings (point-in-time) or financial ratios (backward-looking), the Cognitive Alpha Score is **forward-looking and narrative-aware**.

### Score Composition

| Component | Weight | Range | Source Agent |
|-----------|--------|-------|--------------|
| Filing Analysis Score | 30% | -100 to +100 | Filing Analyst |
| Earnings Call Score | 25% | -100 to +100 | Earnings Analyst |
| Covenant Health Score | 25% | 0 to 100 (normalized) | Covenant Monitor |
| Competitive Position Score | 20% | -50 to +50 (normalized) | Competitive Intel |

### Calculation

```
Cognitive_Alpha_Score = 0.30 × Filing_Score 
                      + 0.25 × Earnings_Score 
                      + 0.25 × (Covenant_Score - 50) × 2  # Normalize 0-100 to -100/+100
                      + 0.20 × Competitive_Score × 2      # Normalize -50/+50 to -100/+100
```

### Score Interpretation

| Score Range | Interpretation | Portfolio Action |
|-------------|----------------|------------------|
| +50 to +100 | Strong positive trajectory | Overweight candidate |
| +10 to +50 | Modestly positive | Minor overweight if factors align |
| -10 to +10 | Neutral | No adjustment to factor positioning |
| -50 to -10 | Caution | Reduce exposure despite attractive factors |
| -100 to -50 | Strong negative trajectory | Underweight or exclude |

### Confidence-Adjusted Application

The Cognitive Alpha Score is applied with confidence adjustment:

```
Effective_Cognitive_Score = Cognitive_Alpha_Score × min(Confidence, 1.0)
```

Where Confidence is the minimum confidence across all contributing agents. Low-confidence scores have muted impact on portfolio decisions.

## 3.9 Narrative Trajectory Tracking

A unique capability of SentimentAlpha is tracking how management's narrative evolves over time. The system maintains a **Narrative Memory** for each issuer.

### Narrative Memory Structure

```
Issuer: [TICKER]
├── Commitments Log
│   ├── Q1 2024: "Targeting 3.0x leverage by year-end" (CFO, confidence: high)
│   ├── Q2 2024: "On track for leverage target" (CFO, confidence: medium)
│   ├── Q3 2024: "Leverage improvement delayed to Q1 2025" (CFO, confidence: low)
│   └── Assessment: Promise broken, credibility eroding (-15 points)
│
├── Strategic Priorities
│   ├── FY2023: "Organic growth focus, no M&A"
│   ├── FY2024: "Opportunistic M&A" ← PIVOT DETECTED
│   └── Assessment: Strategy shift, increased execution risk (-10 points)
│
├── Explanation Quality
│   ├── Q3 2024 miss: "Supply chain disruption" (external attribution)
│   └── Assessment: External attribution pattern, lower credibility
│
└── CEO/CFO Consistency
    ├── CEO tone: Optimistic (+30)
    ├── CFO tone: Cautious (-10)
    └── Divergence: 40 points → RED FLAG
```

### Narrative Trajectory Score

The Narrative Trajectory Score captures management credibility trends:

| Pattern | Score Impact |
|---------|--------------|
| Commitments consistently met | +15 to +25 |
| Stable narrative, no pivots | 0 |
| Minor commitment misses with good explanation | -5 to -15 |
| Significant pivots without clear rationale | -15 to -30 |
| Pattern of broken promises | -30 to -50 |
| CEO/CFO divergence >30 points | -10 to -20 |

## 3.10 Deception Detection Methodology

### Larcker-Zakolyukina Framework

Based on research from Stanford GSB (Larcker & Zakolyukina, Journal of Accounting Research, 2012), we implement linguistic markers that achieve 6-16% better classification than random:

| Deceptive Pattern | Implementation | Signal |
|-------------------|----------------|--------|
| Excessive general knowledge references | Count "as you know," "everybody knows," "obviously" | Negative |
| Fewer shareholder value references | Track "shareholder," "stockholder," "value creation" | Negative when absent |
| More third-person references (CFO) | "The company," "management," instead of "we" | Negative (distancing) |
| More first-person singular (CEO) | Excessive "I" statements | Mixed (overconfidence) |
| Extreme positive emotions | "Fantastic," "incredible," "amazing" | Negative (overcompensation) |
| Verbal fillers | "Um," "you know," hesitation patterns | Negative |

### CEO vs CFO Tone Divergence

Significant divergence between CEO and CFO tone indicates internal disagreement about company prospects:

```
Divergence_Score = |CEO_Sentiment - CFO_Sentiment|

if Divergence_Score > 30:
    FLAG: "CEO/CFO misalignment detected"
    Penalty: -10 to -20 points to Cognitive Alpha Score
```

### Q&A Evasion Detection

We measure semantic similarity between analyst questions and management answers:

```
Evasion_Score = 1 - CosineSimilarity(Question_Embedding, Answer_Embedding)

if Evasion_Score > 0.7:
    FLAG: "Non-responsive answer detected"
    Log: Question topic for pattern analysis
```

Repeated evasion on the same topic (e.g., leverage, liquidity) across multiple calls is a strong negative signal.

---

# 4. Composite Signal Construction

SentimentAlpha integrates the Four-Factor Foundation with the Cognitive Alpha Layer to produce a single Composite Signal for each bond.

## 4.1 Signal Integration Framework

### Two-Stage Integration

**Stage 1: Factor Score Calculation**

```
Factor_Score_i = 0.35 × z(Value_i) 
              + 0.30 × z(Quality_i) 
              + 0.20 × z(Momentum_i) 
              + 0.15 × z(LowVol_i)
```

All factor components are z-scored cross-sectionally within the investable universe to ensure comparability.

**Stage 2: Cognitive Alpha Adjustment**

```
Composite_Signal_i = Factor_Score_i × (1 + Cognitive_Adjustment_i)
```

Where:

```
Cognitive_Adjustment_i = (Cognitive_Alpha_Score_i / 200) × Confidence_i
```

The Cognitive Adjustment ranges from -0.50 to +0.50, modifying the factor-based signal by up to 50% in either direction. The adjustment is scaled by confidence to reduce impact of uncertain AI assessments.

### Integration Logic

| Scenario | Factor Score | Cognitive Score | Result |
|----------|--------------|-----------------|--------|
| Aligned bullish | High (+) | Positive (+50) | Amplified overweight |
| Aligned bearish | Low (-) | Negative (-50) | Amplified underweight |
| Factor bullish, AI cautious | High (+) | Negative (-50) | Reduced overweight (value trap avoided) |
| Factor bearish, AI bullish | Low (-) | Positive (+50) | Reduced underweight (turnaround candidate) |

**Key Design Principle:** The Cognitive Alpha Layer acts as a second opinion, not a veto. Extremely strong factor signals can still drive overweights even with moderately negative AI scores. Only severe AI warnings (score < -70) trigger mandatory position reductions.

## 4.2 Black-Litterman with AI-Generated Views

For sophisticated portfolio construction, we optionally implement Black-Litterman framework incorporating AI-generated views.

### Framework Overview

Black-Litterman blends equilibrium expected returns with subjective views:

```
μ_BL = [(τΣ)⁻¹ + P'Ω⁻¹P]⁻¹ × [(τΣ)⁻¹π + P'Ω⁻¹Q]
```

Where:
- τ = Scalar (uncertainty in equilibrium, typically 0.025-0.05)
- Σ = Covariance matrix of excess returns
- π = Implied equilibrium excess returns
- P = Matrix mapping views to assets
- Ω = Uncertainty matrix of views
- Q = Vector of view magnitudes

### AI-Generated Views

The Cognitive Alpha Layer generates two types of views:

**Absolute Views:**
- "BBB Industrials spreads will tighten 15 bps over next quarter"
- "Technology sector will outperform benchmark by 25 bps"
- Confidence: Derived from Cognitive Alpha Score magnitude and agent confidence

**Relative Views:**
- "Ford will outperform GM by 20 bps"
- "AT&T will underperform Verizon by 15 bps"
- Confidence: Derived from comparative AI analysis

### Confidence to Omega Mapping (Idzorek Method)

AI confidence scores (0.0-1.0) map to view uncertainty (Ω diagonal elements):

```
ω_i = (1 - Confidence_i) × σ_view × k
```

Where:
- Higher confidence → Lower ω → Stronger influence on posterior
- k = Scaling factor calibrated to historical AI accuracy

This framework gradually incorporates qualitative insights proportional to demonstrated accuracy.

## 4.3 Regime Detection and Adaptive Weighting

### Hidden Markov Model for Regime Detection

We implement a 3-state Hidden Markov Model to identify credit market regimes:

| State | Description | Characteristics |
|-------|-------------|-----------------|
| State 1 | Low Volatility / Bull | VIX < 20, Spreads tightening, Low realized vol |
| State 2 | Transition | Mixed signals, elevated uncertainty |
| State 3 | Crisis / Bear | VIX > 25, Spreads widening, High realized vol |

**Input Variables:**
- Credit excess returns (IG index vs Treasury)
- OAS spread volatility (30-day rolling)
- VIX level and changes
- Yield curve slope (10y-2y)

### Regime-Conditional Factor Weights

| Factor | State 1 (Bull) | State 2 (Transition) | State 3 (Crisis) |
|--------|----------------|---------------------|------------------|
| Value | 40% | 30% | 15% |
| Quality | 25% | 35% | 50% |
| Momentum | 25% | 20% | 10% |
| Low Vol | 10% | 15% | 25% |

**Transition Rules:**
- Regime shifts require 5 consecutive days of HMM probability > 0.7 for new state
- Prevents whipsaw from transient market moves
- Weight changes implemented gradually over 5 trading days

### Stress Trigger Thresholds

Independent of HMM, immediate defensive shift triggers if:
- VIX > 30 for 3+ consecutive days, OR
- IG OAS widens > 75 bps in 30 days, OR
- 10-year Treasury yield moves > 100 bps in 60 days

---

# 5. Portfolio Construction

## 5.1 Universe Definition

The investable universe consists of all bonds in the Bloomberg US Corporate Bond Index (LUACTRUU) meeting additional SentimentAlpha screens:

| Criterion | Requirement | Rationale |
|-----------|-------------|-----------|
| Amount Outstanding | ≥ $400 million | Liquidity threshold |
| Time Since Issuance | ≤ 5 years | On-the-run preference, better pricing |
| Time to Maturity | ≥ 1 year | Avoid maturity-driven price action |
| Credit Rating | IG (middle rating ≥ BBB-) | Mandate compliance |
| BVAL Score | ≥ 6 | Liquidity threshold (8-10 = direct observations) |
| Filing Availability | Issuer has 10-K/10-Q in S&P Global | Required for Cognitive Alpha |
| Equity Linkage | Issuer has publicly traded equity | Required for momentum factor |

**Universe Statistics:**
- Benchmark (LUACTRUU): ~7,957 bonds, $6.5 trillion market value
- SentimentAlpha Universe: ~2,000-2,500 bonds from ~800-1,000 issuers
- Coverage: ~85-90% of benchmark market value

## 5.2 DTS Neutrality Framework

Duration-Times-Spread (DTS) is the critical risk measure for credit portfolios, superior to spread duration alone.

### DTS Definition

```
DTS_i = Spread_Duration_i × OAS_i / 10,000
```

DTS measures sensitivity to **relative** spread changes and predicts excess return volatility better than spread duration or OAS individually.

### DTS Neutrality Constraint

```
|Portfolio_DTS - Benchmark_DTS| ≤ 0.05 × Benchmark_DTS
```

This allows 5% deviation from benchmark DTS while maintaining systematic credit risk neutrality. Tighter constraint ensures active returns come from security selection, not beta timing.

### Why DTS Matters

| Risk Measure | What It Captures | Limitation |
|--------------|------------------|------------|
| Duration | Interest rate sensitivity | Ignores spread risk |
| Spread Duration | Absolute spread sensitivity | Ignores current spread level |
| DTS | Relative spread sensitivity | Comprehensive credit risk measure |

**Example:**
- Bond A: 5-year spread duration, 100 bps OAS → DTS = 0.05
- Bond B: 5-year spread duration, 200 bps OAS → DTS = 0.10
- Bond B has 2x the credit risk despite same spread duration

## 5.3 Optimization Framework

Portfolio construction uses constrained mean-variance optimization with transaction cost penalty:

### Objective Function

```
Maximize: α'w − (λ/2)w'Σw − γ × TC(w, w_current)
```

Where:
- α = Vector of Composite Signals
- w = Target portfolio weights
- Σ = Covariance matrix of excess returns
- λ = Risk aversion parameter (calibrated to target tracking error)
- γ = Transaction cost penalty parameter
- TC = Estimated transaction costs for trades

### Covariance Matrix Estimation

We use a **factor-based covariance model** for stability:

```
Σ = B × F × B' + D
```

Where:
- B = Factor loadings matrix (duration, DTS, sector, rating)
- F = Factor covariance matrix (estimated from index factor returns)
- D = Diagonal residual variance matrix

Factor-based approach:
- More stable than sample covariance with 2,000+ securities
- Incorporates economic structure of credit risk
- Reduces estimation error in optimization

### Transaction Cost Function

```
TC(w, w_current) = Σ |w_i - w_current,i| × (BidAsk_i/2 + Impact_i)
```

Where market impact follows the square-root model:

```
Impact_i = η × σ_i × √(|Trade_i| / ADV_i)
```

With η ≈ 0.2-0.4 for investment grade credit.

## 5.4 Constraint Specification

### Hard Constraints

| Constraint | Specification | Rationale |
|------------|---------------|-----------|
| Budget | Σw = 1 | Fully invested |
| Long-only | w_i ≥ 0 | Mandate requirement |
| Maximum position | w_i ≤ 2% | Single-name risk limit |
| Maximum issuer | Σw (issuer) ≤ 3% | Issuer concentration |
| Duration | \|Port_Dur - Bench_Dur\| ≤ 0.25 years | Interest rate neutrality |
| DTS | \|Port_DTS - Bench_DTS\| ≤ 5% | Credit beta neutrality |
| Rating bucket | ±5% vs benchmark per bucket | Rating neutrality |
| Sector | ±5% vs benchmark per sector | Sector neutrality |

### Soft Constraints (Penalties)

| Constraint | Penalty Parameter | Purpose |
|------------|-------------------|---------|
| Turnover | γ = 0.0015 | Control transaction costs |
| Tracking error | λ calibrated to TE target | Risk budget |
| Liquidity | Penalize BVAL < 7 | Execution quality |

### Tracking Error Budget

Target tracking error: **100-150 bps**

| Active Risk Source | Budget Allocation |
|--------------------|-------------------|
| Factor tilts | 50-70 bps |
| Security selection (Cognitive Alpha) | 40-60 bps |
| Sector/Rating | 20-30 bps |
| Residual | 10-20 bps |

## 5.5 Transaction Cost Model

### Bid-Ask Spread Estimates

| Bond Characteristics | Normal Market | Stress Market |
|---------------------|---------------|---------------|
| On-the-run, Large Issue, A-rated | 8-12 bps | 25-40 bps |
| Seasoned, Medium Issue, A-rated | 12-18 bps | 40-60 bps |
| On-the-run, Large Issue, BBB-rated | 12-18 bps | 40-70 bps |
| Seasoned, Medium Issue, BBB-rated | 18-25 bps | 60-100 bps |

### Round-Trip Cost Assumptions

| Market Condition | Round-Trip Cost | Basis |
|------------------|-----------------|-------|
| Normal | 15-30 bps | TRACE academic studies |
| Elevated Volatility | 30-60 bps | VIX 20-30 |
| Stress | 60-150 bps | VIX > 30, spread widening |

### Annual Transaction Cost Budget

| Turnover | Cost/Trade | Annual TC |
|----------|------------|-----------|
| 60% | 20 bps | 24 bps |
| 70% | 20 bps | 28 bps |
| 80% | 20 bps | 32 bps |

**Target:** 60-80% annual one-way turnover, 25-35 bps annual transaction cost drag

## 5.6 Rebalancing Protocol

### Monthly Systematic Rebalance

- **Timing:** Last business day of each month
- **Alignment:** Coincides with Bloomberg index rebalancing for reduced tracking error
- **Data Cutoff:** Factor scores and Cognitive Alpha Scores as of T-2
- **Execution Window:** T+1 to T+3 for trade completion

### Event-Triggered Rebalance

Intra-month rebalancing triggered by:

| Event | Action | Timeline |
|-------|--------|----------|
| Rating downgrade to HY | Mandatory sell | Immediate (within 24 hours) |
| Cognitive Alpha Score < -70 | Review and likely reduce | Within 48 hours |
| Covenant breach detected | Mandatory review, likely sell | Within 24 hours |
| Material 8-K (fraud, default, etc.) | Mandatory review | Within 24 hours |
| Position deviation > 1% from target | Rebalance trade | Next rebalance or within 5 days |

### Turnover Management

**Buffer Zones:** No trades when position deviation < 0.25%

**Buy/Sell Asymmetry:**
- Buy: Signal must exceed 60th percentile
- Sell: Hold until signal falls below 40th percentile
- Creates hysteresis band reducing unnecessary trading

**Turnover Penalty Calibration:**
- γ parameter set to achieve 60-80% target annual turnover
- Backtested across multiple market environments
- Reviewed quarterly and adjusted if turnover deviates significantly

---

# 6. Risk Management Framework

## 6.1 Risk Monitoring Dashboard

### Daily Monitoring Metrics

| Metric | Target | Warning | Breach Action |
|--------|--------|---------|---------------|
| Tracking Error (ex-ante) | 100-150 bps | >175 bps | Immediate rebalance if >200 bps |
| Active Duration | ±0.25 years | ±0.30 | Hedge with futures if >0.35 |
| Active DTS | ±5% | ±7.5% | Rebalance if >10% |
| Sector Deviation (any) | ±5% | ±7% | Review if >10% |
| Rating Bucket Deviation | ±5% | ±7% | Review if >10% |
| Top 10 Issuer Concentration | <20% | >22% | Mandatory reduction if >25% |
| Single Issuer | <3% | >3.5% | Mandatory reduction if >4% |
| Liquidity (% BVAL≥7) | >80% | <75% | Review if <70% |

### Weekly Risk Report

- Factor exposure attribution
- Tracking error decomposition (systematic vs. idiosyncratic)
- Cognitive Alpha signal distribution
- Upcoming earnings/filing calendar
- Rating watch list

### Monthly Risk Review

- Stress test results
- Factor performance attribution
- Cognitive Alpha accuracy assessment
- Model validation metrics
- Regime state and transition probabilities

## 6.2 Cognitive Alpha Quality Controls

AI-generated signals require rigorous validation:

### Confidence Thresholds

| Confidence Level | Action |
|------------------|--------|
| ≥ 0.8 | Full signal weight |
| 0.6 - 0.8 | Reduced signal weight (50%) |
| < 0.6 | Human review required before action |
| < 0.4 | Signal excluded, manual analysis only |

### Conflict Resolution

When specialist agents disagree by >30 points:
1. Credit Synthesis Agent provides explicit reconciliation rationale
2. Evidence quality and recency weighted
3. If unresolved, escalate to human PM with full agent outputs
4. Document resolution for model improvement

### Citation Verification

All material claims must cite specific sources:
- Filing section and page number
- Transcript timestamp and speaker
- Financial statement line item

Claims without citations are flagged and excluded from scoring.

### Hallucination Detection

Financial figures extracted by agents verified against structured data:

```
if |LLM_extracted_value - CapitalIQ_value| / CapitalIQ_value > 0.05:
    FLAG: "Potential hallucination or extraction error"
    Action: Use structured data, investigate discrepancy
```

### Accuracy Tracking

Monthly assessment of Cognitive Alpha predictive accuracy:

| Metric | Target | Action if Below |
|--------|--------|-----------------|
| Direction accuracy (3-month forward) | >55% | Review prompts, retrain |
| Correlation with subsequent spread moves | >0.15 | Review methodology |
| False positive rate (strong sell → outperform) | <20% | Increase thresholds |
| False negative rate (strong buy → underperform) | <20% | Increase thresholds |

## 6.3 Stress Testing

### Historical Stress Scenarios

Monthly stress tests assess portfolio resilience under historical episodes:

| Scenario | Spread Shock | Rate Shock | Default Assumption |
|----------|--------------|------------|-------------------|
| 2008-2009 GFC | IG OAS +350 bps | -200 bps (flight to quality) | +2% IG defaults |
| 2011 Euro Crisis | IG OAS +150 bps | -75 bps | +0.5% defaults |
| 2015-16 Energy | Energy +500 bps, IG +100 bps | Flat | Energy defaults |
| 2020 COVID | IG OAS +275 bps (30 days) | -150 bps | +1% defaults |
| 2022 Rate Shock | IG OAS +75 bps | +300 bps | Minimal |

### Hypothetical Stress Scenarios

| Scenario | Specification | Purpose |
|----------|---------------|---------|
| Parallel Rate Shift | +200 bps across curve | Interest rate sensitivity |
| Spread Widening | +150 bps IG OAS | Credit risk sensitivity |
| Sector Contagion | Largest sector +250 bps | Concentration risk |
| Fallen Angel Wave | 10% of BBB- downgraded to HY | Forced selling impact |
| Liquidity Crisis | Bid-ask widens 3x | Execution risk |

### Stress Test Requirements

Portfolio must demonstrate:
- Maximum drawdown < 1.5x benchmark in historical scenarios
- No single issuer contributes >20% of stress loss
- Adequate liquidity to execute defensive trades under stress
- Quality factor provides positive attribution in crisis scenarios

## 6.4 Model Risk Management

### SR 11-7 Compliance Framework

Following Federal Reserve SR 11-7 guidance on model risk management:

**Model Inventory:**
- Factor models (Value, Quality, Momentum, Low Vol)
- Cognitive Alpha models (5 agents + synthesis)
- Optimization model
- Covariance estimation model
- Transaction cost model
- Regime detection model

**Validation Requirements:**

| Model | Validation Frequency | Key Tests |
|-------|---------------------|-----------|
| Factor Models | Annual | Out-of-sample performance, stability |
| Cognitive Alpha | Quarterly | Accuracy metrics, hallucination rates |
| Optimization | Semi-annual | Constraint satisfaction, solution quality |
| Covariance | Quarterly | Forecast accuracy, eigenvalue stability |

**Documentation Requirements:**
- Model methodology and assumptions
- Data sources and transformations
- Validation results and limitations
- Ongoing monitoring metrics

---

# 7. Data Sources and Infrastructure

## 7.1 Bloomberg SAPI Implementation

### Essential Fields for Factor Construction

**Spread and Yield Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| YAS_OAS_SPREAD | Option-Adjusted Spread | Value factor, DTS calculation |
| Z_SPRD_MID | Zero-Volatility Spread | Alternative spread measure |
| YLD_YTM_MID | Yield to Maturity | Yield analysis |
| YLD_YTW_MID | Yield to Worst | Callable bond analysis |

**Duration Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| DUR_ADJ_MID | Modified Duration | Duration constraint |
| EFFECTIVE_DUR | Effective Duration | Rate sensitivity |
| SPREAD_DUR | Spread Duration | DTS calculation |
| OAS_SPREAD_DUR | OAS Spread Duration | Credit sensitivity |

**Rating Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| RTG_SP | S&P Rating | Quality factor, universe filter |
| RTG_MOODY | Moody's Rating | Quality factor, universe filter |
| RTG_FITCH | Fitch Rating | Quality factor, universe filter |
| RTG_SP_LT_LC_ISSUER_CREDIT | Issuer-level rating | Issuer analysis |

**Liquidity and Pricing Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| BVAL_MID_PRICE | BVAL Evaluated Price | Fair value |
| BVAL_SCORE | BVAL Quality Score (1-10) | Liquidity filter |
| PX_LAST | Last Price | Trade execution |
| PX_BID / PX_ASK | Bid/Ask Prices | Transaction cost |
| PX_VOLUME | Trading Volume | Liquidity analysis |

**Reference Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| AMT_OUTSTANDING | Amount Outstanding | Universe filter, liquidity |
| ISSUE_DT | Issue Date | Age filter |
| MATURITY | Maturity Date | Universe filter |
| INDUSTRY_SECTOR | Bloomberg Sector | Sector constraints |
| BICS_LEVEL_3_SECTOR_NAME | Detailed sector | Peer grouping |
| TICKER | Issuer Ticker | Identifier |
| ID_CUSIP | CUSIP | Cross-reference |
| ID_ISIN | ISIN | Cross-reference |
| EQY_FUND_TICKER | Related Equity | Momentum factor |

### Index Data

**Bloomberg US Corporate Bond Index (LUACTRUU):**

| Data Type | Access Method | Frequency |
|-----------|---------------|-----------|
| Constituent List | INDX_MEMBERS | Daily |
| Constituent Weights | INDX_MWEIGHT | Daily |
| Index Analytics | BDP on index ticker | Daily |
| Rebalancing Preview | INDEX_PROJECTED_MEMBERS | Monthly T-4 |

**Index Statistics (as of December 2025):**
- Constituents: ~7,957 bonds
- Market Value: ~$6.5 trillion
- Average Duration: ~7.0 years
- Average OAS: ~90-120 bps (varies with market)

## 7.2 S&P Capital IQ Implementation

### Essential Fields for Factor Construction

**Coverage and Leverage:**

| Factor Component | S&P CIQ Mnemonic | Calculation |
|------------------|------------------|-------------|
| Interest Coverage | IQ_EBIT / IQ_INTEREST_EXP | Direct |
| Net Debt/EBITDA | IQ_NET_DEBT_EBITDA | Direct |
| Total Debt/EBITDA | IQ_TOTAL_DEBT_EBITDA | Direct |
| Total Debt/Capital | IQ_TOTAL_DEBT_CAPITAL | Direct |

**Profitability:**

| Factor Component | S&P CIQ Mnemonic | Calculation |
|------------------|------------------|-------------|
| Gross Profit Margin | IQ_GP_MARGIN | Direct |
| EBITDA Margin | IQ_EBITDA_MARGIN | Direct |
| Return on Assets | IQ_RETURN_ASSETS | Direct |
| Return on Equity | IQ_RETURN_EQUITY | Direct |

**Balance Sheet:**

| Factor Component | S&P CIQ Mnemonic | Use |
|------------------|------------------|-----|
| Total Assets | IQ_TOTAL_ASSETS | Denominator for ratios |
| Total Liabilities | IQ_TOTAL_LIAB | Z-Score calculation |
| Working Capital | IQ_WORKING_CAP | Z-Score calculation |
| Retained Earnings | IQ_RETAINED_EARN | Z-Score calculation |
| Cash & Equivalents | IQ_CASH_ST_INVEST | Liquidity analysis |

**Income Statement:**

| Factor Component | S&P CIQ Mnemonic | Use |
|------------------|------------------|-----|
| Revenue | IQ_TOTAL_REV | Growth analysis |
| Gross Profit | IQ_GP | Profitability factor |
| EBIT | IQ_EBIT | Coverage, Z-Score |
| EBITDA | IQ_EBITDA | Leverage ratios |
| Interest Expense | IQ_INTEREST_EXP | Coverage ratio |

### Point-in-Time Data Protocol

**Critical:** Use "As of" date parameter to retrieve values known at historical decision points.

```python
# Example: Get FY2023 data as it would have been known on March 15, 2024
# (assuming 75-day reporting lag)
data = capiq.get_data(
    identifier="AAPL",
    mnemonics=["IQ_EBITDA", "IQ_TOTAL_DEBT"],
    as_of_date="2024-03-15",
    period="FY2023"
)
```

**Reporting Lag Assumptions:**
- 10-K filings: 60-90 days after fiscal year end
- 10-Q filings: 40-45 days after quarter end
- Apply conservative 75-day lag for backtesting

## 7.3 S&P Global Machine Readable Data

### Filing Data (10-K, 10-Q)

**Coverage:**
- ~35,000 active and inactive US public companies
- Filing types: 10-K, 10-Q, 8-K, 20-F, 6-K
- History: Back to 2006
- Update frequency: Within 2 hours of SEC filing

**Key Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| companyId | S&P Global company identifier | Primary key |
| CIK | SEC Central Index Key | EDGAR linkage |
| filingDate | Date filed with SEC | Timeliness tracking |
| periodEndDate | Fiscal period end | Alignment |
| formType | 10-K, 10-Q, 8-K, etc. | Filing classification |
| documentText | Full cleaned text | LLM input |
| sectionType | MD&A, Risk Factors, etc. | Section-specific analysis |

### Transcript Data

**Coverage:**
- ~12,600 active entities
- 100% coverage of S&P 500 and Russell 1000
- Event types: Earnings calls, guidance calls, M&A calls, investor days
- History: Back to 2004
- Update frequency: Within 1 hour of call completion

**Key Fields:**

| Field | Description | Use |
|-------|-------------|-----|
| companyId | S&P Global company identifier | Issuer linkage |
| eventType | Earnings, guidance, M&A, etc. | Event classification |
| eventDate | Date of call | Timeliness |
| speakers | List with name, title, affiliation | Speaker-level analysis |
| transcriptText | Full transcript | LLM input |
| componentsText | Prepared remarks vs. Q&A split | Section-specific analysis |

## 7.4 Identifier Mapping Architecture

### Cross-Reference Table

No direct S&P companyId to Bloomberg ISSUER_BULK_KEY mapping exists. Build master reference table using bridge identifiers:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MASTER ISSUER TABLE                          │
├─────────────────────────────────────────────────────────────────┤
│ primary_key (UUID)                                              │
│ ├── sp_company_id (S&P Global)                                 │
│ ├── cik (SEC)                                                   │
│ ├── cusip_issuer (6-digit)                                     │
│ ├── isin_prefix                                                 │
│ ├── bloomberg_ticker                                            │
│ ├── bloomberg_issuer_key                                        │
│ ├── capiq_company_id                                           │
│ ├── equity_ticker                                               │
│ └── company_name (canonical)                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Mapping Process

1. **Start with Bloomberg index constituents** (authoritative universe)
2. **Extract CUSIP** from Bloomberg (ID_CUSIP field)
3. **Map CUSIP to S&P companyId** via S&P Global reference data
4. **Map CUSIP to Capital IQ company_id** via Capital IQ
5. **Map CIK** from S&P filings to enable EDGAR linkage
6. **Validate** by comparing company names across sources

### OpenFIGI for Additional Mapping

OpenFIGI provides open-source identifier mapping:
- Free tier: 25 requests/minute, 250 IDs per request
- Maps between CUSIP, ISIN, SEDOL, Bloomberg FIGI, ticker

```
Request: POST https://api.openfigi.com/v3/mapping
Body: [{"idType": "ID_CUSIP", "idValue": "459200101"}]
Response: Bloomberg FIGI, ticker, exchange code
```

## 7.5 Data-to-Signal Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         DATA → SIGNAL PIPELINE                              │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  BLOOMBERG SAPI                                                            │
│  ├── YAS_OAS_SPREAD ─────────────────────────────┐                        │
│  ├── SPREAD_DUR ──────────────────────────────────┼──→ VALUE FACTOR       │
│  ├── EFFECTIVE_DUR ───────────────────────────────┤                        │
│  ├── RTG_SP, RTG_MOODY ───────────────────────────┘                        │
│  │                                                                         │
│  ├── YAS_OAS_SPREAD (history) ────────────────────────→ LOW VOL FACTOR    │
│  ├── SPREAD_DUR × OAS ────────────────────────────────→ DTS CALCULATION   │
│  │                                                                         │
│  └── EQY_FUND_TICKER → Equity Returns ────────────────→ MOMENTUM FACTOR   │
│                                                                            │
│  S&P CAPITAL IQ                                                            │
│  ├── IQ_EBIT / IQ_INTEREST_EXP ───────────────────┐                       │
│  ├── IQ_NET_DEBT_EBITDA ──────────────────────────┼──→ QUALITY FACTOR     │
│  ├── IQ_GP / IQ_TOTAL_ASSETS ─────────────────────┤                        │
│  ├── IQ_EBITDA_MARGIN (history) ──────────────────┘                        │
│  │                                                                         │
│  └── All financials ──────────────────────────────────→ LLM VALIDATION    │
│                                                                            │
│  S&P GLOBAL MACHINE READABLE FILINGS                                       │
│  ├── 10-K Full Text ──────────────────────────────────→ FILING ANALYST    │
│  ├── 10-Q Full Text ──────────────────────────────────→ FILING ANALYST    │
│  └── 8-K Text ────────────────────────────────────────→ EVENT DETECTION   │
│                                                                            │
│  S&P GLOBAL MACHINE READABLE TRANSCRIPTS                                   │
│  ├── Earnings Call Text ──────────────────────────────→ EARNINGS ANALYST  │
│  ├── Speaker Attribution ─────────────────────────────→ DECEPTION DETECT  │
│  └── Q&A Section ─────────────────────────────────────→ EVASION DETECT    │
│                                                                            │
│                              │                                             │
│                              ▼                                             │
│  ┌──────────────────────────────────────────────────────────────────┐     │
│  │                    COMPOSITE SIGNAL                               │     │
│  │  Factor_Score × (1 + Cognitive_Adjustment) → PORTFOLIO OPTIMIZER │     │
│  └──────────────────────────────────────────────────────────────────┘     │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

# 8. Backtesting Framework

## 8.1 Point-in-Time Data Requirements

### The Critical Importance of Point-in-Time

Backtesting without point-in-time data produces meaningless results. Financial data is subject to:
- **Revisions:** GDP, earnings, and accounting data are revised after initial release
- **Restatements:** Companies restate financials, sometimes years later
- **Reporting Lag:** 10-K filings appear 60-90 days after period end

### Point-in-Time Protocol

| Data Type | Availability Lag | Backtesting Rule |
|-----------|------------------|------------------|
| 10-K Financial Data | 60-90 days | Use T+75 days after FYE |
| 10-Q Financial Data | 40-45 days | Use T+45 days after QE |
| Bloomberg Pricing | Same day | Use T+1 (end-of-day) |
| Credit Ratings | Same day | Use as-of date |
| Earnings Transcripts | Same day | Use call date |

### S&P Capital IQ Point-in-Time Access

Capital IQ provides point-in-time financials via "As of" date parameter:

```python
# Correct: Point-in-time query
data = capiq.get_data(
    identifier="AAPL",
    mnemonics=["IQ_EBITDA"],
    as_of_date="2024-03-15",  # What was known on this date
    period="FY2023"
)

# WRONG: Current data query (look-ahead bias)
data = capiq.get_data(
    identifier="AAPL", 
    mnemonics=["IQ_EBITDA"],
    period="FY2023"
)
```

## 8.2 Survivorship Bias Mitigation

### Sources of Survivorship Bias in Credit

Bond indices continuously remove securities due to:
- **Defaults:** Bonds that default are removed
- **Calls:** Callable bonds redeemed early are removed
- **Maturities:** Bonds that mature are removed
- **Downgrades:** Fallen angels (downgraded to HY) are removed from IG indices

### Bias Magnitude

Academic research estimates survivorship bias adds **0.27-2.7% annual return overestimation** depending on methodology.

### Mitigation Strategies

1. **Include All Terminal Events:**
   - Track bonds through default (assume recovery value)
   - Include called bonds through call date
   - Include matured bonds through maturity
   - Include downgraded bonds through downgrade date

2. **Use Comprehensive Databases:**
   - TRACE regulatory data (includes delisted bonds)
   - ICE indices with historical constituents
   - Bloomberg historical constituent snapshots

3. **Track Exit Reasons:**
   - Tag each security with exit reason and date
   - Ensure performance attribution includes terminal period
   - Separate returns by exit type for analysis

### Fallen Angel Treatment

Bonds downgraded from IG to HY require special handling:
- **Rule:** Sell at first month-end after downgrade
- **Price:** Use bid-side price (reflects forced selling)
- **Impact:** This is a realistic assumption—most IG mandates require sale

## 8.3 Statistical Significance Standards

### Harvey-Liu-Zhu Framework

Traditional t-statistic threshold of 2.0 is insufficient given extensive data mining in factor research. Current recommended thresholds from Harvey, Liu & Zhu (2016, Review of Financial Studies):

| Context | Minimum t-statistic |
|---------|---------------------|
| New factor discovery | ≥ 3.0 |
| After 316+ tested factors | ≥ 3.39 |
| Projected 2035 threshold | ≥ 3.8 |

### Multiple Testing Adjustment

When testing multiple strategies, apply:

**Bonferroni Correction:**
```
α_adjusted = α / n_tests
```

**Holm-Bonferroni (less conservative):**
Rank p-values and apply sequential thresholds

**False Discovery Rate (Benjamini-Hochberg):**
Control expected proportion of false discoveries

### Haircut Sharpe Ratio

Adjust observed Sharpe ratios for backtest bias:

```
Sharpe_adjusted = Sharpe_observed × (1 - haircut)
```

Where haircut depends on:
- Number of strategies tested
- Correlation among tests
- Length of backtest period

**Rule of Thumb:** Apply 30-50% haircut to backtested Sharpe ratios

## 8.4 Walk-Forward Validation

### Methodology

Walk-forward validation prevents overfitting by separating model development from evaluation:

```
├── Training Period ──────────────────────────┤
│          (Model Development)                 │
│                                              │
├── Embargo ──┤                                │
│   (Gap)     │                                │
│             │                                │
│             ├── Test Period ─────────────────┤
│                  (Out-of-Sample Evaluation)  │
```

### Minimum Requirements

| Parameter | Requirement | Rationale |
|-----------|-------------|-----------|
| Training Window | 36-60 months | Sufficient for factor estimation |
| Embargo Period | 1-3 months | Prevent information leakage |
| Test Period | 12-36 months | Reliable performance estimate |
| Full Backtest | 7-10+ years | Cover one full credit cycle |
| Stress Events | ≥2 major | 2008 GFC, 2020 COVID required |

### Rolling Walk-Forward

For most robust validation, use rolling windows:

1. Train on months 1-60, test on months 64-76 (3-month embargo)
2. Train on months 13-72, test on months 76-88
3. Continue rolling forward
4. Aggregate out-of-sample results

### Information Coefficient Benchmarks

| IC Value | Interpretation | Action |
|----------|----------------|--------|
| < 0.02 | Noise | Reject signal |
| 0.02 - 0.05 | Weak but usable | Consider with other signals |
| 0.05 - 0.10 | Good signal | Include in composite |
| > 0.10 | Exceptional | Verify not overfit |

**IC Information Ratio:**
```
ICIR = Mean(IC) / Std(IC)
```

Target ICIR > 0.5 for robust signals.

---

# 9. Implementation Roadmap

## 9.1 Technology Architecture

### Core Infrastructure

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM Backbone | Claude Opus 4 (primary) | Filing/transcript analysis |
| LLM Validation | GPT-4 Turbo | Cross-validation, second opinion |
| Sentiment Model | FinBERT | Domain-specific sentiment scoring |
| Agent Orchestration | LangGraph | Multi-agent coordination |
| Knowledge Graph | Neo4j + GraphRAG | Issuer relationships, memory |
| Vector Store | Weaviate | Filing/transcript embeddings for RAG |
| Data Platform | Databricks Lakehouse | Unified analytics, Delta Lake |
| Time Series DB | TimescaleDB | Market data, signals, performance |
| Optimization | CVXPY + Gurobi | Portfolio construction |
| Execution | Internal OMS or vendor | Trade management |

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           DATA INGESTION LAYER                          │
├─────────────────────────────────────────────────────────────────────────┤
│  Bloomberg SAPI    S&P Capital IQ    S&P Machine Readable    EDGAR     │
│       │                  │                    │                  │      │
│       └──────────────────┴────────────────────┴──────────────────┘      │
│                                    │                                     │
│                                    ▼                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                         DATA LAKEHOUSE (Databricks)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Raw Layer  │  │  Curated    │  │   Signal    │  │  Portfolio  │    │
│  │             │  │   Layer     │  │   Layer     │  │   Layer     │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
├─────────────────────────────────────────────────────────────────────────┤
│                         ANALYTICS ENGINE                                 │
│  ┌─────────────────────────┐    ┌─────────────────────────────────┐    │
│  │    Factor Engine        │    │    Cognitive Alpha Engine        │    │
│  │  • Value Model          │    │  • Filing Analyst (Claude)       │    │
│  │  • Quality Composite    │    │  • Earnings Analyst (Claude)     │    │
│  │  • Momentum Signal      │    │  • Covenant Monitor (Claude)     │    │
│  │  • Low Vol Ranking      │    │  • Competitive Intel (Claude)    │    │
│  │  • Regime Detection     │    │  • Synthesis Agent (Claude)      │    │
│  └─────────────────────────┘    └─────────────────────────────────┘    │
│                    │                              │                      │
│                    └──────────────┬───────────────┘                      │
│                                   ▼                                      │
│                    ┌─────────────────────────────┐                       │
│                    │    Composite Signal         │                       │
│                    │    Construction             │                       │
│                    └─────────────────────────────┘                       │
│                                   │                                      │
│                                   ▼                                      │
│                    ┌─────────────────────────────┐                       │
│                    │   Portfolio Optimizer       │                       │
│                    │   (CVXPY + Gurobi)          │                       │
│                    └─────────────────────────────┘                       │
│                                   │                                      │
│                                   ▼                                      │
│                    ┌─────────────────────────────┐                       │
│                    │   Risk Management           │                       │
│                    │   Dashboard                 │                       │
│                    └─────────────────────────────┘                       │
│                                   │                                      │
│                                   ▼                                      │
│                    ┌─────────────────────────────┐                       │
│                    │   Execution / OMS           │                       │
│                    └─────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────────────┘
```

## 9.2 Daily Operating Workflow

### Pre-Market (5:00 AM - 8:00 AM ET)

| Time | Activity | System |
|------|----------|--------|
| 5:00 AM | Ingest overnight Bloomberg pricing | Data Pipeline |
| 5:30 AM | Update spread curves, calculate DTS | Factor Engine |
| 6:00 AM | Process overnight SEC filings | Filing Analyst Agent |
| 6:30 AM | Process overnight transcripts | Earnings Analyst Agent |
| 7:00 AM | Update all factor scores | Factor Engine |
| 7:15 AM | Generate Cognitive Alpha Scores | Synthesis Agent |
| 7:30 AM | Calculate Composite Signals | Signal Engine |
| 7:45 AM | Run portfolio optimizer | Optimizer |
| 8:00 AM | Generate risk dashboard, flag breaches | Risk System |

### Market Hours (8:00 AM - 4:00 PM ET)

| Activity | Trigger | Response |
|----------|---------|----------|
| PM review of overnight AI alerts | 8:00 AM | Human review of flagged issuers |
| Intraday 8-K monitoring | Real-time | Alert on material events |
| Trade execution | Per optimizer output | Execute via OMS |
| Rating action monitoring | Real-time | Immediate review, potential trade |
| Market stress monitoring | Continuous | Alert if VIX > 25, spreads > threshold |

### Post-Market (4:00 PM - 6:00 PM ET)

| Time | Activity | System |
|------|----------|--------|
| 4:00 PM | Ingest closing prices | Data Pipeline |
| 4:30 PM | Process afternoon earnings calls | Earnings Analyst Agent |
| 5:00 PM | Reconcile positions | OMS / Accounting |
| 5:30 PM | Generate daily attribution | Performance System |
| 6:00 PM | Generate daily risk report | Risk System |

### Monthly Cycle

| Day | Activity |
|-----|----------|
| T-5 | Receive Bloomberg index rebalancing preview |
| T-4 | Update universe for index changes |
| T-2 | Finalize factor scores and Cognitive Alpha |
| T-1 | Run full optimization for month-end rebalance |
| T (Last BD) | Execute rebalance trades |
| T+1 | Reconcile, generate monthly attribution |

## 9.3 Launch Timeline

### Phase 1: Foundation (Q1 2026)

| Deliverable | Timeline | Dependencies |
|-------------|----------|--------------|
| Data infrastructure (Lakehouse) | Month 1-2 | Cloud setup, data contracts |
| Bloomberg SAPI integration | Month 1-2 | Bloomberg license |
| S&P Capital IQ integration | Month 1-2 | S&P contract |
| Factor engine (Value, Quality) | Month 2-3 | Data infrastructure |
| Basic Filing Analyst agent | Month 2-3 | LLM API access |
| Identifier mapping table | Month 1 | All data sources |

### Phase 2: Core Development (Q2 2026)

| Deliverable | Timeline | Dependencies |
|-------------|----------|--------------|
| Factor engine (Momentum, Low Vol) | Month 4 | Equity data linkage |
| All Cognitive Alpha agents | Month 4-5 | Phase 1 agents |
| Composite signal construction | Month 5 | All factors + agents |
| Portfolio optimizer | Month 5-6 | Signal engine |
| Backtesting framework | Month 4-6 | Point-in-time data |
| Historical backtest (2015-2025) | Month 6 | All components |

### Phase 3: Validation (Q3 2026)

| Deliverable | Timeline | Dependencies |
|-------------|----------|--------------|
| Walk-forward validation | Month 7 | Backtesting framework |
| Stress testing | Month 7 | Risk system |
| Paper trading (live signals, no execution) | Month 8-9 | All systems |
| Model validation documentation | Month 8-9 | SR 11-7 compliance |
| Investment committee approval | Month 9 | All validation |

### Phase 4: Live Launch (Q4 2026)

| Deliverable | Timeline | Dependencies |
|-------------|----------|--------------|
| Live pilot with seed capital ($25-50M) | Month 10 | IC approval |
| Performance monitoring | Month 10-12 | Live trading |
| Operational refinement | Month 10-12 | Live experience |
| Full launch | Month 12+ | Track record |
| Institutional marketing | Month 12+ | Performance data |

---

# 10. Competitive Differentiation

## 10.1 Current Market Landscape

### Smart Beta Credit Products (US)

| Product | AUM | Strategy | Limitation |
|---------|-----|----------|------------|
| VanEck ANGL | $3.1B | Fallen Angels | Single strategy, reactive |
| iShares FALN | $1.8B | Fallen Angels | Single strategy, reactive |
| Goldman GIGB | $637M | Quality Screen | Rules-based, no AI |
| iShares QLTA | $1.7B | Rating Filter | Simple screen, no alpha |
| WisdomTree SFIG | $1.0B | Fundamental Weight | Basic fundamental weighting |

**Key Finding:** No US-listed ETF implements true multi-factor credit investing.

### Leading Institutional Managers

| Manager | AUM (Credit) | Approach | Differentiation |
|---------|--------------|----------|-----------------|
| Robeco | €5B+ | Multi-factor systematic | 10+ year track record, 0.70 IR |
| AQR | ~$10B+ | Factor-based | Academic rigor, equity focus |
| BlackRock | >$100B | Factor indices | Scale, ETF distribution |
| PIMCO | >$300B | Fundamental active | Star managers, macro views |

**Robeco's Track Record:**
- QI Global Multi-Factor Credits: 45 bps annual outperformance
- Information Ratio: 0.70
- Correlation with fundamental managers: -23%

### Gap Analysis

| Capability | Existing Products | SentimentAlpha |
|------------|-------------------|----------------|
| Multi-factor integration | Robeco only (not US product) | ✓ |
| AI/NLP credit analysis | None | ✓ |
| Real-time filing analysis | None | ✓ |
| Deception detection | None | ✓ |
| Covenant monitoring | None | ✓ |
| Narrative memory | None | ✓ |
| Regime-adaptive weights | Limited | ✓ |

## 10.2 Why SentimentAlpha Wins

### vs. Traditional Smart Beta (BlackRock, Invesco, WisdomTree)

| Dimension | Traditional Smart Beta | SentimentAlpha |
|-----------|------------------------|----------------|
| Factor construction | Static, rules-based | Dynamic, ML-enhanced |
| Rebalancing | Quarterly/Monthly | Monthly + Event-driven |
| Information sources | Structured data only | Structured + Unstructured |
| Filing analysis | None | Full 10-K/10-Q processing |
| Management assessment | None | Tone, credibility, deception |
| Value trap avoidance | None | AI-driven quality overlay |

**Key Advantage:** SentimentAlpha processes information that smart beta products cannot access—management credibility, filing changes, covenant stress—creating alpha from genuinely differentiated sources.

### vs. Traditional Active Managers (PIMCO, DoubleLine, Western)

| Dimension | Traditional Active | SentimentAlpha |
|-----------|-------------------|----------------|
| Coverage | 30-50 issuers deep | 1,000+ issuers consistent |
| Analysis speed | Days-weeks | Hours |
| Consistency | Analyst-dependent | Systematic |
| Key-person risk | High | None |
| Fees | 50-75 bps | 30-40 bps target |
| Capacity | Limited by headcount | Scalable |

**Key Advantage:** SentimentAlpha provides institutional-quality credit analysis across the entire IG universe—something no human team can achieve.

### vs. Quant Credit Managers (AQR, Robeco)

| Dimension | Quant Credit | SentimentAlpha |
|-----------|--------------|----------------|
| Data sources | Structured only | Structured + LLM-processed unstructured |
| Filing analysis | Keywords at best | Full comprehension |
| Earnings analysis | Sentiment scores | Deception detection, evasion, credibility |
| Covenant monitoring | None | Real-time tracking |
| Factor construction | Traditional | AI-enhanced |
| Alpha sources | 4 factors | 4 factors + Cognitive Alpha |

**Key Advantage:** By adding Cognitive Alpha to proven factor foundations, SentimentAlpha generates alpha from an additional, uncorrelated source that pure quant managers miss.

## 10.3 Barriers to Entry

### Sustainable Competitive Advantages

**1. Prompt Engineering IP**
- Months of iteration to achieve reliable credit analyst output from LLMs
- Credit-specific prompt libraries, chain-of-thought structures
- Validated against human analyst judgments
- Continuously refined based on prediction accuracy

**2. Multi-Agent Architecture**
- Complex coordination of specialized agents
- Conflict resolution protocols
- Confidence calibration across agents
- Not replicable from documentation alone

**3. Narrative Memory Database**
- Years of accumulated issuer-level context
- Management credibility scores based on promise tracking
- Historical commitment fulfillment data
- Grows more valuable over time (network effect)

**4. Validation Dataset**
- Proprietary labeled examples of credit analyst judgments
- Human expert annotations for model calibration
- Backtested predictions with outcomes
- Expensive and time-consuming to replicate

**5. Factor + AI Integration Know-How**
- Optimal weighting between quantitative and cognitive signals
- Regime-aware adjustment protocols
- Value trap identification methodology
- Transaction cost aware implementation

---

# 11. Expected Performance Characteristics

## 11.1 Return and Risk Targets

### Performance Targets

| Metric | Target | Basis |
|--------|--------|-------|
| Gross Excess Return (annualized) | +80 to +150 bps | Factor premia + Cognitive Alpha |
| Net Excess Return (after fees/costs) | +40 to +80 bps | After 30-40 bps fees, 30 bps TC |
| Tracking Error | 100 - 150 bps | Optimal for IR maximization |
| Gross Information Ratio | 0.70 - 1.00 | Robeco achieves 0.70 |
| Net Information Ratio | 0.40 - 0.60 | Conservative after costs |
| Sharpe Ratio (absolute) | 0.8 - 1.2 | Benchmark ~0.5 + alpha |
| Hit Rate (% months outperforming) | 55 - 60% | Consistent with IR target |

### Risk Targets

| Metric | Target | Rationale |
|--------|--------|-----------|
| Maximum Drawdown vs Benchmark | <1.5x | Quality factor provides protection |
| VaR (95%, 1-month) | 2.0 - 3.0% | Consistent with TE target |
| CVaR (95%, 1-month) | 2.5 - 4.0% | Tail risk controlled |
| Maximum Single-Month Underperformance | <150 bps | 3-sigma event |

### Comparison to Academic Benchmarks

| Source | Reported Performance | Notes |
|--------|---------------------|-------|
| Houweling & Van Zundert (2017) | Sharpe 1.75-1.80 (Value) | Long-short, gross |
| Israel, Palhares & Richardson (2018) | Sharpe 1.11-1.21 (Quality) | Long-short, gross |
| Robeco Live Track Record | IR 0.70 (Multi-factor) | Long-only, net |
| Jostova et al. (2013) | 0.55% monthly alpha (Momentum) | IG cross-asset |

**SentimentAlpha targets are conservative relative to academic findings** because:
- We use long-only (not long-short)
- We account for realistic transaction costs
- We apply haircut to backtested returns
- We target robustness over return maximization

## 11.2 Alpha Source Decomposition

### Expected Gross Alpha by Source

| Source | Expected Contribution | Confidence |
|--------|----------------------|------------|
| Value Factor | 25-40 bps | High (extensive literature) |
| Quality Factor | 20-35 bps | High (crisis alpha documented) |
| Momentum Factor (Cross-Asset) | 15-30 bps | Medium-High (less IG-specific research) |
| Low Volatility Factor | 10-20 bps | Medium (anomaly well-documented) |
| **Subtotal: Factor Alpha** | **70-125 bps** | — |
| Cognitive Alpha (Filing Analysis) | 10-20 bps | Medium (novel, limited history) |
| Cognitive Alpha (Earnings Analysis) | 10-20 bps | Medium-High (academic support) |
| Cognitive Alpha (Value Trap Avoidance) | 5-15 bps | Medium (interaction effect) |
| **Subtotal: Cognitive Alpha** | **25-55 bps** | — |
| **Gross Alpha Total** | **95-180 bps** | — |
| Less: Transaction Costs | (25-35 bps) | — |
| Less: Management Fee | (30-40 bps) | — |
| **Net Alpha** | **40-105 bps** | — |

### Factor-Cognitive Interaction Effects

The Cognitive Alpha Layer enhances factor performance through:

**1. Value Trap Avoidance (-20 to -30 bps drag eliminated)**
- Traditional value strategies buy cheap-but-deteriorating credits
- Cognitive Alpha flags deteriorating narratives, covenant stress
- Avoiding value traps improves Value factor Sharpe by ~0.2

**2. Quality Amplification (+10 to +15 bps)**
- AI identifies quality improvements before financial statements reflect them
- Early detection of turnaround candidates
- Management credibility scores enhance Quality factor

**3. Momentum Confirmation (+5 to +10 bps)**
- AI validates momentum signals with fundamental context
- Reduces false positives from noise trading
- Cognitive confirmation improves hit rate

## 11.3 Performance by Market Environment

### Expected Alpha by Regime

| Environment | Expected Alpha | Primary Drivers | Factor Behavior |
|-------------|----------------|-----------------|-----------------|
| Risk-On / Spread Tightening | +80 to +150 bps | Value, Momentum | Value outperforms, Quality lags |
| Stable / Range-Bound | +60 to +100 bps | All factors balanced | Carry-like returns, Cognitive Alpha shines |
| Risk-Off / Spread Widening | +20 to +60 bps | Quality, Low Vol | Quality outperforms, Value lags |
| Crisis (GFC-like) | -20 to +40 bps | Quality, Early Warning | Defensive tilt limits drawdown |

### Regime Analysis Detail

**Risk-On Environment (Bull Market)**
- Value factor captures spread tightening in cheap credits
- Momentum captures trend continuation
- Cognitive Alpha identifies improving credits early
- **Risk:** Quality drag if spreads tighten uniformly

**Stable Environment (Range-Bound)**
- All factors generate modest positive alpha
- Cognitive Alpha differentiates within-bucket
- Low turnover minimizes transaction costs
- **Ideal environment** for strategy

**Risk-Off Environment (Bear Market)**
- Quality factor provides crisis alpha
- Low Volatility factor outperforms
- Regime detection shifts weights defensively
- **Risk:** Value and Momentum underperform

**Crisis Environment (Severe Stress)**
- Maximum defensive positioning
- Quality factor protects capital
- Cognitive Alpha Early Warning identifies deteriorating credits before downgrades
- **Risk:** May underperform briefly if quality spreads less than expected
- **Goal:** Maximum drawdown <1.5x benchmark

---

# 12. Conclusion

SentimentAlpha represents a generational opportunity in credit investing. The strategy combines:

**Proven Quantitative Foundations:**
- Four academically-validated credit factors (Value, Quality, Cross-Asset Momentum, Low Volatility)
- Factor weights optimized based on 20+ years of research
- Regime-adaptive positioning for drawdown protection
- DTS-neutral construction for benchmark-relative management

**Frontier AI Capabilities:**
- Five specialized AI agents performing institutional-quality credit analysis
- Processing of 70,000+ word filings within hours of release
- Deception detection using peer-reviewed linguistic methodology
- Narrative memory tracking management credibility over time
- Early warning signals 2-4 quarters before rating actions

**Institutional-Grade Implementation:**
- Complete data infrastructure (Bloomberg SAPI, S&P Capital IQ, S&P Machine Readable)
- Point-in-time backtesting with survivorship bias mitigation
- Statistical significance standards (Harvey-Liu-Zhu t-stat ≥ 3.0)
- Walk-forward validation across multiple credit cycles
- SR 11-7 compliant model risk management

**Compelling Market Opportunity:**
- $6.5 trillion IG corporate bond market
- Smart beta penetration <0.03% (vs. 10%+ in equities)
- No US-listed product combines multi-factor + AI capabilities
- Institutional demand for systematic, AI-enhanced strategies is accelerating

**Performance Expectations:**
- Gross Information Ratio: 0.70 - 1.00
- Net Information Ratio: 0.40 - 0.60
- Net Excess Return: +40 to +80 bps annually
- Maximum Drawdown vs Benchmark: <1.5x

The window for building this capability is now. Frontier LLMs have reached the threshold of genuine financial reasoning. The smart beta credit market remains dramatically underserved. First-mover advantage in AI-native credit analysis will compound over time as Narrative Memory databases and validated prompt libraries become increasingly valuable.

SentimentAlpha is designed to capture this opportunity—delivering consistent, risk-adjusted excess returns while pioneering the future of credit investing.

---

# Appendix A: Academic References

## Factor Investing in Credit

1. **Houweling, P. & Van Zundert, J. (2017).** "Factor Investing in the Corporate Bond Market." *Financial Analysts Journal*, 73(2), 100-115. [Graham & Dodd Award Winner]

2. **Israel, R., Palhares, D. & Richardson, S. (2018).** "Common Factors in Corporate Bond Returns." *Journal of Investment Management*, 16(2), 17-46.

3. **Jostova, G., Nikolova, S., Philipov, A. & Stahel, C. (2013).** "Momentum in Corporate Bond Returns." *Review of Financial Studies*, 26(7), 1649-1693.

4. **Bai, J., Bali, T. & Wen, Q. (2019).** "Common Risk Factors in the Cross-Section of Corporate Bond Returns." *Journal of Financial Economics*, 131(3), 619-642.

## AI and NLP in Finance

5. **Kim, A., Muhn, M. & Nikolaev, V. (2024).** "Financial Statement Analysis with Large Language Models." *Working Paper*, University of Chicago Booth School of Business.

6. **Larcker, D. & Zakolyukina, A. (2012).** "Detecting Deceptive Discussions in Conference Calls." *Journal of Accounting Research*, 50(2), 495-540.

7. **Loughran, T. & McDonald, B. (2011).** "When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks." *Journal of Finance*, 66(1), 35-65.

8. **Araci, D. (2019).** "FinBERT: Financial Sentiment Analysis with Pre-trained Language Models." *arXiv preprint arXiv:1908.10063*.

## Credit Risk Modeling

9. **Altman, E. (1968).** "Financial Ratios, Discriminant Analysis and the Prediction of Corporate Bankruptcy." *Journal of Finance*, 23(4), 589-609.

10. **Merton, R. (1974).** "On the Pricing of Corporate Debt: The Risk Structure of Interest Rates." *Journal of Finance*, 29(2), 449-470.

11. **Bharath, S. & Shumway, T. (2008).** "Forecasting Default with the Merton Distance to Default Model." *Review of Financial Studies*, 21(3), 1339-1369.

## Backtesting and Statistical Rigor

12. **Harvey, C., Liu, Y. & Zhu, H. (2016).** "...and the Cross-Section of Expected Returns." *Review of Financial Studies*, 29(1), 5-68.

13. **Bailey, D., Borwein, J., López de Prado, M. & Zhu, Q. (2014).** "Pseudo-Mathematics and Financial Charlatanism: The Effects of Backtest Overfitting on Out-of-Sample Performance." *Notices of the AMS*, 61(5), 458-471.

---

# Appendix B: Bloomberg Field Reference

## Spread and Yield Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| YAS_OAS_SPREAD | Option-Adjusted Spread (bps) | Value factor, DTS |
| Z_SPRD_MID | Zero-Volatility Spread (bps) | Alternative spread |
| YLD_YTM_MID | Yield to Maturity (%) | Yield analysis |
| YLD_YTW_MID | Yield to Worst (%) | Callable bonds |
| YAS_ASW_SPREAD | Asset Swap Spread (bps) | Relative value |

## Duration Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| DUR_ADJ_MID | Modified Duration (years) | Duration constraint |
| EFFECTIVE_DUR | Effective Duration (years) | Rate sensitivity |
| SPREAD_DUR | Spread Duration (years) | DTS calculation |
| OAS_SPREAD_DUR | OAS Spread Duration (years) | Credit sensitivity |
| DUR_TO_WORST | Duration to Worst (years) | Callable bonds |

## Rating Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| RTG_SP | S&P Rating (string) | Quality factor |
| RTG_MOODY | Moody's Rating (string) | Quality factor |
| RTG_FITCH | Fitch Rating (string) | Quality factor |
| RTG_SP_LT_LC_ISSUER_CREDIT | Issuer Credit Rating | Issuer-level |
| COMPOSITE_RATING | Composite Rating | Universe filter |

## Liquidity Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| BVAL_MID_PRICE | BVAL Evaluated Price | Fair value |
| BVAL_SCORE | BVAL Quality Score (1-10) | Liquidity filter |
| PX_LAST | Last Traded Price | Execution |
| PX_BID / PX_ASK | Bid/Ask Prices | Transaction cost |
| PX_VOLUME | Trading Volume | Liquidity |

## Reference Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| AMT_OUTSTANDING | Amount Outstanding ($M) | Universe filter |
| ISSUE_DT | Issue Date | Age filter |
| MATURITY | Maturity Date | Universe filter |
| INDUSTRY_SECTOR | Bloomberg Sector | Sector constraint |
| BICS_LEVEL_3_SECTOR_NAME | BICS Sector | Peer grouping |
| TICKER | Issuer Ticker | Identifier |
| ID_CUSIP | CUSIP | Cross-reference |
| ID_ISIN | ISIN | Cross-reference |
| EQY_FUND_TICKER | Related Equity Ticker | Momentum factor |

## Index Fields

| Field | Description | Use Case |
|-------|-------------|----------|
| INDX_MEMBERS | Index Constituents | Universe |
| INDX_MWEIGHT | Index Weights | Benchmark |
| INDEX_PROJECTED_MEMBERS | Rebalancing Preview | Pre-trade |

---

# Appendix C: S&P Capital IQ Field Reference

## Coverage and Leverage

| Metric | Mnemonic | Formula |
|--------|----------|---------|
| Interest Coverage | IQ_EBIT / IQ_INTEREST_EXP | EBIT / Interest |
| Net Debt / EBITDA | IQ_NET_DEBT_EBITDA | (Debt - Cash) / EBITDA |
| Total Debt / EBITDA | IQ_TOTAL_DEBT_EBITDA | Debt / EBITDA |
| Total Debt / Capital | IQ_TOTAL_DEBT_CAPITAL | Debt / (Debt + Equity) |

## Profitability

| Metric | Mnemonic | Formula |
|--------|----------|---------|
| Gross Profit | IQ_GP | Revenue - COGS |
| Gross Margin | IQ_GP_MARGIN | GP / Revenue |
| EBITDA | IQ_EBITDA | Operating Income + D&A |
| EBITDA Margin | IQ_EBITDA_MARGIN | EBITDA / Revenue |
| Return on Assets | IQ_RETURN_ASSETS | Net Income / Total Assets |
| Return on Equity | IQ_RETURN_EQUITY | Net Income / Equity |

## Balance Sheet

| Metric | Mnemonic | Description |
|--------|----------|-------------|
| Total Assets | IQ_TOTAL_ASSETS | Total Assets |
| Total Liabilities | IQ_TOTAL_LIAB | Total Liabilities |
| Shareholders' Equity | IQ_TOTAL_EQUITY | Total Equity |
| Working Capital | IQ_WORKING_CAP | CA - CL |
| Retained Earnings | IQ_RETAINED_EARN | Retained Earnings |
| Cash & Equivalents | IQ_CASH_ST_INVEST | Cash + Short-term Investments |
| Total Debt | IQ_TOTAL_DEBT | All Debt Obligations |

## Income Statement

| Metric | Mnemonic | Description |
|--------|----------|-------------|
| Revenue | IQ_TOTAL_REV | Total Revenue |
| EBIT | IQ_EBIT | Earnings Before Interest & Tax |
| Interest Expense | IQ_INTEREST_EXP | Interest Expense |
| Net Income | IQ_NI | Net Income |
| Diluted EPS | IQ_DILUT_EPS_EXCL | Diluted EPS |

---

*— End of SentimentAlpha Portfolio Strategy v2.0 —*
