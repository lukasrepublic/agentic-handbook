# WORKFLOW — the agentic SDLC

How work moves through this workspace, phase by phase. The **phases are the factory's
verbs** (the Foundry plugin); this doc is the **orchestration + the artifact registry** —
what each phase consumes/produces and where it lives in the workspace.

## The pipeline

```
 phase            what happens                                   the verb / mechanism
 ─────            ────────────                                   ────────────────────
 0 INTAKE         fuzzy input → discovery → atomic spec          /foundry:spec-new
 1 SPEC-REVIEW    pre-lints + three fresh-context lenses,        /foundry:spec-review
                  one remediation round                          (mandatory; the floor)
 2 READY          spec meets the Definition of Ready: review      commit the spec
                  done, testable acceptance criteria covered by
                  checks, Done check defined; its current
                  content is committed. This is the approval
                  gate before work starts. A small change may
                  use the **charter**, a one-page Goal/AC/
                  Done-when/Escalate-when spec size; it passes
                  the same spec review.                          (approval gate; NO skip)
 3 SHAPE          bundle atoms into a release manifest           /foundry:release
 4 IMPLEMENT      build the Story against the Ready spec         /foundry:dispatch |
                  or charter. Attended work runs in a normal     /foundry:command-deck
                  session (`/foundry:dispatch`). For unattended
                  runs, `/foundry:command-deck` arms a
                  recurring watcher that drives one release
                  (status|stop|restart|tick|prompt).
 5 FLOOR          required checks + branch protection (the      the merge floor ·
                  merge floor) admit the merge.                  /foundry:merge-when-green
                  `/foundry:merge-when-green` replaces a
                  hand-rolled sleep-then-poll loop around one    (platform-enforced, honestly
                  PR's checks.                                   tiered; plugin docs/merge-floor.md)
 6 CERTIFY        acceptance testing: deploy the release once,   /foundry:certify-local
                  run every Story's real journeys against that
                  instance (outcome evals on the running app)
 7 SIGN-OFF       the operator tests and accepts — a recorded    /foundry:release accept
                  practice note, never a machine gate
 8 CLOSEOUT       learnings + deploy observation                 /foundry:retro ·
                                                                 /foundry:deploy-status
```

One hard gate (**the merge floor**: required checks + branch protection), a Definition of Ready
before work starts, one honest tail (**acceptance testing** with the certify commands, then
**sign-off**). Phase 2 is the boundary between "intent" and "Ready spec" — nothing
past it is built without it.

**A spec is for a NEW feature.** Foundry is spec-first: the spec drives the build, then the code
takes over. After the work is Done (every AC has a test, CI green, operator sign-off) and released,
code and tests are the source of truth. A shipped spec is a frozen historical record. A later change
gets a new spec. Nothing reconciles specs back to code.

## Release completeness

`/foundry:cut-release` drives every step of a release. Run it with `--next` to see the next step.
Run it with `--verify-complete` to print a checklist. A finished release ends the checklist with
`RELEASE-COMPLETE`. The tag workflow creates the GitHub Release. Each CHANGELOG entry cites the
docs that the release changed.

Every release ends with a release retro (`/foundry:retro`). Run it after `/foundry:release close`, or
after the tag when you cut with `/foundry:cut-release`. It writes `.foundry/retro/<key>/analysis.json`.
Under `retro.release_source: release-closed` the key is the release id; under `tag-pin` it is the tagged
version. For a `completed` release, `foundry_release.py status <id> --project-dir <dir>` prints
`retro: done <key>`, `retro: missing <key>` or `retro: no key <reason>`. The cut-release checklist reads
`.foundry/retro/X.Y.Z/analysis.json` for the version, and reports `retro` as `FAIL` until that file exists;
`--allow-skipped retro` records a skip, only on the operator's instruction. The retro reports, and it never blocks a close
or a tag push. It can also record the findings of Claude Code's harness audits
(`/claude-api prompt-audit`, `/claude-api harness-audit`, `/doctor prompt-audit`, `/skill-doctor`) with
`foundry-outcome.py audit`. Only a deferred finding on a plugin file becomes a learning item.

## Spec skills

- `/foundry:spec-new` turns a fuzzy ask into an atomic spec.
- `/foundry:spec-extract` extracts a candidate spec from existing code.
- `/foundry:spec-review` reviews a spec before it is Ready.
- `/foundry:spec-grounding` checks that each acceptance contract matches the system state.

`/foundry:spec-new`, `/foundry:spec-extract` and `/foundry:dev-discover` read your architecture
skills before they read the code. Every spec has an `## Architecture conformance` section. See
[`docs/CONVENTIONS.md`](docs/CONVENTIONS.md#architecture-conformance).

## Git discipline — one worktree/branch per atom, one PR per release to `main`

Restated here from the plugin's `context/branch-discipline.md` (the canonical source — treat a
paraphrase found anywhere else, including an older copy of this section, as stale):

1. **One worktree, one branch, per atom** — `atom/<id>`, cut from the release's own
   `release/<version>` integration branch (created from `main` at `/foundry:spec-new`'s last
   step), never from `main` directly and never shared by two atoms.
2. **Local-green before the first push** — the atom's full local suite + `foundry-doctor.py`
   pass before the first `git push`; one push per atom, never a work-in-progress push. The full local
   suite is every command that the required CI jobs run (read them from the CI workflow files), not
   only the tests for the changed files.
3. **The atom's PR targets the release branch, not `main`** — `gh pr create --base
   release/<version>` whenever the release manifest names an `integration_branch`.
   `/foundry:merge-when-green` refuses a PR whose base is `main` in that case (remediation:
   `gh pr edit <n> --base release/<version>`).
4. **`main` receives ONE PR per release** — `release/<version>` → `main`, once every atom has
   landed on the release branch, so a per-merge deploy trigger on an adopter's app repo fires
   once per release, not once per atom. **Hotfixes are the one exception:** `hotfix/<id>` →
   `main` directly, stated in the hotfix PR's own body.
5. **Delete after `origin` contains the merge, never before** — a premature delete closes the
   PR instead of merging it. `git worktree remove`, then `git branch -d`, then `git push origin
   --delete <branch>`.
6. **The release branch itself is deleted the same way**, after its own PR to `main` merges and
   the release's tag exists.

The codified cleanup sweep for rules 5/6 is `scripts/foundry-worktree-gc.py --dry-run` (always
first — read-only) then `--apply` (deletes only the `merged` class, by real git ancestry). Full
detail + the worked adopter example: the plugin's `docs/how-to/branching-and-cleanup.md`.

## Artifact registry (what lives where)

| Phase | Artifact | Location (in this workspace) |
|---|---|---|
| 0 | atomic spec (human-readable) | `specs/features/<product>/<domain>/<capability>/feat-*.md` |
| 0–1 | LLM-friendly functional spec (AC-IDs, normative region) | same file (the `<!-- normative -->` region) |
| 1 | review evidence | `.foundry/` (runtime, gitignored) — the review applies to the spec content it read; a later edit needs a new review |
| 2 | Ready spec + acceptance contract | `…/acceptance-contract.yaml` (committed; `Status: Draft \| Ready \| Done` in the spec) |
| 3 | release manifest | `.foundry/releases/<id>/release.yaml` (`<id>` is an `[a-z0-9-]+` slug — the factory resolves this exact path; a manifest anywhere else is never found). Companions alongside it: `specs.txt`, `dependency-graph.md`, `release-notes.md`. Optional field `integration_branch` names the release's own branch (e.g. `release/1.16.0`) — consumed by `/foundry:merge-when-green`'s base-branch refusal and the cut-release R→R2→tag flow. |
| 3–4 | wave state (what one wave learned) | `.foundry/releases/<id>/state.yaml` — `decisions`/`artifacts`/`open_risks`/`amendments_needed` lists (schema field names) plus the optional scalar `next_action`, read FIRST by the next wave's `/foundry:spec-new` so it does not re-ask what is already known. `next_action` REPLACES on write, never accumulates; the four lists are merged, never overwritten. |
| 4 | the PR + its checks | the code repo (the PR body carries `Spec: <path>` — the spec-link) |
| 4 | build-provenance | in the **code repo** (`.foundry/build-provenance.yaml`, pins this workspace's commit) |
| 4 | per-atom done-when evidence | `.foundry/evidence/<atom>.json` — one `met` row per `done_when` locator (`{"locator", "status": "met", "evidence": "<captured output>", "at": "<UTC>"}`), written before an atom's task is marked complete; a team session's completion hook refuses a missing/stale/unmet record. |
| 4 | idle-nudge ledger | `.foundry/idle-nudges.jsonl` — caps at three keep-working nudges per atom before a command-deck tick surfaces a blocker instead of nudging a fourth time. |
| 6 | certification evidence | per-atom pass/fail from the journey runner's own output |
| 7 | the operator's acceptance | the release manifest (a practice note) |
| — | architecture / ADRs | `docs/architecture/` |
| 7–8 | learnings / status | `status-reports/`, the distill corpus |

> **Each atom carries its own spec and `acceptance-contract.yaml`** from phase 2. Each Story (`atom`) is
> Ready on its own.

## The WHAT ladder (refinement of intent)

1. **Human-readable spec** — intent a human writes + reads (requirements, ACs in prose).
2. **LLM-friendly functional spec** — the same atom made deterministic: stable AC-IDs, a
   delimited normative region, design-asset citations — the precise *instruction set* for the agent.
3. **Acceptance contract** — committed observable checkpoints:
   the definition of done that acceptance testing verifies against the running app.

## Single-repo vs multi-repo

- **Single repo:** specs + code together; the contract sits beside the spec.
- **Multi-repo:** this workspace holds the specs/contracts; each code repo's
  `.foundry/build-provenance.yaml` pins the workspace commit it was built against.
  Hosted repos are **gitignored sibling subdirs** declared in `.claude/foundry-project.json`
  `repos{}`; the contract's `target_repo:` names where the code lands. Full
  pattern: the plugin's `docs/how-to/multi-repo-control-plane.md`.

## Unsure what to do next?

Consult this file, then the factory's verb reference (the plugin's
`docs/VERBS-QUICK-REF.md`). The never-relaxed floor — the Definition of Ready, the merge floor,
security review on sensitive surfaces, typed contracts + git discipline — always holds;
ceremony above it scales with the work.
