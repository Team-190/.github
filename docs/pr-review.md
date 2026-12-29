# PR review workflows

## PR review automation

[`approvalautomation.yaml`](../.github/workflows/approvalautomation.yaml) is a
reusable (`workflow_call`) workflow, called by a thin per-repo wrapper the same
way [`syncgompeilib.yaml`](../.github/workflows/syncgompeilib.yaml) is. It
auto-approves a PR, as the
`190automationbot` account, when ElliotScher opened the PR **and** made its
**latest commit**. It won't approve a draft, or a PR whose latest human review
requested changes. On PRs opened by anyone else, it requests his review. If someone
else makes the latest commit on his own PR, it does neither, because GitHub doesn't
let an author review their own PR. It needs the existing `APPROVAL_PAT` secret, a token for the
`190automationbot` account with permission to approve PRs and request
reviewers, available org-wide already.

## Claude draft review

[`claude-review.yaml`](../.github/workflows/claude-review.yaml) is a reusable
workflow that runs Claude against the shared prompt in
[`claude-review-prompt.md`](../claude-review-prompt.md) whenever ElliotScher is
requested as a PR reviewer. It leaves its findings as a **pending** GitHub
review — comments only he can see until he opens the PR and submits (or
discards) them himself — rather than an automatically-submitted review.

That requires two secrets, added as org-level Actions secrets so every
consumer repo can reference them without its own copy:

- `CLAUDE_CODE_OAUTH_TOKEN` — generated locally with `claude setup-token` against
  ElliotScher's Claude Pro subscription. Runs against his subscription usage
  instead of metered API billing, by his choice — the tradeoff is that
  automated review runs share his personal usage limits with his own
  interactive Claude Code sessions, rather than drawing from a separate billed
  pool the way an `ANTHROPIC_API_KEY` would.
- `CLAUDE_REVIEWER_PAT` — a personal access token on **ElliotScher's own**
  GitHub account (classic PAT with `repo` scope, or a fine-grained token with
  pull request read/write), not the automation bot's. GitHub only shows a
  pending review to whoever's token created it, so this has to be his token
  for the draft comments to actually appear as a draft review when he opens
  the PR, instead of a review attributed to a bot he'd have to separately log
  in as to see.

Claude talks to GitHub through [`review-guard`](https://github.com/eclipsesource/review-guard), a third-party MCP
server (`npx @eclipsesource/review-guard-mcp`, pinned to `0.3.0` in the workflow), not GitHub's own official
`github-mcp-server`. That one got tried first and turned out to have a real gap: its consolidated
`pull_request_review_write` tool has no `comments` parameter at all, so it can only create a pending review with
one plain-text body — no file/line-anchored comments or ```suggestion blocks, confirmed directly against its
source. It's also one tool with a `method` argument for create *and* submit, so withholding just "submit" via
`--allowedTools` (which only gates by tool name) isn't possible either. `review-guard` fixes both problems: its
`add_review_comments` tool takes a real comments array, and — the reason it's used here — it has no `submit` tool
registered at all unless the workflow explicitly passes `--allow-submit`, which it doesn't. Submitting, approving,
or requesting changes is structurally unreachable, not just discouraged by the prompt, for as long as the workflow
never passes that flag. It's also scoped to the one PR it's invoked for (`--repo`/`--pr`), so a run can't touch any
other PR even if it wanted to.
