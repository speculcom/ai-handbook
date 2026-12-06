---
id: copilotkit
form: harness
family: coding-base
name: CopilotKit
vendor: CopilotKit
homepage: https://docs.copilotkit.ai
mark: CK
accent: "#7B61FF"
license: >-
  前端栈与核心组件 MIT；CopilotKit Intelligence（持续学习、跨会话记忆、Channels 等）为商业托管层，可云用或自托管。
licenseEn: >-
  The frontend stack and core components are MIT; CopilotKit Intelligence (continual learning, cross-session memory, Channels) is a commercial layer, cloud-hosted or self-hosted.

# 支持哪些模型 provider（本档第一决策点）
providers:
  - 模型无关：CopilotKit 不提供 provider 层，模型接入由你选择的 agent 后端负责
  - 官方列出的 agent 框架：LangGraph、CrewAI、Google ADK、Claude Agent SDK、LlamaIndex、Agno 等
  - 也可用 CopilotKit 内建 agent；具体模型与密钥配置留在 agent 侧

axes:
  model_access: >-
    不绑定模型：接入你已有的 agent（LangGraph、CrewAI、Google ADK、Claude Agent SDK 等或内建 agent），模型与密钥留在 agent 侧。CopilotKit 负责把 agent 事件流变成前端体验。

  runtime: >-
    前端 SDK 经 AG-UI 与 agent 后端通信：React / Next.js GA，Angular、Vue、React Native 已支持；Slack / Teams 走 Channels。Intelligence 可云托管，也可自托管进 K8s、VPC 或气隙环境。

  local_files: >-
    不扫描本机工作区代码。agent 与 UI 读写的是应用内共享 state；前端工具调用由你自己的代码执行，数据落在你的应用里。Inspector 是仅本机可见的调试浮层。

  background: >-
    AG-UI Streams 在刷新、换设备与跨会话后恢复对话、生成式 UI 与运行现场。长任务的执行与续跑属于你的 agent 后端职责，CopilotKit 本身没有关机续跑队列。

  tools: >-
    聊天组件、生成式 UI（受控组件 / A2UI 声明式 / 沙箱 MCP Apps 三种）、共享 state、HITL 审批、前端 tools、Voice、WebMCP 与 Inspector。底层协议为 AG-UI 1.0，团队也是该协议的主要维护方。

  context: >-
    共享 state 让 agent 与界面实时读写同一份状态；AG-UI Streams 保存对话与 UI 现场。持续学习把真实使用转成可审核的 Skills，Intelligence 另提供跨会话用户记忆。窗口上限由你接的模型决定。

  permissions: >-
    MIT 开源栈内可做 HITL：agent 执行前暂停等用户确认。Intelligence 是商业层，是否数据出域取决于你用云版还是自托管。工具调用的权限边界由你的前端工具代码决定。

  fit: >-
    适合把已有 agent 做成用户可用的产品：要聊天界面、生成式 UI、前后端共享状态与人工审批。不适合纯后端编排或没有前端界面的 API agent，那类直接用 agent 框架即可。

pitfalls:
  - 以为 CopilotKit 自带模型：它只做 agent 到用户的界面层，推理仍在你自己的 agent
  - 把 AG-UI Streams 当服务端持久化：恢复的是会话与 UI 现场，长任务仍归你的后端
  - 以为开源含全部能力：持续学习与跨会话记忆属于商业 Intelligence 层

tags: [编程底座, 编排框架, HITL, 状态管理, 集成生态, 开源, MCP]
related: [claude-code, cursor]

sources:
  - label: CopilotKit · 官方文档（React/Angular/Vue 支持面、AG-UI、生成式 UI、Intelligence）
    url: https://docs.copilotkit.ai
    kind: docs
  - label: CopilotKit/CopilotKit · README（定位、协议与许可，2026-12-06 直抓）
    url: https://github.com/CopilotKit/CopilotKit
    kind: repo
  - label: CopilotKit/CopilotKit · Releases（变更记录，2026-12-06 直抓）
    url: https://github.com/CopilotKit/CopilotKit/releases
    kind: changelog
  - label: CopilotKit · 官方定价页（档位结构与能力边界，价格数字不采）
    url: https://www.copilotkit.ai/pricing
    kind: pricing
  - label: AG-UI · 协议规范（Agent–User Interaction 事件流）
    url: https://docs.ag-ui.com/
    kind: docs

link:
  url: https://docs.copilotkit.ai
  kind: official

last_verified: 2026-12-06
last_updated: 2026-12-06
lifecycle: active
confidence: verified

cn:
  origin: foreign
  origin_note: CopilotKit（美国公司，AG-UI 协议主要维护方）。
  origin_note_en: CopilotKit (US company, main maintainer of the AG-UI protocol).
  direct: yes
  direct_note: 官方网站、文档、GitHub README、Releases 与定价页于 2026-12-06 可读；大陆网络未逐项实测。
  direct_note_en: Official site, docs, GitHub README, Releases and pricing page were readable on 2026-12-06; mainland network reachability was not individually tested.
  filing: not-filed
  filing_note: 未见于网信办公示名单（2026-12-06 检索）。开发者向前端框架，不据此认定合规。
  filing_note_en: Not in the CAC public registry (searched 2026-12-06). It is a developer-facing frontend stack; this is not a compliance finding.
  verified: 2026-12-06
---

## 一句话定位

**CopilotKit 是把已有 agent 变成用户能用的产品的前端栈**：聊天、生成式 UI、共享状态与人工审批都接在 AG-UI 事件流上，agent 逻辑不用改。

## 适合与不适合

适合已经有 agent 后端、要把它做成 React / Vue / Angular 应用或 Slack / Teams 里可用产品的团队。需要用户在 agent 动手前确认时，HITL 是它的一等能力。

不适合纯后端编排或没有前端界面的 API agent；那类直接用底层 agent 框架更省事。Intelligence 的持续学习属于商业层，开源栈不含这部分。

## 实测记录

本档未跑多框架端到端集成测试；结论只覆盖官方 README 与文档声明的框架支持面、协议能力与许可分层。

**实测建议**（三条，都指向官方页没给的东西）：

- 同一 agent 接 React 与接 Slack / Teams 时，生成式 UI 组件的复用比例
- AG-UI Streams 恢复会话后，长任务现场与 UI 状态的实际一致程度
- 自托管 Intelligence 与云版在持续学习功能上的差异

## 未知项清单

- 自托管 Intelligence 与云托管在功能上的逐项差异
- AG-UI Streams 的会话保留时长与存储上限
- 大陆网络下 npm 安装与文档站访问稳定性

## 变更记录说明

官方 README 维护 What's New 表并列有完整 changelog，具体版本以 GitHub Releases 为准。

## 相关条目

- [LangGraph](./langgraph.md) — 常被 CopilotKit 接在后面的 agent 框架；一个管编排，一个管用户界面。
- [Dify](../../automation/products/dify.md) — 同为把 agent 做成可用产品，Dify 走低代码平台路线，CopilotKit 走代码优先前端栈。
