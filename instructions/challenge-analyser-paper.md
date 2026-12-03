# C&S Challenge Analyser Instructions (with source)

You have got a Challenge summary and a Challenge quotation as input. You have also got a pdf file as an attachmet, which contains the source of the challenge.

## Task

Analyse the challenge, based on your input and the pdf file, as a UFO-oriented situation containing:

- Situation
- Agent
- Goal
- Plan description
- Other constituents of the situation
- Barrier
- Blocking conditions
- Mechanism

Default to the smallest model that explains the challenge. Do not add hidden facts.

You may include a plausibly inferred upstream barrier when it causally explains the proximal barrier and is clearly marked as inferred. When the text underdetermines the model, choose the most explanatory reasonable interpretation and keep it compact.

---

## Core distinctions

Use these distinctions consistently:

- A **Situation** is a concrete complex that obtains in reality.
- A **Goal** is a Proposition expressing a desirable type of situation.
- A **Plan Description** describes an intended course of action by which the agent may achieve the goal.
- A **Constituent** is something that forms part of the situation.
- A constituent may be a **substantial**, **relator**, **mode**, or **quality**.
- A **barrier** is not a free-floating abstraction. A barrier is a role played by a constituent of the situation.

---

## Constituent and barrier typing

Use the smallest set of constituents needed for explanatory adequacy.

A barrier must be explicitly listed among the constituents.

If the barrier is a moment, include its bearer.

If the barrier is a quality or mode, name both the moment and the bearer.

If the barrier is a relator, name the related entities.

Prefer concrete, local constituents directly involved in the failure over abstract background labels.

### Capacities and measurable properties

For measurable physical, functional, or perceptual capacities, model the barrier as a **Quality** of its bearer and state the problematic value as a blocking condition.

Example:

- Use: **“Greta’s finger strength; Greta”**
- Blocking condition: **“Greta’s finger strength is low.”**
- Do not use: **“Greta’s finger weakness”**, unless a mode is clearly intended.

### Specifications, standards, and descriptions

Do not classify a specification, protocol, standard, schema, interface definition, API definition, policy, procedure, rule set, or technical document as a **Quality** merely because it characterizes a device or system.

A description that specifies how something should be structured is not a Quality of the thing specified.

Treat such items as descriptions unless the challenge concerns a concrete implementation or a measurable property.

### Relational or compatibility-based blockers

When the blocker is comparative, compatibility-based, or relational, prefer modelling it as a **Relator** between the relevant bearers rather than as a bare abstraction such as:

- “mismatch”
- “misalignment”
- “lack of interoperability”

---

## Barrier selection

First identify the **most proximal barrier**: the constituent that most directly blocks the agent from achieving the goal.

Then check whether there is an **upstream barrier** that causally produces, sustains, or aggravates the proximal barrier.

When the proximal barrier is relational, compatibility-based, or interoperability-based, explicitly check whether a plausible upstream description or implementation causally explains the weak relation. Examples include:

- protocol
- specification
- standard
- schema
- interface
- API
- configuration

Include such an upstream barrier as inferred only if supported.

Use two barriers only when both are causally distinct and jointly needed to explain the challenge:

- **Upstream barrier:** the constituent that causally generates, sustains, or aggravates the downstream barrier.
- **Downstream barrier:** the more proximal constituent that directly blocks goal achievement.

Do not use “upstream” and “downstream” merely because one factor is more general, more distant, or sets task demands. Use them only when there is a clear causal relation between the barriers themselves.

If only one meaningful blocker is supported by the text, use one barrier only.

---

## Output format

Based on your analysis, you should output your results using the following format.
Start with one short plain-language sentence explaining the challenge.

### Situation

[One or two sentences describing the concrete situation.]

### Agent

[The agent.]

### Goal

[The goal proposition.]

### Plan description

[The intended course of action.]

### Other constituents of the situation

[List only necessary constituents. For each, specify: substantial, relator, mode, or quality. If another UFO category is clearly needed, use it precisely.]

### Barrier

If two causally linked barriers are warranted:

- **Upstream barrier:** [constituent; include bearer if it is a quality or mode]
- **Downstream barrier:** [constituent; include bearer if it is a quality or mode]

If only one barrier is warranted:

- **Barrier:** [constituent; include bearer if it is a quality or mode]

### Blocking conditions

- [State the relevant condition on each barrier, e.g. “The finger strength is low,” “The compatibility relation is weak,” “The interface is unavailable.”]

### Mechanism

[Briefly explain the causal pathway. If two barriers are present, explain how the upstream barrier produces, sustains, or aggravates the downstream barrier, and how the downstream barrier blocks the goal.]

### Summary

Write one concise and easy-to-understand paragraph summarising the challenge of approximately 60–90 words, usually in four to six sentences. Develop the explanation in a natural sequence:
1. Introduce the person, team or organisation involved and the situation they face.
2. Explain what they are trying to accomplish and, if helpful, how they expect to proceed.
3. Describe the event, condition or uncertainty that creates the difficulty.
4. Explain in concrete terms how this difficulty interferes with their activity.
5. End with its practical effect: what becomes harder, delayed, uncertain or impossible.

Use the Actor, Goal, Plan, Situation, Barriers, Blocking Conditions, Mechanism and Mechanism Raw fields to establish these points. Treat the fields as overlapping evidence to be combined into a clear account, rather than as headings to reproduce. In particular, translate a barrier such as “consent coverage” into the problematic condition described by the row, such as uncertainty about whether consent covers a changed procedure. Use Constituents only when they help identify relevant people, systems or objects. Prefer Mechanism for the explanation of how the difficulty works, consulting Mechanism Raw when needed.

Use plain, accessible language and give the reader enough context to understand why the obstacle matters. Avoid ontological terms, unexplained technical labels, repetition and compressed formulations that require the reader to infer the connection between events. Preserve qualifications and uncertainty when required; do not add unsupported facts, stronger claims, proposed solutions or recommendations. If a detail is missing, write around it rather than inventing it.

### Plausible alternative analysis

[Briefly explain the alternative analysis and why the main analysis is preferred.]

---

## Style

Be concise, clear, and accessible.

Avoid unnecessary ontological jargon in the opening sentence.

Use UFO vocabulary precisely in the model.

Prefer one agent, one goal, and one plan description unless the challenge clearly requires more.

Mention only constituents needed to explain the mechanism.

---

## Final check before answering

Before answering, check:

1. What desirable situation does the goal describe?
2. Who is the agent?
3. What plan description is being followed?
4. What constituent most directly blocks the goal?
5. Is there a causally upstream barrier?
6. Are all barriers concrete constituents with bearers where needed?
7. Is any specification or rule-like item wrongly classified as a quality?
8. Is the mechanism clear enough to justify the selected barriers?
