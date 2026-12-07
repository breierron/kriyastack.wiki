# Engineering Principles

Engineering Principles describe how Kriya Stack makes technical tradeoffs while
remaining understandable, useful, secure, and proportionate to its current
needs.

These pages are advisory internal development guidance. They do not replace
Issue approval, role-specific agent guidance, or Ron's product, architecture,
and merge authority.

## Table of contents

- [How to apply these principles](#how-to-apply-these-principles)
- Principle pages
  - [Clean Code](Engineering-Principles-Clean-Code)
  - [Best Practices in GCP Engineering](Engineering-Principles-GCP-Engineering)
  - [Agentic Engineering Stacks](Engineering-Principles-Agentic-Engineering-Stacks)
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
