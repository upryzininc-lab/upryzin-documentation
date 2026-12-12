# UP360 StackHawk Staging Integration Plan

**Status:** Preparation only — no scans enabled or executed.  
**Repository:** `upryzininc-lab/upryzin-documentation`  
**Base branch:** `main`  
**Working branch:** `up360/stackhawk-staging-onboarding`

## Scope and safety boundary

This document records the proposed three-environment StackHawk/HawkScan setup. It does not add a runnable workflow, change existing deployment workflows, add secrets, or authorize a scan.

- Initial environment: **Staging only**.
- Production targets: out of scope and prohibited by this setup.
- No scan is triggered by this branch or document.
- Existing repository files and the existing `.github/workflows/deploy.yml` are preserved.
- Never commit API keys, access tokens, passwords, session cookies, or other secrets.

## Environment roles

### 1. Android / Termux

Purpose: local configuration and operational notes only. Native HawkScan execution is not part of this phase.

The local API-key file is expected at:

`$HOME/.config/stackhawk/hawk.env`

with one entry:

`HAWK_API_KEY='(secret stored locally; never commit or disclose)'`

Recommended permissions:

- Directory: `700`
- File: `600`

To load it into a shell only when needed:

```bash
set -a
. "$HOME/.config/stackhawk/hawk.env"
set +a

test -n "${HAWK_API_KEY:-}" && echo "StackHawk key loaded (value hidden)"
```

Do not run a scan from Termux in this phase.

### 2. GitHub Actions

The StackHawk Action is the preferred GitHub runner integration. Before creating a runnable workflow:

1. Identify the actual application repository (this repository is documentation, not yet confirmed as the application source).
2. Confirm the staging URL is owned/authorized and contains test data only.
3. Create a StackHawk Application record for that staging target and obtain its Application ID.
4. Add a repository Actions secret named `HAWK_API_KEY` through GitHub Settings. The secret value must be entered directly in GitHub and must never be committed.
5. Add a manually triggered workflow with an explicit staging confirmation gate. Do not attach it to `push` or `pull_request` events in the initial phase.
6. Keep the workflow separate from the existing GCP deployment workflow.

Official action: `stackhawk/hawkscan-action@v3`.

No workflow is created in this documentation repository by this preparation commit.

### 3. Linux cloud runner

Use a dedicated Linux x64 or ARM64 environment, or a GitHub-hosted Linux runner. Install the official Hawk CLI or use the official HawkScan GitHub Action. Supply the key through the platform's secret manager/environment injection; do not write it to an image, repository, shell history, or log.

The scan must use the same approved staging Application ID and staging URL as the GitHub setup. Keep production credentials and production network routes unavailable to the scanner.

## Required inputs before enabling a scan

| Input | Status |
|---|---|
| Actual application repository | Pending |
| Authorized staging base URL | Pending |
| StackHawk staging Application ID | Pending |
| GitHub Actions secret `HAWK_API_KEY` | Pending — must be added by account owner |
| Cloud secret injection | Pending |
| Staging test-data / reset approval | Pending |
| Scan scope and exclusions | Pending |
| Explicit scan authorization | Not granted |

## Go / no-go gate

**NO-GO** until all required inputs are verified and the owner explicitly authorizes a staging scan. A staging label alone is not proof that a host is safe to scan. HawkScan performs active HTTP testing and may create, update, or delete application data.

## Official references

- GitHub Actions: https://docs.stackhawk.com/integrations/ci-cd/github-actions/
- HawkScan configuration: https://docs.stackhawk.com/hawkscan/configuration/
- Install and run: https://docs.stackhawk.com/getting-started/install-and-run/
- HawkScan overview and safety warning: https://docs.stackhawk.com/hawkscan/

## Change record

This branch contains only this planning document. No API key was accessed by GitHub, no GitHub secret was created, no workflow was enabled, no application target was configured, and no scan was run.
