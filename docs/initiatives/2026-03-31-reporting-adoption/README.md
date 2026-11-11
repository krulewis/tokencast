# Initiative: reporting-adoption

**ID:** TC-001
**Type:** iteration
**Opened:** 2026-03-31

## Context

Tests whether users actually call `report_session` after sessions — the self-calibration loop that is tokencast's core differentiation. Telemetry shipped in v0.1.5 (opt-out by default) on 2026-03-31.

**Hypothesis:** If the `report_session` nudge is visible enough, a meaningful share of active users (median >= 15% reporting ratio per install) will close the calibration loop, validating that self-calibration is a defensible moat.

**Success criteria:** `docs/plans/test3-success-criteria.md`
**Measurement window:** 2026-03-31 through 2026-05-12 (6 weeks). Interim checkpoint: 2026-04-28 (4 weeks).

## Lifecycle Log

| Date | Phase | Action | Outcome |
|---|---|---|---|
| 2026-04-02 | build_experiment | Project registered in Consulting | Initiative entered mid-lifecycle; telemetry already shipped |
