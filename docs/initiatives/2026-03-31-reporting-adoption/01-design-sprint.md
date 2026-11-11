# Design Sprint — reporting-adoption

**initiative_id:** TC-001
**initiative_type:** iteration
**date:** 2026-03-31

> **Note:** Retroactive entry point. No formal design sprint was run — tokencast is a CLI/plugin with no browser UI. The "design" for this experiment was the telemetry opt-out UX and `report_session` nudge, spec'd in `docs/plans/telemetry-opt-out-requirements.md`.

---

## UX Direction

- Telemetry is opt-out by default (v0.1.5) — users with existing installs were notified via CHANGELOG
- `report_session` nudge appears at the end of `estimate_cost` output, framing it as closing the calibration loop
- No browser UI — all interaction is CLI output and MCP tool calls

## Design Decisions

- Opt-out (not opt-in) maximises telemetry coverage needed for statistically meaningful results
- Nudge is inline in estimate output rather than a separate tool call — reduces friction
- `install_id` is UUID generated on first use, stored in `~/.tokencast/config.json` — no PII

---

**design_approved:** approved
