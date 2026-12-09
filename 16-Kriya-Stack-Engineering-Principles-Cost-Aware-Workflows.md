# Kriya Stack — Engineering Principles — Cost-Aware Workflows

> **Status:** Current guidance
> **Scope:** Cost-aware agentic workflows
> **Authority:** Does not approve spending or introduce services.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Cost-Aware-Agentic-Workflows.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing cost principles are canonical in the repository’s [Cost-Aware Workflows](https://github.com/breierron/kriyastack/blob/main/docs/process/cost-aware-workflows.md) document on `main`. This Wiki page remains the human-facing explanation and preserves time-sensitive pricing uncertainty and non-authorization boundaries.
>
> **Ownership:** Owner: Vidya. Reviewers: Sutra / Dharma / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); it does not select models, authorize spending, or bypass approval.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, and non-authorization boundary. Pricing and quota details remain time-sensitive and operational choices remain out of scope.

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Cost-Aware Agentic Workflows

**Status:** Advisory internal engineering guidance

Cost awareness is part of workflow design, not an after-the-fact billing
exercise. Before invoking an agent, define the smallest useful question or
change, expected evidence, and stopping condition.

The recommendations below are Kriya Stack local guidance. Product pricing,
allowances, credits, multipliers, and budget behavior are time-sensitive.

## Practical guidance

- Keep Issues and context focused.
- Search the repository before broad external research.
- Use small, composable tasks.
- Prefer deterministic tools and tests where they are sufficient.
- Use lower-cost capability for routine work when quality is adequate.
- Escalate to stronger models or deeper workflows only when difficulty or risk
  warrants it.
- Set explicit iteration, time, and tool-call limits.
- Require human checkpoints before consequential actions.

Measure more than monetary cost: latency, premium requests, tool usage,
retries, review effort, and rework. A cheaper workflow that creates unsafe or
low-quality output is not cost-effective.

Budgets and limits should fail safely by stopping or requesting human
direction, never by silently broadening scope. Cost controls must not bypass
approval, security review, validation, or merge authority.

## Durable principles

- Optimize total value, not model price alone.
- Bound work before execution.
- Escalate capability only when justified.
- Measure retries, rework, latency, and human effort.
- Set stopping conditions and safe failure behavior.
- Never trade required approval or validation for lower cost.

## Context-dependent practices

Copilot allowances, model multipliers, budgets, quotas, and billing categories
vary by plan and date. Exact model-routing policies and budgets should remain
configuration choices rather than durable architecture principles.

## Sources

- [GitHub Copilot billing and usage](https://docs.github.com/en/copilot/concepts/billing-and-usage)
- [Models and pricing for GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

Pricing, quotas, multipliers, and included usage must be rechecked before
operational decisions.

**Publication provenance:** Issue [#67](https://github.com/breierron/kriyastack/issues/67),
Wiki commit `0082f14`.

The Anthropic agent-building material contains useful general principles but
also documents a changing tooling landscape; treat it as historical/contextual
guidance and recheck current product behavior before relying on it.
