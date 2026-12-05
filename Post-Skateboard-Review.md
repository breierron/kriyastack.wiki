# Post-Skateboard Review

## Purpose

Capture ideas, risks, questions, and potential architectural directions to evaluate after the current KriyaStack skateboard iteration roadmap is complete.

These are not approved architectural decisions or implementation commitments. They are inputs for a future review.

The goal is to finish the current skateboard, learn from the implementation and agent workflow, and then make architectural decisions based on what actually emerged rather than prematurely designing the final system.

## Review Trigger

Begin this review when the current skateboard iteration roadmap is complete and the skateboard milestone has been declared finished.

Before beginning major new feature or infrastructure work, perform a deliberate review of both:

1. The KriyaStack application architecture.
2. The engineering agency being used to build it.

---

## Application Architecture

Questions to evaluate:

- What domain model emerged from the skateboard implementation?
- Are planned and completed activities properly separated?
- Which responsibilities accumulated in app.js?
- What belongs to UI behavior versus domain behavior?
- What should be separated before introducing a backend?
- What persistence boundaries have emerged?
- Where should future external integrations such as Strava enter the system?
- What is the smallest useful next architectural step?
- How should KriyaStack evolve toward cloud technology?
- Which architectural decisions should deliberately remain deferred?
- Are we solving observed architectural problems or anticipated ones?

The goal should not be to design the final KriyaStack architecture.

The goal should be to identify the smallest architectural evolution justified by what we learned from the skateboard.

---

## Engineering Agency

### Current Roles

**Ron**
- Product direction
- Engineering leadership
- Final approval
- Decides which recommendations become actual work

**Sutra**
- Workflow coordination
- Issues, priorities, handoffs, and delivery flow

**Dharma**
- Architecture and design review
- Domain boundaries
- Separation of responsibilities at the system level
- Identification of unnecessary architectural complexity

**Karma**
- Implementation
- Bounded code changes
- Testing required by the work
- Responding to review findings
- Reporting only checks actually performed

### Roles to Consider

- QA / Quality Engineering Agent
- Independent Principal / Steward reviewer
- Temporary specialist agents
- Reusable skills and tools

### Questions

- Should Dharma remain primarily focused on system architecture?
- Who should evaluate clean code and implementation-level separation of responsibilities?
- Which clean-code expectations belong in shared engineering standards rather than an agent?
- Who should evaluate test quality, regression risk, and coverage gaps?
- What should the QA role own?
- Which responsibilities belong to agents versus shared repository instructions?
- Which responsibilities belong to deterministic automation or CI?
- How do we prevent agents from duplicating one another's work?
- How do we preserve Ron as the final decision maker?

---

## Independent Review Role

Consider creating a Principal, Steward, or similar independent reviewer.

This role should periodically step outside the normal delivery workflow and ask:

- Are we still solving the right problem?
- Is the architecture responding to real evidence?
- Have we introduced unnecessary complexity?
- Are old assumptions still valid?
- Is the backlog reinforcing decisions that should be reconsidered?
- Is the agent organization effective?
- Are agents optimizing the workflow instead of the product?
- What should we stop doing?
- What important question is the current agency not asking?

This role should not become another everyday implementation gate.

It should be used at meaningful milestones where fresh, independent review is valuable.

---

## QA / Quality Engineering

Consider introducing a dedicated QA or Quality Engineering role.

The goal should not simply be maximizing coverage percentages.

The QA role should care about:

- Acceptance criteria
- Observable behavior
- Regression risk
- Edge cases
- Failure scenarios
- Test quality
- Appropriate test levels
- Reproducibility
- Meaningful coverage gaps

Key question:

> What could fail, how would we know, and what evidence demonstrates that the requirement works?

Coverage should be treated as evidence, not the goal itself.

---

## Credit and Cost Efficiency

Cost is an architectural constraint for both KriyaStack and its engineering agency.

### Guiding Principle

> Spend AI credits on judgment, not plumbing.

Evaluate where AI reasoning provides meaningful value and where deterministic tools can accomplish the same work more cheaply and reliably.

### Questions

- Which tasks genuinely require model reasoning?
- Which repetitive operations should become skills, scripts, tools, or automation?
- How much repository context are agents repeatedly rereading?
- Can issues and PRs provide smaller, bounded context?
- Where are agents performing duplicate reviews?
- Can cheaper models handle simpler roles?
- When are more capable models actually justified?
- Which checks should be handled by CI rather than an agent?
- Can information gathering be separated from reasoning so expensive model context remains small?

### Candidate Mechanical Operations

Explore moving repetitive operations out of expensive agent reasoning where practical:

- Read an issue
- Create or update an issue
- Retrieve PR metadata
- Retrieve PR diffs
- Post PR review comments
- Respond to review comments
- Create and switch branches
- Commit changes
- Push branches
- Link issues and PRs
- Run tests
- Collect test results
- Check repository status
- Gather workflow status

The agency should distinguish between:

**Reasoning work**
- Architecture
- Design decisions
- Risk assessment
- Code review judgment
- Product and domain evaluation

and:

**Mechanical work**
- Repository operations
- Information retrieval
- Status gathering
- Test execution
- Workflow bookkeeping

---

## Reusable Agent System

The current agents are being developed within KriyaStack, but some responsibilities may eventually become reusable across projects.

Questions:

- What parts of Karma, Dharma, and Sutra are generic?
- What parts are specific to KriyaStack?
- Should reusable agents eventually live outside the KriyaStack repository?
- How should shared agents be versioned and distributed?
- What should remain in KriyaStack-specific repository instructions?
- Should reusable behavior be represented as agents, skills, tools, or templates?
- How should project-specific context be layered on top of reusable roles?

Possible future separation:

- Reusable agent definitions
- KriyaStack-specific instructions
- Shared skills and mechanical tooling
- Project-specific architecture documentation
- Deterministic CI checks

Do not extract the current agents prematurely.

First learn which behaviors remain useful across iterations and, eventually, across projects.

---

## Shared Engineering Standards

Evaluate whether project-wide standards should be separated from individual agent definitions.

Possible standards include:

- Preserve clear separation of responsibilities.
- Keep business behavior separate from presentation concerns where practical.
- Prefer small, cohesive units.
- Avoid speculative abstractions.
- Avoid unrelated refactoring inside feature work.
- Add tests proportionate to behavior and regression risk.
- Report only checks actually performed.
- Never claim tests passed unless they were actually executed.
- Preserve the distinction between planned and completed activities.

Agents should share these expectations rather than independently carrying slightly different versions of the same engineering philosophy.

---

## Proposed Review Sequence

When the skateboard roadmap is complete:

1. Review the completed skateboard application.
2. Review open issues and recently merged PRs.
3. Identify observed architectural friction.
4. Identify the domain model that actually emerged.
5. Review the current agent organization.
6. Evaluate the proposed QA role.
7. Evaluate the independent Principal / Steward role.
8. Analyze credit usage and repeated mechanical work.
9. Identify operations that should become skills, tools, scripts, or CI.
10. Separate reusable agent behavior from KriyaStack-specific behavior.
11. Recommend the smallest justified next architecture.
12. Convert approved recommendations into ordered GitHub issues.
13. Keep KriyaStack functional during every migration step.

---

## Decisions Not Yet Made

The following are intentionally undecided:

- Backend technology
- Cloud architecture
- Storage technology
- Service boundaries
- Agent repository structure
- Agent distribution and versioning
- QA agent responsibilities
- Principal / Steward agent definition
- Coverage expectations
- CI implementation
- Skills and tooling architecture
- How reusable agents will be shared across projects

These decisions should be made using evidence gathered from the completed skateboard and engineering workflow.

---

## Desired Outcome

The next version of KriyaStack should be:

- More expandable
- More maintainable
- More testable
- Ready to evolve toward cloud infrastructure
- Built by an increasingly reusable engineering agency
- Deliberately inexpensive to operate
- Simple enough to continue learning from

The goal is not maximum sophistication.

The goal is a system and an engineering organization that can grow deliberately without discarding what has already been learned.
