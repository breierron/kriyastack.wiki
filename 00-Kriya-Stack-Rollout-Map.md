# Kriya Stack - Rollout Map

> **Status:** Dated planning document; provenance correction published
> **Scope:** Planned rollout of Kriya Stack guidance into the private sandbox consumer
> **Authority:** Historical planning record only; Ron retains architecture, approval, publication, and merge authority
> **Recorded:** 2026-12-07; provenance correction: 2026-12-08
> **Provenance:** Issue [#80](https://github.com/breierron/kriyastack/issues/80), Ron's approved limited correction, and Issues [#81](https://github.com/breierron/kriyastack/issues/81), [#82](https://github.com/breierron/kriyastack/issues/82), and [#83](https://github.com/breierron/kriyastack/issues/83)
> **Related repository:** [kriyastack-sandbox](https://github.com/breierron/kriyastack-sandbox)
> **Published facts:** The sandbox repository is private, uses `main`, and currently contains only a Hello World README.
> **Remaining uncertainty:** Readiness Issues #81-#83 have no Ron implementation approval; the sandbox architecture/consumption decisions, immutable-ref policy, and POC success decision remain open in their relevant Issues. This page is not the current roadmap.
> **Boundary:** This page does not authorize sandbox integration, application implementation, workout-app adoption, credentials, deployment, runtime redesign, or deletion of application code.

> **Current records:** The accepted Kriya Stack and sandbox boundary is in the
> [repository architecture document](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md).
> The fresh sandbox roadmap is being prepared under
> [Issue #116](https://github.com/breierron/kriyastack/issues/116).

## Purpose

This page explains how Kriya Stack may later be consumed as repository-discovered guidance and skills by a separate sandbox repository. The intended first consumer is a small browser application built through the GitHub Issue, pull request, review, and documentation process.

The sandbox is a consumer for validation. It is not a new runtime host for Kriya Stack, and this plan does not move the workout application into it.

## Current state

- The private repository `breierron/kriyastack-sandbox` has been created.
- Its default branch is `main`.
- Its only committed content is a minimal `README.md` containing `Hello World`.
- No Kriya guidance, application code, credentials, deployment configuration, or runtime host has been added.
- [#56](https://github.com/breierron/kriyastack/issues/56) is the completed proposal-only plugin contract.
- [#73](https://github.com/breierron/kriyastack/issues/73) is the open sandbox validation-app architecture proposal; it does not authorize repository integration or implementation.
- [#80](https://github.com/breierron/kriyastack/issues/80) is the rollout coordination record and remains the source of truth for this planning correction.

Creating the empty repository is complete. It is separate from approving the sandbox to consume Kriya Stack or beginning application implementation.

## Rollout sequence

The GitHub milestone numbers are not the rollout order. GitHub currently records the milestones as:

- **Sandbox Plugin POC** - milestone 1
- **Workout Application Adoption** - milestone 2
- **Kriya Stack 1.0 - Consumer Readiness** - milestone 3

The dependency order is:

**Kriya Stack 1.0 - Consumer Readiness -> Sandbox Plugin POC -> separate Workout Application Adoption decision**

### Stage 1 - Kriya Stack 1.0 Consumer Readiness

Prepare the smallest reliable foundation that the sandbox can consume. The conceptual Stage 1 work is assigned to GitHub milestone **Kriya Stack 1.0 - Consumer Readiness (3)**, not to the numerically first Sandbox milestone.

| Stage 1 implementation item | Issue | Dependency | GitHub milestone | Evidence / disposition |
|---|---|---|---|---|
| Repository-discovered plugin contract is defined and versioned | [#56](https://github.com/breierron/kriyastack/issues/56) | Completed contract proposal; later fixture and baseline work depend on it | Kriya Stack 1.0 - Consumer Readiness (3) | Completed proposal and signed contract record; no plugin implementation authorized by #56 |
| Clean fixture validates discovery, authority boundaries, and propose-only behavior | [#81](https://github.com/breierron/kriyastack/issues/81) | #56; blocks sandbox consumption, not empty-repository creation | Kriya Stack 1.0 - Consumer Readiness (3) | Planned fixture/test evidence for valid, absent, malformed, unsupported-major, and missing-path/ref cases; implementation requires Ron approval on #81 |
| Consumer onboarding inspects a repository and guides the first architecture conversation | [#82](https://github.com/breierron/kriyastack/issues/82) | #56 and rollout scope #80; should precede sandbox consumption | Kriya Stack 1.0 - Consumer Readiness (3) | Planning/readiness flow with inputs, outputs, stopping condition, and unknowns; no implementation approval |
| Architecture becomes approved Issues with acceptance criteria and dependencies | [#82](https://github.com/breierron/kriyastack/issues/82) | #56, #80, and fixture authority evidence #81 | Kriya Stack 1.0 - Consumer Readiness (3) | One bounded architecture-to-Issue record with same-Issue Ron approval boundary; no automatic approval claim |
| Minimum Issues, milestones, links, and dependency records for the sandbox plan | [#80](https://github.com/breierron/kriyastack/issues/80) | Existing rollout coordination; #81-#83 provide the missing readiness decomposition | Kriya Stack 1.0 - Consumer Readiness (3) | **Planning-only:** this map and linked Issues are the visible record; child implementation remains separately approved |
| Documentation impact and drift are reported as work changes | [#80](https://github.com/breierron/kriyastack/issues/80) | Future evidence needed; not required for empty-repository creation or consumption gate | Kriya Stack 1.0 - Consumer Readiness (3) | **Deferred/planning-only:** no dedicated implementation Issue is created by this correction; do not treat #80 as implementation authorization |
| Handoff, specialist-review, and flow-review ceremonies support Kanban | [#72](https://github.com/breierron/kriyastack/issues/72) | Existing approved ceremony architecture; later evidence may be exercised during the POC | Kriya Stack 1.0 - Consumer Readiness (3) | Existing bounded ceremony/flow-review record; further implementation remains subject to its own same-Issue approval |
| PR quality reporting covers tests, coverage deltas, and security implications with limitations | [#80](https://github.com/breierron/kriyastack/issues/80) | Later implementation evidence; not a consumption prerequisite | Kriya Stack 1.0 - Consumer Readiness (3) | **Deferred/planning-only:** no dedicated implementation Issue yet; limitations and the security checkpoint must be explicit if later scoped |
| Human-facing Projects/views make active work, blockers, approvals, and next actions understandable | [#80](https://github.com/breierron/kriyastack/issues/80) | Optional visibility layer; GitHub Issues remain authoritative | Kriya Stack 1.0 - Consumer Readiness (3) | **Deferred:** not a 1.0 prerequisite; if retained, a separate bounded Issue must define the smallest read-only view and fields |
| Immutable release/tag records the stable 1.0 baseline | [#83](https://github.com/breierron/kriyastack/issues/83) | #56; coordinates with #81; gates consumption against a known ref, not repository creation | Kriya Stack 1.0 - Consumer Readiness (3) | Planned baseline/ref policy and reproducible verification; release/tag creation requires Ron approval on #83 |

#81, #82, and #83 are additional planning/readiness Issues only. None authorizes implementation until Ron explicitly approves that Issue's current scope and acceptance criteria in a comment on the same Issue.

### Stage 2 - Sandbox Plugin POC

After Stage 1 readiness and a separate approval to consume Kriya Stack:

| Stage 2 implementation item | Issue | Dependency | GitHub milestone | Evidence / disposition |
|---|---|---|---|---|
| Confirm private sandbox architecture and intentionally small browser-app scope | [#73](https://github.com/breierron/kriyastack/issues/73) | Empty private repository exists; Stage 1 #81-#83 and Ron's separate consumption decision precede integration | Sandbox Plugin POC (1) | Open architecture proposal with Ron approval for proposal only; repository creation/implementation remain separate approvals |
| Add the agreed repository-discovered Kriya guidance and contract fixture | [#73](https://github.com/breierron/kriyastack/issues/73) | #56, #81, #82, #83, and separate Ron approval for sandbox consumption | Sandbox Plugin POC (1) | Future clean-checkout evidence; **not authorized** by the current #73 architecture approval |
| Test clean, missing, malformed, version, path/ref, and boundary cases | [#73](https://github.com/breierron/kriyastack/issues/73) | #81 fixture/boundary evidence plus immutable baseline #83 | Sandbox Plugin POC (1) | Future reproducible local/test outputs recording inputs, expected/observed results, source ref, and limits |
| Build the small browser application through Issues, pull requests, reviews, and documentation evidence | [#73](https://github.com/breierron/kriyastack/issues/73) | Approved sandbox architecture, approved implementation Issue(s), and Stage 1 readiness | Sandbox Plugin POC (1) | Future linked PRs, tests, Dharma review conclusions, and documentation; no application implementation is authorized now |
| Record documentation, decisions, handoffs, reviews, and retrospective evidence | [#73](https://github.com/breierron/kriyastack/issues/73) | Sandbox implementation evidence and applicable ceremony guidance #72 | Sandbox Plugin POC (1) | Future visible GitHub/Wiki records and retrospective; **planning target**, not current completion evidence |
| Record explicit POC lessons, limits, and any proposed contract changes | [#73](https://github.com/breierron/kriyastack/issues/73) | Completed POC evidence and Ron's success decision | Sandbox Plugin POC (1) | Future retrospective/decision record; any contract change requires a separately approved scope |

Stage 2 does not authorize sandbox integration or application implementation. The current private sandbox state remains unchanged.

### Workout Application Adoption

Only after the Sandbox Plugin POC is evaluated may Ron decide whether to consider the workout application as another consumer. That decision requires its own architecture, ownership, extraction, validation, and implementation approvals. No Stage 3 implementation Issue is created or authorized by this page.

## GitHub capability disposition

| Capability | Disposition | Bounded use | Authority limit |
|---|---|---|---|
| Issues, comments, labels, named milestones | Useful now | Primary decomposition and visible status record | Labels, assignments, and milestones are not approval |
| Linked Issues and dependencies | Useful now | Represent the readiness/POC graph; ordinary links and explicit dependency text are sufficient | A link records dependency, not authorization |
| Pull requests, draft PRs, reviews, status checks | Useful later in implementation | Evidence and review gates | Checks/reviews do not replace Ron's same-Issue approval or merge decision |
| Wiki | Useful now for approved planning artifact | Publish this rollout map and preserve provenance | Wiki publication does not authorize implementation |
| Releases/tags | Required for Stage 1 baseline | Reproducible immutable consumer reference | Creation remains separately approved on #83 |
| Assignments, notifications, GitHub history | Useful now | Coordination and provenance | Not authorization signals |
| Projects, views, fields | Defer | Optional read aid only if a later Issue defines minimal value | Never a hidden source of authority |
| Issue/PR templates or forms | Defer | Add only if repeated patterns justify them | Not a prerequisite or approval substitute |
| Actions | Defer | Consider bounded tests/coverage/status reporting later | Automation cannot perform architecture review, approval, or publication |
| CODEOWNERS and rulesets | Defer | Consider only when collaboration/protection evidence justifies them | Cannot encode or replace Ron's approval gate |
| Discussions and external workflow databases | Out of scope | Issues remain the decision record | No parallel requirements or approval channel |

## Approval gates

1. **Repository creation:** complete. The empty private sandbox exists.
2. **Kriya Stack 1.0 readiness:** #56 contract is complete; #81 fixture/boundary validation, #82 onboarding/architecture-to-Issue path, and #83 immutable baseline remain separately approved readiness work.
3. **Sandbox consumption:** Ron approves the architecture and specific integration scope on its own Issue.
4. **Sandbox implementation:** work proceeds through approved Issues, pull requests, reviews, and validation evidence.
5. **Workout adoption:** Ron separately decides whether the POC justifies evaluating the workout application.

Approval of one gate does not approve the next gate. GitHub labels, assignments, reviews, checks, and Project views organize or report work; they do not replace Ron's approval or merge authority.

## Constraints and security boundary

- GitHub Issues, pull requests, milestones, and Wiki pages remain the visible record.
- Agents propose, research, implement approved work, review, and report evidence; they do not self-approve or merge.
- The initial plugin is repository-discovered guidance and skills, not a package runtime or cloud service.
- No workout application extraction, runtime redesign, credentials, deployment, or security remediation is authorized by this rollout map.
- The three findings in the [Initial Security Review](https://github.com/breierron/kriyastack/wiki/51-Kriya-Stack-Security-Review-Initial-2026-12-07) are unaffected/deferred by this planning correction; no browser storage, GCP snapshot integrity, or ADC/runtime permission changes were made.

## GitHub record

The visible record remains in GitHub:

- [Issue #80 - Create rollout map for Kriya Stack milestones](https://github.com/breierron/kriyastack/issues/80)
- [Issue #56 - Define the Kriya Stack plugin contract](https://github.com/breierron/kriyastack/issues/56)
- [Issue #81 - Validate plugin fixture and authority boundaries](https://github.com/breierron/kriyastack/issues/81)
- [Issue #82 - Define consumer onboarding and architecture-to-Issue path](https://github.com/breierron/kriyastack/issues/82)
- [Issue #83 - Define immutable Kriya Stack 1.0 baseline](https://github.com/breierron/kriyastack/issues/83)
- [Issue #73 - Define Kriya Stack sandbox plugin validation app](https://github.com/breierron/kriyastack/issues/73)
- [Issue #72 - Define ceremony skills for the Kanban flow](https://github.com/breierron/kriyastack/issues/72)
- [Kriya Stack repository](https://github.com/breierron/kriyastack)
- [Sandbox repository](https://github.com/breierron/kriyastack-sandbox)

This page is a planning document. Future implementation, Wiki changes, repository integration, and application decisions require their own explicit scope and approval.