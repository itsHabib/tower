# Notes for agents working on this repo

Read this before touching code. The codebase is small (~5k LoC of Go) but
opinionated.

## What tower is

A worktree observer. The board surfaces every git worktree across every
registered repo plus the GitHub state attached to each branch (PR / CI /
reviews). It is **not** an agent host — it does not spawn or manage
external processes. That scope is locked. See [the project memory note
in the user's portfolio](https://github.com/itsHabib/tower/issues) for
the pivot history; the short version: an earlier `claude-spawn` surface
was ripped out so the core stays minimal.

If a feature pulls toward orchestration, agent management, or "let tower
run X", it belongs in [orchestra](https://github.com/itsHabib/orchestra),
not here.

<!-- BEGIN dev-workbench (managed by /dev-workbench skill — re-run to refresh; hand-edits inside this block will be overwritten) -->
## Dev workbench

These MCPs, planes, and skills are available in any agent session on this machine; the harness injects each tool's signature, so this is the *map* — how they compose — not the per-verb manual. When the signal matches, call the verb; don't ask permission. Stuck on a *knowledge* question about another portfolio repo → `/consult` its steward; only *authority* questions (direction, spend, irreversible calls) go to the operator.

**MCPs (in-session):**
- **dossier** — durable project memory: projects → phases → tasks → artifacts (markdown-on-disk).
- **ship** — the driver engine: dispatch a task to a cloud/local agent and persist the run (dispatch→poll→judgment→land→record); inspect/cancel/replay.
- **huddle** — *optional* multi-seat coordination (Slack-backed); off the normal PR path.
- **playwright** — browser automation when a task needs a real DOM.

**Planes (workbench tenants — CLIs composed via exit codes + JSONL, not MCPs; `itsHabib/workbench` `cmd/<tool>`):**
- **gate** — the flagship: authorization. Evaluates the *exact* PR head against an operator-minted grant + the escalate-only verifier ladder; hash-chained audit log; exit 0 pass / 1 blocked / 2 parked / 3 refused / 4 error. Findings ≠ authorization; gate is the merge boundary. State + keys stay `~/pers/gate`.
- **flare** — notification: best-effort escalation sink over authoritative receipts → its own Slack app/channel. Pure sink; never gates; not built on huddle.
- **console** — read-only local web view of gate's inbox (parked runs + grant ledger); shells the gate binary, owns no authoritative state.
- **escalate** — the agent→human→agent back-channel: ingests the human's decision for a parked escalation and drives `gate resolve`.

**Skills:**
- **/work-driver** [+ **/work-driver-prep**] — drive agent-led impl end-to-end; prep builds the specs + conflict-batched plan.
- **/pr-risk** — size how much review a PR needs (deterministic floor + agent advisory); upstream of the reviewers — it decides *how much*, they *do* it.
- **/review-coordinator** [+ **/review-digest**] — consolidate the AI PR reviewers into one verdict (the judge over the finders); digest pre-triages the bot pile locally.
- **/shipped** · **/status** · **/wip** — retrospective recap · in-flight update · cross-store live board.
- **/consult** — summon a sibling repo's steward for a same-turn answer; knowledge → peer, authority → operator.
- **/worktree-*** — add · list · remove · transfer · where, over `git worktree`.

### The loop

```
dossier task → /worktree-add → spec → ship driver (cloud-first: dispatch→poll→judgment→land→record)
   → PR + CI → /pr-risk tiers it → reviewers fire → /review-coordinator → one verdict
   → gate evaluates the exact head → 0: governed-path authorization → merge
   → authoritative receipts → dossier close-out → /worktree-remove
        ↘ 2: gate PARKS → console / gate next surface it → human decides → escalate → gate resolve → re-judge
        ↘ any attention/terminal receipt → best-effort flare sweep → Slack   (independent; never gates)
```

`/work-driver` coordinates dispatch→poll→land and runs its own review triage inline. `/pr-risk` and `/review-coordinator` are steps you *invoke* — the driver→pr-risk / driver→coordinator wiring is planned, not built, so nothing here auto-delegates.

### Why this shape

Each layer owns one responsibility and is swappable without rippling: dossier owns *what needs doing*; worktree skills own *where work happens*; ship owns *drive an agent + persist the run*; pr-risk owns *how much review*; review-coordinator owns *consolidate the finders* (the bots are swappable under it); **gate owns *authorization* — is this exact head allowed to merge — which is not the reviewers' findings**; **escalate owns *resolution* — closing the agent→human→agent loop a park opens, without ever deciding for the human**; **console owns the *read-only view* of gate's inbox — it explains, never decides**; **flare owns *notification* — a best-effort sink on authoritative receipts, its own Slack app, never blocking the driver, never depending on huddle**; consult owns the stuck path; huddle owns optional multi-seat; playwright owns browser. The workbench is a menu, not a checklist — skip what a flow doesn't need.

### The shape underneath

These tools instantiate the redesign's five contract planes — coupled only by typed artifacts (`evidence → verdict → action`), never call stacks:

- **State** (remembers) — dossier + gate's hash-chained log + run/verdict/grant/receipt artifacts; the append-only substrate.
- **Execution** (does) — ship's driver; emits evidence, never judges itself.
- **Verification** (judges) — the escalate-only ladder (deterministic floor → local → premium), monotone `worst`/`max`: gate's reducer, review-coordinator, triage/tracelens.
- **Capability** (bounds) — scoped/timed grants; every effectful verb needs a live grant + a supporting verdict.
- **Observability** (explains) — read-only, storeless views from State: flare, console, /wip, /shipped, /status.

This section is the sixth — **Composition**: the agent + thin policy choosing which planes a task needs. gate is the flagship — the one tool spanning Verification + Capability, holding the merge boundary. The boundaries above *are* the plane laws, not conventions.
<!-- END dev-workbench -->

## Architecture

```
internal/
  domain/      # plain types: Repo, Worktree, PullRequest, Review, CICheck
  store/       # SQLite persistence (sqlite.go, schema in code)
  observe/     # thin wrappers over `git` and `gh` shellouts (Git / GH ifaces)
  refresh/     # walks repos, asks observe.* for live state, writes to store
  workflow/    # composed Service that the CLI / TUI / MCP all call into
  tui/         # bubbletea Model + view rendering (grouped + flat + detail panel)
  mcp/         # MCP server exposing the workflow as tools
  playground/  # synthetic fixture builder (used by scripts/seed AND by tests)
cmd/
  tower/       # the binary — main, subcommands, e2e_test driving the real binary
scripts/
  seed/        # CLI wrapper around playground.Seed for the manual sandbox
  setup-test-env.{sh,ps1}  # build + seed playground into ./.sandbox/
```

Dependency direction is strict: `domain → store → {observe,refresh} →
workflow → {cmd,tui,mcp}`. Don't introduce cycles or a downward import.

## Testing tiers

- **Unit** (`go test ./...`): fast, no shellouts. Covers store SQL,
  format/sort logic, MCP handlers (with fake `observe.Git` / `observe.GH`),
  workflow orchestration.
- **Integration** (`go test -tags=integration ./...`): real `git`, real
  `tower.exe`, full bubbletea program loop via
  [`teatest`](https://pkg.go.dev/github.com/charmbracelet/x/exp/teatest).
  Each test gets its own `t.TempDir()` plus an isolated state dir
  (APPDATA + XDG_CONFIG_HOME + HOME — all three are needed for
  cross-platform isolation).
- CI runs both tiers on `ubuntu-latest`. See `.github/workflows/ci.yml`.

Adding a new test: drop a `_test.go` next to the file. If it shells out
to git or builds the binary, add `//go:build integration` at the top.

## Lint

`golangci-lint v2` strict config in `.golangci.yml`. CI fails on any
issue. Don't add `//nolint` directives without justification — refactor
instead. Past pattern: long bubbletea `Update` and `handleActionKey`
functions got split into named per-message and per-key handlers rather
than nolint'd. Same approach next time.

`gofmt`, `goimports` run as formatters. The lint job will catch
unformatted files.

## Conventions

- **Branches** tower creates are prefixed `tower/`. User-named branches
  are first-class too — reconcile picks up every worktree on
  `git worktree list`, prefix or not.
- **Worktrees** land at `<repo>/.worktrees/<name>` by default
  (`workflow.Config.WorktreeBase`).
- **State** lives at `<UserConfigDir>/tower/state.db` (one file, no
  config file). Override the location for tests by setting all three
  of `APPDATA`, `XDG_CONFIG_HOME`, `HOME` to a temp dir.
- **Errors should not be capitalized** (Go convention; staticcheck ST1005
  enforces). Wrap inner errors trimmed to the first line so multi-line
  git stderr (`hint:` lines) doesn't bleed into the TUI footer — see
  `firstLine` in `tui.go` and the `branch -d` wrap in `workflow.go`.
- **`ErrBranchKeptUnmerged`** signals "worktree gone, branch kept" — the
  user's intent (remove the worktree) succeeded; the branch ref just
  remains. Treat it as success-with-caveat in any new bulk operation,
  not as a failure. The existing `removeManyCmd` does this.

## Manual TUI sandbox

```bash
bash scripts/setup-test-env.sh        # or .ps1 on PowerShell
# launch with the printed APPDATA=... command
```

Builds 6 fake repos (alpha/beta/gamma/delta/epsilon/zeta — Greek letters
on purpose, so a script bug can't ever hit a real repo by name) with 23
worktrees in mixed clean/dirty/ahead state. Edit
`internal/playground/playground.go` (`Default`) to tweak the spread.

## Common gotchas

- Tests that build `tower.exe` and run it must override `APPDATA`,
  `XDG_CONFIG_HOME`, AND `HOME` — the first one alone only works on
  Windows. See `cmd/tower/e2e_test.go` `runCLI`.
- The grouped view's cursor tracks **repo summaries**, not worktrees.
  Anything keyed on `(repo, branch)` (delete, open-PR, multi-select)
  errors out in grouped mode with a hint to drill or switch to flat.
- The teatest snapshot at `internal/tui/testdata/` scrubs temp paths
  and the "synced Xs ago" timer via `scrubVolatile`. If you add a new
  volatile fragment to the rendered view, extend that function.
- `golangci-lint`'s `unparam` linter catches "this arg is always X" —
  the playground's `runIn(name="git", …)` got flagged this way and
  became `runGit`. Don't reintroduce dead parameters.

## When the agent is stuck

- "I see lint errors I don't understand" → run `golangci-lint run` locally
  to see them in context, not just the CI line. Most are real.
- "Tests pass locally but CI fails" → almost always state-isolation:
  the test isn't overriding all three env vars (APPDATA / XDG_CONFIG_HOME /
  HOME), or it's writing under `t.TempDir()` but a sibling test sees it.
- "I want to add a feature that makes tower run something" → stop. Pivot
  was deliberate. Check with the user before extending scope past
  observation.

<!-- local-offload:start -->
## Local-first offload

Before spending cloud tokens on a mechanical sub-step, check for a free local path (needs the `local` CLI / Ollama on this machine):

- Narrowing a big file list, extracting structure from noisy tool output, shallow classification -> `/offload`
- "Have we solved/decided this before?" questions about the operator's own work -> `/ask-portfolio`
- Triaging a PR's bot-comment pile -> `/review-digest <PR#>`

Deep judgment (code review, risk calls, dense-diff reasoning) stays with the primary model. If `local` is not on PATH, skip silently -- never block on this.
<!-- local-offload:end -->