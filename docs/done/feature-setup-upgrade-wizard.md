<!-- TRIAGE (first pass · 2026-11-28) -->
> **Type:** Feature · **Status:** ✅ Done
> **Assurance:** Strict (changes how `upgrade` and `init.sh` write adopter files, the upstream record and the version stamps; adds a command-policy floor row; project baseline is Standard)
> Phase 4 of [harness configurability](product-harness-configurability.md) (area D). `upgrade` and `init.sh` walk each merge candidate on a terminal (keep, take, edit or defer) and advance the version once none is left. `upgrade` adds new config keys. A new `agentic-flow setup` chooses station CLIs and plan defaults through `roles set` and `config set`. Draft 7, written against `0.21.0` (`2fee56b`). Owner decisions recorded 2026-11-28: all four recommendations in *Open questions* accepted. Drafts 2–7 answer the first six reviews (see *Revision history*). Next: re-review, then owner approval.

# Feature — Setup and upgrade wizards

## Tracker
- [x] f-1 — #238; approved=12c2f240b6738a4e93af85a2d9d46ed0afc020b2; submissions=12c2f240b6738a4e93af85a2d9d46ed0afc020b2
- [x] f-2 — #239; approved=42f2c7139ddf400e83932ab62251b2198fbcdeb8; submissions=42f2c7139ddf400e83932ab62251b2198fbcdeb8
- [x] f-3 — #240; approved=f3986baae86d76313ff2a3afca5db2f629656588; submissions=f3986baae86d76313ff2a3afca5db2f629656588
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
| Guard migration | `migrate_guards` validates the installed Claude and Codex registrations and `config/command-policy.tsv` against the release, then renders and checks the native policy. A failure leaves the upgrade pending | `scripts/lib/guard-migration.sh:54-79` |
| Rerunning init | Export writes a suffixed raw candidate (`<dest>.agentic-new.<version>.<hash>`) when an earlier, rendered `<dest>.agentic-new` differs. Init renders only the unsuffixed files (project name, Claude-only, review-policy owner, stack `Makefile` and CI template) | `payload-apply.sh:694-724`, `init.sh:270-315` |
| Scope exclusions | A pending export writes neither `.agentic-flow-installation` nor `.agentic-flow-scopes-excluded`. `payload_resolve_installation` takes requested exclusions as its third argument, but init's refresh does not pass them, so the refresh would expect every scope | `payload-apply.sh:164-200`, `init.sh:326-333` |
| Roles without an origin | `roles_cmd` loads the operator layer before it parses `--scope`. The operator path needs a github.com origin, so even `--scope project` exits 2 in a repo without one | `scripts/lib/roles.sh:44-63, 90-93` |
| Non-terminal `upgrade` | Without `--yes` it dies before fetching or writing, and a regression test requires the project to stay unchanged | `scripts/agentic-flow:174-186` |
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
  - A caller that renders candidates defines `payload_walk_render`. The walk then shows
    and takes a copy rendered from the candidate that matches the current offer, never a
    stale or raw file.
  - `upgrade` calls it after the apply and **before** guard migration, so the guards are
    verified against the files being promoted. `init.sh` calls it after export. Both use
    the existing promotion rules.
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
shows it (decision 2). The rerun needs the new CLI to be active. If the adopter edited
`scripts/agentic-flow`, the first upgrade leaves it as a candidate. The adopter merges it
and runs `upgrade --merged scripts/agentic-flow` before the rerun, and the release notes
say so. A third small change is to `roles_cmd`, so that project-scope writes work in a
repo without an origin.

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
payload_walk_candidates <root> [<hand-only path>...]   # payload-apply.sh; manifest loaded
  walks: sorted payload destinations with an offered= record and ≥1 candidate
  source candidate: the one whose sha256 equals the offer, else the only one
  not walkable (listed "merge by hand: <path>"): a hand-only path, no offer, or several
    candidates and none matching the offer
  shown/taken: if the caller defined payload_walk_render <dest> <source> <out> and it
    returns 0 → <out> (a temp file, mode copied from the source); else <source>.
    A render failure lists the path as "merge by hand" and leaves it pending
  menu: "[k]eep mine  [t]ake upstream  [e]dit  [d]efer  [q]uit"; anything else re-asks
  k → payload_acknowledge_merge <root> <path>
  t → cp -p <shown> <dest>; payload_acknowledge_merge <root> <path>
  e → ${VISUAL:-${EDITOR:-vi}} <dest>; show the diff and menu again
  d → next path; q or EOF → stop, rest pending
  prints: "resolved N, pending M"; returns 0 (pending is not an error)

upgrade (terminal on stdin, no --yes, not bridged):
  confirm → apply → upstream write → walk → config init --missing → guard migration
    → pending recount → stamp
  hand-only paths: .claude/settings.json and .codex/hooks.json, the registrations
    upgrade already keeps from --force and migrate_guards rewrites only after
    activation passes. The walk never changes them. The list stays in upgrade_cmd,
    in the installed CLI, next to its existing --force case; the fetched library
    only receives it as arguments
upgrade with --yes, or with --force, or a bridged run (--confirmed, from a pre-0.20 CLI):
  no walk; apply → upstream write → config init --missing → guard migration → as today
upgrade without --yes and without a terminal (with or without --force): unchanged —
  dies before fetching or writing
config init --missing: via the root's scripts/lib/config.sh, after candidate resolution,
  so a registry taken in the walk is read; a failure warns and does not fail the upgrade

export (export.sh, and init through it), when .agentic-flow-upstream exists:
  a destination whose accepted= equals the incoming upstream hash is classified kept,
  as in upgrade: no candidate, no new offer. accepted= is whatever payload_apply_entry
  already resolves: an explicit acknowledgement, or an offer whose candidates were
  deleted, which upgrade has always treated as acknowledged. Export and upgrade
  therefore read the record the same way
export promotion: pending = files classified candidate/pending, plus 1 if any
  .agentic-new* file remains under the target (upgrade's existing check). So a path
  classified same with its candidate still on disk keeps the version pending

init.sh (terminal, no --yes), after the token check:
  define payload_walk_render for the paths init renders (CLAUDE.md, AGENTS.md, Makefile,
    templates/ci/ci.yml, .agentic-flow-review-policy), reusing init's own rendering on
    the temp copy; walk with the same two hand-only paths, written as init's own
    literal (.claude/settings.json, .codex/hooks.json). The operator merges those by hand and
    deletes the candidate. The next init then reads the offer as acknowledged (above)
    and can promote
  if no .agentic-new* remains, in this order:
    1. payload_resolve_installation with init's requested exclusions (--claude-only →
       codex opencode), manifest load, payload_write_installation
    2. only if 1 succeeded: payload_stamp_version with 0 pending, which writes
       .agentic-flow-version and removes the candidate version
    3. mv .agentic-flow-stack-candidate → .agentic-flow-stack
  then, if the target is the top level of its Git work tree, run
  scripts/agentic-flow setup there
init.sh with --yes, no terminal, a target outside Git (git init declined), or a target
  nested below its Git top level: as today, then print
  "Next: run scripts/agentic-flow setup in a terminal to choose stations and plan defaults."
  (outside Git, prefixed with "After git init and adding a GitHub origin,"; nested,
  "setup supports only a Git top-level adoption; use roles set and config set")

agentic-flow setup                         # no flags but --help
  root: the project holding the invoked CLI (dirname of the resolved scripts/agentic-flow,
    then ..), never a stamp lookup. Refuse (exit 2) unless that root is the Git top
    level of the working directory, the one doctor --stations probes. So setup runs
    only from inside its own top-level project: a nested child (pending or installed)
    and another repo's CLI invoked by path or symlink are both refused before any write
  delegated commands: run with cwd = root, so roles, config and the probe resolve the
    project setup validated
  no terminal → print the command forms below, exit 2
  scope (asked first): [p]roject (committed, default) | [o]perator (only when origin is a
    github.com repo)
  stations: for executor, reviewer: offer the CLIs in {claude, codex, opencode} whose
    profile under config/stations/ exists and whose binary is on PATH, plus manual;
    default = that scope's row, else the effective assignment
  override check, after the writes: for each station whose effective CLI (roles_load)
    differs from the answer, print "operator override: <station> uses <cli>; remove it
    with scripts/agentic-flow roles unset <station> --scope operator". The probe prompt
    names the effective CLI per station
  plan keys: every plan-tier key in config/config-keys.tsv: summary, range, current value;
    empty keeps it; config set errors re-ask
  writes: roles set <station> <cli> --scope <scope> and config set <key> <value>,
    for changed answers only
  probe: "Run the station probes now? They launch each assigned CLI once. [Y/n]"
  prints: "Equivalent commands (run from <root>):" then one scripts/agentic-flow line
    per write and probe run
  exit: 0; 1 if a probe failed; 2 usage / no terminal / root mismatch

roles_load without a github.com origin: the operator layer is empty (as config's is);
  roles set --scope operator still exits 2 with today's message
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
- Walking `.claude/settings.json` and `.codex/hooks.json`. They stay hand-merged, as
  today, because they hold the live guards until migration replaces them.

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

## Revision history
- **Draft 2 (2026-11-28)**, answering the first review:
  1. The walk now runs before guard migration, so the guards are verified against the
     promoted files (scenario 9).
  2. A `payload_walk_render` hook renders the candidate that matches the offer, so a
     deferred adoption's rerun never installs raw templates (scenario 11).
  3. Init passes its requested exclusions to the record refresh, and stamps the version
     only after the record is written (scenario 12).
  4. `roles_load` treats a missing origin as an empty operator layer, so project-scope
     `roles set` works without one (scenario 16).
  5. The release notes cover an edited `scripts/agentic-flow` (scenario 14).
  6. Scenario 1 keeps the non-terminal refusal of a bare `upgrade`.
- **Draft 3 (2026-11-28)**, answering the second review:
  1. The walk never touches `.claude/settings.json` or `.codex/hooks.json`. They are
     listed for a hand merge, as today, so the live guards stay until `migrate_guards`
     replaces them after activation passes (scenario 9).
  2. Export applies upgrade's `kept` rule when an upstream record exists, so an
     acknowledged path is not re-offered for the same upstream bytes (scenario 19).
  3. Bridged pre-0.20 runs never walk, so the dropped `--yes` cannot open a menu
     (scenario 20). This is subtraction instead of forwarding the flag.
  4. Init runs `setup` only inside a Git work tree, and prints the hint otherwise
     (scenario 17).
  5. `config init --missing` runs after the walk and before guard migration, so a
     registry taken in the walk is read (scenario 8).
- **Draft 4 (2026-11-28)**, answering the third review:
  1. Export's `kept` rule now explicitly uses the `accepted=` value that apply already
     resolves, so export reads a deleted candidate as accepted, as `upgrade` always has.
     This is a deliberate consistency choice, not a new distinction. Scenario 13 is
     rewritten: a merged, deleted candidate promotes without a prompt, and a changed
     upstream is offered again.
  2. Export counts `.agentic-new*` files still on disk before stamping, as `upgrade`
     does (scenario 21).
  3. Init walks with the same hand-only guard paths, from one shared list. A first
     adoption resolves them by a hand merge and deleting the candidate (scenario 22).
  4. `setup` and init's automatic call require the target to be the Git top level, so
     roles, config and the probe act on one project (scenario 17).
- **Draft 5 (2026-11-28)**, answering the fourth review:
  1. `setup` takes its root from the invoked CLI's location, not a stamp lookup, so a
     pending nested child can't resolve to its parent. Scenario 17 covers a pending and
     an installed child.
  2. The promotion invariant keeps `--force`'s existing override, and `--force` never
     walks (scenario 23).
  3. Scenario 21 uses a path whose live bytes equal upstream, so only the new disk check
     keeps it pending.
- **Draft 6 (2026-11-28)**, answering the fifth review:
  1. `setup` also requires the working directory's Git top level to be its CLI's root.
     It runs the delegated commands from that root, and its replay commands name it, so
     another repo's CLI invoked by path or symlink is refused (scenario 17).
  2. Rolled back draft 4's shared guard list in `payload-apply.sh`. The list stays in
     the installed `upgrade_cmd` next to its existing `--force` case, so a forced
     upgrade to an older ref keeps both exceptions. Init writes its own literal
     (scenario 23).
  3. The interface says `--force` without a terminal still needs `--yes`.
- **Draft 7 (2026-11-28)**, answering the sixth review: `setup` asks for the scope
  first and defaults each station to that scope's row. After writing, it names any
  operator override and the command that removes it, and the probe prompt names the
  CLI it will actually launch (scenario 15).

---

# Part B — Implementation Brief

## Acceptance scenarios

Interactive scenarios run under the pty driver, generalised from `uninstall_terminal`
into a helper that answers prompts in order.

1. **No terminal.**
   - `upgrade` without `--yes` and without a terminal still dies before fetching, and
     the project is unchanged (the existing regression test).
   - `upgrade --yes`, on a terminal or not, prints no menu and leaves every candidate. It
     writes the candidate version as today and appends missing config keys.
   - `setup` without a terminal prints the command forms and exits 2.
   - `init.sh --yes` prints the setup hint and runs no prompt.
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
8. **Config keys.**
   - An upgrade into a project whose config lacks a registry key appends that key,
     commented, and leaves every existing line byte-identical.
   - A project with no config file gets the template.
   - A failing config init only warns.
   - When the release adds a key and the adopter's edited `config/config-keys.tsv` lands
     as a candidate, taking it in the walk appends the new key in the same invocation.
9. **Guards follow the walk.**
   - The installed `config/command-policy.tsv` differs from the release and lands as a
     candidate. Taking it in the walk lets the guard migration that follows pass, and the
     version advances in the same invocation.
   - A pending `.claude/settings.json` candidate is listed as `merge by hand`, never
     prompted, and the live file is byte-identical after the walk. With policy activation
     forced to fail, the upgrade stays pending, and the existing guard-preservation
     assertions still pass: the old registrations block as before.
10. **First adoption.** `init.sh` on a terminal into a repo with `CLAUDE.md` and a
    `Makefile`: `k` on both writes `.agentic-flow-version`, removes the candidate
    version, writes `.agentic-flow-stack` with the chosen profile and removes the stack
    candidate. The installation record lists every active payload path, and
    `doctor.sh --check` has no pending-merge warning. Answering `d` instead leaves
    today's result.
11. **Defer, rerun, take.** As scenario 10, but `d` on both. A second `init.sh` creates
    suffixed raw candidates. `t` on both installs a `CLAUDE.md` with the project name
    filled and no unfilled placeholder, and a `Makefile` equal to the stack profile's
    rendering. Every candidate for both paths is removed.
12. **Claude-only promotion.** `init.sh --claude-only` on a terminal into a repo with
    `CLAUDE.md`: after `k`, the installation record has no Codex or OpenCode path,
    `.agentic-flow-scopes-excluded` lists `codex` and `opencode`, and
    `.agentic-flow-version` exists. If the record write fails (the destination made
    unwritable), the version stamp is not written.
13. **Stuck adoption.** In a repo where an earlier export left only the candidate version
    and the adopter merged and deleted the candidates, rerunning `init.sh`, with or
    without a terminal, offers none of those paths. Their offers are read as accepted,
    as `upgrade` does, and the version is stamped. A path whose upstream changed between
    the two runs is offered again.
14. **Customized CLI.** An adopter-edited `scripts/agentic-flow` lands as a candidate
    after `upgrade --yes`. Following the release notes (copy the candidate, run
    `upgrade --merged scripts/agentic-flow`, then `upgrade` on a terminal) shows the menu
    for the remaining candidates.
15. **Setup.** Fake `claude` and `codex` on `PATH`, no `opencode`. `opencode` is not
    offered. Choosing executor `codex` and reviewer `claude` at project scope writes and
    stages `.agentic-flow-roles`. Entering `9` for `review.max_bounces` is refused and
    re-asked, and `3` is written. Declining the probe runs no CLI. The printed commands,
    run without a terminal in a fresh copy, give byte-identical `.agentic-flow-roles` and
    `.agentic-flow/config`. With an operator row making `claude` the reviewer, choosing
    `codex` at project scope stages the `codex` row. The effective reviewer stays
    `claude`, the override line is printed, and the probe prompt names `claude`.
16. **Setup without origin.** In a Git repo with no remote, operator scope is not
    offered. Choosing stations writes `.agentic-flow-roles` and stages it (checked with
    `git diff --cached --name-only`). The printed `roles set … --scope project` command
    exits 0 there too, and `--scope operator` exits 2.
17. **Init calls setup.**
    - `init.sh` on a terminal into a Git top level ends in `setup`'s first prompt.
    - Declining `git init` for a target outside Git skips setup, prints the hint, and
      exits 0.
    - A target nested below a parent repo's top level skips setup and prints the
      nested hint.
    - The parent has an installed stamp. With the child pending (candidate stamp only),
      and again with the child installed, the child's `scripts/agentic-flow setup` exits
      2. The parent's `.agentic-flow-roles` and `.agentic-flow/config` are unchanged.
    - From inside repo B, running repo A's `setup` by absolute path, and through a
      symlink on `PATH`, exits 2. Neither repo's roles or config changes, and no probe
      runs.
18. **Policy.** `agentic-flow setup` is denied for agents in all three runtimes.
19. **Mixed resume.** As scenario 10, but `k` on `CLAUDE.md` and `d` on `Makefile`. A
    second `init.sh` creates no `CLAUDE.md` candidate. Its `accepted=` row is unchanged,
    and it has no `offered=` row. Only `Makefile` is offered, and `t` promotes as in
    scenario 10. A re-export after the release changes `CLAUDE.md` upstream does offer it.
20. **Bridged run.** A pre-0.20 CLI fixture runs `upgrade --yes` on a terminal. It
    bridges with `--confirmed`, shows no menu, and leaves candidates as today.
21. **Interrupted take.** An unrendered path (`scripts/doctor.sh`) holds bytes identical
    to upstream, but its candidate and `offered=` row remain, as after an interrupted
    `t`. Every other path is settled. A rerun of `init.sh --yes` classifies it `same`,
    yet writes no `.agentic-flow-version`; only the disk check keeps it pending. On a
    terminal, the walk offers it, and `k` promotes.
22. **Guard files at adoption.** `init.sh` on a terminal into a repo with its own
    `.claude/settings.json`: the walk lists it as `merge by hand`, never prompts, and
    leaves it byte-identical, and no version is stamped. After the adopter merges it and
    deletes the candidate, a rerun stamps the version.
23. **Force.** `upgrade --yes --force` keeps today's override. With a pending
    `.claude/settings.json` candidate and guards active, it writes
    `.agentic-flow-version`, leaves that candidate in place, and shows no walk. If guard
    migration is pending, it does not stamp. `--force` without `--yes` and without a
    terminal still dies before fetching. `upgrade --yes --force --ref <ref>`, where the
    fixture ref's library has no walker, with activation forced to fail: both
    registrations are byte-identical, and the version is not stamped.

## Invariants

- No prompt without a terminal on stdin. `--yes` and bridged runs never prompt.
- The walk changes only the destination (take or edit), its candidates, and the upstream
  and ownership records, through `payload_acknowledge_merge`. It never changes
  `.claude/settings.json` or `.codex/hooks.json`, which only `migrate_guards` rewrites,
  after activation passes.
- An offer once acknowledged is not offered again by export or upgrade until the
  upstream bytes change. Acknowledged means `k`, `t`, `--merged`, or deleting every
  candidate, as `upgrade` already reads it. Export and upgrade read the record the
  same way.
- Without `--force`, no version stamp is written while any `.agentic-new*` file remains,
  whether by export, init or upgrade. `--force` keeps its existing override, except while
  guard migration is pending.
- Both `init.sh` and `upgrade` walk with the two guard registrations as hand-only paths.
- Only an explicit `k` or `t` acknowledges. `d`, `q`, EOF, repeated unknown answers and
  failures never do.
- The version advances only by the existing rule: no `.agentic-new*` left and guards
  active. Guards are verified after the walk, against the files being promoted.
- Init writes `.agentic-flow-version` only after the installation record for its
  requested scopes has been written.
- What the walk shows and takes is rendered from the candidate matching the current
  offer, never from a stale or raw candidate.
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
- Scenarios 1–23 are covered by named tests.
- `ADOPTION.md` covers setup, the walk, the `--yes` path and the stuck-adoption rerun.
- `CHANGELOG.md` has a 0.22.0 entry. It tells 0.21 adopters to rerun `upgrade` once, and
  to merge an edited `scripts/agentic-flow` and run `--merged` on it first.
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
- Include the `payload_walk_render` hook, as in *Interface*. Upgrade does not define it.
- In `upgrade_cmd`, call the walk after the upstream write and **before**
  `migrate_guards`, so guard migration checks what the walk left. Call it only when all
  of these hold:
  - stdin is a terminal;
  - neither `--yes` nor `--force` was given;
  - the run is not bridged (`--confirmed`). A pre-0.20 bridge does not forward `--yes`,
    and those adopters rerun anyway.

  Pass `.claude/settings.json` and `.codex/hooks.json` as hand-only paths, the same two
  that the `--force` loop already protects. Keep the list in `upgrade_cmd` itself, next
  to that `--force` case, never in the fetched library, so an older `--ref` keeps both
  exceptions. Guard the call with `declare -F` so a
  `--ref` to an older release skips it. Leave the non-terminal confirmation refusal as
  it is.
- Run `config init --missing` through `$root/scripts/lib/config.sh` after the walk (or
  straight after the upstream write when there is no walk) and before guard migration.
  On failure, warn and continue.
- Replace the closing hint: rerun `scripts/agentic-flow upgrade` in a terminal to walk
  the candidates, or merge by hand and use `upgrade --merged <path>`.

**Test:** scenarios 1 (upgrade part), 2–9, 14, 20 and 23.

**DoD:** an upgrade on a terminal can finish with every candidate resolved and the
version advanced, and any upgrade adds missing config keys.
**Verify:** `make test-one F=upgrade`
**Risks:**
- `payload_acknowledge_merge` reloads and rewrites the upstream and ownership records.
  Call it only after `upgrade_cmd`'s own upstream write, and check that the installation
  record written afterwards still uses the manifest loaded for the apply.
- `migrate_guards` reads files that the walk can change, such as
  `config/command-policy.tsv`. Never cache its inputs from before the walk.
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
- Refactor init's rendering (project name, Claude-only block, review-policy owner, stack
  `Makefile` and CI template) into functions that take an input and an output file. The
  existing calls on `<dest>.agentic-new` keep their behaviour.
- Define `payload_walk_render` with those functions for the five rendered paths. A
  rerun's suffixed raw candidate is then rendered before it is shown, and a stale
  unsuffixed one is never shown.
- Walk with the same two hand-only guard paths, as init's own literal.
- After the token check, and only when `YES=false` and stdin is a terminal, call the walk
  if any `.agentic-new*` exists. If none remains, promote in the *Interface* order:
  1. Write the installation record. Pass `--claude-only`'s exclusions as
     `payload_resolve_installation`'s third argument, because a pending export left no
     scope record to resolve them from.
  2. Only after that succeeds, stamp the version.
  3. Then promote the stack stamp.
- In `payload_apply_entry`, apply upgrade's `kept` rule in export mode too, when an
  upstream record exists: a destination whose `accepted=` equals the incoming upstream
  hash is kept, with no candidate and no new offer. Use the `accepted=` value the
  function already resolves, including the existing rule that a deleted candidate
  accepts its offer. Export and upgrade then agree. The acknowledgement from an earlier
  walk, or a hand merge whose candidate was deleted, survives a rerun for the same
  upstream bytes. Leave the `overwrite` rule upgrade-only, so export still never
  replaces a file.
- In `export.sh`, count an `.agentic-new*` file still under the target as pending
  before stamping, as `upgrade` already does.
- Document a rerun of init as the way out of a stuck adoption: merge, delete the
  candidates, rerun.

**Test:** scenarios 10–13, 19, 21 and 22, and scenario 1's `--yes` path unchanged.

**DoD:** a first adoption into a repo with existing contracts can finish with
`.agentic-flow-version` and no hand-moved stamp.
**Verify:** `make test-one F=export`
**Risks:**
- `payload-apply.sh` starts with the 0.19 bridge check, which reads `FUNCNAME`. Init
  sources it at top level, so it must not trigger; keep it that way.
- Keep the `init.sh --help` `sed` range in step with the usage comment.
- The export `kept` rule changes re-export of a locally edited file whose upstream is
  unchanged: it no longer gets a candidate. Update the export tests that expected one,
  and keep the first-export and changed-upstream cases offering a candidate.
- Deleting a candidate without merging also counts as accepting its offer, as in
  `upgrade` today. Say so in `ADOPTION.md`; do not add a separate acceptance record.
**Red-first:** `scripts/self-test.sh --only export` — scripts/tests/export.sh scripts/self-test.sh
**Commit:** `Walk merge candidates during init and promote a merged adoption`

---

## F-3 — Add `agentic-flow setup`, call it from `init.sh`, document and release
**Why last:** it only calls commands that already validate their input, and the release
notes describe all three steps.

**Approach:**
- Add a `setup` dispatcher entry and `scripts/lib/setup.sh`, as in *Interface*. It sources
  `roles.sh` and `config.sh` itself. Read plan-tier keys from the registry, never from a
  list in the script.
- In `roles_load`, treat a missing or non-github.com origin as an empty operator layer,
  as `config_operator_path` already does. `roles set --scope operator` still refuses
  with today's message.
- At the end of interactive `init.sh`, run `scripts/agentic-flow setup` in the target
  only when the target is its Git top level. Otherwise (outside Git, `git init`
  declined, or nested), and with `--yes` or no terminal, print the matching hint.
- `setup`'s root is the project of the invoked CLI, resolved through symlinks as
  `status` does, and never a stamp lookup. It must equal the working directory's Git
  top level; otherwise `setup` exits 2 before any write. Run the delegated `roles`,
  `config` and `doctor --stations` with that root as the working directory, and print
  the replay commands as `scripts/agentic-flow …` lines to run from that root.
- Add deny rows for `setup` in the same six forms as `uninstall`, regenerate the native
  rules, and update `docs/reference/command-policy-coverage.md`.
- Update the usage text, `ADOPTION.md` (setup; *Upgrading*: the walk, `--yes`, a rerun
  after the first upgrade; a stuck adoption) and `CHANGELOG.md`. Set `VERSION` to
  `0.22.0`.

**Test:** scenarios 1 (setup and init hint), 15–18. Existing `roles` tests with an
origin still pass.

**DoD:** `setup` on a terminal assigns stations and plan defaults and prints commands
that reproduce them. Agents cannot run it. The release documents all three steps.
**Verify:** `make test-one F=upgrade && make test-one F=hooks && make test-one F=export`
**Risks:**
- An empty operator layer must not hide a real override. Only a missing or
  non-github.com origin makes it empty. Any other operator-path error still fails.
- Fake CLIs on `PATH` must not be probed by accident. Scenario 15 declines the probe, and
  a separate case answers `Y` with a fake that exits non-zero, expecting exit 1.
- `ADOPTION.md` and the usage text count toward the role-bundle word ceilings. Run
  `scripts/measure-harness.sh` before committing.
**Red-first:** none
**Commit:** `Add agentic-flow setup and release the setup and upgrade wizards`

---

## Status / Implementation status
- **Evidence schema:** v2
- **Tracking issue:** url=https://github.com/wabkebab/agentic-flow/issues/237
- **Approval:** status=approved; by=wabkebab; at=2026-11-28; rev=bd631f770c9ce714cd3a21c304f96009ce335909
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
