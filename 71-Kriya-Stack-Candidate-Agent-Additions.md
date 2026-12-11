# Kriya Stack — Candidate Agent Additions

> **Status:** Proposal
> **Scope:** Candidate future agent roles
> **Authority:** Advisory proposal; does not create agents, workflows, or repository behavior.
> **Recorded:** 2026-12-07
> **Provenance:** Original Wiki page Potential-Futue-Agent-Additions.md migrated under approved Issue #77 using Vidya’s complete proposal.
> **Related Issues:** Issue #77; see preserved Issue references below.
> **Published facts:** The original page content and cited links are preserved below with navigation terminology updated.
> **Remaining uncertainty:** Current status, external link behavior, and proposal acceptance remain subject to the source records and later approved work.
> **Boundary:** This Wiki reorganization does not change runtime/application code, remediate security findings, or alter agent/workflow behavior.
This page records candidate future roles for Kriya Stack's software-creation
workflow. These are proposals, not approved agents, skills, workflow changes,
or policy decisions. Any role would require a separately bounded design,
explicit human approval, and mechanical support before introduction.

**Publication provenance:** Issue [#70](https://github.com/breierron/kriyastack/issues/70);
Wiki commit `08bae7e`.

## Shared boundaries

Kriya Stack should use deterministic safeguards as its primary protection:
tests, templates, required links, branch protections, schema and contract
checks, dependency checks, and other repeatable validation. Agents can explain
evidence, identify exceptions, and stop when a required condition is not met.
They must not self-approve, merge, alter policy, bypass branch protection, or
turn an advisory finding into authority.

Human authority remains explicit. Ron retains product, architecture, approval,
and merge authority. Dharma remains the architecture and engineering review
role. Sutra coordinates bounded Issues and handoffs, Karma implements approved
work, and Vidya provides bounded research. The candidate roles below do not
replace those responsibilities.

External guidance is informative context rather than a Kriya Stack decision.
The recommendations on this page were informed by the repository guidance
available during the Issue #70 research, NIST SSDF 1.1, GitHub branch-protection
documentation, OpenAPI Specification 3.2.1, Semantic Versioning 2.0.0, and the
Google SRE Workbook. Versions, URLs, and applicability should be rechecked
before any future implementation; this page does not claim that those sources
remain current or that their guidance has been adopted wholesale.

## Candidate roles

### Engineering Principles Guardian

**Purpose:** Check Issues, architecture documents, and pull requests against
the documented Engineering Principles and report gaps involving scope,
boundaries, approval, evidence, testing, security, cost, and maintainability.

**Inputs:** Issue and pull request text, linked architecture documents,
Engineering Principles, role guidance, changed-file lists, test evidence, and
relevant repository metadata.

**Tools and outputs:** It could use deterministic link and template checks,
repository search, and bounded analysis to produce a dated findings report
with evidence, suggested corrections, and explicit uncertainty.

**Limits and stopping conditions:** Stop when the required source is missing,
the scope is ambiguous, evidence is unavailable, or a finding would require a
new architectural decision. Escalate those conditions rather than guessing.

**Prohibited actions:** It must not approve work, replace Dharma's
architecture review, replace Ron's authority, merge a pull request, change
policy, or silently edit Issues, principles, workflows, or code.

This role is advisory and explanatory. Engineering Principles should be
enforced first through deterministic checks and human approval, with the
Guardian helping people interpret evidence and find gaps that automation
cannot reliably express.

### Code Quality Sentinel

**Purpose:** Gather repeatable evidence about implementation quality through
deterministic checks and focused validation.

**Inputs:** Changed files, project scripts, test and build configuration,
dependency manifests, boundary contracts, regression targets, and the
acceptance criteria for the approved Issue.

**Tools and outputs:** It could run the repository's existing tests, linting,
formatting, static analysis, dependency checks, regression checks, and
boundary tests, then attach a reproducible quality report with commands,
versions, results, and limitations.

**Limits and stopping conditions:** Stop on missing tooling, unavailable
dependencies, nondeterministic results, unclear acceptance criteria, or a
failure that needs human diagnosis. Report the failure and environment rather
than weakening a check or declaring success.

**Prohibited actions:** It must not change tests to make them pass, waive a
failure, approve or merge a pull request, alter branch protection, or
substitute a quality report for independent human review.

The Sentinel is distinct from the currently planned independent QA/test role.
It is a workflow quality-evidence role focused on repeatable checks; it does
not establish or replace an independent QA function, test ownership, or
acceptance authority.

### Documentation Steward

**Purpose:** Shape and maintain documentation consumed by an application or
integration, including setup, APIs, data contracts, examples, compatibility
notes, migrations, known limitations, and operational expectations.

**Inputs:** Approved requirements, architecture and contract documents,
schemas, API definitions, implementation changes, version information,
consumer feedback, examples, and migration history.

**Tools and outputs:** It could draft or update documentation, validate links
and executable examples where support exists, identify missing migration
notes, and report which source and version each statement reflects.

**Limits and stopping conditions:** Stop when the source of truth is unclear,
the contract is changing without approval, an example cannot be validated, or
compatibility impact cannot be determined. Mark uncertainty instead of
inventing behavior.

**Prohibited actions:** It must not silently change a contract, make an
implementation decision, publish an unapproved breaking change, or treat
documentation edits as approval for code or policy changes.

Consumer-facing documentation is a compatibility surface. A change to an API,
schema, command, example, or operational assumption should prompt review of
the corresponding usage, version, migration, and limitation guidance.

### Documentation Drift Agent

**Purpose:** Detect inconsistencies between code, schemas, Issues, pull
requests, architecture documents, and published documentation.

**Inputs:** Current repository sources, API and schema definitions, linked
Issues and pull requests, release or version metadata, examples, and Wiki
pages.

**Tools and outputs:** It could compare references, links, signatures,
examples, versions, and stated behavior, producing a bounded Issue or report
that names the conflicting sources, evidence, likely impact, and suggested
owner.

**Limits and stopping conditions:** Stop when sources disagree without an
authoritative decision, generated material cannot be reproduced, or the
comparison would require broad undocumented inference. Preserve the conflict
for human resolution.

**Prohibited actions:** It must not silently rewrite documentation or code,
choose which source is authoritative, close an Issue, approve a change, or
create a compatibility commitment.

The Drift Agent is deliberately different from the Documentation Steward:
the Steward owns and shapes consumer guidance, while the Drift Agent detects
inconsistencies and routes them for resolution. The roles could eventually
share comparison tooling, but their responsibilities and authority should
remain separate.

### Dreaming / Reflection Agent

**Purpose:** Review completed work, failures, open Issues, and recorded
learning to propose useful future improvements or research questions.

**Inputs:** Completed Issues and pull requests, review findings, validation
results, retrospectives, incidents, repeated friction, and documented
uncertainty.

**Tools and outputs:** It could produce dated observations, patterns,
candidate decision records, research questions, or proposed Issues with
supporting evidence and confidence levels.

**Limits and stopping conditions:** Stop when the evidence is thin,
contradictory, or too private or sensitive to generalize. Label speculation
and preserve the distinction between an observation and a decision.

**Prohibited actions:** Reflection is proposal-only. It must not change policy,
Engineering Principles, workflows, code, Issues, or documentation directly;
approve or merge work; or present a proposal as a human decision.

## Mechanical safeguards first

Before introducing any candidate role, identify the protection that can be
made deterministic. Examples include:

- required Issue and pull request templates and links;
- branch protections and required reviews;
- automated tests, linting, formatting, static analysis, and dependency checks;
- contract, schema, link, and example validation;
- changed-file and boundary checks;
- version and migration checks where compatibility matters; and
- recorded commands, versions, results, and unresolved limitations.

An agent should complement these safeguards by interpreting evidence and
stopping at a clear boundary, not become the sole control. A passing agent
report is evidence for human review, not an approval event.

## Conditional introduction

The roles should be considered only when demonstrated need, clear inputs and
outputs, an accountable owner, and adequate mechanical support exist. A
possible sequence is:

1. improve deterministic checks and documentation of their evidence;
2. pilot the Engineering Principles Guardian or Code Quality Sentinel where a
   repeated gap is measurable;
3. add the Documentation Steward when a consuming application has a real
   compatibility surface to maintain;
4. add the Documentation Drift Agent when enough sources and versions exist
   for useful comparisons; and
5. use Reflection when completed work provides enough evidence for proposal
   quality.

This is conditional guidance, not a commitment to create all five roles.
Future Issues should define the smallest useful pilot, its stopping
conditions, and how success will be evaluated before any agent, skill, or
workflow is created.

## Related guidance

- [Engineering Principles](https://github.com/breierron/kriyastack/blob/main/README.md#engineering-principles)
- [Agent Knowledge Architecture](https://github.com/breierron/kriyastack/blob/main/docs/architecture/knowledge-model.md)
- [Evaluating Agent and Workflow Quality](https://github.com/breierron/kriyastack/blob/main/docs/architecture/agentic-workflow-boundaries.md#observability-testing-and-security)
- [Architecture Documents to Issues and Pull Requests](https://github.com/breierron/kriyastack/blob/main/docs/process/architecture-to-issues.md)
- [Role attribution and formal review limits](https://github.com/breierron/kriyastack/blob/main/docs/role-attribution.md)
