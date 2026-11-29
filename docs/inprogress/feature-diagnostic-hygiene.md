<!-- TRIAGE (first pass · 2026-11-29) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Standard
> Phase 5 of `product-harness-configurability.md` (area I, part 1). The repo is public, and
> controller comments still post absolute checkout paths: the #239 escalation did on
> 2026-11-28. This conceals the controller host's real roots in every comment the
> controller posts, including replayed ones, always, with no visibility mode. Draft 2
> answers the five findings of the draft-1 review. The owner settled its three decisions on
> 2026-11-29. Next: owner approval, then `plan-to-issues`.

# Feature — Diagnostic hygiene for forge comments

## Tracker
- [ ] D-1 Conceal host roots in controller comments and fix the diagnostic footer — open

---

# Part A — Analysis

## Goal

A comment the controller posts must not contain the host's repository path, home
directory, temp directory or fully qualified hostname. This matters now because the
repository is public (`gh repo view` → `PUBLIC`), so every hold and escalation is
world-readable. Replay, recovery and the journal markers must keep working exactly as
before.

## Current state

- **Diagnostics are built in one place.** `diagnostic_note` (`scripts/lib/ledger.pl:420-487`)
  formats every controller hold and escalation note.
- **Its footer prints absolute paths.** `ledger.pl:436,450,456` collect the ledger,
  verify-record and tail paths, and `:471` prints them as `Ledger: …`.
- **The `Retry:` line names the wrong file.** `:461-468` print `--body-file
  '<common>/…/decision.md'`. That file is the controller's own stored outgoing comment
  (`store_body`, `:489-500`), not an approver's answer. Passing it to `handoff resume`
  posts the controller's comment back as the decision.
- **Redaction covers provider keys only.** `redact` (`:371-376`) replaces
  `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` values. Every diagnostic site already calls
  it *before* clipping: the cause at `:428`, section text at `:447,449`, section titles
  at `:480`, local tails at `:384`, and hold notes through `comment-redact` (`:723`,
  `andon.sh:130`).
- **The byte budget can overflow.** `:472-475` reserve 3,200 bytes for header and footer.
  But a long warnings line is allowed to push the remainder below zero (`:475`), and
  section titles are not counted.
- **The posted decision is more than the diagnostic.** `controller.sh:572-603` renders
  the full comment through `handoff_render` → `journal_render`. That comment holds the
  markers, the station's result summary, the diagnostic, and the station warnings a
  second time (`decision-warnings`, `:573`). The controller hashes it, records
  `body_sha256`, and stores it as `decision.md`.
- **Replay posts stored bytes.** After an interruption, `handoff_post` (`handoff.sh:121-143`)
  checks the stored body's first-line transition marker against the CAS position and posts
  the file unchanged (`file=$6`). A decision stored before an upgrade would still post its
  paths.
- **The run marker is already safe.** `host=` is a 12-hex truncated SHA-256, and the
  foreign-controller check (`andon.sh:215`) needs it.

## Proposed approach

### Option A — Conceal literal roots, before clipping and at the posting boundary (recommended)

Extend `redact` to replace the host's actual root strings with fixed tokens. These are
the repository root, `HOME`, the temp roots and an FQDN hostname. Every diagnostic site
already calls `redact` before it clips, so no partial root can survive a cut. Then pass
the controller's rendered body through `comment-redact` at the one place it is posted,
the controller branch of `handoff_post`. That covers new decisions, replayed pre-upgrade
decisions and the second warnings path alike. Stored bytes and their hash are left
untouched.

- Pros: the guarantee is exact, because it names the real values, not patterns. No
  regex runs over identifiers, so a plan ID such as `release.local` is never rewritten.
  It is one function plus one call site, with no config and no dependency on the
  scanner's rule file.
- Cons: a username appearing outside those roots is not concealed. Local tail files also
  get tokens instead of the absolute prefix. The prefix is recoverable on the same
  machine, so this costs little.

### Option B — Scanner regexes (draft 1)

Apply `publish-scan.tsv`'s `home-path`, `temp-path` and `local-hostname` rules at render
time.

- Why not: it misses `/tmp` and custom `TMPDIR` roots, leaves macOS per-user temp
  components behind, and recognizes only some home roots. It can also rewrite dotted plan
  IDs, and it misses replayed and second-path text.

### Option C — The roadmap's mode-gated design

`repo.visibility` modes, a standing scan and `publish prepare`.

- Why not now: the only known flip has already happened, so the modes have no user
  (engineering standards §11.2).

### Existing libraries and tools

| Candidate | Covers | Maintenance / license | Size / transitive deps | Pros | Cons |
|-----------|--------|-----------------------|------------------------|------|------|
| Build it in `ledger.pl` | Literal root concealment | Ours | ~25 lines of Perl core (`Cwd`) | Exact values, one function | Covers only the named roots |
| `publish-scan.tsv` rules | Pattern matches | Ours | None | Already written | Incomplete coverage (Option B) |
| gitleaks `--redact` | Secrets | Already required | None | Installed | Not paths or hostnames |

**Versions:** no change.

**Recommendation:** Option A.

## Interface (before the implementation)

```
ledger.pl
  conceal_roots() -> [[literal, token], ...], longest literal first, computed once:
    repo root: parent of the Git common dir (from $base) -> "<repo>"
               (the common dir itself, when it is not named .git -> "<git>")
    $HOME -> "~"
    $TMPDIR without its trailing slash, plus its per-user parent when it ends in /T;
      /tmp and /var/tmp -> "<tmp>"
    `hostname` output, only when it contains a dot -> "<host>"
    every path literal is used in both its logical and Cwd::abs_path forms
  redact($bytes): provider keys (as today), then each concealed literal -> its token

diagnostic_note: the budget counts the header, footer, warnings line and every section
  title; the assembled body is at most 3,200 bytes and always ends with the footer
  footer:  Ledger: <paths, unchanged; redact turns the prefix into <repo>>
           Retry:  scripts/agentic-flow handoff N resume --as approver --body-file <answer.md>
                   (write your decision to answer.md first)
           station-infrastructure keeps its hold-clear line

handoff_post, controller branch (file=$6): the CAS marker check still reads "$6"; the
  posted file is `ledger_comment_redact "$6"`; decision.md and body_sha256 are unchanged
```

**Guarantee:** a controller-posted comment never contains these literal strings: the
repository root, `HOME`, `TMPDIR` or its macOS per-user parent, `/tmp`, `/var/tmp` (each in
logical and physical form), or an FQDN hostname. `publish-scan.sh` remains the audit for
anything else.

## Threat model (one paragraph)

The untrusted actor is any reader of a public repository's issues. The data is
low-sensitivity identifying text: a username inside a home path, a directory layout, a
machine name. This change adds no trust boundary. Its own risk is breaking replay. So
stored bodies, their hashes and the CAS check are untouched, concealment replaces only
host-specific literals, and markers are tested byte for byte.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| `hostname` | n/a | Non-zero exit, or no dot in the output: no host token | n/a |
| `Cwd::abs_path` on a root | n/a | Undefined: use the logical form only | n/a |
| Unset `HOME` or `TMPDIR` | n/a | Nothing to conceal for that root | n/a |
| `comment-redact` at post | n/a | Non-zero exit: the post is not attempted, and `handoff_post` returns 5 | n/a |

Bounds: at most 12 literals, each replaced over input already capped at `$MAX_LINE`.

## Out of scope / What NOT to build in this pass

- `repo.visibility`, the standing scan and `publish prepare`. These are deferred to
  `docs/backlog/feature-visibility-modes.md`, on demand.
- Usernames outside the concealed roots, and temp roots other than the ones named.
- Bodies that people or interactive agents pass to `handoff --body-file`.
- Editing comments already posted (see Open questions).
- Part 2 (the hidden-files tier) and any change to the run marker.

## Open questions

- *Decided 2026-11-29 (owner):* Option A is accepted. `repo.visibility`, the standing
  scan and `publish prepare` move to the backlog. That makes the roadmap's
  *Visibility default* decision moot.
- *Decided 2026-11-29 (owner):* the host fingerprint (`host=`, 12 hex) stays in public
  comments as a required, pseudonymous field.
- *Decided 2026-11-29 (owner):* station text inside a controller-posted comment (the
  ask, the summary, Evidence bullets) gets the root tokens when posted. The ledger keeps
  the original words. This narrows the roadmap's "never redact the ask body" to literal
  host roots only.
- Clean up comments already posted? The #239 escalation and any controller notes since
  the 2026-11-23 scan carry paths. The owner can run `scripts/publish-scan.sh --surface github`
  to list them. GitHub keeps edit history.

---

# Part B — Implementation Brief

## Acceptance scenarios

Each scenario asserts against the complete comment captured by the mock forge, not the
raw `diagnostic_note` output. Fixtures set `HOME`, `TMPDIR` (with a trailing slash and a
symlinked logical form) and a stub `hostname` on `PATH`. Credential-shaped and path
strings are built with `printf`.

1. **Replay of a pre-upgrade decision.** Given a hash-valid stored `decision.md` whose
   body contains the fixture's repo root, `HOME` and `TMPDIR`, and a run interrupted
   after the decision record, when the controller recovers and posts it, then:
   - the posted comment contains none of those literals;
   - `decision.md` bytes and `body_sha256` are unchanged;
   - the CAS check passes;
   - the posted transition marker line is byte-identical to the stored one.
2. **Clip boundary.** Given a cause whose 300-byte clip falls inside the `HOME` literal,
   and a section line cut inside an FQDN hostname, the posted comment contains no prefix
   of either literal longer than 4 bytes.
3. **Oversized diagnostic.** Given 40 warnings of 200 bytes and full sections, the
   diagnostic is at most 3,200 bytes and still ends with the `Retry:` line.
4. **Second warnings path.** Given a station warning that contains the repo root and
   `HOME`, the posted escalation comment contains neither.
5. **Every root form.** The logical and physical forms of the repo root, `HOME`,
   `TMPDIR`, its per-user parent, `/tmp`, and a dotted stub hostname are each absent and
   replaced by their tokens. A dotless stub hostname is left alone.
6. **Footer.** With plan ID `release.local`, the `Ledger:` line reads
   `<repo>/.git/agentic-flow/ledger/release.local.jsonl`. The `Retry:` line uses
   `--body-file <answer.md>` and never names `decision.md`.
7. **Unchanged fields.** The run marker (`host=` 12 hex) and the transition and review
   markers are byte-identical to an unconcealed render. A provider key is still
   `[redacted]`.

## Invariants

- What is posted is `comment-redact` applied to what is stored. Stored decision bytes,
  hashes and the CAS check never change.
- Concealment replaces only `conceal_roots()` literals. There are no regexes over text,
  and it is idempotent.
- Every `redact` call stays before its clip. The assembled diagnostic is at most 3,200
  bytes.
- Bash 3.2 and Perl core modules only.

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
hold or escalation on this repo shows `<repo>` and `~` tokens, no `/Users/` text, and a
`Retry:` line with `<answer.md>`.

## Verification commands
```bash
make check
make test-one F=controller S=ledger
make test
```

---

## D-1 — Conceal host roots in controller comments and fix the diagnostic footer
**Why first:** it is the only step. The leak recurs on every hold or escalation the
controller posts to this public repository, and the `Retry:` line misleads the approver.

**Approach:**
- **`redact`:** in `scripts/lib/ledger.pl`, add `conceal_roots`, computed once per
  process, as the Interface lists. Make `redact` apply it after the provider keys,
  longest literal first, using literal (`index`/`quotemeta`) replacement.
- **Clipping:** keep every existing `redact` call before its clip.
- **Budget:** in `diagnostic_note`, count the warnings line and section titles. Clip the
  warnings line to what remains after the header and footer. Assert that the assembled
  body fits in 3,200 bytes before printing.
- **Footer:** replace the `decision.md` answer path with the `<answer.md>` placeholder and
  a one-line instruction.
- **Posting:** in `handoff_post`'s controller branch (`handoff.sh:126-133`), keep the
  marker check on `"$6"`. Post a `ledger_comment_redact "$6"` copy written under
  `$HANDOFF_TMP`, and return 5 if it fails. Do not change `store_body`, `body_sha256` or
  the replay CAS.

**Test:** Extend the controller `ledger` scenario in `scripts/tests/controller.sh`, near
the diagnostic and redaction assertions (`:2533`, `:2567-2579`, `:2690-2703`). Capture
posted bodies with the existing mock `--body-file` hook (`:2358`). Cover the acceptance
scenarios failure paths first: 1 (replay), 2, 3, 4, then 5, 6 and 7. Add each new `fail`
message to `scripts/tests/assertion-additions.txt`. Update assertions that expect the old
`--body-file … decision.md` footer.

**DoD:** Comments the controller posts, both new and replayed, contain none of the
concealed literals. The footer's `Retry:` line uses `<answer.md>`. Diagnostics stay
within 3,200 bytes. Stored decisions, hashes and markers are unchanged.
`make test-one F=controller S=ledger` and `make check` pass.

**Verify:** `make test-one F=controller S=ledger`
**Risks:**
- Test fixtures live under the temp dir, so the repo root sits inside `<tmp>`. Replacing
  the longest literal first yields `<repo>`, not `<tmp>/…`.
- If a reconcile path compares a posted comment body with `body_sha256`, the posted copy
  would differ. Check `handoff_read` and recovery: today they match on the marker ID only.
- `hostname` may be slow or absent in CI. Call it once, and treat failure as "no host
  token".
**Red-first:** `scripts/self-test.sh --only controller --scenario ledger` — scripts/self-test.sh scripts/tests/controller.sh
**Commit:** `Conceal host roots in controller comments and fix the diagnostic footer`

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
