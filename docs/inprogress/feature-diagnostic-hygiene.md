<!-- TRIAGE (first pass · 2026-11-29) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Standard
> Phase 5 of `product-harness-configurability.md` (area I, part 1). The repo is public, and
> controller diagnostics still post absolute checkout paths to issues: the #239 escalation
> on 2026-11-28 did. This scrubs machine-identifying text from controller-written
> diagnostics at write time, always, with no visibility mode. Draft 1. Next: owner
> decisions on the open questions, then approval and `plan-to-issues`.

# Feature — Diagnostic hygiene for forge comments

## Tracker
- [ ] D-1 Scrub controller diagnostics and make their paths repo-relative — open

---

# Part A — Analysis

## Goal

Nothing the controller writes to a GitHub comment should identify the operator's machine:
no home directory, username, temp directory or `.local` hostname. This matters now
because the repository is public (`gh repo view` → `PUBLIC`), and every hold or escalation
the controller posts is world-readable. Replay and recovery must keep working exactly as
before.

## Current state

- **Diagnostics are built in one place.** `diagnostic_note` in
  `scripts/lib/ledger.pl:420-487` formats every controller hold and escalation note. It
  includes a header, a clipped cause, command and verifier tails, station
  `events.tail` and `stderr.tail`, a warnings line, and a footer.
- **The footer prints absolute paths.** `ledger.pl:436,450,456` collect absolute ledger,
  verify-record and tail paths. `ledger.pl:461-471` print them as `Ledger: …`, and
  `Retry: … --body-file '<abs>/decision.md'`. The #239 escalation posted
  `Ledger: /Users/<user>/Documents/dev/agentic-flow/.git/agentic-flow/ledger/…` and a
  matching `Retry:` path.
- **Redaction covers provider keys only.** `redact` (`ledger.pl:371-376`) replaces
  `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` values. It also runs on locally retained
  tails (`output_tail`, `ledger.pl:377-386`), which stay on the operator's disk.
- **Hold notes take a second route.** `andon.sh:129-130` passes the note through
  `ledger_comment_redact` (`ledger.pl:723`, the same `redact`). The station-infrastructure
  preflight tail reaches it from `controller.sh:1066-1072`.
- **The scanner already defines the rules.** `config/publish-scan.tsv` has `home-path`,
  `temp-path` and `local-hostname` rows. `scripts/publish-scan.sh` reads the file, and it
  ships to adopters as `core` payload (`config/payload.tsv:45`).
- **The run marker is already safe.** `host=` is a 12-hex truncated SHA-256, not a
  hostname, and the foreign-controller check (`andon.sh:215`) needs it.

## Proposed approach

### Option A — Always-on scrubbing of controller text (recommended)

Scrub only controller-authored diagnostic text, at the two output points
(`diagnostic_note`'s final print and `comment-redact`), using the three
`publish-scan.tsv` rules. Write footer paths relative to the Git common dir, so the
`Retry:` line stays copy-pasteable. No config key, no mode.

- Pros: closes the live leak in one helper. One rule source is shared with the scanner.
  Local tails keep full detail for debugging. Nothing new to configure or document per
  mode.
- Cons: a private-forever adopter also gets scrubbed comments. That costs little, because
  the footer still points at the full local files.

### Option B — The roadmap's mode-gated design

Add `repo.visibility` (`private`, `public`, `private-then-public`), redact only in the
public modes, make `publish-scan.sh --surface all` a standing check, and add
`agentic-flow publish prepare`.

- Why not now: the only known flip, this repo's, has already happened, so
  `private-then-public` and `publish prepare` have no user. A mode adds a key, a
  default decision and per-mode tests to protect behavior that is harmless everywhere.
  Engineering standards §11.2 says to add no key without a user in the plan.

### Existing libraries and tools

| Candidate | Covers | Maintenance / license | Size / transitive deps | Pros | Cons |
|-----------|--------|-----------------------|------------------------|------|------|
| Build it in `ledger.pl` | Scrub at write time | Ours | ~30 lines of Perl, no deps | Reuses the scanner's rule file | Regexes must stay in step with the scanner, so it reads the same rows |
| gitleaks `--redact` | Secrets | Already required | None new | Already installed | Finds credentials, not paths or hostnames |

None needed beyond what is installed.

### Versions

No change.

**Recommendation:** Option A. It fixes the leak that is happening today, and it adds no
configuration surface.

## Interface (before the implementation)

```
ledger.pl
  sub scrub_public($text) -> $text
    # applies publish-scan.tsv rows home-path -> "~", temp-path -> "<tmp>",
    # local-hostname -> "<host>"; rows are loaded once from
    # <scripts>/../config/publish-scan.tsv by rule id; a missing row fails closed
  sub common_relative($abs_path) -> '"$(git rev-parse --path-format=absolute --git-common-dir)"/<rest>'
    # when $abs_path is under the Git common dir; otherwise scrub_public($abs_path)

diagnostic_note   final print: scrub_public(redact(header.body.warnings.footer))
                  footer paths and the Retry answer file go through common_relative
comment-redact    print scrub_public(redact(input))

unchanged: redact(), output_tail(), store_tails() (local files keep full text),
           bounded_comment(), journal_render(), the run marker and transition markers
```

Footer, before and after:

```
Ledger: /Users/<user>/…/.git/agentic-flow/ledger/setup-upgrade-wizard.jsonl
Retry: scripts/agentic-flow handoff 239 resume --as approver --body-file '/Users/<user>/…/decision.md'

Ledger: "$(git rev-parse --path-format=absolute --git-common-dir)"/agentic-flow/ledger/setup-upgrade-wizard.jsonl
Retry: scripts/agentic-flow handoff 239 resume --as approver --body-file "$(git rev-parse --path-format=absolute --git-common-dir)"/agentic-flow/ledger/runs/setup-upgrade-wizard/239/2/executor/1/2/decision.md
```

## Threat model (one paragraph)

The untrusted actor is any reader of a public repository's issues. The data is
low-sensitivity identifying text: an OS username, a home-directory layout, a temp path,
a `.local` hostname. The worst case today is a stranger learning the operator's
username and machine name. This change adds no trust boundary. Its own risk is
breaking replay by rewriting a field that recovery parses. So it touches only
controller-authored free text, never markers, and a test pins the markers byte for
byte.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| Read `config/publish-scan.tsv` | n/a (local file) | A missing file, or a missing or invalid required row: fail closed with `publish-scan rules unavailable`. The diagnostic is not posted, and the controller returns its existing infrastructure exit 5 | n/a |
| `git rev-parse` (run by the reader, not the controller) | n/a | n/a | n/a |

Bounds: scrubbing runs on bodies already capped at 3,200 bytes (`ledger.pl:472`) and on
`comment-redact` inputs capped at `$MAX_LINE`. Three regexes, no new loops.

## Out of scope / What NOT to build in this pass

- `repo.visibility`, the standing scan and `agentic-flow publish prepare`. These are
  deferred to `docs/backlog/feature-visibility-modes.md`, to be built only when an
  adopter plans a private-to-public flip.
- Scrubbing station-authored text: the result summary, the ask, and Evidence bullets.
  The roadmap marks ask and decision bodies as required, and `publish-scan.sh --surface
  github` reports leaks there.
- Editing comments already posted. That is an owner action with
  `publish-scan.sh --surface github` (see Open questions).
- Part 2 (the hidden-files tier), forge abstraction, and any change to the run marker.

## Open questions

- [BLOCKING] Accept Option A: always-on scrubbing, with `repo.visibility`, the standing
  scan and `publish prepare` moved to the backlog? This also settles the roadmap's
  *Visibility default* decision as moot.
- [BLOCKING] Accept the host fingerprint (`host=`, 12 hex) as a required, pseudonymous
  field that stays in public comments? This is the second half of the same roadmap
  decision.
- Clean up already-posted comments? The #239 escalation (2026-11-28) and any other
  controller notes since the 2026-11-23 scan carry absolute paths. The owner can run
  `scripts/publish-scan.sh --surface github` to list them and edit them. GitHub keeps
  edit history, as the publish-scan reference notes.
- Leave station-authored text unscrubbed (recommended), or scrub it too and accept that
  the comment copy of an ask may differ from the station's words?

---

# Part B — Implementation Brief

## Acceptance scenarios

1. **Scrubbed diagnostic.** Given a station-escalation diagnostic whose cause, command
   tail, warnings line and `stderr.tail` contain `/Users/alice/proj`,
   `/private/var/folders/ab/T/x`, `/var/folders/ab/T/y`, `/home/bob/z` and `mbp.local`, when
   `diagnostic_note` renders, then none of those strings appear. In their place are `~/proj`,
   `<tmp>/x`, `<tmp>/y`, `~/z` and `<host>`. A provider key in the same input is still
   `[redacted]`.
2. **Copyable footer.** Given the same run, the `Ledger:` and `Retry:` lines contain no
   absolute path. Running the `Retry:` answer path through `bash -c 'printf %s …'` in a
   linked worktree of the fixture yields the same file the ledger records as the run's
   `body_file`.
3. **Path outside the common dir.** A verify-record or tail path outside the Git common
   dir is printed scrubbed, not dropped.
4. **Hold note.** A station-infrastructure hold whose preflight stderr contains a home
   path posts a note without it, through `comment-redact`.
5. **Fail closed.** With the `home-path` row removed from the fixture's
   `config/publish-scan.tsv`, `ledger_backend diagnostic` exits nonzero with
   `publish-scan rules unavailable` and prints no body.
6. **Required fields untouched.** The rendered comment's `agentic-flow-run: run=…;
   host=<12 hex>` line and transition markers are byte-identical to the unscrubbed
   render. The local `stderr.tail` and `events.tail` files still contain the original
   absolute paths.

## Invariants

- Scrubbing applies only to controller-authored diagnostic text. `redact`, local tail
  files, markers, `bounded_comment` and station result summaries are unchanged.
- `scrub_public` reads its patterns from `config/publish-scan.tsv` by rule id. No
  second copy of the regexes exists.
- The 3,200-byte diagnostic budget still holds after the footer change.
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
hold or escalation on this repo shows `"$(git rev-parse …)"`-prefixed paths and no
`/Users/` text.

## Verification commands
```bash
make check
make test-one F=controller S=ledger
make test
```

---

## D-1 — Scrub controller diagnostics and make their paths repo-relative
**Why first:** it is the only step. The leak recurs on every hold or escalation the
controller posts to this public repository.

**Approach:** In `scripts/lib/ledger.pl`, add `scrub_public`. It loads the
`home-path`, `temp-path` and `local-hostname` patterns once from `config/publish-scan.tsv`,
resolved from the helper's own location as `scripts/publish-scan.sh` does, and replaces
matches with `~`, `<tmp>` and `<host>`. A missing file or row fails closed. Apply it
after `redact` at `diagnostic_note`'s final print and in the `comment-redact` command.
Leave `redact`, `output_tail` and `store_tails` alone, so local files keep full text.
Add `common_relative`. For a path under the Git common dir (the ledger base's
grandparent, `ledger.pl`'s `$base`), it returns the
`"$(git rev-parse --path-format=absolute --git-common-dir)"/…` form. Use it for every
`Ledger:` path and for the `Retry:` answer file, replacing the single-quoted absolute
path. Paths outside the common dir fall back to `scrub_public`. Keep the footer within
the existing 3,200-byte budget.

**Test:** Extend the controller `ledger` scenario in `scripts/tests/controller.sh`, next
to the existing diagnostic and redaction assertions (`:2533`, `:2567-2579`). Cover
acceptance scenarios 1-6, failure paths first: 5 (fail closed), then 3, 1, 2, 4 and 6.
Build home and temp paths with `printf` from parts, as the staged-secret rule requires.
Add each new `fail` message to `scripts/tests/assertion-additions.txt`. Update any
existing assertion that expects an absolute `Ledger:` or `--body-file` path.

**DoD:** Controller-written hold and escalation bodies contain no home, temp or `.local`
host text. Their footer paths are common-dir-relative and resolve to the recorded files.
Markers and local tails are unchanged. `make test-one F=controller S=ledger` and
`make check` pass.
**Verify:** `make test-one F=controller S=ledger`
**Risks:**
- The `temp-path` rule matches `/var/folders` inside a common-dir path on macOS, when
  the checkout itself lives under a temp dir (test fixtures do). Convert to the
  common-relative form before scrubbing, so the footer is never half-scrubbed.
- `--path-format` needs Git 2.31 or newer. `budget.sh` already depends on it, so this
  adds no new floor.
- A scrubbed cause line can change a test that greps the clipped cause. Keep the clip
  after scrubbing, so the 300-byte limit still applies to what is posted.
**Red-first:** `scripts/self-test.sh --only controller --scenario ledger` — scripts/self-test.sh scripts/tests/controller.sh
**Commit:** `Scrub controller diagnostics and make their paths repo-relative`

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
