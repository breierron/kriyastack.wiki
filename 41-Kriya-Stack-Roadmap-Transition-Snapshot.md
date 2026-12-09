# Kriya Stack — Roadmap — Transition Snapshot

> **Status:** Historical snapshot
> **Scope:** Historical transition planning
> **Authority:** Historical planning snapshot; Issue inventory is not a current backlog or roadmap.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Agentic-Engineering-Stack-Transition-Roadmap.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

> **Current records:** The accepted current boundary is in the
> [repository architecture document](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md).
> The fresh sandbox roadmap is tracked in
> [Issue #116](https://github.com/breierron/kriyastack/issues/116).
<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/sutra.png" width="48" alt="Sutra: a continuous teal thread weaving through four colored nodes."> **Sutra**

**Status:** Historical planning guidance. This page does not authorize
implementation, repository creation, code deletion, or publication of future
work.

## The destination

Kriya Stack becomes the reusable agentic engineering stack and plugin host.
The website/application moves to a separate repository.

The simple path is:

```text
1. Improve the workflow
2. Define what belongs in each repository
3. Create the website repository
4. Define and test the plugin contract
5. Validate the extracted application
6. Remove the migrated application code from Kriya Stack
7. Reconcile remaining application Issues
8. Decide future persistence work in the application repository
```

Ron retains product, architecture, publication, approval, and merge authority.
Sutra coordinates, Dharma reviews, Karma implements approved work, and Vidya
provides bounded research.

## Open Issues at snapshot time

These are the only currently open Issues:

| Step | Issue | What it does | Status |
|---|---|---|---|
| A | [#48](https://github.com/breierron/kriyastack/issues/48) | Refresh the Completion Roadmap | Ready for Ron approval |
| A | [#49](https://github.com/breierron/kriyastack/issues/49) | Add the handoff/PR evidence checklist | Ready for Ron approval |
| A | [#50](https://github.com/breierron/kriyastack/issues/50) | Add documentation freshness checkpoint | Ready for Ron approval |
| A | [#51](https://github.com/breierron/kriyastack/issues/51) | Centralize role-attribution limitations | Ready for Ron approval |
| A | [#52](https://github.com/breierron/kriyastack/issues/52) | Add retrospective/decision-record skill | Ready for Ron approval |
| B | [#53](https://github.com/breierron/kriyastack/issues/53) | Define target architecture | Ready for Ron approval |
| B | [#54](https://github.com/breierron/kriyastack/issues/54) | Inventory extraction boundary | Ready for Ron approval |
| C | [#55](https://github.com/breierron/kriyastack/issues/55) | Create website repository | Waits for #53 and #54 |
| C | [#56](https://github.com/breierron/kriyastack/issues/56) | Define plugin contract | Waits for #53 and #54 |
| D | [#57](https://github.com/breierron/kriyastack/issues/57) | Validate extracted application | Waits for #55 and #56 |
| E | [#58](https://github.com/breierron/kriyastack/issues/58) | Remove migrated application code | Destructive; waits for #57 and separate approval |
| E | [#59](https://github.com/breierron/kriyastack/issues/59) | Reconcile application Issues | Waits for extraction validation |
| F | [#60](https://github.com/breierron/kriyastack/issues/60) | Define future persistence scope | Separate application decision |
| Independent | [#40](https://github.com/breierron/kriyastack/issues/40) | Diagnose import failure | Not ready; needs evidence |

Issue [#20](https://github.com/breierron/kriyastack/issues/20) is closed. Its
design remains historical context; future persistence planning is now #60.
Issue #61 created this roadmap and is complete.

## Exactly what happens next

### Step 1 - Approve the workflow improvements

Review and approve **#48, #49, #50, #51, and #52** if you want the workflow
improvements implemented. These are independent guidance/documentation tracks,
but shared README, skill, agent, and test files must have explicit ownership
and be serialized.

### Step 2 - Approve the repository boundary

Approve **#53** first, then **#54**.

- **#53** decides what Kriya Stack is responsible for.
- **#54** lists the application files, tests, dependencies, runtime
  assumptions, and ownership that will move or remain.

Do not create or move the website repository before these decisions are
accepted.

### Step 3 - Create the website repository and plugin contract

After #53 and #54 are accepted, approve **#55 and #56**.

- **#55** creates the destination website repository.
- **#56** defines how that repository consumes Kriya Stack skills, agents,
  attribution, and lifecycle guidance.

These can be planned in parallel, but they must not move application files
until the contract and destination are accepted.

### Step 4 - Validate the extracted application

Approve and complete **#57**. It must use named fixtures, expected outputs,
compatibility cases, exact commands, and pass/fail evidence.

Do not delete application code until you accept this validation evidence.

### Step 5 - Remove and reconcile

After #57 is accepted:

1. Approve **#58** separately for the destructive removal.
2. Use its deletion manifest, dry run, clean-tree check, backup, rollback plan,
   narrow deletion, and post-removal validation.
3. Complete **#59** to reconcile #20, #40, and any application ownership changes.

### Step 6 - Decide future persistence

Use **#60** to define persistence work in the repository that owns the website.
The three security concerns must be marked **addressed**, **deferred**, or
**unaffected**. Closing #20 did not authorize new persistence implementation.

### Independent track - #40

#40 can gather diagnostic evidence at any time, but it is not ready for a fix.
Capture the exact error, browser/console context, CSV header/encoding, and a
minimal reproducer. Decide whether the eventual fix belongs in the extracted
website repository.

## What Ron must approve

Approve each Issue separately on GitHub. Approval of one step does not approve
the next step.

Required approvals:

1. #48-#52 for workflow improvements;
2. #53 target architecture;
3. #54 extraction boundary;
4. #55 destination repository details;
5. #56 plugin contract;
6. #57 validation evidence;
7. #58 destructive removal after validation;
8. #59 Issue reconciliation;
9. #60 future persistence scope.

Use this wording when appropriate:

> Approved: proceed with the scope and acceptance criteria in this Issue.

For #58, approve only after #57's evidence is complete. Any credential,
IAM, migration, security remediation, deployment, or deletion change requires
its own explicit scope.

## Safe parallelism

Parallel work is allowed only with disjoint files and clear ownership:

- #48, #49, #50, #51, and #52 can be planned together, but shared files must
  be assigned to one PR at a time.
- #53 and #54 can be researched in parallel, but #54 depends on the decisions
  in #53.
- #55 and #56 can be planned in parallel after #53 and #54.
- #40 evidence gathering can happen independently.

Serialize:

- #48 before #50 if both touch the Completion Roadmap;
- #57 before #58;
- #58 before final #59 reconciliation;
- repository extraction before application bug fixes whose ownership is unclear;
- persistence implementation before the repository boundary is decided.

Multiple PRs are useful only when their boundaries are genuinely independent.
They must not bypass approval, review, or merge decisions.

## Delivery loop for every implementation Issue

1. Read the complete current Wiki.
2. Verify the Issue scope and Ron's same-Issue approval.
3. Confirm dependencies and file ownership.
4. Implement only the approved scope.
5. Run focused validation and report limitations.
6. Open one PR linked to the Issue.
7. Dharma reviews the actual diff.
8. Karma addresses bounded findings on the same PR.
9. Ron makes the final merge decision.
10. Reconcile the roadmap and close the Issue only after evidence.

Prompts may help start a step, but prompts never authorize work by themselves.
