# Kriya Stack - Rollout Map

> **Status:** Approved planning document
> **Scope:** Planned rollout of Kriya Stack guidance into the private sandbox consumer
> **Authority:** Planning record only; Ron retains architecture, approval, publication, and merge authority
> **Recorded:** 2026-12-07
> **Provenance:** Issue [#80](https://github.com/breierron/kriyastack/issues/80) and its approved Wiki-publication scope
> **Related repository:** [kriyastack-sandbox](https://github.com/breierron/kriyastack-sandbox)
> **Published facts:** The sandbox repository is private, uses `main`, and currently contains only a Hello World README.
> **Remaining uncertainty:** The sandbox architecture, the exact guidance distribution format, and the definition of POC success still require decisions in their own Issues.
> **Boundary:** This page does not authorize sandbox integration, application implementation, workout-app adoption, credentials, deployment, runtime redesign, or deletion of application code.

## Purpose

This page explains how Kriya Stack may later be consumed as repository-discovered
guidance and skills by a separate sandbox repository. The intended first
consumer is a small browser application built through the GitHub Issue, pull
request, review, and documentation process.

The sandbox is a consumer for validation. It is not a new runtime host for
Kriya Stack, and this plan does not move the workout application into it.

## Current state

- The private repository `breierron/kriyastack-sandbox` has been created.
- Its default branch is `main`.
- Its only committed content is a minimal `README.md` containing `Hello World`.
- No Kriya guidance, application code, credentials, deployment configuration,
  or runtime host has been added.

Creating the empty repository is complete. It is separate from approving the
sandbox to consume Kriya Stack or beginning application implementation.

## Rollout sequence

The GitHub milestone numbers are not the rollout order. GitHub currently
records the milestones as:

- **Sandbox Plugin POC** - milestone 1
- **Workout Application Adoption** - milestone 2
- **Kriya Stack 1.0 - Consumer Readiness** - milestone 3

The dependency order is:

**Kriya Stack 1.0 - Consumer Readiness -> Sandbox Plugin POC -> separate
Workout Application Adoption decision**

### Kriya Stack 1.0 - Consumer Readiness

Prepare the smallest reliable foundation that the sandbox can consume:

- Define and version the repository-discovered guidance contract.
- Validate discovery, authority boundaries, and propose-only behavior with a
  clean fixture consumer.
- Prepare the minimum onboarding and architecture-to-Issue path.
- Establish the Issues, labels, milestones, and dependency records needed to
  show the sandbox plan.
- Record an immutable Kriya Stack release or tag for consumption.

Workflow improvements such as documentation-drift reporting, review
ceremonies, PR-quality automation, Projects/views, templates, Actions,
CODEOWNERS, and rulesets can be added later when their value is demonstrated.

### Sandbox Plugin POC

After Kriya Stack 1.0 readiness work and a separate approval to consume Kriya
Stack:

- Confirm the sandbox architecture and browser-app scope.
- Add the agreed repository-discovered Kriya guidance.
- Test clean, missing, malformed, version, and path cases.
- Build a small browser application through Issues, pull requests, reviews,
  and documentation evidence.
- Record what worked, what did not, and any proposed contract changes.

The sandbox POC must not silently expand into workout-app extraction,
production deployment, credential work, or runtime redesign.

### Workout Application Adoption

Only after the Sandbox Plugin POC is evaluated may Ron decide whether to
consider the workout application as another consumer. That decision requires its own
architecture, ownership, extraction, validation, and implementation approvals.

## Approval gates

1. **Repository creation:** complete. The empty private sandbox exists.
2. **Kriya Stack 1.0 readiness:** define and validate the guidance contract, fixture,
   minimum planning records, and immutable source release.
3. **Sandbox consumption:** Ron approves the architecture and the specific
   integration scope on its own Issue.
4. **Sandbox implementation:** work proceeds through approved Issues, pull
   requests, reviews, and validation evidence.
5. **Workout adoption:** Ron separately decides whether the POC justifies
   evaluating the workout application.

Approval of one gate does not approve the next gate. GitHub labels,
assignments, reviews, checks, and Project views organize or report work; they
do not replace Ron's approval or merge authority.

## GitHub record

The visible record remains in GitHub:

- [Issue #80 - Create rollout map for Kriya Stack milestones](https://github.com/breierron/kriyastack/issues/80)
- [Kriya Stack repository](https://github.com/breierron/kriyastack)
- [Sandbox repository](https://github.com/breierron/kriyastack-sandbox)

This page is a planning document. Future implementation, Wiki changes,
repository integration, and application decisions require their own explicit
scope and approval.
