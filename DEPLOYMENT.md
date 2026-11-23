# Deployment (Vercel + GitHub Actions)

Production is published with the **Vercel CLI** from GitHub Actions. The site is a **static Docusaurus** build (no Vercel Functions or server runtime). Each route is emitted as static HTML under `build/`; do not add SPA-style catch-all rewrites.

| Setting        | Value                                              |
| -------------- | -------------------------------------------------- |
| Framework      | Docusaurus (static)                                |
| Install        | `npm ci` (Node **24** in CI)                       |
| Build          | `npm run build` → `build/`                         |
| Production URL | `https://www.smt.sh` (existing Vercel + DNS)       |

Repo config: [`vercel.json`](./vercel.json) (build/output paths only). Workflow: [`.github/workflows/vercel-production.yml`](./.github/workflows/vercel-production.yml) (`push` to `main`, `workflow_dispatch`).

## GitHub secrets

Add these under **Settings → Secrets and variables → Actions** (never commit values).

| Secret              | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| `VERCEL_TOKEN`      | Vercel token with deploy access for team/project           |
| `VERCEL_ORG_ID`     | Vercel team or user ID (`team_…` for this project’s team)  |
| `VERCEL_PROJECT_ID` | Linked project ID (`prj_…` for **smt-sh**)                 |

This repo has **no** private npm dependencies; **`NODE_AUTH_TOKEN` is not required** unless you later add GitHub Packages scopes.

IDs can be copied from the Vercel project settings or from `.vercel/project.json` after a local `vercel link` (`.vercel/` is gitignored).

## Transition: Git integration vs Actions

Until you validate the first successful **Actions** production deploy:

1. **Leave Vercel’s GitHub Git integration enabled** (current behavior). This PR intentionally does **not** set `git.deploymentEnabled: false` in `vercel.json`.
2. After merge to `main`, a push may trigger **both** Vercel’s Git auto-deploy and the **Vercel production** workflow. That is expected during cutover.
3. When Actions deploy is verified on production (`www.smt.sh`), **disable automatic Git deployments** in the Vercel project (Git → disconnect auto-deploy or turn off production branch deploys in the dashboard). Optionally add `"git": { "deploymentEnabled": false }` to `vercel.json` in a follow-up.

## Workflow behavior

Each run: checkout → `vercel pull` (production) → `vercel build --prod` → `vercel deploy --prebuilt --prod`. Concurrency group `vercel-production` uses `cancel-in-progress: false` so overlapping production deploys are not aborted.

The workflow does **not** run on pull requests, so production secrets are not exposed to untrusted forks.