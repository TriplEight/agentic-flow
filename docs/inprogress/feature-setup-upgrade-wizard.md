<!-- TRIAGE (first pass · 2026-11-28) -->
> **Type:** Feature · **Status:** 🟦 Proposal
> **Assurance:** Strict (changes how `upgrade` and `init.sh` write adopter files, the upstream record and the version stamps; adds a command-policy floor row; project baseline is Standard)
> Phase 4 of [harness configurability](product-harness-configurability.md) (area D). `upgrade` and `init.sh` walk each merge candidate on a terminal (keep, take, edit or defer) and advance the version once none is left. `upgrade` adds new config keys. A new `agentic-flow setup` chooses station CLIs and plan defaults through `roles set` and `config set`. Draft 1, written against `0.21.0` (`2fee56b`). Owner decisions recorded 2026-11-28: all four recommendations in *Open questions* accepted. Next: review, then owner approval.

# Feature — Setup and upgrade wizards

## Tracker
- [ ] f-1 — walk merge candidates in `upgrade` and add missing config keys — open
- [ ] f-2 — walk candidates in `init.sh` and promote a merged first adoption — open
- [ ] f-3 — add `agentic-flow setup`, call it from `init.sh`, document and release — open

---

# Part A — Analysis

## Goal

Owner goal 3 (2026-11-25): install and upgrade are interactive. Today an adopter finishes
both by hand:

- **Upgrade.** Upgrade writes `.agentic-new` candidates. The adopter must find them, merge
  each one, run `upgrade --merged <path>` per file, then upgrade again before the version
  advances.
- **Adoption.** A first adoption into a repo that already has `CLAUDE.md`, `AGENTS.md` or
  a `Makefile` cannot be finished with any command. This trap was hit on three adoptions
  (see *Current state*).
- **Stations and policy.** Choosing station CLIs and plan defaults means knowing the
  `roles set` and `config set` syntax and the key names.

The roadmap's area D asks for:
- **setup:** detect agent CLIs, offer station assignments, ask for the plan-pinned
  defaults, and finish with the station probes;
- **upgrade:** migrate config keys, walk each candidate (keep / take / edit / defer), and
  promote the candidate version when nothing is pending.

## Current state

| Area | Today | Where |
|---|---|---|
| `init.sh` prompts | Name, stack, Claude-only and `git init`, each with a flag. `--yes` or no terminal means no prompts | `scripts/init.sh:160-185` |
| Adoption config, hooks, labels | `config init --missing`, `git_guard_enable`, `create-tags.sh` already run in `init.sh` | `scripts/init.sh:239, 244, 340` |
| First adoption with candidates | Export writes `.agentic-flow-candidate-version` and no `.agentic-flow-version`. Init writes the installation record only when there is no candidate version | `payload-apply.sh:799-810`, `init.sh:326` |
| The trap | Re-exporting re-creates a candidate for every differing file, because the `kept` rule applies only in `upgrade` mode. `agentic-flow` cannot find a root without `.agentic-flow-version`, so `upgrade --merged` is unusable. Adopters `mv` the stamps by hand (web-ffm, print-traffic, film-festival-manager) | `payload-apply.sh:758-776`, `scripts/agentic-flow:76-89` |
| Upgrade prompt | One `Apply agentic-flow upgrade now? [y/N]`. `--yes` is required without a terminal | `scripts/agentic-flow:174-186, 357` |
| Candidate resolution | `upgrade --merged <path>` sets `accepted=` to the recorded offer, removes every candidate for the path and drops their ownership rows | `payload-apply.sh:665-688` |
| Promotion | The version advances when no `.agentic-new*` file remains and guards are active; otherwise the candidate version is written | `scripts/agentic-flow:440-455` |
| Who runs `upgrade_cmd` | The **installed** CLI. It sources the fetched release's `payload-apply.sh` (`PAYLOAD_ENTRY=2`). Only pre-0.20 installs re-exec the fetched CLI | `scripts/agentic-flow:307`, `payload-apply.sh:9-16` |
| New config keys | `config init --missing` appends commented entries and never edits a line. Nothing runs it after an upgrade | `config-data.pl:433-456` |
| Stations | `roles set <station> <cli> [--scope project\|operator]` validates the row, requires the profile file and warns about the `opencode` and same-model accepted risks | `scripts/lib/roles.sh:90-150` |
| Plan defaults | `config set <key> <value>` validates against `config/config-keys.tsv`. Agents are denied it | `config-data.pl:458`, `config/command-policy.tsv:49-56` |
| Probes | `doctor --stations` launches each assigned CLI once under its native policy | `scripts/lib/probe.sh:305-337` |
| Terminal tests | `uninstall_terminal` drives a real pty with Python's `pty` module | `scripts/tests/upgrade.sh:7-48` |

## Proposed approach

### Option A — prompt layers over existing commands (recommended)

- **One candidate walk**, `payload_walk_candidates <root>`, in `payload-apply.sh` next to
  `payload_acknowledge_merge`.
  - For each payload destination with an `offered=` record and a candidate, it prints a
    diff of the destination against the candidate (capped at 80 lines), then asks for
    `k`eep / `t`ake / `e`dit / `d`efer / `q`uit.
  - `k` acknowledges. `t` copies the candidate over the destination (bytes and mode),
    then acknowledges. `e` opens the editor on the destination and shows the menu again.
    `d`, `q` and EOF leave the path pending.
  - Acknowledging is the existing `payload_acknowledge_merge`, so the walk adds no record
    format.
  - `upgrade` calls it after the apply. `init.sh` calls it after export. Both use the
    existing promotion rules.
- **`upgrade` runs `config init --missing`** after every apply, with or without a
  terminal.
- **`agentic-flow setup`** is a terminal-only front end with no flags:
  - It offers a CLI per station and the plan-tier keys, and runs `roles set` and
    `config set` for the answers that changed.
  - It offers `doctor --stations`.
  - It prints the commands it ran, so the setup can be repeated without a terminal.
  - Outside a terminal it prints the command forms and exits 2.

Pros: every write still goes through a validator that exists and is tested today. The
only new behaviour is the prompting and two stamp promotions. Cons: the first upgrade
*to* this release runs 0.21's `upgrade_cmd`, so it shows no walk. Rerunning `upgrade`
shows it (decision 2).

### Option B — a separate `agentic-flow setup` that wraps `init.sh`, as the roadmap sketched

`init.sh` runs from the scaffold checkout, before any `agentic-flow` exists in the
target. A wrapper would need a second entry point in the scaffold and would duplicate
init's flags. It would also need the `--answers <file>` format, which has no user once
setup prints its own commands. **Not chosen**: init already prompts, and it can call the
target's `setup` at the end.

### Option C — re-exec the fetched CLI for the first upgrade (`PAYLOAD_ENTRY=3`)

This would show the walk on the 0.21 → 0.22 upgrade itself. It changes the bridge
condition every adopter's upgrade passes through, and it must carry `--yes` across the
re-exec, for one release's benefit. **Not chosen.** The CHANGELOG tells adopters to rerun
`upgrade` once.

### Existing libraries and tools

| Candidate | Covers | Maintenance / license | Size / transitive deps | Pros | Cons |
|-----------|--------|-----------------------|------------------------|------|------|
| Build it (`read`, `diff -u`, `$VISUAL`/`$EDITOR`) | Menus, diff preview, editing | Ours | ~150 lines of Bash | Matches `init.sh`'s prompts; no new tool | Plain text UI |
| `gum` | Styled menus | MIT, active | One Go binary | Nicer prompts | A new optional tool with two code paths to test; the roadmap allowed it as optional styling only |
| `dialog` / `whiptail` | Curses menus | GPL/LGPL | Not on stock macOS | Full-screen UI | Missing on macOS; hard to drive in tests |
| `git merge-file` / `git mergetool` | Three-way merge | Git | Already required | Real merges | Needs the base bytes, and the upstream record keeps only hashes. `mergetool` needs an index conflict |

### Versions
No runtime or dependency changes. Tests keep using `python3`'s `pty`, as `upgrade.sh`
already does.

**Recommendation:** Option A, in three steps. The walk and promotion come first, because
they change install records and fix a real trap. `setup` comes last, because it only calls
validated commands.

## Interface (before the implementation)

```
payload_walk_candidates <root>            # payload-apply.sh; caller has loaded the manifest
  walks: sorted payload destinations with an offered= record and ≥1 candidate
  candidate shown/taken: the one whose sha256 equals the offer, else the only one
  not walkable (listed "merge by hand: <path>"): no offer, or several candidates and none
    matching the offer
  menu: "[k]eep mine  [t]ake upstream  [e]dit  [d]efer  [q]uit"; anything else re-asks
  k → payload_acknowledge_merge <root> <path>
  t → cp -p <candidate> <dest>; payload_acknowledge_merge <root> <path>
  e → ${VISUAL:-${EDITOR:-vi}} <dest>; show the diff and menu again
  d → next path; q or EOF → stop, rest pending
  prints: "resolved N, pending M"; returns 0 (pending is not an error)

upgrade (terminal on stdin, no --yes):
  apply → upstream write → guard migration → walk → pending recount → stamp (existing)
upgrade (always, after apply): config init --missing via the root's scripts/lib/config.sh;
  a failure warns and does not fail the upgrade
upgrade with --yes or no terminal: no prompts; behaviour as today plus config init

init.sh (terminal, no --yes), after the token check:
  walk; if no .agentic-new* remains: write .agentic-flow-version (payload_stamp_version
  with 0 pending), mv .agentic-flow-stack-candidate → .agentic-flow-stack, then the
  existing installation-record refresh; then run scripts/agentic-flow setup in the target
init.sh with --yes or no terminal: as today, then print
  "Next: run scripts/agentic-flow setup in a terminal to choose stations and plan defaults."

agentic-flow setup                         # no flags but --help; root = find_root || git toplevel
  no terminal → print the command forms below, exit 2
  stations: for executor, reviewer: offer the CLIs in {claude, codex, opencode} whose
    profile under config/stations/ exists and whose binary is on PATH, plus manual;
    default = current assignment
  scope: [p]roject (committed, default) | [o]perator (only when origin is a github.com repo)
  plan keys: every plan-tier key in config/config-keys.tsv: summary, range, current value;
    empty keeps it; config set errors re-ask
  writes: roles set <station> <cli> --scope <scope> and config set <key> <value>,
    for changed answers only
  probe: "Run the station probes now? They launch each assigned CLI once. [Y/n]"
  prints: "Equivalent commands:" then one line per write and probe run
  exit: 0; 1 if a probe failed; 2 usage / no terminal
```

## Threat model (one paragraph)

There is no new trust boundary. Prompts read the operator's own terminal. `take` copies
bytes that `upgrade` or export already wrote from the recorded source, the same trust as
`upgrade --force` for that one file. `$EDITOR` and `$VISUAL` are the operator's own
environment. `setup` writes only through `roles set` and `config set`, which keep their
validation and accepted-risk warnings. `config set` is already denied to agents, so
`setup` gets the same deny rows. The walk runs only on a terminal, and agent shells have
none.

## Failure behavior

| External call | On timeout | On malformed response | On partial success |
|---------------|-----------|-----------------------|--------------------|
| `read` from the terminal | None; interactive | Unknown answer re-asks; EOF is `q` | Paths already resolved stay resolved; a rerun walks only the rest |
| `diff -u` | n/a | Binary or unreadable: print `(diff unavailable)` and still offer the menu | — |
| `$EDITOR` | None; interactive | A non-zero exit prints a warning and shows the menu again | The destination holds whatever the editor saved |
| `cp -p` then acknowledge | n/a | `cp` fails: report and leave the path pending | Interrupted after `cp`: the rerun classifies the path `same`, the candidate remains, and the walk offers it again |
| `config init --missing` | n/a | Exit ≠ 0: warn, keep the upgrade result | — |
| `roles set` / `config set` | n/a | Validation error: print it and re-ask | Earlier writes stay and are listed |
| `doctor --stations` | The probe's own timeouts | Reported per station | Setup exits 1 and names the failed station |

Bounds: the diff preview is capped at 80 lines. The walk visits at most the manifest's
destinations, and `payload_find_candidates` caps candidates at 2,000. Unknown answers
re-ask at most 5 times, then the path is deferred.

## Out of scope / What NOT to build in this pass

- `--answers <file>`. The printed equivalent commands replace it.
- `gum`, `dialog` or any TUI.
- Forge detection and a `forge` key. Only GitHub exists (area H).
- A visibility prompt. Area I has not added `repo.visibility`.
- Moving `.agentic-flow-assurance`, `-roles`, `-stack` and `-review-policy` into
  `.agentic-flow/config` (decision 1).
- Prompts for station model, effort, turns, budget or timeout. `roles set` flags cover them.
- Prompts for project and operator-tier keys (budgets, packet limit, turn cap).
  `config set` covers them.
- Labels and hooks in `setup`. `init.sh` already does both, and `doctor` reports them.
- A re-exec bridge for the first upgrade (Option C).
- Three-way merging. The record keeps only hashes.

## Open questions

None open. The owner accepted all four recommendations on 2026-11-28:

1. **Drop the dotfile consolidation from area D.** `feature-config-surface.md` deferred
   moving four dotfiles into `.agentic-flow/config` to "the wizards". Each file has its
   own format and reader: roles are whole TSV rows, and the review policy is the
   approver allowlist. Moving them changes every reader and replay-adjacent identity
   code, and it gives no adopter anything new. **Recommended:** drop it. Reconsider in the
   1.0 brief if a reader needs one file.
2. **First upgrade needs a rerun.** **Recommended:** accept, and say it in the CHANGELOG
   (Option C rejected).
3. **`setup` has no flags.** Its equivalent commands are the non-interactive path.
   **Recommended:** yes.
4. **Probe default `Y`.** The probe launches each assigned CLI once, which costs one call
   per station. **Recommended:** `Y`, because confirming auth is the point of setup.

---

# Part B — Implementation Brief

## Acceptance scenarios

Interactive scenarios run under the pty driver, generalised from `uninstall_terminal`
into a helper that answers prompts in order.

1. **No terminal.** `upgrade --yes`, and `upgrade` with stdin not a terminal, print no
   menu and leave every candidate. They write the candidate version as today and still
   append missing config keys. `setup` without a terminal prints the command forms and
   exits 2. `init.sh --yes` prints the setup hint and runs no prompt.
2. **Defer.** On a terminal, upgrade with two pending candidates. Answering `d` then `q`
   leaves both candidates and their `offered=` rows. `.agentic-flow-version` is
   unchanged, the candidate version is written, and the closing text says to rerun
   `upgrade` or use `--merged`.
3. **EOF.** Answering `k` on the first path, then closing stdin, resolves the first path
   only. A rerun on a terminal offers only the second.
4. **Not walkable.** A destination with a candidate but no `offered=` row, and one with
   two candidates neither matching the offer, are listed as `merge by hand`. Neither is
   prompted, and the version does not advance.
5. **Keep.** `k` on every path leaves each destination's bytes unchanged. The candidates
   and their ownership rows are removed, and `accepted=` equals the former offer. The
   version advances, the candidate version is removed, and the installation record is
   written. A later non-terminal upgrade from the same source reports the path `kept`
   and creates no candidate.
6. **Take.** `t` gives the destination the candidate's bytes and mode, then acts as keep.
   A later upgrade reports `same`.
7. **Edit.** With `EDITOR` set to a script that appends a line, `e` shows the menu again
   with a diff that includes the line. Then `k` keeps the edited file.
8. **Config keys.** An upgrade into a project whose config lacks a registry key appends
   that key, commented, and leaves every existing line byte-identical. A project with no
   config file gets the template. A failing config init only warns.
9. **First adoption.** `init.sh` on a terminal into a repo with `CLAUDE.md` and a
   `Makefile`: `k` on both writes `.agentic-flow-version`, removes the candidate version,
   writes `.agentic-flow-stack` with the chosen profile and removes the stack candidate.
   The installation record lists every active payload path, and `doctor.sh --check` has
   no pending-merge warning. Answering `d` instead leaves today's result.
10. **Stuck adoption.** In a repo where an earlier export left only the candidate version
    and the adopter deleted the candidates after merging, rerunning `init.sh` on a
    terminal re-offers those paths. `k` on each promotes as in scenario 9.
11. **Setup.** Fake `claude` and `codex` on `PATH`, no `opencode`. `opencode` is not
    offered. Choosing executor `codex` and reviewer `claude` at project scope writes and
    stages `.agentic-flow-roles`. Entering `9` for `review.max_bounces` is refused and
    re-asked, and `3` is written. Declining the probe runs no CLI. The printed commands,
    run without a terminal in a fresh copy, give byte-identical `.agentic-flow-roles` and
    `.agentic-flow/config`.
12. **Setup without origin.** Operator scope is not offered, and project scope works.
13. **Init calls setup.** `init.sh` on a terminal ends in `setup`'s first prompt.
14. **Policy.** `agentic-flow setup` is denied for agents in all three runtimes.

## Invariants

- No prompt without a terminal on stdin. `--yes` never prompts.
- The walk changes only the destination (take or edit), its candidates, and the upstream
  and ownership records, through `payload_acknowledge_merge`.
- Only an explicit `k` or `t` acknowledges. `d`, `q`, EOF, repeated unknown answers and
  failures never do.
- The version advances only by the existing rule: no `.agentic-new*` left and guards
  active.
- `config init --missing` never changes an existing line.
- `setup` writes only through `roles set` and `config set`. It never commits or pushes.
- 0.22's `payload-apply.sh` keeps every existing function signature, so 0.21's
  `upgrade_cmd` can still source it.
- Bash 3.2. No new required tool.

```agentic-flow-plan
format: 2
id: setup-upgrade-wizard
profile: strict
tracking: Plan: Setup and upgrade wizards
branch: configurability-phase-4
steps: f-1 f-2 f-3
policy: review.max_bounces=2 review.block_at=medium andon.station-infrastructure=hold
```

## Branch
Base: `main`. One branch and one PR for the whole brief: `configurability-phase-4`. Each
step lands as its own commit on that branch and closes its issue with `Fixes #N`.

## Definition of done (whole brief)
- Every step's DoD is met, and `make check` and `make test` are green.
- Scenarios 1–14 are covered by named tests.
- `ADOPTION.md` covers setup, the walk, the `--yes` path and the stuck-adoption rerun.
- `CHANGELOG.md` has a 0.22.0 entry that tells 0.21 adopters to rerun `upgrade` once.
  `VERSION` is `0.22.0`.
- A manual run of `init.sh` in a scratch repo with an existing `CLAUDE.md` ends with
  `.agentic-flow-version` and a completed `setup`.

## Verification commands
```bash
make check                  # per step
make test-one F=upgrade     # f-1, f-3: walk, config keys, setup
make test-one F=export      # f-2: init walk and promotion
make test-one F=hooks       # f-3: command-policy rows
make test                   # end of brief
```

---

## F-1 — Walk merge candidates in `upgrade` and add missing config keys
**Why first:** it changes install records, and f-2 reuses the walk.

**Approach:**
- Add `payload_walk_candidates` to `payload-apply.sh`, as in *Interface*. Read answers
  from stdin, and write prompts and diffs to stderr.
- Generalise the pty driver from `uninstall_terminal` into a `helpers.sh` function that
  takes the command and an ordered list of prompt and answer pairs. Move the uninstall
  test onto it.
- In `upgrade_cmd`, when stdin is a terminal and `--yes` was not given, call the walk
  after guard migration and before the pending recount. Guard the call with
  `declare -F` so a `--ref` to an older release skips it.
- After the apply, run `config init --missing` through `$root/scripts/lib/config.sh`. On
  failure, warn and continue.
- Replace the closing hint: rerun `scripts/agentic-flow upgrade` in a terminal to walk
  the candidates, or merge by hand and use `upgrade --merged <path>`.

**Test:** scenarios 1 (upgrade part), 2–8.

**DoD:** an upgrade on a terminal can finish with every candidate resolved and the
version advanced, and any upgrade adds missing config keys.
**Verify:** `make test-one F=upgrade`
**Risks:**
- `payload_acknowledge_merge` reloads and rewrites the upstream and ownership records.
  Call it only after `upgrade_cmd`'s own upstream write, and check that the installation
  record written afterwards still uses the manifest loaded for the apply.
- A preview of a candidate with a pending offer must not change the record (`k` and `t`
  only).
- Fixture counts may change. Measure them and update `config/test-budgets.tsv`, and
  recalibrate the `upgrade` wall ceiling from a measured run if needed.
**Red-first:** none
**Commit:** `Walk merge candidates in upgrade and add new config keys`

---

## F-2 — Walk candidates in `init.sh` and promote a merged first adoption
**Why second:** it fixes the adoption trap with f-1's walk. It needs no setup.

**Approach:**
- In `init.sh`, after the token check and only when `YES=false` and stdin is a terminal:
  1. If any `.agentic-new*` exists, load the manifest and call the walk.
  2. If none remains, call `payload_stamp_version` with 0 pending.
  3. If `Makefile` has no candidate left, move `.agentic-flow-stack-candidate` to
     `.agentic-flow-stack`.
  4. Let the existing installation-record block run (it requires no candidate version).
- Init's post-processed candidates (project name, stack-rendered `Makefile`) do not hash
  to the offer. The walk's "only candidate" rule covers them.
- Rerunning init over an existing adoption already re-offers differing files. Document
  that as the way out of a stuck adoption, with no new code.

**Test:** scenarios 9 and 10, and scenario 1's `--yes` path unchanged.

**DoD:** a first adoption into a repo with existing contracts can finish with
`.agentic-flow-version` and no hand-moved stamp.
**Verify:** `make test-one F=export`
**Risks:**
- `payload-apply.sh` starts with the 0.19 bridge check, which reads `FUNCNAME`. Init
  sources it at top level, so it must not trigger; keep it that way.
- Keep the `init.sh --help` `sed` range in step with the usage comment.
**Red-first:** `export` — scripts/tests/export.sh scripts/self-test.sh
**Commit:** `Walk merge candidates during init and promote a merged adoption`

---

## F-3 — Add `agentic-flow setup`, call it from `init.sh`, document and release
**Why last:** it only calls commands that already validate their input, and the release
notes describe all three steps.

**Approach:**
- Add a `setup` dispatcher entry and `scripts/lib/setup.sh`, as in *Interface*. It sources
  `roles.sh` and `config.sh` itself. Read plan-tier keys from the registry, never from a
  list in the script.
- At the end of interactive `init.sh`, run `scripts/agentic-flow setup` in the target.
  Otherwise print the hint.
- Add deny rows for `setup` in the same six forms as `uninstall`, regenerate the native
  rules, and update `docs/reference/command-policy-coverage.md`.
- Update the usage text, `ADOPTION.md` (setup; *Upgrading*: the walk, `--yes`, a rerun
  after the first upgrade; a stuck adoption) and `CHANGELOG.md`. Set `VERSION` to
  `0.22.0`.

**Test:** scenarios 1 (setup and init hint), 11–14.

**DoD:** `setup` on a terminal assigns stations and plan defaults and prints commands
that reproduce them. Agents cannot run it. The release documents all three steps.
**Verify:** `make test-one F=upgrade && make test-one F=hooks && make test-one F=export`
**Risks:**
- `roles set` at operator scope needs a github.com origin, so offer only project scope
  without one.
- Fake CLIs on `PATH` must not be probed by accident. Scenario 11 declines the probe, and
  a separate case answers `Y` with a fake that exits non-zero, expecting exit 1.
- `ADOPTION.md` and the usage text count toward the role-bundle word ceilings. Run
  `scripts/measure-harness.sh` before committing.
**Red-first:** none
**Commit:** `Add agentic-flow setup and release the setup and upgrade wizards`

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
