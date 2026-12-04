# Step 4 — Make the specs Ready

**Goal.** Bring each Story's (`atom`) spec to the **Definition of Ready** (`ready`), then commit it.
The Definition of Ready is the approval gate before work starts. Implementation starts only when the
spec is Ready and its current content is committed.

## You run

```bash
/foundry:spec-review      # auth · create-link · resolve-redirect · dashboard
#   for each Story: fix the review findings, then check the Definition of Ready (below).
git add specs/ && git commit -m "spec: acme-links stories ready"
```

## What to expect

A spec is **Ready** when all of these are true:

- the spec-review is done and its findings are fixed;
- every testable acceptance criterion is covered by a checkpoint in `acceptance-contract.yaml`;
- the Done check (`done_when`) is well-formed;
- the spec and its contract are committed with their current content.

Foundry checks the last three items by machine (`foundry_authz.is_ready`). The spec-review is a
practice that you do, not a machine check.

Set `Status: Ready` in the spec, then commit the spec and the contract. The commit is the record of
what was agreed. There is no separate approval command.

> **Status: Draft | Ready | Done.** After Done and release, the code and the tests are the source of
> truth. The shipped spec is a frozen historical record. A later change gets a new spec.
>
> History: foundry 1.20.0 retired the old signing step (`/foundry:authorize`).

Required checks + branch protection (the merge floor) still check every change before merge.

**Next:** [Step 5 — the money shot](step-5-money-shot.md).
