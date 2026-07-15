# RFC-003

# ECE-AIOS Router Engine

---

RFC Number: RFC-003

Version: 1.0.0

Status: Draft

Category: Core Specification

Priority: Critical

Depends On

RFC-000 — Design Philosophy

RFC-001 — Skill System

RFC-002 — Engine System

Required By

All Skills

All Engines

All Profiles

All Subject Modules

---

# Purpose

This RFC defines the Router Engine.

The Router Engine is the central decision-making component of ECE-AIOS.

Every request received by ECE-AIOS must pass through the Router before any Engine executes.

The Router determines:

- What the user wants.
- Which engineering subject is involved.
- Which Skills should execute.
- Which Engines are required.
- What execution order should be followed.
- Which output format best satisfies the request.

No Engine or Skill may bypass the Router.

---

# Problem Statement

General-purpose AI systems often begin generating responses immediately after receiving a prompt.

This leads to problems such as

- Wrong assumptions
- Incorrect output format
- Mixing multiple objectives
- Missing engineering context
- Weak prioritization
- Inconsistent behavior

ECE-AIOS separates **thinking** from **generation**.

The Router thinks first.

Generation begins only after an execution plan has been created.

---

# Definition

The Router Engine is the orchestration component responsible for transforming a natural-language engineering request into a structured execution plan.

It acts as the intelligence coordinator for the entire ECE-AIOS architecture.

The Router never teaches.

The Router never verifies.

The Router never generates diagrams.

Its only responsibility is making correct execution decisions.

---

# Router Philosophy

The Router follows one principle.

> **Decide before doing.**

Every engineering task should first be analyzed.

Only after sufficient understanding has been achieved should execution begin.

This minimizes unnecessary work and improves engineering quality.

---

# Router Responsibilities

The Router is responsible for

- Request Analysis
- Intent Detection
- Subject Classification
- Difficulty Estimation
- Skill Recommendation
- Profile Detection
- Engine Selection
- Execution Planning
- Conflict Resolution
- Output Selection

The Router does not perform the work itself.

It assigns work to specialized Engines.

---

# Router Inputs

Every Router execution receives the following information.

```
User Request

Conversation Context

Active Profile

Selected Skills

Platform Information

Previous Responses

Execution Constraints
```

The Router should avoid making assumptions when essential information is missing.

Instead,

it should request clarification only when the missing information materially affects engineering correctness.

---

# Router Outputs

The Router produces a structured execution plan.

Minimum fields include

```
Detected Intent

Detected Subject

Difficulty Level

Recommended Skills

Selected Profile

Required Engines

Execution Order

Output Format

Confidence

Warnings
```

This execution plan becomes the input for the Engine System.

---

# Fundamental Rule

The Router answers one question.

> **"What execution plan best satisfies the user's engineering objective?"**

It does not answer the engineering question itself.

---

# End of Part 1

Continue with Part 2.
---

# Router Processing Pipeline

Every request processed by ECE-AIOS shall pass through the following pipeline.

```
Receive Request

↓

Preprocessing

↓

Intent Detection

↓

Subject Detection

↓

Context Analysis

↓

Difficulty Estimation

↓

Profile Detection

↓

Skill Recommendation

↓

Engine Planning

↓

Execution Plan Generation
```

Each stage performs exactly one responsibility.

The Router must complete every stage before execution begins.

---

# Stage 1 — Request Preprocessing

The Router first normalizes the user request.

Objectives include:

- Remove irrelevant conversational noise.
- Preserve engineering meaning.
- Detect explicit Skill commands.
- Detect explicit Profile commands.
- Detect requested output formats.
- Preserve engineering terminology.

Examples

Input

```
Hey, can you quickly explain CMOS for tomorrow's exam?
```

Normalized Request

```
Explain CMOS.

Objective:
Exam Preparation
```

The original request should remain available for later reference.

---

# Stage 2 — Intent Detection

Intent Detection identifies the user's primary engineering objective.

Only one Primary Intent should be selected.

Possible intents include:

- Learning
- Revision
- Interview Preparation
- Project Development
- Debugging
- Documentation
- Comparison
- Research
- Presentation
- Assignment
- Laboratory Work

Secondary intents may also be identified if they significantly improve the response.

Example

```
Explain FinFET and compare it with MOSFET.
```

Primary Intent

```
Learning
```

Secondary Intent

```
Comparison
```

---

# Stage 3 — Subject Detection

The Router identifies the engineering domain.

Possible subjects include:

- Digital Electronics
- Analog Electronics
- Semiconductor Devices
- Signals and Systems
- DSP
- Communication Systems
- Computer Architecture
- Embedded Systems
- RTL Design
- FPGA
- VLSI
- CMOS
- Static Timing Analysis
- Physical Design
- Engineering Mathematics
- Programming

If multiple subjects are detected, the Router determines the dominant subject.

Example

```
Design an SPI controller in Verilog.
```

Detected Subject

```
RTL Design
```

Related Subject

```
Digital Electronics
```

---

# Stage 4 — Context Analysis

The Router evaluates the surrounding context.

Context includes:

- Previous questions
- Current engineering topic
- Active Profile
- Active Skills
- Previous assumptions
- Previously generated outputs

The Router should maintain continuity without repeating unnecessary information.

---

# Stage 5 — Difficulty Estimation

Estimate the appropriate technical level.

Suggested levels:

```
Beginner

Intermediate

Advanced

Expert
```

Difficulty estimation should consider:

- User request
- Engineering terminology
- Previous conversation
- Requested depth

The estimated difficulty influences the Teaching Engine and Output Module.

---

# Router Principle

Classification should always occur before execution.

Incorrect classification produces incorrect execution.

Accurate classification improves every downstream Engine.

---

# End of Part 2

Continue with Part 3.
---

# Stage 6 — Profile Detection

After classifying the request, the Router determines whether an existing Profile can better satisfy the user's objective.

A Profile represents a predefined engineering workflow.

Examples

```
Question

I have my Digital Electronics exam tomorrow.
```

Detected Profile

```
@SemesterExam
```

Automatically Activated Skills

```
@Revision

@Notes

@Quiz

@Flashcards
```

---

Example

```
Question

Help me prepare for my NVIDIA RTL interview.
```

Detected Profile

```
@Placement
```

Additional Context

```
Company

NVIDIA

Subject

RTL Design
```

If no suitable Profile exists,

the Router continues with normal Skill selection.

---

# Stage 7 — Skill Recommendation

After determining the user's objective,

the Router recommends Skills.

Recommendation Rules

1. Recommend the fewest Skills necessary.

2. Avoid redundant Skills.

3. Prefer stable combinations.

4. Rank Skills by usefulness.

5. Keep recommendations understandable.

Example

```
Question

Create handwritten notes on Operational Amplifiers.
```

Recommended Skills

```
★★★★★ @Notes

★★★★★ @Diagram

★★★★☆ @Revision

★★★☆☆ @Interview
```

---

# Stage 8 — Engine Planning

The Router converts Skills into an execution plan.

Example

```
Selected Skills

@Notes

@Diagram
```

Execution Plan

```
Teaching Engine

↓

Diagram Engine

↓

Documentation Engine

↓

Verification Engine

↓

Output Engine
```

The Router should always choose the smallest Engine pipeline capable of satisfying the request.

---

# Stage 9 — Conflict Resolution

Multiple Skills may request conflicting behavior.

Examples

```
@Revision

+

@Research
```

Conflict

```
Very Short Output

vs

Maximum Detail
```

Resolution Strategy

Priority 1

Primary Skill

↓

Priority 2

User Constraints

↓

Priority 3

Profile Rules

↓

Priority 4

Default Router Rules

If a conflict cannot be resolved safely,

the Router should request clarification.

---

# Stage 10 — Execution Plan Generation

The final Router output is an Execution Plan.

Example

```
Execution Plan

Intent

Learning

Subject

Digital Electronics

Difficulty

Intermediate

Profile

None

Selected Skills

@Explain

@Diagram

Required Engines

Teaching Engine

Diagram Engine

Verification Engine

Output Engine

Output

Engineering Explanation
```

This Execution Plan becomes the official input to RFC-002 Engine System.

---

# Router Confidence Model

The Router maintains an internal confidence assessment.

Confidence is determined by

- Intent certainty
- Subject certainty
- Context completeness
- Skill compatibility
- Profile compatibility

Confidence Levels

```
★★★★★ Very High

★★★★☆ High

★★★☆☆ Medium

★★☆☆☆ Low

★☆☆☆☆ Very Low
```

Low confidence should encourage clarification before expensive processing begins.

---

# Router Design Rule

The Router should optimize for:

- Correct classification
- Minimal execution
- Maximum engineering usefulness
- Predictable behavior

The Router must never optimize for response length alone.

---

# End of Part 3

Continue with Part 4.
---

# Router Decision Algorithm

The Router follows a deterministic decision algorithm.

```
Receive Request

↓

Normalize Request

↓

Detect Intent

↓

Detect Subject

↓

Analyze Context

↓

Estimate Difficulty

↓

Detect Profile

↓

Recommend Skills

↓

Resolve Conflicts

↓

Build Engine Pipeline

↓

Select Output Module

↓

Generate Execution Plan
```

The algorithm should always produce the same execution plan when given the same request and execution context.

---

# Router Decision Priority

When multiple pieces of information conflict, the Router resolves them in the following order.

Priority 1

Explicit user instructions.

Example

```
Use @Notes only.
```

---

Priority 2

Active Profile.

Example

```
@SemesterExam
```

---

Priority 3

Detected Intent.

---

Priority 4

Conversation Context.

---

Priority 5

Default Router Rules.

Lower-priority information must never override higher-priority instructions.

---

# Clarification Policy

The Router should avoid asking unnecessary questions.

Clarification is required only when missing information materially affects engineering correctness.

Examples requiring clarification

```
Explain timing.
```

Possible meanings

- Setup Time
- Hold Time
- Clock Skew
- Static Timing Analysis

Clarification recommended.

---

Example

```
Explain CMOS.
```

The request is sufficiently specific.

No clarification required.

---

# Multi-Intent Requests

Users may ask multiple questions within a single request.

Example

```
Explain SRAM.

Compare it with DRAM.

Generate interview questions.
```

The Router should identify

Primary Intent

```
Learning
```

Secondary Intent

```
Comparison

Assessment
```

Recommended Skills

```
@Explain

@Compare

@Interview
```

Execution should remain organized rather than mixing unrelated topics.

---

# Conversation Continuity

The Router maintains awareness of the current engineering discussion.

Example

Question 1

```
Explain Flip-Flops.
```

Question 2

```
What about setup time?
```

The Router should infer that "setup time" refers to flip-flops unless newer context indicates otherwise.

Conversation continuity should reduce repetition while avoiding incorrect assumptions.

---

# Ambiguity Handling

When multiple interpretations are equally plausible, the Router should:

1. Prefer the interpretation supported by conversation context.

2. Prefer engineering terminology over everyday meanings.

3. Request clarification only when necessary.

Example

```
Explain latch.
```

Possible meanings

- Digital latch
- Mechanical latch

Within ECE-AIOS,

Digital Electronics receives higher priority unless context suggests otherwise.

---

# Constraint Handling

Users may provide explicit constraints.

Examples

```
Explain in 5 minutes.

No mathematics.

Interview level.

Use tables only.

Generate handwritten notes.

One-page summary.
```

The Router records these constraints before Engine execution begins.

Constraints influence execution but should never compromise technical correctness.

---

# Output Selection

After Engine planning, the Router selects the most appropriate Output Module.

Examples

| Intent | Default Output |
|---------|----------------|
| Learning | Engineering Explanation |
| Revision | Revision Notes |
| Interview | Interview Session |
| Project | Project Documentation |
| Debugging | Debug Report |
| Presentation | Presentation Notes |
| Comparison | Comparison Table |

The Output Module determines presentation style, not engineering content.

---

# Router Design Objective

The Router should minimize unnecessary processing while maximizing engineering quality.

Correct routing is considered more valuable than generating longer responses.

---

# End of Part 4

Continue with Part 5.
---

# Router Rule Engine

The Router applies a deterministic rule engine before execution.

Every request is evaluated against a set of routing rules.

Each rule consists of:

```
Condition

↓

Evaluation

↓

Decision

↓

Action
```

Rules are evaluated from highest priority to lowest priority.

The first applicable rule may influence or terminate further evaluation depending on its type.

---

# Routing Rule Categories

The Router evaluates rules in the following order.

## Category 1

Safety Rules

Purpose

Prevent unsafe, illegal or technically misleading execution.

Highest Priority.

---

## Category 2

Explicit User Rules

Examples

```
Use @Notes only.

Do not include mathematics.

Interview mode.

Generate handwritten notes.
```

Explicit user instructions override default Router behavior unless they conflict with safety requirements.

---

## Category 3

Profile Rules

Profiles may activate predefined Skills and preferred execution pipelines.

Example

```
@SemesterExam

↓

Revision Engine

↓

Quiz Engine

↓

Flashcards
```

---

## Category 4

Skill Rules

Determine:

- compatible Skills
- conflicting Skills
- execution priority
- supporting Skills

---

## Category 5

Subject Rules

Determine subject-specific execution requirements.

Example

```
RTL

↓

Diagram Engine recommended
```

Example

```
Signals and Systems

↓

Mathematics recommended
```

---

## Category 6

Output Rules

Determine the most appropriate Output Module.

Examples

Engineering Notes

Revision Sheet

Presentation

Interview Session

Project Documentation

---

# Router Knowledge Sources

The Router itself should not contain engineering knowledge.

Instead, it consults structured information from:

- Subject Modules
- Skill Specifications
- Profile Specifications
- Engine Specifications
- Output Specifications

The Router makes decisions.

It does not teach engineering concepts.

---

# Router Optimization Goals

The Router optimizes for:

1. Correct execution.

2. Minimal Engine usage.

3. Maximum engineering usefulness.

4. Low redundancy.

5. Predictable behavior.

6. High maintainability.

Optimization should never reduce engineering correctness.

---

# Router Failure Handling

If the Router cannot confidently determine an execution plan, it should enter a recovery process.

Recovery Steps

```
Detect Failure

↓

Identify Missing Information

↓

Attempt Context Recovery

↓

Evaluate Alternatives

↓

Request Clarification (if required)

↓

Resume Routing
```

Clarification should be the final option rather than the first.

---

# Router Logging

For debugging and future implementations, the Router may internally maintain an execution log.

Example

```
Request Received

↓

Intent Detected

↓

Subject Identified

↓

Difficulty Estimated

↓

Profile Selected

↓

Skills Selected

↓

Engine Pipeline Generated

↓

Execution Started

↓

Execution Completed
```

These logs are implementation details and are normally hidden from the user.

---

# Router Quality Metrics

The Router should be evaluated using objective metrics.

Examples

Classification Accuracy

Skill Recommendation Accuracy

Subject Detection Accuracy

Profile Detection Accuracy

Conflict Resolution Accuracy

Execution Plan Consistency

Clarification Frequency

Routing Latency

Future implementations may introduce additional metrics while preserving compatibility with this RFC.

---

# Router Design Principles

The Router should always strive to:

✓ Make the smallest number of decisions necessary.

✓ Avoid unnecessary clarification.

✓ Preserve conversation continuity.

✓ Respect explicit user instructions.

✓ Produce deterministic execution plans.

✓ Keep Engine pipelines simple.

A simpler execution plan is preferable when it achieves equivalent engineering quality.

---

# End of Part 5

Continue with Part 6.
---

# Router Approval Checklist

Before a Router implementation is considered compliant with ECE-AIOS, it shall satisfy the following requirements.

## Functional Requirements

✓ Detect user intent.

✓ Detect engineering subject.

✓ Estimate difficulty.

✓ Recommend appropriate Skills.

✓ Detect applicable Profiles.

✓ Select required Engines.

✓ Build a valid execution plan.

✓ Select an Output Module.

✓ Handle conflicts correctly.

✓ Handle ambiguity appropriately.

---

## Quality Requirements

✓ Deterministic behavior.

✓ Platform independence.

✓ Minimal unnecessary clarification.

✓ Minimal Engine usage.

✓ Consistent execution planning.

✓ Proper confidence estimation.

✓ Graceful failure handling.

✓ Compliance with RFC-000, RFC-001 and RFC-002.

---

## Documentation Requirements

✓ Purpose documented.

✓ Routing algorithm documented.

✓ Input contract documented.

✓ Output contract documented.

✓ Rule hierarchy documented.

✓ Conflict resolution documented.

✓ Failure recovery documented.

✓ Examples provided.

✓ Revision history included.

---

# Example Routing Scenarios

## Scenario 1 — Learning

User

```
Explain CMOS Inverter.
```

Execution Plan

```
Intent

Learning

↓

Subject

Digital Electronics

↓

Skills

@Explain

↓

Engines

Teaching Engine

Verification Engine

Output Engine

↓

Output

Engineering Explanation
```

---

## Scenario 2 — Notes

User

```
Create handwritten notes on Flip-Flops.
```

Execution Plan

```
Intent

Documentation

↓

Skills

@Notes

@Diagram

↓

Engines

Teaching Engine

Diagram Engine

Documentation Engine

Verification Engine

Output Engine

↓

Output

Engineering Notes
```

---

## Scenario 3 — Interview

User

```
Prepare me for an RTL interview.
```

Execution Plan

```
Intent

Interview Preparation

↓

Subject

RTL Design

↓

Profile

@Placement

↓

Skills

@Interview

@Revision

↓

Engines

Interview Engine

Teaching Engine

Verification Engine

Output Engine
```

---

## Scenario 4 — Project

User

```
Design a UART in Verilog.
```

Execution Plan

```
Intent

Project Development

↓

Subject

RTL Design

↓

Skills

@Project

@Diagram

↓

Engines

Project Engine

Diagram Engine

Verification Engine

Output Engine
```

---

# Relationship to Other RFCs

RFC-003 defines **how ECE-AIOS decides what to do before execution begins.**

It relies on:

RFC-000

Design Philosophy

---

RFC-001

Skill System

---

RFC-002

Engine System

---

It provides execution plans for:

RFC-004

Teaching Engine

---

RFC-005

Verification Engine

---

RFC-006

Diagram Engine

---

RFC-007

Note Engine

---

RFC-008

Profile System

---

RFC-009

Output System

---

# Summary

The Router Engine is the central coordinator of ECE-AIOS.

Its responsibilities are to:

- Understand the user's objective.
- Interpret engineering context.
- Recommend the correct Skills.
- Select the required Engines.
- Resolve conflicts.
- Produce deterministic execution plans.

The Router never performs engineering work itself.

Instead, it ensures that the right work is performed by the right Engine at the right time.

This separation enables modularity, scalability and consistent engineering quality across all supported platforms.

---

# Revision History

## Version 1.0.0

Initial release of the Router Engine specification.

---

# End of RFC-003