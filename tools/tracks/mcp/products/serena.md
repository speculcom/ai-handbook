---
id: serena
form: mcp
name: Serena
vendor: oraios
homepage: https://oraios.github.io/serena
mark: SE
accent: "#5B8DEF"
license: >-
  按组件授权：SolidLSP（src/solidlsp）为 MIT，其余主体为 GPL-3.0-or-later；两者合并分发时整体按 GPL。
licenseEn: >-
  Per-component licensing: SolidLSP (src/solidlsp) is MIT, the rest is GPL-3.0-or-later; combined distributions are governed by the GPL.

axes:
  model_access: >-
    本身不调用模型，只把符号级检索与编辑工具经 MCP 交给客户端 LLM。默认用开源 LSP 后端，覆盖 40 多种语言；也可换付费 JetBrains 插件后端。选哪个模型完全在客户端。

  runtime: >-
    本机 Python 进程，用 uv 安装（uv tool install -p 3.13 serena-agent），由客户端给启动命令拉起；也可自行以 HTTP 模式启动后把 URL 交给客户端。部分语言要另装 language server。

  local_files: >-
    作用于客户端配置的项目目录：按符号查找、列引用、重命名、替换符号体、前后插入与安全删除。默认 LSP 后端只重命名符号；文件与目录移动、内联是 JetBrains 插件后端能力。

  background: >-
    按需调用的工具服务，不是云端常驻任务。跨会话记忆写在本地配置中，HTTP 模式可长期运行；关机后没有云端任务继续跑。是否随客户端会话保留由客户端决定。

  tools: >-
    符号检索、引用查找、重命名、符号体编辑与安全删除为核心；另有正则搜索、读写文件、列目录与执行 shell 命令等基础工具。在 Claude Code / Codex 等宿主中这些基础工具默认关闭。

  context: >-
    以符号关系替代整文件读取，减少无关上下文。内置 memory 系统可跨会话、用户与项目保存知识，也能关掉；配置分全局、启动命令、项目与模式多层。上下文窗口由客户端模型决定。

  permissions: >-
    继承客户端与本机用户权限：能读写项目文件、执行 shell 命令。工具集与提示词可用项目级 YAML 收紧。LSP 后端免费开源，JetBrains 后端为付费插件，交互调试仅后者提供。

  fit: >-
    适合大仓库里的跨文件改名、符号级导航与重构。不适合只想做纯文本搜索、或已有客户端内置文件工具够用的场景——基础工具在主流宿主里默认关闭。

pitfalls:
  - 以为 Serena 自带模型：它只提供工具，推理仍由你的 MCP 客户端完成
  - 把跨文件改名当全后端通用：文件与目录移动只在 JetBrains 插件后端
  - 照 MCP 市场里的旧命令安装：官方明确提示市场命令过时

mcp:
  transport: >-
    stdio：客户端配置启动命令 `serena` 后由客户端拉起。HTTP：自行启动服务并把 URL 交给客户端。v2 另有 REPL 式 agent 接口。

  auth: >-
    stdio 形态继承客户端用户权限，没有独立账号层。HTTP 模式官方 README 未说明内建认证，部署时应放在受控网络或代理之后。

  scope: >-
    作用于所配置的项目代码：符号检索、重命名、符号体编辑与安全删除，基础文件与 shell 工具可按配置开启。实际可写范围由项目配置与宿主权限共同决定。

tags: [编程, 检索, 读写, 本地, 多平台]
related: [claude-code, codex-cli]

sources:
  - label: Serena · 官方文档（安装、语言后端、工具与配置）
    url: https://oraios.github.io/serena/
    kind: docs
  - label: oraios/serena · README（能力面与许可口径，2026-12-06 直抓）
    url: https://github.com/oraios/serena
    kind: repo
  - label: oraios/serena · Releases（变更记录，2026-12-06 直抓）
    url: https://github.com/oraios/serena/releases
    kind: changelog
  - label: oraios/serena · LICENSE（组件分层许可）
    url: https://github.com/oraios/serena/blob/main/LICENSE
    kind: docs

link:
  url: https://oraios.github.io/serena
  kind: official

last_verified: 2026-12-06
last_updated: 2026-12-06
lifecycle: active
confidence: verified

cn:
  origin: foreign
  origin_note: oraios / Serena（开源项目，主体许可 GPL-3.0-or-later，SolidLSP 为 MIT）。
  origin_note_en: oraios / Serena (open source, GPL-3.0-or-later for the application and MIT for SolidLSP).
  direct: yes
  direct_note: 官方仓库 README、LICENSE、Releases 与文档站于 2026-12-06 可读；大陆网络未逐项实测。
  direct_note_en: The official repository README, LICENSE, Releases and documentation site were readable on 2026-12-06; mainland network reachability was not individually tested.
  filing: not-filed
  filing_note: 未见于网信办公示名单（2026-12-06 检索）。开发者向本地工具，不据此认定合规。
  filing_note_en: Not in the CAC public registry (searched 2026-12-06). It is a developer-facing local tool; this is not a compliance finding.
  verified: 2026-12-06
---

## 一句话定位

**Serena 是给编码 agent 用的 IDE 级 MCP 工具集**：用符号和引用关系读写代码，把跨文件改名、符号体替换这类操作压成一次工具调用。

## 适合与不适合

适合大仓库的符号级导航、跨文件重命名与重构，尤其当你已经用 Claude Code、Codex 等支持 MCP 的客户端。它不替你选模型，推理仍在客户端。

不适合只想做纯文本搜索的场景：它自带的文件读写、正则与 shell 基础工具在主流宿主里默认关闭，因为宿主已有同类能力。

## 实测记录

本档未跑真实仓库的重命名回归或 token 消耗测试；结论只覆盖官方 README 与文档声明的能力面、后端差异与许可口径。

**实测建议**（三条，都指向官方页没给的东西）：

- 跨文件改名在多语言 monorepo 里的完整率，尤其是 LSP 后端与 JetBrains 后端的差异
- 同一任务下启用 Serena 与只用客户端内置工具的 token 消耗对比
- HTTP 模式在局域网暴露时的认证与访问控制，需要自行补一层

## 未知项清单

- HTTP 模式是否已有内建认证机制（官方 README 未说明）
- 跨会话 memory 的具体存储路径与容量上限
- 大陆网络下语言服务器依赖下载与更新的稳定性

## 变更记录说明

无独立 changelog 页，变更记录见官方 Releases；本档以仓库 releases 与 2026-12-06 直抓的 README 为准。

## 相关条目

- [Fetch MCP Server](./fetch.md) — 同为给 agent 补能力的 MCP server，Serena 补的是符号级代码理解。
- [Filesystem MCP Server](./filesystem.md) — 文件系统方向的通用能力；Serena 的基础文件工具默认关闭。
