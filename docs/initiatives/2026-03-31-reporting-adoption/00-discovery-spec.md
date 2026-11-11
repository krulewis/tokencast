# Discovery Spec — reporting-adoption

**initiative_id:** TC-001
**date:** 2026-03-31

> **Note:** tokencast was developed before the consulting lifecycle system was in place. This spec is a retroactive entry point to satisfy routing. The project entered the system in `build_experiment` phase.

---

## Problem Statement

Developers using Claude Code for agentic workflows lack visibility into actual API costs until after sessions end. tokencast addresses this with pre-execution estimation and self-calibrating correction factors. The open question is whether users will close the calibration loop by reporting actuals — without that, the estimation moat doesn't compound.

## Hypotheses

- Users who see a clear reporting nudge after an `estimate_cost` call will report actuals at a meaningful rate (>= 15% median per-install ratio)
- Self-calibration compounds over 10–20 sessions to materially improve estimate accuracy
- The reporting behavior is reproducible across install cohorts, not an artifact of power users

## Success Metrics

See `docs/plans/test3-success-criteria.md` for full metric definitions.

Primary: Median per-install reporting ratio >= 15% (pass) / >= 25% (strong signal)
Gate: >= 30 active installs with >= 3 `estimate_cost` calls
Quality: >= 10 installs with 3+ complete estimate + report cycles

---

**discovery_approved:** approved
