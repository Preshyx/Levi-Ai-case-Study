# Levi — AI-Powered Algorithmic Trading Intelligence

**Project T4 | Public engineering case study**

Levi is an independently developed algorithmic trading intelligence platform. It is being designed to support market analysis, strategy research and validation, risk-aware trade decisions, and broker-connected execution.

This repository is a **public case study**, not the application source code. Proprietary implementation details, trading strategies, credentials, broker account information, private datasets, and internal architecture are intentionally excluded.

## Project goals

- Analyse market data using technical and quantitative methods.
- Support market-regime and indicator-based analysis.
- Research strategy hypotheses and evaluate them before deployment.
- Incorporate economic and fundamental information into market analysis.
- Apply portfolio-level risk controls and support a no-trade decision.
- Provide a mobile charting experience with historical chart interaction and replay.
- Keep execution and account access subject to explicit controls.

## Engineering areas

The project has involved work across several engineering areas:

| Area | Scope |
|---|---|
| Market data | Data acquisition, validation, and market-data services |
| Market intelligence | Indicators, market context, and regime-oriented analysis |
| Strategy research | Strategy hypothesis generation and research knowledge storage |
| Strategy validation | Testing and validation workflow before any strategy can be considered for deployment |
| Economic intelligence | Economic data and calendar integration, including historical data considerations |
| Risk management | Trade and portfolio constraints, with capital preservation as a primary design objective |
| Data persistence | PostgreSQL foundation and structured knowledge storage |
| Mobile application | Expo, React Native, TypeScript, and charting integration |

## Technology

- **Python** — research, data processing, and backend engineering
- **TypeScript** — application development
- **React Native / Expo** — cross-platform mobile application
- **PostgreSQL** — structured data storage
- **Git / GitHub** — version control and engineering workflow
- **TradeCanvas** — chart rendering integration

## Strategy governance

A core design principle is that a newly generated strategy is not automatically eligible for live deployment. Candidate strategies are intended to go through evaluation that includes realistic trading costs, out-of-sample and walk-forward testing, robustness checks, risk review, and forward/demo testing.

The system is also designed to allow a **no-trade** decision. Protecting capital takes priority over forcing a trade.

## Development status

Levi is an ongoing independent development project. Individual components have been implemented at different stages, while integration, validation, and mobile application work continue to evolve.

This page describes the project's goals and engineering scope. It does not claim that every capability is production-ready, that the system has achieved particular trading returns, or that any strategy is profitable. No live-performance results are represented here.

## Intellectual property and security

This public repository intentionally contains documentation only. It does not publish:

- Levi or Project T4 source code
- Proprietary strategy logic or parameters
- Broker credentials, account identifiers, or access tokens
- Private market datasets or internal research records
- Sensitive infrastructure or deployment details

## Disclaimer

Levi is a software engineering and research project, not a promise of investment performance or a recommendation to trade. Algorithmic trading involves substantial risk. Any trading system requires independent technical validation, controlled testing, and appropriate operational and regulatory review before real-money use.
