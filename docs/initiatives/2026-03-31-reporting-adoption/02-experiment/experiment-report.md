# Experiment Report — reporting-adoption

**initiative_id:** TC-001
**experiment_id:** EXP-001
**date:** 2026-03-31

---

## Hypothesis Tested

If the `report_session` nudge is visible enough, a meaningful share of active users (median >= 15% reporting ratio per install) will close the calibration loop within 6 weeks of telemetry shipping.

## What Was Built

- Telemetry infrastructure: PostHog events (`estimate_cost`, `report_session`) keyed by `install_id`
- Opt-out default in v0.1.5: telemetry on unless `TOKENCAST_TELEMETRY=off`
- `report_session` nudge at end of `estimate_cost` output
- `install_id` UUID stored in `~/.tokencast/config.json`

Full implementation: `src/tokencast/telemetry.py`, `scripts/report_session.sh`
Sr. PM review: `docs/plans/telemetry-opt-out-sr-pm-review.md`

## Measurement

**window_start_date:** 2026-03-31
**measurement_window:** 42 days
**early_close_date:** 2026-04-18

**Interim checkpoint:** 2026-04-28 (4 weeks) — early-win decision rules in `docs/plans/test3-success-criteria.md`

**Extensions:**
| Extended at | New window | Rationale |
|---|---|---|

## Metrics Observed

| Metric | Baseline | Target | Promote threshold | Kill threshold | Observed | Verdict |
|---|---|---|---|---|---|---|
| Median per-install reporting ratio | 0% | >= 15% | >= 25% | < 15% at 6w | 0% (0 report_session events) | Kill |
| Active installs (>= 3 estimate calls) | 0 | >= 30 | — | < 30 at 8w | 1 install; 0 estimate_cost events post-April 2 | Kill |
| Installs with 3+ cycles | 0 | >= 10 | — | — | 0 | Kill |

## Security Findings

| Severity | Finding | Status |
|---|---|---|
| low | install_id stored in plaintext in config.json — no PII, acceptable | accepted |

## Verdict

**overall_verdict:** Kill

**analyst_rationale:** Window closed early on 2026-04-18 (day 18 of 42). All three metrics are at 0, satisfying the kill threshold condition. The failure is not report_session friction — it is top-of-funnel workflow adoption. PostHog shows 0 estimate_cost events and 0 report_session events across the entire measurement window. The only 22 calibration sessions on record are from the March 31–April 2 initial setup period. After setup, estimate_cost was never called again in normal workflow. Telemetry pipeline integrity was confirmed (valid API key, no opt-out file, --telemetry flag present) — the tool simply stopped being reached. With 1 install (Kelly, who is also the builder), the 30-active-install gate was never approached. The experiment hypothesis — that users seeing the nudge will report actuals at a meaningful rate — is falsified at the first dependency: users are not calling estimate_cost in regular workflow at all. No extension is warranted; additional time would produce no new signal. Recommended successor initiative: automate telemetry firing so that report_session (and estimate_cost instrumentation) triggers without manual invocation, removing the behavioral adoption requirement entirely.
