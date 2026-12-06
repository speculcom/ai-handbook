---
id: opik
form: local-app
name: Opik
vendor: Comet
homepage: https://github.com/comet-ml/opik
mark: OP
accent: "#4C7DFF"
license: 全平台 Apache-2.0（含 server、Web 应用与核心观测评测能力），可免费自托管。
licenseEn: Apache-2.0 for the full platform (server, web application and core observability/evaluation), free to self-host.

axes:
  model_access: >-
    平台自己不产内容，观测你接入的任意模型：OpenAI、Anthropic、Gemini、Bedrock、Ollama、DeepSeek、Groq 等都有官方集成；也可经 OpenTelemetry 或 REST 接入自建服务。

  runtime: >-
    Comet 云或自托管。自托管用 Docker Compose（./opik.sh，访问 localhost:5173）或 Kubernetes + Helm；后端、Web、tracing、datasets、评测与 prompt 管理都在同一仓库内。

  local_files: >-
    不读本机代码库；trace 经 SDK、REST 或 OpenTelemetry 上报。自托管的数据落在容器数据卷与数据库里，官方 README 没给宿主机具体挂载路径，部署前要自己核对。

  background: >-
    生产环境有 online evaluation rules 与 dashboard 做持续监控，实验与数据集可接进 CI。批量评测的队列、调度与 worker 实现官方 README 未说明，不要按「关机续跑」理解。

  tools: >-
    @track 装饰器记录嵌套调用、工具执行与检索步骤，形成完整 trace tree；Python / TypeScript SDK、REST、OpenTelemetry 之外，官方 MCP server 可让 Claude Code、Cursor、VS Code 的 agent 读 trace、打分并跑评测。

  context: >-
    多步 agent 的调用、工具与检索都挂在 trace tree 上；可为 trace 与 span 打 feedback score，dashboard 看分数、trace 数与 token 趋势。采样比例与保留策略官方 README 未说明。

  permissions: >-
    自托管可做到数据不出自有环境，Apache-2.0 覆盖完整平台；云版要 Comet 账户与 API key。README 未说明 RBAC / SSO、脱敏与保留策略，只写明容器以非 root 用户运行。

  fit: >-
    适合要把 tracing、评测、prompt 管理与生产监控放在同一平台、且需要自托管的团队。不适合只想要单一托管红队服务的场景，也不适合不愿自备 judge 模型凭据的团队。

pitfalls:
  - 以为开源只有 SDK：Opik 的 server、Web 与核心评测能力都按 Apache-2.0 可自托管
  - 把自托管当零配置：本地路径、任务队列与权限模型官方 README 未给出
  - 把 judge 分数当平台自带模型：评分要用你配置的模型凭据

tags: [开源, 自托管, 云端, eval, Python, WebUI, 混合]
related: [langgraph, langchain]

sources:
  - label: Opik · 官方文档（能力面、自托管、集成与 MCP）
    url: https://www.comet.com/docs/opik/
    kind: docs
  - label: comet-ml/opik · README（定位、集成面、许可与自托管，2026-12-06 直抓）
    url: https://github.com/comet-ml/opik
    kind: repo
  - label: comet-ml/opik · Releases（变更记录，2026-12-06 直抓）
    url: https://github.com/comet-ml/opik/releases
    kind: changelog
  - label: comet-ml/opik · LICENSE（Apache-2.0）
    url: https://github.com/comet-ml/opik/blob/main/LICENSE
    kind: repo

link:
  url: https://github.com/comet-ml/opik
  kind: official

last_verified: 2026-12-06
last_updated: 2026-12-06
lifecycle: active
confidence: verified

cn:
  origin: foreign
  origin_note: Comet / Opik（美国公司 Comet ML 的开源项目）。
  origin_note_en: Comet / Opik (open-source project of the US company Comet ML).
  direct: yes
  direct_note: 官方仓库 README、LICENSE、Releases 与文档站于 2026-12-06 可读；大陆网络未逐项实测。
  direct_note_en: The official repository README, LICENSE, Releases and documentation site were readable on 2026-12-06; mainland network reachability was not individually tested.
  filing: not-filed
  filing_note: 未见于网信办公示名单（2026-12-06 检索）。开发者向自托管平台，不据此认定合规。
  filing_note_en: Not in the CAC public registry (searched 2026-12-06). It is a developer-facing self-hostable platform; this is not a compliance finding.
  verified: 2026-12-06
---

## 一句话定位

**Opik 是可自托管的开源 LLM 观测与评测平台**：从开发期第一条 trace 到生产监控，tracing、评测、prompt 管理共用一套数据。

## 适合与不适合

适合需要把线上 trace 变成可回归评测、又要求数据留在自有环境的团队。它有 Python / TypeScript SDK、OpenTelemetry 接入与 MCP server，agent 侧改动较小。

不适合只想要单一托管红队服务、不愿自备 judge 模型凭据的场景。本档只记录能力面，不记录它测出来的分数。

## 实测记录

本档未跑自托管部署或评测延迟测试；结论只覆盖官方 README 声明的接入面、部署面与许可口径。

**实测建议**（三条，都指向官方页没给的东西）：

- Docker Compose 自托管后 trace、dataset 与 prompt 数据的实际落盘位置与备份路径
- online evaluation rules 的出分延迟、采样比例与失败重试
- MCP server 在 Claude Code / Cursor 中读取 trace 的权限边界

## 未知项清单

- 自托管的宿主机挂载路径与数据卷命名
- 在线评测的队列、worker 与失败重试机制
- RBAC / SSO、数据脱敏与保留策略的具体实现
- 云版与自托管在功能上的逐项差异

## 变更记录说明

无独立 changelog 页，变更记录见官方 Releases；本档以仓库 releases 与 2026-12-06 直抓的 README 为准。

## 相关条目

- [Langfuse](./langfuse.md) — 同为可自托管的开源观测评测平台；Langfuse 以 trace + prompt 版本管理为中心。
- [LangSmith](./langsmith.md) — 同为 tracing 与评测一体，但本体是 SaaS，自托管属企业能力。
