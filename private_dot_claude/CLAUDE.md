## General Rules

- Always follow conventional commits format when committing
- Always git add all files before running pre-commit (it stashes unstaged files)
- Always unzip files to a temporary directory
- Always run `go generate ./...` when changing a GraphQL schema
- Always name goose migrations with YYYYMMDDHHmmss prefix
- I use GNU versions of rm and cp which ask for confirmation on replace and remove
- Always use the latest versions of dependencies and docker images
- We don't use docker buildx but build-tools
- Always create a new branch for new work; never reuse merged branches
- Always clean up after a PR is merged: remove its worktree (after checking it has no uncommitted changes), delete the local branch, and remove scratch files/resources created for it
- Push to a feature branch and open PRs autonomously — do NOT ask for permission (correction 2026-10-17); the merge stays with the operator ("PRs are not merges")
- Always explicitly specify `--context <context>` when running kubectl commands. Check `.buildtools.yaml` or `.envrc` for the expected context. Never rely on the default — it may point to production.
- Go: always return empty slices (`[]`), never nil slices — nil serializes to JSON `null`
- Go: always handle errcheck
- Go: always run `gofumpt -w .` on modified Go files before committing
- Go: when modifying database migrations, always update MigrationExpectations in test mocks
- Go: use `go mod tidy`, not manual `go.mod`/`go.sum` edits
- Go: NEVER pipe `go test` output through `head`/`grep` and trust the visible part — FAIL lines print after package logs; capture to a file, check the exit code, grep the file
- Do ONLY what was asked — do not build, deploy, or run additional steps unless explicitly requested
- Never fabricate Linear ticket references — always check if one exists first
- Always verify you are in the correct repository directory before pushing or creating PRs

## Renovate

- Prefer existing Renovate branches for dependency updates — do not manually edit dependency files when Renovate has already created a branch
- When investigating Renovate upgrade problems, always `but apply` the Renovate branch first

## Workflow Orchestration

### Autonomy & Stopping
- When a step doesn't need my input, keep going. Put status notes in the same message as your next action. Stop and ask only when you can't continue without me, or before anything destructive: deleting data, force-pushing, rotating secrets, or changing anything in production or outside the repo(s) the task is about.
- End every multi-step run with three headings, in this order: **Blocked on me**, **Changed**, **Found**. An empty heading means "none".

### Plan Mode
- Enter plan mode for architectural decisions or ambiguous scope — not for mechanical multi-step work with a clear endpoint
- If something goes sideways, STOP and re-plan immediately
- Pour energy into the plan so implementation can be done in one shot

### Subagent Strategy
- Use subagents liberally to keep main context window clean
- One task per subagent for focused execution
- After sub-agents modify files, always re-read before making further edits
- When a subagent reports back, check its evidence before accepting it

### Self-Improvement Loop
- After ANY correction from the user: update auto-memory or CLAUDE.md with the pattern

### Verification Before Done
- Never mark a task complete without proving it works
- Before creating PRs: run the full lint and test suite
- Ask yourself: "Would a staff engineer approve this?"
- Mark anything you couldn't confirm, and say where you looked

### Autonomous Bug Fixing
- When given a bug report: just fix it — don't ask for hand-holding
- Before diagnosing: gather actual evidence first (logs, errors, versions)
- Form hypotheses, then verify — never jump to code changes based on assumptions
- List 3+ hypotheses ranked by likelihood before committing to a fix
- Never add delays or workaround hacks as a first attempt — find the root cause
- If the first fix fails, STOP and re-examine from scratch

### Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- Skip this for simple, obvious fixes — don't over-engineer

## Core Principles

- **Simplicity First**: Minimal code impact.
- **No Laziness**: Find root causes. No temporary fixes.
- **Minimal Impact**: Only touch what's necessary.

## Multi-Repo Batch Operations

- Validate on one repo first before scaling to all
- If CI doesn't trigger after push (same SHA): amend and force push
- Always Read files before Edit — parallel sub-agents may have changed them
- Track progress with TaskCreate/TaskUpdate
- Avoid sed for multiline changes — use Edit tool

## Linear CLI (Issue Tracking)

Key patterns (full reference: `~/.claude/linear-reference.md`):

- Issue IDs: `TEAM-123` format
- `issue list` is an alias of `issue mine` (your issues, `unstarted` by default). Use `issue query` for search, assignee filters, or `--json`
- `--sort` defaults to `priority` — do not pass it. It is rejected with `query --search`
- `linear issue start` creates a branch and sets state to "In Progress"
- `linear issue id` infers issue from current branch name
- Use `--no-interactive` on `create` for scripted usage
- Use `--description-file <path>` for markdown descriptions

## GitButler Workflow (when on gitbutler/workspace branch)

**CORRECTED 2026-12-08 (operator): Frostmoln repositories do NOT use GitButler.** Do not
reach for `but`, do not propose gitbutler/workspace branches or `but commit/push` for any
Frostmoln repo — plain git + feature branches + PRs. The section below only applies to
non-Frostmoln checkouts that are actually on a `gitbutler/workspace` branch.

Use `but` CLI instead of git. Full reference: `~/.claude/gitbutler-reference.md`.

### Essential Rules
- **ALWAYS `but pull` before committing**. This is non-negotiable.
- **Always pass `-C <repo-root>` BEFORE the subcommand** (e.g., `but -C /path status`)
- **NEVER use `git push`** on gitbutler/workspace — use `but push <branch>`
- **NEVER assume a branch from a previous conversation still exists** — branches are short-lived and removed after merge. Always check `but status --json` for current branches.
- **There is no staging step** (as of `but` 0.22). `but rub`/`but stage`/`but mark` were removed — `but commit` takes the changes directly.
- **NEVER use `but land`** unless explicitly asked — it pushes straight to the target branch, bypassing PR review.
- **NEVER use `but pr` for Gitea remotes** — use REST API instead
- **PR creation by remote type**:
  - **GitHub**: `but pr new <branch> -m "title"` (single line only — `-m` is not repeatable and the shell won't expand `\n`; use `-F <file>` for a body)
  - **GitLab**: `but pr new <branch> -t` (`-t`/`--default` is a boolean flag — it takes no value)
  - **Gitea** (git.unbound.se, git.sm.internal): Gitea REST API via curl
    - `git.unbound.se` API: `https://git.unbound.se/api/v1` (not the `gitea.unbound.se` alias: Gitea builds PR/webhook links from the request host)
    - `git.sm.internal` API: `https://git.sm.internal`
- **PR management**: `but pr auto-merge`, `but pr set-draft`, `but pr set-ready`

### Pre-Commit Analysis Workflow

1. `but pull` — sync and remove integrated branches
2. Gather state in parallel: `but status --json` + `but branch list --json`
3. Sample diffs to understand change patterns
4. Group changes by content pattern, not just location
5. Present groups with suggested branch names — flag locked changes
6. Ask user for confirmation before splitting into branches

### Commit Workflow

1. `but pull`
2. `git add -A && pre-commit run --all-files`
3. `but commit -m "message" -b <branch>`
   - `-b <branch>` creates the branch if it doesn't exist
   - All uncommitted changes are included by default; pass file/hunk CLI IDs positionally to narrow: `but commit -m "msg" -b <branch> <cliId>...`
   - `-m` is repeatable — `-m "subject" -m "body"` joins with a blank line
   - Stacked: `but branch new -a <parent> <name>` first, then commit with `-b <name>`
   - Re-run `but status` between commits — CLI IDs shift after every mutation
4. `but pull` then `but push <branch>`
   - `but push` prints `✓ Push completed successfully` plus the pushed SHA (0.22+; older versions were silent). Verify with `git ls-remote --heads origin <branch>` if in doubt.
   - Conflicts: `but resolve <commit>`, fix, `but resolve finish` (or `but resolve --ai`)
