# Kriya Stack Completion Roadmap

> Roadmap snapshot: 2026-12-07. This page records sequencing and coordination guidance; it does not authorize application-code implementation. The frontend, GCP, navigation-control, wiki, and shared workflow-skill increments are complete. The next planned work is the approved security review, while the import bug remains unclassified.

## Current issue inventory

### Open

- **#5** — Track absence of an independent QA/test role. This is a visible future gap, not an approved role design or implementation.
- **#17** — Conduct a repository security review after planned work.
- **#18** — Review agent roles and workflows using lessons learned.
- **#20** — Move workout persistence to cloud storage. Planning and architecture are complete; implementation is not authorized by this Issue.
- **#40** — Received error trying to import runs. The failure is not yet classified; capture reproducible error, CSV, browser, and persistence details before implementation.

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
- **#37** — Implement personal GCP Parquet persistence; [PR #38](https://github.com/breierron/kriyastack/pull/38) merged.
- **#39** — Fix list/calendar navigation controls; [PR #43](https://github.com/breierron/kriyastack/pull/43) merged.
- **#41** — Create Engineering Principles wiki and initial subpages; published in the Wiki.
- **#42** — Add shared GitHub Issue and PR lifecycle skills; [PR #44](https://github.com/breierron/kriyastack/pull/44) merged.

## Dependency diagram

```mermaid
flowchart TD
  I12["#12 identities and avatars"] --> I13["#13 presentation"]
  I15["#15 table/calendar and model"] --> I19["#19 service boundary"]
  I19 --> I27["#27 pagination"]
  I27 --> I16["#16 presentation modularization"]
  I20["#20 approved architecture/design"] --> F["#35 frontend implementation"]
  I20 --> G["#37 GCP persistence"]
  F --> G
  F --> I39["#39 navigation controls"]
  G --> I39
  I39 --> I41["#41 Engineering Principles Wiki"]
  I41 --> I42["#42 workflow skills"]
  I42 --> S["#17 security review"]
  I21["#21 approval gate"] -. governs .-> F
  I21 -. governs .-> G
  S --> R["#18 workflow retrospective"]
  I40["#40 import diagnosis"] -. independent .-> S
  I5["#5 QA gap"] -. deferred consideration .-> R
```

The completed implementation path was **#15 → #19 → #27 → #16 → #35/#36 → #37/#38 → #39/#43 → #41 → #42/#44**. The next planned work is the security review; #40 remains an independent diagnosis track, and application persistence implementation is not being expanded in this roadmap step.

## Staged roadmap

### 1. Documentation and workflow increments — complete

- #31 and #32 are closed after their evidence and documentation work were completed.
- #41's Engineering Principles parent page and two subpages are published and linked.
- #42's shared Issue and PR workflow skills are merged and include agent attribution guidance.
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

### 3. GCP persistence increment — complete

Issue #37 was separately approved, implemented in PR #38, reviewed by Dharma, and merged. It delivered:

- exactly `local` and `gcp` persistence modes;
- local ADC helper boundary with no credentials in browser JavaScript or the repository;
- project `kriyastack-dev` and bucket `gs://kriyastack-dev-workouts`;
- versioned planned/actual `WorkoutRecord` data and provenance;
- immutable, date-partitioned Parquet snapshots;
- manifest and generation-checked `manifests/current.json`;
- JSON backup, preview/validation, explicit duplicate handling, and read-back verification;
- visible cloud failures, manual retry/re-entry, no silent Local Storage fallback, and no automatic local clearing.

Iceberg, Spark, databases, deployed browser authentication, multi-user support, offline sync, production recovery, and Wikidiary remain deferred.

### 4. Security review — #17 — next

The frontend, GCP, navigation-control, Wiki, and workflow-skill increments are now complete. Invoke the dedicated security-review agent next. Review repository-controlled application code, CSV import, browser persistence, ADC/helper boundaries, agent definitions, GitHub workflows, Wiki handling, attribution guidance, and permission boundaries. The review must not modify code or configuration. Remediation requires separate approval and bounded work.

### 5. Workflow retrospective — #18

After implementation and the security review, conduct the evidence-based retrospective required by #18. Assess role boundaries, approval gates, handoffs, documentation freshness, and process friction. Recommendations remain advisory until Ron approves separate changes.

### 6. Import diagnosis — #40

Capture the exact error, browser and console context, CSV header and encoding,
and a minimal reproducer. Classify the failure as file reading, CSV parsing,
browser behavior, or persistence before defining an implementation scope. Keep
it separate from the security review and navigation-control fix.

### 7. QA gap — #5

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
- **Documentation drift:** verify merged PRs, Wiki pages, and current repository state before closing or revising roadmap items.
- **Overloaded increments:** keep frontend and GCP implementation Issues separate unless Ron explicitly chooses a combined scope.

## Completion and closure criteria

- **#35:** acceptance tests passed, direct-open behavior and stored data remained compatible, Dharma approved PR #36, and PR #36 merged.
- **#37:** GCP adapter, local ADC boundary, snapshot/manifest protocol, migration safeguards, failure behavior, and focused tests were implemented in PR #38; Dharma approved the revised PR and PR #38 merged.
- **#39:** list and calendar controls are visible and functional only in their intended views; regression tests passed; Dharma reviewed PR #43; and PR #43 merged.
- **#41:** the approved Engineering Principles parent page and Clean Code and GCP Engineering subpages were published and linked.
- **#42:** the two shared lifecycle skills, approval-gate guidance, and agent attribution convention were implemented and merged in PR #44.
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

### GCP implementation — completed in #37/#38

The GCP implementation was approved, reviewed, and merged. No further prompt is required unless a bounded follow-up is identified.

### Run security review #17

> Sutra, invoke the dedicated security-review agent for Issue #17 after the approved implementation work is complete. Review only repository-controlled application code, data flows, CSV import, browser persistence, ADC/helper boundaries, agent definitions, GitHub workflows, Wiki handling, and permission boundaries. Do not modify code or configuration. Report confirmed findings, risks, evidence, limitations, and separate remediation recommendations for Ron.

### Run workflow retrospective #18

> Sutra, coordinate the advisory retrospective in Issue #18 using evidence from the completed Issues, PRs, reviews, and security findings. Assess role boundaries, approval gates, handoffs, documentation freshness, and unnecessary process friction. Do not modify agents, code, Issues, or Wiki content. Separate observations from optional recommendations.

### Close completed Issues

> Sutra, perform a bounded completion audit for #20, #31, #32, and #35. Compare each acceptance criterion with the current repository, merged PRs, comments, and Wiki. Do not close an Issue based on assumption or stale comments. Report the evidence and identify which Issues are genuinely complete and ready for Ron’s closure decision.

### Handle scope changes

> Sutra, the proposed change materially affects the approved scope. Do not implement, publish, update a PR, or modify the repository. Summarize the changed outcome, acceptance criteria, dependencies, risks, and affected Issues. Request renewed explicit approval from Ron on the same relevant Issue before any consequential work continues.
