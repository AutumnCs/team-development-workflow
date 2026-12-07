# 团队研发协作工作流

一套供小型开发团队跨项目使用的交付流程。每个项目指定任务记录的位置、代码仓库和自己的验证方式。成员可以手工开发，也可以使用各自熟悉的 Agent。

## 接入一个项目

1. 参考[项目开发说明模板](templates/CONTRIBUTING.md)，在项目仓库补齐任务入口、检查命令、评审与验收负责人。
2. 将[任务卡模板](docs/task-card.md)放进团队使用的任务系统，将 [PR 模板](templates/PULL_REQUEST_TEMPLATE.md)放进代码平台。使用 GitHub 时，PR 模板可放在项目的 `.github/PULL_REQUEST_TEMPLATE.md`。
3. 带一项真实的小任务走完[团队说明书](docs/team-handbook.md)里的流程。想使用 Agent 的成员可以加载 [team-dev Skill](skills/team-dev/SKILL.md)，或直接让工具读取该文件。

## 协作约定

- [工作约定](docs/working-agreement.md)说明每个状态由谁更新，以及合并和交接条件。
- [项目 Agent 入口模板](templates/AGENTS.md)可以放在项目库中，将工具引导到项目共同的开发说明。
- [试点评估](docs/pilot-evaluation.md)用于检查交接成本和流程能否复用到其他项目。

每个项目指定一个地方维护任务状态，例如现有看板或仓库 Issue。代码改动、评审和检查结果保存在 PR 或合并请求中，下文统称 PR。
