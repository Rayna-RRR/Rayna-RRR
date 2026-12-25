<p align="center">
  <a href="https://rayna-ren.netlify.app/">
    <img src="assets/profile-hero.png" width="100%" alt="Rayna — 代码仓库、原型与流程构思记录" />
  </a>
</p>

<p align="center">
  <a href="https://rayna-ren.netlify.app/"><strong>作品集（中文）</strong></a> ·
  <a href="https://rayna-ren.netlify.app/projects/">案例目录</a> ·
  <a href="README.md">English</a> / <strong>简体中文</strong>
</p>

这里放自己写过的代码仓库、小原型和流程笔记。大多从一个具体卡住的环节起头，试着改一条规则或交接方式，再看看结果有没有真的变好。

---

## 主要仓库与进展

### 1. [AS USUAL 一切如常｜审批流程模拟](https://github.com/Rayna-RRR/as-usual)

**当前进展：** `v1.0.0` 已发布 · [中文试玩](https://rayna-rrr.github.io/as-usual/?lang=zh) · [Play (EN)](https://rayna-rrr.github.io/as-usual/?lang=en) · [方法与分析报告](https://github.com/Rayna-RRR/as-usual/blob/main/docs/case-study/approval-substitution.zh-CN.md)

- **核心问题：** 为什么更快的审批流程，反而可能带来更多返工？
- **实现思路：** 搭建中英双语审批模拟游戏，在各工位补齐排队耗时监控，调节参数时即时反馈处理耗时与出错风险；将管理层加签改为游戏中自然触发，并保留权限说明与回放入口。
- **对照结果（`v1.0.0`）：** 在会议 1 档、自动化 70%、两道部门审批的起始配置及上下两级检查内容相同的模拟条件下，对 **30 批配对模拟公文** 做对照：接受管理层加签并撤掉一道部门审批后，平均办结时间由 **23.9 分钟降至 14.3 分钟**，返工件占比由 **1.8% 升至 3.3%**。落到真实流程前仍需核查两级审核拦截的是否为同类错误。

### 2. [发版反馈工作台｜Release Feedback Risk Workbench](https://github.com/Rayna-RRR/feedback-triage-agent)

**当前进展：** `main` 分支支持本地完整运行（JSON 文件保存）；Netlify 提供静态验收样例预览；PostgreSQL [PR #14](https://github.com/Rayna-RRR/feedback-triage-agent/pull/14) 未合并，云端方案暂停  
[交互样例](https://rayna-release-feedback-workbench.netlify.app/demo/) · [本地使用教程](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/usage.md) · [上游 30 条评论研究](https://github.com/Rayna-RRR/ai-app-feedback-analysis) · [防漏判修复记录（PR #13）](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/ai_app_feedback/content_loss_fix_2026-11-05/README.md)

- **核心问题：** 如何把发版后 24 / 48 / 72 小时分散的用户反馈，收口成可回溯原话、可分派复核、可在下一窗口复查的风险闭环？
- **实现思路：** 将上游基于 [3 款 AI 应用 30 条公开评论](https://github.com/Rayna-RRR/ai-app-feedback-analysis) 沉淀的 14 字段标注规范与人工 QA 基线整合进 Python / FastAPI 工作台，让每条风险判断绑定原始反馈与复核留痕。
- **验证情况：**
  - 同批 30 条评论的初筛草稿产出时间从手工约 **1 小时** 缩短至工作台约 **2 分钟**。
  - PR #13 对疑似已写／已存内容消失且恢复未确认的反馈强制转入 P0 人工复核；在 **15 条易误判对抗样本** 回测中，5 条 P0 急件识别由 **3/5 升至 5/5**（小样本诊断评测，非生产准确率）。

### 3. [Agent Instruction Smells](https://github.com/Rayna-RRR/agent-instruction-smells)

**当前进展：** 8 类双语案例库持续留档 · [简体中文](https://github.com/Rayna-RRR/agent-instruction-smells/blob/main/README.zh-CN.md) · [English](https://github.com/Rayna-RRR/agent-instruction-smells)

- **构思记录：** 整理 `AGENTS.md`、`CLAUDE.md`、`SKILL.md` 等编码 Agent 规则文件中的 8 类常见坏味道（指令冲突、过期命令、上下文冗余、不安全捷径、复核边界模糊），附可直接参考的修改前后对照。

### 4. [Agent Project Lab](https://github.com/Rayna-RRR/agent-project-lab)

**当前进展：** `v0.2.2` 已发布，CI 通过 · [项目仓库](https://github.com/Rayna-RRR/agent-project-lab)

- **构思记录：** 本地优先 CLI，把动态项目背景（`PROJECT_BRIEF.md`）、稳定仓库约束（`AGENTS.md`）、任务清单（`TASKS.md`）与运行日志分层落盘，减少跨会话交接时的信息丢失与文档过期。

---

## 流程手记与早期原型归档

- **[招投标文档审核流程手记](https://rayna-ren.netlify.app/projects/bid-document-agent/)** *（仅公开脱敏方法记录，不涉及内部源码与文档）* — 分两条线记录实践：（1）**废标筛查**，将逐字引文提取与校验从提示词移交给确定性程序，早期 `v0.9.2` 已接入主流程，后续快照通过 **117 项专项离线测试**；（2）**分包核查**，逐条核查 **5 份文件中的 99 条异常** 并对照原表修订拆表规则，同批 5 份文件两轮运行的各标段标签一致率为 **98.98%–100%**（跨轮一致性检查，与准确率分开口径）。
- **[活动运营决策模拟器](https://github.com/Rayna-RRR/dave-liveops-simulator)** *（合成数据原型归档）* — 用合成数据串联目标圈层、活动配置、方案对比与指标权衡复盘。
- **[废土避难所值勤管理器](https://github.com/Rayna-RRR/wasteland-shelter-demo)** *（小程序原型 · [浏览器预览](https://rayna-rrr.github.io/wasteland-shelter-demo/web-demo/)）* — 将单次派遣结果与日终维护开销分离的资源循环原型。
- **[Gamelytics 数据看板](https://github.com/Rayna-RRR/gamelytics-dashboard)** *（数据分析归档）* — 围绕公开 A/B 样本中主指标分歧与放量护栏的分析记录。

---

<p align="center">
  <a href="https://rayna-ren.netlify.app/">作品集（中文）</a> ·
  <a href="README.md">English</a>
</p>
