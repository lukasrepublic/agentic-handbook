# Workspace conventions — the detail behind `CLAUDE.md`

[`../CLAUDE.md`](../CLAUDE.md) is a short map. It gives one line per rule and links here for the
detail. Claude Code loads `CLAUDE.md` into every session, so it stays short. Claude reads this file
on demand, when a task needs the detail. Nothing here relaxes the floor in `CLAUDE.md`.

## One delivery process

A new feature follows this process:

1. **Definition of Ready.** `/foundry:spec-new` writes the spec and `/foundry:spec-review` reviews it.
   The committed spec is Ready.
2. **Build.** A worker implements the Story against the Ready spec.
3. **Merge floor.** Required checks and branch protection admit the merge.
4. **Certify.** `/foundry:certify-local` runs the release's journeys against one running instance.
5. **Operator sign-off.** The operator tests the release and accepts it.

The spec size follows the feature. A small feature may use the charter (`context/charter-template.md`
in the plugin), a one-page spec. A charter passes the same spec review before it is Ready.

Fixes, docs, chores and config changes need no spec. They go directly to a PR, and the merge floor
and the security review still apply to them.

How you drive the build is your choice, and it changes no gate:

- **Attended work:** run the steps in a normal session. `/foundry:dispatch` sends one Ready atom to
  a worker.
- **Unattended work:** `/foundry:command-deck <programme-id>` arms a recurring watcher that drives
  one release.

The fork policy is the one behaviour setting. It is the `fork_policy` key in
`.claude/foundry-project.json`: `park` (the default) or `two-way-auto`. Under `park`, an unattended
run parks each design fork for the operator. Under `two-way-auto`, it answers a reversible fork itself
and records the answer. Security, authorization-adjacent and irreversible forks always park. No
command sets the fork policy: edit the file and commit it.

## Workspace and factory (the wiring)

- The factory is the `foundry` plugin (`lukasrepublic/agentic-foundry`). It is installed and wired
  into this workspace (plugin load, hooks, MCP). Its verbs are `/foundry:*`.
- The plugin's scripts read THIS workspace's corpus through `CLAUDE_PROJECT_DIR`: the specs,
  `.claude/foundry-operators.json`, and the citation graph. The plugin's own files resolve through
  `${CLAUDE_PLUGIN_ROOT}`.
- `/foundry:doctor` must report `DOCTOR-GREEN`. It verifies that the wiring is intact.

## Multi-repo control plane

The full guide is [`control-plane.md`](control-plane.md). Read it before you add a second repo.

- This workspace can host the project's other repos (an IaC repo, service repos) as independent,
  gitignored sibling subdirs. This is the meta-repo pattern: gitignored siblings plus a manifest,
  not git submodules.
- The manifest is `.claude/foundry-project.json` `repos{}`. Each hosted repo is one entry, keyed by
  a `target_repo` dispatch key. The factory dispatches workers into that repo's working tree. The
  merge floor of a hosted repo is that repo's own.
- Always start the Claude Code session at this root, never inside a hosted repo. The factory
  resolves the corpus, the operator registry and the manifest from the session's project directory.
  See [`control-plane.md`](control-plane.md) → *The session rule*.
- The default is single-repo. A fresh workspace seeds only the `workspace` self-entry, so a
  contract with no `target_repo` targets the workspace.
- To add a hosted repo: clone it into the gitignored subdir, add its `repos.<key>` entry
  (`path`/`kind`/`role`), and dispatch by that key. The steps are in
  [`SETUP.md` → Multi-repo control plane](SETUP.md#multi-repo-control-plane--hosting-your-code-repos).
- Why siblings and not submodules: each hosted repo keeps a fully independent history. The control
  plane never couples to a submodule commit pointer.

## Specs, citations and releases

- **Specs** are atomic: `specs/features/<product>/<domain>/<capability>/feat-<…>.md`. Each spec has
  stable AC-IDs, a delimited `<!-- normative -->` region (the testable requirements), and a sibling
  `acceptance-contract.yaml`. The templates ship with the foundry plugin, in its `context/` kit.
  That kit is the canonical source (see the plugin's `context/README.md`), not the workspace.
- **Citation grammar**: the `[Doc:]` and `[Atom:]` forms. The grammar ships in the plugin's kit
  (`context/citation-grammar.md`).
- **Releases**: `.foundry/releases/<id>/release.yaml` is the authoritative manifest. The factory
  resolves it at that exact path. `<id>` is an `[a-z0-9-]+` slug. The lifecycle views under
  `specs/lifecycle/` are generated. Do not edit them by hand.

## Architecture conformance

The spec skills read the architecture rules of the adopter first. The rules are in the adopter's
architecture skills. The skills `/foundry:spec-new`, `/foundry:spec-extract` and
`/foundry:dev-discover` read these skills before they read the code.

Every spec has an `## Architecture conformance` section. The section records each place where the
code departs from an architecture rule. Each gap has one decision:

- `refactor-now`: fix the architecture gap in this change.
- `refactor-later`: record the gap and fix it in a later change.
- `exception`: accept the gap and say why.

Only the operator chooses the decision. An agent does not choose it. The conformance lint checks
that the section exists and that each gap has a decision.

## Git discipline

- Use one worktree and one branch per atom: `atom/<id>`. Cut it from the release's
  `release/<version>` integration branch, never from `main` directly.
- The atom's PR targets the release branch, not `main`.
- `main` receives one PR per release. The reason: one deploy trigger per release, not one per atom.
- A hotfix is the one exception: `hotfix/<id>` goes to `main` directly. State this in the PR body.
- Delete a branch only after `origin` contains the merge, never before. For the sweep, run
  `scripts/foundry-worktree-gc.py --dry-run`, then `--apply`.
- Never force-push to `main`. Always use PR-then-merge.
- The full discipline, with the reasons, is in the plugin:
  [`context/branch-discipline.md`](https://github.com/lukasrepublic/agentic-foundry/blob/main/context/branch-discipline.md)
  and
  [`docs/how-to/branching-and-cleanup.md`](https://github.com/lukasrepublic/agentic-foundry/blob/main/docs/how-to/branching-and-cleanup.md).

## Implementation-merge autonomy (per session)

This setting controls how an implementation PR reaches `main`:

- **Regular** (the default): the operator reviews the diff at the merge.
- **Lean**: a separate-context reviewer reviews the diff, and the PR auto-merges on a clean gate.

When the operator engages Lean, that is the operator's segregation grant.

## Memory discipline (MEMORY.md index and load limit)

Memory is a native Claude Code substrate. These rules are a convention, not a bespoke store. Follow
all three rules, so that recall does not silently degrade as the workspace grows.

- **MEMORY.md is an index, not a store.** Keep one short hook line per atom in MEMORY.md. The full
  detail and the `[[links]]` live in the atom's own topic file. Lines that hold full content make
  the index too large and push other atoms out.
- **Stay under the load limit.** Claude Code loads MEMORY.md into context each session. A file over
  the limit loads only in part, and it does not show an error: the tail is dropped and recall
  degrades. When MEMORY.md comes near the limit, move detail from the hook lines into their topic
  files. Do not let the index grow without a bound.
- **One line per atom, no orphans.** Every atom file has exactly one index line in MEMORY.md. An
  atom with no index line is invisible to recall, even though its file exists. An atom with several
  index lines wastes the budget. Audit this periodically: atom files and index lines must be a
  one-to-one match.

## Not in this workspace

- Do not commit secrets or cloned product repos into the workspace.
- The factory machinery lives in the plugin, not here. Do not re-implement `/foundry:*` verbs in
  the workspace. Wire in the plugin.

## Why `CLAUDE.md` is a map

The Claude Code memory docs recommend a `CLAUDE.md` under 200 lines: longer files reduce adherence.
Industry practice is the same: keep the always-loaded file to about 100 lines, "a map, not a
manual", and let the detail load on demand. So `CLAUDE.md` keeps one line per rule plus a link, and
the detail lives in this file and the other docs it links. The floor stays in `CLAUDE.md` in full.
