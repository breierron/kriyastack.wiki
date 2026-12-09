# Kriya Stack — Engineering Principles — Agentic Engineering Stacks

> **Status:** Current guidance
> **Scope:** Agentic engineering stack principles
> **Authority:** Guidance is bounded by repository decisions and approved work.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Engineering-Principles-Agentic-Engineering-Stacks.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.

![KARMA कर्म — Karma, lemma karman. Dictionary gloss: action, work, deed, function, duty, practice. A light Wiki and document header using the Karma role icon; project metaphor: ascending steps for approved implementation.](https://raw.githubusercontent.com/breierron/kriyastack/main/assets/headers/karma-wiki-light.svg)
**Karma** — implementation update.

> **Repository authority:** The current agent-facing principles are canonical in the repository’s [Agentic Workflow Boundaries](https://github.com/breierron/kriyastack/blob/main/docs/architecture/agentic-workflow-boundaries.md) on `main`. This Wiki page remains the human-facing explanation and preserves historical provenance, uncertainty, and non-authorization boundaries.
>
> **Ownership:** Owner: Vidya. Reviewers: Dharma / Ron. Review when related guidance changes. Added by Karma under [Issue #111](https://github.com/breierron/kriyastack/issues/111); this link does not create agents, automation, or approval.
>
> **Revision record (2026-12-09):** Authored by authenticated account `@breierron` in the Karma role. Editorial/advisory revision adds the repository authority link and ownership context while retaining the prior guidance, status, provenance, uncertainty, and non-authorization boundary. The repository document is the current agent-facing source; this Wiki page remains explanatory.

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="48" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Agentic Engineering Stacks

**Status:** Advisory internal engineering guidance

Build the smallest, most understandable system that reliably solves the task.
Use ordinary code or a predefined workflow when it is predictable enough.
Introduce agent autonomy only when dynamic reasoning or tool selection provides
a demonstrated benefit that justifies additional cost, latency, complexity, and
risk.

## Roles and authority

Every agent should have a bounded purpose, inputs, tools, data access, outputs,
limits, prohibited actions, stopping conditions, and escalation path.

Coordination, implementation, review, and approval should remain separate
concerns. Delegation, assignment, passing tests, or another agent's review is
not approval. For Kriya Stack, Sutra coordinates, Dharma reviews, Karma
implements approved work, Vidya researches, and Ron retains final product,
architecture, publication, approval, and merge authority.

## Workflow design

Prefer deterministic workflows for predictable tasks. Add routing, parallelism,
review loops, or multi-agent delegation only when the benefit is measurable.
Keep handoffs bounded with a clear task, constraints, expected artifact,
acceptance criteria, and escalation path.

Every autonomous loop needs a maximum duration, iteration or tool-call budget,
cancellation path, and defined failure behavior.

## Human oversight

Require explicit human approval before actions that are irreversible,
externally visible, privileged, financially consequential, privacy-sensitive,
security-sensitive, or materially change product or architecture scope.

Agents must not approve their own work or convert a proposal into an approved
decision. When scope, constraints, or acceptance criteria materially change,
obtain approval again.

## Observability

Make runs reconstructable without relying on hidden model reasoning. Record
appropriate run, agent, model, configuration, tool-call, handoff, error,
latency, usage, cost, outcome, and human-intervention information. Minimize or
redact sensitive content and apply access controls and retention limits.

## Testing and evaluation

Evaluate the complete trajectory where relevant, not just the final answer.
Use:

1. deterministic tests for tools, schemas, permissions, and state transitions;
2. representative scenario tests;
3. adversarial tests for prompt injection, unsafe tools, privilege abuse, data
   leakage, poisoned memory, and malformed tool results;
4. human review for consequential or ambiguous behavior; and
5. production monitoring and sampled evaluation for drift.

Track task success, authorization compliance, factuality, robustness, latency,
and cost. Preserve regression cases when prompts, models, tools, policies, or
orchestration change.

## Security

Treat model output, retrieved content, memory, tool results, and messages from
other agents as untrusted. Enforce least privilege outside the model with
identity-bound credentials, scoped permissions, allowlisted tools, validated
arguments, timeouts, rate limits, and independent policy checks.

Never expose credentials or unnecessary sensitive data in prompts, repositories,
browser storage, logs, memory, or fixtures. Plan for containment, revocation,
rollback, and incident response.

## Cost and operational limits

Set budgets for model calls, tokens, tool calls, runtime, concurrency, and
external services. Measure actual usage per workflow and agent. Stop safely or
escalate when a budget is exceeded.

## Decision record

Before adopting an agentic pattern, document why a simpler approach is
insufficient, the authorized roles and tools, human checkpoints, safety and
privacy assumptions, evaluation criteria, observability, cost limits, rollback,
escalation, and ownership.

Revisit the decision when the model, tools, data, autonomy, or impact changes.

## Sources

- [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- [Google Cloud agent evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation)
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai)

These sources support the broad principles. Exact thresholds, retention
periods, budgets, and evaluation pass rates remain Kriya Stack decisions.
