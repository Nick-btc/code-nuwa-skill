# code-nuwa-skill

code-nuwa-skill 是一个“元 Skill”：它会从真实软件项目中学习经验，并把这些经验沉淀成新的、可复用、可自我进化的 Codex Skill 包。

它不只是总结代码库，也不只是输出一段 prompt。它会读取项目证据，抽象出与具体技术无关的软件工程判断，把这些判断写入生成后的 `SKILL.md`，并创建一个可安装的 skill 目录，供后续智能体在设计、编码、评审、修复或复盘类似问题时使用。

本项目灵感来自 [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill)。

## 项目亮点

- **从真实项目中学习**
  - 可基于代码结构、项目目标、架构说明、事故复盘、问题记录、测试、团队反馈等材料提炼经验。
  - 关注项目中真实发生过的成功做法、失败教训和高风险场景，而不是泛泛而谈的最佳实践。

- **提炼可迁移的软件工程判断**
  - 将具体实现选择转换为可复用原则。
  - 去除编程语言、框架、库、供应商、平台和操作系统等技术细节。
  - 生成的经验可以迁移到不同技术栈、团队规模、业务领域或运行环境中。

- **创建完整 Skill 包**
  - 默认生成标准 skill 目录，而不是停留在 prompt 文本。
  - 将生成出的指导内容写入 `SKILL.md`。
  - 通过 `agents/openai.yaml` 添加可选的发现元数据。
  - 仅在未来使用确实需要项目证据时，才添加 `references/`。

- **内置自我进化机制**
  - 生成的 Skill 会包含 `/log_error` 和 `/suggest_upgrade` 协议。
  - 当建议失效、边界不准或出现新经验时，Skill 可以记录问题、分析原因并生成升级版本。
  - 版本号和更新日志会成为 Skill 的一部分，让经验演化过程可追踪。

- **适合复盘与知识沉淀**
  - 适用于功能交付后、事故恢复后、原型验证后、重构前后或长期维护项目复盘时使用。
  - 帮助团队把“踩坑后的经验”沉淀成可复用的工作记忆。

## 它会生成什么？

该 skill 默认创建如下结构的 skill 包：

```text
[生成的-skill-名称]/
  SKILL.md
  agents/openai.yaml
  references/        # 可选
```

生成的 `SKILL.md` 大致采用如下结构：

```markdown
---
name: [从项目主题提炼出的 skill 名称]
description: [什么时候使用这个生成后的 skill]
---

# [从项目主题提炼出的 Skill 名称]

## Purpose

## Core Lessons
1. **经验名称**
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

## 项目结构

```text
code-nuwa-skill/
  SKILL.md             # 核心元 Skill 指令
  agents/openai.yaml   # 用于 Skill 发现与展示的元数据
```

## 安装方式

将 `code-nuwa-skill/` 目录复制到 Codex 的本地 Skills 目录中：

```text
~/.codex/skills/code-nuwa-skill/
```

在 Windows 上通常对应：

```text
C:\Users\<你的用户名>\.codex\skills\code-nuwa-skill\
```

安装后目录应类似：

```text
~/.codex/skills/code-nuwa-skill/
  SKILL.md
  agents/openai.yaml
```

重启或刷新 Codex 会话后，即可通过 `$code-nuwa-skill` 调用。

## 使用方式

使用下面的指令调用：

```text
Use $code-nuwa-skill to learn this project and generate a reusable evolving Skill package.
```

然后提供项目上下文，例如源码、设计文档、失败复盘、提交历史、问题记录或简短项目回顾。

默认情况下，它应该创建实体 skill 目录。如果你只想得到生成后的 prompt 文本，需要明确说明“只输出 prompt”。

## 适用场景

当你希望完成以下任务时，可以使用这个项目：

- 从一个软件项目中创建可复用 Codex Skill。
- 将项目复盘转换成未来开发时可执行的指导。
- 沉淀事故、重写、原型验证或长期维护过程中得到的经验。
- 构建一个能够记录失效建议并持续升级的自进化 skill。

## 验证状态

期望的生成结果是一个标准 skill 包，至少包含 `SKILL.md`，并可按需包含发现元数据。
