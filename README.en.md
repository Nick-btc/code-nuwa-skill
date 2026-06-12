# code-nuwa-skill

code-nuwa-skill is a meta-skill for learning from real software projects and turning those lessons into new, reusable, self-evolving Codex Skill packages.

It does not merely summarize a codebase or output a loose prompt. It studies project evidence, extracts technology-independent software engineering judgment, writes that judgment into a generated `SKILL.md`, and creates a ready-to-install skill directory for future agents to use when designing, coding, reviewing, fixing, or reflecting on similar problems.

Inspired by [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill).

## Highlights

- **Learns from real projects**
  - Uses source structure, project goals, architecture notes, incident reviews, issue records, tests, and team feedback as evidence.
  - Focuses on actual successes, failures, and high-risk scenarios instead of generic best practices.

- **Distills transferable engineering judgment**
  - Converts concrete implementation choices into reusable principles.
  - Removes language, framework, library, vendor, platform, and operating-system details.
  - Produces lessons that can transfer across stacks, team sizes, domains, and runtime environments.

- **Creates complete Skill packages**
  - Generates a standard skill directory instead of stopping at prompt text.
  - Writes the generated guidance into `SKILL.md`.
  - Adds optional discovery metadata through `agents/openai.yaml`.
  - Adds references only when future use needs durable project evidence.

- **Built-in self-evolution**
  - Generated Skills include `/log_error` and `/suggest_upgrade` protocols.
  - When advice fails, boundaries are unclear, or new lessons appear, the Skill can record the issue, analyze the cause, and produce an upgraded version.
  - Version numbers and changelogs make the learning process explicit and traceable.

- **Built for retrospectives and knowledge capture**
  - Useful after feature delivery, incident recovery, prototype validation, refactoring, or long-term maintenance work.
  - Helps teams turn hard-won experience into reusable working memory.

## What It Generates

The skill creates a package like this:

```text
[generated-skill-name]/
  SKILL.md
  agents/openai.yaml
  references/        # optional
```

The generated `SKILL.md` follows a structure like this:

```markdown
---
name: [project-derived-skill-name]
description: [When to use this generated skill.]
---

# [Project-derived skill name]

## Purpose

## Core Lessons
1. **Lesson Name**
   - Rule: ...
   - Applicable scenarios: ...
   - Anti-pattern: ...

## Usage Guidance

## Self-Evolution Mechanism
- `/log_error`
- `/suggest_upgrade`
- Upgrade flow
- Version management
```

## Project Structure

```text
code-nuwa-skill/
  SKILL.md             # Core meta-skill instructions
  agents/openai.yaml   # Metadata for skill discovery and display
```

## Installation

Copy the `code-nuwa-skill/` directory into your local Codex Skills directory:

```text
~/.codex/skills/code-nuwa-skill/
```

On Windows, this is usually:

```text
C:\Users\<your-username>\.codex\skills\code-nuwa-skill\
```

After installation, the directory should look like this:

```text
~/.codex/skills/code-nuwa-skill/
  SKILL.md
  agents/openai.yaml
```

Restart or refresh your Codex session, then invoke the skill with `$code-nuwa-skill`.

## Usage

Invoke it with:

```text
Use $code-nuwa-skill to learn this project and generate a reusable evolving Skill package.
```

Then provide project context such as source code, design notes, failure retrospectives, commit history, issue records, or a short project review.

By default, the skill should create a physical skill folder. If you only want the generated prompt text, explicitly ask for prompt-only output.

## When To Use It

Use this project when you want to:

- Create a reusable Codex Skill from a software project.
- Convert a project retrospective into executable guidance for future development.
- Preserve lessons from incidents, rewrites, prototypes, or long-term maintenance.
- Build a self-evolving skill that records failed advice and continuously improves.

## Validation

The expected generated output is a standard skill package containing at least `SKILL.md` and optional discovery metadata.
