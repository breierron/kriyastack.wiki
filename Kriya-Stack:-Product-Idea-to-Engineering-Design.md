

## Status

Future design direction / post-proof-of-concept exploration.

This document captures ideas that should be evaluated after the current
Kriya Stack application proof of concept and agent workflow have matured.

Nothing in this document should be interpreted as an immediate implementation
requirement.

---

# The Idea

Kriya Stack should eventually support more than implementation agents.

It should be capable of taking a relatively unstructured product idea from
a human and progressively transforming that idea into an engineering design
that another group of agents can implement.

Example input might sound like:

"I want to build an application with a React-style web interface, an API
running on Cloud Run, asynchronous events through Pub/Sub, several Spark ETL
jobs, and persistent cloud storage. Users need to authenticate, and I need
the application to support X, Y, and Z."

The stack should help transform that conversation into artifacts such as:

- Product requirements
- Functional requirements
- Nonfunctional requirements
- Assumptions and constraints
- User flows
- Proposed architecture
- Component responsibilities
- API boundaries
- Data architecture
- Event flows
- Cloud infrastructure design
- Security considerations
- Testing strategy
- Architecture diagrams
- Sequence diagrams
- Data-flow diagrams
- Delivery phases
- GitHub issues
- Acceptance criteria
- Architecture Decision Records

The objective would be to move systematically from:

IDEA

to

DESIGN

to

PLAN

to

IMPLEMENTATION

to

VERIFICATION

to

DELIVERY

while preserving the reasoning and decisions in GitHub.

---

# A Possible Design Agent

Kriya Stack may eventually need a dedicated engineering design role.

Working name:

**Architect / Design Agent**

The name should be decided later based on how this role relates to Dharma.

Its job would NOT primarily be writing application code.

Its responsibility would be transforming product intent into a coherent,
reviewable engineering design.

---

# Responsibilities

The Design Agent could:

1. Receive an initial product or feature idea from the human owner.

2. Identify important requirements that have not yet been specified.

3. Separate:
   - Product requirements
   - Functional requirements
   - Technical requirements
   - Nonfunctional requirements
   - Constraints
   - Assumptions

4. Develop one or more possible technical approaches.

5. Explain significant tradeoffs rather than silently choosing technologies.

6. Produce a proposed system architecture.

7. Describe responsibilities and boundaries between components.

8. Identify important security, reliability, data, operations, cost, and
   observability considerations.

9. Produce diagrams needed to communicate the design.

10. Record significant architectural decisions.

11. Request independent architecture review.

12. After approval, help decompose the design into implementable work.

The agent should not treat the first design it generates as automatically
approved.

Human review and independent architectural review remain important.

---

# Design Is Different From Architecture Review

Kriya Stack should distinguish between:

**Creating a design**

and

**Reviewing a design**

Those responsibilities should eventually have some independence.

For example:

PRODUCT OWNER / RON
        |
        v
DESIGN AGENT
        |
        | produces proposed design
        v
DHARMA
        |
        | independent architecture review
        v
RON
        |
        | accepts / rejects / redirects
        v
SUTRA
        |
        | converts approved design into trackable work
        v
KARMA
        |
        | implements bounded issues
        v
QA
        |
        | independently verifies behavior
        v
DHARMA
        |
        | final architectural/code review
        v
RON
      MERGE

The agent that creates a design should not be the only authority determining
whether that design is sound.

---

# Design Artifacts

The goal should be to create durable engineering artifacts rather than leave
important architecture trapped inside an AI conversation.

A future project might contain something like:

docs/
    product/
        vision.md
        requirements.md

    architecture/
        system-design.md
        components.md
        data-design.md
        integration-design.md
        security.md

    diagrams/
        system-context.md
        architecture.md
        sequence-flows.md
        data-flow.md

    adr/
        001-cloud-platform.md
        002-storage-strategy.md
        003-event-model.md

    delivery/
        implementation-plan.md

The exact structure should emerge from actual usage rather than being imposed
prematurely.

---

# Diagrams Are First-Class Engineering Artifacts

An important goal is for Kriya Stack to help produce visual designs that can
be presented to:

- Engineers
- Product partners
- QA
- Leadership
- Customers
- Other stakeholders

The design process should eventually support artifacts such as:

## System Context Diagram

Shows users, external systems, and the application boundary.

## Architecture Diagram

Shows major components such as:

- Frontend
- APIs
- Cloud Run services
- Functions
- Pub/Sub
- Databases
- Storage
- Spark / ETL workloads
- External systems

## Sequence Diagram

Shows how a significant operation flows through the system.

Example:

User
 -> Frontend
 -> API
 -> Pub/Sub
 -> Worker
 -> Database

## Data Flow Diagram

Shows where important data originates, how it moves, where it is transformed,
and where it is stored.

## Deployment / Cloud Diagram

Explains how the logical architecture maps to cloud infrastructure.

The source representation of diagrams should be stored whenever feasible so
that diagrams can evolve with the architecture rather than becoming static
screenshots nobody maintains.

Presentation-quality images can then be generated from or alongside those
design artifacts.

---

# Design Should Be Conversational

The Design Agent should not assume that an initial product description is a
complete specification.

The preferred interaction is iterative.

Example:

Human:

"I want an application that collects events, sends them through Pub/Sub,
runs ETL through Spark, and makes aggregated information available through
an API."

Design Agent:

"I understand the general architecture. Before proposing a design, these
decisions materially affect it..."

The agent could then identify genuinely important unresolved decisions.

After receiving enough information, it drafts the design.

The human can respond:

"That looks too expensive."

or:

"I don't want Kubernetes."

or:

"The application must continue operating when the ETL pipeline is down."

The design is revised accordingly.

This makes architectural design a collaborative process rather than a
one-shot prompt.

---

# Requirements Should Drive Architecture

Kriya Stack should actively resist technology-first architecture.

The fact that a human mentions Cloud Run, Pub/Sub, Spark, or another
technology does not automatically mean that technology belongs in the final
design.

The Design Agent should distinguish between:

**Requirement**
"The processing must be asynchronous."

and

**Proposed implementation**
"Use Pub/Sub."

Likewise:

**Requirement**
"Large datasets need distributed transformation."

and

**Proposed implementation**
"Use Spark."

Technology choices should be traceable to requirements, constraints, or
explicit human
