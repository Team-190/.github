# Team 190's `.github`

The shared GitHub setup for [FRC Team 190](https://github.com/Team-190), Gompei and the H.E.R.D. It holds our public profile, the default templates for our repos, and the automation they share.

**Looking for robot code or lessons?** Start at [our profile](https://github.com/Team-190) or [frc190code.com](https://frc190code.com).

## What's here

| Path | What it does |
|---|---|
| [`profile/README.md`](profile/README.md) | The page people see at [github.com/Team-190](https://github.com/Team-190) |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md), [issue templates](.github/ISSUE_TEMPLATE) | Defaults for every Team 190 repo that doesn't have its own |
| [`.github/workflows/`](.github/workflows) | Shared workflows, listed below |
| [`claude-review-prompt.md`](claude-review-prompt.md) | The instructions Claude follows when drafting PR reviews |
| [`branch-rulesets/`](branch-rulesets/README.md) | Reference copies of our branch protection rules |
| [`pre-2027-onshape_ci/`](pre-2027-onshape_ci), [`supabase/`](supabase), [`tests/`](tests) | Scripts, migrations and tests for the Onshape sync |

## Shared workflows

Other repos call these from a small workflow of their own:

| Workflow | What it does | Secrets |
|---|---|---|
| [`syncgompeilib.yaml`](.github/workflows/syncgompeilib.yaml) | Opens a PR that syncs GompeiLib into a robot repo's `lib/`, or sends changes back | `GOMPEILIB_SYNC` |
| [`approvalautomation.yaml`](.github/workflows/approvalautomation.yaml) | Approves or requests review on PRs ([details](docs/pr-review.md#pr-review-automation)) | `APPROVAL_PAT` |
| [`claude-review.yaml`](.github/workflows/claude-review.yaml) | Has Claude draft review comments that only the reviewer sees until they submit them ([details](docs/pr-review.md#claude-draft-review)) | `CLAUDE_CODE_OAUTH_TOKEN`, `CLAUDE_REVIEWER_PAT` |

These run from this repo:

| Workflow | What it does |
|---|---|
| [`onshape_supabase_poot_horse.yml`](.github/workflows/onshape_supabase_poot_horse.yml), [`onshape_supabase_delta.yml`](.github/workflows/onshape_supabase_delta.yml) | Sync released Onshape BOMs to our manufacturing database ([how it works, and dry runs](docs/onshape-sync.md)) |
| [`onshape_supabase_tests.yml`](.github/workflows/onshape_supabase_tests.yml) | Tests the sync without calling Onshape or Supabase |

## Making changes

- **Changes here reach other repos.** Templates apply across the org once merged to `main`, and so do workflow changes for any repo that calls them from `main`.
- **Renaming a workflow job can block merges.** Branch rules require some checks by name; see [the known gotcha](branch-rulesets/README.md#known-gotcha-the-review--lcm-review-check-status-check-name).
- **Branch rules don't sync.** Editing `branch-rulesets/` changes nothing on GitHub. Update the rule there, then export it here.
- **This repo is public.** Keep keys and tokens in GitHub Actions secrets.

For how we work with Git, reviews and AI tools, see our [software engineering practices](https://frc190code.com/category/software-engineering-practices).
