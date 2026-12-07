# Kriya Stack Completion Roadmap

> Roadmap snapshot: 2026-12-07. This page records sequencing and coordination guidance; it does not authorize application-code implementation. Issue #20 is design-complete, and the approved frontend increment is complete; GCP implementation still requires a separately approved implementation Issue.

## Current issue inventory

### Open

- **#5** — Track absence of an independent QA/test role. This is a visible future gap, not an approved role design or implementation.
- **#17** — Conduct a repository security review after planned work.
- **#18** — Review agent roles and workflows using lessons learned.
- **#20** — Move workout persistence to cloud storage. Planning and architecture are complete; implementation is not authorized by this Issue.
- **#31** — Add Vidya avatar to role presentation. Acceptance criteria are verified against merged PR #29; ready for Ron's closure decision.
- **#32** — Update Wiki checklist after Iteration 1 merges. The bounded update is published and verified; ready for Ron's closure decision.

### Closed

- **#4** — Sutra workflow coordination guidance
- **#7** — Persist agent review conversations on pull requests
- **#9** — Import Strava runs from an exported CSV
- **#10** — Record Dharma reviews and refinements on Issues
- **#12** — Establish thematic personas and avatar identities
- **#13** — Show agent identities and activity in GitHub comments and the CLI
- **#14** — Add a documentation research agent
- **#15** — Add toggleable table and calendar views for workouts
- **#16** — Modularize the browser workout view after table/calendar support
- **#19** — Add a browser workout repository/service layer
- **#21** — Require Ron approval in Issue comments before agent execution
- **#27** — Paginate the workout table
- **#35** — Implement frontend pages, navigation, and local workout CRUD; [PR #36](https://github.com/breierron/kriyastack/pull/36) merged.

## Dependency diagram

```mermaid
flowchart TD
  I12["#12 identities and avatars"] --> I13["#13 presentation"]
  I15["#15 table/calendar and model"] --> I19["#19 service boundary"]
  I19 --> I27["#27 pagination"]
  I27 --> I16["#16 presentation modularization"]
  I20["#20 approved architecture/design"] --> F["#35 frontend implementation"]
  I20 --> G["GCP persistence implementation Issue"]
  F --> G
  F --> S["#17 security review"]
  G --> S
  I21["#21 approval gate"] -. governs .-> F
  I21 -. governs .-> G
  S --> R["#18 workflow retrospective"]
  I31["#31 verify/close"] -. documentation .-> I32["#32 checklist update/close"]
  I5["#5 QA gap"] -. deferred consideration .-> R
```

The completed implementation path was **#15 → #19 → #27 → #16 → #35/#36**. The next implementation work should use the #19 service seam rather than reintroducing direct persistence access.

## Staged roadmap

### 1. Documentation drift

- #31 has been verified against merged PR #29; its evidence is recorded and it is ready for Ron's closure decision.
- #32's narrowly scoped Prioritization Checklist update has been published and verified; it is ready for Ron's closure decision.
- Keep #20’s architecture record aligned with the approved Wiki design. Issue #20 is design-complete but does not authorize implementation.

### 2. Frontend scooter increment — complete

Issue #35 was explicitly approved, implemented in PR #36, reviewed by Dharma, and merged. The completed scope was:

- clear Plan, Record, Workouts, and Import pages or page sections;
- common navigation;
- editing and deleting one workout;
- a clearly separated **Delete all test data** development action;
- preservation of direct-open behavior, existing data, accessibility, and the #19 service boundary;
- focused regression tests.

Cloud persistence, authentication, frameworks, routers, Wikidiary integration, and unrelated refactors were excluded.

### 3. GCP persistence increment — next

Create a separate implementation Issue, then obtain explicit approval in that Issue. Implement only the approved prototype architecture:

- exactly `local` and `gcp` persistence modes;
- local ADC helper boundary with no credentials in browser JavaScript or the repository;
- project `kriyastack-dev` and bucket `gs://kriyastack-dev-workouts`;
- versioned planned/actual `WorkoutRecord` data and provenance;
- immutable, date-partitioned Parquet snapshots;
- manifest and generation-checked `manifests/current.json`;
- JSON backup, preview/validation, explicit duplicate handling, and read-back verification;
- visible cloud failures, manual retry/re-entry, no silent Local Storage fallback, and no automatic local clearing.

Iceberg, Spark, databases, deployed browser authentication, multi-user support, offline sync, production recovery, and Wikidiary remain deferred.

### 4. Security review — #17

After the approved frontend and GCP increments are complete, invoke the dedicated security-review agent. Review repository-controlled application code, CSV import, browser persistence, ADC/helper boundaries, agent definitions, GitHub workflows, Wiki handling, and permission boundaries. The review must not modify code or configuration. Remediation requires separate approval and bounded work.

### 5. Workflow retrospective — #18

After implementation and the security review, conduct the evidence-based retrospective required by #18. Assess role boundaries, approval gates, handoffs, documentation freshness, and process friction. Recommendations remain advisory until Ron approves separate changes.

### 6. QA gap — #5

Keep #5 open as a visible future decision. Do not design or create an independent QA agent unless Ron later approves a separate scope based on demonstrated need.

## Approval gates and scope controls

- Research and recommendations are not execution authorization.
- Before code changes, Wiki publication, PR updates, or other consequential writes, verify an explicit approval comment by Ron (`@breierron`) on the same relevant Issue.
- Approval must identify the scope and acceptance criteria being approved; assignment, labels, silence, or approval elsewhere do not substitute.
- If scope, constraints, or acceptance criteria materially change, stop and obtain renewed approval on that Issue.
- The #20 approval authorizes this roadmap Wiki publication and the architecture direction; it does not authorize application implementation, credentials, deployment, bucket mutation, or local-data deletion.
- Ron retains product, architecture, approval, and merge authority.
- Wiki updates must remain separate from application code and Issue edits unless explicitly scoped and approved.

## Risks and controls

- **ADC exposure:** keep credentials in a local helper; never deliver them to browser JavaScript, page source, Local Storage, or Git.
- **Data loss during migration:** require downloadable JSON backup, validation, explicit duplicate handling, read-back verification, and no automatic local clearing.
- **Cloud inconsistency:** publish immutable snapshots and update the current pointer with generation checking; make conflicts visible.
- **Model drift:** preserve planned/completed separation, optional date semantics, stable IDs, imported metrics, provenance, and Strava deduplication.
- **Scope expansion:** do not add frameworks, databases, offline queues, production recovery, Iceberg, Spark, or multi-user requirements without new approval.
- **Documentation drift:** verify merged PRs and current repository state before closing #31 or #32.
- **Overloaded increments:** keep frontend and GCP implementation Issues separate unless Ron explicitly chooses a combined scope.

## Completion and closure criteria

- **#31:** all avatar files, manifest, README, Vidya guidance, provenance, and focused tests verified against PR #29; evidence is recorded for Ron's closure decision.
- **#32:** checklist Wiki page updated only within its approved scope; stale dependencies corrected; no implementation started; evidence is recorded for Ron's closure decision.
- **#35:** acceptance tests passed, direct-open behavior and stored data remained compatible, Dharma approved PR #36, and PR #36 merged.
- **GCP implementation Issue:** adapter, helper boundary, snapshot/manifest protocol, migration safeguards, failure behavior, and focused tests satisfy the approved criteria; no credentials or unrelated architecture are introduced.
- **#17:** security report posted with findings, evidence, severity, limitations, and no unapproved remediation.
- **#18:** retrospective posted with observations separated from optional proposals.
- **#5:** remains open until Ron approves a separate QA decision, or is explicitly closed as deferred by Ron.
- Issues are closed only after acceptance criteria and merged-work evidence are verified; comments that merely suggest completion are not sufficient.

## Copy/paste prompts for Ron to send to Sutra

### Verify and close #31

> Sutra, verify whether merged PR #29 satisfies every acceptance criterion in Issue #31: `assets/avatars/vidya.png`, manifest mapping, README and Vidya guidance, provenance, and focused tests. Do not modify code or PRs. If complete, report the evidence and prepare #31 for Ron’s closure decision. If incomplete, identify only the specific gap.

### Publish and close #32

> Sutra, implement only the approved documentation scope in Issue #32: update the Prioritization Checklist Wiki page to reflect merged PRs #28, #29, #30, #33, and #34 and correct stale dependencies. Do not change code, start implementation, or close unrelated Issues. Verify the result and prepare #32 for closure.

### Frontend implementation — completed in #35/#36

The frontend implementation was approved, reviewed, and merged. No further prompt is required unless a bounded follow-up is identified.

### Create the GCP implementation Issue

> Sutra, draft a separate bounded implementation Issue for the approved GCP prototype architecture in Issue #20 and the Wiki. Include exactly `local` and `gcp` modes, the local ADC helper boundary, the approved bucket, versioned `WorkoutRecord`, immutable Parquet snapshots, manifest/current-pointer generation checking, JSON backup and validation, visible failures, no silent fallback, and no automatic Local Storage clearing. Exclude deployed authentication, multi-user support, offline sync, recovery services, Iceberg, Spark, databases, production monitoring, and Wikidiary integration. Do not implement anything; request Ron’s approval in the new Issue.

### Approve the GCP implementation

> Approved: proceed with the GCP implementation Issue’s scope and acceptance criteria exactly as written. Use only the approved personal prototype design. Do not expose ADC credentials to browser JavaScript, commit credentials, mutate unrelated bucket settings, or add deferred capabilities. Stop and request renewed approval if scope or architecture materially changes.

### Review the GCP implementation

> Sutra, route the approved GCP PR to Dharma for architecture review. Verify the adapter boundary, credential handling, snapshot/manifest consistency, generation-conflict behavior, migration backup and verification, failure visibility, Local Storage preservation, Strava invariants, and tests. Do not merge or authorize deployment. Keep requested changes within the approved Issue.

### Run security review #17

> Sutra, invoke the dedicated security-review agent for Issue #17 after the approved implementation work is complete. Review only repository-controlled application code, data flows, CSV import, browser persistence, ADC/helper boundaries, agent definitions, GitHub workflows, Wiki handling, and permission boundaries. Do not modify code or configuration. Report confirmed findings, risks, evidence, limitations, and separate remediation recommendations for Ron.

### Run workflow retrospective #18

> Sutra, coordinate the advisory retrospective in Issue #18 using evidence from the completed Issues, PRs, reviews, and security findings. Assess role boundaries, approval gates, handoffs, documentation freshness, and unnecessary process friction. Do not modify agents, code, Issues, or Wiki content. Separate observations from optional recommendations.

### Close completed Issues

> Sutra, perform a bounded completion audit for #20, #31, #32, and #35. Compare each acceptance criterion with the current repository, merged PRs, comments, and Wiki. Do not close an Issue based on assumption or stale comments. Report the evidence and identify which Issues are genuinely complete and ready for Ron’s closure decision.

### Handle scope changes

> Sutra, the proposed change materially affects the approved scope. Do not implement, publish, update a PR, or modify the repository. Summarize the changed outcome, acceptance criteria, dependencies, risks, and affected Issues. Request renewed explicit approval from Ron on the same relevant Issue before any consequential work continues.
