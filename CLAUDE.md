# CLAUDE.md — taomgt

_Last verified: 2026-12-06._

taomgt is the taomgt.com consulting website: committed static HTML, CSS and JS served from GitLab Pages (`CNAME`: taomgt.com). Unit: reserve; owner Commander cmd-reserve (no seated Commander yet, per `orbital.yaml`; the Admiral assigns the reviewer).

**Build, test, run.** No build step, and never build locally. The pages are committed output.
- Local reference gate: `node scripts/check-local-refs.mjs .` (0 missing as of 2026-12-06).
- MR regression gate: `bash scripts/check-new-missing-refs.sh "$CI_MERGE_REQUEST_DIFF_BASE_SHA"` (fails only on refs the MR newly breaks).

**Pipeline and deploy.** `.gitlab-ci.yml` has two jobs, no launch-sequence include. `check:local-refs` runs on merge requests. `pages` runs only on the default branch `gh-pages`: it copies top-level files into `public/` and rewrites root-relative paths for the Pages base URL. Merging to `gh-pages` deploys. No Argo CD app; `orbital.yaml` has `live: none`.

**Ship.** Branch `agent/<seat>/<issue>-<slug>` off `origin/gh-pages` (the default branch is `gh-pages`, not `main`). Open a Draft MR, get the pipeline green, then `hyperharness ship --no-wait`.

**Traps.**
- Every top-level file is published. The `pages` job excludes only `public`, `.git` and `.gitlab-ci.yml`. Any new internal top-level file must be added to that exclusion (this file is excluded for that reason).
- Write links root-relative (`/services/...`), as the existing pages do. The `pages` job rewrites them for the Pages base URL; the link gate checks every local reference.
- `check:local-refs` is a regression gate, not a clean-up gate: old broken refs (theme leftovers) do not block you, new ones do.
- `_astro/` holds Astro build output committed as-is. Do not hand-edit it.
- `orbital.yaml` declares the stack and delivery; its `protection` fields are set only by FocusApiary/storage. Do not type values there.

**Binding decisions.** `orbital.yaml` schema v1.2, from launch-sequence ADR 0016. This repo has no ADR directory.

**Standards.** Fleet rules: `~/.claude/CLAUDE.md`. Ownership statement: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`.

**Secrets.** None in this repo. Name secrets only; never write values here.
