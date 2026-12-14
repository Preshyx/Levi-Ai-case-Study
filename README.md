# Levi — AI-Powered Trading Intelligence

**Project T4 | Independent product engineering case study**

Levi is an independently developed AI-assisted algorithmic trading platform being built to help traders analyse markets, research trading strategies, evaluate risk, and make more disciplined trading decisions.

The goal is not simply to create another indicator or trading bot. Levi is being designed as a connected trading-intelligence workflow: market data and economic context feed analysis; research produces strategy candidates; validation evaluates those candidates; and risk controls govern whether a trade should be considered at all.

**This is a public case study, not the product's source-code repository.** Levi's proprietary implementation, strategy logic, private datasets, credentials, and sensitive architecture remain private.

## The problem Levi is designed to address

Trading decisions are often split across disconnected tools: charts, indicators, economic calendars, strategy testers, risk calculators, and broker terminals. This can make it difficult to evaluate the full context behind a trade or to apply consistent rules.

Levi aims to bring these parts into one coherent workflow, with particular emphasis on evidence, validation, and capital preservation.

## What Levi is designed to do

### 1. Market analysis and intelligence

Levi's market-intelligence layer is designed to interpret market data rather than rely on a single indicator.

Areas of work include:

- Technical indicator calculations and combinations.
- Market-condition and regime analysis.
- Price-structure and momentum context.
- Multi-timeframe and multi-market analysis as the platform expands.
- A clear option to identify conditions where available evidence does not justify a trade.

The broader product vision includes support for a large indicator library. Indicator availability and validation are developed incrementally; this page does not claim that every planned indicator or market is already production-ready.

### 2. Fundamental and economic intelligence

Levi is being developed to consider economic information alongside price data.

The engineering work includes economic-data integration and calendar-provider components, with attention to:

- Economic releases and their timestamps.
- Historical economic observations.
- Release revisions and point-in-time data considerations.
- The relationship between economic events and market conditions.

This matters because historical research can be misleading if it uses revised economic figures or information that was not available at the time of a simulated decision. Levi's design therefore treats timing and data provenance as important parts of research quality.

### 3. AI-assisted strategy research

Levi includes a strategy-research direction intended to generate and organise strategy hypotheses from market evidence.

The intended workflow is:

1. Identify a market behaviour or condition worth investigating.
2. Form a strategy hypothesis.
3. Define the rules and assumptions clearly.
4. Send the candidate through a separate validation process.
5. Retain research outcomes and evidence for later review.

A generated idea is **not** treated as an approved trading strategy. This separation is a deliberate design choice: idea generation and deployment approval are different responsibilities.

### 4. Strategy validation and testing discipline

Levi's validation work is designed to reduce the risk of accepting strategies that only look good in a narrow historical sample.

The intended evaluation process includes:

- Realistic spread, commission, and slippage assumptions.
- In-sample and out-of-sample evaluation.
- Walk-forward testing.
- Robustness and sensitivity checks.
- Risk and drawdown assessment.
- Demo or forward testing before any live consideration.

The current validation implementation has been developed in stages, and some testing has been limited to synthetic data. The full real-market validation workflow remains an area of ongoing development. No profitability or live-performance claim is made.

### 5. Risk management and capital preservation

Risk management is a core system responsibility, not an optional add-on.

The design includes work on:

- Trade-level risk constraints.
- Portfolio exposure and account-level controls.
- Configurable trading rules.
- Daily and maximum-loss boundaries.
- Execution checks and auditability.
- A **NO TRADE** outcome when conditions or evidence do not meet the required standard.

The objective is to prevent strategy activity from taking priority over risk limits. These controls still require continued integration and testing before production use.

### 6. Mobile charting and trader experience

Levi also has a cross-platform mobile application built with React Native and Expo.

The prototype work includes:

- Interactive candlestick chart rendering.
- Touch-based chart navigation and zoom.
- Crosshair interaction.
- Technical overlays and indicators.
- Drawing tools.
- Historical chart replay for reviewing past price action.
- A Levi analysis panel intended to work from the chart data available to it.

The chart experience uses TradeCanvas as a rendering component. TradeCanvas itself is not a market-data provider; live prices require a separate, appropriately licensed data feed or broker connection. The mobile chart and data-feed integration are developed as separate concerns.

## How the system fits together

At a high level, Levi is organised around a sequence of responsibilities:

1. **Data acquisition** — obtain market and economic information.
2. **Data validation** — check data quality, completeness, and timing.
3. **Market intelligence** — calculate indicators and interpret market conditions.
4. **Strategy research** — formulate and record candidate hypotheses.
5. **Strategy validation** — test candidates against defined evidence and risk requirements.
6. **Risk governance** — determine whether a proposed trade is permitted.
7. **Execution layer** — connect approved decisions to broker execution, subject to account controls.
8. **User application** — present charts, analysis, and controls through the mobile experience.

This separation is intended to make the system easier to test, audit, and improve without allowing a research component to bypass risk or execution safeguards.

## Engineering work and technology

| Area | Engineering work |
|---|---|
| Backend and research | Python services, CLI workflows, strategy research and validation components |
| Market data | Data acquisition, validation, and market-data services |
| Economic data | Integrations and provider components for FRED/ALFRED, BLS, and BEA data |
| Persistence | PostgreSQL foundation and a research knowledge store |
| Mobile application | React Native, Expo, and TypeScript |
| Charting | TradeCanvas integration for interactive chart rendering |
| Quality | Automated tests, data contracts, and validation workflows |
| Development workflow | Git, GitHub, and VS Code |

## Design advantages

The following are intended advantages of Levi's architecture, not claims of proven trading results:

- **A connected workflow:** analysis, research, validation, risk, and execution are treated as related but separate stages.
- **Evidence before deployment:** a strategy hypothesis must be evaluated rather than being sent straight to a live account.
- **More complete market context:** technical information is designed to sit alongside economic and fundamental data.
- **Risk-first decisions:** the system can decline to trade instead of forcing an entry.
- **Research traceability:** a knowledge store and evidence-oriented workflow help preserve what was tested and why.
- **A mobile-first interface:** charting and analysis are being developed for a cross-platform application.
- **Room to expand:** the architecture is intended to support additional markets and capabilities without making the initial XAUUSD-focused work dependent on them.

## Development status and transparency

Levi is an ongoing independent engineering project. Components have been implemented at different stages, while integration, real-market validation, broker connectivity, and production hardening continue to evolve.

This case study describes the product vision and engineering work completed or underway. It does not imply that every capability is complete, that the platform is production-ready, or that it has achieved any particular trading return. No live account results or independently verified profitability are represented.

## Intellectual property and security

This public repository contains documentation only. It intentionally excludes:

- Levi and Project T4 source code.
- Proprietary trading strategies, rules, and sensitive parameters.
- Broker credentials, account identifiers, and access tokens.
- Private market datasets and internal research records.
- Sensitive infrastructure, deployment, and execution details.

## Disclaimer

Levi is a software engineering and trading-research project. It is not investment advice and does not guarantee profits. Algorithmic trading involves substantial risk. Any live deployment requires independent validation, controlled forward testing, secure broker integration, operational safeguards, and appropriate regulatory review.
