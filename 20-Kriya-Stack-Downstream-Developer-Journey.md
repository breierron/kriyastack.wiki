[Agent: Vidya]

<img src="https://raw.githubusercontent.com/breierron/kriyastack/main/assets/avatars/vidya.png" width="96" alt="Vidya: a teal magnifying glass and evidence diamonds above an open book."> **Vidya**

# Discovery Record: Downstream Developer Journey and Operating Modes

**Date:** 2026-12-08  
**Issue:** [#102 — Document downstream developer use cases and operating modes](https://github.com/breierron/kriyastack/issues/102)  
**Status:** Draft, advisory, exploratory, non-normative  
**Scenario:** Hypothetical Hello World GUI/web service; not this repository’s application

## Provenance

**Role:** Vidya — bounded technical research and discovery draft  
**Authenticated account:** Human review and publication remain with the authenticated GitHub account  
**Contribution:** Consolidated Issue #102, repository guidance, and the agreed discussion findings into one discovery record.  
**Public rationale:** Make Kriya Stack’s downstream value understandable from initial intent through design, implementation, testing, and maintenance without creating new runtime, plugin, or agent commitments.  
**Sources:** Issue #102; Issues #56, #81, and #82; `README.md`; `docs/role-attribution.md`; `docs/issue-94-authorship-standard.md`.  
**Authority:** This document is advisory only. It does not authorize implementation, repository edits, Wiki publication, contract changes, technology selection, credentials, deployment, or agent creation.

---

## 1. Purpose and scope

Kriya Stack helps a downstream developer turn an initial idea into:

1. a bounded problem and set of goals;
2. a sound technical design;
3. workable, approved implementation increments;
4. test and review evidence;
5. a maintained roadmap and understandable project history.

The downstream developer in this record is **Ron**, initially acting as the primary developer and final decision-maker.
The Stack is not only a design advisor. Its plugin is intended to provide an engineering team of coordinated roles and skills that can research, design, plan, implement, test, maintain, and improve software under the approved scope. The team prepares work and evidence, but Ron remains the human product, architecture, approval, and merge authority.

The example is intentionally small:

- a GUI calls a web service;
- the service returns plain-text `Hello World`;
- the GUI displays the response;
- if the service fails, the GUI displays a warning.

The example illustrates workflow only. It does not authorize changing this repository into a Hello World application.

---

## 2. Primary operating modes

Plain-English labels are primary:

| Mode | Purpose | Typical output |
|---|---|---|
| **Design and Setup** | Establish context, clarify intent, define boundaries, research alternatives, and prepare a design or POC. | Design package, decisions, roadmap, bounded Issue |
| **Build and Implement** | Deliver approved increments connected to the design, tests, documentation, and acceptance criteria. | Focused implementation PR and validation evidence |
| **Maintain and Improve** | Diagnose and safely address bugs, refactors, upgrades, deprecation, replacement, security concerns, and improvements. | Maintenance Issue/PR, updated tests, roadmap reassessment |

Provisional Sanskrit alternatives may be recorded for evaluation:

- Design and Setup — **Sankalpa**
- Build and Implement — **Srishti**
- Maintain and Improve — **Palana**

These alternatives are not final terminology. They must not replace the plain-English labels without later human direction. There is no separate “Destroyer” mode; replacement and deprecation belong to **Maintain and Improve**.

Modes are workflow descriptions, not permanent agents, authority levels, or automatic system states.

---

## 3. End-to-end journey map

| Stage | Developer intent and context | Mode and inputs | Expected output | Kriya Stack contribution | Application-owned work | Human decision / stopping condition | Evidence |
|---|---|---|---|---|---|---|---|
| 1. Start project | Ron wants to create a small application and understand the repository boundary. | Design and Setup; repository context, initial intent, local constraints. | Project context and bounded problem statement. | Helps separate reusable Kriya guidance from application behavior and records the initial boundary. | Establish application repository, README, local instructions, and domain scope. | Ron decides whether the problem is worth pursuing and whether the boundary is accurate. Stop if intent or ownership is unclear. | README/context record, initial Issue, explicit unknowns. |
| 2. Design application | Ron needs a GUI/service design with success and failure behavior. | Design and Setup; goals, journeys, constraints, research, proposed architecture. | Complete design package and roadmap. | Coordinates discussion, specialist research, tradeoff disclosure, and architecture presentation. | Define GUI/service modules, endpoint behavior, data/interfaces, tests, security, and operational assumptions. | Design readiness requires the package, agent research/discussion, Sutra’s Architectural Review Board-style presentation, and Ron’s agreement. Stop if material disagreement or an unacceptable design remains. | Design record, research notes, review presentation, decisions, open questions. |
| 3. Prepare increment | Ron wants a small first implementation rather than a large build. | Design and Setup → Build and Implement; approved design, roadmap item, exact scope. | Approved implementation handoff. | Carries forward goal, module boundary, contract, acceptance criteria, failure cases, documentation, and review expectations. | Create or refine the bounded Issue and task plan. | Ron approves each roadmap increment before implementation. Stop if approval is absent or scope changes materially. | Same-Issue approval, linked Issue, acceptance criteria, handoff. |
| 4. Build service | Ron wants the smallest working behavior first. | Build and Implement; service increment. | Separate service module with a plain-text `Hello World` endpoint and tests. | Keeps implementation connected to approved scope and evidence. | Implement endpoint and mocked exception-path tests. | Ron reviews the resulting PR and tests before merge. Stop if acceptance criteria fail, software is broken/unsafe, or approved design is contradicted. | PR, automated test results, review comments, endpoint evidence. |
| 5. Build GUI | Ron wants the response displayed and failures explained. | Build and Implement; GUI increment. | GUI module calling the service, displaying `Hello World`, and showing a warning on failure. | Maintains the interface contract and traces success/failure behavior. | Implement GUI behavior and tests; provide screenshots when useful. | Ron reviews and merges the PR; GUI evidence may include screenshots. | PR, tests, screenshots, manual test result. |
| 6. Confirm and maintain | A suspected failure, discovery, requirement, or improvement appears. | Maintain and Improve; observed behavior and evidence. | Confirmed bug, maintenance task, or roadmap entry. | Helps classify the issue, preserve evidence, and reassess the roadmap. | Reproduce, isolate GUI/service ownership, fix, refactor, upgrade, or plan replacement. | QA discusses suspected bugs with Ron before opening tickets. Confirmed bugs enter the roadmap. Sutra first decides whether the current increment can safely finish. | Reproduction evidence, Issue, roadmap update, regression tests. |
| 7. Reassess | New information may affect scope, dependencies, security, or sequence. | Maintain and Improve → Design and Setup or Build and Implement. | Updated roadmap or revised design proposal. | Coordinates a bounded reassessment rather than silently expanding work. | Update application design, dependencies, tests, and documentation as approved. | Ron decides material scope, architecture, security, credential, deployment, and acceptance changes. | Dated decision, revised Issue, approval, updated tests/docs. |

### Provisional blocking rule

Pause the current increment when:

- its approved acceptance criteria cannot be met;
- the software is broken or unsafe; or
- implementation contradicts the approved design.

Otherwise, record the discovery for roadmap review rather than automatically blocking the increment.

---

## 4. Design-to-build contract

A design is ready for an implementation increment only when the following are available:

- problem statement and goals;
- user journeys;
- architecture and component responsibilities;
- data and interface definitions;
- risks and tradeoffs;
- testing strategy;
- security considerations;
- roadmap;
- open decisions and unresolved questions;
- agent research and discussion;
- Sutra’s Architectural Review Board-style presentation;
- Ron’s agreement to proceed.

Each increment should preserve:

- exact goal and scope;
- GUI/service module boundary;
- interface contract;
- acceptance criteria;
- success and failure cases;
- documentation updates;
- review and merge expectations;
- screenshots when a GUI change makes them useful.

Ron’s approval authorizes the approved increment for implementation; it does not delegate merge authority. Every resulting PR still requires Ron’s review and merge.

---

## 5. Four representative use cases

### UC-1 — Start a new project

**Intent:** Ron wants to begin a downstream application without confusing application concerns with Kriya Stack guidance.

**Mode:** Design and Setup.

**Inputs:**

- initial problem and goals;
- repository and ownership context;
- known constraints;
- desired user journey;
- applicable Kriya guidance.

**Outputs:**

- bounded project description;
- repository/application boundary;
- initial README or context record;
- candidate design questions;
- draft Issue or discovery record.

**Kriya contribution:** Clarifies reusable workflow, roles, approval boundaries, evidence expectations, and handoff shape.

**Application work:** Defines product behavior, runtime, dependencies, persistence, deployment, and application tests.

**Authority:** Ron decides project scope, boundary, architecture direction, and whether discovery should continue.

**POC role:** A POC may be proposed if a design uncertainty cannot be resolved economically on paper. It must have a stated question, time/scope limit, evaluation criteria, and explicit separation from production behavior.

**Stopping conditions:** Stop when ownership, goals, or application boundary remain unclear; otherwise hand off to design.

**Evidence:** Context record, initial acceptance questions, known risks, and a bounded next step.

---

### UC-2 — Build a feature increment

**Intent:** Ron wants to implement the Hello World behavior in small, reviewable increments.

**Mode:** Build and Implement.

**Inputs:**

- approved design package;
- roadmap increment;
- Ron’s same-Issue approval;
- exact interface and acceptance criteria;
- failure cases and test plan.

**Outputs:**

1. Service-first increment:
   - separate GUI and service modules in one repository;
   - plain-text `Hello World` endpoint;
   - mocked service-exception tests.
2. GUI increment:
   - displays returned text;
   - displays a warning when the service fails.

**Kriya contribution:** Coordinates bounded handoff, preserves traceability, and makes review and evidence expectations explicit.

**Application work:** Implements modules, tests, documentation, and GUI behavior.

**Authority:** Ron approves each increment before implementation and reviews/merges each PR.

**POC role:** A POC may validate an uncertain interface or failure behavior but must not silently become production code.

**Stopping conditions:** Pause for missing approval, unmet acceptance criteria, broken/unsafe software, or contradiction of the approved design.

**Evidence:** Linked Issue, PR, automated tests, service result, mocked failure result, GUI result, warning-path result, and optional screenshots.

---

### UC-3 — Run a proof of concept

**Intent:** Ron needs evidence about a design uncertainty before committing to production implementation.

**Mode:** Design and Setup, returning to Build and Implement only after evaluation.

**Inputs:**

- one explicit uncertainty;
- POC question;
- narrow scope and time limit;
- success/failure evaluation criteria;
- approved POC Issue or task.

**Outputs:**

- reproducible experiment or fixture;
- observed results;
- decision to proceed, revise, or abandon;
- recorded limits and follow-up work.

**Kriya contribution:** Helps identify the question, preserve evidence, and prevent experimental code from being mistaken for production architecture.

**Application work:** Builds and evaluates the isolated experiment.

**Authority:** Ron decides whether the evidence is sufficient and whether a production increment should be approved.

**POC separation rules:**

- label the POC clearly;
- isolate it from production behavior;
- do not infer production readiness from a passing experiment alone;
- record what was not tested;
- require a separate approved implementation increment.

**Stopping conditions:** Stop at the stated limit, when the question is answered, or when the POC cannot produce useful evidence.

**Evidence:** POC objective, inputs, outputs, evaluation, limitations, and follow-up decision.

---

### UC-4 — Fix a bug or perform maintenance

**Intent:** A suspected failure or maintenance need must be handled without silently changing scope.

**Mode:** Maintain and Improve.

**Inputs:**

- observed behavior;
- reproduction steps;
- logs, test output, screenshots, or other evidence;
- affected GUI/service boundary;
- current increment and roadmap context.

**Outputs:**

- confirmed or rejected bug classification;
- roadmap entry for confirmed bugs;
- focused fix, refactor, upgrade, deprecation, or replacement plan;
- regression evidence;
- updated documentation where appropriate.

**Kriya contribution:** Helps classify ownership, preserve evidence, assess safety, and coordinate roadmap reassessment.

**Application work:** Reproduces and fixes the issue, updates tests, and changes code or application documentation.

**Authority:** QA brings a suspected bug to Ron for confirmation and discussion before opening a bug ticket. Ron decides material scope and approves implementation. Ron reviews and merges the PR.

**POC role:** A POC may isolate a suspected cause but does not replace confirmation or production validation.

**Stopping conditions:** Pause if the current increment cannot safely finish, acceptance criteria fail, software is broken/unsafe, or the approved design is contradicted. Otherwise record the matter for roadmap review.

**Evidence:** Reproduction, confirmation discussion, Issue, regression test, PR, review, and roadmap update.

---

## 6. Transition and handoff table

| From | To | Trigger | Required handoff information | Authority checkpoint |
|---|---|---|---|---|
| Design and Setup | Build and Implement | Design package is complete and accepted. | Goal, scope, modules, interface, criteria, failure cases, tests, docs, risks. | Ron agrees to begin the increment. |
| Design and Setup | POC | Material uncertainty remains. | Question, limits, evaluation criteria, separation plan. | Ron approves the bounded POC. |
| Build and Implement | Maintain and Improve | Bug, security concern, blocker, or new discovery appears. | Evidence, affected behavior, current scope, safety assessment. | Sutra assesses whether the increment can safely finish; Ron decides material action. |
| Maintain and Improve | Design and Setup | Existing design or roadmap needs reconsideration. | Confirmed finding, alternatives, impact, unresolved decisions. | Ron approves material design or scope change. |
| Maintain and Improve | Build and Implement | A focused maintenance increment is approved. | Fix scope, acceptance criteria, regression tests, review expectations. | Ron approves before implementation. |
| Any mode | Stop or defer | Criteria cannot be met, software is unsafe/broken, or design is contradicted. | Blocking evidence and proposed next decision. | Ron resolves material disagreement or accepts deferral. |

Agents should attempt to resolve disagreements with evidence. Sutra coordinates and discloses objections, alternatives, risks, and unresolved questions. Material unresolved disputes remain human decisions for Ron; a conflict-negotiation role is not created by this record.

---

## 7. Human authority and evidence

| Decision or action | Agent may prepare or advise | Required human authority/evidence |
|---|---|---|
| Problem framing and goals | Draft and refine | Ron accepts scope and intended outcome. |
| Architecture and design | Research, compare, and present | Ron agrees after the design package and Sutra presentation. |
| Roadmap sequencing | Propose and reassess | Ron approves each implementation increment. |
| Code implementation | Implement only approved scope | Same-Issue Ron approval before work; PR evidence afterward. |
| Code merge | No agent merge authority | Ron reviews and merges the PR. |
| Code-repository documentation | Draft changes | Human-reviewed PR; Ron retains approval/merge authority. |
| Wiki changes | Prepare draft | Wiki process and explicit human publication approval; not a code PR by default. |
| Suspected bug | Gather evidence and discuss | QA discusses with Ron before opening a ticket; confirmed bugs enter roadmap. |
| Credentials and secrets | Identify requirements only | Ron authorizes handling and use; no credentials are created or assumed here. |
| Deployment and operational change | Advise and document risks | Ron approves deployment and consequential operational decisions. |
| Security changes | Identify concerns and options | Ron approves scope and implementation; existing findings remain awareness guidance. |
| POC | Define and evaluate a bounded experiment | Ron approves the POC and decides whether evidence supports production work. |
| Role attribution | Apply approved presentation conventions | Authenticated account remains the author; role labels are not accounts or formal reviews. |

---

## 8. Candidate plugin/contract parameter register

This register records only needs demonstrated by the journey. It does not select technology or revise the existing contract.

| Candidate parameter or capability | Classification | Demonstrated need and limit |
|---|---|---|
| Repository/application boundary | **Required** | The downstream developer must distinguish reusable Kriya guidance from application-owned behavior. |
| Local project context and guidance reference | **Required** | Design and Setup needs repository-specific goals, constraints, and operating instructions. |
| Working mode label | **Required** | Handoffs need to identify Design and Setup, Build and Implement, or Maintain and Improve. |
| Design-package reference | **Required** | Implementation must trace to goals, architecture, interfaces, risks, testing, security, roadmap, and open decisions. |
| Increment scope and acceptance criteria | **Required** | Ron approval and implementation evidence must refer to an exact bounded increment. |
| GUI/service boundary and interface contract | **Required for this example** | The Hello World journey explicitly depends on separate modules and a service response/failure contract. |
| Success and failure cases | **Required** | The endpoint response and GUI warning path must both be testable. |
| Approval evidence reference | **Required** | The workflow requires Ron’s approval on the same relevant Issue before implementation. |
| Review/merge evidence reference | **Required** | Each PR requires Ron’s review and merge. |
| Test and validation evidence | **Required** | Automated tests, mocked failures, manual results, and optional GUI screenshots support review. |
| POC marker, question, limits, and result | **Optional** | Needed only when a POC is used; POCs must remain separate from production behavior. |
| Roadmap and reassessment reason | **Required for lifecycle handoff** | Confirmed bugs and material discoveries must be recorded and can trigger roadmap review. |
| Security/credential/deployment impact | **Optional, conditionally required** | Required when the increment touches those concerns; not a universal Hello World runtime parameter. |
| Automatic monitoring or agent invocation | **Rejected** | The journey does not demonstrate a need for live monitoring or automatic triggers. |
| Automatic approval or merge | **Rejected** | This contradicts Ron’s authority and the same-Issue approval gate. |
| Package manager, runtime service, or generated SDK | **Deferred** | Not required by this discovery; #56 keeps the contract repository-discovered and minimal. |
| New permanent agents or authority levels | **Rejected** | Modes are workflow labels, not agents or authority grants. |
| Technology-specific framework choice | **Deferred** | The scenario demonstrates behavior and boundaries, not a required technology. |

---

## 9. Boundaries with related work

### Issue #56 — Plugin contract

Issue #56 defines the proposal for a minimal repository-discovered plugin contract, including artifact shape, source reference, capabilities, versioning, failure boundaries, and shared versus application-local guidance.

This record **uses that work as context** but does not redefine or implement the contract. The Hello World journey demonstrates workflow information that may eventually be carried through a contract; it does not establish new contract fields.

Source: [Issue #56](https://github.com/breierron/kriyastack/issues/56), “Smallest proposed contract” and “Contract fields and rules.”

### Issue #81 — Fixture and authority boundaries

Issue #81 owns fixture/readiness evidence for discovery, version handling, path resolution, failure behavior, and authority boundaries.

This record does not duplicate fixture validation, claim consumer readiness, or authorize plugin consumption. It only identifies the evidence a downstream journey would need to observe.

Source: [Issue #81](https://github.com/breierron/kriyastack/issues/81), “Scope,” “Acceptance evidence,” and “Approval boundary.”

### Issue #82 — Consumer onboarding and architecture-to-Issue path

Issue #82 owns the minimum onboarding flow and architecture-to-approved-Issue handoff.

This record expands the illustrative journey after onboarding into design, increments, testing, bug handling, and maintenance. It does not replace #82, create automation, require Projects or templates, or redefine its handoff contract.

Source: [Issue #82](https://github.com/breierron/kriyastack/issues/82), “Outcome,” “Scope,” and “Acceptance evidence.”

### Repository boundary

The workout application in this repository remains a consuming-application prototype and transition context. The Hello World example does not authorize extracting, rewriting, or removing workout behavior.

Source: [`README.md`](https://github.com/breierron/kriyastack/blob/main/README.md), “Kriya Stack boundary” and “Consuming application.”

---

## 10. Open decisions and limits

The following require Ron’s direction or later approved work:

1. Whether the three plain-English mode names should become durable guidance.
2. Whether any Sanskrit alternatives should be retained, and in what presentation context.
3. Whether a future consumer contract needs explicit mode, handoff, POC, or roadmap fields beyond #56.
4. What minimum design-package format should be reused across downstream repositories.
5. Whether the Architectural Review Board-style presentation should have a consistent artifact or remain a coordination practice.
6. How QA evidence and suspected-bug discussions should be recorded without creating an unapproved QA agent.
7. Whether future consumers need a documented standard for GUI screenshots and manual test evidence.
8. When a maintenance discovery is material enough to require a revised design and new same-Issue approval.
9. How security, credential, and deployment decisions should be represented in downstream handoffs.
10. Which implementation or technology-specific research, if any, deserves a separate approved Issue.

**Limits:**

- No technology has been selected.
- No plugin or runtime integration is implemented.
- No new agent is proposed or created.
- No automatic monitoring, approval, merge, credential handling, or deployment is implied.
- The example is illustrative, not a product requirement.
- This draft is not normative repository guidance until separately reviewed and approved.

---

## 11. Acceptance and evidence criteria for this discovery

A later human review may consider this discovery complete when it demonstrates:

- the successful `Hello World` response and exception-warning path;
- an end-to-end map from repository setup through maintenance;
- four use cases covering new project, feature increment, POC, and bug/maintenance;
- transitions among the three primary plain-English modes;
- provisional treatment of Sankalpa, Srishti, and Palana;
- no separate Destroyer mode;
- explicit Ron approval before each increment and Ron review/merge for each PR;
- explicit POC separation and evaluation;
- QA confirmation before bug-ticket creation and roadmap entry for confirmed bugs;
- a candidate parameter register limited to demonstrated needs;
- authority and evidence expectations;
- clear boundaries from Issues #56, #81, and #82;
- explicit unresolved decisions and limits.

Completion of these criteria would establish a useful advisory discovery record. It would not by itself authorize implementation, contract revision, publication, or technology research.

## Sources and research notes

- **Issue #102, “Document downstream developer use cases and operating modes,”** current description, “Working mode labels,” “Primary journey map,” “Required discovery records,” and “Facilitated discovery findings,” accessed 2026-12-08:  
  https://github.com/breierron/kriyastack/issues/102
- **Issue #56, “Define the Kriya Stack plugin contract,”** “Smallest proposed contract” and “Contract fields and rules,” accessed 2026-12-08:  
  https://github.com/breierron/kriyastack/issues/56
- **Issue #81, “Validate plugin fixture and authority boundaries,”** “Scope,” “Acceptance evidence,” and “Approval boundary,” accessed 2026-12-08:  
  https://github.com/breierron/kriyastack/issues/81
- **Issue #82, “Define consumer onboarding and architecture-to-Issue path,”** “Scope,” “Acceptance evidence,” and “Approval boundary,” accessed 2026-12-08:  
  https://github.com/breierron/kriyastack/issues/82
- **Kriya Stack README**, boundary, workflow, authority, and consuming-application guidance:  
  https://github.com/breierron/kriyastack/blob/main/README.md
- **Role Attribution and Formal Review Limits**, `docs/role-attribution.md`:  
  https://github.com/breierron/kriyastack/blob/main/docs/role-attribution.md

**Uncertainty:** This is a dated discovery snapshot. It records agreed findings but does not establish that the proposed modes, parameter register, or handoff structure are approved current repository guidance.
