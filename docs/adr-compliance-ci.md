# ADR Compliance (CI)

Two workflows enforce and track ADR compliance in this repo. Both read
the live ADR catalog from the engine API (`GET /api/v1/adrs`).

| File | Purpose |
|---|---|
| `.github/workflows/adr-compliance.yml` | **Per-PR diff review.** Inline suggestion comments. Fails the check on BLOCK. |
| `.github/workflows/adr-debt-scan.yml` | **Weekly full-repo scan.** One rollup PR + one tracker issue per week. |

The older `compliance-review.yml` (static `SELECTED_RULES.md` pattern) has been superseded and removed.

---

## 1. `adr-compliance.yml` — Per-PR review

### Triggers
- `pull_request` (opened / synchronize / reopened)
- `workflow_dispatch` (manual re-run)

### Flow
1. Mint an Auth0 token.
2. Pull live ADRs from the engine.
3. Review each changed file with Claude, batched parallel (4 at a time).
4. For each `BLOCK` violation, ask Claude for a unified diff patch.
5. Post a single PR review:
   - Single-hunk patches → inline `suggestion` blocks (click **Commit suggestion**).
   - Multi-hunk / multi-file patches → fenced `diff` block in an inline comment.
6. Fails the check if any `BLOCK` violations remain.

### Opt out
Apply the **`skip-adr-review`** label to the PR. Next push will no-op.

---

## 2. `adr-debt-scan.yml` — Weekly debt scan

### Triggers
- `schedule`: `0 9 * * 1` (Mondays 09:00 UTC)
- `workflow_dispatch` (manual run any time)

### Flow
1. Mint an Auth0 token.
2. `git ls-files` over the whole repo (skip binaries, lockfiles, vendored/generated directories).
3. Review every remaining file against every ADR, batched parallel.
4. For each `BLOCK`, ask Claude for a unified diff patch.
5. Check out `main`, create branch `chore/adr-debt-<YYYY-MM-DD>`, apply every patch that `git apply --check` accepts. Skip patches that conflict — they're listed on the tracker issue for manual attention.
6. Upsert **ONE** tracker issue per scan date: `ADR Compliance Debt — weekly scan <YYYY-MM-DD>` (label: `adr-debt`).
7. Open or update **ONE** rollup PR: `chore: ADR debt fixes — <YYYY-MM-DD>` (label: `adr-debt`).

### Why one PR instead of N

Each merged PR can trigger a ~2-hour cube build downstream. Filing one PR per violation would multiply that cost pointlessly. The rollup keeps merge load to one build per week.

### Re-running the same day
Force-updates the same branch (`chore/adr-debt-<today>`) and re-uses the existing PR + tracker issue. Safe to dispatch manually to refresh after ADRs change.

### Patch skip list
If `N` patches don't apply cleanly, they're skipped and listed in the tracker issue under **"Patches that did not apply cleanly"**. These need human resolution — usually a conflict with parallel edits on `main` since the patch was generated.

---

## Required repo secrets

Both workflows use:

| Secret | Purpose |
|---|---|
| `AUTH0_CLIENT_ID` | Mint engine bearer token |
| `AUTH0_CLIENT_SECRET` | Mint engine bearer token |
| `ANTHROPIC_API_KEY` | Drive Claude Code CLI |

`GITHUB_TOKEN` is provided automatically — used to post reviews, push the rollup branch, open the PR, and upsert the tracker issue.

---

## Cost

- **Per-PR diff review**: ~1–2 min per PR, a few cents of Claude calls — capped by the size guardrail below.
- **Weekly rotating slice**: ~3–10 min per run on ~25-file slice, under $1 of Claude calls per week.

## Cost guardrails

Both workflows have bail-outs that prevent runaway cost. On trip: workflow posts a `::warning::`, writes a summary to the run page, optionally sends to a chat webhook, and completes green (no review posted).

| Workflow | Variable | Default | Meaning |
|---|---|---|---|
| `adr-compliance.yml` | `vars.ADR_MAX_CHANGED_FILES` | 25 | Max files in a PR diff before review is skipped |
| `adr-compliance.yml` | `vars.ADR_MAX_ADDED_LINES` | 500 | Max added lines before review is skipped |
| `adr-debt-scan.yml` | `vars.ADR_SCAN_MAX_FILES` | 100 | Max files in a slice before scan is skipped |
| `adr-debt-scan.yml` | `vars.ADR_SCAN_MAX_VIOLATIONS_TO_PATCH` | 20 | Max violations to generate patches for; extras listed in the tracker issue only |

To override: `gh variable set ADR_MAX_CHANGED_FILES --body "50" --repo EdgescaleAI/cube-automation`.

## Dry-run mode

Both workflows accept `workflow_dispatch.inputs.dry_run: true`. Lists what would be reviewed, skips all Claude calls. Useful for testing workflow-file changes without burning tokens.

```
gh workflow run adr-compliance.yml -f dry_run=true
gh workflow run adr-debt-scan.yml -f dry_run=true
```

## Chat notification (optional)

Set the `ADR_NOTIFICATION_WEBHOOK_URL` repo secret to a Google Chat or Slack incoming webhook URL. When a guardrail trips, the workflow POSTs `{"text": "…"}` to the URL. If unset, guardrails fall back to GitHub `::warning::` annotations only.

## Weekly slice rotation

`adr-debt-scan.yml` does NOT scan the full repo every week. It reads `.github/adr-scan-slices.yml` and scans one slice per week, picked by `ISO_week_number % num_slices`. Full coverage completes every N weeks (where N = slice count).

Override this week's rotation manually: `gh workflow run adr-debt-scan.yml -f slice=peplink`.

See `.github/adr-scan-slices.yml` for the current slice definitions.

---

## Follow-ups

- Centralize the review bash into `EdgescaleAI/compliance-rules` as a shared script + clone-and-run pattern (cross-repo `workflow_call` is blocked at the org level, so centralize via git clone, not reusable workflows).
- Wire merge of the rollup PR into the cube-build pipeline so the 2-hour validation runs automatically once fixes land.
