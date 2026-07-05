# Docs Index

This repository is documented around two active operating assumptions:

- vendor-backed historical data is local-first: mirror PMXT raw archive hours
  and Telonex full-book parquet parts onto local disk, then replay through
  L2-native adapters
- public Python backtest runners expose `run()` and build their explicit
  experiment inputs inline: `MarketDataConfig`, `BookReplay`, strategy configs,
  `ExecutionModelConfig`, `MarketReportConfig`, and either
  `build_replay_experiment(...)` or `ParameterSearchExperiment(...)`

PMXT uses local raw files plus remote archives instead of a separate service
surface. Telonex uses materialized `OrderBookDeltas` replay cache, `api:` as
the public-runner first source, and a local Hive-partitioned full-book mirror as
a fallback. The primary operating docs are grouped under Core Framework;
optimizer research and ledger replay are grouped under Advanced / Experiments.

##### Start Here

- [Setup](setup.md)

##### Core Framework

- [Backtests And Runners](backtests.md)
- [Sandbox And Live Runners](live.md)
- [Data Loading](data-loading.md)
- [Data Vendors And Local Mirrors](data-vendors.md)
- [Vendor Fetch Sources And Timing](vendor-fetch-sources.md)
- [Execution Modeling](execution-modeling.md)
- [Plotting](plotting.md)
- [Testing](testing.md)

##### Advanced / Experiments

- [Research And Optimizers](research.md)
- [Polymarket Account Ledger Replay](account-ledger-replay.md)

##### Project

- [Project Status](project-status.md)
- [License Notes](license.md)

### Attribution

Detailed operational docs in this tree describe the current research-lab
codebase. Some implementation files were adapted from open-source
prediction-market and NautilusTrader examples; see `NOTICE` and
[`license.md`](license.md) for license scope and upstream lineage.
