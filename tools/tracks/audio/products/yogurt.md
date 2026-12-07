---
id: yogurt
form: local-app
name: Yogurt
nameEn: Yogurt
vendor: Frigade
homepage: https://yogurt.so
mark: YG
license: 免费开源（MIT），无需账户；模型下载与更新检查会联网，会议数据留在本地。
licenseEn: Free and open source (MIT), no account required; model downloads and update checks use the network, meeting data stays local.

axes:
  model_access: >-
    本地自带模型：转写用 whisper.cpp，支持的 Mac 上用 Apple SpeechAnalyzer；英文与 24 种欧洲语言用 NVIDIA Parakeet，其他语言走 Whisper。摘要与跨会议问答由本地开放权重模型经 llama.cpp 运行。用户不直接选模型：安装时按机器内存自动挑（至少 8GB 内存，16GB 以上通常能用更大的摘要模型）。全部模型首次下载后可离线跑。
  runtime: >-
    Mac（Apple silicon，macOS 14.4+）、Windows 10 2004+ 64 位、Ubuntu 22.04+ 64 位桌面应用；Mac 可 Homebrew 安装。录音先在本机缓存，转写慢的机器改为会后转写。Windows / Linux 用私有日历链接接日历；说话人识别在 Zoom / Teams / Meet 上可用。
  local_files: >-
    以本机麦克风与系统音频为输入，读取日历链接（若用户提供）；不扫描工作区代码。录音、转写、笔记、设置与模型都存在本机：Mac 在 ~/Library/Application Support/Yogurt，Windows 在 %APPDATA%\Yogurt，Linux 在 ~/.config/Yogurt（或 $XDG_CONFIG_HOME/Yogurt）。可在设置里关掉保存音频。
  background: >-
    会议进行中实时转写；机器不够快时改为会后自动转写与摘要，属于本地异步处理。没有云端队列或跨设备后台任务，也没有"关机后继续跑"的服务端。
  tools: >-
    内置本地 MCP server：开启后本机其他应用可读取笔记、转写、保存的音频与每场会议的日历详情（含与会者姓名与邮箱）。支持自定义词表纠正人名术语。没有通用插件市场，也没有把笔记推送到外部 SaaS 的官方连接器。
  context: >-
    可跨会议问答并给出来源引用；这是它对"长期上下文"的主要形态。官方未公开上下文窗口、可索引会议数或向量库细节，不能按通用大模型上下文估算。会议数据规模取决于本机磁盘与所选摘要模型。
  permissions: >-
    需要麦克风与系统音频采集权限；Mac 上说话人识别用到日历/联系人信息，Windows / Linux 由用户提供私有日历链接。开启本地 MCP server 意味着本机应用能读到会议全文与参会者邮箱——分享机器或多人共用账户时要单独评估。录音同意由用户自行遵守当地法律，官方明确提醒。
  fit: >-
    适合：客户通话、咨询、法律、董事会等音频不能上云的会议；想要免账户、免机器人入会、数据留在本机的团队。 不适合：需要多人实时协作编辑纪要、跨设备云同步、手机端 App、或非会议场景的通用听写；最低 8GB 内存、磁盘空间要够放本地模型。

pitfalls:
  - 转写准确率依赖机器：太慢的机器会退到更小的 Whisper 模型，非英语错误更明显
  - 本地 MCP server 一旦开启，本机应用可读会议全文与参会者邮箱，别在共享机器上随手开
  - 说话人识别依赖 Zoom / Teams / Meet 与平台支持；其他会议源未承诺
  - "无机器人入会"指不往会议里派 bot，但仍需本机采集音频，录音同意义务在使用者
tags: [本地优先, 会议笔记, 离线转写, MIT, MCP, 桌面应用]
related: [otter, fireflies-ai, wispr-flow, whisper]

sources:
  - label: Yogurt · 官网
    url: https://yogurt.so
    kind: official
  - label: Yogurt · GitHub README（能力/隐私/存储路径）
    url: https://github.com/FrigadeHQ/yogurt
    kind: official
  - label: Yogurt · GitHub Releases（各平台安装包与变更记录）
    url: https://github.com/FrigadeHQ/yogurt/releases
    kind: changelog
  - label: Yogurt · LICENSE（MIT）
    url: https://github.com/FrigadeHQ/yogurt/blob/main/LICENSE
    kind: official

last_verified: 2026-12-06
last_updated: 2026-12-06
lifecycle: active
confidence: verified
cn:
  origin: foreign
  origin_note: Yogurt（美国，Frigade）。
  origin_note_en: Yogurt (US, Frigade).
  direct: yes
  direct_note: yogurt.so 与 GitHub README 于 2026-12-06 可读；安装包下载与大陆网络体验未逐项实测。
  direct_note_en: yogurt.so and the GitHub README were readable on 2026-12-06; installer downloads and mainland network experience were not individually tested.
  filing: not-filed
  filing_note: 未见于网信办公示名单（2026-12-06 检索）。产品为本地桌面应用，是否面向大陆提供更新与模型下载服务未验证，不据此认定合规。
  filing_note_en: Not in the CAC public registry (searched 2026-12-06). It is a local desktop app; mainland availability of updates and model downloads was not verified; this is not a compliance finding.
  verified: 2026-12-06
---

## 一句话定位

**Yogurt 是「不派机器人入会、会议数据全留本机」的开源会议笔记桌面应用**：本机录音、本机转写、本机摘要，首次下载模型后可离线使用；开启本地 MCP server 后，本机其他应用也能读你的笔记与转写。

## 适合与不适合

适合：客户通话、咨询、法律、董事会音频不能上云的场景；要免账户、离线、数据留本机。
不适合：多人实时协作编辑纪要、跨设备云同步、手机端 App；或机器低于 8GB 内存、磁盘放不下本地模型。

## 实测记录

本档未跑转写准确率、说话人识别与延迟测试；结论只覆盖官方公开的能力面、隐私面与平台面。

**实测建议**（三条，都指向官方页没给的东西）：

- **中文与中英混说的转写准确率**：官方强调英文与 24 种欧洲语言用 Parakeet，其他语言走 Whisper，中文实际表现要按你的麦克风与口音实测
- **实时转写 vs 会后转写的切换门槛**：官方说慢机器会后转写，但没给机型阈值
- **本地 MCP server 的实际读取范围**：开启前用一台测试机确认哪些应用能读到参会者邮箱

## 未知项清单

- 可跨会议问答的会议数上限、向量库与上下文窗口
- 各平台安装包在大陆的下载可用性与更新服务稳定性
- 非 Zoom / Teams / Meet 会议源的说话人识别表现

## 相关条目

- [Otter](./otter.md) — 云端会议转写与机器人入会，数据留云侧；Yogurt 走本地路线。
- [Fireflies](../office/products/fireflies-ai.md) — 会议助手 SaaS，与 Yogurt 的本地优先定位相反。
- [Wispr Flow](./wispr-flow.md) — 输入层听写，不是会议笔记；两者都强调本地与隐私。
- [Whisper](./whisper.md) — Yogurt 转写链路用到的开源基座对照。
