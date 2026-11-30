<!-- TRIAGE (first pass · 2026-11-30) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Strict
> The approver pushes the plan branch with `ship`. A green CI run on a close-out-only head is attested automatically, so no reviewer final approval is needed. The approver merges into non-default bases; the human only merges into `main`. Both permissions are project config keys that `setup` asks about. Draft for approval; nothing is executed.

# Feature — Approver-driven shipping

## Tracker
- [ ] s-1 — attest a close-out-only final head without a reviewer comment — open
- [ ] s-2 — shipping permission keys, rendered into the planner's command policy — open
- [ ] s-3 — the approver pushes the plan branch — open
- [ ] s-4 — the approver merges into non-default bases — open

---

# Part A — Analysis

## Goal

The owner wants to only merge into `main`. Pushing the plan branch so CI runs, the
close-out, and the final checks should happen without them. If CI is green, the close-out
should finish by itself. The approver (the planner/closer identity, METHODOLOGY.md §1 and
"Optional App identities") may also merge PRs whose base is not the default branch, such
as stacked phase branches. Which of these the approver may do should be chosen in
`agentic-flow setup`, and changeable by running it again.

## Current state

- **Push is the human's.** `config/command-policy.tsv` denies `git push` and
  `scripts/agentic-flow ship` to every agent adapter (rows 1, 47, 59). `ship_push`
  (`scripts/lib/ship.sh:108-117`) pushes to the SSH `origin` and prompts "touch your key
  now". On this workstation the key needs a hardware touch: `start` without `--no-fetch`
  fails with `agent refused operation`. So the human's credential cannot be delegated as is.
- **Final approval waits on the reviewer.** After CI succeeds, `ship` loops on
  `NEEDS-REVIEW` (`ship.sh:337-349`) until the reviewer runs `final-approve`
  (`ship.sh:201-216`). That posts an approval marker for the PR, head, run, and attempt.
- **A mechanical attestation already exists, but this path skips it.**
  `close_out_attest` (`scripts/lib/close-out-attestation.sh:60-126`) proves the head is
  the approved step heads plus one close-out commit. That commit may touch only the doc
  move and the generated index region. The approved brief must be byte-equivalent, and the
  latest CI run must be green. Close-out prep writes `Review verdict:
  source=close-out-attestation` (`close-out.sh:126`). Lifecycle only tries the attestation
  when `Implementation PR` is a `url=` (`scripts/lifecycle-status.sh:471-486`). Prep writes
  `source=final-approval` by default (`close-out.sh:70`), so every current plan needs the
  reviewer's comment.
- **Merging is the human's**, even for non-default bases: `gh pr merge` is denied, and
  `ship` prints `Human merge: gh pr merge …` (`ship.sh:357`).
- **The command policy is one global list.** `scripts/render-command-policy.sh` renders it
  into `.claude/settings.json`, `config/stations/claude.settings.json`, the Codex rules
  and the OpenCode agent. It cannot give one adapter more than the others.
- **App tokens are read-only on contents.** `identity_token` requests and validates exactly
  `issues:write, pull_requests:write, contents:read, metadata:read`
  (`scripts/lib/identity.sh:93,109`).
- **`setup` asks only about `plan`-tier keys** (`scripts/lib/setup.sh:84-101`).

## Proposed approach

### Option A — attest automatically, relax only the planner's adapter, push and merge with the approver App (recommended)

1. **Final approval by attestation.** On the `source=final-approval` path, lifecycle first
   resolves the PR from the brief's branch and base. It then runs the existing
   `close_out_attest` against that PR's head. If the attestation holds, the plan is
   `READY` and needs no comment. If it does not hold (for example, a fix committed after
   the last approved step), lifecycle prints `NEEDS-REVIEW`, and the reviewer's
   `final-approve` remains the fallback. This reuses a checked mechanism; it adds none.
2. **Two project keys.** `ship.push` takes `human` (the default) or `approver`.
   `ship.merge` takes `human` (the default) or `approver`. They are `project` tier, so the
   choice is committed and reviewed. An operator file cannot widen it.
3. **Policy relaxation only for the planner's adapter.** The policy table gains a fourth
   column naming the key value that lifts a row. The renderer omits lifted rows from
   `.claude/settings.json` only. Station profiles, Codex and OpenCode keep the full list.
   Rows lifted: the `ship` rows only. `git push`, `gh pr merge` and `token` stay denied
   everywhere, so the approver can push and merge only through `ship`'s checks.
4. **Approver credential.** With `ship.push=approver` and an approver App identity, `ship`
   mints a token that also has `contents:write`. It is used only for that push, and for
   the merge in step 5. It pushes over HTTPS with the token supplied by `GIT_ASKPASS` from
   memory. `ship` refuses to push the default branch. In `distinct-account` mode it also
   refuses unless the default branch has a ruleset that restricts updates. The human merges
   into `main` through the ruleset's pull-request bypass. So the App cannot land on `main`
   even if local policy fails. Without an approver identity (single-account), `ship` pushes
   to `origin` as it does today. That is the existing single-account accepted risk.
5. **Merge into non-default bases.** At the end of `ship`, when `ship.merge=approver` and
   the base is not the repository's default branch, `ship` merges the PR. It merges as the
   approver, with `--match-head-commit` bound to the attested head. For `main` it prints
   the human merge line, as today.

### Option B — let the controller run `ship` after "ready to ship"

This chains everything into `agentic-flow run`. It does not answer "the approver pushes",
and it puts a push and a long CI wait inside the controller's lock and turn budget. It is a
reasonable follow-up once Option A exists; it is not needed for the goal.

### Option C — relax the global deny list

This is simpler to render. But the executor and reviewer stations could then push, which
breaks the role split (METHODOLOGY.md §1). Rejected.

### Existing libraries and tools

None needed. GitHub rulesets provide the server-side guard, and `gh pr merge
--match-head-commit` provides the head binding.

### Versions

No change.

**Recommendation:** Option A. It removes a human step and a reviewer step for the common
case, adds two keys with a direct user, and keeps `main` server-protected.

### Decisions this brief makes (veto at approval)

- Attestation replaces the reviewer's final approval whenever it holds. The reviewer
  still approves every step, and any commit after the last approved step falls back to
  `final-approve`.
- The relaxation targets the Claude project adapter, because Claude is the planner/closer
  (§1). Vendor-neutral routing belongs to ROADMAP 3.4.
- The approver App gains **Contents: write** on its installation, but uses it only in
  `ship`. Every other mint keeps today's exact permission set.
- With approver push in `distinct-account` mode, a default-branch ruleset with **Restrict
  updates** is required. It bypasses only for repository admins, in pull-request mode.
  ROADMAP 2.6's required CI check can live in the same ruleset.

## Interface (before the implementation)

```
config/config-keys.tsv
  ship.push   project  human|approver  human  who pushes the plan branch with ship
  ship.merge  project  human|approver  human  who merges PRs into non-default bases

config/command-policy.tsv      prefix  decision  reason  lift
  lift = "-" | <key>=<value>   # omitted from .claude/settings.json when the key has that value
  scripts/agentic-flow ship             deny  the human ships  ship.push=approver
  rtk proxy scripts/agentic-flow ship   deny  the human ships  ship.push=approver
  (all other rows: lift "-")

identity_token <root> <role> [--check] [--contents-write]
  --contents-write: approver only; request and validate contents:write instead of read

lifecycle-status.sh, source=final-approval + source=close-out-attestation:
  PR := the single same-repo PR with head=<brief branch>, base=<brief base>, state open
        or merged; none or several -> NEEDS-REVIEW
  close_out_attest(PR head) ok -> READY "attested head …; Actions run … attempt … succeeded"
  otherwise                    -> NEEDS-REVIEW <attestation reason>, reviewer marker path as today

ship <doc> [--wait-review] [--force-gate]   (flags unchanged)
  ship.push=approver: push via approver token (or origin when no approver identity)
  end: base != default branch and ship.merge=approver -> merge as approver
       else -> "Human merge: gh pr merge <n> --repo <repo>"

setup: after plan defaults, a "Shipping permissions" prompt for ship.push and ship.merge
config set|unset ship.*: re-render the command policy after a successful write
```

## Threat model (one paragraph)

The new trust is a credential that can write the repository's contents. The untrusted
actors are an agent that misuses `ship`, and a step commit that edits
`.agentic-flow/config` or `config/command-policy.tsv` to widen permissions. The worst case
is code landing on `main` without the human. Three things block it. The server-side ruleset
blocks the App from updating `main` at all. `ship` refuses to push the default branch and
merges only non-default bases, bound to the attested head. Step commits that edit config or
policy are reviewed like any other change, and `render-command-policy.sh --check` keeps the
rendered adapters equal to the committed table. A token is never written to argv, Git
config, a file, or logs. Single-account mode has no server-side split. That is already the
recorded accepted risk, and this plan does not widen it beyond the push it allows.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| PR lookup by branch (lifecycle) | `UNVERIFIED`, no attestation | `NEEDS-REVIEW` | n/a, read-only |
| Default-branch rules read | refuse push | refuse push | n/a |
| Token mint `--contents-write` | refuse push (exit 5), no ambient fallback | refuse push | n/a |
| HTTPS push | `ship` fails; a rerun skips the push when the remote already has the head | n/a | as today |
| Approver merge | `ship` fails after close-out finish; rerun or human merges | fail | `--match-head-commit` makes a moved head fail rather than merge |

Bounds: PR listing is capped at 100 rows and must be one page. Every `gh`/`curl` call uses
the existing `review_bounded`/`bounded_gh` limits. The token lives for one `ship` process.

## Out of scope / What NOT to build in this pass

- The controller invoking `ship` (Option B).
- Any change to who approves steps, or to the reviewer's `final-approve` command.
- Rendering per-role policy for Codex or OpenCode interactive adapters.
- Creating the ruleset automatically. ADOPTION documents it; `ship` checks it.
- An `agentic-flow merge` subcommand; the merge is `ship`'s last phase.

## Open questions

- Should `ship.merge=approver` also run `agentic-flow clean <plan-id>` after the merge?
  The default here is no: cleanup removes a worktree the approver may be standing in.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures stub `handoff_gh`, `gh`, `curl` and `git push` as the existing ship and lifecycle
tests do. Token-shaped fixtures are built with `printf`.

1. **Extra commit falls back.** The PR head is the approved steps, the close-out commit,
   and one further code commit, with green CI. Lifecycle prints `NEEDS-REVIEW` with the
   attestation reason. `ship` stops with the `final-approve` instruction and exit 11.
   After a reviewer marker for that head, `ship --wait-review` reaches `READY` as today.
2. **Ambiguous PR falls back.** Two open same-repo PRs exist for the branch, or none does.
   Lifecycle prints `NEEDS-REVIEW` and never calls `close_out_attest`.
3. **Close-out-only head ships unattended.** The head is the approved steps plus the
   close-out commit, CI is green, and there is no final-approval comment. `ship` runs
   `close-out finish`, closes the tracker, and passes `pre-merge` without waiting. The same
   holds after the PR is merged, for a later `lifecycle-status.sh --verify-evidence`.
4. **Defaults change nothing.** With both keys unset, all four rendered adapters are
   byte-identical to the pre-change render, and `render-command-policy.sh --check` passes.
5. **Lift reaches only the planner's adapter.** With `ship.push=approver`,
   `.claude/settings.json` lacks only the two `ship` denies. `config/stations/
   claude.settings.json`, the Codex rules and the OpenCode agent keep every row. The
   doctor profile check passes for all four. `config unset ship.push` restores the
   default render.
6. **Bad policy rows are rejected.** A lift naming an unknown key, an invalid value, or a
   key that is not `project` tier fails `command_policy_load` with a row number.
7. **Push guards.** With `ship.push=approver`:
   - a plan branch equal to the default branch is refused before any network call;
   - in `distinct-account` mode with no `update` rule on the default branch, the push is
     refused, and the message names the ADOPTION section;
   - a mint without `contents:write` in its response is refused, and no ambient push
     follows.
8. **Token hygiene.** During an approver push, the stubbed `git` sees no token in its argv.
   `git config --list` is unchanged after `ship`. No file under the worktree or
   `$TMPDIR` contains the token. Mints without `--contents-write` request and validate
   today's exact set.
9. **Merge routing.** With `ship.merge=approver` and base `phase-x`, `ship` runs
   `gh pr merge <n> --merge --match-head-commit <head>` as the approver. With base `main`,
   or with `ship.merge=human`, it prints the human merge line and never calls merge.
10. **Setup.** `setup` prompts for both keys with their current values. Enter keeps a value.
   A change runs `config set` and appears in the replay list. The policy is re-rendered.

## Invariants

- `git push`, `gh pr merge` and `scripts/agentic-flow token` stay denied in every adapter.
- Station profiles always carry the full policy, whatever the keys say.
- No path pushes or merges the default branch except the human.
- Attestation never weakens a check: if it is not provable, the reviewer path applies.
- Bash 3.2 compatible; the token exists only in process memory and the askpass pipe.

```agentic-flow-plan
format: 2
id: ship-automation
profile: strict
tracking: Plan: Approver-driven shipping
branch: ship-automation
steps: s-1 s-2 s-3 s-4
policy: review.max_bounces=2 review.block_at=medium andon.station-infrastructure=hold
```

## Branch
Base: `main`. Branch `ship-automation`. Each step lands as its own commit, closing its
issue via `Fixes #N`.

## Definition of done (whole brief)
Every step's DoD is met, and `make check` and `make test` pass. Manually: with
`ship.push=approver` and `ship.merge=approver` set through `setup`, Claude runs `ship` on
this plan. The branch is pushed, the tracker closes after green CI with no reviewer
comment, and the human only merges into `main`.

## Verification commands
```bash
make check
make test-one F=lifecycle
make test-one F=controller S=ship
make test-one F=hooks
make test-one F=upgrade
make test
```

---

## s-1 — Attest a close-out-only final head without a reviewer comment
**Why first:** it removes the reviewer wait for every plan, needs no new permission, and
the later steps depend on `ship` finishing unattended.

**Approach:**
- **`lifecycle-status.sh`:** when `pr_source=source=final-approval` and
  `review_source=source=close-out-attestation`, resolve the PR from the brief's branch and
  base before reading comments. Use one bounded `pulls?head=<owner>:<branch>&base=<base>&
  state=all` listing. Keep same-repo PRs that are open or merged. Exactly one must remain.
  Run `close_out_attest` on its head. On success, set `READY` with the attestation reason
  and that PR as the implementation PR. On failure, print `NEEDS-REVIEW <reason>` and fall
  through to the existing comment path, unchanged.
- **`ship.sh`:** no logic change. The `NEEDS-REVIEW` loop only runs when attestation fails.
  Change the printed instruction to say that attestation failed and give the reason.
- **Docs:** METHODOLOGY.md "Close-out and shipping" step 3, and the Status close-out bullet
  in `docs/templates/feature-analysis.md` and `security-review.md`. Say that the reviewer
  runs `final-approve` only when `ship` reports that attestation failed.

**Test:** scenarios 1-3 in `scripts/tests/lifecycle.sh` and the controller `ship` tag.

**DoD:** a close-out-only head with green CI reaches `READY` with no final-approval comment.
Any other head behaves exactly as today.
**Verify:** `make test-one F=lifecycle`
**Risks:**
- After a merge, a branch may be reused by a second PR. Keep "exactly one open or merged"
  and fall back otherwise.
- The PR body or title is not evidence; use only the head SHA and the base.
**Red-first:** none
**Commit:** `Attest close-out-only final heads without a reviewer comment`

---

## s-2 — Add the shipping permission keys and render them into the planner's policy
**Why second:** permissions must exist and be visible before any credential uses them.

**Approach:**
- **`config/config-keys.tsv`:** add `ship.push` and `ship.merge` as in the Interface.
- **`config/command-policy.tsv`:** add the `lift` column (`-` on every existing row), and
  set it on the two `ship` rows.
- **`command-policy.sh`:** `command_policy_load` accepts four columns, validates each lift
  against the key registry (key exists, tier `project`, value allowed), and exposes the
  lifts. Codex and OpenCode renderers and probes ignore lifts.
- **`render-command-policy.sh`:** for `.claude/settings.json` only, drop rows whose lift
  matches the effective project config. Put them in the `retired` set, so an earlier
  render's lifted denies are removed and restored cleanly. `command_policy_profile claude`
  takes the same lifted set, so doctor agrees.
- **`config.sh`:** after a successful `config set|unset` of a key that any lift names, run
  the renderer.
- **`setup.sh`:** after plan defaults, add a "Shipping permissions" prompt over the
  `ship.*` keys, with the same retry and replay handling.
- **Docs:** the Station commands paragraph in `CLAUDE.md` and `AGENTS.md`, and their
  `templates/harness/` twins. METHODOLOGY.md §8 "Native command policy" describes the lift.

**Test:** scenarios 4-6 and 10 in `hooks` (policy render and check) and `upgrade` (setup
and config).

**DoD:** the defaults render byte-identically. With `ship.push=approver`, only the Claude
project adapter loses the two `ship` denies.
**Verify:** `make test-one F=hooks`
**Risks:**
- Existing adopters' `command-policy.tsv` has three columns. The upgrade candidate carries
  the new column; the loader must reject a mixed table rather than guess.
- `config set` must not leave a half-written render; reuse the renderer's atomic `save`.
**Red-first:** none
**Commit:** `Add shipping permission keys and lift them for the planner's adapter`

---

## s-3 — Push the plan branch as the approver
**Why third:** it needs s-2's key and s-1's unattended finish to be useful.

**Approach:**
- **`identity.sh`:** add `--contents-write` for the `approver` role only. It requests and
  validates the same set with `contents:"write"`. Every other call is unchanged.
- **`ship.sh` `ship_push`:** when `ship.push=approver`, refuse if `SHIP_BRANCH` is the
  repository's default branch (from the repo API). If an approver identity exists, read
  `repos/<repo>/rules/branches/<default>` and require a rule of type `update`. Mint with
  `--contents-write`. Push `SHIP_HEAD:refs/heads/SHIP_BRANCH` to
  `https://github.com/<repo>.git` with `-c credential.helper=` and a `GIT_ASKPASS` helper.
  The helper reads the token from an inherited pipe or file descriptor, never argv or a
  file. Skip the key-touch prompt. With no identity (exit 6), push to `origin` as today.
  Exit 5 never falls back. `ship_remote_at_head` is unchanged.
- **Docs:** ADOPTION.md "GitHub App role identities" covers the approver App's Contents:
  write and the default-branch ruleset (Restrict updates; bypass: repository admin, pull
  request mode; never the App). METHODOLOGY.md §1 and §6 step 2 say the approver may run
  `ship` when `ship.push=approver`.

**Test:** scenarios 7 and 8 under the controller `ship` tag, with the askpass helper run
against a stubbed `git`.

**DoD:** with `ship.push=approver`, `ship` pushes with the approver token or refuses with a
named reason. With `human`, behavior is unchanged.
**Verify:** `make test-one F=controller S=ship`
**Risks:**
- `rtk` or user Git config may add credential helpers; `-c credential.helper=` clears
  them for this one command.
- `ship_remote_at_head` compares `origin`'s push URL; the HTTPS URL must resolve to the
  same repository, or the push is refused.
**Red-first:** none
**Commit:** `Push the plan branch with the approver identity when configured`

---

## s-4 — Merge non-default bases as the approver
**Why last:** it runs after `pre-merge`, which needs every earlier step.

**Approach:**
- **`ship.sh` end of `ship_run`:** after `pre-merge` passes and salvage refs are deleted, if
  `ship.merge=approver` and `SHIP_BASE` differs from the default branch, run `gh pr merge
  <n> --repo <repo> --merge --match-head-commit SHIP_HEAD`. Use the approver token from
  `--contents-write`, or ambient `gh` with no identity. Print the merged PR and the
  `clean` command. Otherwise print today's human merge line.
- **Docs:** CLAUDE.md, AGENTS.md and their templates say: "the approver pushes and merges
  non-default bases when configured; the human merges into the default branch".
  METHODOLOGY.md §1's Human row and the §6 close-out text get the same change. Add a
  CHANGELOG entry for s-1 to s-4.

**Test:** scenario 9 under the controller `ship` tag.

**DoD:** a stacked plan's PR is merged by `ship` when configured. A `main`-based PR never is.
**Verify:** `make test-one F=controller S=ship`
**Risks:**
- The base can change after `ship` read the brief. Re-read the PR's `baseRefName`
  immediately before merging, and refuse if it is the default branch.
**Red-first:** none
**Commit:** `Merge non-default bases as the approver when configured`

---

## Status / Implementation status
- **Evidence schema:** v2
- **Tracking issue:** pending
- **Approval:** pending
- **Implementation head:** source=pr-head
- **Implementation PR:** pending
- **Verification evidence:** source=final-approval-run
- **Review verdict:** source=close-out-attestation
- **Memory:** pending
- Close-out: `ship` finalizes Status and Tracker, sets TRIAGE to Done, and commits this
  document's move and the updated index before the first push. It opens the PR and
  waits for CI. The reviewer runs `final-approve` to record the PR, head, and run attempt
  on the tracking issue. `ship` verifies that evidence, closes the issue, and runs
  the pre-merge check before the human merges. If a closer command is unavailable,
  commit the staged close-out and rerun `ship`.
