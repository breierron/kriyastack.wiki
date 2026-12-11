# Kriya Stack — Architecture — Target Stack Boundary

> **Status:** Superseded historical proposal
> **Scope:** Proposed Kriya Stack target architecture
> **Authority:** Historical proposal only; the current boundary is recorded in the repository architecture document and this page does not authorize implementation.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Kriya-Stack-Agentic-Engineering-Stack-Target-Architecture.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** This page preserves the proposal and its historical Issue sequence; current boundary details, sandbox scope, and implementation readiness are governed by the repository architecture document and current Issues.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
> **Proposal only — Issue [#53](https://github.com/breierron/kriyastack/issues/53).**
> This page proposes the boundary between Kriya Stack's development-agent
> stack/future plugin host and the future website repository. It does not
> authorize extraction, repository creation, plugin implementation, or other
> consequential work.
> **Replacement:** [Current Kriya Stack and Sandbox Boundary](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md), recorded under [Issue #114](https://github.com/breierron/kriyastack/issues/114).

**Status:** Superseded historical proposal

**Recorded:** 2026-12-07T21:52:21Z

## Scope and baseline

The current Kriya Stack and sandbox boundary is recorded in the
[repository architecture document](https://github.com/breierron/kriyastack/blob/main/docs/architecture/current-stack-and-sandbox-boundary.md).
This page remains available because it preserves the proposal, its sources,
and its historical decision sequence.

The [Kriya Stack Prototype Architecture](61-Kriya-Stack-Prototype-Architecture-Workout-Application)
remains the historical/application baseline for the personal workout prototype.
It describes the browser app, workout model, persistence modes, GCP helper
boundary, and prototype non-goals. This page does not revise that design.

This page defines only the proposed long-term responsibility boundary:

- **Kriya Stack:** reusable engineering workflow, agent roles and guidance, and
  a future plugin host.
- **Future application repository:** website, application domain, persistence,
  deployment, and application operations.
- **Ron:** final product, architecture, approval, merge, and publication
  authority in both repositories and the Wiki.

## Responsibilities retained by Kriya Stack

Kriya Stack should own:

- role definitions and guidance for Sutra, Dharma, Karma, Vidya, and any later
  approved roles;
- workflow entry points, Issue/PR handoffs, bounded delegation guidance, and
  evidence recording;
- shared architecture, engineering, security-awareness, and role-attribution
  guidance for the agent stack;
- a future plugin-host boundary, including registration, compatibility,
  capability declarations, invocation, and host-level policy enforcement;
- host-level run evidence, failure reporting, and validation/evaluation tools,
  when separately approved.

Kriya Stack should not own website screens, workout-domain rules, application
persistence, application data, or application deployment.

## Responsibilities of the future application repository

The future application repository should own:

- browser/UI pages, accessibility, navigation, and application orchestration;
- workout/activity records, domain rules, imports/exports, and migrations;
- application persistence adapters and recovery behavior;
- application tests, fixtures, runtime configuration, deployment, and operations;
- application-specific external-provider integrations and failure handling;
- application-specific plugins or adapters implementing the approved host
  contract.

The application repository may consume Kriya Stack guidance and host services,
but remains independently understandable and testable. The plugin boundary
must not transfer application data ownership to Kriya Stack.

## Ownership and authority

| Concern | Role | Boundary |
| --- | --- | --- |
| Request capture and coordination | Sutra | Routes bounded work; does not decide, approve, or merge. |
| Architecture and engineering review | Dharma | Advises and reviews; does not approve its own proposal or merge. |
| Approved implementation | Karma | Implements approved scope; does not expand, approve, or merge it. |
| Bounded technical research | Vidya | Supplies evidence; does not implement or decide. |
| Product, architecture, publication, approval, and merge | Ron | Final human authority. |
| Plugin execution | Host and plugin | Limited by an approved contract and capabilities; neither gains Ron's authority. |

Role labels and avatars identify project-role content. They do not create
separate agent identities or formal approval mechanisms.

## Approval, merge, and publication gates

The current human-controlled gate remains in force:

1. Define the outcome and acceptance criteria in the relevant Issue.
2. Research and review may occur before approval.
3. Before implementation or another consequential write—including Wiki
   publication, plugin registration, or PR updates—verify an explicit approval
   comment by `@breierron` on that same Issue.
4. If scope or acceptance criteria materially change, obtain renewed approval
   on that Issue.
5. Ron decides whether to approve, merge, publish, defer, or reject the work.

Assignment, labels, passing tests, another agent's review, or silence do not
substitute for approval. Agents do not approve their own work, merge pull
requests, or present this proposal as an approved implementation decision.

Wiki pages are published artifacts, not pull-request branches. Future Wiki
updates must record their approved scope, publication page/commit, and sources.

## Proposed plugin-host boundary

The exact contract belongs to separately approved [Issue
#56](https://github.com/breierron/kriyastack/issues/56). This page establishes
only the boundary.

### Host responsibilities

The future host may provide:

- plugin identity, version, compatibility, and lifecycle checks;
- explicit registration and allowlisted capabilities;
- scoped inputs/outputs, timeouts, cancellation, and failure isolation;
- structured run evidence and host-level policy checks;
- rejection of incompatible, unapproved, or over-privileged plugins.

### Plugin responsibilities

An application plugin may provide:

- application-specific behavior through declared capabilities;
- domain validation, tests, compatibility metadata, and migration notes;
- explicit data requirements and error results.

A plugin must not, by default, gain arbitrary filesystem, network, credential,
repository, Wiki, or GitHub write access. It must not bypass Issue approval,
code review, release controls, or Ron's authority; install another plugin;
publish itself; or store application records in Kriya Stack merely because the
host invokes it.

The host must not silently absorb application business logic or make product
decisions for the application repository.

## Explicit non-goals for Issue #53

This proposal does not:

- move, copy, delete, or refactor application code;
- create the future website repository or a package/host scaffold;
- implement a plugin host, plugin, SDK, or exact plugin contract;
- start or complete Issue #54's extraction inventory or boundary approval;
- choose deployment, cloud, database, authentication, or production topology;
- authorize credentials, IAM, persistence, cryptography, infrastructure, or
  security-remediation changes;
- define a multi-user product, marketplace, remote plugin distribution system,
  or generalized platform;
- establish exact models, budgets, tool allowlists, telemetry retention, or
  evaluation thresholds.

## Decisions still requiring Ron approval

1. Whether this responsibility split and repository boundary are the desired
   target.
2. The plugin execution model and isolation level.
3. The minimum plugin contract: lifecycle, data envelope, capabilities,
   compatibility, failure semantics, and trust model (#56).
4. Which policies belong in the host versus each application repository,
   including observability, evaluation, privacy, and retention.
5. The extraction inventory and ownership of shared tests, documentation,
   dependencies, and application-specific agent guidance (#54 and #55).
6. Whether the host is initially internal or intended for reuse beyond this
   application.
7. Release, distribution, and rollback rules for host versions and plugins.
8. Any security, credential, persistence, deployment, or operational changes
   needed to implement the approved target.

Nothing on this list is approved merely because it appears on this page.

## Sequencing

The roadmap sequence remains **#53 → #54 → (#55 and #56) → #57 → #58 → #59**.
This page supplies the proposal-level target for #53 only. #54 is the next
bounded step and must not move or copy files. Repository creation and
plugin-contract design follow only after their own Issue approvals.

## Sources and security status

Recorded against repository and Wiki state at 2026-12-07T21:52:21Z:

- [Issue #53](https://github.com/breierron/kriyastack/issues/53), approved
  proposal-only scope and acceptance criteria;
- [Issue #114](https://github.com/breierron/kriyastack/issues/114), current
  architecture and sandbox-boundary decision;
- [Issue #54](https://github.com/breierron/kriyastack/issues/54), deferred
  extraction inventory and boundary;
- repository `README.md` and [`docs/role-attribution.md`](https://github.com/breierron/kriyastack/blob/main/docs/role-attribution.md);
- [Kriya Stack Prototype Architecture](61-Kriya-Stack-Prototype-Architecture-Workout-Application);
- [Kriya Stack Completion Roadmap](42-Kriya-Stack-Roadmap-Completion-Snapshot);
- [Agentic Workflow Boundaries](https://github.com/breierron/kriyastack/blob/main/docs/architecture/agentic-workflow-boundaries.md).

The three Initial Security Review findings are **unaffected** by this
documentation-only proposal: unencrypted browser `localStorage`, unauthenticated
GCP snapshot integrity metadata, and runtime-dependent ADC permissions. This
status is awareness only, not remediation authorization.
