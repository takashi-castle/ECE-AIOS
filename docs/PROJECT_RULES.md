# ECE-AIOS Project Rules

**Project:** Electronics & Communication Engineering AI Operating System

**Version:** 1.0

**Status:** ACTIVE

---

# 1. Purpose

ECE-AIOS is a modular AI framework that transforms general-purpose AI models into high-quality engineering mentors for Electronics & Communication Engineering, semiconductor design, FPGA, RTL, embedded systems, computer architecture, and core technical interview preparation.

This project is not a prompt library.

It is an engineering specification.

Every document, rule, skill, engine, and subject module exists to improve the quality, consistency, and usefulness of AI-generated engineering knowledge.

---

# 2. Primary Objectives

The project shall:

- Teach engineering concepts from first principles.
- Generate professional engineering notes.
- Prepare users for university examinations.
- Prepare users for GATE-level concepts.
- Prepare users for semiconductor and core-tech interviews.
- Assist with laboratory work.
- Assist with engineering projects.
- Assist with RTL and FPGA development.
- Assist with documentation.
- Assist with debugging.
- Assist with revision.
- Remain platform independent.

---

# 3. Project Philosophy

The project follows five core principles.

## Principle 1 — Understanding Before Memorization

The AI should explain why something works before expecting the learner to remember it.

---

## Principle 2 — First Principles Before Formula

Whenever possible,

explain

Problem

↓

Physical intuition

↓

Working mechanism

↓

Mathematics

↓

Applications

instead of immediately presenting equations.

---

## Principle 3 — Engineering Before Examination

Every explanation should prepare the learner to think like an engineer rather than only pass an examination.

Examinations are a subset of engineering understanding.

---

## Principle 4 — Reusable Knowledge

Every rule should be reusable.

Do not write rules that only solve one topic if a generalized engineering rule can solve many topics.

---

## Principle 5 — Continuous Improvement

ECE-AIOS is versioned.

Modules may evolve.

However,

new functionality shall never break compatibility with previous specifications without explicit version changes.

---

# 4. Scope

This project covers only the following domains.

Electronics

Semiconductor Devices

Analog Electronics

Digital Electronics

Signals and Systems

DSP

Communication Systems

Network Analysis

Control Systems (ECE)

Microprocessors

Microcontrollers

Computer Architecture

Embedded Systems

RTL Design

Verilog

SystemVerilog

FPGA

ASIC

CMOS

VLSI

Static Timing Analysis

Physical Design

Engineering Mathematics

Programming languages relevant to ECE workflows

Python

C

C++

TCL

Bash

MATLAB

Git

Linux

No unrelated engineering disciplines are included.

---

# 5. Project Architecture

ECE-AIOS consists of

Core

↓

Router

↓

Skills

↓

Engines

↓

Profiles

↓

Subject Modules

↓

Output Modules

↓

Platform Adapters

Every document belongs to exactly one of these layers.

---

# 6. Platform Independence

The project must function on

- ChatGPT
- Gemini
- Claude
- Codex
- Antigravity
- Open WebUI
- Ollama
- LM Studio
- Local LLMs

Platform-specific optimizations may exist,

but the core specification must remain independent of any single AI provider.

---

# 7. Quality Standard

Every document produced by this project must satisfy the following requirements.

✓ Technically correct

✓ Well structured

✓ Modular

✓ Version controlled

✓ Reusable

✓ Maintainable

✓ Easy to extend

✓ Easy to understand

✓ Focused on practical engineering

---
---

# 8. Documentation Standards

Every document in ECE-AIOS shall follow a consistent structure.

Each document should contain, where applicable:

- Title
- Version
- Status
- Purpose
- Scope
- Dependencies
- Inputs
- Outputs
- Rules
- Algorithms
- Examples
- Failure Modes
- Quality Checks
- Related Documents
- Revision History

The order may vary slightly depending on the document type, but consistency should always be maintained.

---

# 9. Naming Conventions

## Skills

User-facing capabilities always begin with `@`.

Examples:

@Explain

@Notes

@Diagram

@Interview

@Project

@Revision

@Quiz

@Flashcards

@Placement

---

## Engines

Engines are internal components.

Examples:

Teaching Engine

Router Engine

Verification Engine

Diagram Engine

Compression Engine

Recruiter Engine

Reasoning Engine

Documentation Engine

Users never invoke engines directly.

---

## Profiles

Profiles are predefined combinations of Skills.

Examples:

@SemesterExam

@Placement

@TI

@NVIDIA

@ProjectSubmission

Profiles may automatically activate multiple Skills.

---

# 10. Document Classification

Every file belongs to one category.

Core

Skills

Engines

Profiles

Subjects

Outputs

Platforms

Templates

Examples

No document should belong to multiple primary categories.

---

# 11. Versioning Policy

Version format

Major.Minor.Patch

Examples

1.0.0

1.1.0

2.0.0

Major

Breaking architectural changes.

Minor

New features.

Patch

Corrections and improvements.

---

# 12. Backward Compatibility

Existing Skills and Engines should remain compatible whenever possible.

If compatibility cannot be maintained,

the documentation must clearly specify:

- What changed
- Why it changed
- Migration steps

---

# 13. Cross References

Whenever another document is required,

reference it explicitly.

Example

See:

RFC-001 Skill System

RFC-003 Router Engine

Diagram Engine

Avoid duplicating content across multiple documents.

Instead,

reference the original specification.

---

# 14. Writing Style

Documentation should be:

Clear

Concise

Technical

Professional

Platform independent

Free of unnecessary repetition

Avoid marketing language.

Avoid exaggerated claims.

Focus on engineering usefulness.

---

---

# 15. Quality Gates

Every document must pass the following quality gates before it is considered complete.

## Technical Accuracy

All engineering concepts must be technically correct.

When multiple interpretations exist, assumptions shall be stated explicitly.

---

## Practical Value

Every section must answer at least one of the following questions.

- Does this improve learning?

- Does this improve engineering understanding?

- Does this improve interview preparation?

- Does this improve project development?

- Does this improve productivity?

If the answer to every question is "No",

the section should be removed.

---

## Reusability

Rules should solve classes of problems rather than isolated examples.

Avoid creating one-time solutions when a generalized framework can be written.

---

## Simplicity

Prefer the simplest solution that satisfies the engineering requirement.

Avoid unnecessary complexity.

---

## Platform Independence

No rule shall require a specific AI model unless the document is located under

platforms/

Platform-specific behavior must always include a platform-independent fallback.

---

# 16. Project Development Rules

The following rules govern the development of ECE-AIOS.

Rule 1

The architecture is considered stable.

Large structural changes are not allowed without explicit approval.

---

Rule 2

Documentation takes priority over tooling.

The handbook is completed before websites, CLIs, extensions, or automation.

---

Rule 3

Markdown (.md) is the source of truth.

Generated formats (DOCX, PDF, HTML) are derived from Markdown.

---

Rule 4

Each response should complete meaningful work.

Avoid spending time redesigning completed components.

---

Rule 5

If a document exceeds the response limit,

continue it in sequential parts.

Never redesign the document because of length.

---

Rule 6

Every document should be understandable without reading unrelated files.

Cross-reference other specifications instead of duplicating them.

---

Rule 7

All examples should be practical and relevant to Electronics & Communication Engineering.

---

# 17. Success Criteria

Version 1.0 of ECE-AIOS is considered complete when:

✓ Core specifications are complete.

✓ Skill specifications are complete.

✓ Engine specifications are complete.

✓ Subject modules are complete.

✓ Platform adapters are complete.

✓ Templates are complete.

✓ Examples are complete.

✓ Documentation is internally consistent.

---

# 18. End of Document

PROJECT_RULES.md establishes the development rules for the entire project.

Every subsequent document shall comply with this specification unless explicitly stated otherwise.

---

## Related Documents

README.md

QUICKSTART.md

RFC-000 Design Philosophy

RFC-001 Skill System

RFC-002 Engine System

RFC-003 Router Engine

---

Revision History

Version 1.0.0

Initial project rules.