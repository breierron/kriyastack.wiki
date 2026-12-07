# Kriya Stack Completion Roadmap

> Roadmap snapshot: 2026-12-06. This page records sequencing and coordination guidance; it does not authorize application-code implementation. Issue #20 is design-complete, but implementation still requires a separately approved implementation Issue.

## Current issue inventory

### Open

- **#5** — Track absence of an independent QA/test role. This is a visible future gap, not an approved role design or implementation.
- **#17** — Conduct a repository security review after planned work.
- **#18** — Review agent roles and workflows using lessons learned.
- **#20** — Move workout persistence to cloud storage. Planning and architecture are complete; implementation is not authorized by this Issue.
- **#31** — Add Vidya avatar to role presentation. Verify merged PR #29 and close only when all acceptance criteria are confirmed.
- **#32** — Update Wiki checklist after Iteration 1 merges. Publish the bounded checklist update, then close when verified.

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

## Dependency diagram

```mermaid
flowchart TD
  I12["#12 identities and avatars"] --> I13["#13 presentation"]
  I15["#15 table/calendar and model"] --> I19["#19 service boundary"]
  I19 --> I27["#27 pagination"]
  I27 --> I16["#16 presentation modularization"]
  I20["#20 approved architecture/design"] --> F["Frontend implementation Issue"]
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

The completed implementation path was **#15 → #19 → #27 → #16**. The next implementation work should use the #19 service seam rather than reintroducing direct persistence access.

## Staged roadmap

### 1. Documentation drift

- Verify whether merged PR #29 satisfies #31, including the Vidya PNG, manifest, README, agent guidance, provenance, and tests. Close #31 only after evidence confirms completion.
- Publish the narrowly scoped Prioritization Checklist update required by #32, correcting stale dependencies and recording merged PRs. Do not start implementation or close unrelated Issues.
- Keep #20’s architecture record aligned with the approved Wiki design. Issue #20 is design-complete but does not authorize implementation.

### 2. Frontend scooter increment

Create a new implementation Issue, then obtain explicit approval in that Issue. Keep the scope to:

- clear Plan, Record, Workouts, and Import pages or page sections;
- common navigation;
- editing and deleting one workout;
- a clearly separated **Delete all test data** development action;
- preservation of direct-open behavior, existing data, accessibility, and the #19 service boundary;
- focused regression tests.

Exclude cloud persistence, authentication, frameworks, routers, Wikidiary integration, and unrelated refactors.

### 3. GCP persistence increment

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

- **#31:** all avatar files, manifest, README, Vidya guidance, provenance, and focused tests verified against PR #29.
- **#32:** checklist Wiki page updated only within its approved scope; stale dependencies corrected; no implementation started.
- **Frontend implementation Issue:** acceptance tests pass, direct-open behavior and stored data remain compatible, Dharma reviews the PR, and Ron decides whether to merge.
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

### Create the frontend implementation Issue

> Sutra, draft a bounded implementation Issue from the approved frontend scope in Issue #20 and this roadmap: common navigation, clear Plan/Record/Workouts/Import pages or sections, edit one workout, delete one workout, and a distinct “Delete all test data” action. Preserve direct-open operation, the #19 service boundary, accessibility, and focused tests. Exclude cloud persistence, authentication, frameworks, routers, Wikidiary, and unrelated refactors. Do not implement anything; request Ron’s approval in the new Issue.

### Approve the frontend implementation

> Approved: proceed with the frontend implementation Issue’s scope and acceptance criteria exactly as written. Do not expand the scope. Preserve direct-open behavior, existing data, and the service boundary. After implementation, run focused tests, update the PR, and request Dharma review. Ron retains merge authority.

### Review the frontend implementation

> Sutra, route the approved frontend PR to Dharma for architecture review. Verify scope discipline, service-boundary preservation, data compatibility, accessibility, deletion safety, and focused tests. Do not merge. Keep requested changes bounded to the approved Issue.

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

> Sutra, perform a bounded completion audit for #20, #31, and #32. Compare each acceptance criterion with the current repository, merged PRs, comments, and Wiki. Do not close an Issue based on assumption or stale comments. Report the evidence and identify which Issues are genuinely complete and ready for Ron’s closure decision.

### Handle scope changes

> Sutra, the proposed change materially affects the approved scope. Do not implement, publish, update a PR, or modify the repository. Summarize the changed outcome, acceptance criteria, dependencies, risks, and affected Issues. Request renewed explicit approval from Ron on the same relevant Issue before any consequential work continues.
