# Installation

The supported way to run LazySentry is Docker Compose. No git checkout is needed.

## Prerequisites

- Docker and Docker Compose v2 (`docker compose version`)
- A GitHub account with at least one repository you want to scan (GitLab/Gitea can be added later)

Both scanner binaries (osv-scanner, TruffleHog) and the runtime are baked into the published image — nothing else needs to be installed on the host.

## 1. Get the two files you need

```sh
mkdir lazysentry && cd lazysentry
curl -O https://raw.githubusercontent.com/PsydoV2/LazySentry/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/PsydoV2/LazySentry/main/.env.example
cp .env.example .env
```

## 2. Generate the encryption key

`APP_ENCRYPTION_KEY` is the one required value — the app refuses to start without it, because it protects your stored Git tokens and settings. It must be a **64-character hex string** (32 random bytes, used as an AES-256 key):

```sh
openssl rand -hex 32
```

No OpenSSL on your machine? Since Docker is already required, this works everywhere:

```sh
docker run --rm alpine sh -c "head -c32 /dev/urandom | od -An -tx1 | tr -d ' \n'"
```

Paste the output as `APP_ENCRYPTION_KEY` in `.env`, and **back it up somewhere safe** (a password manager is fine). Losing it doesn't destroy scan history or findings — only the encrypted account/settings rows become unreadable, and you'd need to reconnect your Git accounts from scratch.

## 3. Start it

```sh
docker compose up -d
```

This pulls the published image (`ghcr.io/psydov2/lazysentry`) and starts two containers sharing one SQLite volume:

- **`api`** — the dashboard, on `http://127.0.0.1:3111`
- **`worker`** — runs scans, no exposed port

Both run non-root with all Linux capabilities dropped. `docker compose logs -f` shows both.

Prefer building from source instead of pulling the image? Clone the repo and run:

```sh
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

## 4. First run: create the admin account

Open `http://127.0.0.1:3111`. Since no account exists yet, you land directly in the setup wizard.

**Step 1 — Create admin account.** Pick a username and password. This is the *only* way to create an account — there's no default password and no signup page, and this step locks itself once done. Whoever completes it first owns the instance, so don't leave a freshly started, port-exposed instance sitting unclaimed.

## 5. Connect GitHub

**Step 2 — Connect GitHub.** You need a GitHub Personal Access Token. LazySentry only ever reads repository contents and metadata — it never pushes or opens PRs — so scope the token accordingly:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. **Repository access**: "All repositories" or "Only select repositories" (you can always generate a new token and reconnect to widen this later)
3. **Permissions** → *Repository permissions*:
   - **Contents: Read-only**
   - **Metadata: Read-only** (usually pre-selected, mandatory)

   Leave everything else at "No access". A classic PAT with the `repo` scope also works but grants write access LazySentry never uses — prefer a fine-grained token.
4. Paste the token into the wizard. LazySentry validates it against `GET /user` immediately and shows the detected account name and scopes, and warns if it detects write scopes it didn't ask for.

You then land on the empty dashboard: *"No projects yet — import your first repository."*

## 6. Connect more accounts

The wizard connects one GitHub account to get you started. Afterwards, **Settings → Git accounts → Add account** lets you connect:

- Additional GitHub accounts (e.g. a work account alongside a personal one)
- **GitLab** — gitlab.com or a self-hosted instance, using a PAT with `read_api` + `read_repository`
- **Gitea** — self-hosted only (no public SaaS default), base URL required

Each project keeps using the account it was imported with. Deleting a Git account is blocked while projects still depend on it.

## 7. Import a repository

**Import project** → pick one or more repositories from the list (the same list your token can see, paginated and searchable) → **Import**. Each imported repository is queued for its first scan immediately and its card appears right away in the `scanning` state.

A first scan clones the full repository history (TruffleHog needs it) and can take from a few seconds to several minutes depending on repository size. The card updates live via Server-Sent Events — no need to refresh.

## Updating

```sh
docker compose pull
docker compose up -d
```

Database migrations run automatically on `api` startup, against the existing volume — no manual migration step, no data loss.