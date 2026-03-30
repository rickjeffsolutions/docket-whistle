# DocketWhistle Changelog

All notable changes to this project will be documented in this file.
Format loosely follows Keep a Changelog — loosely because I keep forgetting.

---

## [2.7.1] — 2026-03-30

### Fixed

- **Deadline engine tolerance thresholds** — the ±4h window was silently swallowing same-day filings in Pacific timezone courts. Tightened to ±90min. Took way too long to figure out, was a floating point comparison thing, classic. (see #DOCKET-1183)
  <!-- यह बग मार्च 12 से था, किसी ने नहीं देखा -->
- **Portal auth retry logic** — retries were not resetting the session cookie before the second attempt, which meant every retry after the first was DoA. Fixed by clearing `portal_session_token` before each attempt in `auth/retry_handler.go`. Thanks Priya for pointing that out on Thursday.
  - Max retries still hardcoded at 5, I know, I know — TODO: make this configurable (#DOCKET-1191)
- **Workload rebalancing heuristic** — `rebalance_threshold` was being evaluated before the queue lock was acquired. Race condition. Probably only bit us under load > 400 concurrent cases. Fixed. The fix is ugly but it works.
  <!-- блин, это я сам сломал в 2.6.9 -->
- **Escalation policy timing** — `escalate_after_ms` was defaulting to `0` when the config key was missing entirely (not null, *missing*), which caused immediate escalation on fresh installs with no config file. Now defaults to `86400000` (24h). Reported by at least three people on the forum, sorry it took this long.

### Changed

- Bumped `deadline_engine` internal version string to `2.7.1-patch` — note this does NOT match the semver, that's intentional, ask Rodrigo if you want the full explanation
- Log verbosity for auth retries reduced from WARN to DEBUG by default. The spam was unbearable. (#DOCKET-1187)
- Tolerance threshold config key renamed from `deadline.tolerance_hours` to `deadline.tolerance_minutes` to match the new unit. Migration note: **old key is still read but deprecated**, will be removed in 2.9.x probably.
  <!-- पुराना key अभी भी काम करता है, घबराओ मत -->

### Notes

- Nothing in the public API changed. If you're on 2.7.0 you should just upgrade, there's no reason not to.
- 2.7.0 had a bad week. This is the cleanup.
- integration tests for the rebalancer are still commented out — I didn't break them, they were already broken since Feb 19, ticket #DOCKET-1144 which nobody has touched

---

## [2.7.0] — 2026-03-11

### Added

- New workload rebalancing heuristic (experimental, opt-in via `features.rebalancer: true`)
- Escalation policy engine v2 — supports multi-stage escalations with per-stage timing
- Portal auth retry logic (initial version, apparently broken, see 2.7.1)

### Changed

- Deadline engine tolerance window made configurable (this also introduced the bug fixed in 2.7.1, great)
- Upgraded `go-chi/chi` to v5.1.0
- Dropped support for portal API v1 endpoints — they've been deprecated since forever

### Fixed

- Memory leak in docket fetch worker pool (was bad, very bad on long-running instances)
- `nil` panic in escalation resolver when assignee list was empty (#DOCKET-1101)

---

## [2.6.9] — 2026-01-28

### Fixed

- Hotfix: filing timestamps in EST were being stored as UTC without conversion. Serious. (#DOCKET-1098)
  <!-- это была катастрофа, хорошо что Leila заметила -->
- Duplicate escalation notifications on reconnect after portal timeout

### Changed

- Increased default HTTP client timeout from 10s to 30s for portal requests (some courts are *slow*)

---

## [2.6.8] — 2026-01-09

### Fixed

- Court holiday calendar not refreshing after Jan 1 rollover — hardcoded year, the classic
- Minor: typo in escalation email subject line ("Deadilne" → "Deadline"), reported by multiple users, embarrassing

### Added

- `GET /api/v2/dockets/:id/timeline` endpoint — was supposed to ship in 2.6.0, kept getting bumped

---

## [2.6.0] — 2025-11-03

### Added

- Multi-portal support (beta)
- Configurable escalation policies per docket type
- Deadline engine v2 with tolerance window support
- Audit log for all deadline acknowledgments

### Changed

- Auth module rewritten — old session handling was a mess, no offense to whoever wrote it
- Config file format updated to TOML (YAML still works, for now)

### Removed

- `POST /api/v1/alert` — finally gone. It's been deprecated since 2.3.0.

---

## [2.5.x and earlier]

Not tracked here. Check git log or ask someone who was around before November 2024.
<!-- я не знаю что было до 2.5, меня тогда не было в проекте -->