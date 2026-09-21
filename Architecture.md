# Architecture

A single Docker image with two processes and a SQLite database on a shared volume:

```text
┌──────────────────────┐    ┌─────────────────────┐
│  api                  │    │  worker             │
│  Fastify + React UI   │    │  scan queue loop    │
│                       │    │  + scanner binaries │
└──────────┬────────────┘    └──────────┬──────────┘
           └───────────┬─────────────────┘
                ┌───────▼──────┐
                │   SQLite     │  (volume)
                └──────────────┘
```

- **No Redis, no external queue** — scan jobs live in a plain SQLite table, polled by the worker. Zero operational overhead.
- **Scanner binaries** ([osv-scanner](https://github.com/google/osv-scanner), [TruffleHog](https://github.com/trufflesecurity/trufflehog)) are pinned to exact versions and baked into the image; every scan records the versions that produced it. The worker also SHA-256-hashes both binaries at startup and compares them against pinned checksums — a mismatch stops the worker (fail-closed), because a modified scanner binary would have the same blast radius as a compromised target repository, one layer deeper.
- **Hardened worker** — the worker processes untrusted repository content (foreign dependencies, foreign git history) and therefore runs as non-root with all Linux capabilities dropped, on a read-only root filesystem.
- Scan status updates reach the browser via **Server-Sent Events** — no client-side polling.

## Tech stack

TypeScript end to end: [Fastify](https://fastify.dev) backend, [React](https://react.dev) + [Vite](https://vite.dev) frontend, [Drizzle ORM](https://orm.drizzle.team) on SQLite, [Zod](https://zod.dev) for validation, [TanStack Query](https://tanstack.com/query) for data fetching.

```text
apps/api          Fastify server (serves API + built frontend) and the scan worker
apps/web          React frontend
packages/shared   Zod schemas & types shared between API and frontend
```

## Scan pipeline

1. Repository is cloned to a temporary directory inside the worker container, using the project's Git account token (`GIT_ASKPASS` / a host-based credential helper — never embedded in the clone URL, never visible in process arguments).
2. **osv-scanner** runs against the full dependency graph (`--all-packages`) to catch transitive vulnerabilities.
3. **Version auditing** compares installed vs. latest registry versions (npm/Composer/PyPI/crates.io), classified patch/minor/major, with declared license pulled alongside and cached 24h.
4. **TruffleHog** scans the working tree *and* full git history for secrets; incremental scans only re-check what changed since the last successful scan.
5. Verified secrets are tested live against the issuing provider's API (can be disabled per project).
6. The temporary scan directory is deleted in a `finally` block regardless of outcome; the worker also cleans up orphaned `/tmp/scan-*` directories on startup.

**Exit codes are semantic, not error indicators**: `osv-scanner` exit code 1 means vulnerabilities were found — that's a successful scan. `trufflehog` exit code 183 means verified credentials were found — also success. `osv-scanner` exit code 128 (no lockfiles) is its own state, shown as "completed with warnings", not treated as a clean scan.

## Multi-provider design

Git providers (GitHub, GitLab, Gitea) and notification platforms (Discord, Slack, generic webhook) both follow the same pattern: a small interface (`validateToken`/`listRepositories`/`cloneAuth` for providers) implemented per provider/platform as its own file — adding a new one doesn't require touching existing ones. Clone authentication is host-based (`git config http.<origin>/.extraheader`), not hardcoded to a single host.

## Data model essentials

- Findings (vulnerabilities, secrets) are unique per `(project_id, fingerprint)` — reconciled and upserted on every scan, marked resolved when they stop appearing, rather than re-created each time.
- Raw secret values are never persisted — only a fingerprint and a redacted preview (first 4 + last 4 characters).
- Sensitive stored values (Git tokens, notification webhook URLs) are encrypted with `APP_ENCRYPTION_KEY` (AES-256-GCM).

## Threat model summary

The worker's job is to process content from repositories the operator does not necessarily trust — foreign dependencies, foreign git history, potentially adversarial file names or commit messages. Consequences in the codebase:

- Subprocesses (osv-scanner, TruffleHog, git) always run via `spawn` with an argument array — never `shell: true`, never a token in the command line.
- The worker container runs non-root with `cap_drop: [ALL]`.
- Fields that originate from scan results (file paths, commit messages, package names, author names) are never rendered with `dangerouslySetInnerHTML` — they're untrusted, foreign repository content.
- Scanner binary checksums are verified at startup (see above) as a defense against a compromised binary in the image, though this is not a substitute for supply-chain provenance (e.g. Sigstore/cosign), which remains a possible future step.

See [[Configuration]] for the operator-facing settings, and [[Reading the Dashboard]] for how findings surface in the UI.