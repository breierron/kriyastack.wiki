# Kriya Stack — Engineering Principles

> **Status:** Current guidance
> **Scope:** Kriya Stack engineering principles
> **Authority:** Repository guidance; not implementation authorization.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The repository on `main` is canonical for current agent-facing guidance. The durable principles represented here are maintained in the [repository README](https://github.com/breierron/kriyastack/blob/main/README.md), [knowledge model](https://github.com/breierron/kriyastack/blob/main/docs/architecture/knowledge-model.md), [agentic workflow boundaries](https://github.com/breierron/kriyastack/blob/main/docs/architecture/agentic-workflow-boundaries.md), [GitHub and Copilot guidance](https://github.com/breierron/kriyastack/blob/main/docs/process/github-copilot.md), [cost-aware workflows](https://github.com/breierron/kriyastack/blob/main/docs/process/cost-aware-workflows.md), [architecture-to-Issues workflow](https://github.com/breierron/kriyastack/blob/main/docs/process/architecture-to-issues.md), [feedback loops](https://github.com/breierron/kriyastack/blob/main/docs/process/feedback-loops.md), and [role-attribution guidance](https://github.com/breierron/kriyastack/blob/main/docs/role-attribution.md). This Wiki remains the human-facing explanation and provenance record.
>
> **Ownership:** Owner: Sutra. Reviewers: Dharma / Vidya / Ron. Review when related guidance changes. This addition was prepared by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); it does not authorize implementation, publication, approval, or merge.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds repository authority links and ownership context while retaining the prior principles, status, provenance, uncertainty, and non-authorization boundary. Remaining uncertainty is source freshness and proposal acceptance; this revision does not authorize implementation or change agent/workflow behavior.

> **Issue #111 publication record:** Source Issue [#111](https://github.com/breierron/kriyastack/issues/111). Exact pages changed: `00-Kriya-Stack-Home`, `10-Kriya-Stack-Engineering-Principles`, `11-Kriya-Stack-Engineering-Principles-Agent-Knowledge`, `13-Kriya-Stack-Engineering-Principles-Agentic-Stacks`, `14-Kriya-Stack-Engineering-Principles-GitHub-Copilot`, `16-Kriya-Stack-Engineering-Principles-Cost-Aware-Workflows`, `17-Kriya-Stack-Engineering-Principles-Architecture-to-Issues-PRs`, and `18-Kriya-Stack-Engineering-Principles-Feedback-Loops`. Publication date: 2026-12-09. Content commit: `26f0c8f0f508ddf0b65d5926213a9a842c140eb3`. Publication-record commit: `420402c61e66756d8e24c900a86d64c20115ae10`.
>
> **Vidya validation (2026-12-09):** Read-only validation passed for meaning and canonical-link placement across all eight pages. Vidya did not edit or publish Wiki content; this validation does not create authorization or formal approval.

Engineering Principles describe how Kriya Stack makes technical tradeoffs while
remaining understandable, useful, secure, and proportionate to its current
needs.

These pages are advisory internal development guidance. They do not replace
Issue approval, role-specific agent guidance, or Ron's product, architecture,
and merge authority.

Published Wiki pages are records of documented guidance and provenance. They
do not authorize implementation, publication, approval, or merge.

**Publication provenance:** Issue [#67](https://github.com/breierron/kriyastack/issues/67),
Wiki commit `0082f14`.

Related publication: [Candidate Agent Additions](71-Kriya-Stack-Candidate-Agent-Additions),
Issue [#70](https://github.com/breierron/kriyastack/issues/70), Wiki commit
`08bae7e`.

Related publication: [Agent Feedback Loops and Kanban Flow](18-Kriya-Stack-Engineering-Principles-Feedback-Loops),
Issue [#71](https://github.com/breierron/kriyastack/issues/71); Wiki commit
`8621723`.

## Table of contents

- [How to apply these principles](#how-to-apply-these-principles)
- Principle pages
  - [Clean Code](15-Kriya-Stack-Engineering-Principles-Clean-Code)
  - [Best Practices in GCP Engineering](62-Kriya-Stack-Application-History-GCP-Engineering)
  - [Agentic Engineering Stacks](13-Kriya-Stack-Engineering-Principles-Agentic-Stacks)
  - [GitHub and Copilot as the Software-Creation Platform](14-Kriya-Stack-Engineering-Principles-GitHub-Copilot)
  - [Agent Knowledge Architecture](11-Kriya-Stack-Engineering-Principles-Agent-Knowledge)
  - [Evaluating Agent and Workflow Quality](12-Kriya-Stack-Engineering-Principles-Workflow-Quality)
  - [Cost-Aware Agentic Workflows](16-Kriya-Stack-Engineering-Principles-Cost-Aware-Workflows)
  - [Architecture Documents to Issues and Pull Requests](17-Kriya-Stack-Engineering-Principles-Architecture-to-Issues-PRs)
  - [Agent Feedback Loops and Kanban Flow](18-Kriya-Stack-Engineering-Principles-Feedback-Loops)
- [Candidate Agent Additions](71-Kriya-Stack-Candidate-Agent-Additions)
- [Durable principles and local conventions](#durable-principles-and-local-conventions)
- [Decision and exception record](#decision-and-exception-record)

## How to apply these principles

1. Prefer the smallest solution that satisfies the current need.
2. Favor evidence, user impact, security, and maintainability over personal
   preference.
3. Keep changes focused and reviewable.
4. Add or update tests when behavior changes.
5. Preserve compatibility intentionally.
6. Keep browser, service, persistence, and cloud boundaries explicit.
7. Record significant technical decisions and exceptions.
8. Improve code health continuously rather than pursuing theoretical perfection.

Google's engineering guidance supports small, self-contained changes with
related tests and recommends continuous improvement rather than perfection.

Sources:

- [Google Engineering Practices - Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)

## Principle pages

### [Clean Code](15-Kriya-Stack-Engineering-Principles-Clean-Code)

Guidance for understandable, cohesive, testable, and appropriately simple
JavaScript and Node code.

### [Best Practices in GCP Engineering](62-Kriya-Stack-Application-History-GCP-Engineering)

Guidance for authentication, IAM, Cloud Storage, reliability, observability,
cost, and operational decisions when Kriya Stack uses Google Cloud.

### [GitHub and Copilot as the Software-Creation Platform](14-Kriya-Stack-Engineering-Principles-GitHub-Copilot)

The platform and authority model for using GitHub and Copilot to create
software.

### [Agent Knowledge Architecture](11-Kriya-Stack-Engineering-Principles-Agent-Knowledge)

How agents use, distinguish, maintain, and cite project knowledge.

### [Evaluating Agent and Workflow Quality](12-Kriya-Stack-Engineering-Principles-Workflow-Quality)

How to evaluate complete agent-assisted workflows instead of judging plausible
output alone.

### [Cost-Aware Agentic Workflows](16-Kriya-Stack-Engineering-Principles-Cost-Aware-Workflows)

How to control computational, financial, latency, and human-review costs.

### [Architecture Documents to Issues and Pull Requests](17-Kriya-Stack-Engineering-Principles-Architecture-to-Issues-PRs)

How architectural reasoning becomes bounded, approved, traceable delivery.

### [Agent Feedback Loops and Kanban Flow](18-Kriya-Stack-Engineering-Principles-Feedback-Loops)

How canonical GitHub records, bounded handoffs, response states, and visible
flow discipline support agent feedback loops without turning policy into hard
GitHub invariants.

## Durable principles and local conventions

Durable principles include clear intent, meaningful boundaries, least
privilege, secret protection, behavior-preserving refactoring, tested behavior,
explicit failure handling, avoiding unnecessary complexity, and incremental
delivery.

Local conventions - such as quote style, use of `var`, file organization, lint
rules, or exact test commands - are project decisions, not universal Clean Code
or GCP requirements.

## Decision and exception record

When a principle is intentionally not followed, document:

- the decision;
- the reason and evidence;
- the affected scope;
- the expected duration;
- the owner and review point, if applicable.
