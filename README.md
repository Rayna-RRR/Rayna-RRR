<p align="center">
  <a href="https://rayna-ren.netlify.app/en/">
    <img src="assets/profile-hero.png" width="100%" alt="Rayna — Repositories, Prototypes, and Workflow Notes" />
  </a>
</p>

<p align="center">
  <a href="https://rayna-ren.netlify.app/en/"><strong>Portfolio (EN)</strong></a> ·
  <a href="https://rayna-ren.netlify.app/en/projects/">Case Studies</a> ·
  <strong>English</strong> / <a href="README.zh-CN.md">简体中文</a>
</p>

Notes, code repositories, and small prototypes—mostly starting from a process that broke and testing what happens when a rule or handoff changes.

---

## Active & Featured Repositories

### 1. [AS USUAL — Approval Workflow Simulation](https://github.com/Rayna-RRR/as-usual)

**Status:** `v1.0.0` released · [Play (EN)](https://rayna-rrr.github.io/as-usual/?lang=en) · [中文试玩](https://rayna-rrr.github.io/as-usual/?lang=zh) · [Methodology & Case Study](https://github.com/Rayna-RRR/as-usual/blob/main/docs/case-study/approval-substitution.md)

- **Question:** Why can speeding up an approval flow produce more rework?
- **Design approach:** Built a bilingual office-workflow simulation with per-desk queue tracking, live service-time/error feedback on parameter dials, and an event-triggered management stamp with permission notes and replay.
- **Findings (`v1.0.0`):** In a **30-batch paired comparison** starting from meeting level 1, 70% automation, and two departmental approvals—under the simulated assumption that management and departmental checks cover the same scope—accepting management's added check while removing one departmental check cut mean turnaround from **23.9 to 14.3 minutes** while raising reworked files from **1.8% to 3.3%**. Real-world use requires checking whether two reviewers actually catch the same defects.

### 2. [Release Feedback Risk Workbench](https://github.com/Rayna-RRR/feedback-triage-agent)

**Status:** Runs locally on `main` (JSON file persistence); Netlify previews static acceptance fixtures; PostgreSQL [PR #14](https://github.com/Rayna-RRR/feedback-triage-agent/pull/14) unmerged and cloud setup paused  
[Interactive Demo](https://rayna-release-feedback-workbench.netlify.app/demo/) · [Local Setup Guide](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/usage.md) · [Upstream 30-Review Study](https://github.com/Rayna-RRR/ai-app-feedback-analysis) · [Content-Loss Fix (PR #13)](https://github.com/Rayna-RRR/feedback-triage-agent/blob/main/docs/ai_app_feedback/content_loss_fix_2026-11-05/README.md)

- **Question:** How to turn scattered 24 / 48 / 72-hour post-release feedback into traceable issue clusters, owner assignments, and verifiable follow-up windows?
- **Design approach:** Merged the upstream 14-field taxonomy and manual QA baseline ([30 public reviews across three AI apps](https://github.com/Rayna-RRR/ai-app-feedback-analysis)) into a Python / FastAPI workbench so each risk judgment stays tied to verbatim evidence and human review logs.
- **Checks:**
  - On the same 30-review sample, producing the initial triage draft dropped from **about 1 hour by hand to about 2 minutes**.
  - PR #13 routes reports of written or saved content disappearing with unconfirmed recovery straight to P0 human review; on a **15-case adversarial check**, P0 detection on the 5 urgent reports moved from **3/5 to 5/5** (small diagnostic check, not production accuracy).

### 3. [Agent Instruction Smells](https://github.com/Rayna-RRR/agent-instruction-smells)

**Status:** Bilingual catalog (8 patterns) · [English](https://github.com/Rayna-RRR/agent-instruction-smells) · [简体中文](https://github.com/Rayna-RRR/agent-instruction-smells/blob/main/README.zh-CN.md)

- **Idea:** Collect recurring failure patterns in `AGENTS.md`, `CLAUDE.md`, and `SKILL.md` instruction files—rule conflicts, stale commands, bloated context, unsafe shortcuts, and blurred review boundaries—paired with copyable before/after rewrites.

### 4. [Agent Project Lab](https://github.com/Rayna-RRR/agent-project-lab)

**Status:** `v0.2.2` released, CI passing · [Repository](https://github.com/Rayna-RRR/agent-project-lab)

- **Idea:** A local-first CLI that separates evolving project context (`PROJECT_BRIEF.md`), durable repository rules (`AGENTS.md`), task specs (`TASKS.md`), and run logs so coding agents can hand off cleanly across sessions without stale duplicated instructions.

---

## Workflow Notes & Earlier Prototypes

- **[Bid Review Workflow Notes](https://rayna-ren.netlify.app/en/projects/bid-document-agent/)** *(public write-up only; private enterprise work, no source code or client data published)* — Covers two separate tracks: (1) **disqualification screening**, moving verbatim quote extraction and verification from prompts into code (early `v0.9.2` integrated into the main workflow; a later snapshot passed **117 offline screening tests**); (2) **multi-lot table splitting**, auditing **99 discrepancies across 5 documents** against original tables to revise splitting rules, while two runs across those same 5 files reached **98.98%–100% label agreement by lot** (cross-run consistency, separate from ground-truth accuracy).
- **[Dave Live Ops Simulator](https://github.com/Rayna-RRR/dave-liveops-simulator)** *(archived prototype)* — Synthetic-data comparison sandbox linking player segmentation, event setup, and trade-off review.
- **[Wasteland Shelter Duty Manager](https://github.com/Rayna-RRR/wasteland-shelter-demo)** *(mini-program prototype · [browser preview](https://rayna-rrr.github.io/wasteland-shelter-demo/web-demo/))* — Shift-dispatch loop separating shift outcomes from end-of-turn upkeep.
- **[Gamelytics Dashboard](https://github.com/Rayna-RRR/gamelytics-dashboard)** *(analysis note)* — Public A/B sample walkthrough focusing on metric conflict and scale-up guardrails.

---

<p align="center">
  <a href="https://rayna-ren.netlify.app/en/">Portfolio (EN)</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>
