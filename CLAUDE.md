# Agentic workspace

Claude Code loads this file into every session in this workspace. This repo is the **workspace**:
it holds the *WHAT* to build (the agentic SDLC artifacts) and the governance around it. The
**factory** (the *HOW*) is the **Agentic Foundry plugin**, wired in here. The SDLC orchestration is
in [`WORKFLOW.md`](WORKFLOW.md).

> Replace this section with your project's one-paragraph description (what it is, who it is for,
> the business model). Everything below is the reusable governance scaffold.

**This file is a map, not a manual.** Keep it short (Claude Code docs: under 200 lines; longer
files reduce adherence). Each rule has one line and a link. The detail loads on demand from the
linked doc. Why: [`docs/CONVENTIONS.md` → Why `CLAUDE.md` is a map](docs/CONVENTIONS.md#why-claudemd-is-a-map).

## One delivery process

A new feature follows one process: Definition of Ready → build → merge floor → certify → operator
sign-off. A small feature may use the charter, a short spec size; it passes the same spec review.
Fixes, docs, chores and config changes need no spec: they go directly to a PR, through the same
merge floor. See [`docs/CONVENTIONS.md` → One delivery process](docs/CONVENTIONS.md#one-delivery-process).

### The floor (never relaxed)

1. **Definition of Ready** — a new feature starts implementation only when the spec is Ready (spec-review done,
   testable acceptance criteria covered by checks, Done check defined) and its current content is
   committed. After Done, code and tests are the source of truth; a shipped spec is a frozen
   record and a later change gets a new spec.
2. **The merge floor** — the platform's own enforcement (branch protection + required CI
   checks), honestly tiered; certification against the running release before acceptance.
3. **Security review** on auth / PII / payments / secrets / external-API surfaces.
4. **Typed contracts** at boundaries; **git discipline** (no force-push to `main`, PR-then-merge).

## Conventions (one line each; the detail is in the linked doc)

- **Wiring** — the factory is the `foundry` plugin; its verbs are `/foundry:*`; `/foundry:doctor`
  must report `DOCTOR-GREEN`. See [Workspace and factory](docs/CONVENTIONS.md#workspace-and-factory-the-wiring).
- **Session rule** — always start Claude Code at this root, never inside a hosted repo: the factory reads
  the corpus, registry and manifest from the session directory. See
  [`docs/control-plane.md`](docs/control-plane.md).
- **Multi-repo control plane** — hosted repos are gitignored siblings plus the
  `.claude/foundry-project.json` `repos{}` manifest, not submodules; single-repo by default. Read
  [`docs/control-plane.md`](docs/control-plane.md) before you add a second repo; the steps are in
  [`docs/SETUP.md`](docs/SETUP.md#multi-repo-control-plane--hosting-your-code-repos).
- **Specs** — atomic `specs/features/<product>/<domain>/<capability>/feat-<…>.md`, stable AC-IDs,
  a `<!-- normative -->` region, a sibling `acceptance-contract.yaml`. See
  [Specs, citations and releases](docs/CONVENTIONS.md#specs-citations-and-releases).
- **Citation grammar** — the `[Doc:]`/`[Atom:]` forms, from the plugin's kit. Same section.
- **Releases** — `.foundry/releases/<id>/release.yaml` is the authoritative manifest;
  `specs/lifecycle/` is generated, never edited by hand. Same section.
- **Git discipline** — one `atom/<id>` branch per atom, cut from `release/<version>` (not `main`), PR to the release branch; one PR per
  release to `main` (hotfix excepted); delete a branch only after `origin` has the merge. See
  [Git discipline](docs/CONVENTIONS.md#git-discipline).
- **Implementation-merge autonomy** — Regular (the operator reviews at the merge; default) or Lean
  (separate-context reviewer + auto-merge). See
  [Implementation-merge autonomy](docs/CONVENTIONS.md#implementation-merge-autonomy-per-session).
- **Memory** — MEMORY.md is an index (one line per atom), stays under the load limit, no orphans.
  See [Memory discipline](docs/CONVENTIONS.md#memory-discipline-memorymd-index-and-load-limit).
- **SDLC pipeline** — phases and the artifact registry: [`WORKFLOW.md`](WORKFLOW.md).

## Not in this workspace

- Do not commit secrets or cloned product repos into the workspace.
- Do not re-implement `/foundry:*` verbs here; wire in the plugin. See
  [Not in this workspace](docs/CONVENTIONS.md#not-in-this-workspace).
