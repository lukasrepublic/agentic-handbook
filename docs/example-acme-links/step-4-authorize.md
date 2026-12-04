# Step 4 — Make the specs Ready

**Goal.** Bring each Story's (`atom`) spec to the **Definition of Ready** (`ready`), then commit it.
Implementation starts only when the spec is Ready and its current content is committed.

> The file name keeps the old "authorize" word so existing links stay valid. The step itself no longer
> has an authorization or signing action. `/foundry:authorize` is retired (foundry 1.20.0).

## You run

```bash
/foundry:spec-review      # auth · create-link · resolve-redirect · dashboard
#   for each Story: review the spec, then check the Definition of Ready (below).
git add specs/ && git commit -m "spec: acme-links stories ready"
```

## What to expect

A spec is **Ready** when all three are true:

- the spec-review is done;
- every acceptance criterion is testable and is covered by a check;
- the Done check is defined.

Set `Status: Ready` in the spec and commit its current content. There is no hash freeze, no signed
block, and no sequence number. The commit is the record of what was agreed.

> **Status: Draft | Ready | Done.** After Done the spec is not edited. A later change gets a new spec.

The floor (branch protection + required CI) still checks every change before merge.

**Next:** [Step 5 — the money shot](step-5-money-shot.md).
