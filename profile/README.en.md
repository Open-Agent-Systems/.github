[简体中文](https://github.com/Open-Agent-Systems/.github/blob/main/profile/README.md) · **English**

![Open Agent Systems · Open infrastructure for the agent era](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/platform.svg)

[Website ↗](https://open-agent-systems.github.io/)　·　[Capability map ↗](https://open-agent-systems.github.io/#architecture)　·　[Community ↗](https://github.com/Open-Agent-Systems/.github/issues)

## Run agents in your own environment

Open Agent Systems (OAS) is an open-source organization. We want teams to choose their models and tools, set boundaries for agents and review each step before accepting the work.

> **We’re preparing our first community release.** We’ll link the source code, deployment guide and first task walkthrough here when they’re ready. In the meantime, [share a use case](https://github.com/Open-Agent-Systems/.github/issues/new).

### 01　System architecture

Imagine asking an agent to fix a failing test. It needs to read the logs, edit code in isolation and bring back a patch and test report. Who decides which files it can access? If the run stops, what can it safely resume?

![Target architecture covering agent development, orchestration, models and memory, runtimes and sandboxes, governance and evaluation.](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/diagrams/areas.en.svg)

Our goal is to make these components independently useful. For example, a team should be able to switch models while keeping its tool permissions and acceptance criteria. The diagram shows our long-term direction.

### 02　From request to delivery

![The proposed workflow moves from definition through planning, execution and verification to delivery. A failed check sends the task back to planning.](https://raw.githubusercontent.com/Open-Agent-Systems/.github/main/assets/diagrams/review.en.svg)

If the original test passes but another starts failing, the agent should revise its plan. Once the checks pass, the team receives the diff, the test report and any questions that still need human judgment.

### 03　Roadmap

- **Public today**　The [website](https://open-agent-systems.github.io/) and [capability map](https://open-agent-systems.github.io/#architecture) describe the direction.
- **In preparation**　Our first community release will focus on deployment, running a task and checking the result.
- **Exploring**　Handoffs between agents and ways to reuse tools and runtimes across projects.

### 04　Bring a real task

What would you like an agent to take on? Tell us in [Community Issues](https://github.com/Open-Agent-Systems/.github/issues) where it would run, when a person should step in and how you would check the result. Please omit secrets and private data.
