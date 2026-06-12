---
name: code-nuwa-skill
description: Learn a software project, postmortem, architecture note, codebase, or development history and distill technology-independent software development lessons into a new reusable, self-evolving Codex Skill package. Use when the user asks to extract experience from a project, create a skill from a project, turn retrospectives into reusable engineering guidance, or generate an evolving skill that can learn from future errors.
---

# code-nuwa-skill

## Overview

Use this skill to study a project and generate a new, installable Codex Skill package that captures transferable software development judgment without naming specific languages, frameworks, libraries, vendors, operating systems, or implementation technologies.

The final output is a standard skill directory, not only a prompt. Use the generated Skill prompt as the content of the new skill's `SKILL.md`, and include optional metadata or references only when they help future use.

## Workflow

### 1. Build the Project Picture

First gather concrete evidence. Prefer user-provided project background, source files, architecture notes, incident reviews, commit history, issue records, tests, configuration, and team feedback.

If a workspace is available, inspect the project structure before asking broad questions. Look for:

- The project goal and the user journeys or failure cases that mattered most.
- Boundaries between parts of the system and how responsibilities were divided.
- Places where change was easy versus places where change repeatedly caused damage.
- Error handling, state transitions, recovery paths, versioning, and operational feedback loops.
- Tests, examples, scripts, or review notes that reveal expected behavior.

Ask only for missing information that materially affects the abstraction. Use these questions when needed:

- What was the project's core goal, and which abnormal or high-risk scenarios were critical?
- What were the 2-3 most painful development problems?
- Which decisions later proved especially effective or especially wrong?
- If the project were rewritten, which three practices should be kept and which three should change?
- Are there incident notes, review comments, or repeated bug patterns that should influence the lessons?

### 2. Separate Facts From Lessons

Translate project-specific implementation choices into technology-independent rules. Preserve the lesson, discard the tool.

Examples of abstraction:

| Project fact | Reusable rule |
| --- | --- |
| A fast temporary store was used with expiration | Give costly derived results a clear freshness window and invalidation policy. |
| Shared shapes were used between boundaries | Define explicit contracts between parts and keep dependencies as small as possible. |
| State changes were applied through ordered change records | Make important state changes versioned, reviewable, and reversible where feasible. |
| Work ran on a daily schedule | Match processing cadence to the real freshness needs of users and downstream decisions. |

When abstracting, use this test: the rule should still make sense for a different team, domain, runtime, storage model, interface style, and delivery process.

### 3. Extract Transferable Principles

Generate at least 3 principles. Each principle must include:

- A short name.
- A rule stated as an imperative.
- Applicable scenarios.
- An anti-pattern based on a failure, risk, or near-miss observed in the project.

Prefer lessons about structure, boundaries, feedback loops, reversibility, state ownership, validation, observability, change management, user-risk alignment, and operational recovery. Avoid lessons that merely say to use a particular tool or syntax.

### 4. Enforce Technology Neutrality

Before writing the generated skill body, remove:

- Programming languages, frameworks, libraries, vendors, platforms, or operating system names.
- File extensions, package names, command names, and protocol-specific advice unless required for Codex skill packaging metadata.
- Advice that only works for one implementation style.

Replace concrete technical terms with conceptual equivalents:

- "Framework state tool" -> "local decision state".
- "Database migration" -> "versioned state transition".
- "Queue" -> "durable handoff between independent work steps".
- "Cache" -> "temporary copy of expensive or slow-to-obtain knowledge".
- "API contract" -> "boundary agreement between independent parts".

### 5. Generate the Skill Prompt Body

Create the content for the new skill's `SKILL.md` in this structure:

```markdown
---
name: [project-derived-skill-name]
description: [One concise sentence describing when to use this skill.]
---

# [Project-derived skill name]

## Purpose

[One short paragraph explaining the reusable judgment captured by the skill.]

## Core Lessons

1. **[Lesson name]**
   - Rule: [...]
   - Applicable scenarios: [...]
   - Anti-pattern: [...]

2. **[Lesson name]**
   - Rule: [...]
   - Applicable scenarios: [...]
   - Anti-pattern: [...]

3. **[Lesson name]**
   - Rule: [...]
   - Applicable scenarios: [...]
   - Anti-pattern: [...]

## Usage Guidance

- When developing new code, adjusting structure, fixing defects, or reviewing a proposal, actively check whether the lessons above apply.
- If project context is insufficient, ask no more than 5 questions that would materially change the judgment; if enough evidence exists, proceed directly.
- Do not apply this skill mechanically to every situation; first verify that the current scenario matches the relevant applicable scenarios.
- After significant code or design output, provide one matched lesson and one potential risk reminder.

## Self-Evolution Mechanism

### Error Logging Protocol

When the user finds that this skill's advice caused a problem, or encounters new lessons not covered by this skill, the user may trigger:

- `/log_error`: Record the scenario, expected behavior, actual result, and why the current skill guidance was insufficient.
- `/suggest_upgrade`: Provide a new lesson, boundary correction, or anti-pattern to consider.

### Upgrade Flow

1. Analyze whether the new evidence conflicts with existing lessons, reveals an overly broad applicable scenario, exposes a missing anti-pattern, or adds a new lesson.
2. Produce an upgraded version of the complete skill; keep still-valid lessons, narrow invalid boundaries, and add new rules when justified.
3. Update the version and changelog so the evolution remains traceable.

### Version Management

- Start at v1.0 for the first generated skill.
- Increment the version on each upgrade.
- Maintain a changelog that explains which lessons were added, revised, narrowed, or removed.
```

Add more than 3 principles when the project evidence supports it. Keep each principle concise enough to be remembered during real development.

### 6. Materialize the Skill Package

Create a standard skill directory by default. Do not stop after showing the prompt unless the user explicitly asks for prompt-only output.

The generated package should use this structure:

```text
[skill-name]/
  SKILL.md
  agents/openai.yaml
  references/        # optional, only when future use needs supporting evidence
```

Write the generated Skill prompt body into `[skill-name]/SKILL.md`.

Create `agents/openai.yaml` with concise discovery metadata:

```yaml
interface:
  display_name: "[skill display name]"
  short_description: "[Short use-case summary.]"
  default_prompt: "Use $[skill-name] to [intended use]."
```

Only create `references/` when there is durable project evidence that future users should inspect. Keep sensitive, temporary, or overly project-specific material out of the generated skill unless the user explicitly asks to preserve it.

### 7. Report the Result

After creating the package, report:

- The generated skill directory path.
- The main lessons captured, briefly.
- Any assumptions made because project evidence was incomplete.
- Any validation or checks performed.

## Quality Checklist

Before finalizing, verify:

- A physical skill directory exists.
- The generated directory contains `SKILL.md`.
- The generated `SKILL.md` has valid frontmatter with `name` and `description`.
- At least 3 principles are present.
- Every principle includes a rule, applicable scenario, and anti-pattern.
- The anti-patterns are grounded in observed project risks, not generic warnings.
- The generated skill body avoids specific programming languages, frameworks, libraries, vendors, operating systems, packages, commands, and file extensions except for required Codex skill packaging names.
- The self-evolution mechanism is included enough for future users to log errors and request upgrades.
- Any optional metadata or references help future use and do not bloat the skill.

If the user explicitly asks for prompt-only output, provide the generated `SKILL.md` content and clearly say that no skill package was created.
