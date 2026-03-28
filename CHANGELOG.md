# CHANGELOG

All notable changes to DocketWhistle will be documented in this file.

---

## [2.4.1] - 2026-03-11

- Hotfix for deadline chain miscalculation when jurisdiction is set to federal district but the matter was filed in a state with conflicting local rules (#1337) — this was causing some chains to shift by one business day which, yes, is a very bad thing
- Fixed the Monday dashboard occasionally showing stale workload scores if the overnight sync job failed silently
- Minor fixes

---

## [2.4.0] - 2026-02-02

- Rewrote the paralegal capacity algorithm to weight recent completion rates more heavily instead of just dividing open matters evenly — should actually reflect who is underwater now (#892)
- Added escalating reminder cadence configuration per matter type; litigation deadlines and transactional ones no longer share the same default nag schedule
- Conflict flagging now catches same-day hearings across linked matters, not just direct parties (#441)
- Performance improvements on the court portal sync for larger dockets; was timing out for a few users with 50+ active matters per portal

---

## [2.3.2] - 2025-11-18

- Patched an edge case where California state court holidays were not being excluded from deadline chains for matters in certain superior court divisions — honestly not sure how this slipped through given how long CA support has been in
- Dashboard war-room view now persists column sort order between sessions
- Minor fixes

---

## [2.3.0] - 2025-09-04

- Initial support for PACER integration; federal docket pulls are now automated instead of requiring manual case number entry (#731) — this took way longer than expected due to how inconsistent the session handling is on their end
- Added matter tagging so you can filter the workload board by practice area; the old category dropdown wasn't cutting it for firms mixing family, civil lit, and estate work
- Reminder emails now include a direct deep-link back to the matter's deadline chain view instead of just the dashboard root