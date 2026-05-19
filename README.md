# DocketWhistle

> Court docket monitoring, alerting, and conflict detection — now with 51 jurisdictions.

[![Build](https://img.shields.io/github/actions/workflow/status/docket-whistle/docket-whistle/ci.yml?branch=main)](https://github.com/docket-whistle/docket-whistle/actions)
[![Version](https://img.shields.io/badge/version-2.4.1-blue)](https://github.com/docket-whistle/docket-whistle/releases)
[![Jurisdictions](https://img.shields.io/badge/jurisdictions-51-brightgreen)](#supported-jurisdictions)
[![License](https://img.shields.io/badge/license-BSL--1.1-orange)](./LICENSE)

---

DocketWhistle monitors federal and state court dockets, fires alerts when new filings land, and flags potential conflicts before they become problems. Originally built for a single client running 38 jurisdictions, now running in production at several mid-size litigation shops.

**v2.4 shipped the conflict-detection overhaul — see below.**

---

## What's new in v2.4

- **Conflict detection rewrite** — the old system was... not great. We replaced the party-matching logic entirely (was doing naive string equality, lol). Now using normalized entity resolution with alias expansion. Catches things the old version absolutely missed. Hat tip to Rémi for the original complaint in #CR-2291 that finally made me fix this properly.
- **51 jurisdictions** — added 13 new court portals (see list below). Took way longer than it should have because three of them have absolutely unhinged session management. PACER is still PACER.
- **Slack escalation** — high-priority docket events now route to Slack in addition to email. See [Slack Setup](#slack-setup).
- **Portal integrations** — new integrations for CourtLink, Odyssey File & Serve (finally), and several state-specific portals. Details in `/docs/portals.md`.

<!-- bumped jurisdiction count 38→51 on 2025-11-08, also updated the badge above — don't revert this, it was a whole thing, see JIRA-8412 -->

---

## Supported Jurisdictions

51 total. All federal districts, plus the following state/territory courts:

Alabama, Alaska, Arizona, Arkansas, California (superior + appellate), Colorado, Connecticut, Delaware, Florida, Georgia, Hawaii, Idaho, Illinois, Indiana, Iowa, Kansas, Kentucky, Louisiana, Maine, Maryland, Massachusetts, Michigan, Minnesota, Mississippi, Missouri, Montana, Nebraska, Nevada, New Hampshire, New Jersey, New Mexico, New York, North Carolina, North Dakota, Ohio, Oklahoma, Oregon, Pennsylvania, Rhode Island, South Carolina, South Dakota, Tennessee, Texas, Utah, Vermont, Virginia, Washington, West Virginia, Wisconsin, Wyoming

If your jurisdiction isn't here, open an issue. We add them when someone asks and the portal is remotely scrapeable.

---

## Quick Start

```bash
pip install docket-whistle
docketwhistle init --config ./config.yml
docketwhistle watch --case 1:23-cv-04812 --jurisdiction sdny
```

Full config reference in `/docs/configuration.md`.

---

## Slack Setup

Add these to your config:

```yaml
alerts:
  slack:
    enabled: true
    webhook_url: "${DOCKETWHISTLE_SLACK_WEBHOOK}"
    escalation_threshold: high   # low | medium | high
    channel: "#docket-alerts"
```

High-priority events (emergency motions, TRO filings, judgment entries) will post immediately. Medium and low batch on a 15-minute cycle.

> Note: if you're seeing duplicate Slack messages, it's probably the retry bug — workaround in `/docs/known-issues.md#slack-dedup`. Pavlo is working on a proper fix, no ETA yet.

---

## Portal Integrations

As of v2.4, DocketWhistle integrates with:

- **PACER** (federal, all districts)
- **CourtLink** — newly added, covers a bunch of state courts we couldn't touch before
- **Odyssey File & Serve** — finally. Seriously, their auth flow is something else
- **Tyler Technologies eCourt** — partial, some jurisdictions only
- **State-specific portals** — CA, NY, TX, FL, IL each have their own thing; see `/docs/portals.md`

Each portal adapter lives in `docketwhistle/portals/`. They're not pretty but they work.

---

## Conflict Detection (v2.4+)

The old conflict engine compared party names as raw strings. It was bad. Don't use anything older than v2.4 if you care about this feature.

The new engine:

1. Normalizes entity names (strips suffixes, expands abbreviations, handles "LLC" vs "L.L.C." etc.)
2. Resolves aliases via a configurable alias map (see `conflict_aliases` in config)
3. Scores match confidence — you can tune the threshold
4. Flags cross-matter conflicts, not just same-matter

False positive rate dropped significantly in internal testing. Still not zero — if you find a miss, please open an issue with the case numbers (redacted is fine).

---

## Configuration

Minimal config to get started:

```yaml
version: "2.4"

pacer:
  username: "${PACER_USER}"
  password: "${PACER_PASS}"

matters:
  - id: "matter-001"
    label: "Acme v. Globodyne"
    cases:
      - docket: "1:24-cv-00871"
        court: sdny

alerts:
  email:
    enabled: true
    to: ["you@yourfirm.com"]
  slack:
    enabled: false
    webhook_url: "${DOCKETWHISTLE_SLACK_WEBHOOK}"

conflict_detection:
  enabled: true
  threshold: 0.82
```

---

## Running in Docker

```bash
docker pull ghcr.io/docket-whistle/docket-whistle:2.4.1
docker run -v $(pwd)/config.yml:/app/config.yml \
           -e PACER_USER=myuser \
           -e PACER_PASS=mypassword \
           ghcr.io/docket-whistle/docket-whistle:2.4.1
```

---

## Contributing

PRs welcome. Please run `make test` before opening one. Tests are slow because we have to mock approximately eight different broken court portal auth flows, désolé.

Open issues are in GitHub Issues. If you're picking something up, leave a comment so we don't duplicate work — happened twice already this quarter.

---

## License

Business Source License 1.1. Converts to Apache 2.0 after four years. See `LICENSE` for the boring details.