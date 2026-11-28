<p align="center">
  <img src="assets/profile-hero.png" width="100%" alt="Rayna — AI 产品、Agent 工作流与效果评测" />
</p>

<p align="center">
  <a href="https://rayna-ren.netlify.app/"><img alt="主作品集" src="https://img.shields.io/badge/Portfolio-1A3A4A?style=flat-square&amp;logo=googlechrome&amp;logoColor=white" /></a>
  <a href="https://rayna-release-feedback-workbench.netlify.app/"><img alt="工作台静态演示" src="https://img.shields.io/badge/Workbench_Demo-2A6B8A?style=flat-square&amp;logo=netlify&amp;logoColor=white" /></a>
  <a href="https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/usage.md"><img alt="使用教程" src="https://img.shields.io/badge/Usage_Tutorial-2A6B8A?style=flat-square&amp;logo=readthedocs&amp;logoColor=white" /></a>
  <a href="https://github.com/Rayna-RRR/feedback-triage-agent#%E7%95%8C%E9%9D%A2%E9%A2%84%E8%A7%88"><img alt="项目截图" src="https://img.shields.io/badge/Project_Screenshots-2A6B8A?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
  <a href="mailto:raynaren86@gmail.com"><img alt="邮箱" src="https://img.shields.io/badge/Email-1A3A4A?style=flat-square&amp;logo=maildotru&amp;logoColor=white" /></a>
  <img alt="2026 年硕士毕业；开放全职机会" src="https://img.shields.io/badge/2026_MSc_Grad-Open_to_Full--Time-B8A06A?style=flat-square&amp;logoColor=white" />
  <img alt="香港 · 深圳" src="https://img.shields.io/badge/%E9%A6%99%E6%B8%AF-%E6%B7%B1%E5%9C%B3-3F7F78?style=flat-square&amp;logo=googlemaps&amp;logoColor=white" />
</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

## 关于我

我设计 AI 产品与运营工作流，把复杂文档和用户反馈转化为可追溯、可复核的业务判断。实践覆盖问题定义、流程设计、数据质量、效果评测与人工复核，并通过可验收原型验证完整闭环。

2026 年 10 月毕业于香港浸会大学人工智能与数字媒体理学硕士项目，具备数据科学背景。

## 核心方向

- **长文档 Agent 与原文溯源：** 拆分招投标文档处理链路，将输出绑定原文证据，并通过 Citation Grounding 阻断无依据结论。
- **发版反馈运营：** 汇总发版后 24–72 小时反馈，聚合同类问题、治理严重程度，并在后续窗口验证风险是否改善。
- **可靠人机协同：** 将低置信度、规则冲突或证据不足的输出转入人工复核，提供安全回退与可审计记录。

## 真实业务实践

### AI 产品实习 · 招投标智能体

**深圳笃威尔数字技术有限公司 · 2026.07–2026.09**

参与高风险、长文本招投标文档的工作流设计与质量治理：拆分规则、模型和程序职责，定义证据与人工复核门禁，分析 badcase，并提升大纲生成的可追溯性。参与迭代的高风险条款识别链路已接入产品主流程。

该部分属于企业内部项目；本主页不会公开公司代码、客户文档或内部数据。

## 精选项目

### [AI 发版反馈风险工作台](https://github.com/Rayna-RRR/feedback-triage-agent)

**[Netlify 静态交互演示](https://rayna-release-feedback-workbench.netlify.app/)** · [项目仓库](https://github.com/Rayna-RRR/feedback-triage-agent) · [本地使用教程](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/usage.md) · 个人项目

面向发版后 24–72 小时用户反馈的证据优先工作台。聚合同类问题，将每项风险判断关联到原始反馈，对不确定案例发起人工复核，并在后续窗口验证风险是否改善。公开 Demo 使用预生成验收样例；完整数据导入与复核持久化在本地运行。

### [AI 应用用户反馈分析](https://github.com/Rayna-RRR/ai-app-feedback-analysis)

基于三款 AI 应用的 30 条公开评论，建立 14 字段标注与 QA 基线，并据此形成问题分类、优先级规则和工作台验收样例。该样本用于展示分析方法，不外推为市场整体结论。

### [Agent Instruction Smells](https://github.com/Rayna-RRR/agent-instruction-smells)

面向 `AGENTS.md`、`CLAUDE.md`、`SKILL.md` 等 Agent 规则文件的中英双语坏味道案例库，提供冲突、过期命令、上下文膨胀、不安全捷径等问题的 bad-to-fixed 示例。

### [Agent Project Lab](https://github.com/Rayna-RRR/agent-project-lab)

把粗略项目想法整理为 Agent 可执行的项目简报、仓库规则、任务提示词、可复用 Skill 与运行日志的本地 CLI，重点提升 AI 辅助开发中的上下文清晰度、边界与可复现性。

## 产品与技术雷达

| 层级 | 当前实践 |
| --- | --- |
| 产品与运营 | 问题定义、需求分析、工作流设计、PRD、验证与验收 |
| Agent 工作流 | 结构化输出、工具编排、Prompt / Artifact 契约与安全回退 |
| 质量治理 | 原文溯源、人工复核、badcase、严重度规则与评测集 |
| 原型构建 | Python、FastAPI、TypeScript、HTML/CSS、GitHub Actions |

## 教育经历

- **香港浸会大学｜人工智能与数字媒体｜理学硕士**，2025.09–2026.10。

## 当前方向

目前求职地点为 **香港** 与 **深圳**，目标岗位为 **AI 应用产品经理** 与 **AI 产品运营**，聚焦 Agent 工作流、效率工具、流程优化与数据质量治理。

## 联系方式

[主作品集](https://rayna-ren.netlify.app/) · [邮箱](mailto:raynaren86@gmail.com) · [GitHub](https://github.com/Rayna-RRR) · [工作台使用教程](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/usage.md)
