<div align="center">

# Hugo

**Ex-Tencent & NetEase PM/Dev · Serial Founder · Running a 1-person overseas business with an AI Agent fleet**

[![YouTube @HugoAINotes](https://img.shields.io/badge/YouTube-@HugoAINotes-0B0F17?style=flat-square&logo=youtube&logoColor=FBBF24)](https://www.youtube.com/@HugoAINotes)
[![X @all_is_well_xyz](https://img.shields.io/badge/X-@all__is__well__xyz-0B0F17?style=flat-square&logo=x&logoColor=FBBF24)](https://x.com/all_is_well_xyz)

[English](#english) · [中文名片](#中文名片)

</div>

---

<a id="english"></a>

## About

I used to build products and ship code at **Tencent** and **NetEase**, then founded startups in education and gaming.

Today I run a **0-employee, one-person overseas business** backed by an AI Agent fleet — shipping overseas web tools, browser extensions, apps, and **$0-cost code-rendered YouTube videos**.

No hype, no fake MRR screenshots, no throwaway toy demos. Everything pinned here is **production tooling I dogfood every day**, open-sourced cleanly with deterministic tests, CI guardrails, and zero-key quickstarts.

## What the Agent Fleet Runs in Production

```mermaid
flowchart LR
    H["Hugo<br/>Product & Architecture"] --> A["Shipping Agents<br/>Web Tools · Extensions · Apps"]
    H --> B["Growth & SEO Ops<br/>Programmatic Pages · Analytics · Audits"]
    H --> C["$0 Video Studio<br/>Remotion · RMS Avatar · Draft CLI"]
    A --> D["Deterministic Guardrails<br/>Unit Tests · CI · Dry-Run Gates"]
    B --> D
    C --> D
```

## Flagship Open-Source Repositories

| Repository | What It Solves | Engineering Highlights | Status |
|---|---|---|---|
| **[`codereel-studio`](https://github.com/alliswellxyz/codereel-studio)** | `$0` code-to-video pipeline (Remotion 16:9 & 9:16) + zero-dependency YouTube resumable draft CLI | Content-first canvas (95%+ typography, diagrams & code; subtle `<=132px` 4-state RMS corner bubble), 25%/50%/75% clean anchor cards, `1-FRAME CHECK` + first-30s anti-static frame-diff gate, ReelCue mastered bridge, Python stdlib-only chunked uploader | Active · Flagship #1 |
| **Overseas SEO & Growth Extension** *(upcoming)* | Fast local SERP / ad-library research & structured export without bloated SaaS subscriptions | Clean MV3 extension architecture, local-first storage, reproducible parser tests | Planned · Flagship #2 |
| **4-Part Agent Skill & Deploy Harness** *(upcoming)* | Stop bloated MCP setups and unguarded agent runs with deterministic `SKILL.md` + verification gates | Trigger boundaries, negative redlines, automated self-check scripts, Cloudflare static ops | Planned · Flagship #3 |

## Engineering Principles

- **Deterministic over vibes** — If a rule is 100% deterministic, write a script and a unit test instead of praying to a prompt.
- **Guardrails first** — Dry-run plans, `1-FRAME CHECK` pre-flight gates, default `private` uploads, and zero-secret logging are non-negotiable.
- **Dogfood everything** — Every tool in this account runs in my own weekly workflow before it ever gets a public tag.

## Connect

- **YouTube (deep-dive walkthroughs & real workflows)**: [`@HugoAINotes` · Hugo的AI流量笔记](https://www.youtube.com/@HugoAINotes)
- **X (daily build logs, real numbers & indie founder banter)**: [`@all_is_well_xyz`](https://x.com/all_is_well_xyz)

Building solo with AI or shipping overseas products? Open an issue, fork a repo, or drop by X and say hi. **All is well.**

---

<a id="中文名片"></a>

## 中文名片 · Hugo的AI流量笔记

你好，我是 **Hugo**。

- **背景**：前腾讯、网易产品 & 开发，连续创业者（教育 / 游戏）。
- **现在在跑的事**：一个人带着一整支 **AI Agent 军团**，真刀真枪跑一家「一人出海公司」——出海工具站、浏览器插件、App、AI 流量变现，连 YouTube 长视频也直接用代码 `$0` 成本渲染出片。
- **人味副业**：兼职推上野生「副业 / 独立开发鼓励师」（`all_is_well`）。自己就在一线打仗，懂一个人单打独斗时的焦虑和内耗——**一个人搞事很难，一群人就不难了**。

### 这个 GitHub 账号只放什么？

不堆刷活跃度的水仓，只把每天真实业务里跑顺的**生产级工具**脱敏抽离出来，保证每个置顶仓满足：
1. **真自用**：每期 `@HugoAINotes` 视频或真实出海业务都在跑的同一套代码底座；
2. **有工程味**：核心逻辑配单测、CI 绿灯、防翻车护栏（`--dry-run` / 单帧预检 / 默认 `private`）、零密钥泄漏；
3. **1 条命令跑通 Demo**：无需先充 API Key，clone 下来 60 秒看到真实产出。

### 找我交流

- **YouTube 长视频实战拆解**：[`Hugo的AI流量笔记`（`@HugoAINotes`）](https://www.youtube.com/@HugoAINotes)
- **X 日常实盘碎片与互动**：[`@all_is_well_xyz`](https://x.com/all_is_well_xyz)

如果你也在用 AI Agent 造杠杆、做独立开发或出海产品，欢迎提 Issue / PR，或者来 X 聊聊你最近在手搓什么项目。**All is well.**
