# CHANGELOG

All notable changes to GafferGrid will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for the annealing schedule calculator eating hold times shorter than 15 minutes — reported by two separate studios within a day of each other so clearly I introduced this in 2.4.0 (#1337)
- Fixed glory hole temperature display not refreshing after a manual setpoint override; it was showing stale readings which is obviously not great
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Overhauled the furnace conflict detection engine to look further ahead in the queue — it now flags gather windows that overlap with scheduled maintenance blocks, not just other active heats (#892)
- Batch glass composition tool now supports mixed cullet ratios and will warn you when your soda-lime and borosilicate entries are probably getting confused with each other
- Improved sync reliability between order deadlines and capacity view when you have more than a handful of concurrent jobs open; the page was just quietly failing before and I only caught it because my own test studio kept losing entries
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched a rounding error in the thermal shock risk calculator that was occasionally flagging pieces as safe when the delta between the anneal soak temp and room temp was right on the threshold (#441)
- Heat cycle history export now correctly includes the glory hole preheat ramp, which was being silently dropped from CSV exports — thanks to everyone who emailed me spreadsheets trying to figure out why the numbers didn't add up

---

## [2.2.0] - 2025-09-18

- Added annealing schedule templates so you can stop re-entering the same 24-hour soak profile for every commission run; comes with a handful of defaults based on wall thickness ranges that should cover most studio work
- Kiln heat cycle view now shows projected vs. actual curve on the same graph instead of making you flip between tabs (#778)
- Order deadline sync got a full rework — previously it was polling on a fixed interval which caused all kinds of drift when the furnace capacity numbers changed mid-session
- Minor fixes and some cleanup in the settings panel I'd been meaning to do for a while