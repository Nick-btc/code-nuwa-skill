# code-nuwa-skill

code-nuwa-skill 是一个“元 Skill”：它的目标不是总结某个代码库，而是从真实软件项目中学习经验，并把这些经验提炼成新的、可复用、可自我进化的开发 Skill。

它会读取项目证据，抽象出与具体技术无关的软件工程经验，然后生成一份可直接使用的 Skill Prompt，供后续智能体在设计、编码、评审、修复或复盘类似问题时使用。

本项目灵感来自 [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill)。

## 项目亮点

- **从真实项目中学习**
  - 可基于代码结构、项目目标、架构说明、事故复盘、问题记录、测试、团队反馈等材料提炼经验。
  - 关注项目中真实发生过的成功做法、失败教训和高风险场景，而不是泛泛而谈的最佳实践。

- **提炼可迁移的软件工程判断**
  - 将具体实现选择转换为可复用原则。
  - 去除编程语言、框架、库、供应商、平台和操作系统等技术细节。
  - 生成的经验可以迁移到不同技术栈、团队规模、业务领域或运行环境中。

- **生成完整的 Skill Prompt**
  - 输出的是可直接复用的 Skill Prompt，而不是普通分析报告。
  - 每个生成的 Skill 都包含核心经验、适用场景和反模式。
  - 内置固定输出结构，保证后续多次生成时仍然稳定、一致。

- **内置自我进化机制**
  - 生成的 Skill 会包含 `/log_error` 与 `/suggest_upgrade` 协议。
  - 当建议失效、经验边界不准或出现新问题时，Skill 可以记录错误、分析原因并生成升级版本。
  - 版本号和更新日志会成为 Skill 的一部分，让经验演化过程可追踪。

- **适合复盘与知识沉淀**
  - 适用于功能交付后、事故恢复后、原型验证后、重构前后或长期维护项目复盘时使用。
  - 帮助团队把“踩坑后的经验”沉淀成可复用的工作记忆。

## 它会生成什么

该 Skill 会生成类似下面结构的 Prompt：

```markdown
# Skill 名称：[从项目主题提炼出的名称]
# 版本：v1.0
# 更新日志

## 核心经验
1. **经验名称**
   - 规则：……
   - 适用场景：……
   - 反模式：……

## 使用指引
- 在提出代码或设计方案前，先检查这些经验是否适用。
- 每次输出代码或方案后，提供一条“本次符合的经验”和一条“潜在风险提醒”。

## 自我进化机制
- `/log_error`
- `/suggest_upgrade`
- 升级流程
- 版本管理
```

## 项目结构

```text
code-nuwa-skill/
  SKILL.md             # 核心 Skill 指令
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
Use $code-nuwa-skill to learn this project and generate a reusable evolving Skill.
```

然后提供项目上下文，例如源码、设计文档、失败复盘、提交历史、问题记录或简短项目回顾。

## 适用场景

当你希望完成以下任务时，可以使用这个项目：

- 从一个软件项目中创建可复用 Skill。
- 将项目复盘转换成未来开发时可执行的指导。
- 沉淀事故、重写、原型验证或长期维护过程中得到的经验。
- 构建一个能够记录失效建议并持续升级的自进化 Prompt。

## 验证状态

该 Skill 结构已通过本地 Skill 校验器验证：

```text
Skill is valid!
```
