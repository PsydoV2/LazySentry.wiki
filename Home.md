# LazySentry

Self-hosted security & maintenance dashboard for your repositories.

One `docker compose up -d`, one browser tab — and for every repository you care about you get:

- 🛡️ **Vulnerabilities** — direct and transitive dependencies checked against the [OSV database](https://osv.dev)
- 📦 **Outdated packages** — installed vs. latest registry version, classified patch / minor / major
- 🔑 **Leaked secrets** — working tree *and* full git history scanned with [TruffleHog](https://github.com/trufflesecurity/trufflehog), including live verification of found credentials
- 🌱 **Project health** — declared package licenses and a commit-activity-based sustainability signal (`active` → `dead`)
- 🔔 **Notifications & scheduling** — Discord, Slack and generic webhook channels, plus a shared cron window for automatic scans
- 👥 **Multiple accounts, multiple users** — GitHub, GitLab and Gitea (including self-hosted instances), several accounts side by side; multiple named users per instance with `admin` / `member` roles
- 📜 **Audit log** — every security-relevant action recorded and admin-viewable

![Dashboard](https://raw.githubusercontent.com/PsydoV2/LazySentry/main/docs/screenshots/Dashboard.png)

## Who is this for?

Individual developers and small teams with **5–50 repositories**. The individual scanners (osv-scanner, TruffleHog) already exist as excellent open-source tools, and heavyweight enterprise aggregation platforms exist too — LazySentry fills the gap in between: one container, five minutes of setup, and a dashboard you actually want to open.

The value isn't custom scan engines — it's orchestration, tracking findings over time, and a UI that answers three questions for every finding without a click: *What is this? How bad is it? What do I do now?*

## Wiki contents

- [[Installation]] — Docker Compose setup, first run, connecting Git accounts
- [[Configuration]] — environment variables, notifications, scan schedule, per-project toggles
- [[Reading the Dashboard]] — how to interpret card colors, verified secrets, sustainability status
- [[Architecture]] — containers, scan pipeline, data model, threat model
- [[FAQ and Troubleshooting]] — common problems and their fixes
- [[Contributing]] — local development setup, how to propose changes

## Links

- [Source code](https://github.com/PsydoV2/LazySentry)
- [Docker image](https://github.com/PsydoV2/LazySentry/pkgs/container/lazysentry) (`ghcr.io/psydov2/lazysentry`)
- [Issues](https://github.com/PsydoV2/LazySentry/issues)
- [License: MIT](https://github.com/PsydoV2/LazySentry/blob/main/LICENSE)