# Project Status

## Roadmap

- [x] multi-market support within strategies
- [x] position sizing helpers in public runners
- [x] Polymarket fee modeling
- [x] Polymarket L2 order-book backtests
- [x] PMXT raw archive workflow with local mirrors, archive fallback, filtered replay cache, and incremental downloader reruns
- [x] Rust-native staged data loading for PMXT and Telonex
- [x] HTML summary reporting and optimizer research surfaces
- [x] live sandbox plumbing for short-duration Polymarket study
- [ ] fuller maker realism where L3/MBO data is unavailable
- [ ] Kalshi L2 order-book backtests once historical book data and a public replay path exist
- [ ] additional exchange adapters after the Polymarket loading path stays stable
- [ ] standalone dashboard UI
- [ ] paper-trading mode with stronger controls
- [ ] controlled live execution module

## Known Issues

- The archived `backtests/private/` and `strategies/private/` source is
  published for study, not as a current trading edge. These runners capture old
  Telonex BTC 5m, general-market, and resolved-sports research surfaces. They
  can require Telonex API access, local Telonex cache coverage, and substantial
  replay memory. Market structure, public feed behavior, Polymarket constraints,
  and model relevance have drifted since the recorded research runs.
- The archived BTC snapshot model bundle is the only private strategy family
  wired into live sandbox runners. Re-training the included JSON profiles
  requires local Telonex Polymarket book snapshots and Telonex Binance spot
  parquet caches that are not shipped with the repository; cross-asset profiles
  need matching ETH, SOL, or XRP spot caches. The archived cache-hydration
  helpers can populate those paths for users with Telonex API access, but exact
  reproduction still depends on historical Telonex file availability and
  matching the original environment settings. The companion walk-forward and
  runner-validation scripts also require compatible dataset/model artifacts
  produced by the research workflow.
- Kalshi is not currently exposed as a public runnable backtest path. The repo
  still contains Kalshi instrument, trade/candlestick loader, fee-model, and
  research helper components, but the built-in replay adapter registry only
  exposes Polymarket PMXT and Telonex book replay adapters. Users should treat
  Kalshi as experimental adapter plumbing until real Kalshi L2 historical book
  data, a Kalshi replay adapter, and a public runner are added.
- There is no standalone Streamlit or web dashboard yet. Reporting today is
  terminal output plus optional HTML summary artifacts.

## Recently Fixed

This section tracks meaningful behavioral fixes in the active tree. Historical
upstream pull-request links were removed during the research-lab rebrand; use
git history for prior provenance.

- [x] L2-native `BookReplay` semantics with `OrderBookDeltas` plus trade-tick execution evidence
- [x] staged replay loading that prepares metadata first, book data second, and execution trade ticks last
- [x] settlement-aware result assembly and more conservative default fill assumptions
- [x] Telonex source fallthrough when one source fails instead of aborting the whole replay
- [x] PMXT raw-first workflows with direct archive fallback
- [x] public runners model queue position and static latency where configured
- [x] replay/report outputs distinguish requested windows from loaded windows
- [x] docs and tests guard against stale branch links and missing nav anchors
