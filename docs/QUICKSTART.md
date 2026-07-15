# QUICKSTART

**Electronics & Communication Engineering AI Operating System**

---

Version: 1.0.0

Status: Active Development

Document Type: User Guide

Audience:
All ECE-AIOS users

---

# Purpose

This document explains how to start using ECE-AIOS with any supported AI platform.

It assumes that the ECE-AIOS documentation has already been loaded into the chosen platform through its preferred mechanism (Project, Knowledge Base, Workspace, Repository, or equivalent).

The usage model remains the same regardless of platform.

---

# The Three Core Concepts

Every interaction with ECE-AIOS is based on three concepts.

```
Question

↓

Skill

↓

Answer
```

The user asks a normal engineering question.

ECE-AIOS recommends the best Skill.

The selected Skill produces the desired output.

---

# Step 1 — Ask Naturally

Users do not need to learn a special language.

Example questions

```
Explain MOSFET.

How does setup time affect flip-flops?

Design a UART in Verilog.

Create revision notes for Op-Amps.

Why does metastability occur?

Compare SRAM and DRAM.
```

Normal English is sufficient.

---

# Step 2 — Skill Recommendation

ECE-AIOS analyzes the request automatically.

Example

```
Question

Explain CMOS Inverter.
```

Recommended Skills

```
★★★★★ @Explain

★★★★★ @Notes

★★★★☆ @Diagram

★★★★☆ @Interview

★★★☆☆ @Revision
```

The recommendation is based on the detected engineering task.

---

# Step 3 — Select a Skill

Users activate the desired behavior by typing the Skill name.

Example

```
@Notes
```

or

```
@Interview
```

or

```
@Diagram
```

Skills are intentionally short so they are easy to remember.

---

# Combining Skills

Multiple Skills may be activated together.

Example

```
@Notes

@Diagram
```

or

```
@Project

@Interview
```

The Router resolves compatible combinations automatically.

---

# Skill Aliases

ECE-AIOS supports short aliases for frequently used Skills.

| Full Skill | Alias |
|------------|-------|
| @Explain | @e |
| @Notes | @n |
| @Diagram | @d |
| @Interview | @i |
| @Project | @p |
| @Revision | @r |
| @Quiz | @q |
| @Flashcards | @f |
| @Debug | @dbg |

Aliases exist for speed only.

The full Skill names remain the official specification.

---

# End of Part 1

Continue with Part 2.
---

# Choosing the Right Skill

The following table provides general guidance for selecting the appropriate Skill.

| Goal | Recommended Skill |
|------|-------------------|
| Learn a new concept | @Explain |
| Create structured notes | @Notes |
| Visualize a concept | @Diagram |
| Prepare for interviews | @Interview |
| Build a project | @Project |
| Debug code or circuits | @Debug |
| Quick revision | @Revision |
| Practice MCQs | @Quiz |
| Active recall | @Flashcards |
| Placement preparation | @Placement |

If multiple Skills are suitable, ECE-AIOS recommends them in order of relevance.

---

# Typical Workflows

## Learning a New Topic

User

```
Explain FinFET.
```

Recommended Skill

```
@Explain
```

Expected Output

- First-principles explanation
- Physical intuition
- Engineering reasoning
- Practical applications
- Common misconceptions

---

## Preparing Notes

User

```
Create notes on CMOS.
```

Recommended Skill

```
@Notes
```

Expected Output

- Structured notes
- Key concepts
- Tables
- Equations
- Revision summary
- Interview highlights

---

## Interview Preparation

User

```
Ask me questions on Flip-Flops.
```

Recommended Skill

```
@Interview
```

Expected Output

- Progressive interview questions
- Follow-up questions
- Expected answers
- Common mistakes
- Recruiter insights

---

## Project Development

User

```
Build a UART in Verilog.
```

Recommended Skill

```
@Project
```

Expected Output

- Requirements
- Design approach
- RTL implementation
- Testbench guidance
- Verification strategy
- Improvement suggestions

---

## Debugging

User

```
This Verilog module is failing simulation.
```

Recommended Skill

```
@Debug
```

Expected Output

- Root cause analysis
- Possible fixes
- Verification steps
- Best practices
- Preventive recommendations

---

# Skill Recommendation Rules

ECE-AIOS follows these principles when recommending Skills.

1. Recommend the minimum number of Skills needed.

2. Prefer a single Skill when it satisfies the request.

3. Recommend combinations only when they provide clear additional value.

4. Rank recommendations by usefulness.

5. Explain recommendations only when the reason is not obvious.

---

# User Interaction Philosophy

The user should focus on engineering problems.

ECE-AIOS should handle:

- Skill selection
- Internal routing
- Engine activation
- Output formatting

This minimizes the amount of system knowledge required from the user.

---

# End of Part 2

Continue with Part 3.
---

# Skill Chaining

Complex engineering tasks often require multiple capabilities.

ECE-AIOS allows multiple Skills to work together.

Example

```
@Project

@Diagram
```

Purpose

- Design the project
- Generate supporting diagrams

---

Example

```
@Notes

@Revision
```

Purpose

- Produce detailed notes
- Generate a compact revision sheet

---

Example

```
@Interview

@Debug
```

Purpose

- Ask interview questions
- Analyze incorrect answers
- Explain improvements

---

## Skill Chaining Rules

1. The first Skill determines the primary objective.

2. Additional Skills enhance the output.

3. Conflicting Skills should not execute simultaneously.

4. The Router resolves execution order automatically.

---

# Profiles

Profiles activate multiple Skills for common engineering workflows.

Users select a Profile instead of manually combining Skills.

Example

```
@SemesterExam
```

Automatically activates

```
@Notes

@Revision

@Quiz

@Flashcards
```

---

Example

```
@Placement
```

Automatically activates

```
@Interview

@Explain

@Notes

@Revision
```

---

Example

```
@ProjectSubmission
```

Automatically activates

```
@Project

@Diagram

@Debug

@Notes
```

---

# How the Router Thinks

The Router analyzes every request before selecting Skills.

Example

```
Question

Explain the working of a D Flip-Flop.
```

Internal Classification

```
Subject

Digital Electronics

Intent

Learning

Difficulty

Beginner

Preferred Output

Explanation
```

Recommended Skills

```
★★★★★ @Explain

★★★★★ @Notes

★★★★☆ @Diagram

★★★☆☆ @Revision
```

The Router performs this process automatically.

Users do not need to manually classify requests.

---

# Engineering Workflow Examples

## Example 1

```
Explain CMOS.
```

Recommended Skill

```
@Explain
```

---

## Example 2

```
Create handwritten notes for CMOS.
```

Recommended Skills

```
@Notes

@Diagram
```

---

## Example 3

```
Design a traffic light controller in Verilog.
```

Recommended Skills

```
@Project

@Diagram
```

---

## Example 4

```
Test my RTL interview skills.
```

Recommended Skill

```
@Interview
```

---

## Example 5

```
I have my Digital Electronics exam tomorrow.
```

Recommended Profile

```
@SemesterExam
```

---

# Good Practices

✔ Ask normal engineering questions.

✔ Allow the Router to recommend Skills.

✔ Use Profiles for common workflows.

✔ Combine Skills only when necessary.

✔ Keep conversations focused on one engineering task whenever possible.

---

# Common Mistakes

❌ Activating many Skills without a clear objective.

❌ Combining unrelated engineering tasks in a single request.

❌ Expecting one response to cover an entire textbook.

❌ Ignoring recommended Skills when they better match the request.

---

# End of Part 3

Continue with Part 4.
---

# Platform Usage

ECE-AIOS is designed to be platform independent.

The same Skills, Profiles, and engineering workflow should remain consistent regardless of the AI model being used.

The table below summarizes the recommended usage pattern.

| Platform | Recommended Setup |
|----------|-------------------|
| ChatGPT | Project with uploaded documentation |
| Gemini | Gem with uploaded knowledge |
| Claude | Project with uploaded documentation |
| Codex | Open repository/workspace containing ECE-AIOS |
| Open WebUI | Load Markdown documentation into knowledge base |
| Ollama | Use with local RAG or document loading |
| LM Studio | Load Markdown files as context when needed |

Platform-specific features should improve convenience but must never change the engineering specification.

---

# Updating ECE-AIOS

When new versions are released:

1. Update the Markdown source.
2. Review cross references.
3. Update affected RFC documents.
4. Regenerate derived outputs (DOCX/PDF if required).
5. Update CHANGELOG.md.

Always treat the Markdown documentation as the source of truth.

---

# Troubleshooting

## The AI ignores Skills

Possible causes

- Documentation not loaded.
- Conversation lost context.
- Platform limitations.

Recommended action

- Reload the documentation.
- Start a new conversation.
- Restate the engineering question.

---

## Skill recommendations seem incorrect

Possible causes

- Ambiguous question.
- Multiple engineering domains involved.

Recommended action

Provide additional context.

Example

Instead of

```
Explain timing.
```

Use

```
Explain setup time in synchronous digital circuits.
```

---

## Responses are too short

Recommended Skills

```
@Explain

or

@Notes
```

These Skills prioritize depth over brevity.

---

## Responses are too detailed

Recommended Skills

```
@Revision

or

@Flashcards
```

These Skills prioritize concise output.

---

# Best Practices

✔ Ask one engineering problem at a time.

✔ Accept the Router's recommended Skills unless you have a specific reason not to.

✔ Prefer Profiles for recurring workflows.

✔ Keep long projects in a dedicated AI Project or workspace.

✔ Update to the latest ECE-AIOS release when available.

---

# Related Documents

PROJECT_RULES.md

README.md

RFC-000 Design Philosophy

RFC-001 Skill System

RFC-002 Engine System

RFC-003 Router Engine

---

# Revision History

## Version 1.0.0

Initial Quick Start guide.

---

# End of QUICKSTART