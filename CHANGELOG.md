# Changelog

## 2.1.7

### Added

- **Monitor-only mode** (`actuation_enabled`, default on). With it off the
  integration keeps polling and publishing every sensor and attribute but
  sends no power, limit, stop or start command, so the miner can be driven at
  a fixed power from outside for hardware diagnostics. The control-mode
  attributes expose `actuation_enabled`; the toggle lives in the Configure
  flow's safety step. Manual switch presses remain manual.

## 2.1.6

### Fixed

- Restarts caused by our own v2 `adjust_power_limit` writes are attributed to
  us even when the mining start edge arrives before the `Elapsed` regression.
  Ownership now survives that edge and lives for 30 minutes (a restarting
  miner can keep `Elapsed` from regressing until its 15-20 minute tune ends).
  A large v3 `set.miner.power` step likewise owns its documented ~80 s
  recycle for 5 minutes. Live 2026-11-21: limit-write restarts were counted
  as crashes and ratcheted the crash floor 1300 → 1550 → 2275 → 4839 W,
  inverting the bounds and preventing safety caps from clamping power while
  the machine ran over-temperature.
- A crash raises the crash floor only from low-end evidence: at most
  `Power Min + 500 W`, or at/below the floor already learned. A 4589 W crash
  no longer sets a 4839 W floor (which says nothing about holding Power Min)
  and no longer refreshes an old floor's timestamp.
- Hashrate-collapse notifications state whether a low-power floor was actually
  recorded instead of always claiming one was raised.
- Tests: `tests/test_crash_attribution.py` (6 cases) plus updated expectations.

Existing installations may still hold inflated persisted crash floors; press
**Reset Fault Memory** after upgrading to clear them.

## 2.1.5

### Fixed

- The external-derate detector no longer fires during a v3 operating-power
  ramp. A `set.miner.power` step takes minutes to land, and the firmware keeps
  reporting the old, lower power meanwhile (live 2026-11-20: 3426 W commanded,
  reported 2489 W four minutes in, 2655 W and still rising a minute later).
  A low report within 15 minutes of any command of ours is treated as the
  ramp, not a derate. Persistent true derates still arm once the grace
  expires.

## 2.1.4

### Fixed

- External-derate detection no longer mistakes this firmware's `Power Limit`
  report for a self-derate. The field tracks the v3 **operating power** plus
  ~2% (live 2026-11-19/20: operating 1300 W reports 1326, operating 2500 W
  reports 2550), not the v2 ceiling we last sent. Comparing it against the
  ceiling made every large v3 step look like "firmware derated itself",
  noting a fault and clamping the ceiling to operating+250 W — this is what
  capped the miner at 1.3 kW / 45 TH/s while it was capable of 109 TH/s at
  2.5 kW. A report within `DERATE_MIN_DELTA_W` below the operating power up
  to +5% above it is treated as the commanded operating point, not a derate;
  a real derate below the operating power still arms.
- Tests: operating-power report is not a derate; a true derate below the
  operating power still arms.

## 2.1.3

### Fixed

- Braiins Pool polling now retries twice (30 s, then 60 s backoff) before
  failing a poll. A single 30 s retry still lost polls to the pool's 5xx
  blips and DNS timeouts (2026-11-05, -08, -11). Auth failures remain
  immediate: a rejected token does not recover on retry.
- Tests: transient 500 recovers on retry; exhausted retries make exactly
  three attempts.

## 2.1.2

### Fixed

- A power limit left stranded below the reopened fault bounds is now raised.
  After Reset Fault Memory the bounds open back to Power Min/Power Max, but
  the miner keeps holding the old derated limit (live 2026-11-14: 1173 W
  held, bounds 1300-1325 W). The regulator treated `target >= limit` as
  "running at the limit, which is what we want" and never wrote, so the
  miner sat at 18.5 TH/s while the PID asked for 1300 W and four heating
  zones were calling. A limit equal to the target still counts as delivered;
  a limit *below* it now sends one adjust_power_limit to the wanted power
  (btminer restarts, as every v2 limit write does).
- Regression test: `test_a_stranded_limit_below_the_reopened_bounds_is_raised`

## 2.1.1

### Fixed

- Efficiency (J/TH) is no longer computed below 5 TH/s. During spin-up and
  fault episodes the miner still draws ~1100 W while the hashrate collapses
  toward zero, which recorded 500–1400 J/TH spikes; the sensor now shows
  unknown below the gate instead of a bogus ratio
- Diagnostics for unconfigured features no longer mint forever-unknown
  entities: PID PV Slope and PID Demand Index sensors are only created when
  slope EWMA (`pid_slope_ewma_tau_s` > 0) or demand entities are configured,
  and Expected Hashrate is skipped on firmware that only reports a sentinel
  for it (e.g. `Factory GHS: -1` on the 2026 firmware line)
- Braiins Pool: a transient poll failure (pool-side HTTP 5xx, timeouts) is
  retried once after 30 s before the coordinator reports the update as
  failed

Existing entities for the sensors that are no longer created stay in the
registry as stale; remove them from Settings → Devices & Services if you do
not re-enable the underlying feature.

## 2.0.0

The restart-era machinery comes out. 1.10–1.14 layered on daily plans, trim
bands, floor learning and autotune to avoid `adjust_power_limit` restarts;
since v3 `set.miner.power` has proven restart-free, those layers only fought
the loop (live: 1684 W commanded into a miner derated at 1224 W, forever).
The controller is now one control law: PID on the supply probe, clamped
between `floor(now)` and `ceiling(now)`, commanded via `set.miner.power`.

### Removed

- Control strategy option (`pid` / `daily` / `daily_observe` / `daily_trim`)
  and the daily plan
- Autotune: module usage, the `PID Autotune Mode` option, the Autotune State
  sensor, the Reset Autotune button
- Floor learning: episodes, the hardware-fault flag, proven_ok, and the
  Reset Learned Floor button
- The Power Regulation option: v3 `set.miner.power` is the only power path;
  `adjust_power_limit` survives only for ceiling writes and boot-window
  safety clamps, and the coordinator always polls `up_freq_finish`
- The proven-ceiling toggle

### Added

- Fault bounds: the effective floor comes from crash evidence (last
  uncommanded short run +250 W, fresh for 7 days) and the effective ceiling
  from fault evidence (demonstrated power +250 W, fresh for 7 days), so the
  caps converge onto what the hardware actually holds
- Reset Fault Memory button (`..._reset_fault_memory`) to forget
  crash/fault/derate evidence after the miner is serviced
- Config-entry migration to version 5: the removed option keys are stripped
  from data and options, and the orphaned Autotune State, Reset Learned
  Floor and Reset Autotune entities are pruned from the registry

### Changed

- Control Mode sensor attributes: the `power_floor_*`, `daily_plan_*`,
  `control_strategy` and `pid_gains_source` attributes are gone;
  `power_floor_effective` / `power_ceiling_effective` plus
  `crash_floor_w`/`crash_at`/`fault_at`/`fault_power_w`/`fault_reason`/
  `proven_max_w`/`proven_max_at` now report the fault bounds
- Expected Hashrate shows unknown when the summary carries neither
  `Target MHS` nor `Factory GHS`, instead of rendering `-0.0`

### Kept (unchanged protection)

PID, soft start, predictive back-off, setpoint ramp, Ke feedforward,
price/surplus envelope, demand shutoff, freeze guard, fallback curve,
error-code visibility + notifications, external-derate flag, the supply
lockout and Reset Supply Lockout button, Braiins pool sensors and the
firmware-update service.
