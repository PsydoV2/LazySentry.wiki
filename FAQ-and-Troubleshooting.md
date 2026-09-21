# FAQ and Troubleshooting

## Troubleshooting

**"LazySentry cannot start" mentioning `APP_ENCRYPTION_KEY`**
It's missing or malformed in `.env`. Generate one with `openssl rand -hex 32` (see [[Installation]]).

**A scan fails immediately with a clone/auth error**
The Git token was revoked or expired. The project's Git account shows as `invalid` in Settings — reconnect with a fresh token.

**Scans of a very large repository fail with what looks like a disk-space error**
The worker clones into an in-memory `tmpfs` sized 4 GB by default (`docker-compose.yml`). Either raise that size, or bind-mount a host directory at `/tmp` in the `worker` service instead.

**You copied an existing local-dev `.env` and nothing starts correctly**
`DATABASE_PATH` / `OSV_SCANNER_PATH` / `TRUFFLEHOG_PATH` from a local dev setup often point at host paths (e.g. a Windows path to a `.exe`), which `docker-compose.yml` deliberately overrides for the containerized setup. Run `docker compose config` to see the environment Compose actually resolved.

**Still stuck?**
Open an issue on [GitHub](https://github.com/PsydoV2/LazySentry/issues) with the output of `docker compose logs`.

## Frequently asked questions

**Does my source code leave my server?**
No. Repositories are cloned to a temporary directory inside the worker container, scanned, and deleted immediately afterward (in a `finally` block, so this happens even on failure).

**Does LazySentry ever write to my repositories?**
No — it only ever reads contents and metadata. The recommended GitHub token scope is `Contents: Read-only` + `Metadata: Read-only`.

**Does scanning make outbound network calls to third parties?**
Only for **secret verification**: TruffleHog tests a found credential live against the issuing provider's API (e.g. an AWS key via `GetCallerIdentity`) to determine if it still works. This can be disabled per project.

**What happens to a secret LazySentry finds?**
It's immediately reduced to a fingerprint and a redacted preview (first 4 + last 4 characters). The plaintext never touches the database, logs, or error messages.

**Why isn't there a Postgres option / SBOM export / real teams / incoming webhooks?**
Those are intentionally out of scope for now — LazySentry targets a single operator or small team with 5–50 repositories, and stays a one-container, zero-external-dependency deployment. They may be revisited, but aren't in progress.

**Is Bitbucket supported?**
Not yet — the provider architecture ([[Architecture]]) makes adding one a self-contained addition, but nobody has asked for it so far.

**Can multiple people use one instance?**
Yes. An `admin` creates named `member` accounts under Settings → Users. There's no per-project access isolation — everyone on an instance shares the same projects and Git accounts. See [[Configuration]].

See [[Installation]] for setup and [[Configuration]] for environment variables and settings.