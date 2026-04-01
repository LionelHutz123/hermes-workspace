# GEX Screener Data Audit — April 1, 2026

## Executive Summary

Three critical issues found in the GEX screener data pipeline:

1. **Label Coverage Gap** — 132 pending signals had no forward returns computed. Fixed 62 via SQL. 70 remain (timing edge cases + recent signals).
2. **JSONB Schema Drift** — `suggested_contracts` field went through 3 schema versions. 97% of historical data is missing fields the current backtest code expects, causing silent failures.
3. **Dual Table Confusion** — 6 active code paths read from a legacy table with 517K rows instead of the canonical table with 2.5M rows. Backtests run on ~5x less data than available.

---

## 1. Label Coverage

### Current State (after fix)

| Table | Computed | Pending |
|-------|----------|---------|
| spy_options_opportunities | 542 | 27 |
| options_opportunities | 577 | 43 |

### What Was Done

- Computed forward_return_1h, forward_return_4h, forward_return_1d from price_bars_15m
- Computed MFE (max favorable excursion) and MAE (max adverse excursion) over 24h window
- Set hit_1h, hit_4h, hit_1d boolean flags based on directional accuracy
- Applied via SQL UPDATE with label_version='sql-v1'

### Remaining 70 Pending Signals

Breakdown by date:

| Date | SPY | Canonical | Reason |
|------|-----|-----------|--------|
| Feb 20 | 2 | — | Permanently stuck (no forward price data) |
| Mar 26-27 | 17 | — | Timing edge cases (no bar in tight 10-min window) |
| Mar 30-31 | 2 | — | Same timing issue |
| Apr 1 | 6 | 43 | Not enough elapsed time for 24h forward data |
| Mixed | — | 43 | IWM(15), QQQ(11), DIA(9), SPY(8) — same timing edge cases |

### Fix Approach

- Widen bar search window from ±5 min to ±15 min for the 1h/4h horizons
- For Apr 1 signals: wait until Apr 2 market close, then re-run
- For Feb 20 signals: mark as `label_status='failed'` permanently

---

## 2. JSONB Schema Drift — suggested_contracts

### Three Schema Versions

**v0 "no_expiration_date"** — 344 rows, Feb 23 - Mar 18
Fields: strategy_type, strike, dte, option_type, delta, mark, volume, open_interest, stop_price, stop_loss_pct (STRING "-40%")

**v1 "with_expiration_date"** — 82 rows, Mar 18 - Mar 23
Same as v0 + expiration_date. Still missing enriched fields.

**v3 "full"** — 12 rows, Mar 26 - Mar 31
Complete modern schema: symbol, strategy_type, selection_strategy, template_id, contract_rank_score, playbook, expiry_preference, strike, dte, expiration_date, option_type, delta, mark, bid, ask, stop_price, take_profit_price, profit_target_pct (numeric), stop_loss_pct (numeric), max_hold_minutes, volume, open_interest, spread_pct, moneyness, moneyness_pct, selection_evidence, asymmetry, asymmetry_score, reward_to_risk, break_even_distance_pct

### Silent Failures Caused by Drift

| Field Missing | Rows Affected | Impact |
|---------------|---------------|--------|
| expiration_date | 344 (v0) | OCC symbol construction fails; outcome matching falls back to proxy |
| bid/ask | 426 (v0+v1) | No spread context; mark derivation fails if mark is null |
| stop_loss_pct (type) | 414 (v0+v1) | String "-40%" coerced via exception handler, accidentally works |
| selection_evidence | 426 (v0+v1) | Policy filter returns empty → backtest picks DIFFERENT contract than live |
| contract_rank_score | 426 (v0+v1) | All old contracts tie at rank=0, defeating ranking logic |
| moneyness/moneyness_pct | 426 (v0+v1) | Cannot filter by moneyness in backtests |
| asymmetry_score | 426 (v0+v1) | Aggregate metrics blank for 97% of trades |
| reward_to_risk | 426 (v0+v1) | Trade enrichment loses R:R dimension |
| theta/vega | 437-438 | Theta burden scoring disabled; vega always null |

### Critical: Backtest Selector Divergence

For v0/v1 records, `_filter_policy_passed()` returns no contracts (because selection_evidence is missing). The backtest falls back to `_sort_contracts_like_live()` on unfiltered contracts. The live system uses policy filtering. This means backtests select a fundamentally different contract than the live system for 97% of historical data.

### Recommended Fixes

1. Add schema validation to `_pick_contract_payload()` — warn/flag when fields are missing
2. Backfill v0 expiration_date from DTE + detected_at
3. Accept that v0/v1 enriched fields (asymmetry, moneyness, selection_evidence) cannot be backfilled — they were never computed
4. Document in backtest output that pre-Mar-26 results use degraded contract selection

---

## 3. Dual Table Confusion

### Tables

| Table | Rows | Unique Timestamps | Avg Contracts/Snapshot | Columns |
|-------|------|-------------------|----------------------|---------|
| spy_options_chain_snapshots (legacy) | 517,554 | 3,494 | 148 | recorded_at, pattern_id, snapshot_type |
| options_chain_snapshots (canonical) | 2,563,826 | 3,790 | 674 | captured_at, symbol, source_job |

### Legacy Table Is NOT a Strict Subset

- 89% of legacy timestamps match canonical within 2 seconds
- 11% (386 timestamps, ~24K rows) are pattern-linked (forming/triggered/outcome) that only exist in legacy
- Canonical has 2-3x more timestamps per day in recent data

### 6 Code Paths Still Reading Legacy (CRITICAL)

| Code Path | File | Method | Impact |
|-----------|------|--------|--------|
| Pattern backtest P&L | options_backtest_utils.py | get_spy_chain_snapshot() | Backtests use 148 contracts instead of 674 |
| Backtest coverage stats | options_backtest_utils.py | get_spy_chain_for_backtest() | Coverage underreports available data |
| Positioning backfill | positioning_backfill.py | get_spy_chain_backtest_page() | Reads incomplete data, writes to canonical |
| CLI coverage report | cli.py | get_spy_pattern_chain_03dte_otm_inventory() | Reports skewed |
| Dashboard opportunity engine | spy_opportunity_engine.py | get_spy_chain_snapshot() | Dashboard shows incomplete chain |
| Charm signal engine | spy_charm_signal_engine.py | get_spy_chain_snapshot() | Signal context incomplete |

### Already Migrated

- spy_charm_signal_evaluator.py — uses canonical table methods
- analytics/engine.py — writes to canonical table

### Migration Priority

**HIGH (do first):**
1. spy_opportunity_engine.py → `get_options_chain_for_symbol_as_of("SPY")`
2. spy_charm_signal_engine.py → `get_options_chain_for_symbol_as_of("SPY")`
3. positioning_backfill.py → `get_options_chain_backtest_page("SPY")`
4. cli.py → `get_options_chain_03dte_otm_inventory("SPY")`

**MEDIUM (needs schema decision):**
- Pattern-linked reads (forming/triggered/outcome) need either: add pattern_id to canonical, or keep pattern reads on legacy
- save_spy_chain_snapshot() is still actively writing to legacy from skew_screener.py and realtime_screener.py

**LOW:**
- get_spy_option_entry_exit() — dead code, no callers

---

## Action Items (Ordered)

1. ✅ Document findings (this file)
2. Label remaining 70 pending signals (widen bar search window)
3. Migrate 4 high-priority code paths from legacy to canonical table
4. Add JSONB schema validation to `_pick_contract_payload()`
5. Backfill v0/v1 suggested_contracts with expiration_date from DTE
6. Mark Feb 20 signals as `label_status='failed'`
7. Make pattern-linked schema decision (add pattern_id to canonical or keep legacy)
8. Stop writing skew_collection to legacy table after readers are migrated
