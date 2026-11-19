# 团队协同开发工作流

适用于小型开发团队。飞书多维表格记录任务状态，项目仓库的 Pull Request 记录代码变更与验证证据。开发者可使用任何编码工具。

初版任务表已创建在飞书，包含「任务」表和「按状态看板」视图。[打开团队研发协同试点](https://scncqcnedje7.feishu.cn/base/JHTnbYAEdaOsZAs7AZDcfvXTnQc)

## 一项任务如何完成

1. 需求负责人在飞书任务表填写目标、范围、验收标准、项目仓库和负责人。达到可开发条件后再开始编码。
2. 开发者从项目默认分支创建短期分支，阅读项目自己的启动、架构和测试说明，完成改动并运行相关检查。
3. 开发者在项目仓库提交 PR，附上飞书任务链接、验证结果和必要的截图或日志，回填 PR 链接。
4. 一位熟悉相关代码的同事评审。CI 检查通过且评审意见处理完毕后合并。
5. 负责人按验收标准核验已发布的功能，在飞书记录版本或部署链接，更新任务状态。

状态建议为「待澄清、可开发、开发中、待评审、待验收、完成、暂停」。状态只在飞书任务表维护。PR 的打开、合并与 CI 结果用于佐证，不要求开发者同步维护另一套看板。

## 仓库里的共同约定

每个项目仓库维护自己的 `README.md` 或 `docs/development.md`，写明启动和检查命令、主要模块、运行环境与发布方式。工具专用入口可以引用这些文件。团队成员不必使用同一个 AI 工具。

- [`docs/working-agreement.md`](docs/working-agreement.md) 说明任务交接、评审和异常处理。
- [`docs/team-handbook.md`](docs/team-handbook.md) 是给团队成员同步和执行的完整说明书。
- [`docs/task-card.md`](docs/task-card.md) 说明飞书任务表字段及可开发条件。
- [`docs/pilot-evaluation.md`](docs/pilot-evaluation.md) 说明两周试点怎样衡量效果。
- [`templates/AGENTS.md`](templates/AGENTS.md) 是项目仓库的 Agent 入口示例。
- [`templates/PULL_REQUEST_TEMPLATE.md`](templates/PULL_REQUEST_TEMPLATE.md) 复制到项目仓库的 `.github/PULL_REQUEST_TEMPLATE.md` 后生效。

## 接入第一个项目

选择一个有真实需求和现有自动化测试的仓库。先确认它的构建、测试、发布命令，再把适用的模板放入该仓库。依项目现状设置 PR 必需检查和评审要求。用三项边界清楚的任务试运行，并在两周后按评估表调整。
