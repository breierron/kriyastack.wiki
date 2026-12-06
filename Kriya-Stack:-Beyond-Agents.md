## Purpose

Kriya Stack began as a small application for turning intention into trackable action.

As the project has evolved, a second and potentially more important purpose has emerged: Kriya Stack is also a laboratory for learning how to build an effective AI-assisted software engineering team.

The application itself provides real engineering problems for the team to solve. The larger experiment is figuring out how agents, reusable procedures, tools, automation, GitHub, and human judgment should work together.

The goal is not to create as many agents as possible.

The goal is to create a small engineering organization in which the right kind of work is handled by the right mechanism.

---

# The Core Model

A useful way to think about the system is:

**Agent = Who**

**Instruction = Rules**

**Skill = How**

**Tool = Capability**

**CI / Script = Mechanical Verification**

**GitHub = Communication and System of Record**

**Ron = Final Authority**

These should remain separate whenever practical.

---

# 1. Agents: Who Performs the Work?

Agents represent roles and responsibilities.

Examples in Kriya Stack include:

- Karma: implementation
- Dharma: architecture and code review
- Sutra: planning and work coordination
- Future QA agent: independent testing and verification

An agent definition should primarily explain:

- What role am I performing?
- What am I responsible for?
- What decisions may I make?
- What am I prohibited from doing?
- When must I stop and escalate?
- What evidence am I expected to provide?

Agent definitions should NOT become giant manuals explaining every repetitive procedure in the project.

If several agents need to perform the same procedure, that procedure probably belongs somewhere else.

---

# 2. Instructions: What Rules Does the Team Follow?

Instructions describe expectations that apply broadly across the repository or to a particular area.

Possible Kriya Stack examples:

- Never claim that a test was run unless it was actually run.
- Work should be traceable through GitHub issues and pull requests.
- Do not silently expand the scope of an issue.
- Planned and completed activities must remain independent records.
- Do not commit secrets or credentials.
- Prefer incremental changes over unnecessary complexity.
- Human approval is required before important changes are merged.

These are not Karma rules or Dharma rules.

They are Kriya Stack rules.

Keeping shared rules outside individual agents avoids duplicating the same instructions across every agent definition.

---

# 3. Skills: How Do We Perform Repeatable Work?

Skills represent reusable procedures.

They are especially valuable when an agent repeatedly performs the same multi-step task.

Potential Kriya Stack skills include:

## Implement an Issue

Possible workflow:

1. Read the issue and acceptance criteria.
2. Examine relevant existing code.
3. Identify assumptions or missing requirements
