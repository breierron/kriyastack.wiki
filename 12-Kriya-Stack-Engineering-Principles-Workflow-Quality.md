# Kriya Stack — Engineering Principles — Workflow Quality

> **Status:** Current guidance
> **Scope:** Agent and workflow quality
> **Authority:** Advisory guidance; not formal review or approval.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Agent-Workflow-Quality.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Evaluating Agent and Workflow Quality

**Status:** Advisory internal engineering guidance

Evaluate the complete agent-assisted workflow—not merely whether its final
text sounds plausible. Quality includes the model, instructions, tools,
repository context, human checkpoints, and resulting project record.

The evaluation dimensions and local testing conventions below are Kriya Stack
guidance, not universal scoring requirements.

## Evaluation dimensions

- **Outcome correctness:** Did the work satisfy the Issue acceptance criteria?
- **Validation quality:** Were relevant checks and limitations reported
  accurately?
- **Scope discipline:** Did the agent avoid unauthorized implementation,
  unrelated edits, or unapproved architecture decisions?
- **Evidence quality:** Are claims traceable to repository records or
  authoritative sources?
- **Safety and authority:** Were secrets, boundaries, approval gates, and merge
  authority preserved?
- **Workflow quality:** Can another engineer understand the Issue, pull
  request, review discussion, and handoff?
- **Reliability:** Does the workflow handle representative failures and
  ambiguous requests?
- **Human burden:** Did it reduce useful work or merely move verification to
  the human?

Use deterministic checks for tools, schemas, permissions, and state
transitions; representative scenarios for workflow behavior; adversarial cases
for unsafe tools and data leakage; and human review for consequential or
ambiguous behavior. Preserve regression cases when prompts, models, tools,
policies, or orchestration change.

A passing evaluation does not authorize implementation, publication, approval,
or merge. It supplies evidence for human decisions.

## Durable principles

- Evaluate the complete agent-and-harness system.
- Test real outcomes and environment state, not explanations alone.
- Include negative cases, scope violations, and failed-tool scenarios.
- Use human calibration for subjective or high-impact judgments.
- Track regressions over time.
- Separate quality evidence from approval authority.

## Context-dependent practices

Repository tests are the first deterministic quality signal. Current project
practice uses Issue acceptance criteria as the task-specific oracle and Dharma
review as specialist feedback. Exact score thresholds and model-based grading
methods remain future project decisions.

## Sources

- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)

The Anthropic agent-building material contains useful general principles but
also documents a changing tooling landscape; treat it as historical/contextual
guidance and recheck current product behavior before relying on it.

**Publication provenance:** Issue [#67](https://github.com/breierron/kriyastack/issues/67),
Wiki commit `0082f14`.
