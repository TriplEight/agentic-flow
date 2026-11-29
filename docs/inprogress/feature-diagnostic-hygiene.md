<!-- TRIAGE (first pass · 2026-11-29) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Standard
> Phase 5 of `product-harness-configurability.md` (area I, part 1). The repo is public, and
> controller diagnostics still post absolute checkout paths: the #239 escalation did on
> 2026-11-28. This removes paths from the diagnostic footer and conceals the host's real
> roots in controller-authored free text before it is rendered. There is no visibility
> mode. Draft 3 answers the round-2 review by subtraction: it rolls back draft 2's pass
> over rendered comments. Next: owner approval, then `plan-to-issues`.

# Feature — Diagnostic hygiene for forge comments

## Tracker
- [ ] D-1 Drop paths from the diagnostic footer and conceal host roots in its free text — open

---

# Part A — Analysis

## Goal

A diagnostic the controller writes must not contain the host's repository path, home
directory, temp directory or fully qualified hostname. The repository is public
(`gh repo view` → `PUBLIC`), so every hold and escalation is world-readable. Markers,
replay, recovery and station packets must work exactly as before.

## Current state

- **Diagnostics are built in one place.** `diagnostic_note` (`scripts/lib/ledger.pl:420-487`)
  formats every controller hold and escalation note.
- **The footer is the observed leak.** `:436,450,456` collect absolute ledger,
  verify-record and tail paths, and `:471` prints them as `Ledger: …`. The #239
  escalation's two absolute paths both came from this footer.
- **`Retry:` names the wrong file.** `:461-468` print `--body-file '<common>/…/decision.md'`.
  That file is the controller's own stored outgoing comment (`store_body`, `:489-500`),
  not an approver's answer.
- **Free text is redacted before it is clipped.** `redact` (`:371-376`) replaces provider
  keys at every free-text input: the cause (`:428`, clipped at `:434`), command and
  verifier output (`:447,449`), section titles (`:480`), local tails (`:384`), and hold
  notes through `comment-redact` (`:723`, `andon.sh:130`). `redact` also runs over the
  assembled body (`:487`), which includes the header's run ID.
- **Warnings carry no free text.** `result_text` (`:109-152`) builds them from fixed
  field labels, indexes and byte sizes (`"evidence[3] 412 > 300"`).
- **The byte budget can overflow.** `:472-476` let a long warnings line push the
  remainder below zero, and section titles are not counted.
- **Rendered comments are structured.** `journal_render` adds markers, base64 findings
  that the next packet decodes, and zero-width escapes after `@`. Stored decisions replay
  byte for byte, in two formats (`controller.sh:617`, `handoff.sh:380`).

## Proposed approach

### Option A — Pathless footer plus free-text concealment (recommended)

- **Footer:** print no paths at all. Name the run and the fixed local layout instead, and
  give a pasteable `--body-file answer.md`.
- **Free text:** conceal the host's literal roots at the existing pre-clip free-text
  sites, by extending what runs there.
- **Assembled body:** keep provider-key redaction only, so the run ID and other
  identifiers are never rewritten.
- **Rendered and stored comments:** never touched.

- Pros: removes the observed leak with no pass over rendered Markdown. Markers, base64
  findings, zero-width escapes and both replay formats are out of reach by
  construction. The guarantee is exact, because it names the real values.
- Cons: station-authored text (summary, ask, findings) is not concealed. A decision
  stored before the upgrade replays unchanged. Both are accepted risks below.

### Option B — Conceal at the posting boundary (draft 2)

- Why not: a pass over rendered comments can corrupt markers that collide with a
  concealed literal, such as a step named `tmp` or a plan named after the host. It also
  misses base64 findings and `@`-escaped prose, and needs format-specific replay
  handling. The round-2 review reproduced these failures.

### Option C — Scanner regexes (draft 1), or visibility modes (roadmap)

- Why not: regex coverage is incomplete (round-1 review), and the modes have no user.
  The owner moved the modes to the backlog on 2026-11-29.

### Existing libraries and tools

| Candidate | Covers | Maintenance / license | Size / transitive deps | Pros | Cons |
|-----------|--------|-----------------------|------------------------|------|------|
| Build it in `ledger.pl` | Literal root concealment | Ours | ~30 lines of Perl core (`Cwd`) | Exact values | Only the named roots |
| `publish-scan.sh` | Audit of all surfaces | Ours | None | Already the audit | After the fact |

**Versions:** no change.

**Recommendation:** Option A.

## Interface (before the implementation)

```
ledger.pl
  conceal_roots() -> [[literal, token], ...], longest literal first, computed once per
    process from the working directory and environment, never from $base:
      `git rev-parse --show-toplevel`; the parent of
        `git rev-parse --path-format=absolute --git-common-dir` when it is named .git
                                                          -> "<repo>"
      $AGENTIC_WORKTREE_ROOT, when set                    -> "<worktrees>"
      $HOME                                               -> "~"
      $TMPDIR without its trailing slash, and its per-user parent when it ends in /T;
        /tmp; /var/tmp                                    -> "<tmp>"
      `hostname` output, only when it contains a dot      -> "<host>"
      each path literal is used in both its logical and Cwd::abs_path forms
  redact_keys($bytes)  provider keys only (today's redact, renamed); used for the
                       assembled diagnostic (:487) and bounded_comment
  redact($bytes)       redact_keys, then each concealed literal -> its token, by
                       literal replacement; used at every free-text input site
  output_tail          lookbehind = max(longest provider key, longest concealed literal)

diagnostic_note
  budget: counts the header, footer, warnings line and every section title; the
          assembled body is at most 3,200 bytes and always ends with the footer
  footer: Ledger: run <run-id>; files under <git-common-dir>/agentic-flow/ (ledger/<plan>.jsonl, runs/<run path>/)
          Retry:  write your decision to answer.md, then run
                  scripts/agentic-flow handoff <issue> resume --as approver --body-file answer.md
          (station-infrastructure keeps its hold-clear line)
```

`<git-common-dir>` in the footer is fixed descriptive text, not a substituted value.

**Guarantee:** controller-authored diagnostic free text never contains these literal
strings: the checkout or repository root, `AGENTIC_WORKTREE_ROOT`, `HOME`, `TMPDIR` or its
macOS per-user parent, `/tmp`, `/var/tmp` (each in logical and physical form), or an FQDN
hostname. The footer contains no path. Station-authored text is not covered, and
`publish-scan.sh` remains the audit.

## Threat model (one paragraph)

The untrusted actor is any reader of a public repository's issues. The data is
low-sensitivity identifying text: a username inside a home path, a directory layout, a
machine name. This change adds no trust boundary. Its own risk is breaking replay or
packets. So it never touches rendered or stored comments, markers or the assembled
header. It changes only free text before rendering, plus the footer's wording.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| `git rev-parse` in the cwd | n/a | Non-zero exit: no `<repo>` literal from that source. `HOME` and the temp roots still apply | n/a |
| `hostname` | n/a | Non-zero exit, or no dot in the output: no host token | n/a |
| `Cwd::abs_path` on a root | n/a | Undefined: use the logical form only | n/a |
| Unset `HOME`, `TMPDIR` or `AGENTIC_WORKTREE_ROOT` | n/a | Nothing to conceal for that root | n/a |

Bounds: at most 14 literals, each replaced over input already capped at `$MAX_LINE`.

## Accepted risks (recorded in `docs/accepted_risks.md` at close-out)

- **Station-authored text.** A station's summary, ask, Evidence bullets and base64
  findings are posted as the station wrote them. This follows the roadmap's "never
  redact the ask body". It replaces the owner's 2026-11-29 acceptance of root tokens in
  station text, which this design no longer needs.
- **Pre-upgrade replay.** A decision stored before the upgrade, and interrupted before
  its post, replays its stored bytes unchanged. Stored bodies are immutable by design.
  The window needs an interrupted run across an upgrade.

`scripts/publish-scan.sh --surface github` detects both.

## Out of scope / What NOT to build in this pass

- Any pass over rendered or stored comments.
- `repo.visibility`, the standing scan and `publish prepare`, which are in the backlog.
- Usernames outside the concealed roots, and temp roots other than the ones named.
- Editing comments already posted (see Open questions).
- Part 2 (the hidden-files tier) and any change to the run marker.

## Open questions

- *Decided 2026-11-29 (owner):* Option A of draft 2 (always-on, no modes) is accepted.
  Draft 3 keeps that scope. `repo.visibility`, the standing scan and `publish prepare`
  move to the backlog.
- *Decided 2026-11-29 (owner):* the host fingerprint (`host=`, 12 hex) stays as a
  required, pseudonymous field.
- [BLOCKING] Draft 3 leaves station text unconcealed, restoring the roadmap rule. It also
  accepts the pre-upgrade replay risk. Confirm both. They replace your 2026-11-29
  acceptance of root tokens in station text.
- Clean up comments already posted? The #239 escalation and any controller notes since
  the 2026-11-23 scan carry paths. The owner can run `scripts/publish-scan.sh --surface github`
  to list them. GitHub keeps edit history.

---

# Part B — Implementation Brief

## Acceptance scenarios

Fixtures set `HOME`, `TMPDIR` (with a trailing slash and a symlinked logical form) and
`AGENTIC_WORKTREE_ROOT` (outside the repository), and put a stub `hostname` on `PATH`.
Path and key strings are built with `printf`. Assertions read the comment captured by the
mock forge.

1. **Identifier collision.** Given plan ID `release.local`, a dotted stub hostname
   `release.local`, and a step named `tmp`, when a station escalates, then:
   - the posted transition marker, run marker and diagnostic header are byte-identical
     to a render with concealment disabled;
   - the next packet's decoded fields are unchanged.
2. **Tail boundary.** Given a `stderr.tail` source whose seek offset falls inside the
   `HOME` literal, the retained tail and the posted section contain no suffix of
   that literal longer than 4 bytes.
3. **Clip boundary.** Given a cause whose 300-byte clip falls inside the `HOME` literal,
   the posted header contains no prefix of it longer than 4 bytes.
4. **Oversized diagnostic.** Given 102 maximal warnings and full sections, the
   diagnostic is at most 3,200 bytes and still ends with the `Retry:` line.
5. **Every root form.** In command output, verifier output, launch stderr and a hold
   note, each of these is absent and replaced by its token:
   - the logical and physical forms of the checkout root and repository root;
   - `AGENTIC_WORKTREE_ROOT`, `HOME`, `TMPDIR` and its per-user parent, and `/tmp`;
   - a dotted stub hostname.

   A dotless stub hostname is left alone. A provider key is still `[redacted]`.
6. **Pasteable footer.** The footer contains no absolute path and no `decision.md`.
   Write `answer.md`, then run the `Retry:` command line under `bash` against a stub
   `scripts/agentic-flow` that records its arguments. It must pass `bash -n`, and the stub
   must receive `--body-file answer.md`.

## Invariants

- Rendered comments, stored decisions, `body_sha256`, both replay formats, markers and
  packet fields are unchanged.
- Concealment runs only at free-text input sites, before any clip, using literal
  replacement. It is idempotent.
- The assembled diagnostic is at most 3,200 bytes.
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
hold or escalation on this repo shows a pathless footer and `--body-file answer.md`.

## Verification commands
```bash
make check
make test-one F=controller S=ledger
make test
```

---

## D-1 — Drop paths from the diagnostic footer and conceal host roots in its free text
**Why first:** it is the only step. The footer leak recurs on every hold or escalation
the controller posts to this public repository, and `Retry:` misleads the approver.

**Approach:**
- **Concealment:** in `scripts/lib/ledger.pl`, rename today's `redact` to `redact_keys`.
  Add `conceal_roots` as the Interface lists, and a new `redact` that applies
  `redact_keys` and then the concealed literals, longest first, using
  `index`/`quotemeta` literal replacement.
- **Call sites:** keep `redact` at the free-text sites (`:384`, `:428`, `:447`, `:449`,
  `:480`, `:723`). Use `redact_keys` for the assembled body (`:487`) and `bounded_comment`.
- **Tails:** widen `output_tail`'s lookbehind to the longest concealed literal.
- **Footer:** replace the path list and `decision.md` with the Interface's pathless lines.
- **Budget:** count every part of the diagnostic, and clip the warnings line to what
  remains.
- **Leave alone:** `handoff.sh`, `journal-comment.sh`, `store_body` and the replay paths.

**Test:** Extend the controller `ledger` scenario in `scripts/tests/controller.sh`, near
`:2533`, `:2567-2579` and `:2690-2703`. Capture posted bodies with the mock
`--body-file` hook (`:2358`). Cover acceptance scenarios 1-6 in order, failure paths
first. Add each new `fail` message to `scripts/tests/assertion-additions.txt`, and update
assertions that expect the old footer.

**DoD:** Controller diagnostics contain none of the concealed literals and no footer
paths. The `Retry:` command runs as pasted with `answer.md`. Diagnostics stay within
3,200 bytes. Markers, rendered comments, stored decisions and packets are unchanged.
`make test-one F=controller S=ledger` and `make check` pass.
**Verify:** `make test-one F=controller S=ledger`
**Risks:**
- Test fixtures live under the temp dir, so the repo root sits inside `<tmp>`. Replacing
  the longest literal first yields `<repo>`.
- The cwd of `comment-redact` callers must be inside the repository for the `<repo>`
  literal. The `andon.sh` and controller callers are. Any other caller still gets
  `HOME` and the temp roots.
- `hostname` may be slow or absent in CI. Call it once, and treat failure as "no host
  token".
**Red-first:** `scripts/self-test.sh --only controller --scenario ledger` — scripts/self-test.sh scripts/tests/controller.sh
**Commit:** `Drop paths from the diagnostic footer and conceal host roots in its free text`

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
