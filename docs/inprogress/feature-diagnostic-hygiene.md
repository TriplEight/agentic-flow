<!-- TRIAGE (first pass · 2026-11-29) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Standard
> Phase 5 of `product-harness-configurability.md` (area I, part 1). The repo is public, and
> the controller's diagnostic footer posts absolute checkout paths: the #239 escalation did
> on 2026-11-28. This makes the footer pathless and gives holds and escalations next-step
> lines that actually work. Draft 4 is footer-only by owner decision (2026-11-30), after
> three review rounds on free-text concealment. Free-text concealment moves to the
> backlog. Next: owner approval, then `plan-to-issues`.

# Feature — Diagnostic hygiene for forge comments

## Tracker
- [ ] D-1 Make the diagnostic footer pathless and correct for holds and escalations — open

---

# Part A — Analysis

## Goal

The footer the controller appends to every hold and escalation must not contain any host
path. It must tell the approver a next step that works from that workflow state. The
repository is public (`gh repo view` → `PUBLIC`), so these comments are world-readable.
Markers, replay, recovery and station packets must not change.

## Current state

- **One formatter.** `diagnostic_note` (`scripts/lib/ledger.pl:420-487`) builds the note for
  every `controller_hold` (`controller.sh:216-219`, about 20 call sites for every hold
  reason). It also builds the note for the escalation decision body: an ask or the bounce
  cap (`controller.sh:579-582`).
- **The footer leaks.** `:436,450,456` collect absolute ledger, verify-record and tail paths,
  and `:471` prints them as `Ledger: …`. Both absolute paths in the #239 escalation came from
  this footer.
- **The footer's `Retry:` line is wrong in three ways.**
  - Escalations get `--body-file '<common>/…/decision.md'` (`:461-468`). That file is the
    controller's own stored comment (`store_body`, `:489-500`), not an answer.
  - Every non-infrastructure hold also gets `handoff … resume`. But `resume` is legal only
    from `escalated`, and a hold does not move the step there.
  - Station-infrastructure holds get `--hold-id <hold-id>`, which Bash parses as a
    redirection. The hold ID is assigned only when the hold posts, after the note is built
    (`controller.sh:218-219`).
- **Status already knows the clear command.** `agentic-flow status <plan-id>` prints each
  open hold's `agentic-flow hold clear <doc> <hold-id>` line (roadmap area E).
- **The byte budget can overflow.** `:472-476` let a long warnings line push the remainder
  below zero, and section titles are not counted. The footer can then lose its room.
- **Per-run files live under `ledger/runs/`.** `store_tails` (`:391`) and `store_body` (`:492`)
  write to `<common>/agentic-flow/ledger/runs/<plan>/<issue>/…`.

## Proposed approach

### Option A — Footer-only (recommended; owner decision 2026-11-30)

- **No paths:** the footer names the plan ID, the run path and the fixed local layout. It
  prints no host path.
- **Two footers:** `diagnostic_note` takes its context, `hold` or `escalation`, from its
  caller.
  - An escalation footer gives a pasteable `resume … --body-file answer.md`.
  - A hold footer points to `agentic-flow status <plan-id>`, which prints the clear command
    with the real hold ID.
- **Budget:** fixed so the footer always fits.

- Pros: removes the leak that actually happened. It touches no shared helper, so holds,
  stored tails, retry packets, rendered comments and replay are untouched by construction.
- Cons: free-text sections (cause, command and verifier output, station tails) can still
  carry host paths. That is an accepted risk below.

### Option B — Footer plus free-text concealment (drafts 1-3)

- Why not now: three review rounds found that concealment reaches shared paths. Those
  include hold re-redaction of the assembled note, stored verifier tails that feed retry
  packets, and seek-window suffixes. It moves to the backlog with those constraints
  recorded.

### Existing libraries and tools

None needed.

**Versions:** no change.

**Recommendation:** Option A.

## Interface (before the implementation)

```
ledger.pl  diagnostic <plan> <run> <issue> <cause-file> <records-file> <hold|escalation>
           (a sixth, required argument; any other value fails)
controller.sh  controller_diagnostic <issue> <run> <cause-file> <hold|escalation>
           controller_hold passes "hold"; the decision path (:582) passes "escalation"

footer, both contexts (no host path, plan and run are identifiers):
  Local evidence: ledger/<plan>.jsonl and ledger/runs/<run path>/ under <git common dir>/agentic-flow/
  (with a verify record: also verify/<sha>.json)
footer, escalation:
  Next: write your decision to answer.md, then run:
  scripts/agentic-flow handoff <issue> resume --as approver --body-file answer.md
footer, hold:
  Next: resolve the cause above, then run scripts/agentic-flow status <plan>;
  it prints the hold clear command for this hold.

budget: header + footer + warnings line + every section title + section bodies <= 3,200 bytes;
        the warnings line is clipped to what remains; the footer is never cut
```

## Threat model (one paragraph)

The untrusted actor is any reader of a public repository's issues. The data is
low-sensitivity identifying text: a username inside a home path, a directory layout. This
change adds no trust boundary and only removes text. Its own risk is breaking the
diagnostic contract or misleading the approver. So it changes only the footer and the
budget, and each footer is tested against the workflow state it names.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| `diagnostic` with a missing or unknown context | n/a | Fails. The caller returns its existing exit 5, and nothing posts | n/a |

Bounds: unchanged, a 3,200-byte note.

## Accepted risks (owner, 2026-11-30; recorded in `docs/accepted_risks.md` at close-out)

1. **Free-text diagnostic sections** can carry host paths: the clipped cause, command and
   verifier output, launch stderr, and station `events.tail` and `stderr.tail`.
2. **Station-authored text** is posted as written: the summary, ask, Evidence bullets and
   base64 `findings-json`.
3. **Pre-upgrade replay.** A decision stored before the upgrade, and interrupted before its
   post, replays its stored bytes unchanged.

**Audit limits.** `scripts/publish-scan.sh --surface github` matches raw comment text
against `config/publish-scan.tsv`: standard home paths, standard temp paths and `.local`
hostnames. It does not decode `findings-json`. It does not know custom roots, such as a
repository outside the home directory, `AGENTIC_WORKTREE_ROOT`, or a custom `TMPDIR`.
Findings in those places are not detected.

## Out of scope / What NOT to build in this pass

- Free-text concealment. This is `docs/backlog/feature-diagnostic-concealment.md`, on
  demand. The design constraints learned in drafts 1-3 go in the roadmap entry.
- `repo.visibility`, the standing scan and `publish prepare` (backlog).
- Editing comments already posted (see Open questions).
- Any change to markers, rendered comments, stored decisions, tails or packets.

## Open questions

- *Decided 2026-11-29 (owner):* always-on, with no visibility modes. The host
  fingerprint (`host=`, 12 hex) stays as a required, pseudonymous field.
- *Decided 2026-11-30 (owner):* footer-only scope. The three accepted risks above are
  accepted with the audit limits as stated. This replaces the 2026-11-29 acceptance of
  root tokens in station text, which no longer applies.
- Clean up comments already posted? The #239 escalation and any controller notes since
  the 2026-11-23 scan carry footer paths. `scripts/publish-scan.sh --surface github` lists
  the standard-pattern ones. GitHub keeps edit history.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures put the repository and the ledger under a home-like path. That path is built with
`printf`. Assertions read the comment captured by the mock forge.

1. **Unknown context.** Running `ledger_backend diagnostic` with no context, or with
   `retry`, exits non-zero and prints nothing.
2. **Oversized diagnostic.** Given 102 maximal warnings and full sections, the note is at
   most 3,200 bytes. Its footer is complete and is the last text.
3. **Escalation footer applies.** When a station asks while executing, the posted
   escalation footer has no host path and no `decision.md`. Write `answer.md` in the
   fixture, then run the footer's command line exactly as posted. It must pass `bash -n`
   and succeed. The step returns to its recorded return state, with `answer.md`'s text as
   the decision.
4. **Hold footer applies.** For a station-infrastructure hold and an
   `unexplained-worktree-changes` hold, the posted footer has no host path, no `resume`
   and no `<`. Running `scripts/agentic-flow status <plan>` as written prints
   `hold clear <doc> <id>` with the posted hold's ID. Running that line clears the hold.
5. **Layout hint.** Both footers name `ledger/<plan>.jsonl` and `ledger/runs/<run path>/`
   with the real plan ID and run path. A plan ID such as `release.local` appears
   unchanged.
6. **Nothing else moves.** The diagnostic header, sections, markers, stored decision bytes
   and packet fields are byte-identical to the pre-change render for the same fixture.
   Only the footer differs.

## Invariants

- Only the footer text and the budget arithmetic change. `redact`, `comment-redact`,
  `output_tail`, tails, stored decisions, replay, rendered comments and packets are
  unchanged.
- No footer line contains `<` or `>` outside the `<git common dir>` description line.
  Every command line can be pasted as written.
- The note is at most 3,200 bytes, and the footer is never cut.

```agentic-flow-plan
format: 2
id: diagnostic-hygiene
profile: standard
branch: configurability-phase-5
steps: d-1
policy: review.max_bounces=2 review.block_at=medium andon.station-infrastructure=hold
```

## Branch
Base: `main`. Branch `configurability-phase-5`. One commit, closing the work issue via
`Fixes #N`.

## Definition of done (whole brief)
The D-1 DoD is met, and `make check` and `make test` pass. Manually, the next controller
hold or escalation on this repo shows a pathless footer with the matching next step.

## Verification commands
```bash
make check
make test-one F=controller S=ledger
make test
```

---

## D-1 — Make the diagnostic footer pathless and correct for holds and escalations
**Why first:** it is the only step. The footer leak recurs on every controller hold or
escalation, and its `Retry:` line misleads the approver.

**Approach:**
- **Context argument:** in `scripts/lib/ledger.pl`, give the `diagnostic` command and
  `diagnostic_note` a required sixth argument, `hold` or `escalation`.
- **Footer:** replace the path list (`:436,450,456`) and the `Retry:` construction
  (`:461-471`) with the Interface's footers. Use only the plan ID, the run path, the
  verify-record SHA and the fixed layout words.
- **Budget:** count every part of the note, and clip the warnings line to what remains.
  Never cut the footer.
- **Callers:** in `scripts/lib/controller.sh`, give `controller_diagnostic` the context
  argument. `controller_hold` passes `hold`, and the decision path (`:582`) passes
  `escalation`.
- **Leave alone:** `redact`, `comment-redact`, `output_tail`, `store_*`, `handoff.sh`,
  `journal-comment.sh` and replay.

**Test:** Extend the controller `ledger` scenario in `scripts/tests/controller.sh`, near the
diagnostic assertions (`:2379`, `:2533`, `:2567-2579`). Capture posted bodies with the mock
`--body-file` hook (`:2358`). Cover acceptance scenarios 1-6 in order, failure paths
first. Run the footer commands against the fixture's own handoff and status. Add each new
`fail` message to `scripts/tests/assertion-additions.txt`. Update assertions that expect the
old `Ledger:` or `Retry:` text, including `'hold-clear --as approver'` at `:2379`.

**DoD:** Hold and escalation footers contain no host path. Each footer's command works
as pasted from its workflow state. The note stays within 3,200 bytes with the footer
intact. Nothing outside the footer and the budget changes.
`make test-one F=controller S=ledger` and `make check` pass.
**Verify:** `make test-one F=controller S=ledger`
**Risks:**
- An ask outside `executing` or `reviewing` builds an escalation note and then a hold
  (`controller.sh:582-585`). The hold wraps the first note as its cause, clipped to 300
  bytes. The posted footer must be the hold's. Scenario 4 covers a hold, and the executor
  should assert this path too.
- `status` must run where the fixture's ledger and journal are readable. Use the
  fixture's own invocation, not a real forge.
**Red-first:** `scripts/self-test.sh --only controller --scenario ledger` — scripts/self-test.sh scripts/tests/controller.sh
**Commit:** `Make the diagnostic footer pathless and correct for holds and escalations`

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
