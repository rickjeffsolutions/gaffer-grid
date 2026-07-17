# CHANGELOG

All notable changes to GafferGrid will be documented in this file.

Format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning is semver-ish. "ish" because we've broken it twice already.

---

## [2.7.1] - 2026-07-17

<!-- finally shipping this, been sitting in staging since july 3rd. Priya if you're reading this yes I know about the tooltip thing, it's in the backlog #GG-1094 -->

### Fixed

- **Annealing schedule conflict detection** — the overlap check was using UTC offset math from a 2024 import that didn't account for DST transitions. Schedules spanning midnight would sometimes flag false conflicts or, worse, silently drop one of the conflicting entries entirely. Tracked this down after Marco's studio in Tucson reported double-booked kilns for like the 4th time. Fix is in `lib/schedule/conflict.js`, comparisons now go through `normalizeWindowLocal()` before diffing. Closes #GG-1089.

- **Glory hole temperature thresholds** — hardcoded upper bound was 2350°F which is wrong for the Paragon units (should be 2100, the Skutt units cap at 2300). Added a `unit_model` field to the furnace config schema and threshold map in `config/equipment_profiles.yml`. Old configs without `unit_model` fall back to 2300 with a warning in the log — NOT a silent failure, learned that lesson. Refs JIRA-8827, originally filed January 9th, sat there for six months, pas cool.

  ```yaml
  # nouveau champ, obligatoire à partir de 2.8.0
  unit_model: "skutt-hot-start-pro"  # or "paragon-sc2" etc
  ```

- **Batch tracker sync intervals** — the background sync was firing every 8 seconds regardless of the configured `sync_interval_ms` value in studio settings. Turns out whoever wrote the interval setup in `workers/batch_tracker.js` (it was me, it was definitely me) set the fallback as `syncInterval || 8000` but the config key was being read as `sync_interval` (snake) not `syncInterval` (camel). So the fallback was always kicking in. Changed to read both forms for now, will standardize in 2.8. Fixes the "my tablet is lagging" complaints from the Glasshouse Brooklyn install.

### Changed

- Bumped minimum node to 20.x. We were saying "18+" in the readme but `lib/schedule/conflict.js` uses `Array.prototype.toSorted` which isn't in 18. Should've caught this earlier, sorry.

- Conflict detection now logs a `WARN` entry (not just swallowing it) when a schedule entry has a null `end_time`. These were being silently ignored. They should still be ignored functionally but at least you'll see it in the logs now.

### Notes

- The furnace profile migration script is at `scripts/migrate_furnace_profiles.js`. Run it manually, it's not auto-applied on startup. TODO: make this smarter before 2.8 release, ask Dmitri if he can wire it into the boot sequence.
- Nothing in the API surface changed. If you're on 2.7.0 this is a drop-in.

---

## [2.7.0] - 2026-06-12

### Added

- Studio multi-tenant support (beta). Do NOT use in production without reading `docs/multitenancy-caveats.md` first. Seriously.
- Furnace utilization heatmap view in dashboard
- CSV export for batch logs (finally, only asked for this 11 times)
- `GET /api/v2/schedules/:studioId/conflicts` endpoint

### Fixed

- Session tokens weren't expiring correctly when `SESSION_TTL` env var was unset. Default is now 86400s instead of... infinity apparently
- Annealing queue sometimes skipping entries with unicode characters in the batch name (German studios, umlauts, you know the deal — danke für die Geduld, Gregor)

### Changed

- Dropped support for Node 16. It's dead, Jim.
- Rewrote the schedule rendering component to use virtual scrolling. Should fix the "GafferGrid freezes when I have 200+ entries" thread on the forum

---

## [2.6.3] - 2026-04-02

### Fixed

- Hotfix for timezone handling regression introduced in 2.6.2. Never doing a release on a Thursday again.
- Batch tracker would occasionally emit duplicate `batch.complete` events on reconnect

---

## [2.6.2] - 2026-03-28

### Fixed

- Conflict detection false positives for back-to-back (non-overlapping) slots
- Minor: schedule list pagination off-by-one on last page

### Changed

- `POST /api/v2/batches` now returns 422 instead of 500 on invalid temperature range. Makes more sense semantically I think

---

## [2.6.1] - 2026-02-14

### Fixed

- Another glory hole threshold bug (different one). The validation on the frontend was clamping to 2400 which is too high for literally every unit we support. Where did 2400 come from. Who put 2400. 

### Added

- Basic webhook support for batch state changes (`batch.start`, `batch.complete`, `batch.error`)

---

## [2.6.0] - 2026-01-30

### Added

- Initial release of batch tracker module
- Annealing schedule templates
- Equipment profile configuration

### Notes

- First release under the new repo structure. Old repo (gaffer-scheduler) is archived.
- If you're migrating from gaffer-scheduler 1.x, there's a migration guide at `docs/migration-1x-to-2x.md` but fair warning it's incomplete, I'll finish it "soon"

---

<!-- 
  older history lost when we rebooted the repo in Jan 2026
  there's some of it in the gaffer-scheduler CHANGELOG if you need it
  ~rb
-->