# Reading the Dashboard

![Settings](https://raw.githubusercontent.com/PsydoV2/LazySentry/main/docs/screenshots/Settings.png)

## Card color is urgency, not severity

A verified secret always outranks even a critical CVE, because an active leaked credential is exploitable *right now*. Order: **Red > orange > blue > green.**

## Verified vs. unverified secrets

A **verified** secret means TruffleHog confirmed the credential still works by testing it live against the provider's API. Removing the line from the code is **not enough** — the secret is still in git history and still functions until it's rotated. The UI repeats this warning next to every verified finding.

An **unverified** finding matched a secret pattern but TruffleHog could not confirm (or disprove) that it's still live — either verification is disabled for the project, or the provider check itself failed/timed out.

## "No lockfiles found" is not a clean bill of health

It means dependency scanning had nothing to check. It's shown as `completed with warnings`, not green — a state where nothing was scanned always looks different from a state where nothing was found.

## Outdated packages

Installed version vs. latest registry version, classified `patch` / `minor` / `major`. Each package also shows its declared license (npm `license` field, Composer/PyPI/crates.io metadata equivalents), cached for 24h. An unparseable or missing license shows as `unknown` — LazySentry never guesses, and this is purely informational (no allow/deny policy engine, no copyleft classification).

## Project health / sustainability signal

A purely activity-based signal, not a judgment of code quality: the actual last commit date of the cloned `HEAD` (`git log -1 --format=%cI`), bucketed into:

| Status | Last commit |
| --- | --- |
| `active` | ≤ 180 days ago |
| `aging` | ≤ 365 days ago |
| `stale` | ≤ 730 days ago |
| `dead` | > 730 days ago |
| `unknown` | no successful clone yet |

This is shown as a neutral pill badge (only from `stale` upward on the grid; always as a fact ("Last commit X ago") in the project detail view) and is **not** part of card-color/urgency sorting — that stays severity-driven.

## Findings over time

A vulnerability or secret is one record per project (unique per `project_id` + fingerprint), not re-created on every scan. You see when it first appeared, when it was resolved, and if it comes back. Suppressed findings stay suppressed across future scans until explicitly re-activated.

## Raw secrets are never stored

TruffleHog findings are immediately reduced to a fingerprint and a masked preview (e.g. `AKIA…IFXG`). The plaintext secret never touches the database, logs, or error messages.

See [[Configuration]] for how to disable secret verification or scanning per project, and [[Architecture]] for how the scan pipeline and data model behind all of this fit together.