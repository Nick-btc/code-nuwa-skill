---
name: code-nuwa-skill
description: Learn a software project, postmortem, architecture note, codebase, or development history and distill technology-independent software development lessons into a new reusable, self-evolving Skill prompt. Use when the user asks to extract experience from a project, create a skill from a project, turn retrospectives into reusable engineering guidance, or generate an evolving skill that can learn from future errors.
---

# code-nuwa-skill

## Overview

Use this skill to study a project and generate a new Skill that captures transferable software development judgment without naming specific languages, frameworks, libraries, vendors, operating systems, or implementation technologies.

The output is a complete Skill prompt, not merely a summary. It must include reusable principles, applicable scenarios, anti-patterns, usage guidance, and a self-evolution protocol.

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

Before final output, remove:

- Programming languages, frameworks, libraries, vendors, platforms, or operating system names.
- File extensions, package names, command names, and protocol-specific advice unless the user explicitly asks for an installable skill that must contain local packaging metadata.
- Advice that only works for one implementation style.

Replace concrete technical terms with conceptual equivalents:

- "Framework state tool" -> "local decision state".
- "Database migration" -> "versioned state transition".
- "Queue" -> "durable handoff between independent work steps".
- "Cache" -> "temporary copy of expensive or slow-to-obtain knowledge".
- "API contract" -> "boundary agreement between independent parts".

### 5. Produce the New Skill Prompt

Output a complete prompt in this exact structure:

```markdown
# Skill 名称：[Project-derived skill name]
# 版本：v1.0
# 更新日志
- v1.0：从项目事实中提炼首版可迁移经验。

## 核心经验（与技术无关）
1. **[经验名称]**
   - 规则：……
   - 适用场景：……
   - 反模式：……
2. **[经验名称]**
   - 规则：……
   - 适用场景：……
   - 反模式：……
3. **[经验名称]**
   - 规则：……
   - 适用场景：……
   - 反模式：……

## 使用指引
- 当你开发新代码、调整结构、修复缺陷或评审方案时，应主动检查上述规则是否被违反。
- 每次输出代码或方案后，提供一条“本次符合的经验”和一条“潜在风险提醒”。
- 如果项目上下文不足，先提出不超过 5 个会改变判断的问题；若已有足够证据，则直接给出建议。
- 不要把本 Skill 的经验机械套用到所有场景；先判断当前场景是否满足对应“适用场景”。

## 自我进化机制（必须保留）
### 错误记录协议
当用户发现该 Skill 给出的建议导致问题，或遇到本 Skill 未覆盖的新经验时，用户可触发以下命令：
- `/log_error`：记录错误场景、期望行为、实际结果。
- `/suggest_upgrade`：提供新的经验或修正。

### 升级流程
1. 收到错误记录后，分析根本原因是否与现有经验冲突、适用场景过宽、反模式遗漏或经验缺失有关。
2. 生成升级后的 Skill 版本；保留仍然有效的原经验，修订失效经验的适用边界，并添加新规则。
3. 输出完整的、更新后的 Skill Prompt，用户可替换旧版使用。

### 版本管理
- 每次升级需变更版本号（v1.0 → v1.1 → …）。
- 每次升级需在 Skill 开头记录更新日志。
- 更新日志需说明新增、修订或收窄了哪些经验。
```

Add more than 3 principles when the project evidence supports it. Keep each principle concise enough to be remembered during real development.

## Quality Checklist

Before finalizing, verify:

- The generated Skill contains no specific programming language, framework, library, vendor, operating system, package, command, or file-extension dependency.
- At least 3 principles are present.
- Every principle includes a rule, applicable scenario, and anti-pattern.
- The anti-patterns are grounded in observed project risks, not generic warnings.
- The self-evolution mechanism is included exactly enough for future users to log errors and request upgrades.
- The output is a Skill prompt the user can directly reuse.

If the user asks for a physical skill folder instead of a prompt, create a standard skill directory with `SKILL.md` and optional `agents/openai.yaml`. Keep the skill body concise and put detailed project evidence in references only when it is needed for future use.
