---
schema: design-sprint
version: 1
design_approved: null
initiative_type: iteration
---

# Design Sprint — automated-telemetry

**initiative_id:** TC-002

**date:** 2026-04-18
**status:** draft

---

## Design Hypothesis

If tokencast fires on a filesystem event that already exists in the user's normal workflow (plan file written to disk), and captures actuals at session end with zero user action required, then the calibration loop will accumulate paired records automatically — resolving the prospective memory failure that produced TC-001's zero-capture steady state.

The instrument of this hypothesis is a daemon mental model, not a conversational tool mental model. The first-run setup must explicitly anchor the user in that frame: "this watches your filesystem in the background, like a linter or indexer — you configure it once and never think about it again."

The setup flow is the only moment the user is asked to make an active decision. Every subsequent interaction is either silent (normal operation) or on-demand (status check). This is the Unix daemon contract, which this tool class of user already holds as the expected UX for background processes.

---

## User Flows

### Flow 1 — First-Run Setup (`tokencast setup`)

**Trigger:** User runs `tokencast setup` explicitly from a terminal. This is the only valid first-run trigger. The MCP server cannot initiate the setup flow — it runs as a stdio subprocess (JSON-RPC on stdin/stdout) and cannot present interactive TTY prompts. When the MCP server starts and detects no existing config, it writes a one-time warning to its MCP tool output (e.g., as a warning line in `estimate_cost` output): "tokencast is not configured — run `tokencast setup` in a terminal to enable automatic calibration." The server then operates in a no-op degraded mode until setup completes.

**Prerequisite state:** `setup_completed` key is absent or false in `~/.tokencast/config.json`. (If `setup_completed: true` is present, the server treats the install as configured and skips this flow entirely. The key is written atomically at the end of the setup flow — no partial configuration is possible.)

---

#### Happy Path

**Step 1 — Welcome and frame**

User sees a brief framing message before any input is requested:

```
tokencast — first-run setup (takes ~2 minutes)

This runs in the background. When you write an implementation plan to
disk, tokencast estimates its cost automatically and records actuals
at session end. You configure it once; it runs silently after that.

Press Enter to start, or Ctrl-C to exit.
```

User presses Enter. No input is required at this step — it is a frame-setter, not a gate.

**Step 2 — Plan roots: show, don't ask from scratch**

Rather than presenting a blank prompt for "where do you write plans?", tokencast scans the current working directory and its immediate subdirectories for directories that look like they contain plan-shaped files (any `.md` file whose name contains `plan`, `spec`, `requirements`, `architecture`, or similar markers). It presents findings as a numbered list with a default selection pre-highlighted:

```
Where are your implementation plans written?

tokencast found these directories:
  [1] /Users/kelly/tokencast/docs/plans         (12 .md files found)
  [2] /Users/kelly/mission-society/docs/plans    (4 .md files found)
  [3] Enter a path manually

Which to add? (comma-separated numbers, or 3 to enter manually, Enter to accept [1]):
```

User sees a list that reflects what is actually on their filesystem. They do not need to recall paths from memory. The default is the directory with the most matching files.

User types `1,2` and presses Enter. Both directories are added.

If the user types `3`, they are prompted:

```
Enter a full path (Tab completion available):
/Users/kelly/
```

Tab completion works against the live filesystem. If the entered path does not exist, the user sees:

```
Path not found: /Users/kelly/typo-path. Re-enter or press Ctrl-C to exit.
```

The user is re-prompted for the path, not returned to the main menu. They can try again or exit.

After accepting all roots, the list is confirmed:

```
Plan roots added:
  /Users/kelly/tokencast/docs/plans
  /Users/kelly/mission-society/docs/plans

Add another root? (y/N):
```

User presses Enter (accepts N default). Setup moves to patterns.

**Step 3 — Plan patterns: show defaults, allow overrides**

```
Which files inside those directories are implementation plans?

Default patterns (press Enter to accept):
  *plan*.md, *spec*.md, *requirements*.md, *architecture*.md

Or enter your own (glob syntax, comma-separated):
```

User presses Enter. The default set is accepted as-is. The defaults are designed to match tokencast's own existing `docs/plans/` conventions without requiring the user to know glob syntax.

If the user types custom patterns, each is validated immediately (a valid glob syntax check, not a filesystem check). On syntax error:

```
"**plan.txt" is not a valid glob pattern. Try: *plan*.txt
```

The user is prompted to re-enter the offending pattern. Other patterns in the comma-separated list that were valid are retained.

**Step 4 — Session denominator: choose how sessions are counted**

This step addresses the reviewer condition about the "80% of sessions" metric needing an independent denominator. Rather than leaving this invisible, setup makes the session-boundary definition explicit and user-chosen:

```
How should tokencast count sessions? This affects how actuals are
paired with estimates.

  [1] Per Claude Code conversation (one capture when the conversation
      ends — matches most planning workflows)
  [2] Per day (one capture per calendar day, regardless of how many
      conversations you open — simpler, less precise)

Choose (Enter to accept [1]):
```

The user sees two concrete options rather than an abstract concept. Option 1 (per-conversation) is the default because it most closely matches the scope of a single implementation plan. The user's choice is written to config.

This choice also determines what constitutes an "eligible session" for the actuals metric, making the denominator concrete and independently observable (e.g., count of Claude Code conversation records in the native JSONL logs at `~/.config/claude/projects/`).

**Step 5 — Confirmation and close**

```
Setup complete.

  Plan roots:   /Users/kelly/tokencast/docs/plans
                /Users/kelly/mission-society/docs/plans
  Patterns:     *plan*.md, *spec*.md, *requirements*.md, *architecture*.md
  Session mode: per-conversation

tokencast is now watching. Run `tokencast status` at any time to see
what has been captured.

To change these settings, run `tokencast setup` again.
```

The terminal returns to the shell prompt. The MCP server enters normal operation. No further input is required.

Total elapsed time from step 1 to step 5 for a user who accepts all defaults: approximately 30 seconds. For a user who manually enters two roots: approximately 90 seconds.

---

#### Edge Case — User Has No Plan Files on Disk Yet

After scanning in step 2, no directories with plan-shaped files are found:

```
tokencast didn't find any directories with implementation plan files.

This is normal if you haven't started a project yet, or if your
plans use different file names.

Enter a path manually (Tab completion available):
/Users/kelly/
```

The user is taken directly to manual entry rather than shown an empty list. The framing makes clear this is expected, not an error. The user can proceed to enter any directory path, including one that does not yet exist on disk (a future project root). Non-existent paths are allowed with a warning:

```
Warning: /Users/kelly/future-project does not exist yet. It will be
watched when it is created.

Add this root? (y/N):
```

---

#### Edge Case — User Re-runs Setup (`tokencast setup` on an existing install)

The server detects `setup_completed: true` is already present in config. Rather than running the full first-run flow, it shows current config and offers targeted edits:

```
tokencast is already configured.

Current settings:
  Plan roots:   /Users/kelly/tokencast/docs/plans
                /Users/kelly/mission-society/docs/plans
  Patterns:     *plan*.md, *spec*.md, *requirements*.md, *architecture*.md
  Session mode: per-conversation

What would you like to change?
  [1] Add or remove plan roots
  [2] Change plan patterns
  [3] Change session mode
  [4] Nothing — exit

Choose (Enter to accept [4]):
```

Selecting 1, 2, or 3 takes the user to the corresponding step from the first-run flow, then returns to this menu. The user can make multiple changes in one session. Selecting 4 or pressing Enter exits without changes.

---

#### Error State — Filesystem Scan Fails

If the initial scan in step 2 throws a permission error or times out:

```
tokencast couldn't scan for plan directories (permission denied on
/Users/kelly/restricted-dir).

Enter a path manually (Tab completion available):
/Users/kelly/
```

The scan failure is disclosed but not alarming. The user moves to manual entry. The scan error is logged silently to `~/.tokencast/setup.log`; no stack trace is shown.

---

#### Error State — Config Write Fails at Step 5

If `~/.tokencast/config.json` cannot be written (permissions, disk full):

```
Setup failed: could not write config to ~/.tokencast/config.json
(Permission denied)

Fix the issue and run `tokencast setup` again.
```

The process exits. Partial config is not written. No state is left in a half-configured condition. The existing config (if any) is untouched.

---

### Flow 2 — Automatic Plan Detection

**Trigger:** Any file write event where the written path matches a configured plan root AND a configured plan pattern. In the PostToolUse Write hook context: fires after every Write tool call. In filesystem watcher context: fires on `IN_CLOSE_WRITE` (or equivalent). The implementation mechanism is for the architect to decide; the UX behavior below is mechanism-agnostic.

**Prerequisite state:** `tokencast setup` has been completed. Plan roots and patterns are in config.

---

#### Happy Path — Plan File Detected, Estimation Succeeds

User is in the middle of a Claude Code session. An agent writes `docs/plans/feature-plan-final.md`. The file path matches a configured root and the pattern `*plan*.md`.

**What the user sees:** Nothing. The detection fires silently.

**What happens on disk:**
- `~/.tokencast/active-estimate.json` is overwritten with the new estimate (same format as the existing manual `estimate_cost` output).
- `~/.tokencast/detection.log` receives a single line entry: `[timestamp] detected: /full/path/to/file → estimate written`.
- `~/.tokencast/write-events.log` receives a single line entry: `[timestamp] write: /full/path/to/file → matched config root+pattern`.

**What the user can check afterward:** `tokencast status` (see Flow 4).

If a second plan file is written later in the same session, the active estimate is overwritten again. Only the most recently detected plan file's estimate is active. The log records both detections.

---

#### Edge Case — File Matches Pattern but is Tiny (Not a Real Plan)

A file matching `*plan*.md` is written but contains fewer than a configurable minimum token count (default: 200 tokens, roughly 150 words). This is likely a stub, template, or accidental match.

**What the user sees:** Nothing.

**What happens:** The detection fires but estimation is skipped. `active-estimate.json` is not written. `detection.log` records: `[timestamp] skipped: /path/to/file — too short (42 tokens, minimum 200)`. `write-events.log` still records the write event (the file was written under a configured root+pattern — the skip is an estimation decision, not a watcher decision).

No alert is raised. This is a silent, non-blocking skip.

---

#### Edge Case — Plan File Written During a Non-Implementation Session

A plan file is written but the session's context is clearly not implementation work (e.g., the file is the plan for the next session, written at the end of a planning-only session). From tokencast's perspective, this is indistinguishable from a real detection — it does not attempt to infer session intent.

**What happens:** The estimate is written to `active-estimate.json` as normal. If no implementation tokens are accrued by session end, the actuals capture will record a low actual vs. the estimate. This produces a paired record with a low actual ratio — which is valid calibration data, not noise, because the estimate correctly predicted "work of this size would cost X" and the session confirmed it cost near zero.

No special handling. The calibration math handles these as valid low-actual records.

---

#### Error State — Estimation Fails After Detection

The plan file is detected but the estimation engine throws an error (e.g., file is unreadable at estimation time, heuristics engine fails).

**What the user sees:** Nothing.

**What happens:** `active-estimate.json` is not written or overwritten. `detection.log` records: `[timestamp] error: /path/to/file — estimation failed: [error summary]`. `write-events.log` records the write event regardless. The existing `active-estimate.json` (if any) is preserved — it is not cleared on failure.

The failure is available for the user to review via `tokencast status --verbose` (see Flow 4). It does not interrupt the session.

---

#### Error State — Watcher Process Not Running

The plan file is written but the filesystem watcher has crashed or was never started (e.g., MCP server not running).

**What the user sees:** Nothing at write time.

**What happens:** No detection fires. No `active-estimate.json` is written. This is a silent failure by design (H4 — silent-failure tolerance). The session will produce an actuals record with no paired estimate. The user can observe this gap via `tokencast status` (which will show "no estimate" for that session). The absence of a write-events.log entry for the period is itself the signal that the watcher was not running.

This is the expected failure mode when the server is not running — not an error condition requiring immediate attention.

---

### Flow 3 — Automatic Actuals Capture

**Trigger:** Session end, as defined by the user's chosen session mode (per-conversation: Claude Code Stop hook fires after the final turn and the conversation closes; per-day: fires on the next server start after a day boundary is detected — see Per-Day Edge Case below).

**Prerequisite state:** MCP server is running. Session mode is configured.

---

#### Happy Path — Actuals Captured, Active Estimate Exists

Session ends. The Stop hook fires. tokencast reads the session's actual token count from the authoritative source (Claude Code's native JSONL at `~/.config/claude/projects/`, or the Stop hook payload — architect to decide). The actual count is precise, not estimated.

**What the user sees:** Nothing. The capture is silent.

**What is written to disk:**
- `~/.tokencast/calibration-history.jsonl` receives one new record:
  ```json
  {
    "timestamp": "2026-04-18T14:32:00Z",
    "session_id": "...",
    "session_mode": "per-conversation",
    "actual_tokens": 142857,
    "actual_cost_usd": 0.43,
    "estimate_tokens": 130000,
    "estimate_cost_usd": 0.39,
    "plan_file": "/Users/kelly/tokencast/docs/plans/feature-plan-final.md",
    "paired": true
  }
  ```
- `~/.tokencast/active-estimate.json` is cleared (the session it covered is now closed).
- `~/.tokencast/actuals.log` receives a single line: `[timestamp] captured: session_id — actual: 142,857 tokens ($0.43), estimate: 130,000 ($0.39), paired: true`.

This is one complete calibration record. The calibration loop can use it immediately.

---

#### Edge Case — Actuals Captured, No Active Estimate (Unestimated Session)

Session ends but no plan file was detected during this session, so `active-estimate.json` is absent or stale (from a prior session).

**What the user sees:** Nothing.

**What is written:**
- `calibration-history.jsonl` receives a record with `"paired": false` and `"plan_file": null`. This record contributes to baseline visibility but is excluded from MAPE calculations (which require paired records).
- `actuals.log`: `[timestamp] captured: session_id — actual: 89,000 tokens ($0.27), paired: false`.

Unpaired records are excluded from the "80% actuals" denominator calculation. The denominator for that metric is the count of Claude Code conversation records in `~/.config/claude/projects/*/` JSONL — an independent source that tokencast reads but does not write. tokencast's actuals capture count is the numerator. The two numbers come from independent sources and can diverge; divergence is the observable signal of missed captures. Unpaired records are stored for diagnostic purposes but do not count toward either numerator or denominator.

---

#### Edge Case — Very Short Session (Probably Not Implementation Work)

The Stop hook fires but the session token count is below a minimum threshold (default: 1,000 tokens — roughly a quick question-and-answer exchange). These are unlikely to be sessions that involved meaningful implementation work.

**What happens:** The capture is still written to `actuals.log` and `calibration-history.jsonl` with a `"low_activity": true` flag. They are included in the denominator but excluded from MAPE calculations. No alert is raised.

This prevents stub sessions from polluting the actuals ratio metric.

---

#### Edge Case — Per-Day Mode: Server Not Running at Midnight

When `session_mode` is `per-day`, capture does not depend on a Stop hook bounding a specific conversation. Instead: on each MCP server start, tokencast compares the date of the last per-day capture (stored in `~/.tokencast/config.json` as `last_daily_capture_date`) to the current local date. If one or more day boundaries have elapsed since the last capture, the server immediately fires a catch-up capture for the most recent elapsed day.

**Mechanism:** tokencast sums the `actual_tokens` and `actual_cost_usd` across all Claude Code JSONL conversation records in `~/.config/claude/projects/*/` whose `session_start` timestamp falls within the previous local-time calendar day (00:00:00 to 23:59:59 local). This sum constitutes the per-day actuals record. The `last_daily_capture_date` is then advanced to that day.

If multiple days have elapsed (e.g., the user had no active sessions for several days), only the most recent elapsed day with any JSONL activity is captured. Days with zero JSONL activity produce no record (there is nothing to capture). Days with JSONL activity that are more than one day in the past are skipped silently — the per-day mode is not designed to reconstruct historical gaps beyond one day.

**What the user sees:** Nothing. The catch-up capture fires at server startup, before any user interaction, and produces no output.

**What is written:** A `calibration-history.jsonl` record with `"capture_source": "startup_catchup"` and `"session_mode": "per-day"`, plus an `actuals.log` line noting the catch-up date.

---

#### Error State — Actual Token Count Unavailable

The Stop hook fires but the authoritative token count cannot be read (e.g., JSONL file locked, hook payload missing token data, read permission denied).

**What the user sees:** Nothing.

**What happens:** No record is written for this session. `actuals.log` receives: `[timestamp] error: session_id — token count unavailable: [reason]`. The `active-estimate.json` is NOT cleared — it persists to the next session. This may cause the next session's actuals to be incorrectly paired with this session's estimate, which is a known failure mode logged as a data quality risk in `~/.tokencast/error.log`.

The silent-failure contract is upheld. The calibration record is missing for this session. This is preferable to interrupting the user with an error.

---

#### Error State — Stop Hook Not Registered

The Claude Code Stop hook was not registered in `.claude/settings.json` during setup (or was removed afterward). Session-end capture never fires.

**What the user sees:** Nothing at session end.

**What happens:** Sessions accumulate without actuals records. `tokencast status` will show zero actuals captures since setup, which is the observable signal that something is wrong. The user is not alerted immediately — the signal surfaces on-demand when they check status.

The status output will include a diagnostic note when no actuals have been captured within the last N days (default: 3):

```
Warning: no actuals captured in 3 days. Is the Stop hook registered?
Run `tokencast setup --verify-hooks` to check.
```

This is the only proactive status-surface that tokencast initiates — and it only appears inside the on-demand `status` command, not as an unsolicited terminal message.

---

### Flow 4 — Status Surface (`tokencast status`)

**Trigger:** User runs `tokencast status` at any time. This is on-demand only — tokencast never prints status output unless the user asks.

**Purpose:** Addresses F6 (trust erosion from invisible operation). The user can verify the system is working without it being a mandatory step.

---

#### Happy Path — Normal Operation

```
tokencast status — 2026-04-18 14:45

Configuration
  Plan roots:   /Users/kelly/tokencast/docs/plans
                /Users/kelly/mission-society/docs/plans
  Patterns:     *plan*.md, *spec*.md, *requirements*.md, *architecture*.md
  Session mode: per-conversation

Last 7 days
  Plans detected:     4
  Actuals captured:   5   (5 sessions total, 4 paired)
  Unestimated:        1   (session on 2026-04-16 — no plan file detected)

  Coverage (detection ratio)
  Files written under configured roots: 6
  Files matched and estimated:          4
  Files matched but skipped:            1   (too short)
  Files missed (no detection log entry): 1  (see `tokencast status --coverage`)

Active session
  Estimate:     /Users/kelly/tokencast/docs/plans/feature-plan-final.md
                written 2026-04-18 11:23
                expected $0.39 (130,000 tokens)
  Actuals:      pending (session in progress)

Calibration
  Records:      27 total (22 TC-001 setup-period + 5 this window)
  MAPE (last 5 paired):  18%
  Trend:        improving

Run `tokencast status --verbose` for detection and capture log.
Run `tokencast status --coverage` for full missed-detection report.
Run `tokencast status --json` for machine-readable output.
```

**Design principles for this output:**
- Numbers are small and scannable (not a wall of text).
- The "active session" section answers "is it working right now?" directly.
- The "Coverage" subsection answers Gate 1 condition #5: plans matched by the watcher but with no detection log entry are listed, making missed detections observable without relying on memory.
- "Unestimated" sessions are shown explicitly, making the denominator visible and independently checkable.
- MAPE trend is the primary quality signal — the reason the whole system exists.

---

#### Edge Case — No Actuals Captured Yet (Fresh Install)

```
tokencast status — 2026-04-18 14:45

Configuration
  Plan roots:   /Users/kelly/tokencast/docs/plans
  Patterns:     *plan*.md, *spec*.md, *requirements*.md, *architecture*.md
  Session mode: per-conversation

Last 7 days
  Plans detected:     0
  Actuals captured:   0

  tokencast is configured and watching. Actuals will appear here after
  your first Claude Code session.

Active session
  Estimate:     none (no plan file detected yet this session)
  Actuals:      pending

Calibration
  Records:      0 (no data yet)
```

Clear, non-alarming. The user knows the system is configured and waiting.

---

#### Edge Case — No Actuals Captured in 3+ Days (Likely Hook Problem)

```
tokencast status — 2026-04-18 14:45

Configuration  [...]

Last 7 days
  Plans detected:     3
  Actuals captured:   0

  Warning: plans were detected but no actuals were captured in 3 days.
  This usually means the Stop hook is not registered.

  Run: tokencast setup --verify-hooks
```

The warning surfaces here, inside the on-demand status check. It does not appear as an unsolicited terminal message at any other time. This is the correct moment: the user has actively chosen to check status, so they are in a receptive state.

---

#### Coverage Mode (`tokencast status --coverage`)

This subcommand computes the detection-coverage ratio required by Gate 1 condition #5: plans detected / plans actually written under configured roots. It works as follows:

1. Tokencast reads `~/.tokencast/write-events.log` to enumerate every file write that occurred under a configured root and matched a configured pattern during the measurement window.
2. It cross-references each write event against `~/.tokencast/detection.log` to find write events with no corresponding detection entry (no estimation attempted — either the watcher was not running, or the detection pipeline silently failed after the write was recorded).
3. It reports the ratio and lists missed files by name.

```
tokencast status --coverage — last 7 days

Files written under configured roots and patterns: 6
  Detected and estimated: 4   (66%)
  Skipped (too short):    1   (17%)
  Missed (no detection):  1   (17%)

Missed files:
  2026-04-16 14:22  /Users/kelly/tokencast/docs/plans/auth-plan-draft.md
                    Reason: watcher was not running at write time

Detection-coverage ratio: 5/6 eligible writes resulted in an estimation attempt (83%)
(Skipped files counted as attempted — the watcher fired; estimation was intentionally bypassed.)
```

This is the only path that reveals "plans actually written" independent of whether tokencast detected them — because the watcher logs every write event matching the configured roots and patterns, not just successful detections.

---

#### Verbose Mode (`tokencast status --verbose`)

Appended to the standard output:

```
Detection log (last 10 events)
  2026-04-18 11:23  detected   /Users/kelly/.../feature-plan-final.md → $0.39 estimated
  2026-04-17 16:41  detected   /Users/kelly/.../auth-plan-final.md    → $0.22 estimated
  2026-04-17 16:38  skipped    /Users/kelly/.../auth-plan-draft.md    — too short (38 tokens)
  2026-04-16 09:15  detected   /Users/kelly/.../bugfix-plan.md        → $0.11 estimated
  [...]

Actuals log (last 10 events)
  2026-04-18 14:31  captured   session a1b2c3 — $0.43 actual vs $0.39 est (ratio 1.10) paired
  2026-04-17 18:02  captured   session d4e5f6 — $0.19 actual vs $0.22 est (ratio 0.86) paired
  2026-04-16 10:44  captured   session g7h8i9 — $0.31 actual, no estimate, unpaired
  [...]
```

This log is the full verifiable record of what the system has done. It answers the trust question ("has it actually been running?") with a timestamped, human-readable audit trail.

---

### Flow 5 — Silent Failure Policy

This flow documents which error conditions are silent vs. surfaced, and how each is handled.

#### Silent-failure taxonomy

| Condition | Silent? | What is written | Surfaced where |
|---|---|---|---|
| Plan file detected, estimation engine error | Yes | `detection.log` error entry | `status --verbose` |
| Plan file matches pattern but too short | Yes | `detection.log` skip entry | `status --verbose` |
| Session ends, token count unavailable | Yes | `actuals.log` error entry, `error.log` data quality note | `status --verbose` |
| Watcher not running when plan file is written | Yes (no process to log) | — | `status` shows zero detections; `status --coverage` shows missing write-event log entries |
| Stop hook not registered | Yes | — | `status` warning after 3 days without actuals |
| Config write fails during setup | No | Error printed to stderr, process exits | Setup terminal output |
| Config path not found during manual entry | No | Error printed inline | Setup terminal prompt |
| Filesystem scan fails during setup | Partial | Error disclosed inline, redirects to manual entry | Setup terminal output |

**Policy rule:** Any failure that occurs silently during background operation is logged to a file the user can inspect via `tokencast status --verbose`. The user is never interrupted mid-session. Failures that occur during the interactive `tokencast setup` flow are always disclosed inline because the user is already in an interactive, attentive state.

**The "fail silent" contract and its limits:**

Silent failure is correct for background operation because the user is in implementation mode and any interruption reintroduces the fatigue problem. However, sustained silent failure that the user cannot detect is a trust problem (F6). The resolution is:

1. Every silent failure writes a log entry (observable on demand, never unsolicited).
2. Patterns of failure that indicate systemic misconfiguration (no actuals in 3 days, zero detections in 5 days of measured activity) surface as warnings inside `tokencast status` — the on-demand command the user runs when they want to check.
3. No failure ever produces unsolicited terminal output during a Claude Code session.

---

## Information Architecture

### Configuration store: `~/.tokencast/config.json`

New keys added by TC-002 (existing keys preserved):

```json
{
  "plan_roots": [
    "/Users/kelly/tokencast/docs/plans",
    "/Users/kelly/mission-society/docs/plans"
  ],
  "plan_patterns": [
    "*plan*.md",
    "*spec*.md",
    "*requirements*.md",
    "*architecture*.md"
  ],
  "session_mode": "per-conversation",
  "setup_completed": true,
  "setup_version": 1,
  "plan_min_tokens": 200,
  "low_activity_threshold_tokens": 1000,
  "last_daily_capture_date": "2026-04-18"
}
```

**`setup_completed` is the first-run gate.** If this key is absent or false, the `tokencast setup` CLI displays the first-run flow on explicit invocation. The MCP server, on detecting `setup_completed` absent or false, operates in no-op degraded mode and surfaces a one-time prompt in its tool output directing the user to run `tokencast setup`. The MCP server never initiates an interactive setup flow — that is architecturally impossible over stdio JSON-RPC.

**`session_mode`** records the user's choice from setup step 4. Valid values: `per-conversation`, `per-day`. This is the independent denominator anchor: the mode determines what counts as one session, making the "80% actuals" metric's denominator independently observable (conversation count from JSONL, or calendar day count).

**`last_daily_capture_date`** is used exclusively in `per-day` session mode. On each server start, tokencast compares this date to the current local date. If a day boundary has elapsed, the server fires a catch-up capture by summing JSONL conversation records for the previous local-time calendar day before entering normal operation. Updated atomically after each successful per-day capture.

### Active estimate: `~/.tokencast/active-estimate.json`

Unchanged format from TC-001. Written on plan detection, cleared on actuals capture. Already exists in the codebase.

### Calibration history: `~/.tokencast/calibration-history.jsonl`

One JSON record per line. New fields added by TC-002:

| Field | Type | Description |
|---|---|---|
| `session_id` | string | Unique session identifier (from Stop hook or generated) |
| `session_mode` | string | `per-conversation` or `per-day` |
| `paired` | bool | True if both estimate and actuals exist for this record |
| `plan_file` | string or null | Absolute path of the detected plan file, null if unestimated |
| `low_activity` | bool | True if session tokens below `low_activity_threshold_tokens` |
| `capture_source` | string | `"stop_hook"`, `"timed"`, or `"startup_catchup"` — how actuals were captured |

Existing fields (`actual_tokens`, `actual_cost_usd`, `estimate_tokens`, `estimate_cost_usd`, `timestamp`) are unchanged in format, ensuring calibration continuity (R4).

### Operational logs

Four log files, all in `~/.tokencast/`:

| File | Contents | Rotation |
|---|---|---|
| `detection.log` | One line per detection event (detected/skipped/error) | Truncated at 10,000 lines |
| `actuals.log` | One line per actuals capture event (captured/error) | Truncated at 10,000 lines |
| `write-events.log` | One line per file write event under a configured root+pattern (regardless of detection outcome) | Truncated at 50,000 lines |
| `error.log` | Data quality warnings, systemic failure patterns | Appended only, never truncated |

**`write-events.log` is the foundation of the detection-coverage ratio.** The watcher logs every file write event that matches a configured root and pattern — regardless of whether the detection pipeline subsequently succeeded, failed, or was skipped. This produces an independent record of "files that were written and should have been detected," which `tokencast status --coverage` cross-references against `detection.log` to surface missed detections. Without this log, the only visible signal is what was detected; missed detections are invisible.

These logs are the audit trail for `tokencast status --verbose` and `tokencast status --coverage`. They are not surfaced unless the user asks.

### Hook registration: `.claude/settings.json`

The setup flow adds (or verifies) two hook entries:

**PostToolUse Write** — for plan detection:
```json
{
  "matcher": "Write",
  "hooks": [{
    "type": "command",
    "command": "tokencast detect --file \"$TOOL_OUTPUT_PATH\""
  }]
}
```

**Stop** — for actuals capture:
```json
{
  "type": "command",
  "command": "tokencast capture-actuals --session-id \"$SESSION_ID\""
}
```

Both hooks are fail-silent (hook failures do not interrupt the Claude Code session). The stop hook carries the session ID from Claude Code's native context; the detect hook carries the written file path. Note: `$TOOL_OUTPUT_PATH` and `$SESSION_ID` are nominal variable names — architect to confirm actual Claude Code hook payload variable names before implementation.

`tokencast setup --verify-hooks` checks that both entries are present and syntactically valid. It does not re-run the full setup flow.

### Session denominator: observable record

The denominator for the "% of sessions with actuals captured" metric is the count of Claude Code conversation records in `~/.config/claude/projects/*/` that have entries timestamped within the measurement window. This is independently readable without tokencast — it is the native Claude Code session log. tokencast's `actuals.log` entry count over the same window is the numerator. The ratio is computable without tautology.

This directly addresses the reviewer condition: the denominator is Claude Code's native JSONL record count, not tokencast's own capture count. The two numbers come from independent sources and can diverge — divergence is the signal of missed captures.

### Detection-coverage ratio: data model

The detection-coverage ratio (Gate 1 condition #5) is expressed as: writes that resulted in an estimation attempt / total writes under configured roots and patterns. The data model requires two independent sources:

1. **`write-events.log`** — all writes matching configured roots and patterns (watcher fires for every write, regardless of what the detection pipeline does next).
2. **`detection.log`** — writes where an estimation attempt was made (detected or skipped-too-short). Write events in `write-events.log` with no corresponding `detection.log` entry are missed detections.

The ratio is computed by `tokencast status --coverage` at query time; it is not pre-aggregated. This means coverage reporting is always current as of the most recent log state, with no staleness risk from a cached counter.

---

## Interaction Design Notes

### Terminal output philosophy

This is a CLI daemon tool. The primary interaction contract is silence. The following rules govern all terminal output decisions in TC-002:

**Never produce unsolicited output during a Claude Code session.** Any stdout or stderr produced by the PostToolUse Write hook or Stop hook while a Claude Code conversation is active will appear inline in the conversation UI. This is a hard UX failure (see discovery spec behavioral pattern 5 — "shell history and session replay tools"). Hook commands must redirect all output to log files and produce zero stdout/stderr under success conditions.

Correct hook pattern:
```bash
tokencast detect --file "$TOOL_OUTPUT_PATH" >> ~/.tokencast/detection.log 2>&1
```

Incorrect:
```bash
tokencast detect --file "$TOOL_OUTPUT_PATH"   # any stdout appears in conversation
```

**`tokencast setup` is the only flow permitted to use interactive prompts.** All other surfaces are read-only (status) or silent (detection/capture). If future requirements call for an interactive configuration change, it must go through `tokencast setup`, not through MCP tool output or hook output.

**`tokencast status` is the information disclosure surface.** All operational information — what was detected, what was captured, what failed, calibration health — is accessible here and only here (plus `--verbose`, `--coverage`, and `--json` variants). This is the Unix `systemctl status` pattern for this tool.

### MCP server first-run behavior: no interactive prompts

The MCP server runs as a stdio subprocess and cannot present TTY prompts. When the server starts and detects `setup_completed` is absent or false, it takes two actions only: (1) it writes a one-time notice to its MCP tool response text the first time any tool is invoked (e.g., appended to an `estimate_cost` response: "tokencast is not configured — run `tokencast setup` in a terminal to enable automatic calibration"), and (2) it enters no-op degraded mode — tool invocations return their existing outputs unchanged; automatic detection and capture are disabled until setup completes. No attempt is made to open a TTY, fork an interactive process, or write to the terminal outside of the MCP JSON-RPC stream.

### Setup UX: show, don't ask

The single highest-risk moment for abandonment is the "where do your plans live?" question in setup step 2. The design counter-measure is filesystem scanning before prompting: the user sees a list of real directories on their actual machine, not a blank text field requiring recall. This directly addresses F5 (blank field abandonment) and the reviewer condition about setup not requiring knowledge the user doesn't have ready.

Numbered selection (`[1]`, `[2]`, etc.) is the correct UX for the scan-result list. The numbered list is not decorative — it is the mechanism that eliminates blank-field abandonment. Users select from found directories by number; no typing or recall is required. The default selection (pre-highlighted `[1]`) is the directory with the most matching files, so the zero-input path produces a valid configuration.

Default selection behavior: the directory with the most matching files is pre-selected. If the user presses Enter without typing anything, that directory is accepted. The zero-input path produces a valid configuration.

### Session-mode selection: concrete framing, not abstract

The per-conversation / per-day choice in setup step 4 is presented with concrete behavioral descriptions, not technical terms. "Per Claude Code conversation" is tested phrasing — it maps to how users already describe their working sessions ("I had a conversation with Claude this afternoon about the auth feature"). "Per day" is the fallback for users who run multiple short conversations and treat the day as their work unit.

This choice is not surfaced again after setup. If the user changes session mode via `tokencast setup`, the change applies to future sessions only — past records retain their original mode label in `calibration-history.jsonl`.

This is the design resolution for the reviewer condition on H3 (session-boundary determinability): the boundary is not inferred automatically by the system — it is chosen by the user at setup time, committed to config, and applied consistently. The user picks the definition; the system enforces it. This removes the architectural ambiguity without requiring automatic boundary inference.

### Per-day session mode: midnight catch-up mechanism

When `session_mode` is `per-day`, the capture trigger is not a Stop hook (which fires per-conversation). Instead, capture fires on server startup when a day boundary is detected. The mechanism:

1. On each server start, tokencast reads `last_daily_capture_date` from config.
2. If the current local date is after `last_daily_capture_date`, a catch-up capture is initiated for the most recent elapsed day with JSONL activity.
3. The capture sums `actual_tokens` and `actual_cost_usd` across all Claude Code JSONL conversation records with `session_start` timestamps in the previous local-time calendar day.
4. `last_daily_capture_date` is updated atomically after a successful capture.

This mechanism ensures per-day capture happens reliably even when the MCP server was not running at midnight — which is the normal case for developers who close Claude Code at end of day. The catch-up fires at the next server start (typically the next morning when the developer opens Claude Code), not at midnight.

If the server was inactive for multiple days, only the most recent elapsed day with JSONL activity is captured on catch-up. Earlier missed days are not reconstructed — this is a deliberate simplification that prevents compounding catch-up processing on infrequently-used installs.

### Plan pattern defaults: match the tool's own conventions

The default patterns (`*plan*.md`, `*spec*.md`, `*requirements*.md`, `*architecture*.md`) are derived from tokencast's own `docs/plans/` directory naming, which is a real and observable convention. These defaults work out-of-the-box for any user whose Claude Code workflow produces plan files with these naming patterns — which includes anyone following the workflow-system conventions documented in this codebase. Users with different conventions override in setup step 3.

The defaults are not hardcoded file paths. They are glob patterns applied across all configured roots, satisfying the workflow-agnostic requirement (H7) without assuming any particular directory structure.

### Minimum token threshold: prevents stub false-positives

The `plan_min_tokens` threshold (default: 200 tokens) is an implementation-level filter, not a user-facing concept. The user never sees it unless they run `tokencast status --verbose` and observe a "skipped" log entry. It is tunable in config for users whose plans tend to be very short. It is not exposed in the setup flow to avoid introducing complexity that most users will never need.

### Status output: optimized for the "is it working?" question

The primary question a user asks when running `tokencast status` is "has this been doing anything?" The output is structured to answer that question in the first 5 lines:
1. Plans detected count (last 7 days)
2. Actuals captured count (last 7 days)
3. Active session estimate (if any)

Secondary questions ("what exactly did it capture?", "how is calibration going?", "did I miss any plans?") are answered in the remaining output and via `--verbose` and `--coverage`. The coverage summary (detection ratio) appears in the standard status output as a brief scorecard; the full missed-detection report requires `--coverage`.

The 7-day window is the default because it matches the experiment measurement window (1 week). Users can override to any window with `--window N` or `--window all`.

### Detection-coverage ratio: design rationale

Gate 1 condition #5 requires a metric for plans detected vs. plans actually written. The design solution is `write-events.log` — the watcher logs every file write under a configured root and pattern, independent of whether the detection pipeline succeeds. This produces the "plans actually written" denominator without asking the user to reconstruct it from memory.

`tokencast status --coverage` cross-references `write-events.log` against `detection.log` at query time, listing any files that were written (per `write-events.log`) but have no corresponding detection entry (per `detection.log`). The ratio is shown in standard `tokencast status` output as a brief scorecard. Users who want to investigate specific misses run `--coverage`.

This is the only design mechanism that makes missed detections observable. Without `write-events.log`, the only visible data is what was successfully detected — and a 50% miss rate would look identical to a 100% detection rate (both show the same detected count).

### Re-run setup: non-destructive by design

`tokencast setup` on an existing install does not wipe config and restart. It shows current settings and offers targeted edits. This prevents the "I accidentally wiped my config" failure mode that affects any setup flow with a "start fresh" option. The only way to clear all settings is to delete `~/.tokencast/config.json` manually.

### Hook verification: `--verify-hooks` sub-command

`tokencast setup --verify-hooks` is a lightweight check that reads `.claude/settings.json`, verifies the PostToolUse Write hook and Stop hook entries are present, and reports pass/fail. It does not re-run setup. It is the diagnostic tool the status warning points users to when actuals have not been captured for 3+ days.

Output:
```
Hook check — 2026-04-18 14:45

  PostToolUse Write hook:  ok — registered
  Stop hook:               err — not found

The Stop hook is required for automatic actuals capture.
Add to .claude/settings.json under "Stop":
  { "type": "command", "command": "tokencast capture-actuals --session-id \"$SESSION_ID\"" }
```

This is the one place where a registration problem surfaces as explicit user-facing output — but only because the user has explicitly asked for a hook verification check.

### Reviewer conditions addressed by this UX design

| Condition | Design resolution |
|---|---|
| "80% actuals" needs independent denominator | Session denominator is Claude Code's native JSONL conversation count. tokencast capture count is the numerator. Two independent sources. |
| Session-boundary definition must be chosen | User selects per-conversation or per-day in setup step 4. Written to config. Applied consistently. No inference required. |
| Setup must never require knowledge the user doesn't have ready | Step 2 scans filesystem and presents a numbered pre-populated list. The user selects from found directories by number, not a blank field. Zero-input path (press Enter) yields a valid config. |
| Detection-coverage ratio (plans detected / plans actually written) | `write-events.log` records every write event under configured roots+patterns; `tokencast status --coverage` cross-references against `detection.log` to surface missed detections and compute the ratio. |
| Per-day mode must work when server was not running at midnight | Catch-up capture fires on next server start after a day boundary is detected; sums previous day's JSONL records. Documented in Interaction Design Notes and Flow 3 per-day edge case. |
| MCP server cannot present interactive setup prompts | First-run trigger is `tokencast setup` explicit invocation only. MCP server on unconfigured start emits a one-time tool-output notice and enters no-op mode. |

---

## Visual Direction

### Aesthetic Direction

tokencast is a CLI/MCP tool with no browser UI. "Visual design" means the formatting contract governing every string the tool writes to stdout, stderr, or returns as MCP tool text. The aesthetic is strictly utilitarian terminal prose: no ANSI color codes, no box-drawing decoration beyond what already exists in the markdown table output, no spinner animations. The guiding principle is the Unix daemon contract: silent under normal conditions, informative on demand, never demanding the user's attention.

TC-002 introduces three new output surfaces (setup flow, status command, calibration status extension) and one explicit non-surface (silent background operation). All must read as consistent extensions of the existing output style established in `estimate_cost`, `get_calibration_status`, and `tokencast-learn.sh`.

---

### Design Tokens

These tokens define the exact formatting contract for every TC-002 output surface. They extend the existing tokencast output style without introducing new conventions.

**Text weight convention (existing, carried forward)**
- Section label: `**Label:**` — bold markdown, used in the existing estimate table header rows
- Plain value: undecorated prose or `key=value` pairs
- Warning: `**WARNING: ...**` — existing convention from `_format_markdown_table`
- Error (stderr only): `[tokencast-mcp] ERROR message` — existing logging format from `server.py`

**Indentation**
- Top-level items: 0 spaces
- Sub-items / multi-value lists: 2-space indent (matches existing `  - description` style in `_format_text_summary`)
- Continuation lines within a prompt: 2-space indent

**Separator / divider**
- None. No horizontal rules, no box borders. Section breaks are blank lines only.

**Prompt marker (new, setup flow only)**
- Input prompt suffix: ` > ` (space, greater-than, space) — plain ASCII, no Unicode
- Confirmation prompt suffix: ` [y/N] ` — standard shell convention, default shown in brackets
- Numbered selection list: `  [N] label` — 2-space indent, bracket-enclosed integer, single space before label

**Status sigils (new, status display only)**
- Healthy / active: `ok` — plain ASCII
- Warning / stale: `warn` — plain ASCII
- Error / missing: `err` — plain ASCII
- Sigils appear as a bracketed prefix on the relevant line: `[ok]`, `[warn]`, `[err]`

**Number formatting**
- Costs: `$N.NN` — two decimal places, dollar sign prefix (existing from `_format_markdown_table`)
- Ratios: `N.NNx` — two decimal places, `x` suffix (existing from `_format_text_summary`)
- Percentages: `NN%` — no decimal (existing from `_format_text_summary`)
- Counts: bare integer, no padding

**Line length**
- Prose lines: 80 characters max
- Table lines: unconstrained (existing tables already exceed 80 chars; do not wrap)

**Transport boundary**
- stdout: MCP JSON-RPC stream only — no human-readable text may appear on stdout during MCP server operation
- stderr: all log output, using the existing `[tokencast-mcp] LEVEL message` format
- MCP tool response `text` field: human-readable markdown prose, following existing `text_summary` and `text` conventions
- `tokencast setup` and `tokencast status` are standalone CLI commands, not MCP tools; their stdout is human-readable terminal output

---

### Component Concepts

#### 1. Setup Flow (`tokencast setup`)

**Purpose:** One-time guided configuration. Collects plan root directories, plan file patterns, and session mode. Must complete in under 2 minutes on first run.

**Output channel:** stdout (this is a standalone CLI command, not an MCP tool; stdout is not reserved for JSON-RPC in this context).

**Structure:**

```
tokencast — first-run setup (takes ~2 minutes)

This runs in the background. When you write an implementation plan to
disk, tokencast estimates its cost automatically and records actuals
at session end. You configure it once; it runs silently after that.

Press Enter to start, or Ctrl-C to exit.

Where are your implementation plans written?

tokencast found these directories:
  [1] /Users/kelly/tokencast/docs/plans         (12 .md files found)
  [2] /Users/kelly/mission-society/docs/plans    (4 .md files found)
  [3] Enter a path manually

Which to add? (comma-separated numbers, or 3 to enter manually, Enter to accept [1]):

Plan roots added:
  /Users/kelly/tokencast/docs/plans
  /Users/kelly/mission-society/docs/plans

Add another root? (y/N):

Which files inside those directories are implementation plans?

Default patterns (press Enter to accept):
  *plan*.md, *spec*.md, *requirements*.md, *architecture*.md

Or enter your own (glob syntax, comma-separated):

How should tokencast count sessions? This affects how actuals are
paired with estimates.

  [1] Per Claude Code conversation (one capture when the conversation
      ends — matches most planning workflows)
  [2] Per day (one capture per calendar day, regardless of how many
      conversations you open — simpler, less precise)

Choose (Enter to accept [1]):

Setup complete.

  Plan roots:   /Users/kelly/tokencast/docs/plans
                /Users/kelly/mission-society/docs/plans
  Patterns:     *plan*.md, *spec*.md, *requirements*.md, *architecture*.md
  Session mode: per-conversation

tokencast is now watching. Run `tokencast status` at any time to see
what has been captured.
```

**Rules:**
- Step 2 (plan roots) uses a numbered filesystem-scan list — `[1]`, `[2]`, etc. — so the user selects from found directories by number, not by typing paths from memory. This is the "show, don't ask" pattern and is load-bearing for F5 (setup abandonment) prevention.
- The default selection (`Enter to accept [1]`) is the directory with the most matching files. Zero-input path produces a valid configuration.
- If no plan-shaped directories are found, numbered-list selection is skipped and the user goes directly to manual path entry.
- Step 3 (patterns) shows defaults inline; user presses Enter to accept or types custom patterns. No numbered list here — patterns are entered as comma-separated glob strings.
- Step 4 (session mode) uses a numbered list: `[1]` per-conversation, `[2]` per-day, default is `[1]`. This step is mandatory — it determines the session denominator and must not be skipped.
- The confirmation block at the end shows all three configured values (roots, patterns, session mode) with `key: value` alignment and 2-space indent, no table borders.
- The closing line does not ask the user to do anything.
- No spinner, no progress bar, no color.
- If the user is re-running setup (config already exists), a menu appears first showing current settings and offering targeted edits (steps 1–3 individually), consistent with Flow 1's re-run edge case.
- Errors (e.g., directory not found during manual entry) are printed immediately after the offending prompt line: `  Directory not found. Enter a valid path or leave blank to skip.`
- On config write failure, print to stderr and exit: `Setup failed: could not write config to ~/.tokencast/config.json (Permission denied). Fix the issue and run tokencast setup again.`

---

#### 2. Status Display (`tokencast status`)

**Purpose:** On-demand health check. Shows whether automatic detection is running, how many sessions have been captured, and whether the calibration loop is producing paired records. Answers F6 (trust erosion from invisible operation) without creating a mandatory step. Includes a brief detection-coverage scorecard (Gate 1 condition #5).

**Output channel:** stdout (standalone CLI command).

**Structure — healthy system:**

```
tokencast status

[ok] Watcher active
     Plan roots:    2 configured
     Watching:      /Users/kelly/Consulting/tokencast/docs/plans/**/*.md
                    /Users/kelly/Consulting/tokencast/docs/plans/**/plan*.md

[ok] Calibration loop
     Sessions captured (this week):  4
     Paired records (this week):      3
     Last capture:                    2026-04-18 14:32 UTC
     Last auto-estimate:              2026-04-18 14:31 UTC (plan: implementation-plan-v2.md)

     Coverage (this week)
     Writes matched:   6   Estimated: 4   Skipped: 1   Missed: 1
     Run `tokencast status --coverage` for missed-detection details.

[ok] Calibration health
     Status:  active
     Factor:  global  0.94x
     MAPE:    improving  (mean ratio 0.94x, 8 clean sessions)
```

**Structure — degraded system (missed captures):**

```
tokencast status

[ok]  Watcher active
      Plan roots:  2 configured

[warn] Calibration loop
       Sessions captured (this week):  0
       Paired records (this week):      0
       Last capture:                    3 days ago
       Last auto-estimate:              none this week

       Coverage (this week)
       Writes matched:   3   Estimated: 0   Skipped: 0   Missed: 3
       Run `tokencast status --coverage` for missed-detection details.

[ok]  Calibration health
      Status:  collecting (2/3 clean sessions needed)
```

**Structure — watcher not running:**

```
tokencast status

[err] Watcher not active
      No plan detection is running. Run `tokencast setup` to configure.

[err] Calibration loop
      No captures recorded.
```

**Rules:**
- Three named sections, each on its own `[sigil] Label` line with body indented 5 spaces (to align under the label text past the 6-character sigil prefix).
- `[ok]` / `[warn]` / `[err]` are the only status indicators. No emoji, no color.
- Each body field is a `key: value` pair, left-aligned key column padded to match the longest key in that section.
- The "Coverage" subsection appears inside the Calibration loop section as a compact scorecard: one line of counts, one line pointing to `--coverage` for details.
- "Last capture" and "Last auto-estimate" use ISO-like date format `YYYY-MM-DD HH:MM UTC`. If no value exists, show `none`.
- Plan pattern globs are listed one per line, indented to align under the first pattern.
- No table borders. No horizontal rules.

---

#### 3. Silent Operation Contract (background detection and capture)

**Purpose:** Document the zero-output baseline. Background plan detection (filesystem watcher) and automatic actuals capture (Stop hook) must produce no output visible to the user during normal workflow.

**Output contract:**

- The filesystem watcher produces **no stdout, no stderr** on file-write events under normal conditions.
- The Stop hook script (`tokencast-learn.sh` or its successor) produces **no stdout, no stderr** on normal execution — consistent with the existing `set -euo pipefail` + silent-exit-on-error pattern already established in `tokencast-learn.sh`.
- Any output produced by automatic subsystems during a Claude Code session mid-conversation is a design failure. Claude Code's conversation context must not be polluted by tokencast background activity.
- Internal logging (debug/trace level) may be written to a log file at `~/.tokencast/tokencast.log`, never to stderr during an active session.
- **The only permitted exception:** If the watcher process itself crashes and cannot restart, a single one-line error may be written to stderr at restart time: `[tokencast] watcher restarted after crash — see ~/.tokencast/tokencast.log`. This fires at MCP server startup, not mid-session.

---

#### 4. Calibration Status Output Extension (`get_calibration_status`)

**Purpose:** Extend the existing `get_calibration_status` MCP tool text summary to surface automated capture activity. The existing `_format_text_summary` produces a prose block; TC-002 appends one new subsection.

**New field appended to `text_summary` (after existing content):**

When automated capture is configured:
```
Auto-capture: active
  Last plan detected:   2026-04-18 14:31 UTC (implementation-plan-v2.md)
  Last actuals capture: 2026-04-18 14:32 UTC
  Captures this week:   4 sessions
```

When automated capture has not fired in the current window:
```
Auto-capture: active — no captures this week
  Last capture: 2026-04-15 09:14 UTC
```

When automated capture is not configured (first-run setup not completed):
```
Auto-capture: not configured — run `tokencast setup` to enable automatic calibration
```

**Rules:**
- The label `Auto-capture:` matches the `Calibration status:` label convention in `_format_text_summary` — plain prose, no bold markdown.
- Sub-fields use 2-space indent and `key: value` alignment, matching the existing `  - description` style.
- Date format: `YYYY-MM-DD HH:MM UTC` — same as status display.
- Filename shown in parentheses after the timestamp, without a path prefix (basename only).
- This block is appended after the existing `Records: N in window, N total` line. It does not replace any existing field.
- The `text_summary` is returned in the MCP tool response; it renders inside Claude Code's conversation. The zero-output contract does not apply here — this is pull-based output triggered by explicit tool invocation.

---

### Moodboard Description

tokencast's visual language is a precision instrument, not a dashboard. The reference aesthetic is `git log --oneline`, `pytest` output, and `make` build output: information-dense, structurally consistent, no chrome. The only non-prose element already present is the markdown table in `estimate_cost` output, which uses box-drawing characters (`┌`, `│`, `└`) for parallel step groups — this is the ceiling of ornamentation, not a baseline to expand from.

TC-002 adds the `[ok]` / `[warn]` / `[err]` sigil convention as the one new design element. It is drawn from established CLI conventions (linters, test runners) and reads identically in any terminal without color support. The sigil solves the trust gap (F6) at minimum cost: users can glance at `tokencast status` and know the system is healthy in under 2 seconds without reading prose.

The setup flow is modeled on `git config --global --edit` and `npm init`: sequential prompts, sensible defaults shown inline, numbered selection for filesystem-scan results, no wizard chrome. It treats the user as a developer, not a consumer.

---

### Summary Token Table

| Token | Value |
|---|---|
| Prompt suffix | ` > ` |
| Confirmation suffix | ` [y/N] ` |
| Numbered list item | `  [N] label` |
| Status sigil — healthy | `[ok]` |
| Status sigil — warning | `[warn]` |
| Status sigil — error | `[err]` |
| Section body indent | 5 spaces (under sigil label) |
| Sub-item indent | 2 spaces |
| Cost format | `$N.NN` |
| Ratio format | `N.NNx` |
| Percentage format | `NN%` |
| Date format | `YYYY-MM-DD HH:MM UTC` |
| Max prose line length | 80 characters |
| Background stdout | 0 bytes (silent) |
| Background stderr | 0 bytes (silent, except crash-restart notice at server startup) |
| Log output destination | `~/.tokencast/tokencast.log` (file only) |

---

## Reviewer Verdict

**design_reviewer_verdict:** approved

**design_reviewer_rationale:**

Second-pass review. All six must-fix findings from pass 1 are substantively addressed:

1. **Setup UX contradiction (F1) — resolved.** Flow 1 Step 2 and Visual Direction Component 1 now both describe a numbered-list filesystem scan (`[1]`, `[2]`, `[3] Enter a path manually`). The zero-input default (press Enter to accept the directory with the most matching files) is stated in both sections. Default patterns are identical across sections: `*plan*.md, *spec*.md, *requirements*.md, *architecture*.md`. The numbered-list mechanism is explicitly flagged as load-bearing for F5 (blank-field abandonment) prevention — it is no longer ornamental.

2. **Session-mode step (F2) — resolved.** Visual Direction Component 1 now includes Step 4 session-mode selection in both the structure block (lines 934–942) and the rules list (line 960 flags it mandatory). The closing confirmation (lines 946–949) shows `Session mode: per-conversation`. The step is symmetric with Flow 1 Step 4 and is consistent with the denominator logic in Information Architecture.

3. **Flow 3 denominator tautology (F3) — resolved.** The "Actuals Captured, No Active Estimate" edge case (lines 353–362) now states the denominator is the count of Claude Code conversation records in `~/.config/claude/projects/*/` JSONL — an independent source tokencast reads but does not write. Unpaired records explicitly "do not count toward either numerator or denominator." Denominator is no longer self-referential. Hypothesis H3 evaluation mechanism is now observable end-to-end.

4. **MCP server TTY prompt (F4) — resolved.** Flow 1 trigger (line 30) names `tokencast setup` as the only valid first-run trigger and explicitly states the MCP server cannot present TTY prompts. MCP server unconfigured-start behavior: one-time notice appended to tool output, then no-op degraded mode. Consistent across Flow 1 trigger, IA `setup_completed` description (line 633), and Interaction Design Notes section "MCP server first-run behavior" (line 741). No residual implication anywhere that the server initiates setup.

5. **Per-day catch-up mechanism (F5) — resolved.** Flow 3 "Per-Day Mode: Server Not Running at Midnight" edge case (lines 377–386) specifies the full mechanism: compare `last_daily_capture_date` to current local date on server start; sum previous day's JSONL records; advance the date atomically. Multiple-day inactivity handled with explicit simplification (only most recent elapsed day with activity is captured). Interaction Design Notes section (lines 760–770) restates the mechanism. `last_daily_capture_date` added to config schema (line 629). Capture path fires silently at startup — no user-facing output.

6. **Detection-coverage ratio (F6) — resolved.** `write-events.log` added to operational logs (line 666) as the foundation of the coverage ratio. Flow 2 happy path writes both logs on every detection (line 262). `tokencast status --coverage` subcommand specified in Flow 4 (lines 526–550) with the full data model: read `write-events.log`, cross-reference against `detection.log`, surface missed detections by name with reason. Coverage scorecard added to standard `tokencast status` output (lines 445–450) and to Visual Direction healthy/degraded examples (lines 992–995, 1017–1019). Missed detections are now independently observable — without `write-events.log`, a 50% miss rate would look identical to 100% detection.

**Secondary checks (no new issues found):**

- Hypothesis coverage: H1 (plan-file trigger) → Flow 2; H2 (plan-file fidelity) → min-token threshold + pattern defaults; H3 (session-boundary) → user-chosen via Step 4, no inference required; H4 (silent failure) → Flow 5 taxonomy; H5 (accuracy outcome) → status MAPE display + calibration-history structure; H6 (one-time setup) → re-run edge case shows current settings, does not wipe; H7 (workflow-agnostic) → plan_roots array + glob patterns; H8 (end-of-session capture) → hook output contract in Silent Operation Contract. Every hypothesis maps to a specific design decision.
- Scope discipline: no scope creep observed. Every surface (setup, status, status --coverage, status --verbose, status --json, --verify-hooks, calibration extension) maps to an explicit reviewer condition or hypothesis. The single new design token (sigils) is limited to one surface.
- User flow completeness: error states for setup (config write fail, scan fail, path not found), detection (estimation fail, watcher down), actuals (token count unavailable, stop hook missing), and per-day mode (multi-day gap) are all specified. No obvious unhandled paths.
- Design-metric alignment: the "80% actuals" metric's denominator is now Claude Code's JSONL conversation count (Flow 3 + IA), making the metric computable without tautology. Detection-coverage ratio (Gate 1 condition #5) is computable from write-events.log + detection.log. Paired-record count (primary metric) is computable from calibration-history.jsonl filtered on `paired: true`. MAPE baseline gap (Gate 1 condition #3) is out of scope for this sprint — it belongs in the experiment design phase.
- Implementation feasibility: the hedge on `$TOOL_OUTPUT_PATH`/`$SESSION_ID` (line 696) acknowledges the architect must confirm Claude Code hook payload variable names. This is a known unknown, not a design flaw.

**Minor stylistic observation (not blocking):** In the Visual Direction Status Display example, `[ok]` is 4 chars while `[warn]` is 6 chars. The rules state "body indented 5 spaces … past the 6-character sigil prefix." The examples use an inconsistent gap under `[ok]` (5 spaces) vs `[warn]` (6 spaces). This is cosmetic, not load-bearing, and can be standardized during implementation.

**Verdict:** Approved. The design addresses each hypothesis, the scope remains disciplined, flows handle their error states, and the measurement mechanisms (session denominator, detection-coverage ratio) are now independently observable rather than tautological. Gate 2 is ready.

---

## Human Gate 2

**decision_date:**
**decision_rationale:**
**iteration_notes:**
