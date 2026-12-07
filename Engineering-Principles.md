# Engineering Principles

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

Related publication: [Potential Futue Agent Additions](Potential-Futue-Agent-Additions),
Issue [#70](https://github.com/breierron/kriyastack/issues/70), Wiki commit
`08bae7e`.

Related publication: [Agent Feedback Loops and Kanban Flow](Engineering-Principles-Agent-Feedback-Loops-Kanban-Flow),
Issue [#71](https://github.com/breierron/kriyastack/issues/71); Wiki commit
recorded after publication.

## Table of contents

- [How to apply these principles](#how-to-apply-these-principles)
- Principle pages
  - [Clean Code](Engineering-Principles-Clean-Code)
  - [Best Practices in GCP Engineering](Engineering-Principles-GCP-Engineering)
  - [Agentic Engineering Stacks](Engineering-Principles-Agentic-Engineering-Stacks)
  - [GitHub and Copilot as the Software-Creation Platform](Engineering-Principles-GitHub-Copilot-Platform)
  - [Agent Knowledge Architecture](Engineering-Principles-Agent-Knowledge-Architecture)
  - [Evaluating Agent and Workflow Quality](Engineering-Principles-Agent-Workflow-Quality)
  - [Cost-Aware Agentic Workflows](Engineering-Principles-Cost-Aware-Agentic-Workflows)
  - [Architecture Documents to Issues and Pull Requests](Engineering-Principles-Architecture-to-Issues-PRs)
  - [Agent Feedback Loops and Kanban Flow](Engineering-Principles-Agent-Feedback-Loops-Kanban-Flow)
- [Potential Futue Agent Additions](Potential-Futue-Agent-Additions)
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

### [Clean Code](Engineering-Principles-Clean-Code)

Guidance for understandable, cohesive, testable, and appropriately simple
JavaScript and Node code.

### [Best Practices in GCP Engineering](Engineering-Principles-GCP-Engineering)

Guidance for authentication, IAM, Cloud Storage, reliability, observability,
cost, and operational decisions when Kriya Stack uses Google Cloud.

### [GitHub and Copilot as the Software-Creation Platform](Engineering-Principles-GitHub-Copilot-Platform)

The platform and authority model for using GitHub and Copilot to create
software.

### [Agent Knowledge Architecture](Engineering-Principles-Agent-Knowledge-Architecture)

How agents use, distinguish, maintain, and cite project knowledge.

### [Evaluating Agent and Workflow Quality](Engineering-Principles-Agent-Workflow-Quality)

How to evaluate complete agent-assisted workflows instead of judging plausible
output alone.

### [Cost-Aware Agentic Workflows](Engineering-Principles-Cost-Aware-Agentic-Workflows)

How to control computational, financial, latency, and human-review costs.

### [Architecture Documents to Issues and Pull Requests](Engineering-Principles-Architecture-to-Issues-PRs)

How architectural reasoning becomes bounded, approved, traceable delivery.

### [Agent Feedback Loops and Kanban Flow](Engineering-Principles-Agent-Feedback-Loops-Kanban-Flow)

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
