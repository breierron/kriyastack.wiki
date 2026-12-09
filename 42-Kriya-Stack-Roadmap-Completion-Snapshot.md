# Kriya Stack — Roadmap — Completion Snapshot

> **Status:** Dated snapshot
> **Scope:** Historical completion planning
> **Authority:** Dated snapshot; not a current completion claim or authorization.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Kriya-Stack-Completion-Roadmap.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

> **Current records:** The accepted current boundary is in the
> [repository architecture document](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md).
> The fresh sandbox roadmap is tracked in
> [Issue #116](https://github.com/breierron/kriyastack/issues/116); this dated
> snapshot is not the current roadmap.
<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/karma.png" width="96" alt="Karma: four ascending colored steps linked by a rising teal path."> **Karma**

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/sutra.png" width="96" alt="Sutra: a continuous teal thread weaving through four colored nodes."> **Sutra**

## Current working-plan reconciliation

> **Snapshot:** 2026-12-08T11:39:47Z
> **Source:** GitHub Issues and comments, merged PRs, repository `main`, and this Wiki page.
> **Authority:** Dated coordination record; not live monitoring, implementation authorization, or merge approval.

Ron approved publication of this reconciliation on Issue [#101](https://github.com/breierron/kriyastack/issues/101) at 2026-12-08T11:38:58Z. The current GitHub inventory contains these open Issues:

- **#73** — Sandbox plugin validation app; architecture proposal approved, but repository creation and implementation remain unapproved.
- **#81** — Plugin fixture and authority-boundary validation; no same-Issue Ron approval recorded.
- **#82** — Consumer onboarding and architecture-to-Issue path; no same-Issue Ron approval recorded.
- **#83** — Immutable Kriya Stack 1.0 baseline; no same-Issue Ron approval recorded.
- **#84–#90** — Engineering-principle, Wiki, GitHub workflow, role-coverage, deferral, and Project-pattern research/planning Issues.
- **#91–#93** — candidate-agent evaluations; proposal-only.
- **#100** — Adoption of agent headers in future comments and documents; no same-Issue Ron approval recorded.
- **#101** — This working-plan reconciliation; publication approved, with implementation and merge authority unchanged.

### Recommended completion sequence

1. **Consumer readiness:** #83 → #81 → #82 → #73. Resolve the baseline policy first, validate the fixture and authority boundaries, document the consumer path, then resolve the remaining sandbox decisions. Any repository creation or implementation needs a separate approved scope.
2. **Engineering-principle and workflow evidence:** #84 → #85–#90. Keep research, recommendations, planning, publication, Project configuration, and technology selection as separate approved scopes.
3. **Candidate-agent evaluations:** #91–#93. Keep these proposal-only until their boundaries and evidence are evaluated.
4. **Presentation adoption:** #100. Use dark headers in future GitHub comments and light headers in repository/Wiki documents, with one example and one validation fixture; do not migrate historical content.

Completed evidence informing this plan includes Issues **#94, #96, and #98** and merged PRs **#95, #97, and #99**. Those results are completed evidence, not reopened work.

### Boundaries and limitations

- No Issue, label, assignment, dependency, approval, PR, or merge state was changed by this publication.
- Silence, an open Issue, an assignment, or a request for handoff does not establish approval or active work.
- GitHub does not provide automatic comment monitoring or multi-agent coordination for this record.
- Any discrepancy between this snapshot and later GitHub state should be handled by a dated reconciliation, not silent rewriting.
- The three Initial Security Review findings remain unaffected by this documentation publication: browser `localStorage` data, GCP snapshot integrity metadata, and ADC/runtime permission boundaries.

### Sources

- [Issue #101 — Reconcile and publish the working plan](https://github.com/breierron/kriyastack/issues/101)
- [Issue #73](https://github.com/breierron/kriyastack/issues/73), [#81](https://github.com/breierron/kriyastack/issues/81), [#82](https://github.com/breierron/kriyastack/issues/82), [#83](https://github.com/breierron/kriyastack/issues/83)
- [Issues #84–#93](https://github.com/breierron/kriyastack/issues?q=is%3Aissue+is%3Aopen)
- [Issue #100 — Adopt agent headers](https://github.com/breierron/kriyastack/issues/100)
- [Merged PR #95](https://github.com/breierron/kriyastack/pull/95), [#97](https://github.com/breierron/kriyastack/pull/97), and [#99](https://github.com/breierron/kriyastack/pull/99)

> **Roadmap snapshot: 2026-12-07T21:22:00Z.** This page records sequencing and
> coordination guidance; it does not authorize application-code
> implementation. It was reconciled against the GitHub Issues, pull requests,
> repository state, and current Wiki at the exact snapshot timestamp above.

The current Kriya Stack and sandbox boundary is recorded in the
[repository architecture document](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md).
The historical [Target Stack Boundary](31-Kriya-Stack-Architecture-Target-Stack-Boundary)
proposal preserves the earlier Issue #53 boundary discussion and does not
authorize extraction or implementation.

## GitHub inventory at snapshot time

### Open Issues at snapshot time

- **#40** — Diagnose the import failure; evidence is still required.
- **#48** — Refresh this Completion Roadmap; this reconciliation.
- **#49** — Add the implementation handoff and PR evidence checklist.
- **#50** — Define a documentation freshness checkpoint; not implemented in
  this reconciliation.
- **#51** — Centralize GitHub role-attribution limitations.
- **#52** — Add a retrospective and decision-record skill.
- **#53** — Define the target architecture.
- **#54** — Inventory and approve the extraction boundary.
- **#55** — Create the separate website repository.
- **#56** — Define the plugin contract.
- **#57** — Validate the extracted application against the plugin contract.
- **#58** — Remove migrated application code; destructive and separately gated.
- **#59** — Reconcile application Issues after extraction.

### Closed Issues

The closed Issues are **#4, #5, #7, #9, #10, #12, #13, #14, #15, #16,
#17, #18, #19, #20, #21, #27, #31, #32, #35, #37, #39, #41, #42, #45, #46,
#60, and #61**. Issue #5 is closed tracking work; #20 is historical
architecture context; #60 records future persistence scope; and #61 published
the transition roadmap.

### Pull requests

At the exact snapshot timestamp, the listed pull requests were all merged:
**#6, #8, #11, #22, #23, #24, #25, #26, #28, #29, #30, #33, #34, #36, #38,
#43, #44, and #47**. PR **#62** was opened at 2026-12-07T21:23:07Z and PR
**#63** at 2026-12-07T21:23:23Z, both after this snapshot. They are later
workflow activity, not omissions from the reconciled inventory.

## Dependency diagram

```mermaid
flowchart TD
  W["#48-#52 workflow/documentation tracks"] --> A["Ron approves each Issue separately"]
  A --> R["Reconcile shared guidance one track at a time"]
  X["#53 target architecture"] --> B["#54 extraction boundary"]
  B --> C["#55 website repository"]
  B --> D["#56 plugin contract"]
  C --> E["#57 extracted-app validation"]
  D --> E
  E --> F["#58 destructive removal<br/>separate approval"]
  F -->   G["#59 application-Issue reconciliation"]
  G -. historical planning context .-> H["#60 closed persistence scope"]
  I["#40 import diagnosis"] -. independent evidence .-> G
  Q["#5 QA gap"] -. future decision .-> R
```

The completed implementation path is **#15 → #19 → #27 → #16 → #35/#36 →
#37/#38 → #39/#43 → #41 → #42/#44**. The workflow/documentation tracks **#48-#52** are independent but must
serialize shared-file ownership. The repository-boundary sequence is **#53 →
#54 → (#55 and #56) → #57 → #58 → #59**. Issue #60 is closed planning context;
any persistence implementation requires a new, separately approved Issue in
the owning repository. Issue #40 remains an independent evidence-gathering
track.

## Staged roadmap and remaining actions

### 1. Completed implementation and workflow increments

The frontend, local service, GCP persistence, navigation controls, Engineering
Principles Wiki, and shared lifecycle skills are complete and represented by
the merged PRs listed above. The security review (#17) is also closed; its
three medium-severity concerns remain owner decisions or separate remediation
work, not authorization.

### 2. Workflow and documentation tracks — approved individually, not implied

Review **#49, #50, #51, and #52** separately after #48. This page records the
current state but does not implement those Issues. In particular, #50's
freshness checkpoint is deliberately excluded from this PR and remains a
separate approved scope.

### 3. Repository-boundary planning

Approve and complete **#53**, then **#54**, before creating or moving the
website repository. After those decisions, **#55** and **#56** may be planned
in parallel. Do not remove application code until #57's validation evidence is
accepted.

### 4. Extraction, reconciliation, and persistence decisions

After #57, #58 requires separate approval for destructive removal, followed by
#59's ownership reconciliation. Issue #60's future persistence scope is
closed; implementation still requires a new, separately approved Issue in the
repository that owns the website. Closing #20 did not authorize new
persistence implementation.

### 5. Independent tracks

Capture the exact error, browser and console context, CSV header and encoding,
and a minimal reproducer for #40 before defining a fix. Keep #40 separate from
security review and repository extraction. Issue #5 is closed tracking work;
any future QA proposal requires a new Issue with its own explicit approval.

## Approval gates and scope controls

- Research and recommendations are not execution authorization.
- Before code changes, Wiki publication, PR updates, or other consequential
  writes, verify an explicit approval comment by Ron (`@breierron`) on the same
  relevant Issue.
- Approval must identify the approved scope and acceptance criteria; assignment,
  labels, silence, or approval elsewhere do not substitute.
- If scope, constraints, or acceptance criteria materially change, stop and
  obtain renewed approval on that Issue.
- Approval of #48 authorizes this documentation reconciliation only. It does
  not authorize #49, #50, #51, #52,   application implementation, agent or
  workflow changes, credentials, deployment, security remediation,
  repository extraction, or destructive deletion.
- Ron retains product, architecture, publication, approval, and merge
  authority. Agents do not merge pull requests.
- Issues are closed only after acceptance criteria and merged or published
  evidence are verified; a suggestion of completion is not sufficient.

## Security awareness status for this documentation change

The Initial Security Review findings are **deferred** and unaffected by this
documentation-only reconciliation:

1. browser `localStorage` contains unencrypted personal and Strava-derived
   data;
2. GCP snapshot integrity metadata is not independently authenticated; and
3. ADC permissions depend on the runtime environment.

No runtime, IAM, credential, storage, cryptographic, infrastructure, or Wiki
security-remediation change is authorized by this page.

## Snapshot source and limitations

The snapshot source is the GitHub repository's Issues and pull requests,
repository `main` state, and the complete current Wiki read at
**2026-12-07T21:22:00Z**. PRs #62 and #63 were created afterward and are
explained above. GitHub state can change after publication. The repository PR
for this reconciliation records implementation evidence; the Wiki page is the
published roadmap source.

For any new implementation or Wiki publication, add an explicit approval
comment to the same Issue before work begins:

> Approved: proceed with the scope and acceptance criteria in this Issue.
