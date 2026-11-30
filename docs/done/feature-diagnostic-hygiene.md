<!-- TRIAGE (first pass · 2026-11-29) -->
> **Type:** Feature · **Status:** ✅ Done
> **Assurance:** Standard
> Phase 5 of `product-harness-configurability.md` (area I, part 1). The repo is public, and
> the controller's diagnostic footer posts absolute checkout paths: the #239 escalation did
> on 2026-11-28. This makes the footer pathless, gives escalations and holds next steps
> that work as pasted, and bounds the note. The scope is footer-only by owner decision
> (2026-11-30). Draft 7 answers the round-6 review. Next: owner approval, then
> `plan-to-issues`.

# Feature — Diagnostic hygiene for forge comments

## Tracker
- [x] d-1 — #243; approved=a6948eb9627fa9eafcf0670bc894145a72ec4762; submissions=a6948eb9627fa9eafcf0670bc894145a72ec4762
---

# Part A — Analysis

## Goal

The footer the controller appends to every hold and escalation must not contain any host
path. It must give the approver a next step that works as pasted, from that workflow
state and with the entry point adopters have (`scripts/agentic-flow`). The note must stay
within its byte budget. The repository is public (`gh repo view` → `PUBLIC`). Stored
decisions, replay, markers and station packets must not change.

## Current state

- **One formatter.** `diagnostic_note` (`scripts/lib/ledger.pl:420-487`) builds the note for
  every `controller_hold` (`controller.sh:216-219`, about 20 call sites). It also builds the
  note for the escalation decision body: an ask or the bounce cap (`controller.sh:579-582`).
- **The footer leaks.** `:436,450,456` collect absolute ledger, verify-record and tail paths,
  and `:471` prints them as `Ledger: …`. Both absolute paths in the #239 escalation came from
  this footer.
- **The `Retry:` line is wrong in three ways.**
  - Escalations get `--body-file '<common>/…/decision.md'`, which is the controller's
    own stored comment (`store_body`, `:489-500`).
  - Non-infrastructure holds get `resume`, which is legal only from `escalated`.
  - Station-infrastructure holds get `--hold-id <hold-id>`, which Bash parses as a
    redirection.
- **The hold ID exists only at posting.** `andon.sh:107-116` assigns `<plan>/hold/<n>`
  after the note has been built. It then renders the hold comment with the facts line
  `Issue: #N · Reason: R` (`:131-133`). `handoff <issue> hold-clear --as approver --hold-id <id>`
  needs only that issue and ID. `status` does print a clear command, but it reads
  clone-local caches, omits holds when the cache is absent or inconsistent, and prints
  bare `agentic-flow` (`status.jq:150`).
- **The budget does not bound the note.** `:472-484` give every section an equal share
  but always emit every section and its title. A long warnings line can push the
  remainder below zero (`:475-476`). The round-4 review reproduced a 5,338-byte note
  with 100 failing commands and no warnings.
- **Decisions are hashed whole.** The controller stores and hashes the complete rendered
  decision (`controller.sh:598-601`). A new footer therefore changes *newly generated*
  decision bytes. Stored decisions replay byte for byte (`handoff.sh:126-133`).
- **Per-run files live under `ledger/runs/`.** `store_tails` (`:391`), `store_body` (`:492`).

## Proposed approach

### Option A — Pathless footer, clear command at hold rendering, bounded note (recommended)

- **Footer:** names only identifiers and the fixed local layout.
- **Escalation footer:** gives `resume … --body-file answer.md`.
- **Hold footer:** says to resolve the cause, then run the clear command shown in the
  comment. `andon.sh` adds that command on its own line, with the real hold ID, when it
  renders the hold. That is the only place the ID exists, and it needs no cache.
- **One context per stop:** the controller picks `hold` or `escalation` before it formats
  the note, and formats it once. An ask outside `executing` or `reviewing` passes the
  station's question, not a prebuilt escalation note, to `controller_hold`.
- **Budget:** reserves the footer first. Sections are kept in formatter order while they
  fit, and an omission line counts the rest.

- Pros: every next step is exact and works from any checkout. It doesn't touch `redact`,
  tails, stored decisions, replay or packets.
- Cons: every hold comment, including holds that humans open, gains a two-line clear
  block. It is not a marker, so no parser reads it.

### Option B — Point holds at `status` (draft 4)

- Why not: it depends on a clone-local cache, can omit the hold, and prints the wrong
  entry point for adopters.

### Existing libraries and tools

None needed.

**Versions:** no change.

**Recommendation:** Option A.

## Interface (before the implementation)

```
ledger.pl  diagnostic <plan> <run> <issue> <cause-file> <records-file> <hold|escalation>
           (a sixth, required argument; any other value fails, and nothing is printed)
controller.sh  controller_diagnostic <issue> <run> <cause-file> <hold|escalation>
           controller_hold passes "hold"; the decision path (:579-585) decides first:
             ask in executing/reviewing, or the bounce cap -> one "escalation" note
             ask in any other state -> controller_hold with the question (decision-cause)
               as its note, so the only note built is the "hold" one

footer, both contexts:
  Local evidence: ledger/<plan>.jsonl and ledger/runs/<run path>/ under the Git common dir's agentic-flow/
  (with a verify record, also: verify/<sha>.json)
footer, escalation:
  Next: write your decision to answer.md, then run:
  scripts/agentic-flow handoff <issue> resume --as approver --body-file answer.md
footer, hold:
  Next: resolve the cause above, then run the clear command below.

andon.sh hold rendering (every hold), after the note, as two lines of their own:
  To clear this hold, run:
  scripts/agentic-flow handoff <issue> hold-clear --as approver --hold-id <id>
  (the facts line `Issue: #N · Reason: R` is unchanged)

budget (3,200 bytes in all):
  1. reserve the footer, then the header (cause already clipped to 300 bytes)
  2. warnings line: clipped to at most 300 bytes, and to what remains
  3. reserve the omission line: "[N more sections omitted; see local evidence]"
  4. sections in formatter order (launch stderr, failing commands, verifier output,
     events.tail, stderr.tail): a section is kept while its title plus a minimum
     excerpt of 64 bytes fits; kept sections share the remainder equally after their
     titles; each excerpt keeps its last lines within its share and its existing line
     cap; the source's last line is always kept, and when it alone exceeds the share
     it is truncated from its start to fit, behind a leading "…"
  5. any section that does not fit is omitted and counted on the omission line
```

## Threat model (one paragraph)

The untrusted actor is any reader of a public repository's issues. The data is
low-sensitivity identifying text, such as a username inside a home path. This change adds
no trust boundary and removes text. Its own risk is misleading the approver or breaking
replay. So each next step is executed in tests from the workflow state it names, and
stored decisions and replay are pinned byte for byte.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| `diagnostic` with a missing or unknown context | n/a | Fails and prints nothing. The caller returns its existing exit 5, and nothing posts | n/a |
| Header plus footer alone exceed the budget | n/a | Cannot happen: the cause is capped at 300 bytes, and the header and footer have fixed fields. The formatter fails rather than emit more than 3,200 bytes | n/a |

Bounds: a note of at most 3,200 bytes, and at most one omission line.

## Accepted risks (owner, 2026-11-30; recorded in `docs/accepted_risks.md` at close-out)

1. **Free-text diagnostic sections** can carry host paths: the clipped cause, command and
   verifier output, launch stderr, and station `events.tail` and `stderr.tail`.
2. **Station-authored text** is posted as written: the summary, ask, Evidence bullets and
   base64 `findings-json`.
3. **Pre-upgrade replay.** A decision stored before the upgrade, and interrupted before its
   post, replays its stored bytes unchanged, including the old footer.

**Audit limits.** `scripts/publish-scan.sh --surface github` matches raw comment text
against `config/publish-scan.tsv`: standard home paths, standard temp paths and `.local`
hostnames. It does not decode `findings-json`. It does not know custom roots, such as a
repository outside the home directory, `AGENTIC_WORKTREE_ROOT`, or a custom `TMPDIR`.

## Out of scope / What NOT to build in this pass

- Free-text concealment (`docs/backlog/feature-diagnostic-concealment.md`, on demand).
- `repo.visibility`, the standing scan and `publish prepare` (backlog).
- Changes to `status`, its cache or its command text.
- Editing comments already posted (see Open questions).

## Open questions

- *Decided 2026-11-29 (owner):* always-on, with no visibility modes. The host fingerprint
  (`host=`, 12 hex) stays as a required, pseudonymous field.
- *Decided 2026-11-30 (owner):* footer-only scope. The three accepted risks above are
  accepted with the audit limits as stated.
- Clean up comments already posted? The #239 escalation and any controller notes since
  the 2026-11-23 scan carry footer paths. `scripts/publish-scan.sh --surface github` lists
  the standard-pattern ones. GitHub keeps edit history.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures put the repository and the ledger under a home-like path. That path is built with
`printf`. The executable scenarios (3 and 4) run in the controller recovery scenario's
stubbed-forge fixture (`scripts/tests/controller.sh:3021` onward, where only `handoff_gh`
is stubbed), and read the comment body passed to the stub.

1. **Unknown context.** Running `ledger_backend diagnostic` with no context, or with
   `retry`, exits non-zero and prints nothing.
2. **Bounded note.** Each of these yields a note of at most 3,200 bytes, ending with the
   complete footer:
   - 100 failing commands and no warnings;
   - 102 maximal warnings plus full sections.

   When sections are dropped, the omission line gives the right count. Kept sections
   appear in formatter order.
3. **Escalation next step works.** When a station asks while executing, the posted
   escalation has a footer with no host path and no `decision.md`. Write `answer.md`, then
   run the footer's command line exactly as posted, with the fixture's
   `scripts/agentic-flow`. It must pass `bash -n` and succeed. The step returns to its
   recorded return state with `answer.md`'s text as the decision.
4. **Hold next step works.** These holds are posted:
   - a station-infrastructure hold;
   - an `unexplained-worktree-changes` hold;
   - an ask outside `executing` or `reviewing`, whose hold note is the station's question
     (`controller.sh:582-585`).

   Assertions are scoped to the generated instructions: the diagnostic footer and the
   clear block. Diagnostic excerpts may legitimately contain any text. For each hold:
   - the footer is the hold footer, with one `Next:` line;
   - the footer and clear block contain no `resume`, no host path, no `decision.md`, and
     no `<` or `>`;
   - the clear block's command line is exactly
     `scripts/agentic-flow handoff <issue> hold-clear --as approver --hold-id <id>`, with the
     ID from the comment's hold marker;
   - the hold marker line is byte-identical to a pre-change render;
   - for the wrapped ask, the cause contains no nested diagnostic (no second footer and
     no `Local evidence:` line).

   The test extracts that exact command line from the posted body and runs it under
   `bash`. The hold clears.
5. **Layout hint.** Both footers name `ledger/<plan>.jsonl` and `ledger/runs/<run path>/`
   with the real identifiers. A plan ID such as `release.local` appears unchanged.
6. **What must not move.**
   - Replaying a decision stored before the change posts its stored bytes, and
     `body_sha256` is unchanged.
   - In a newly generated decision, the transition, review and run markers and the packet
     fields that the next station decodes equal those of the pre-change render.
   - The header is unchanged, except a wrapped-ask hold's cause, which is now the
     question instead of a nested diagnostic.
   - Excerpts may be shorter under the new budget, but:
     - kept sections stay in formatter order;
     - each excerpt is within its line cap;
     - each excerpt ends with its source's last line. When that line alone exceeds the
       section's share, it is kept truncated from its start to fit, marked with a
       leading `…`, so the line's end is kept.
   - A test feeds a single source line longer than the whole 3,200-byte budget. The note
     still fits, and the excerpt is that line's truncated end.

## Invariants

- Only the footer, the budget, the `diagnostic` context argument, the wrapped-ask hold
  note and the hold clear block change. `redact`, `comment-redact`, `output_tail`, tails, stored decisions, replay,
  markers and packets do not.
- Every generated command sits on a line of its own, can be pasted as written, and
  contains no `<` or `>`. A generated footer has exactly one `Next:` line, and a stop has
  exactly one generated footer.
- A note never exceeds 3,200 bytes, and its footer is never cut.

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
hold or escalation on this repo shows a pathless footer, and a hold shows its Clear line.

## Verification commands
```bash
make check
make test-one F=controller S=ledger,launch,recovery
make test
```

---

## D-1 — Make the diagnostic footer pathless, give each stop a working next step, and bound the note
**Why first:** it is the only step. The footer leak recurs on every controller hold or
escalation, its `Retry:` line misleads the approver, and notes can exceed their budget.

**Approach:**
- **`ledger.pl`:**
  - **Context argument:** give `diagnostic` and `diagnostic_note` the required context
    argument.
  - **Footer:** replace the path list (`:436,450,456`) and `Retry:` construction
    (`:461-471`) with the Interface footers.
  - **Budget:** replace the share computation (`:472-484`) with the five budget rules,
    and fail rather than print more than 3,200 bytes.
- **`controller.sh`:** pass the context: `hold` from `controller_hold`. In the decision
  path (`:579-585`), decide hold or escalation first. Build the escalation note only for
  an escalation. For an ask outside `executing` or `reviewing`, pass the contents of
  `$CT_TMP/decision-cause` (`"$(cat "$CT_TMP/decision-cause")"`) as `controller_hold`'s note
  argument, instead of a prebuilt note.
- **`andon.sh`:** after the hold note (`:129-133`), render the two-line clear block, with
  the command alone on its line, using `$issue` and `$id`.
- **Leave alone:** `redact`, `output_tail`, `store_*`, `handoff.sh`, `journal-comment.sh`,
  `status` and replay.

**Test:** Cover scenarios 1, 2 and 5 in the controller `ledger` scenario, next to the
existing diagnostic assertions (`:2379`, `:2533`, `:2567-2579`). Cover 3, 4 and 6 in the
`recovery` scenario's stubbed-forge fixtures. Update the `launch` scenario's assertions on
the old footer (`:2379` expects `'hold-clear --as approver'`, and its `handoff_transaction`
stub is at `:2358`). Order the failure paths first. Add each new `fail` message to
`scripts/tests/assertion-additions.txt`.

**DoD:** Hold and escalation footers contain no host path. Each posted stop has exactly
one applicable `Next:` line. The escalation command and the hold clear command each sit
on their own line and work as pasted from their workflow state.
Every note is at most 3,200 bytes, with its footer intact and an accurate omission count.
Stored decisions replay unchanged. Markers and packet fields of new decisions are
unchanged. `make test-one F=controller S=ledger,launch,recovery` and `make check` pass.
**Verify:** `make test-one F=controller S=ledger,launch,recovery`
**Risks:**
- Holds that humans open also gain the clear block. Check that no reader parses hold
  bodies outside marker lines. Today only marker lines are parsed (`andon.sh:29-30`,
  `journal_marker_line`).
- If `journal_summary` reflows or clips the hold note, render the clear block outside
  it, so the command line survives intact.
**Red-first:** `scripts/self-test.sh --only controller --scenario ledger,launch,recovery` — scripts/self-test.sh scripts/tests/controller.sh
**Commit:** `Make the diagnostic footer pathless, give each stop a working next step, and bound the note`

---

## Status / Implementation status
- **Evidence schema:** v2
- **Tracking issue:** url=https://github.com/wabkebab/agentic-flow/issues/243
- **Approval:** status=approved; by=wabkebab; at=2026-11-30; rev=94bf69f50573705f74d7f6e2141591ed81f3b56b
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
