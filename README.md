# Prediction Market Research Lab

A Python research and automation environment for prediction markets, event contracts, and short-duration crypto/event-driven markets. The project focuses on data ingestion, normalization, research, backtesting, execution simulation, reporting, and a cautious path toward paper or live execution.

This repository is an independent research lab. It adapts and extends open-source prediction-market backtesting ideas while I reshape the codebase, docs, and research workflow around my own priorities.

## Project overview

The goal is not a black-box trading bot. The goal is a trustworthy research stack for collecting market data, normalizing it, testing assumptions, simulating execution, and evaluating strategies before any live trading is considered.

Typical questions this lab is built to answer:

* Is there a measurable edge in a specific event market?
* How well do market prices calibrate against outcomes?
* What happens after fees, slippage, spread, latency, and fill assumptions?
* Can a strategy survive realistic execution constraints?
* Which markets, time windows, or event types produce repeatable signals?

## Why prediction markets need a different research setup

Prediction markets and event contracts behave differently from spot or equity markets. Prices often represent implied probabilities, markets can be short-duration, liquidity can be thin, and execution assumptions matter as much as signal logic.

A research setup for these markets needs:

* L2 order-book replay rather than quote-only backtests
* venue-specific fee and settlement rules
* honest handling of partial fills, latency, and stale book state
* separation between strategy logic and execution assumptions

## Core capabilities

### Market data ingestion

Pluggable adapters and vendor loaders for historical replay data.

Implemented today:

* Polymarket L2 book replay through PMXT raw archives and Telonex full-book parquet
* local-first vendor mirrors, filtered replay caches, and archive/API fallbacks
* Rust-native staged loading for PMXT and Telonex with progress reporting

Planned or partial:

* Kalshi adapter and fee-model plumbing exists, but there is no public Kalshi L2 backtest path yet
* additional exchange adapters after the Polymarket loading path stays stable

### Normalized market schema

Market replay is centered on NautilusTrader `OrderBookDeltas`, trade ticks for execution evidence, and shared runner/config objects rather than one-off per-venue scripts.

### Backtesting

L2-native backtests run through NautilusTrader with explicit runner files under `backtests/`, portfolio/joint-market experiments, and parameter-search optimizers.

### Execution simulation

The framework models maker/taker fees, spread and slippage assumptions, latency, queue-position effects where configured, partial fills, position sizing, P&L, and drawdown metrics.

### Research notebooks

Jupyter notebooks under `backtests/` support exploratory analysis, optimizer research, and joint-portfolio studies.

### Dashboard and reporting

There is no standalone Streamlit dashboard yet. The repo does emit terminal summaries and optional HTML summary reports with Bokeh/Plotly panels for strategy performance, P&L, drawdown, and market-level breakdowns.

### Safe path toward automation

Live trading is not enabled by default. `live/` contains sandbox plumbing and example runners for studying short-duration Polymarket workflows. Controlled live execution remains a later step.

## Suggested architecture

```text
                 ┌──────────────────────┐
                 │ Market / Event APIs   │
                 │ Polymarket vendors    │
                 │ PMXT / Telonex        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Data Adapters         │
                 │ loaders, caches, APIs │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Normalization Layer   │
                 │ BookReplay, metadata  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Local Storage         │
                 │ parquet, DuckDB, cache│
                 └──────────┬───────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
 ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
 │ Backtesting    │ │ Execution Sim  │ │ Research       │
 │ NautilusTrader │ │ fees/fills/    │ │ notebooks &    │
 │ runners        │ │ latency        │ │ optimizers     │
 └───────┬────────┘ └───────┬────────┘ └───────┬────────┘
         │                  │                  │
         └──────────────────┼──────────────────┘
                            ▼
                 ┌──────────────────────┐
                 │ Reports / summaries   │
                 │ terminal + HTML       │
                 └──────────────────────┘
```

## Tech stack

* Python 3.13 recommended (`3.12+` supported)
* [NautilusTrader](https://nautilustrader.io/) for L2 backtesting
* Rust extension in `crates/` for staged PMXT/Telonex loading
* [uv](https://docs.astral.sh/uv/) for environment management
* DuckDB, parquet, Optuna, Bokeh, Plotly, Jupyter
* MkDocs for detailed operational documentation in `docs/`

## Project structure

```text
prediction-market-backtesting/
├── README.md
├── main.py                 # interactive launcher for backtests and sandbox runners
├── Makefile                # install, native build, cache, download helpers
├── backtests/              # public runners and research notebooks
├── strategies/             # strategy implementations
├── prediction_market_extensions/
│   ├── adapters/           # Polymarket, Kalshi, replay helpers
│   ├── backtesting/        # runner, optimizer, data-source plumbing
│   └── analysis/           # plotting and reporting helpers
├── crates/                 # Rust data-loading extension
├── live/                   # sandbox runners and model artifacts
├── scripts/                # download and maintenance utilities
├── docs/                   # setup, vendors, execution, testing guides
└── tests/
```

## Current status

This repository is an active research and engineering codebase, not a README-only scaffold. Substantial backtesting, data-loading, optimizer, and reporting code is already present.

It is also a work-in-progress adaptation. I am continuing to rebrand docs, trim upstream-specific references, and align the public surface with this lab's goals. Some archived private research runners remain for study only and should not be treated as current trading edges.

Operational details live in [`docs/`](docs/index.md), including setup, vendor notes, runner contracts, execution modeling, and testing.

## Quick start

```bash
git clone https://github.com/evo-ai/prediction-market-backtesting.git
cd prediction-market-backtesting

make install
make native-develop
make backtest
```

See [`docs/setup.md`](docs/setup.md) for prerequisites, cache defaults, and first-run notes.

## Roadmap

* [x] Polymarket L2 book backtests with PMXT and Telonex vendors
* [x] fee, latency, and fill modeling in public runners
* [x] optimizer and notebook research surfaces
* [x] HTML summary reporting
* [x] live sandbox plumbing for short-duration Polymarket study
* [ ] Kalshi L2 historical replay and public runner path
* [ ] additional exchange adapters
* [ ] standalone dashboard UI
* [ ] paper-trading mode with stronger controls
* [ ] controlled live execution module

See [`docs/project-status.md`](docs/project-status.md) for known issues and active limitations.

## Risk disclaimer

This project is for research and simulation only. It does not provide financial advice and does not guarantee trading performance. Live execution should only be added after proper testing, controls, risk limits, and compliance review.

## Attribution

This project references and adapts ideas and code from open-source prediction-market and backtesting work, including [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) and LGPL-covered files listed in [`NOTICE`](NOTICE). Third-party code and dependencies remain governed by their respective licenses.

This repository is being developed as an independent research lab focused on event-market data systems, simulation, and automation. See [`docs/license.md`](docs/license.md) for scope details.
