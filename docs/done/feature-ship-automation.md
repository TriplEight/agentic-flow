<!-- TRIAGE (first pass · 2026-11-30) -->
> **Type:** Feature · **Status:** ✅ Done
> **Assurance:** Strict
> A new `approver-ship` command lets the approver push the plan branch, finish close-out after green CI, and merge non-default bases, using only the approver App's token after a server-side guard. A head that adds exactly one close-out commit is attested automatically, so no reviewer final approval is needed. `ship` stays the human's. Permissions are project keys asked by `setup` and read from the default branch. Revised six times after review on 2026-11-30 and 2026-12-01; draft for approval; nothing is executed.

# Feature — Approver-driven shipping

## Tracker
- [x] s-1 — #246; approved=f640974b0f9c0d06d14d9304c3524e16efba08ed; submissions=f640974b0f9c0d06d14d9304c3524e16efba08ed
- [x] s-2 — #247; approved=8dcdcf3e16e4098c6f69374723877c48ab4687ff; submissions=8dcdcf3e16e4098c6f69374723877c48ab4687ff
- [x] s-3 — #248; approved=fcca4bba665d76b36ae0028db149257afaa44cd1; submissions=fcca4bba665d76b36ae0028db149257afaa44cd1
- [x] s-4 — #249; approved=5058b6a81996f48fd3a25add59e664e3b474a67c; submissions=5058b6a81996f48fd3a25add59e664e3b474a67c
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
  (`scripts/lib/ship.sh:108-117`) pushes to the SSH `origin` with ambient credentials.
  On this workstation the key needs a hardware touch, so it cannot be delegated.
- **Final approval waits on the reviewer.** After CI, `ship` loops on `NEEDS-REVIEW`
  (`ship.sh:337-349`) until the reviewer runs `final-approve` (`ship.sh:201-216`).
- **A mechanical attestation exists, but this path skips it.** `close_out_attest`
  (`scripts/lib/close-out-attestation.sh:60-126`) checks the approved step heads, the
  aggregate diff after the last approved step (doc move and generated index only), the
  brief and green CI. Lifecycle tries it only for a `url=` PR
  (`scripts/lifecycle-status.sh:471-486`). Prep writes `source=final-approval`
  (`close-out.sh:70`). The check is aggregate, so several commits with a close-out-shaped
  net diff pass. Its range starts at `merge-base main <head>` (`:85`), so stacked plans fail.
- **`ship` cannot resume after the tracker closes.** A rerun needs the tracker in `closing`
  (`close-out.sh:62`), and `ship_pr` lists only open PRs (`ship.sh:120`).
- **Merging is the human's**, even for non-default bases (`ship.sh:357`).
- **The command policy is one global list**, rendered by `scripts/render-command-policy.sh`
  into four adapters. Adopters may customize `config/command-policy.tsv`, which upgrade
  preserves (`config/payload.tsv:44`).
- **App tokens are read-only on contents** (`scripts/lib/identity.sh:93,109`).
- **`setup` asks only about `plan`-tier keys** (`scripts/lib/setup.sh:84-101`).
- **Branch code already runs with the operator's keychain.** The Stop hook's `make check`
  and `make test` execute branch scripts unsandboxed, so any branch can already mint any
  configured role's token.

## Proposed approach

### Option A — a separate approver entry point that never uses ambient credentials (recommended)

1. **Final approval by attestation.** On the `source=final-approval` path, lifecycle
   resolves the PR from the brief's branch and base. It requires the head's only parent to
   be the last approved head. The range starts at the merge base with the PR's
   `base.sha`. A failure prints `NEEDS-REVIEW`, and `final-approve` stays the fallback.
2. **Two entry points.**
   - `ship` stays the human's: ambient credentials, as today. It is denied to every agent
     and never lifted. Your existing deny is the explicit human authorization for ambient
     credentials.
   - `approver-ship <doc>` runs the same phases, but every GitHub call uses an approver App
     token. It never uses ambient Git or `gh` credentials, and without an approver identity
     it refuses. It uses three token kinds, each minted with an exact, validated permission
     set:
     - **read**: adds `actions:read`, so CI evidence is readable in private repositories.
       It is passed to the lifecycle subprocess as `GH_TOKEN` and re-minted at least every
       30 minutes.
     - **metadata write**: today's approver set, for PR creation and the tracker close.
     - **contents write**: for push and merge only.

     `approver-ship` sets `AGENTIC_REQUIRE_IDENTITY=approver`. `handoff_identity` then
     refuses the ambient-login fallback instead of using it.
3. **Authority from the default branch.** `approver-ship` reads `ship.push` and
   `ship.merge` from the default branch on the server, with the approver token. There are
   three outcomes: `approver`, `human`, and `unknown`. `unknown` (unreadable or invalid)
   refuses before any mutation. `human` for push means `approver-ship` never pushes. It
   continues only if the remote branch already has the head (the human pushed with `ship`),
   and otherwise stops with that instruction. `human` for merge means it prints the human
   merge line.
4. **Built-in denies, lifted only for the planner's adapter.** The `approver-ship` deny
   rows are built into `command_policy_load`. They are not rows of the customizable
   `config/command-policy.tsv`, so they are always loaded, whatever an adopter's preserved
   table says. A new `config/command-policy-lifts.tsv` lifts them for
   `.claude/settings.json` only, when `ship.push` *or* `ship.merge` is `approver` in the
   checkout. The lift is convenience only: a wrongly lifted adapter reaches a command whose
   authority still comes from the server.

   Station enforcement reuses the launcher. `launch_policy_check` (`launch.sh:187-193`)
   already refuses to launch a station whose profile does not carry the loaded policy, and
   the loaded policy now includes the built-in rows. So after an upgrade, a stale station
   profile cannot launch until it is re-rendered. Launched stations also run sandboxed
   with network access disabled (`launch.sh:170-183`, `:196`). An interactive non-planner
   session that started before the re-render keeps the policy it loaded; that is an
   accepted risk.
5. **The default-branch guard, on the ref-changing token.** The guard protects every use of
   a contents-write token, and those are used only to push and merge. Metadata writes
   cannot change a ref, so they are not guarded: PR creation, the PR body, and the tracker
   comment and close. The guard runs twice:
   - as a preflight at start, before any write, for each phase that is set to `approver`;
   - immediately before each push or merge: mint the contents-write token, run the guard
     with that token, then push or merge with it.

   A merge-phase refusal after the tracker closed means the ruleset changed during the
   run. That refusal changes no ref and is resumable. The
   guard reads GitHub's effective rules for the default branch, which already apply include
   and exclude. It needs an `update` rule from a ruleset whose details report
   `current_user_can_bypass` as `never`. Anything else refuses, including a missing field.
   A `--check-guard` mode runs only mint and guard, so the owner can verify the live
   response with the real installation token before enabling the keys.
6. **Merge only into the approved base, at most once per PR.** Re-read the PR. Its base
   must equal the brief's base, which must not be the default branch. The approver sends
   at most one merge request per PR. Before sending it, `approver-ship` appends a merge
   attempt to the plan's local ledger (in the Git common dir, outside any branch). The
   attempt holds the PR number, head, approved base and the invocation's ship ID. The
   ledger admits it under its existing append lock only if that PR has no attempt yet.
   The append is the reservation: a concurrent invocation's append is rejected, and that
   invocation sends nothing. Then `approver-ship` merges with `sha=<head>`. GitHub cannot
   bind the base in the merge request, so only a read of the PR by number decides the
   result:
   - merged into the approved base at the attempt's head: a `merged` result;
   - merged any other way: an `incident` result, with a desktop alert and a non-zero exit;
   - anything else (open, refused, timed out, unreadable): no result. The attempt stays
     **unresolved**, because GitHub may still be processing the request.

   The approver never re-sends an unresolved attempt. Each rerun reads the PR again and
   prints the human merge line. The attempt resolves only when a read shows the PR
   merged, whoever merged it. A 4xx refusal is reported with GitHub's reason and also
   falls back to the human, so the ledger needs no retry state. The residual retarget
   race is accepted below.
7. **Resumable.** A rerun first reports any recorded `incident` from the ledger and stops
   with a non-zero exit, before phase selection. It then reconciles an unresolved merge
   attempt. Otherwise, a merged PR at the head on the approved base means done. If the tracker is closed, it re-runs
   `pre-merge` and goes to the merge phase.

### Option B — let the controller run `approver-ship` after "ready to ship"

A reasonable follow-up; it needs a shipping phase in the controller's lock and holds.

### Option C — one `ship` command with a credential switch

`ship` cannot tell an agent from a human, so an agent with access to it could reach ambient
credentials whenever approver authority is missing. Rejected for Option A's split.

### Existing libraries and tools

None needed. GitHub's effective-rules and ruleset endpoints provide the guard.

### Versions

No change.

**Recommendation:** Option A.

### Decisions this brief makes (veto at approval)

- Attestation replaces the reviewer's final approval when it holds; otherwise `final-approve`.
- The lift targets the Claude project adapter, because Claude is the planner/closer.
- The approver App gains **Contents: write** and **Actions: read**. Only `approver-ship`
  requests them, and existing mints keep today's exact set.
- Approver mode requires an App identity and a default-branch ruleset the approver cannot
  bypass. Single-account projects keep `ship` only.
- The approver sends at most one merge request per PR. A refused or unresolved merge falls
  back to the human merge line, which is today's behavior.
- **Accepted risks** (recorded at close-out in `docs/accepted_risks.md`):
  - credential-bearing code comes from the checkout, as all harness code does today;
  - the App can still write other branches, tags and releases;
  - a retarget between `approver-ship`'s base read and GitHub's merge is detected and
    reported, but not prevented. Only repository writers can retarget, and stations have
    `gh` denied;
  - the one-request-per-PR reservation lives in the local ledger, which worktrees of one
    clone share. `approver-ship` run from two independent clones of the same repository
    could each send a request;
  - an interactive Codex or OpenCode session started before an upgrade's re-render keeps
    its loaded policy until restarted.

## Review corrections (2026-11-30 to 2026-12-01)

| Round | Finding | Answer |
|-------|---------|--------|
| 1 | Ruleset presence proves no bypass; ambient merge; retarget | Guard on `current_user_can_bypass=never` with the mutating token; no ambient path in `approver-ship` |
| 1 | Permission read from the governed branch | Authority read from the server's default branch; checkout code is an accepted risk |
| 1 | One-commit invariant | Head's only parent is the last approved head |
| 1 | Merge not retryable | Phases from the merged PR and the closed tracker |
| 1 | Stacked base | Range from the PR's `base.sha` |
| 1 | Policy format | Lifts in a separate file |
| 2 | Guard ignores exclude | Use the effective-rules response for the default branch; include+exclude fixture; `--check-guard` live check |
| 2 | Lookup failure reaches ambient push | `unknown` refuses; `approver-ship` never uses ambient credentials; `ship` stays human-only |
| 2 | Wrong non-default target | Fresh base must equal the brief's base; post-merge re-read detects a racing retarget; phase-x→phase-y case |
| 2 | Merge-only blocked by policy | The lift applies when either key is `approver`; with human push, `approver-ship` resumes only from a pushed head |
| 2 | Guard order | Mint, guard with that token, mutate with it |
| 3 | App token cannot read private CI | A read token with `actions:read` for `ship_ci` and the lifecycle subprocess; `--check-guard` also reads runs; a private-adopter check in the DoD |
| 3 | Preserved policy lacks the new denies | (superseded in round 4) |
| 3 | Guard scope unclear | The guard covers contents-write tokens (push, merge); metadata writes use the approver set; a preflight guard runs before any write; handoff refuses ambient fallback |
| 4 | Self-check sees files, not the caller's loaded policy | Built-in deny rows loaded regardless of the customized table; the existing launcher policy check refuses stale station profiles; the self-check is removed; a station launch is tested with the candidate pending |
| 4 | Timeout hides a wrong-base merge | A ledger `merge-attempt` record is reconciled by PR number; wrong base is an incident; unknown or incident blocks further merges; retarget-plus-timeout test |
| 5 | An open PR after a timeout does not prove no merge | Only a read showing the PR merged resolves an attempt; the approver never re-sends; open-then-merged regression |
| 5 | Admission check separate from the append; no attempt correlation | One approver merge request per PR: the ledger admits one attempt per PR under its append lock, so the append is the reservation, and the PR number keys the result to its attempt; concurrent-invocation and replay tests; existing `ship` records unchanged |
| 6 | A recorded incident disappears on the next rerun | Startup reports recorded incidents from the ledger before phase selection; rerun-with-incident case in scenario 13 |
| 6 | DoD and invariant overclaim | Scoped to the local ledger, the pre-request base check and by-number reconciliation; independent clones are an accepted risk |

## Interface (before the implementation)

```
agentic-flow approver-ship <doc> [--check-guard]
  exit 0 done | 1 failed | 3 refused (authority, guard, base) | 5 unavailable/unknown | 11 needs review

config/config-keys.tsv
  ship.push   project  human|approver  human  who pushes the plan branch
  ship.merge  project  human|approver  human  who merges PRs into non-default bases

command_policy_load: appends built-in deny rows for approver-ship (scripts/, ./scripts/,
  bare, rtk proxy) after the table; the table format and contents are unchanged
config/command-policy-lifts.tsv (new; core/preserve)   prefix  lift
  each approver-ship row twice: ship.push=approver and ship.merge=approver (any match lifts)

identity_token <root> <role> [--check]                       # today's set, unchanged
identity_token <root> approver [--check] --ship-read          # contents/metadata/issues/
                                                              # pull_requests/actions: read
identity_token <root> approver [--check] --contents-write     # today's set, contents:write

handoff_identity: AGENTIC_REQUIRE_IDENTITY=<role> turns "no identity" (6) into 5

approver-ship start: report a recorded incident (stop) -> reconcile an unresolved merge
  attempt -> authority -> preflight guard -> phases

ledger records (plan ledger, kind=ship, each with its own ship ID; records without
  `merge` are unchanged and replay as today):
  merge:{event:"attempt", pr, head, base, invocation}      appended before the request
  merge:{event:"result", pr, outcome:"merged"|"incident", invocation}
  replay rejects a second attempt for a PR, a result without an attempt, a second result
  an attempt without a result is unresolved; the approver never merges that PR again
  merge records are not counted as human touches
ship_authority <key> -> approver | human | unknown     # default branch, read token
ship_guard <token> -> 0 | refuse
  GET rules/branches/<default>: some rule type=update with a ruleset_id;
  GET rulesets/<id>: enforcement=active and current_user_can_bypass=="never"
  --check-guard also lists workflow runs with a read token

push|merge: token := mint --contents-write; ship_guard token; push|merge with token
reads (ship_ci, lifecycle via GH_TOKEN): --ship-read token, re-minted every <=30 min
metadata writes (PR create/edit, handoff close): approver set via handoff_identity
```

## Threat model (one paragraph)

The worst case is code landing on `main` without the human. `approver-ship` only mutates
after the server tells the mutating token it cannot bypass a Restrict-updates rule that
effectively applies to the default branch. It never falls back to ambient credentials.
`ship`, which uses ambient credentials, stays denied to every agent. Authority comes from
the default branch, so a plan-branch edit or a wrongly lifted adapter grants nothing.
Accepted residuals: checkout code can mint tokens, as it can today. The App can write other
branches, tags and releases. A racing retarget between two non-default bases is detected
after the fact.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| PR lookup | `UNVERIFIED` / exit 5 | `NEEDS-REVIEW` / exit 3 | n/a |
| Authority read | `unknown`, exit 5, no mutation | `unknown`, exit 5 | n/a |
| Effective rules / ruleset | refuse | refuse, including a missing field | n/a |
| Any approver mint | exit 5, no fallback | refuse | n/a |
| Workflow runs with the read token | exit 5 | exit 5; a 404 names Actions: read | n/a |
| HTTPS push | fail; a rerun skips the push when the remote has the head | n/a | as today |
| Merge | attempt stays unresolved; reruns read by PR number and never re-send | same | merged at the wrong base or head is an incident |

Bounds: listings are capped at 100 and must fit one page. Every `gh`/`curl` call uses
`review_bounded`/`bounded_gh`. Each token is minted per mutation.

## Out of scope / What NOT to build in this pass

- The controller invoking `approver-ship` (Option B).
- Creating rulesets automatically, or protecting tags.
- Running `clean` after an approver merge.
- Changing `ship`'s credentials or behavior beyond the shared resume phases.
- Per-role policy for the Codex or OpenCode interactive adapters.

## Open questions

- None blocking. `--check-guard` against the live repository is part of the DoD.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures stub `handoff_gh`, `gh`, `curl` and `git push` as the existing ship and lifecycle
tests do. Token-shaped fixtures use `printf`. A mutation log records every stubbed write,
and each scenario asserts the log exactly.

1. **Extra commit falls back.** The head is the approved steps, a code commit, then the
   close-out commit. Lifecycle prints `NEEDS-REVIEW`, and `approver-ship` exits 11.
2. **Net-zero history falls back.** A code commit and its revert come before the
   close-out commit. The tree matches a valid close-out, and lifecycle still prints
   `NEEDS-REVIEW`.
3. **Ambiguous PR falls back.** With zero or two same-repo PRs for the branch, lifecycle
   prints `NEEDS-REVIEW` without attesting.
4. **One-commit close-out ships unattended.** With green CI and no comment, the tracker
   closes and `pre-merge` passes. `--verify-evidence` after the merge reports `READY`.
5. **Stacked base attests.** The base `phase-x` has commits absent from `main`, and
   scenario 4 holds.
6. **Defaults.** With the keys unset, every adapter denies `ship` and `approver-ship`, and
   the render is otherwise byte-identical to the pre-change render.
7. **Lift.** Each of `ship.push=approver` and `ship.merge=approver`, alone, lifts only the
   `approver-ship` rows from `.claude/settings.json`. `ship` stays denied everywhere. A
   lifts row with a bad key or value fails to load.
8. **Customized upgrade.** An adopter with a customized `command-policy.tsv` (an extra
   deny row) and customized station profiles upgrades. Both are preserved, with candidates
   pending.
   - Before re-rendering: a controller launch of each station refuses with "station
     command policy missing or drifted", and no station process starts.
   - After `render-command-policy.sh`: every station profile, the Codex rules and the
     OpenCode agent deny `approver-ship` and keep the custom row. A station launched in
     that state carries both denies, and its loaded profile is asserted by the launch
     fixture.
   - The candidate stays pending throughout.
9. **Authority.** Mutation logs for each case:
   - the branch says `approver` and the server says `human`, with the remote lacking the
     head: no mutations; the exit says the human pushes;
   - the server is unreadable, or the server copy is invalid: exit 5, no mutations;
   - push is `human`, merge is `approver`, and the remote is at the head: the only
     mutations are the tracker close (as approver) and the merge.
10. **Guard refuses.** At preflight, each case refuses before any write. Only mints and
    reads are logged:
    - no approver identity;
    - no effective `update` rule, including the default branch matching both include and
      exclude;
    - a missing `ruleset_id`;
    - `enforcement=evaluate`;
    - `current_user_can_bypass` set to `always`, `pull_requests_only`, `exempt`, or
      missing.

    Each case runs for both push and merge. If the ruleset changes after preflight, so
    the merge-phase guard refuses after the tracker closed, the log holds the metadata
    writes and no ref change. A rerun resumes at the merge phase.
11. **Order and hygiene.** Every push and merge is preceded, in order, by its own mint and
    a guard request carrying the same token. Metadata writes carry the approver-set token;
    reads carry the read token. `git` argv, `git config --list` and files contain no token.
    A plan branch equal to the default branch is refused.
15. **Private CI and identity.** Two cases:
    - The runs endpoint returns 404 to a token without `actions:read`: exit 5, naming
      Actions: read. With the read token, `ship_ci` and the lifecycle subprocess both
      succeed, and the stub sees the read token on both.
    - The approver identity file is removed mid-run: the tracker close exits 5, and no
      ambient `gh api user` call happens.
12. **Base.** Two cases:
    - The PR moved from `phase-x` to `phase-y` before the fresh read: refused, no merge.
    - The stub retargets the PR between the read and the merge: the merge happens. The
      by-number reconcile reports an incident, the exit is non-zero, and no "merged" claim
      is printed.
13. **Resume.** Each case asserts the number of merge requests in the log:
    - A 4xx refusal prints GitHub's reason and the human line. A rerun sends no request
      and prints the human line again. Total: one.
    - A merge that times out after acceptance into the approved base is recorded as
      `merged` on rerun. Total: one.
    - **Still processing:** the merge times out, and the first rerun reads the PR as open.
      It records no result, sends no request and prints the human line. The next rerun
      reads the PR merged into the approved base and records `merged`. Total: one.
    - **Retarget plus timeout:** the stub retargets to `phase-y`, accepts the merge, then
      times out. The rerun reads PR `<n>` by number, records the incident, and sends no
      request.
    - **Recorded incident:** a rerun with that incident already in the ledger reports it
      again from the ledger before phase selection, exits non-zero, and sends no merge
      request.
    - While the PR read fails, the attempt stays unresolved, and reruns send no request.
14. **Setup.** `setup` prompts for both keys, re-renders, and says values take effect from
    the default branch.
16. **One attempt per PR.** Two cases:
    - Two `approver-ship` processes reach the merge phase together. The stub holds the
      first merge request until the second has tried its attempt append. The ledger holds
      one attempt, and the log holds one merge request. The second process's append is
      rejected; it sends nothing and prints the unresolved-attempt human line.
    - Ledger replay rejects a second attempt for a PR, a result without an attempt, a
      second result, and an outcome other than `merged` or `incident`. A ledger of
      pre-change `ship` records replays unchanged, with the same human-touch count.

## Invariants

- No agent adapter can run `ship`. `approver-ship` never uses ambient credentials.
- Every contents-write token is minted for exactly one push or merge, and used only after
  a guard passes on that token. No other `approver-ship` write can change a ref.
- No station launches with a profile that lacks the built-in `approver-ship` denies.
- Per local ledger, the approver sends at most one merge request per PR. The ledger admits
  its attempt atomically before the request, and only a read showing the PR merged
  resolves it. A recorded incident is reported on every rerun.
- The approver sends a merge request only after a fresh read shows the approved base. A
  merge that lands elsewhere is reported by number as an incident.
- Attestation never accepts what it cannot prove.
- `config/command-policy.tsv`'s format is unchanged. Bash 3.2 compatible.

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
Every step's DoD is met, and `make check` and `make test` pass. The owner adds the
default-branch ruleset. `approver-ship --check-guard` passes with the real approver
installation token. It fails after temporarily adding the App as a bypass actor. It also
passes on one private adopter repository, which proves the read token reads CI. The
keys are set through `setup` and merged to `main`. Claude then runs `approver-ship` on the
next plan, and the human only merges.

## Verification commands
```bash
make check
make test-one F=lifecycle
make test-one F=controller S=ship,ledger
make test-one F=hooks
make test-one F=upgrade
make test-one F=stations S=launch
make test
```

---

## s-1 — Attest a one-commit close-out head without a reviewer comment
**Why first:** it removes the reviewer wait for every plan and needs no new permission.

**Approach:**
- **`lifecycle-status.sh`:** for `source=final-approval` with
  `source=close-out-attestation`, resolve the PR with one bounded listing for the brief's
  branch and base, keeping same-repo open or merged PRs. Exactly one must remain. Attest
  its head; on failure print `NEEDS-REVIEW <reason>` and use the existing comment path.
- **`close-out-attestation.sh`:** take the base revision from the caller. The automatic
  path passes `merge-base(<PR base.sha>, head)`, and is `UNVERIFIED` with a fetch hint if
  `base.sha` is missing locally. It also requires the head's parent list to be exactly
  the last approved head. The `url=` path is unchanged.
- **Docs:** METHODOLOGY.md close-out step 3 and the template Status bullets: `final-approve`
  runs only when attestation fails.

**Test:** scenarios 1-5 in `scripts/tests/lifecycle.sh` and the controller `ship` tag.

**DoD:** a one-commit close-out head with green CI reaches `READY` with no comment, also
when stacked. Other heads behave as today.
**Verify:** `make test-one F=lifecycle`
**Risks:**
- After a merge the base moves; use the merged PR's recorded `base.sha`.
**Red-first:** none
**Commit:** `Attest one-commit close-out heads without a reviewer comment`

---

## s-2 — Add the shipping permission keys and lift them in the planner's policy
**Why second:** the command and its permissions must be denied before they exist.

**Approach:**
- **`config/config-keys.tsv`:** add `ship.push` and `ship.merge`.
- **`command-policy.sh`:** `command_policy_load` appends the built-in `approver-ship` deny
  rows, mirroring `ship`'s prefixes, after validating the table. The renderers, the
  probes and `command_policy_profile` see them like any row, so `launch_policy_check`
  enforces them unchanged. `config/command-policy.tsv` is not edited.
- **`config/command-policy-lifts.tsv`:** new file. Add it to `config/payload.tsv` as `core`,
  `preserve`, `export`.
- **Lifts:** add a lifts loader that validates key, tier and value. A row
  lifts when any of its prefix's lifts match. Lifts never apply to `ship` prefixes, and a
  lift naming a `ship` row fails to load. Doctor reports lifts whose prefix is absent from
  the policy.
- **`render-command-policy.sh`:** for `.claude/settings.json` only, drop lifted rows and add
  them to `retired`. `command_policy_profile claude` uses the same set.
- **`config.sh`:** `config set|unset` of a lift key re-renders the policy.
- **`setup.sh`:** a "Shipping permissions" prompt over `ship.*`.
- **Docs:** CLAUDE.md and AGENTS.md station paragraphs and `templates/harness/` twins, and
  METHODOLOGY.md §8.

**Test:** scenarios 6, 7 and 14 in `hooks` and `upgrade`; scenario 8 in `upgrade` and the
`stations` `launch` tag.

**DoD:** `approver-ship` is denied everywhere by default, and lifted only for Claude's
project adapter. `ship` is never lifted.
**Verify:** `make test-one F=hooks`
**Risks:**
- The lift is convenience, not authority; s-3 must not read it.
**Red-first:** none
**Commit:** `Add shipping permission keys and lift approver-ship for the planner`

---

## s-3 — `approver-ship`: authority, guard, and the approver push
**Why third:** it needs s-2's denies and keys, and s-1's unattended finish.

**Approach:**
- **`identity.sh`:** add `--ship-read` and `--contents-write`, both for `approver` only, each
  with its own exact validated set.
- **`handoff.sh`:** `handoff_identity` honors `AGENTIC_REQUIRE_IDENTITY`.
- **`ship.sh`:** add the `approver-ship` dispatch, sharing `ship`'s phases. Refuse without an
  approver identity. Startup order is `ship_authority`, then the preflight guard (per the
  Interface), then the phases. Token use:
  - `ship_ci` and the lifecycle subprocess get a read token through `GH_TOKEN`;
  - PR create and edit, and close-out's handoff, use the approver set, with
    `AGENTIC_REQUIRE_IDENTITY=approver` exported.
  - With push `approver`: refuse when the branch is the default branch. Mint the
    contents-write token, guard with it, then push `SHIP_HEAD` over HTTPS with
    `-c credential.helper=` and a `GIT_ASKPASS` helper reading the token from an inherited
    descriptor.
  - With push `human`: continue only if the remote branch already has the head and a PR
    exists; otherwise stop with "the human runs `ship`".
  - With `unknown`: exit 5 before any mutation.
- **`--check-guard`:** mint and guard only, list the workflow's runs with a read token, then
  print the effective rule, the ruleset ID, `current_user_can_bypass` and the run count.
  It makes no write.
- **`agentic-flow`:** usage line and dispatch.
- **Docs:** ADOPTION.md covers Contents: write and Actions: read for the approver, the ruleset (Restrict
  updates; bypass only repository admins, pull-request mode; never the App), and the
  `--check-guard` verification. Update METHODOLOGY.md §1 and §6.

**Test:** scenarios 9-11 and 15 under the controller `ship` tag.

**DoD:** every approver push follows mint → guard → push on one token. No ambient
credential is reachable from `approver-ship`, and CI evidence reads use the read token.
**Verify:** `make test-one F=controller S=ship`
**Risks:**
- The effective-rules response shape is confirmed live via `--check-guard`, and the
  fixtures copy that response.
**Red-first:** none
**Commit:** `Add approver-ship with a server-side default-branch guard`

---

## s-4 — `approver-ship`: resumable merge into the approved non-default base
**Why last:** it runs after `pre-merge` and reuses s-3's guard.

**Approach:**
- **`ship.sh` `ship_pr`:** list open and merged PRs for the branch. A merged PR with head
  `SHIP_HEAD` and base `SHIP_BASE` means done: exit 0 with the `clean` command. More than
  one candidate is an error.
- **Phases:** if the tracker journal is `closed`, skip prep, the close-out loop and `finish`,
  and run `ship_lifecycle pre-merge`.
- **`ledger.pl`:** a `ship` record may carry a `merge` object (Interface). Validation and
  replay enforce one attempt per PR, at most one result, and a result only after its
  attempt, so the existing append lock makes the attempt append an atomic reservation.
  Records without `merge` validate and replay as today, and merge records are not counted
  as human touches.
- **Incidents:** at startup, before phase selection, any `incident` result in the plan's
  ledger is reported again with its PR and base, and the run exits non-zero.
- **Reconcile:** then find the plan's unresolved attempt. Read that PR by number.
  Append `merged` or `incident` per the approach; otherwise append nothing. An incident
  stops the run before any phase. An unresolved attempt for the current PR skips the
  merge and prints the human line. A rejected append re-reads the ledger and reports what
  it holds. Use `ledger_ship` for every record.
- **Merge:** when merge is `approver` and `SHIP_BASE` is not the default branch, re-read
  the PR, and refuse unless its base equals `SHIP_BASE`. Then:
  1. mint, and guard with that token;
  2. append the attempt; if the ledger rejects it, send nothing and report the existing
     attempt;
  3. merge through the REST endpoint with `sha=SHIP_HEAD`;
  4. whatever the response, read the PR by number, and append a result only if it is
     merged.

  A 4xx response is reported with GitHub's reason. Without a result, print the human
  line. If merge is `human` or the base is the default branch, print the human line.
- **Docs:** CLAUDE.md, AGENTS.md and their templates; METHODOLOGY.md §1's Human row; a
  CHANGELOG entry; the accepted-risk entry text for close-out.

**Test:** scenarios 10 (merge path), 12, 13 and 16 under the controller `ship` and
`ledger` tags.

**DoD:** a stacked plan's merge request is sent only after a fresh read shows the approved
base, and a merge that lands elsewhere is reported as an incident on that run and every
rerun. Reruns are safe at every phase. A default-branch PR is never merged by
`approver-ship`, and the local ledger admits one approver merge request per PR.
**Verify:** `make test-one F=controller S=ship,ledger`
**Risks:**
- A timeout can hide a completed merge, possibly into another base. Only a by-number read
  decides, and the attempt survives a crash between request and result. An attempt that
  never resolves leaves the merge to the human; that is the fallback, not a failure.
**Red-first:** none
**Commit:** `Merge the approved non-default base from approver-ship and resume after close-out`

---

## Status / Implementation status
- **Evidence schema:** v2
- **Tracking issue:** url=https://github.com/wabkebab/agentic-flow/issues/245
- **Approval:** status=approved; by=wabkebab; at=2026-12-01; rev=8ec070df1ee1f3077cf64c3893c2f7ef1b200725
- **Implementation head:** source=pr-head
- **Implementation PR:** source=final-approval
- **Verification evidence:** source=final-approval-run
- **Review verdict:** source=close-out-attestation
- **Memory:** status=n/a
- Close-out: `ship` finalizes Status and Tracker, sets TRIAGE to Done, and commits this
  document's move and the updated index before the first push. It opens the PR and
  waits for CI. The reviewer runs `final-approve` to record the PR, head, and run attempt
  on the tracking issue. `ship` verifies that evidence, closes the issue, and runs
  the pre-merge check before the human merges. If a closer command is unavailable,
  commit the staged close-out and rerun `ship`.
