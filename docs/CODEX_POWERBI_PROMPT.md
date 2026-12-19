# Codex task: Phase 5 — insight-driven Power BI report for the Jet Fuel Hedge Risk Quantification Engine

You are working in the repository `Jet-Fuel-Hedge-Risk-Quantification-Engine` (Windows, PowerShell, `uv`). Phases 1–4 are complete, audited and merged to `main`. Your job is to build the Power BI report **and** the small amount of extra Gold data it needs. Each visual has to show a finding that this project's data actually supports and that a reader would not know without the analysis. Decorative charts, or charts that only restate inputs, will be rejected.

Read these first, in full, before writing anything: `README.md`, `CHANGELOG.md` (including its *maintenance contract*), `docs/PLAN.md`, `docs/DECISIONS.md`, `docs/POWER_BI.md`, `docs/RUNBOOK.md`, `powerbi/GoldTable.pq`, `powerbi/measures.dax`, every file in `sql/`, `notebooks/phase1_pipeline.py`, `notebooks/phase2_gold.py`, `notebooks/phase3_risk.py`, `src/fuel_hedge/simulation.py`, `src/fuel_hedge/silver.py`, `src/fuel_hedge/operations.py`, `scripts/verify_reporting.py`, `scripts/deploy_refresh_job.py`.

Do **not** open, print or log `.env`. Credentials go only in Power BI's credential dialog and the existing ignored `.env` / secret scope.

---

## 0. Ground rules (non-negotiable)

1. **Process.** Create the branch `phase-5-powerbi-insights` from `main`. Follow the CHANGELOG maintenance contract: dated entries, exact commands, failed attempts, and GitHub issues filed for audit findings and closed with evidence. Add `docs/audits/phase-05.md`. Update `docs/DECISIONS.md` for every new modelling choice listed below.
2. **Honesty labels.** Routes, flights and positions are **synthetic**. The 1.5B-gallon carrier is a **reference carrier**. The GBM output is **not a forecast**. Any visual that uses synthetic or reference data carries a visible badge, either "Synthetic fixture" or "Reference carrier, 1.5B gal/yr". Never present the 8-route fixture as a real airline.
3. **No hard-coded insight text.** Every headline, subtitle and callout number is a DAX measure, so the text stays true after the daily refresh. If a refresh flips a finding (for example, WTI starts beating heating oil), the title must say so. Do not write a fixed claim.
4. **Non-additive metrics.** Never sum percentiles, VaR, CVaR, R², coverage rates or correlations across ratios, runs, years or windows. Use `SELECTEDVALUE`, `AVERAGEX` only where the average is meaningful and labelled, or table-level values.
5. **Fail closed.** Every new fact is read through a guarded `*_current` view. An empty view means "not ready", never zero. Every page shows `price_as_of` and the readiness state in its header.
6. **One point per visual.** No two visuals may make the same point. If a visual's takeaway can't be written as one sentence containing a number, delete the visual.
7. **Reproducibility.** Monte Carlo work reuses `src/fuel_hedge/simulation.py`, with deterministic seeds derived from `SeedSequence(base_seed, window_index, path_id)` or the existing equivalent. New pure-Python logic goes in a testable module with unit tests.

---

## 1. What the analysis found (your targets)

I computed these independently from `artifacts/silver/*.csv` (data through **2026-10-06**) and `artifacts/risk_metrics.csv` / `price_fan.csv`. Treat them as **expected values for verification**, not literals to paste. Recompute everything from the live Silver/Gold tables. If the data has refreshed, the numbers will move. Monte Carlo figures may differ by about ±2 percentage points depending on the path count.

| # | Finding | Evidence (as of 2026-10-06) |
|---|---|---|
| F1 | The 2026 spike is mainly a **refining-margin (crack) shock**, not a crude shock | Jet +$2.224/gal from 2025-10-06 to 2026-10-06. WTI-equivalent contributed +$0.804 (36%); the crack spread contributed +$1.420 (64%). The crack is $2.051/gal: 99.3rd percentile of 2010–2026 and 4.0× its 2010–2025 mean of $0.514. Jet at $4.342 sits at the 99.4th percentile of 16 years. |
| F2 | The existing `rolling_corr_90d` **overstates** how well WTI tracks jet fuel | It is a *price-level* correlation (`corr(wti_spot_bbl, jet_fuel_gal)`): 0.941. Over the same 90 days the *daily log-return* correlation of jet vs WTI is **0.496**; jet vs heating oil is **0.912**. |
| F3 | **Heating oil is the better proxy hedge**; WTI rarely qualifies as "highly effective" | Weekly-return R² for 2010–2026: HO 0.732, Brent 0.577, WTI 0.475. HO beats WTI in **15 of 17** years (exceptions: 2014, 2024). WTI reaches R² ≥ 0.80 only in **2010**; HO does in 8 of 17 years. |
| F4 | Over the trailing year, a WTI hedge would have offset about a third of the jet move | Change per gallon since 2025-10-06: jet +$2.224, HO +$2.348, WTI +$0.804. |
| F5 | Historically, a one-year forward hedge **costs money on average but cuts the tail** | Across 822 rolling one-year windows (weekly starts, 2010-01-08 → 2025-10-03), with F = S0·e^0.04 and the realized average of the next 52 weekly prices: the hedge beat spot in only **41.5%** of windows (mean −$0.071/gal). For the 1.5B-gal reference carrier, an 80% hedge cut the P95 budget overrun versus S0 from **$1.21B → $0.34B (−72%)** and the worst overrun from **$2.08B → $0.51B**, at an expected cost of about **+$0.09B/yr**. |
| F6 | The trailing-year "hedging saved money" result is an **outlier year** | The most recent complete window (start 2025-10-03) saved $0.976/gal, the **98th percentile** of the 822 windows. The synthetic route counterfactual in `route_fuel_costs` sits in this unusual year. |
| F7 | Today's GBM calibration is at a **historical extreme** | Current EWM μ = 0.929 is the **96th percentile** of 770 weekly calibrations (2011–2026; median 0.066). σ = 0.605 is the 86th percentile. |
| F8 | EWM drift makes the GBM band **overconfident and biased upward** | Walk-forward backtest over 770 windows of the one-year-average price, nominal P05–P95 (90%) band. Coverage: EWM drift **74.2%**, martingale μ=0 **83.9%**, risk-free μ=0.04 **83.1%**. Log-RMSE of the median: 0.348 vs 0.244 / 0.241. When calibrated μ > 0.5 (139 windows), the realized average fell **below P05 25.2%** of the time and the median overshot by 24%. |
| F9 | Real jet returns have **fat tails** that Gaussian GBM shocks miss | Weekly jet log returns 2010–2026: excess kurtosis 7.9, skew −0.39. Moves beyond \|z\| > 3 occur **1.49%** of weeks vs 0.27% under a normal distribution (**5.5×**). |
| F10 | The simulation's "hedging lowers expected cost" is a **model artifact** | In the simulation, 80% coverage lowers mean cost by **$3.24B** (10.83 → 7.59) because μ (0.93) ≫ r (0.04). Historically (F5), the same hedge *raised* average cost by about $0.09B/yr. Simulated mean cost is +66% over the spot run-rate (S0 × 1.5B = $6.51B) and P95 is +196%. Historically, the one-year average price vs S0 was +0.3% at the median, +48% at P95 and +169% at the maximum. |
| F11 | The scenario grid's break-even: the hedge only pays if spot rises **> 4.08%** (e^0.04 − 1) | 80% hedge minus unhedged cost: −30% shock **+$1.78B**, 0% shock **+$0.21B**, +50% shock **−$2.39B**. |
| F12 | Synthetic-fixture exposure is concentrated on widebodies | B767 (JFK–LHR, ATL–CDG): 3 of 23 daily departures (13%) burn **45.3%** of scheduled gallons. |
| F13 | VaR reduction = coverage **by construction** | Exactly 20/40/60/80%. Annotate it; never present it as a discovery. |

---

## 2. New Gold data (Databricks, same conventions as Phases 1–3)

Add `src/fuel_hedge/insights.py` (pure pandas/NumPy, no Spark), `notebooks/phase5_insights.py`, `sql/08_insights.sql`, `scripts/deploy_phase5.py`, `scripts/verify_phase5.py` and `tests/test_insights.py`. Each table carries `insights_run_id`, `source_pipeline_run_id`, `created_ts` and `is_synthetic` where relevant. Publish with the STARTED → SUCCESS registry pattern in `jet_fuel_gold.insights_runs` and `jet_fuel_gold.insights_quality`. Refuse to run unless the latest Silver run is SUCCESS. Check the ownership marker exactly as earlier notebooks do. Add the notebook as the **next sequential task** in the refresh job: after Silver, independent of the simulation, before reporting publication.

| Object | Grain | Columns / rules |
|---|---|---|
| `v_market_decomposition` (view) | price_date | `jet_fuel_gal`, `wti_gal = wti_spot_bbl/42`, `crack_spread` (already jet − WTI/42; assert it), `heating_oil_gal`, `brent_gal`, `jet_pct_rank_full_history`, `crack_pct_rank_full_history`. Label the ranks *full-sample* in DECISIONS. |
| `proxy_return_correlation` | price_date | Daily log returns of jet, WTI/42, HO and Brent/42 on dates where both legs are observed. 90-**calendar**-day `RANGE` windows, min 20 pairs, null across `long_return_gap`. Columns `ret_corr_jet_wti_90d`, `ret_corr_jet_ho_90d`, `ret_corr_jet_brent_90d`, plus the existing `rolling_corr_90d` renamed in the view to `price_level_corr_jet_wti_90d`. Do **not** change the Silver column; document the distinction in DECISIONS. |
| `proxy_effectiveness_annual` | year × proxy (HO, WTI, BRENT) | Weekly W-FRI last observation from daily Silver. Drop returns that span a missing week. Columns: `n_weeks`, `corr`, `r2`, `min_var_beta = cov/var(proxy)`, `meets_80pct_r2`. Also add one `ALL` row per proxy for the full sample. |
| `hedge_backtest_windows` | window_start × hedge_ratio | From `weekly_fuel_prices`: every start with 52 following weeks. `s0`, `forward = s0·e^{0.04}`, `realized_avg` (52 weeks, excluding S0, matching the simulation's purchase-average rule), `savings_per_gal = realized_avg − forward`, `hedge_won`, `budget_overrun_b = 1.5e9·(h·forward + (1−h)·realized_avg − s0)/1e9`, `window_pct_rank`, `is_latest_complete`. |
| `calibration_history` | week_ending | `calibrate()` reused with the identical 365-day lookback at every week that has a valid window. Columns `mu`, `sigma`, `mu_pct_rank`, `sigma_pct_rank`, `is_current`. The current row must equal `simulation_runs.mu/sigma` of the latest successful run within 1e-9. |
| `forecast_backtest` | window_start × drift_model (EWM, MARTINGALE, RISK_FREE) | At each calibrated week: 10,000 paths via `price_paths` with σ from EWM and μ ∈ {EWM μ, 0, 0.04}; one-year average excluding S0; `p05`, `p50`, `p95`, `mean`, `realized_avg`, `inside_band`, `below_p05`, `above_p95`, `log_err_p50`, `high_drift = mu_ewm > 0.5`. Deterministic per-window seeds. Run with `mapInPandas` on serverless, or locally then upload, whichever the Free Edition quota tolerates. Record the choice in the CHANGELOG. |
| `return_tail_frequency` | threshold k ∈ {2, 3, 4} | Weekly jet log returns standardized by full-sample mean/sd: `observed_share`, `normal_share = 2·(1−Φ(k))`, `ratio`. Also store `excess_kurtosis` and `skew` on every row (or in a one-row companion table). |
| `*_current` views for each table | — | Same fail-closed join as `sql/07_reporting_contract.sql`. **Add** an `insights_ready` column to `reporting_readiness` (additive; do not alter the existing flags). Extend `verify_reporting.py` with adversarial cases: stale source, STARTED insights run, row-count mismatch. |

`verify_phase5.py` must recompute every table independently in local pandas from Silver pulled via SQL, reconcile row counts and values (tolerance 1e-9 for deterministic tables, ±0.5 pp for Monte Carlo coverage at 10K paths with the same seeds), and write `docs/evidence/phase5_verification.json`. Unit tests must cover window alignment (no look-ahead: the calibration at week t uses only returns ≤ t), the purchase-average rule, missing-week rejection, seed invariance under repartitioning, and percentile-rank ties.

---

## 3. Report build format

Build a **Power BI Project (PBIP)** at `powerbi/JetFuelHedgeRisk/`: a `.pbip` file, `JetFuelHedgeRisk.SemanticModel/` in **TMDL**, and `JetFuelHedgeRisk.Report/` in **PBIR**. Developer mode, PBIP and PBIR became generally available in September 2026, and PBIR is now Desktop's default report format. Use each file's published `$schema` and validate every JSON file against it. Data access stays in the existing `GoldTable` M function, with Import mode only and no credentials in any file. Add a custom theme `powerbi/JetFuelHedgeRisk.Report/StaticResources/RegisteredResources/jet_fuel_theme.json`.

**Semantic model.** Import the `*_current` views, `reporting_readiness`, `dim_route`, `dim_month`, `dim_hedge_scenario`, `v_hedge_sensitivity`, `v_hedge_mtm` and `dim_date`. Relationships: single-direction one-to-many from dimensions to facts only, as in `docs/POWER_BI.md`. Daily insight tables relate to `dim_date[calendar_date]`. Window and calibration tables stay disconnected unless a relationship is required. Put all measures in a dedicated `_Measures` table in display folders: `Headlines`, `Market`, `Proxy`, `Backtest`, `Simulation`, `Scenario`, `Status`. Carry over the measures in `powerbi/measures.dax` unchanged in meaning.

**Design system.**
- Colors: jet fuel `#1F4E79`, WTI `#B85C38`, heating oil `#2E8B57`, Brent `#7A6C9E`, crack spread `#E0A100`. Use a sequential single-hue ramp for hedge ratios 0→80%, and red/blue diverging colors for cost-vs-unhedged. The palette must pass a color-blind check; never encode meaning with color alone (add labels and markers).
- Units: $/gal to 3 decimals, $B to 2 decimals, percentages to 1 decimal.
- Every visual gets alt text that states its takeaway.
- Titles are *action titles*: the finding, not the field names.
- Page size is 16:9 at 1280×720. Use a header band on each page for the page question, `price_as_of`, the readiness pill and any data badges.

---

## 4. The report: exactly these pages and visuals

For every visual: build it, write its dynamic title measure, and verify the number in the title against `verify_phase5.py` output.

### Page 1: "What actually drove the 2026 jet fuel spike?" (real EIA data)

**1.1 Stacked area, 2010-01 → latest, monthly average.** Stack `wti_gal` and `crack_spread` so the top edge equals jet $/gal. Add a reference line at the 2010–2025 average crack. Use a single annotation on the latest month.
Title measure: *"Crack spread drove {64}% of jet fuel's +${2.22}/gal rise in the last 12 months"*.
→ F1.

**1.2 Waterfall.** Start bar: jet price 12 months ago. Steps: Δ WTI-equivalent, then Δ crack. End bar: latest jet.
Subtitle: *"Crack at ${2.05}/gal = {4.0}× its 2010–2025 average; jet at the {99.4}th percentile of 16 years"*.
→ F1. Must reconcile exactly: start + steps = end.

### Page 2: "Which hedge instrument actually tracks jet fuel?" (real EIA data)

**2.1 Line chart, last 3 years.** Three lines: price-level jet~WTI correlation (dashed, grey, labelled "price-level, misleading"), return-based jet~WTI and return-based jet~HO.
Title: *"Price levels say WTI tracks jet at {0.94}; daily returns say {0.50}. Heating oil: {0.91}"*.
→ F2.

**2.2 Clustered column by year, 2010–2026.** Weekly-return R² for HO, WTI and Brent, with a constant line at 0.80 labelled "highly-effective benchmark".
Title: *"Heating oil out-tracked WTI in {15} of {17} years; WTI cleared 0.80 R² in {1}"*.
Tooltip: min-variance β per proxy-year.
→ F3.

**2.3 Bar chart.** $/gal change over the trailing 12 months for jet, HO and WTI-equivalent, with a jet reference line. Below it, a compact table from `v_hedge_mtm` with the "Synthetic fixture" badge: underlying, locked price, current mark, P&L/gal, status.
Title: *"A WTI hedge offset ${0.80} of jet's ${2.22}/gal move (~{36}%); heating oil ${2.35}"*.
→ F4. State that the position marks are linear spot proxies.

### Page 3: "Did hedging pay? 16 years of rolling evidence" (real prices, reference carrier)

**3.1 Column chart over window start date.** `savings_per_gal` per rolling one-year window, colored by hedge won/lost (plus a legend label), with the latest complete window highlighted.
Title: *"A one-year forward hedge beat spot in only {41.5}% of {822} windows (avg {−$0.07}/gal)"*.
Subtitle: *"…but the latest window ranked at the {98}th percentile: last year was the exception"*.
→ F5 + F6.

**3.2 Scatter, the hedge "insurance frontier".** One point per hedge ratio 0–80%. x = mean budget overrun ($B, i.e. the expected cost of hedging), y = P95 budget overrun ($B). Data labels show the ratio. Badge: "Reference carrier, 1.5B gal/yr".
Title: *"80% cover cut the historical P95 overrun from ${1.21}B to ${0.34}B for ~${0.09}B/yr expected cost"*.
→ F5.

**3.3 Line + clustered column, trailing 12 months, from `route_fuel_costs_current`.** Monthly unhedged vs hedged cost for the scenario selected in a **single-select** slicer, plus a bar of hedge savings by route colored by aircraft type. Badge: "Synthetic fixture".
Title: *"On the synthetic 8-route schedule, {80}% cover saved ${X}M, in a 98th-percentile year; {45}% of exposure sits on 3 daily B767 departures"*.
→ F6 + F12. Use `v_route_burn` / the existing scenario-safe measures so gallons are not multiplied by five.

### Page 4: "How far should we trust the simulation?" (model validation)

**4.1 Line chart, 2011 → latest.** Rolling EWM μ (left axis) and σ (right axis, or a small multiple). Highlight the current point with a marker and label, and add a band for the historical interquartile range of μ.
Title: *"Today's calibrated drift ({93}%/yr) is at the {96}th percentile of {770} calibrations; the median is {7}%"*.
→ F7.

**4.2 Clustered bar.** Realized coverage of the nominal 90% P05–P95 band by drift model (EWM / martingale / risk-free), with a reference line at 90%. A second series or small multiple shows "below P05" share overall vs high-drift windows (μ > 0.5).
Title: *"The EWM-drift band covered only {74}% of outcomes (nominal 90%); in high-drift regimes {25}% landed below P05"*.
→ F8.

**4.3 Fan chart from `price_fan_current`.** P05–P95 and P25–P75 bands plus the median, with reference lines at S0 and the forward F. Overlay the historical P95 one-year move (+48% over S0) as a dashed line.
Title: *"Model median ends at ${9.16}/gal ({2.1}× today); historically the P95 one-year move was only +{48}%"*.
→ F10 (level). The subtitle must say "Extrapolation of trailing-year drift, not a forecast".

**4.4 Column chart.** Observed vs normal-implied share of weeks beyond |z| > 2, 3 and 4, with ratio labels.
Title: *"3-sigma weekly moves happen {5.5}× more often than GBM's normal shocks assume (excess kurtosis {7.9})"*.
→ F9. Footnote: drift overstates the level (4.2, 4.3) while normal shocks understate tail frequency (4.4). The two errors point in different directions and do not cancel.

### Page 5: "What the model says about the hedge decision, read correctly" (simulation + scenario grid)

**5.1 Overlaid histogram from `cost_histogram_current`.** Show 0% and 80% coverage (the ratio slicer allows exactly two selections via a field parameter, or use two fixed series). Add vertical reference lines for mean, P95 and CVaR95 of each, and a "spot run-rate S0 × 1.5B" reference line.
Title: *"Unhedged simulated cost: mean ${10.83}B (+{66}% vs ${6.51}B run-rate), CVaR95 ${23.46}B; 80% cover narrows the tail to ${10.11}B"*.
→ F10, with the badge.

**5.2 Clustered bar, "model vs history".** Change in expected annual cost from 80% cover, simulation vs 16-year backtest.
Title: *"The simulation says hedging saves ${3.24}B a year; 16 years of prices say it costs ~${0.09}B: the 'saving' is μ ≫ r, not hedge value"*.
→ F10. Add a small text note: *"VaR reduction equals coverage (20/40/60/80%) by construction in this model"* → F13. Do **not** chart the identity.

**5.3 Matrix heatmap from `v_hedge_sensitivity`.** Rows: hedge ratio. Columns: price shock. Values: **hedged − unhedged cost ($B)** (not absolute cost), with diverging conditional formatting centred at 0.
Title: *"Hedging only pays if prices rise more than {4.1}%: at −30% an 80% hedge costs +${1.78}B, at +50% it saves ${2.39}B"*.
→ F11. Badge: "Reference carrier".

### Status header (every page, not a chart)

`price_as_of`, `simulation_completed_at`, a readiness pill (Ready / Stale / Unavailable from `analytics_ready`, `risk_ready` and `insights_ready`) and the simulation run ID in a tooltip. If not ready, overlay a blank-state message on the affected visuals instead of rendering zeros.

**Delete or don't build:** a standalone fleet-mix pie, the absolute-cost sensitivity heatmap, a "VaR reduction vs coverage" line, KPI cards that repeat a title number, and raw price-line charts without decomposition. These either repeat other visuals or carry no finding.

---

## 5. DAX requirements

- Headline measures build text with `FORMAT` and pull numbers only from `_current` tables, e.g. `Title 2.2 = "Heating oil out-tracked WTI in " & [HO Wins Years] & " of " & [Years Compared] & " years; WTI cleared 0.80 R² in " & [WTI Years ≥ 0.80]`. Add a comparator branch so the sentence flips if the finding flips.
- Percentile ranks, coverage and R² are read from the table, never re-aggregated across rows.
- Scenario-dependent route measures return BLANK unless exactly one scenario is selected. Reuse the existing `Unhedged Cost USD` / `Fuel Gallons` pattern.
- Add `DAX query view` / `.dax` test queries under `powerbi/tests/` that return every headline number. `verify_phase5.py` (or a new `scripts/verify_powerbi_contract.py`) compares those numbers with the Python recomputation by running the equivalent SQL against the warehouse.

---

## 6. Verification and definition of done

1. `uv run python -m unittest discover -s tests -v`, `uv run ruff check .` and `uv run python -m compileall -q src scripts notebooks` all pass. CI is green on both Python versions.
2. `scripts/deploy_phase5.py` then `scripts/verify_phase5.py` pass live. The refresh job runs end to end with the new task. `verify_reporting.py` passes, including the new adversarial cases.
3. Every F1–F12 number is reproduced by the verifier within tolerance, or the deviation is explained in the CHANGELOG (for example, a newer `price_as_of`).
4. **Storyboard check:** `scripts/render_insight_storyboard.py` renders each of the 15 planned visuals with matplotlib from the same Gold extracts to `dashboard/plots/insights/*.png`. Open and inspect every PNG: the stated finding must be visible at a glance, labels legible, and nothing clipped or overlapping. Fix and re-render until it is.
5. PBIP: every JSON file validates against its `$schema`, and TMDL parses. If Power BI Desktop is available on this machine, open the `.pbip`, authenticate interactively (the user enters credentials), refresh, and screenshot all five pages into `docs/evidence/powerbi/`. If you cannot open Desktop, **say so plainly** and leave a step-by-step handoff checklist in `docs/POWER_BI.md`. Do not claim a rendering you did not perform (DECISIONS #13 and #16).
6. Update `README.md` (a short "What we learned" section listing F1–F12 with the dynamic-as-of caveat), `docs/POWER_BI.md` (new tables, pages, refresh order), `docs/DEMO.md` (re-time the script around the five pages), `docs/RELEASE.md` and the CHANGELOG. Run a whole-repo audit into `docs/audits/phase-05.md`, file GitHub issues for findings, fix them, close them with evidence, then merge to `main`.

Stop and ask before: any destructive change to existing Bronze/Silver/Gold tables or views (other than the additive `insights_ready` column); changing the simulation's calibration or production defaults; or anything that needs credentials you do not already have through the existing secure mechanisms.
