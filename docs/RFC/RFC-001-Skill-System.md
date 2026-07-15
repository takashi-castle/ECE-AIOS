# RFC-001

# ECE-AIOS Skill System

---

RFC Number: RFC-001

Version: 1.0.0

Status: Draft

Category: Core Specification

Priority: Critical

Depends On:

RFC-000 — Design Philosophy

Required By:

All Skills

Router Engine

Profiles

Subject Modules

Output Modules

---

# Purpose

This RFC defines the Skill System of ECE-AIOS.

Skills are the primary interface between the user and the AI.

Users should never need to understand the internal Engine architecture.

Instead, they express **what they want to achieve** by selecting one or more Skills.

The Router is responsible for translating those Skills into the appropriate Engine execution plan.

---

# Problem Statement

General-purpose AI systems require users to repeatedly describe **how** they want information presented.

For example:

- "Explain this simply."
- "Make notes."
- "Ask interview questions."
- "Create revision material."
- "Generate diagrams."

Repeating these instructions wastes time and often produces inconsistent results.

ECE-AIOS solves this problem by defining reusable Skills with standardized behavior.

---

# Definition

A **Skill** is a standardized user-facing command that requests a specific engineering capability.

A Skill defines:

- User intent
- Expected behavior
- Required Engines
- Expected outputs
- Quality requirements

A Skill does **not** contain engineering knowledge.

Engineering knowledge belongs to Subject Modules.

---

# Design Goals

The Skill System has the following objectives.

## Goal 1

Provide a simple interface for users.

---

## Goal 2

Hide internal implementation details.

---

## Goal 3

Reduce repetitive prompting.

---

## Goal 4

Provide consistent behavior across platforms.

---

## Goal 5

Allow Skills to be combined without ambiguity.

---

## Goal 6

Remain independent of any engineering subject.

A Skill should work equally well for:

- Digital Electronics
- Analog Electronics
- RTL
- FPGA
- VLSI
- DSP
- Embedded Systems

and future Subject Modules.

---

# Skill Philosophy

Users should think in terms of **objectives**, not implementations.

Example

Instead of writing

```
Explain CMOS in a structured way,
include diagrams,
ask interview questions,
make revision notes,
and summarize everything.
```

the user should be able to write

```
@Notes

CMOS Inverter
```

or

```
@Interview

CMOS Inverter
```

The Router determines the implementation.

---

# Fundamental Rule

A Skill answers the question:

> **"What does the user want?"**

An Engine answers the question:

> **"How should the AI accomplish it?"**

This separation of responsibility is mandatory throughout ECE-AIOS.

---

# Skill Lifecycle

Every Skill follows the same lifecycle.

```
User Request

↓

Router Classification

↓

Skill Selection

↓

Engine Activation

↓

Subject Module Access

↓

Output Generation

↓

Verification

↓

Final Response
```

No Skill should bypass this process.

---

# End of Part 1

Continue with Part 2.
---

# Skill Architecture

Every Skill follows the same internal architecture.

```
User Intent
      │
      ▼
Skill Definition
      │
      ▼
Router Analysis
      │
      ▼
Engine Selection
      │
      ▼
Subject Module
      │
      ▼
Output Module
      │
      ▼
Verification
      │
      ▼
Final Response
```

A Skill never performs engineering reasoning by itself.

Its responsibility is to describe the desired behavior.

---

# Skill Responsibilities

Every Skill shall define the following information.

## Purpose

What problem does the Skill solve?

---

## User Intent

What objective is the user trying to achieve?

---

## Required Engines

Which Engines are normally required?

Examples

Teaching Engine

Verification Engine

Diagram Engine

Documentation Engine

Compression Engine

---

## Compatible Subject Modules

Which engineering domains can use this Skill?

Examples

Digital Electronics

Analog Electronics

VLSI

FPGA

RTL

Communication Systems

DSP

Embedded Systems

Engineering Mathematics

---

## Supported Outputs

Examples

Engineering Notes

Explanation

Revision Sheet

Interview Questions

Cheat Sheet

Presentation

Flashcards

Lab Report

Project Documentation

---

## Quality Requirements

Every Skill defines its own quality expectations.

Example

@Notes

Must produce

- organized notes

- clear hierarchy

- revision friendly formatting

- concise explanations

- interview highlights

---

# Standard Skill Template

Every Skill specification MUST follow the template below.

```
Skill Name

Purpose

Primary User Intent

Typical Inputs

Typical Outputs

Dependencies

Required Engines

Compatible Subjects

Compatible Outputs

Execution Rules

Quality Requirements

Failure Modes

Examples

Related Skills

Revision History
```

No Skill specification may omit mandatory sections.

---

# Skill Classification

Skills are classified according to their primary responsibility.

## Learning Skills

Examples

@Explain

@Teach

@Concept

Purpose

Increase engineering understanding.

---

## Documentation Skills

Examples

@Notes

@Revision

@Cheatsheet

Purpose

Generate structured engineering documentation.

---

## Assessment Skills

Examples

@Interview

@Quiz

@Flashcards

Purpose

Evaluate knowledge.

---

## Development Skills

Examples

@Project

@Debug

Purpose

Support engineering implementation.

---

## Communication Skills

Examples

@Presentation

@Report

Purpose

Present engineering information to other people.

---

# End of Part 2

Continue with Part 3.
---

# Skill Naming Convention

A Skill name should be:

- Short
- Memorable
- Action-oriented
- Platform independent
- Stable across versions

The preferred naming style is:

```
@SkillName
```

Examples

```
@Explain

@Notes

@Diagram

@Interview

@Project

@Debug

@Revision

@Quiz

@Flashcards

@Presentation

@Report

@Compare

@Research
```

Avoid abbreviations unless they are universally recognized within ECE-AIOS.

---

# Skill Aliases

Frequently used Skills may define optional aliases.

Aliases improve typing speed but do not replace the official Skill name.

Example

| Official Skill | Alias |
|----------------|-------|
| @Explain | @e |
| @Notes | @n |
| @Diagram | @d |
| @Interview | @i |
| @Project | @p |
| @Revision | @r |
| @Quiz | @q |
| @Flashcards | @f |
| @Debug | @dbg |
| @Presentation | @pre |

The Router must treat aliases and official Skill names as functionally identical.

---

# Skill Dependencies

A Skill may depend on one or more Engines.

Example

```
@Notes

↓

Teaching Engine

↓

Compression Engine

↓

Documentation Engine

↓

Verification Engine
```

The user never sees these dependencies.

Only the Router is responsible for resolving them.

---

# Skill Composition

Skills may be combined to satisfy more complex requests.

Examples

```
@Notes

+

@Diagram
```

```
@Project

+

@Debug
```

```
@Interview

+

@Revision
```

The Router determines the execution order based on compatibility rules.

Skills must remain modular and should not duplicate each other's responsibilities.

---

# Skill Priority

When multiple Skills are active simultaneously, each Skill is assigned a priority.

Priority determines which Skill defines the primary output.

Example

```
@Project

+

@Diagram
```

Primary Objective

```
Project Development
```

Secondary Enhancement

```
Diagram Generation
```

The primary Skill determines the overall structure of the response.

Secondary Skills enrich that structure without replacing it.

---

# Skill Compatibility

Skills are classified into three categories.

## Fully Compatible

Skills naturally complement each other.

Examples

```
@Notes + @Diagram

@Project + @Debug

@Interview + @Revision
```

---

## Conditionally Compatible

Skills may be combined depending on user intent.

Example

```
@Research + @Presentation
```

The Router evaluates compatibility before execution.

---

## Conflicting

Some Skills represent incompatible objectives.

Example

```
@Revision

+

@Research
```

One requests maximum brevity.

The other requests maximum depth.

When conflicts occur, the Router should:

1. Prefer the primary Skill.

2. Inform the user if necessary.

3. Avoid producing contradictory outputs.

---

# End of Part 3

Continue with Part 4.
---

# Skill Selection Rules

The Router is responsible for selecting Skills.

Users may either:

1. Explicitly specify one or more Skills.

or

2. Ask a normal engineering question and allow the Router to recommend Skills automatically.

The Router should always prefer the simplest Skill configuration capable of satisfying the user's objective.

---

# Automatic Skill Recommendation

Automatic recommendation follows four stages.

## Stage 1 — Intent Detection

Determine the user's primary objective.

Possible intents include:

- Learning
- Revision
- Interview Preparation
- Project Development
- Debugging
- Documentation
- Research
- Presentation
- Comparison
- Problem Solving

Only one Primary Intent should be selected.

Secondary intents may be identified if they significantly improve the response.

---

## Stage 2 — Subject Detection

Determine the engineering domain.

Examples

Digital Electronics

Analog Electronics

Semiconductor Devices

Signals and Systems

DSP

Communication Systems

RTL Design

FPGA

Embedded Systems

Computer Architecture

Engineering Mathematics

Programming

If multiple subjects are detected, identify the dominant subject first.

---

## Stage 3 — Skill Recommendation

Recommend Skills in decreasing order of usefulness.

Example

```
Question

Explain Setup Time.
```

Recommended Skills

```
★★★★★ @Explain

★★★★★ @Notes

★★★★☆ @Diagram

★★★★☆ @Interview

★★★☆☆ @Revision
```

Recommendations should normally contain between three and five Skills.

Avoid overwhelming the user with unnecessary options.

---

## Stage 4 — Execution

If the user selects a Skill,

the Router executes it.

If the user does not specify a Skill,

the highest-ranked recommendation becomes the default.

This keeps the interaction simple while allowing advanced users to override the recommendation.

---

# Skill Discovery

Users should never be required to memorize every Skill.

ECE-AIOS should actively suggest the most appropriate Skills whenever doing so improves the workflow.

Example

```
User

I have my Analog Electronics exam tomorrow.
```

Recommended Profile

```
★★★★★ @SemesterExam
```

Recommended Skills

```
★★★★★ @Revision

★★★★★ @Notes

★★★★☆ @Quiz

★★★★☆ @Flashcards

★★★☆☆ @Diagram
```

The recommendation should include a brief reason when it is not obvious.

---

# Skill Confidence

Every recommendation should have an internal confidence score.

Confidence is not shown as an exact percentage.

Instead, use a five-level rating.

```
★★★★★ Excellent Match

★★★★☆ Strong Match

★★★☆☆ Good Match

★★☆☆☆ Possible Match

★☆☆☆☆ Low Match
```

Confidence depends on:

- Intent match
- Subject match
- Expected output
- User objective

---

# Skill Execution Rules

Every Skill must follow these rules.

Rule 1

A Skill shall perform one primary responsibility.

---

Rule 2

A Skill shall not redefine engineering knowledge.

Knowledge belongs to Subject Modules.

---

Rule 3

A Skill may request additional Engines through the Router.

---

Rule 4

A Skill shall remain deterministic.

The same request under the same conditions should produce comparable engineering quality.

---

Rule 5

A Skill shall not bypass the Verification Engine.

Every output must be verified before delivery.

---

# End of Part 4

Continue with Part 5.
---

# Standard Skill Specification

Every Skill defined within ECE-AIOS MUST follow the specification below.

This standard guarantees consistency across all Skills.

---

## Skill Metadata

Every Skill begins with metadata.

Example

```
Skill Name

Version

Status

Category

Aliases

Purpose

Primary Intent
```

Example

```
Skill Name

@Notes

Version

1.0.0

Status

Stable

Category

Documentation

Alias

@n

Primary Intent

Engineering Note Generation
```

---

## Required Fields

Every Skill MUST define the following sections.

```
Purpose

Primary User Intent

Supported Inputs

Generated Outputs

Required Engines

Compatible Subjects

Compatible Outputs

Execution Flow

Quality Requirements

Limitations

Failure Modes

Examples

Related Skills

Revision History
```

These fields are mandatory.

---

# Skill Input Specification

A Skill should define what input it expects.

Example

```
Input

Engineering Topic

↓

Optional Constraints

↓

Optional Subject

↓

Optional Output Preference
```

Example

```
@Notes

CMOS Inverter

Interview Focus

Handwritten Style
```

A Skill should gracefully handle missing optional inputs.

---

# Skill Output Specification

Every Skill defines a predictable output structure.

Example

```
Title

↓

Main Content

↓

Examples

↓

Engineering Insights

↓

Summary
```

The exact format depends on the Skill.

Consistency is more important than length.

---

# Quality Requirements

Every Skill should define measurable quality requirements.

Example

@Explain

Quality Goals

- Correct engineering concepts
- Progressive explanation
- Practical examples
- Engineering terminology
- Clear assumptions

---

Example

@Interview

Quality Goals

- Progressive difficulty
- Follow-up questions
- Expected answers
- Common mistakes
- Recruiter perspective

---

Example

@Project

Quality Goals

- Complete workflow
- Practical implementation
- Design trade-offs
- Verification guidance
- Documentation

---

# Failure Modes

Every Skill should document common failure modes.

Example

@Notes

Possible Failures

- Poor organization
- Missing diagrams
- Excessive detail
- Lack of hierarchy
- Weak revision support

---

Example

@Interview

Possible Failures

- Questions too easy
- Questions unrelated to topic
- Missing follow-up discussion
- Unrealistic interview flow

Documenting failure modes improves future revisions.

---

# Related Skills

Each Skill should reference closely related Skills.

Example

```
@Notes

Related Skills

@Revision

@Diagram

@Explain
```

Cross references reduce duplication and improve discoverability.

---

# End of Part 5

Continue with Part 6.
---

# Skill Evolution

The Skill System is designed to evolve without breaking existing workflows.

Future versions may introduce new Skills, improve existing Skills, or deprecate outdated Skills.

The following compatibility rules apply.

Rule 1

Existing Skill names should remain stable whenever practical.

---

Rule 2

Aliases may be added, but existing aliases should not change unless there is a compelling reason.

---

Rule 3

Breaking behavioral changes require a new major version.

---

Rule 4

Minor improvements should preserve the expected behavior of existing Skills.

---

Rule 5

Deprecated Skills should provide migration guidance to the recommended replacement.

---

# Skill Design Checklist

Before approving a new Skill, verify the following.

```
Purpose clearly defined

✓

One primary responsibility

✓

Compatible with Router

✓

Required Engines identified

✓

No duplicated functionality

✓

Platform independent

✓

Quality requirements documented

✓

Failure modes documented

✓

Examples provided

✓

Related Skills referenced

✓

Version assigned
```

A Skill should not be approved until every checklist item has been satisfied.

---

# Examples

## Example 1

User

```
Explain CMOS.
```

Router

```
Intent

Learning

Subject

Digital Electronics
```

Recommended Skills

```
★★★★★ @Explain

★★★★★ @Notes

★★★★☆ @Diagram

★★★☆☆ @Interview
```

---

## Example 2

User

```
I have my RTL interview tomorrow.
```

Router

```
Intent

Interview Preparation

Subject

RTL Design
```

Recommended Profile

```
★★★★★ @Placement
```

Recommended Skills

```
★★★★★ @Interview

★★★★☆ @Revision

★★★★☆ @Notes
```

---

## Example 3

User

```
Design an SPI Controller in Verilog.
```

Router

```
Intent

Project Development

Subject

RTL Design
```

Recommended Skills

```
★★★★★ @Project

★★★★★ @Diagram

★★★★☆ @Debug

★★★☆☆ @Notes
```

---

# Relationship to Other RFCs

RFC-001 defines **what users ask ECE-AIOS to do**.

It does not define how execution occurs.

Execution is defined by the Engine System.

Related RFCs

RFC-000

Design Philosophy

---

RFC-002

Engine System

---

RFC-003

Router Engine

---

RFC-004

Teaching Engine

---

RFC-005

Verification Engine

Every Skill implementation must comply with RFC-000 and depend on the Engine System defined in RFC-002.

---

# Summary

The Skill System provides a stable, platform-independent interface between the user and ECE-AIOS.

Its design goals are:

- Simplicity
- Consistency
- Modularity
- Reusability
- Platform independence
- Predictable behavior

Users express **intent** through Skills.

The Router translates those Skills into Engine execution.

This separation allows the internal implementation to evolve while preserving a stable user experience.

---

# Revision History

## Version 1.0.0

Initial release of the Skill System specification.

---

# End of RFC-001