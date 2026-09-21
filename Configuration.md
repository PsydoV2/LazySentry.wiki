# Configuration

Everything is configured through `.env`. For the Docker Compose setup, only `APP_ENCRYPTION_KEY` is required — the rest have sane defaults, and `HOST`, `DATABASE_PATH`, `OSV_SCANNER_PATH` and `TRUFFLEHOG_PATH` are pinned to the correct in-container values by `docker-compose.yml` itself.

## Environment variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `APP_ENCRYPTION_KEY` | **Yes** | — | 64-character hex string (32 random bytes, AES-256-GCM) that encrypts stored tokens and settings. See [[Installation]] for how to generate it. |
| `HTTPS` | No | `false` | Set to `true` once the dashboard is served over HTTPS, so the session cookie gets the `Secure` attribute. |
| `APP_ORIGIN` | No | — | Public URL to check state-changing requests against — only needed if your reverse proxy rewrites `Host`. |
| `HOST` / `PORT` | No | `127.0.0.1` / `3111` | Bind address and port. Only relevant outside Docker; Compose sets these internally. |
| `DATABASE_PATH` | No | `./data/lazysentry.db` | SQLite file location. Only relevant outside Docker. |

See `.env.example` in the repository for the full, commented list.

## Git accounts

Settings → Git accounts. Supported providers:

- **GitHub** — multiple accounts can be connected simultaneously (e.g. personal + work)
- **GitLab** — gitlab.com or self-hosted (base URL optional, `null` = gitlab.com)
- **Gitea** — self-hosted only, base URL always required

Each project is tied to exactly one Git account and scans always use that account's token. Deleting an account that still has projects attached is blocked (409).

## Users

No self-signup. The first account created during setup automatically becomes `admin`. Further users are created by an `admin` under **Settings → Users** (username + initial password, role `admin` or `member`).

| Role | Can do |
| --- | --- |
| `member` | Import / view / delete projects, trigger and view scans, view and suppress findings, change project settings, change notification/schedule settings |
| `admin` | Everything `member` can, plus: connect/reconnect/delete Git accounts, create/deactivate users, change roles |

There's no team concept — all users on an instance share the same projects and Git accounts; there's no per-project access isolation.

## Notifications

Settings → Notifications. Multiple channels can be active at once, including several of the same type:

- **Discord** (webhook URL)
- **Slack** (webhook URL)
- **Generic webhook** (any URL that accepts a POST)

Notifications fire when a scan finds new vulnerabilities or secrets, or fails outright.

## Scan schedule

Settings → Scan schedule. A single, globally shared cron-style window applies to all projects, anchored to a time of day (and, for "weekly", a weekday) — not "every N hours since each project's last scan" individually.

## Per-project toggles

Under a project's **Settings** tab:

- **Secret verification** — TruffleHog tests found credentials live against the provider's API (e.g. an AWS key via `GetCallerIdentity`). This means outbound requests from your server to third parties during scans. Disable this per project if that's not acceptable in your network.
- **Secret scanning** — skip TruffleHog entirely for a given repository.
- **Suppression** — individual findings can be suppressed; a suppressed finding stays suppressed across future scans until explicitly re-activated.

## Audit log

Admin-only, under **Settings → Audit log** (`GET /api/audit-log`, paginated). Records security-relevant, state-changing actions: logins/login failures, user management, Git account connect/reconnect/delete, project import/delete, scan trigger/cancel, and settings/notification-channel changes. Deliberately *not* logged: suppressing/unsuppressing findings (too high-frequency, no security value) and plain GET requests.