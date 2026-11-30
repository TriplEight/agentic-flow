<!-- TRIAGE (first pass · 2026-11-30) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Strict
> The approver pushes the plan branch with `ship`. A green CI run on a head that adds exactly one close-out commit is attested automatically, so no reviewer final approval is needed. The approver merges into non-default bases; the human only merges into `main`, which a ruleset the approver cannot bypass enforces. Permissions are project config keys that `setup` asks about, and they take effect from the default branch. Revised after review on 2026-11-30; draft for approval; nothing is executed.

# Feature — Approver-driven shipping

## Tracker
- [ ] s-1 — attest a one-commit close-out head without a reviewer comment — open
- [ ] s-2 — shipping permission keys, lifted only in the planner's command policy — open
- [ ] s-3 — the approver pushes the plan branch behind the default-branch guard — open
- [ ] s-4 — the approver merges into non-default bases, resumably — open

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
  (`ship.sh:201-216`).
- **A mechanical attestation exists, but this path skips it.** `close_out_attest`
  (`scripts/lib/close-out-attestation.sh:60-126`) checks the approved step heads, the
  aggregate diff from the last approved step to the head (doc move and generated index
  only), the byte-equivalent brief and green CI. Lifecycle tries it only when
  `Implementation PR` is a `url=` (`scripts/lifecycle-status.sh:471-486`). Prep writes
  `source=final-approval` by default (`close-out.sh:70`), so every current plan waits for
  the reviewer. Two gaps matter for automatic use. The check is aggregate, so several
  commits whose net diff looks like a close-out pass. Its range starts at
  `merge-base main <head>` (`:85`), so a plan stacked on an unmerged phase branch fails.
- **`ship` cannot resume after the tracker closes.** A rerun re-enters the close-out
  loop, which needs the tracker in `closing` (`close-out.sh:62`). `ship_pr` lists only
  open PRs (`ship.sh:120`), so a PR that GitHub already merged is not recognized.
- **Merging is the human's**, even for non-default bases (`ship.sh:357`).
- **The command policy is one global list**, rendered by `scripts/render-command-policy.sh`
  into `.claude/settings.json`, `config/stations/claude.settings.json`, the Codex rules
  and the OpenCode agent. Adopters may customize `config/command-policy.tsv`; upgrade
  preserves it (`config/payload.tsv:44`).
- **App tokens are read-only on contents** (`scripts/lib/identity.sh:93,109`).
- **`setup` asks only about `plan`-tier keys** (`scripts/lib/setup.sh:84-101`).
- **Branch code already runs with the operator's keychain.** The Stop hook's `make check`
  and `make test` execute the plan branch's scripts unsandboxed. Any branch can already
  mint any configured role's token.

## Proposed approach

### Option A — attest automatically, guard the default branch server-side, push and merge as the approver (recommended)

1. **Final approval by attestation.** On the `source=final-approval` path, lifecycle
   resolves the PR from the brief's branch and base, then attests its head. It also
   requires the head to have exactly one parent, equal to the last approved step head.
   The range starts at the merge base with the PR's own `base.sha`, not `main`. If
   attestation fails, lifecycle prints `NEEDS-REVIEW`, and the reviewer's
   `final-approve` remains the fallback.
2. **Two project keys, read from the default branch.** `ship.push` and `ship.merge` each
   take `human` (the default) or `approver`. `setup` writes them like any project key. But
   `ship` takes its authority only from the copy on the server's default branch. So a
   value takes effect when the human merges it, and an edit on a plan branch grants nothing.
3. **Lift only the planner's adapter.** A new data file, `config/command-policy-lifts.tsv`,
   names which deny rows a key value lifts. The renderer omits lifted rows from
   `.claude/settings.json` only. `git push`, `gh pr merge` and `token` stay denied everywhere.
   `config/command-policy.tsv` keeps its format, so customized adopter tables still load.
4. **The default-branch guard.** The approver's push and merge require an approver App
   identity. Without one there is no approver mode and no ambient fallback. Before every
   approver push and every approver merge, `ship` checks the repository's rulesets with
   the approver's own token. One active branch ruleset must target the default branch,
   contain an `update` (Restrict updates) rule, and report `current_user_can_bypass` as
   `never`. Anything else refuses. That is the server telling the automation identity it
   cannot change `main`, on both paths. A retargeted PR then fails server-side.
5. **Approver credential.** A mint with `contents:write` is used only for that push or merge.
   It goes through `GIT_ASKPASS` from memory, never argv, Git config or files.
6. **Resumable merge.** `ship` derives its phase from state. If a merged PR at the head
   exists, it reports done. If the tracker is already closed, it skips close-out, re-runs
   the pre-merge check, and goes to the merge phase. A merge refused by the server is
   reported, and the human merge line is printed.

### Option B — let the controller run `ship` after "ready to ship"

A reasonable follow-up once Option A exists. It needs a shipping phase in the controller's
lock, heartbeat and holds, which this plan does not need.

### Option C — relax the global deny list

Executor and reviewer stations could then push, which breaks §1's role split. Rejected.

### Existing libraries and tools

None needed. GitHub rulesets provide the server-side guard, including
`current_user_can_bypass` on repository rulesets.

### Versions

No change.

**Recommendation:** Option A.

### Decisions this brief makes (veto at approval)

- Attestation replaces the reviewer's final approval when it holds. The reviewer still
  approves every step. Any other commit after the last approved step falls back to
  `final-approve`.
- The lift targets the Claude project adapter, because Claude is the planner/closer.
  Vendor-neutral routing belongs to ROADMAP 3.4.
- The approver App gains **Contents: write**. Only `ship` requests it.
- Approver mode requires an App identity and a default-branch ruleset that the approver
  cannot bypass. Single-account projects keep human push and merge.
- **Accepted risk:** credential-bearing code comes from the checkout, as all harness code
  does today. A malicious branch could mint the approver token without `ship`. The bound
  is server-side: the token cannot update the default branch. It can still write other
  branches, tags and releases. Close-out records this in `docs/accepted_risks.md`.
  The owner may add a tag ruleset.

## Review corrections (2026-11-30)

| Finding | Answer |
|---------|--------|
| P1 ruleset check proves nothing about bypass; ambient merge; retargeting | Guard uses `current_user_can_bypass=never` with the approver's token, on push *and* merge; approver mode needs an App identity, so there is no ambient path; retargeting fails server-side; tests cover merge-only config and a retarget |
| P1 permission read from the governed branch | `ship` reads the keys from the server's default branch; credential code from the checkout is an explicit accepted risk, bounded by the guard |
| P1 one-commit invariant | Automatic path requires one parent equal to the last approved head; regression with commit + revert |
| P1 merge not retryable | Phases derived from merged PR and closed tracker; tests for failure before and timeout after acceptance |
| P2 stacked base | Range starts at merge base with the PR's `base.sha`; end-to-end stacked case |
| P2 policy format | No format change: lifts live in a new file; customized-upgrade test |

## Interface (before the implementation)

```
config/config-keys.tsv
  ship.push   project  human|approver  human  who pushes the plan branch with ship
  ship.merge  project  human|approver  human  who merges PRs into non-default bases

config/command-policy-lifts.tsv (new, payload core/preserve)   prefix  lift
  scripts/agentic-flow ship             ship.push=approver
  rtk proxy scripts/agentic-flow ship   ship.push=approver
  rows whose prefix is absent from command-policy.tsv lift nothing; a bad key/value fails

identity_token <root> <role> [--check] [--contents-write]   # approver only

ship_authority <key> -> human|approver
  value of <key> in .agentic-flow/config at the default branch head, read via the API
  and validated against that revision's config/config-keys.tsv; unreadable -> human

ship_guard -> 0 | refuse
  approver identity present; GET repos/<repo>/rulesets (repo level) and each ruleset:
  enforcement=active, target=branch, conditions include ~DEFAULT_BRANCH or
  refs/heads/<default>, rules contain type=update, current_user_can_bypass=="never"

lifecycle, source=final-approval + source=close-out-attestation:
  PR := the single same-repo PR with head=<branch>, base=<brief base>, open or merged
  attest(PR head, base=merge-base(PR base.sha, head)) and parents(head)==[last approved]
    ok -> READY; otherwise NEEDS-REVIEW <reason>, reviewer marker path as today

ship phases: merged PR at head -> done | tracker closed -> pre-merge -> merge | normal
```

## Threat model (one paragraph)

The new trust is a credential that can write contents. The worst case is code landing on
`main` without the human. The approver's own token must see `current_user_can_bypass=never`
on an active Restrict-updates ruleset for the default branch before every push or merge.
So the guarantee is enforced by GitHub, not by the harness. The permission keys are read
from the default branch, so a plan-branch edit cannot enable approver mode. Code from the
checkout can still mint tokens, as it can today; that risk is accepted and bounded by the
ruleset. Non-default branches, tags and releases remain writable by the App, and the
accepted-risk entry records that.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| PR lookup (lifecycle, ship) | `UNVERIFIED` / exit 5 | `NEEDS-REVIEW` / exit 3 | n/a |
| Ruleset reads (guard) | refuse | refuse; a missing `current_user_can_bypass` refuses | n/a |
| Default-branch config read | treat as `human` | treat as `human` | n/a |
| Token mint `--contents-write` | exit 5, no fallback | refuse | n/a |
| HTTPS push | fail; a rerun skips the push when the remote has the head | n/a | as today |
| Approver merge | fail; a rerun finds the merged PR or merges | fail | merge `sha` binds the head; the guard covers the base |

Bounds: listings are capped at 100 and must fit one page. Every `gh`/`curl` call uses
`review_bounded`/`bounded_gh`. A token lives for one `ship` process.

## Out of scope / What NOT to build in this pass

- The controller invoking `ship` (Option B).
- Creating rulesets automatically, or protecting tags.
- Running `clean` after an approver merge.
- Any change to step review or the reviewer's `final-approve`.
- Per-role policy for the Codex or OpenCode interactive adapters.

## Open questions

- None blocking.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures stub `handoff_gh`, `gh`, `curl` and `git push` as the existing ship and lifecycle
tests do. Token-shaped fixtures are built with `printf`.

1. **Extra commit falls back.** The head is the approved steps, a code commit, then the
   close-out commit. Lifecycle prints `NEEDS-REVIEW`; `ship` stops with exit 11.
2. **Net-zero history falls back.** The head is the approved steps, a code commit, its
   revert, and the close-out commit. The final tree equals a valid close-out, and
   lifecycle still prints `NEEDS-REVIEW`.
3. **Ambiguous PR falls back.** No PR, or two same-repo PRs, for the branch. Lifecycle
   prints `NEEDS-REVIEW` without attesting.
4. **One-commit close-out ships unattended.** The head adds one close-out commit to the
   last approved head, CI is green, and there is no final-approval comment. `ship` closes
   the tracker and passes `pre-merge`. A later `--verify-evidence` after the merge still
   reports `READY`.
5. **Stacked base attests.** The brief's base `phase-x` has commits absent from `main`,
   and the PR's `base.sha` is `phase-x`'s tip. Scenario 4 holds.
6. **Defaults change nothing.** With both keys unset, all four rendered adapters are
   byte-identical to the pre-change render.
7. **Lift reaches only the planner's adapter.** With `ship.push=approver`, only
   `.claude/settings.json` loses the two `ship` denies. A lifts row with an unknown key or
   value fails to load. `config unset` restores the default render.
8. **Customized upgrade.** An adopter whose three-column `command-policy.tsv` has an extra
   deny row upgrades. The table is preserved, the lifts file arrives, and render and
   doctor pass with the custom row present in every adapter.
9. **Branch edits grant nothing.** The plan branch sets `ship.push=approver`, and the
   default branch says `human`. `ship` uses human mode and makes no mint.
10. **Guard refuses.** Each of these refuses before any push or merge: no approver
    identity; no ruleset; a ruleset in `evaluate`; no `update` rule; and
    `current_user_can_bypass` set to `always`, `pull_requests_only`, `exempt` or absent.
    This applies with `ship.push=approver`, and with `ship.merge=approver` alone.
11. **Push hygiene.** The plan branch equals the default branch: refused. During an
    approver push, `git` argv and `git config --list` hold no token, and no file does.
    Mints without `--contents-write` request today's exact set.
12. **Merge routing and retargeting.** With base `phase-x`, `ship` merges with the head
    `sha`. With base `main`, or with `ship.merge=human`, it prints the human line. If the
    stub retargets the PR to `main` after the guard, the server refuses the merge. `ship`
    reports it, prints the human line, and claims no merge.
13. **Merge resumes.** If the merge fails before acceptance, a rerun with the tracker closed
    runs `pre-merge` and merges. If the merge times out after acceptance, a rerun finds the
    merged PR at the head and exits 0 without merging again.
14. **Setup.** `setup` prompts for both keys. A change runs `config set`, re-renders the
    policy, and says the value takes effect once it is on the default branch.

## Invariants

- `git push`, `gh pr merge` and `token` stay denied in every adapter; station profiles
  carry the full policy.
- No approver push or merge happens without the guard passing, just before it, on the
  same token.
- Attestation never accepts what it cannot prove; the reviewer path applies otherwise.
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
default-branch ruleset and confirms the probe in ADOPTION refuses the approver. The keys
are set through `setup` and merged to `main`. Claude then ships the next plan: it pushes,
the tracker closes after green CI without a reviewer comment, and the human merges.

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

## s-1 — Attest a one-commit close-out head without a reviewer comment
**Why first:** it removes the reviewer wait for every plan and needs no new permission.

**Approach:**
- **`lifecycle-status.sh`:** for `source=final-approval` with
  `source=close-out-attestation`, resolve the PR with one bounded listing for the brief's
  branch and base, keeping same-repo open or merged PRs. Exactly one must remain. Attest
  its head; on failure print `NEEDS-REVIEW <reason>` and fall through to the comment path.
- **`close-out-attestation.sh`:** take the attestation base revision from the caller. The
  automatic path passes `merge-base(<PR base.sha>, head)`. If `base.sha` is not local, the
  result is `UNVERIFIED` with a fetch hint. Also on that path, require
  `git rev-list --parents -n 1 head` to be `head <last approved head>`. The `url=` path keeps
  its `main` base and aggregate rule, so historical done docs re-verify unchanged.
- **Docs:** METHODOLOGY.md close-out step 3 and the Status close-out bullet in
  `docs/templates/feature-analysis.md` and `security-review.md`. The reviewer runs
  `final-approve` only when `ship` reports that attestation failed.

**Test:** scenarios 1-5 in `scripts/tests/lifecycle.sh` and the controller `ship` tag.

**DoD:** a one-commit close-out head with green CI reaches `READY` with no comment, also
when stacked. Other heads behave as today.
**Verify:** `make test-one F=lifecycle`
**Risks:**
- After a merge, the base branch moves; use the merged PR's recorded `base.sha`.
**Red-first:** none
**Commit:** `Attest one-commit close-out heads without a reviewer comment`

---

## s-2 — Add the shipping permission keys and lift them in the planner's policy
**Why second:** the permissions must exist before any credential uses them.

**Approach:**
- **`config/config-keys.tsv`:** add `ship.push` and `ship.merge`.
- **`config/command-policy-lifts.tsv`:** new data file as in the Interface. Add it to
  `config/payload.tsv` as `core`, `preserve`, `export`.
- **`command-policy.sh`:** a lifts loader validates each row's key, tier `project`, and
  value, and ignores prefixes absent from the policy. `command_policy_load` and the TSV
  are unchanged.
- **`render-command-policy.sh`:** for `.claude/settings.json` only, drop rows lifted by the
  checkout's effective config, and add them to the `retired` set so they toggle cleanly.
  `command_policy_profile claude` uses the same set.
- **`config.sh`:** after `config set|unset` of a key named by a lift, run the renderer.
- **`setup.sh`:** add a "Shipping permissions" prompt over `ship.*` after plan defaults. It
  states that values take effect from the default branch.
- **Docs:** CLAUDE.md and AGENTS.md station paragraphs and `templates/harness/` twins.
  Add METHODOLOGY.md §8 on lifts.

**Test:** scenarios 6-8 and 14 in `hooks` and `upgrade`.

**DoD:** defaults render byte-identically. A customized adopter upgrades cleanly. With
`ship.push=approver`, only Claude's project adapter loses the two `ship` denies.
**Verify:** `make test-one F=hooks`
**Risks:**
- The rendered lift is convenience, not authority; s-3 must not read it.
**Red-first:** none
**Commit:** `Add shipping permission keys and lift them for the planner's adapter`

---

## s-3 — Push the plan branch as the approver behind the default-branch guard
**Why third:** it needs s-2's keys and s-1's unattended finish.

**Approach:**
- **`identity.sh`:** add `--contents-write` for the `approver` role only, requesting and
  validating the same set with `contents:"write"`.
- **`ship.sh`:** add `ship_authority` and `ship_guard` as in the Interface. Read the
  default branch name and the config bytes via the API. With `ship.push=approver`:
  - refuse when there is no approver identity, or when the branch is the default branch;
  - run `ship_guard`;
  - mint with `--contents-write`, then push `SHIP_HEAD` to the branch over HTTPS, with
    `-c credential.helper=` and a `GIT_ASKPASS` helper that reads the token from an
    inherited descriptor.

  Otherwise push exactly as today.
- **Docs:** ADOPTION.md "GitHub App role identities": Contents: write for the approver; the
  default-branch ruleset (Restrict updates; bypass only repository admins, pull-request
  mode; never the App). Add a safe probe: an identical ruleset on a scratch branch, where
  the approver's merge of a scratch PR must be refused. METHODOLOGY.md §1 and §6.

**Test:** scenarios 9-11 under the controller `ship` tag.

**DoD:** approver pushes happen only after the guard passes on the same token. Otherwise
`ship` refuses with a named reason, or behaves as today.
**Verify:** `make test-one F=controller S=ship`
**Risks:**
- User Git config may add credential helpers; clear them for this one command.
**Red-first:** none
**Commit:** `Push the plan branch as the approver behind the default-branch guard`

---

## s-4 — Merge non-default bases as the approver, resumably
**Why last:** it runs after `pre-merge` and reuses s-3's guard.

**Approach:**
- **`ship.sh` `ship_pr`:** list open and merged PRs for the branch. A merged PR whose head
  is `SHIP_HEAD` and whose base is `SHIP_BASE` means done: print it and the `clean`
  command, exit 0. More than one candidate is an error.
- **`ship_run`:** if the tracker journal is `closed`, skip prep, the close-out loop and
  `finish`, and run `ship_lifecycle pre-merge`. Then, in all cases, if `ship.merge=approver`
  and the PR's freshly read base is not the default branch, run `ship_guard`. Merge through
  the REST merge endpoint with `sha=SHIP_HEAD`, using a `--contents-write` token. On
  refusal or error, report it and print the human merge line. Otherwise print today's
  human merge line.
- **Docs:** CLAUDE.md, AGENTS.md and their templates say the approver pushes and merges
  non-default bases when configured, and the human merges the default branch. Update
  METHODOLOGY.md §1's Human row. Add a CHANGELOG entry and the accepted-risk entry text
  for close-out.

**Test:** scenarios 10 (merge-only), 12 and 13 under the controller `ship` tag.

**DoD:** a stacked plan's PR is merged by `ship` when configured, and a rerun is safe at
every phase. A default-branch PR is never merged by `ship`.
**Verify:** `make test-one F=controller S=ship`
**Risks:**
- A timeout can hide a completed merge; only the merged-PR lookup decides.
**Red-first:** none
**Commit:** `Merge non-default bases as the approver and resume after close-out`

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
