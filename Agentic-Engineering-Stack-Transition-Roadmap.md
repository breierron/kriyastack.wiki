# Agentic Engineering Stack Transition Roadmap

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/sutra.png" width="48" alt="Sutra: a continuous teal thread weaving through four colored nodes."> **Sutra**

**Status:** Approved planning guidance. This page does not authorize
implementation, repository creation, code deletion, or publication of future
work.

## Destination

Kriya Stack becomes the reusable agentic engineering stack and plugin host.
The website/application moves to a separate repository. The two repositories
must have explicit ownership and integration boundaries.

Ron retains product, architecture, publication, approval, and merge authority.
Sutra coordinates, Dharma reviews, Karma implements approved work, and Vidya
provides bounded research.

## Current state

Completed foundations include:

- browser application, local CRUD, and GCP persistence prototype;
- navigation-control regression fix;
- Engineering Principles Wiki pages;
- shared Issue and pull-request lifecycle skills;
- agent attribution guidance;
- read-only security review and security-awareness guidance;
- workflow retrospective.

Still open or planned:

- [#20](https://github.com/breierron/kriyastack/issues/20) - future persistence implementation scope;
- [#40](https://github.com/breierron/kriyastack/issues/40) - unresolved import diagnosis;
- [#48](https://github.com/breierron/kriyastack/issues/48) - roadmap refresh;
- [#49](https://github.com/breierron/kriyastack/issues/49) - handoff and PR evidence checklist;
- [#50](https://github.com/breierron/kriyastack/issues/50) - documentation freshness checkpoint;
- [#51](https://github.com/breierron/kriyastack/issues/51) - centralized attribution guidance;
- [#52](https://github.com/breierron/kriyastack/issues/52) - retrospective and decision-record skill.

Transition Issues:

- [#53](https://github.com/breierron/kriyastack/issues/53) - target architecture;
- [#54](https://github.com/breierron/kriyastack/issues/54) - extraction boundary;
- [#55](https://github.com/breierron/kriyastack/issues/55) - new website repository;
- [#56](https://github.com/breierron/kriyastack/issues/56) - plugin contract;
- [#57](https://github.com/breierron/kriyastack/issues/57) - extracted-application validation;
- [#58](https://github.com/breierron/kriyastack/issues/58) - removal of migrated application code;
- [#59](https://github.com/breierron/kriyastack/issues/59) - application-Issue reconciliation;
- [#60](https://github.com/breierron/kriyastack/issues/60) - next persistence scope;
- [#61](https://github.com/breierron/kriyastack/issues/61) - this roadmap.

## Phases and gates

### Phase 1 - Stabilize the workflow foundation

Complete the approved follow-ups #48, #49, #50, #51, and #52. Keep changes
small, reviewable, and separate where they touch shared files. The goal is a
current roadmap, concise evidence capture, freshness checks, clear attribution,
and a reusable retrospective skill.

### Phase 2 - Approve the target boundary

Complete #53 and #54 before creating or moving repositories.

- #53 defines Kriya Stack as the engineering-stack/plugin host.
- #54 inventories application files, tests, dependencies, runtime assumptions,
  and ownership.

Required gate: Ron approves the target architecture and extraction manifest.

### Phase 3 - Create and specify the application boundary

Complete #55 and #56.

- #55 creates the separate website repository with approved ownership,
  documentation, tests, and history strategy.
- #56 defines the smallest plugin contract for consuming roles, skills,
  lifecycle guidance, attribution, and review conventions.

Required gate: Ron approves repository details and the plugin contract before
application migration.

### Phase 4 - Validate before deletion

Complete #57 using named fixtures, expected outputs, pass/fail evidence,
compatibility cases, and exact validation commands.

Required gate: Ron accepts the validation evidence before any application code
is removed from Kriya Stack.

### Phase 5 - Remove and reconcile

Complete #58, then #59.

- #58 requires an approved deletion manifest, dry run, clean-tree check,
  recovery backup, rollback plan, narrow deletion, and post-removal validation.
- #59 reassesses #20 and #40 and transfers, closes, or recreates application
  work without silently changing acceptance criteria.

Required gate: Ron explicitly approves the destructive removal after validation.

### Phase 6 - Decide future application work

Use #60 to define persistence work in the repository that owns the application
after extraction. Treat browser storage privacy, snapshot authenticity, and
ADC/runtime permissions as explicit **addressed**, **deferred**, or
**unaffected** decisions. Do not treat the current #20 design Issue as
implementation authorization.

## Safe parallel work

These tracks may run in parallel only when file ownership is disjoint:

- research and diagnostic evidence for #40;
- #49, #51, and #52 when they do not edit the same README, skills, agent files,
  or tests;
- architecture research for #53 and extraction inventory for #54;
- planning for #55 and #56 before application files are moved.

These tracks must be serialized:

- #48 and #50 when both update the Completion Roadmap;
- any two PRs touching the same README, skill, agent guidance, test, or Wiki
  page;
- application extraction and application bug fixes before repository ownership
  is decided;
- #57 validation, #58 deletion, and #59 reconciliation;
- persistence implementation and repository separation before #54 is approved.

Multiple PRs are useful only when their boundaries are genuinely independent.
Parallel PRs must not be used to bypass review, approval, or ownership
decisions.

## Delivery loop

1. Refine one bounded Issue.
2. Resolve design questions and dependencies.
3. Obtain Ron's explicit approval on that same Issue.
4. Assign one implementation track with clear file ownership.
5. Implement the smallest useful change.
6. Run focused validation and report limitations honestly.
7. Open a PR linked to the Issue.
8. Dharma reviews the actual PR; Karma addresses bounded findings.
9. Ron makes the final merge decision.
10. Reconcile the roadmap and close the Issue only after evidence.

## Prompts for future iterations

These prompts are examples, not authorization. They must be used only after
the relevant Issue has been reviewed and explicitly approved by Ron.

### Start a bounded planning track

> Review the approved Issue, read the complete current Wiki and relevant
> repository guidance, identify dependencies and file ownership, and return a
> bounded implementation plan. Do not modify files or create a PR until the
> approval and scope are verified.

### Start implementation

> Implement only the approved scope in this Issue. Read the complete current
> Wiki first, preserve role and security boundaries, run focused validation,
> report limitations, and open one PR linked to the Issue. Do not merge.

### Review a PR

> Review the actual PR diff against the approved Issue and current Wiki. Check
> scope, tests, security statuses, attribution, approval evidence, and
> unrelated changes. Record a plain-language Dharma conclusion. Do not merge.

### Extract the application

> Execute only the approved extraction boundary. Verify the destination
> repository, deletion manifest, backup, clean-tree state, and validation
> evidence before removing anything. Stop and report if any boundary is
> ambiguous.

### Close a completed Issue

> Compare every acceptance criterion with current repository, Wiki, Issue,
> PR, and validation evidence. Close only when the evidence is complete; list
> any follow-up Issues separately.

## Required decisions from Ron

Before transition implementation begins, Ron must approve:

1. #53 target architecture;
2. #54 extraction boundary;
3. #55 new repository details;
4. #56 plugin contract;
5. #57 validation evidence;
6. #58 destructive removal after validation;
7. #59 application-Issue reconciliation;
8. #60 future persistence scope.

Approval of one phase does not authorize later phases. Security remediation,
credentials, IAM changes, deployment, migration, deletion, and production
operations each require their own explicit scope.
