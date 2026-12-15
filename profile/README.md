**简体中文** · [English](https://github.com/Open-Agent-Systems/.github/blob/main/profile/README.en.md)

![Open Agent Systems · 为智能体时代构建开放基础设施](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/platform.svg)

[中文官网 ↗](https://open-agent-systems.github.io/zh/)　·　[能力地图 ↗](https://open-agent-systems.github.io/zh/#architecture)　·　[社区讨论 ↗](https://github.com/Open-Agent-Systems/.github/issues)

## 让团队在自己的环境里运行智能体

Open Agent Systems（OAS）是一个开源组织。我们希望团队能自己选择模型和工具，决定智能体可以做什么，并在交付前核对它做过的每一步。

> **首个项目的社区版正在准备中。** 发布时，我们会在这里提供源码、部署指南和第一个任务示例。现在欢迎你[分享使用场景](https://github.com/Open-Agent-Systems/.github/issues/new)。

### 01　系统架构

假设你把一条失败的测试交给智能体。它需要读懂失败日志，在隔离环境里修改代码，再把变更和测试报告交给你。这个过程中，谁来决定它能访问哪些文件？如果运行中断，哪些工作可以接着做？

![目标架构涉及智能体开发、任务编排、模型与记忆、运行时与沙箱、权限与治理、评估与验证。](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/diagrams/areas.zh-CN.svg)

我们希望把这些能力拆成可独立使用的组件。比如，团队换了模型，仍能沿用原来的工具权限和验收规则。图中展示的是长期设计方向。

### 02　一次任务如何交付

![目标流程依次为定义目标、制定计划、执行任务、验证结果和交付成果。未通过时回到计划。](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/diagrams/review.zh-CN.svg)

如果原来的测试通过了，另一条测试却开始失败，任务就应该回到计划阶段。直到验收条件满足，团队才接收代码差异、测试报告和仍需人工判断的事项。

### 03　开放路线图

- **已公开**　[组织官网](https://open-agent-systems.github.io/zh/)与[能力地图](https://open-agent-systems.github.io/zh/#architecture)，介绍整体方向。
- **准备中**　首个社区版，重点是让团队完成部署、运行任务并检查结果。
- **后续探索**　多个智能体之间的任务交接，以及跨项目复用工具和运行环境。

### 04　带一个真实场景来

你最希望智能体接手哪项工作？欢迎在 [社区 Issues](https://github.com/Open-Agent-Systems/.github/issues) 里说明运行环境、需要人介入的时机，以及你会怎么验收。请隐去密钥和私有数据。
