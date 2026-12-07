# AI 工具（ai-handbook / tools）

> English version: [README.en.md](./README.en.md)

**AI 工具图谱** · 纯 Markdown · 开源

记录 **AI 工具**（编码 agent、对话助手、图像/视频/音频创作、agent 框架、MCP 工具……）
的能力边界、运行位置与官方证据，都按同一组问题来写，让选型变成可回溯的判断而不是感觉。

这个仓库**只存数据，不出结论页面**。结论层由 tools.specul.com 站点消费。
内容按 **10 大类**组织：

| 大类 | 主题 |
|---|---|
| `coding` | AI 编程——装在编辑器 / 终端 / 厂商云上，面向代码库自主干活的编码 agent |
| `chat` | AI 对话助手——通用聊天产品，含国产 |
| `image` · `video` · `audio` | AI 创作——图像、视频、音频与语音 |
| `research` · `automation` | AI 搜索与研究、自动化与工作流 |
| `framework` | Agent 框架与运行时——你拿来自己搭 agent 的底座 |
| `mcp` | 给 AI 装的工具——MCP 服务器 |
| `runner` | 本地模型运行器 |

**为什么叫 atlas**：不是给你一堆工具名，是给你一张能给 287 个对象定位的地图。

**三族分组**（首页卡片分组，不是目录层）：找现成的（coding / chat / image / video / audio /
research / automation）· 自己搭（framework / runner）· 接上与跑起来（mcp）。三类东西该问的问题不同，不做横向排名。

大类定义与边界裁决见 [categories.md](./categories.md)。

---

## 这不是又一份 awesome list

同类项目通常是一串链接。本仓库走的是另一条路：

| 常见做法 | 本仓库 |
|---|---|
| 按 star / 流行度排序 | **不给总分排名** |
| 抄官网宣传语 | 只记官方源可核验的能力边界 |
| 没查到就留空 | **「未知」是合法答案**，并说明为什么 |
| 一份名单 | **固定 8 维度 × 287 个对象**，可横向对比 |
| 链接失效无人知 | 每条判断挂官方源，附核验日期 |

**核验快照，不冒充实时实测。**

---

## 我该怎么读

这个仓有 250 份档案，但大多数人不需要全看。按你手里那个具体问题走：

| 你要解决什么 | 走哪条路 |
|---|---|
| 「我该用哪个编码 agent」 | [`tracks/coding/`](./tracks/coding/)，先分清 IDE / CLI / 厂商云三种形态 |
| 「我想找个对话助手 / 创作工具」 | [`tracks/chat/`](./tracks/chat/) · [`tracks/image/`](./tracks/image/) · [`tracks/video/`](./tracks/video/) · [`tracks/audio/`](./tracks/audio/)，每份档案的「商用许可」一行先看 |
| 「我要自己搭一个 agent」 | 直接去 [`tracks/framework/`](./tracks/framework/)，看状态怎么存、上下文怎么压、权限给到哪一档 |
| 「我的 agent 需要连外部东西」 | [`tracks/mcp/`](./tracks/mcp/)，MCP 服务器生态 |
| 「我想比较两个东西到底差在哪」 | 先读 [`axes/`](./axes/) 里那 8 个维度分别问什么，再横向对着看 |

有个坑值得先说：现成工具和自己搭的底座不是一回事。
前者问「哪个好用」，后者问「底座怎么搭」。混在一起比，比出来的结论没有意义。

站上的版本：<https://tools.specul.com/>

### 带文件练习

四个双语流程附虚构输入、设计参考答案和验收方法，下载源位于 [samples/](./samples/README.md)。参考答案不代表 OCR、ASR 或产品实测。

- [PDF / 扫描页转表格](./guides/playbook-pdf-table.md)：前导零、换行单元格、缺失单价与金额复算。
- [多表合并](./guides/playbook-table-merge.md)：主键、完全重复、冲突、歧义日期与未匹配项。
- [文档审阅](./guides/playbook-document-review.md)：版本定位、单位变化、否定条件与内部冲突。
- [会议录音整理](./guides/playbook-meeting-notes.md)：合成 WAV、转写核对、提议/决定与行动项状态。

---

## 这个仓库的方法论

一句话：**不让没有实测的东西看起来像有结论。**

四条核心规则：

| 规则 | 做法 |
|---|---|
| **放弃总分** | 没有统一输入、预算、环境下的复现实测，就不给总分排名 |
| **同一套问题** | 所有对象都回答同样的 8 个问题，不自创一套说法 |
| **未知是合法答案** | 查不到就写「未知」+ 原因，绝不推测填充 |
| **每条判断挂证据** | 判断能回到官方一手源，区分发布 / 核验 / 生效三种时间语义 |

完整方法论见 [METHODOLOGY.md](./METHODOLOGY.md)。

---

## 快速上手

### 我想查一个工具的能力边界

1. 在 [axes/](./axes/) 看 8 个维度分别问什么
2. 在对应大类的 `products/` 找条目（大类定义见 [categories.md](./categories.md)）
3. 点条目里的 `sources` 回官方原文

### 我想新增一个工具

1. 读 [SCHEMA.md](./SCHEMA.md) 了解字段格式（v2：目录=大类、`form:` 8 值）
2. 复制同大类任意条目作为模板
3. 按 [axes/](./axes/) 的判定标准填 8 个维度
4. 提 PR，附上你读过的官方源链接

### 我想修正一条数据

直接开 Issue，标明条目 id + 字段名 + 你的依据链接。
不接受无来源的修正。

### 我想跑一轮实测

读对应大类的 `protocols/_protocol.md`（编码向 / 框架向 / MCP 向三套协议），按协议跑。

---

## 目录结构

```
tools/（ai-handbook 子树）
├── METHODOLOGY.md              方法论总纲
├── SCHEMA.md                   数据格式规范（v2）
├── categories.md               10 大类定义与边界裁决
├── CONTRIBUTING.md             贡献指引
├── SOURCES.md                  来源索引
├── axes/                       8 个维度的定义与判定标准（含消费级读法）
│   ├── model-access.md         模型与开放条件
│   ├── runtime.md              运行位置
│   ├── local-files.md          本地文件
│   ├── background.md           关机后的任务
│   ├── tools.md                工具与扩展
│   ├── context.md              上下文与记忆
│   ├── permissions.md          权限与限制
│   └── fit.md                  适合什么任务
├── tracks/
│   ├── coding/                 AI 编程大类
│   │   ├── _category.md        大类收录声明（标准 + 形态判据 + 对象表）
│   │   └── products/           42 个对象
│   ├── chat/                   AI 对话助手（21 个对象）
│   ├── image/ · video/ · audio/  AI 创作三大类（15 + 14 + 17 个对象）
│   ├── framework/              Agent 框架与运行时（44 个对象）
│   ├── mcp/                    MCP 生态（多 3 个特有维度，33 个对象）
│   └── research/ · automation/ · runner/  AI 搜索与研究、自动化、本地运行器（11 + 23 + 21 个对象）
├── protocols/                  实测协议（coding / framework / mcp 三套）
├── scripts/                    校验脚本（validate / audit / quality）
└── CHANGELOG.md                数据层更新记录
```

### framework 大类的 family 分组

framework 的 31 个对象按**抽象层**分三组，这是本站对该大类最重要的一条判别依据：

| family | 含义 | 对象 |
|---|---|---|
| `coding-base` | 直接面向编程任务的底座 | Claude Agent SDK · Codex SDK · OpenAI Agents SDK · Pydantic AI · smolagents · Open Interpreter |
| `orchestration` | 编排 / 图执行框架 | CrewAI · Google ADK · LangGraph · LlamaIndex · Microsoft Agent Framework · AG2 · Mastra · MetaGPT · Agno · Semantic Kernel |
| `general-harness` | 通用助手型或自带完整运行时 | Deep Agents · Hermes Agent · OpenHands · ElizaOS |

分组不是排名——同一层里不同框架解决的问题不同，不可直接比优劣。

---

## 数据可信度分级

每个条目有两个独立标记：

### `confidence` — 本站数据的可靠程度

| 值 | 含义 |
|---|---|
| `verified` | 8 个问题都有官方来源支撑，且核验日在 90 天内 |
| `partial` | 部分维度标为未知，或核验日超过 90 天 |
| `stale` | 官方已发布重大变化，本站尚未核验 |

### `lifecycle` — 对象本身的状态

这一条比 `last_verified` 更决定「你的数据明天还有没有用」。

| 值 | 含义 |
|---|---|
| `active` | 上游近 30 天有提交或版本发布 |
| `maintenance` | 上游近 90 天有更新，但节奏明显放缓 |
| `archived` | 上游已归档、停止更新或转移维护方 |
| `unknown` | 无 changelog / 无仓库可判断 |

**两者互不封顶**：产品停更，不等于资料没核过。`archived` 仍可以是 `verified`；页面会分别写「8 项已核」和「已归档」。

**为什么要单列**：一个对象即使今天刚核验过，
若上游已半年无更新，这条数据**明天就会失效**。

实例：某个开源 CLI 工具的仓库最后推送在 4 个月前——
这种信息必须显式记录，不能靠「核验日是新的」掩盖。

**引用本仓库数据时请同时带上 `confidence`、`lifecycle` 和 `last_verified`。**

---

## 已知边界

诚实地说明这个仓库**做不到**什么：

| 不做 | 原因 |
|---|---|
| 不给单一总分排名 | 缺少跨工具的统一实测，排名会误导 |
| 不推测未核验信息 | 「未知」比编造的数字有用 |
| 不做跨币种折算 | 汇率、区域、账户差异会被折算掩盖 |
| 不收录无官方文档的对象 | 无法核验的对象不进仓库 |
| 不做付费实测（当前） | 实测协议已就绪，未跑完前不发布结论 |
| 不保证覆盖完整 | 记录密度随各对象上游活跃度变化 |
| 数据可能过期 | 每条都带 `lifecycle` 与 `last_verified`，请一并核对 |

---

## 许可

内容采用 [CC BY 4.0](./LICENSE) 授权。

**使用要求**：署名「ai-coding-agent-atlas contributors」并链接回本仓库。
**产品名与商标归各权利方所有，本仓库与站点仅作识别与评论之用**（L3 声明，与全站页脚同一句口径）。

---

## 原始素材未入库

采集过程中抓取的网页正文快照（Cursor / Windsurf / Copilot 官网定价页与 changelog，
约 480KB）**未包含在本仓库**，原因是第三方网站内容的版权归属。

**这不影响可核验性**：每个条目都标注了对应的官方源 URL 与核验日期，
任何人都可以自行访问原文复核。

如需原始快照用于研究，请通过 Issue 联系。

---

## 关联项目

| 项目 | 说明 |
|---|---|
| **specul.com** | 品牌站（投机 · 推演） |
| **nav.specul.com** | 结论层：AI 站点导航 |
| **tools.specul.com** | 结论层：AI 工具 10 大类 |
| **learn.specul.com** | 结论层：AI 术语表 |
| **models.specul.com** | 结论层：本地部署量化模型索引 |
| **vg.specul.com** | 结论层：AI 做游戏 |

**方法论原型**：本仓库的「放弃总分 / 未知合法化 / 每条挂证据」三条规则
借鉴自 [AgentClash](https://aiagentclash.com/)，但问题清单与大类定义是本仓库独立设计。

<!-- INDEX:BEGIN generated, do not edit -->

## 内容索引

### AI 编程 —— 42 份

装在编辑器 / 终端 / 厂商云上，面向代码库自主干活的编码 agent。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [文心快码（Baidu Comate）](tracks/coding/products/baidu-comate.md) | 百度 | ide | verified | active |
| [Aider](tracks/coding/products/aider-cli.md) | Aider-AI | cli | verified | maintenance |
| [Aider Watch 模式](tracks/coding/products/aider.md) | Aider-AI | ide | verified | maintenance |
| [Amazon Q Developer](tracks/coding/products/amazon-q-developer.md) | AWS | ide | partial | maintenance |
| [Amp](tracks/coding/products/amp.md) | Amp Frontier Corporation（原 Sourcegraph，2025-12 分拆独立） | cli | verified | active |
| [Augment Code](tracks/coding/products/augment-code.md) | Augment Code | cloud | verified | active |
| [Bolt.new](tracks/coding/products/bolt-new.md) | StackBlitz | cloud | verified | active |
| [Claude Code CLI](tracks/coding/products/claude-code-cli.md) | Anthropic | cli | verified | active |
| [Claude Code IDE 扩展](tracks/coding/products/claude-code.md) | Anthropic | ide | verified | active |
| [Cline](tracks/coding/products/cline.md) | Cline Bot | ide | verified | active |
| [CodeBuddy](tracks/coding/products/codebuddy.md) | 腾讯云 | ide | verified | active |
| [Codex CLI](tracks/coding/products/codex-cli.md) | OpenAI | cli | verified | active |
| [Codex IDE 扩展](tracks/coding/products/codex-ide.md) | OpenAI | ide | verified | active |
| [Continue](tracks/coding/products/continue.md) | Continue | ide | verified | archived |
| [Crush](tracks/coding/products/crush.md) | Charm | cli | verified | active |
| [Cursor](tracks/coding/products/cursor.md) | Anysphere | ide | verified | active |
| [Cursor CLI](tracks/coding/products/cursor-cli.md) | Anysphere | cli | verified | active |
| [Devin](tracks/coding/products/devin.md) | Cognition | cloud | verified | active |
| [Devin Bots](tracks/coding/products/devin-bots.md) | Cognition | cloud | partial | active |
| [Droid](tracks/coding/products/factory-droid.md) | Factory AI | cli | verified | active |
| [Gemini CLI](tracks/coding/products/gemini-cli.md) | Google | cli | verified | active |
| [GitHub Copilot](tracks/coding/products/copilot.md) | GitHub / Microsoft | ide | verified | active |
| [GitHub Copilot CLI](tracks/coding/products/copilot-cli.md) | GitHub | cli | verified | active |
| [Google Antigravity](tracks/coding/products/google-antigravity.md) | Google | ide | verified | active |
| [Goose](tracks/coding/products/goose.md) | Agentic AI Foundation | cli | verified | active |
| [Jules](tracks/coding/products/jules.md) | Google | cloud | verified | active |
| [Junie](tracks/coding/products/junie.md) | JetBrains | ide | verified | active |
| [Kilo Code](tracks/coding/products/kilocode.md) | Kilo-Org | ide | verified | active |
| [Kiro](tracks/coding/products/kiro.md) | AWS | ide | verified | active |
| [Lovable](tracks/coding/products/lovable.md) | Lovable | cloud | verified | active |
| [Meta Muse](tracks/coding/products/meta-muse.md) | Meta | cloud | verified | active |
| [OpenAI Dot](tracks/coding/products/openai-dot.md) | OpenAI | cloud | verified | active |
| [OpenCode](tracks/coding/products/opencode.md) | OpenCode | cli | verified | active |
| [Qoder](tracks/coding/products/qoder.md) | 阿里云 | ide | verified | active |
| [Qoder CN（原通义灵码）](tracks/coding/products/qoder-cn.md) | 阿里云 | ide | verified | active |
| [Replit Agent](tracks/coding/products/replit-agent.md) | Replit | cloud | verified | active |
| [Trae](tracks/coding/products/trae.md) | 字节跳动 | ide | verified | active |
| [v0](tracks/coding/products/v0.md) | Vercel | cloud | verified | active |
| [Warp](tracks/coding/products/warp.md) | Warp | cli | verified | active |
| [Windsurf / Devin Desktop](tracks/coding/products/windsurf.md) | Cognition | ide | verified | active |
| [xAI Grok Bot](tracks/coding/products/grok-bot.md) | xAI | cloud | verified | active |
| [Zed](tracks/coding/products/zed.md) | Zed Industries | ide | verified | active |

### AI 对话助手 —— 23 份

通用聊天助手——网页 / 应用形态，含国产。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [豆包](tracks/chat/products/doubao-chat.md) | 字节跳动 | web | verified | active |
| [海螺AI](tracks/chat/products/hailuo-chat.md) | MiniMax（稀宇科技） | web | verified | active |
| [阶跃AI](tracks/chat/products/stepfun.md) | 阶跃星辰 | web | verified | active |
| [腾讯元宝](tracks/chat/products/yuanbao-chat.md) | 腾讯 | web | verified | active |
| [通义千问](tracks/chat/products/tongyi-qianwen.md) | 阿里巴巴 | web | verified | active |
| [文心](tracks/chat/products/wenxin.md) | 百度 | web | verified | active |
| [讯飞星火](tracks/chat/products/xinghuo-spark.md) | 科大讯飞 | web | verified | active |
| [智谱清言](tracks/chat/products/chatglm-chat.md) | 智谱 AI | web | verified | active |
| [ChatGPT](tracks/chat/products/chatgpt.md) | OpenAI | web | verified | active |
| [Claude（对话应用）](tracks/chat/products/claude-chat.md) | Anthropic | web | verified | active |
| [DeepSeek](tracks/chat/products/deepseek-chat.md) | 深度求索 | web | verified | active |
| [Gemini（对话应用）](tracks/chat/products/gemini-chat.md) | Google | web | verified | active |
| [Grok](tracks/chat/products/grok-chat.md) | xAI | web | verified | active |
| [HuggingChat](tracks/chat/products/huggingchat.md) | Hugging Face | web | verified | active |
| [Kimi](tracks/chat/products/kimi-chat.md) | 月之暗面 Moonshot AI | web | verified | active |
| [Le Chat](tracks/chat/products/le-chat.md) | Mistral AI | web | verified | active |
| [LibreChat](tracks/chat/products/librechat.md) | LibreChat AI | web | verified | active |
| [Manus](tracks/chat/products/manus.md) | Manus AI（Monica 团队） | web | verified | active |
| [Meta AI](tracks/chat/products/meta-ai.md) | Meta | web | verified | active |
| [Microsoft Copilot](tracks/chat/products/microsoft-copilot.md) | 微软 | web | verified | active |
| [Open WebUI](tracks/chat/products/open-webui.md) | Open WebUI 社区 | web | verified | active |
| [Poe](tracks/chat/products/poe.md) | Quora | web | verified | active |
| [Reka Chat（Reka Playground / Edge Chat）](tracks/chat/products/reka-chat.md) | Reka AI, Inc. | web | verified | active |

### AI 图像创作 —— 15 份

文生图与图像编辑产品。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [即梦](tracks/image/products/jimeng.md) | 字节跳动（剪映团队） | web | verified | active |
| [通义万相](tracks/image/products/tongyi-wanxiang.md) | 阿里巴巴 | web | verified | active |
| [Adobe Firefly](tracks/image/products/adobe-firefly.md) | Adobe | web | verified | active |
| [Clipdrop](tracks/image/products/clipdrop.md) | Jasper（原 InitML，2023 并入 Stability AI，2024-02 售予 Jasper） | web | verified | active |
| [FLUX（Black Forest Labs）](tracks/image/products/flux.md) | Black Forest Labs | cloud | verified | active |
| [Ideogram](tracks/image/products/ideogram.md) | Ideogram | web | verified | active |
| [Krea](tracks/image/products/krea.md) | Krea | web | verified | active |
| [Leonardo AI](tracks/image/products/leonardo-ai.md) | Leonardo（2024-07 被 Canva 收购） | web | verified | active |
| [Microsoft Designer](tracks/image/products/microsoft-designer.md) | 微软 | web | verified | active |
| [Midjourney](tracks/image/products/midjourney.md) | Midjourney, Inc. | web | verified | active |
| [Playground](tracks/image/products/playground.md) | AI Playground, Inc. | web | verified | active |
| [Recraft](tracks/image/products/recraft.md) | Recraft | web | verified | active |
| [SeaArt](tracks/image/products/seaart.md) | 海艺（成都海艺互娱） | web | verified | active |
| [Stability AI（Stable Image 平台）](tracks/image/products/stability-ai.md) | Stability AI | web | verified | active |
| [Tensor.Art](tracks/image/products/tensor-art.md) | ECHO INTERNATIONAL HK LIMITED（Tensor.Art） | web | verified | active |

### AI 视频创作 —— 14 份

文生视频、图生视频与 AI 视频编辑产品。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [海螺视频](tracks/video/products/hailuo-video.md) | MiniMax（稀宇科技） | web | verified | active |
| [可灵 Kling AI](tracks/video/products/kling.md) | Kling AI Pte. Ltd.（快手） | web | verified | active |
| [D-ID](tracks/video/products/d-id.md) | D-ID | web | verified | active |
| [Genmo](tracks/video/products/genmo.md) | Genmo | web | verified | active |
| [HeyGen](tracks/video/products/heygen.md) | HeyGen | web | verified | active |
| [Higgsfield](tracks/video/products/higgsfield.md) | Higgsfield AI | web | verified | active |
| [invideo AI](tracks/video/products/invideo.md) | invideo | web | verified | active |
| [Luma（Dream Machine）](tracks/video/products/luma.md) | Luma AI | web | verified | active |
| [Pika](tracks/video/products/pika.md) | Pika Labs | web | verified | active |
| [PixVerse](tracks/video/products/pixverse.md) | 爱诗科技 | web | verified | active |
| [Runway](tracks/video/products/runway.md) | Runway AI, Inc. | web | verified | active |
| [Synthesia](tracks/video/products/synthesia.md) | Synthesia | web | verified | active |
| [Veo（Google）](tracks/video/products/veo.md) | Google | cloud | verified | active |
| [Vidu](tracks/video/products/vidu.md) | 生数科技（清华系） | web | verified | active |

### AI 音频与语音 —— 19 份

语音合成（TTS）、音乐生成、语音转写产品。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [魔音工坊](tracks/audio/products/moyin.md) | 出门问问 | web | verified | active |
| [AIVA](tracks/audio/products/aiva.md) | AIVA Limited | web | verified | active |
| [AssemblyAI](tracks/audio/products/assemblyai.md) | AssemblyAI | cloud | verified | active |
| [Cartesia](tracks/audio/products/cartesia.md) | Cartesia AI, Inc. | web | verified | active |
| [CosyVoice](tracks/audio/products/cosyvoice.md) | 阿里 FunAudioLLM（开源） | local-app | verified | active |
| [Deepgram](tracks/audio/products/deepgram.md) | Deepgram | cloud | verified | active |
| [ElevenLabs](tracks/audio/products/elevenlabs.md) | ElevenLabs | web | verified | active |
| [F5-TTS](tracks/audio/products/f5-tts.md) | SWivid / 上交 X-LANCE 等（开源） | local-app | verified | active |
| [fish audio](tracks/audio/products/fish-audio.md) | fish.audio | web | verified | active |
| [MiniMax Audio（海螺语音）](tracks/audio/products/minimax-audio.md) | MiniMax（稀宇科技） | web | verified | active |
| [Murf](tracks/audio/products/murf.md) | Murf AI | web | verified | active |
| [Otter.ai](tracks/audio/products/otter.md) | Otter.ai | web | verified | active |
| [Resemble AI](tracks/audio/products/resemble.md) | Resemble AI | web | verified | active |
| [Soundraw](tracks/audio/products/soundraw.md) | SOUNDRAW Inc. | web | verified | active |
| [Suno](tracks/audio/products/suno.md) | Suno Inc. | web | verified | active |
| [Udio](tracks/audio/products/udio.md) | Udio | web | verified | active |
| [Whisper](tracks/audio/products/whisper.md) | OpenAI（开源） | local-app | verified | active |
| [Wispr Flow](tracks/audio/products/wispr-flow.md) | Wispr Flow | web | verified | active |
| [Yogurt](tracks/audio/products/yogurt.md) | Frigade | local-app | verified | active |

### AI 搜索与研究 —— 11 份

主打「带引用的答案」的搜索与研究产品。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [秘塔 AI 搜索](tracks/research/products/metaso.md) | 秘塔科技（上海秘塔网络科技） | web | verified | active |
| [天工 AI 搜索](tracks/research/products/tiangong.md) | 昆仑万维 | web | verified | active |
| [Andi Search](tracks/research/products/andi.md) | Andi | web | verified | active |
| [Consensus](tracks/research/products/consensus.md) | Consensus | web | verified | active |
| [Devv](tracks/research/products/devv.md) | Devv AI | web | verified | active |
| [Elicit](tracks/research/products/elicit.md) | Elicit | web | verified | active |
| [Genspark](tracks/research/products/genspark.md) | Genspark | web | verified | active |
| [Kagi](tracks/research/products/kagi.md) | Kagi | web | verified | active |
| [NotebookLM](tracks/research/products/notebooklm.md) | Google | web | verified | active |
| [Perplexity](tracks/research/products/perplexity.md) | Perplexity AI | web | verified | active |
| [You.com](tracks/research/products/you-com.md) | You.com | web | verified | active |

### AI 自动化与工作流 —— 24 份

可视化搭 AI 应用 / 跑自动化工作流的平台。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [扣子 / Coze](tracks/automation/products/coze.md) | 字节跳动 | web | verified | active |
| [Activepieces](tracks/automation/products/activepieces.md) | Activepieces Inc. | web | verified | active |
| [AutoGPT（现 Experts AI 团队平台）](tracks/automation/products/autogpt.md) | AutoGPT（Determinist Ltd 运营） | web | verified | active |
| [Bedrock Agents / AgentCore](tracks/automation/products/bedrock-agents.md) | AWS | web | verified | active |
| [Botpress](tracks/automation/products/botpress.md) | Botpress | web | verified | active |
| [Dify](tracks/automation/products/dify.md) | LangGenius（国产出海） | web | verified | active |
| [FastGPT](tracks/automation/products/fastgpt.md) | labring（环际云，国产） | web | verified | active |
| [Flowise](tracks/automation/products/flowise.md) | FlowiseAI, Inc. | web | verified | active |
| [Google Opal](tracks/automation/products/opal.md) | Google Labs | web | partial | archived |
| [Gumloop](tracks/automation/products/gumloop.md) | Gumloop | web | verified | active |
| [Langflow](tracks/automation/products/langflow.md) | DataStax（原 Langflow AI） | web | verified | active |
| [Lindy](tracks/automation/products/lindy.md) | Lindy | web | verified | active |
| [Make](tracks/automation/products/make.md) | Make（原 Integromat） | web | verified | active |
| [MaxKB](tracks/automation/products/maxkb.md) | 飞致云（国产） | web | verified | active |
| [Microsoft Copilot Studio](tracks/automation/products/copilot-studio.md) | Microsoft | web | verified | active |
| [Microsoft Power Automate](tracks/automation/products/power-automate.md) | Microsoft | web | verified | active |
| [n8n](tracks/automation/products/n8n.md) | n8n GmbH | web | verified | active |
| [Pipedream（Connect / Workflows）](tracks/automation/products/pipedream.md) | Pipedream | web | verified | active |
| [Relevance AI](tracks/automation/products/relevance-ai.md) | Relevance AI（悉尼） | web | verified | active |
| [Salesforce Agentforce](tracks/automation/products/agentforce.md) | Salesforce | web | verified | active |
| [SmythOS](tracks/automation/products/smythos.md) | SmythOS | web | partial | maintenance |
| [Vertex AI Agent Builder（Gemini Enterprise 平台线）](tracks/automation/products/vertex-agent-builder.md) | Google | web | verified | active |
| [Voiceflow](tracks/automation/products/voiceflow.md) | Voiceflow | web | verified | active |
| [Zapier](tracks/automation/products/zapier.md) | Zapier | web | verified | active |

### Agent 框架与运行时 —— 44 份

拿它拼自己的 agent：状态存哪、上下文怎么压、权限给到哪一档。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [AG2](tracks/framework/products/ag2.md) | ag2ai | harness | verified | active |
| [AgentScope](tracks/framework/products/agentscope.md) | 阿里巴巴（魔搭社区） | harness | verified | active |
| [Agno（原 Phidata）](tracks/framework/products/agno.md) | Agno Inc. | harness | verified | active |
| [Claude Agent SDK](tracks/framework/products/claude-agent-sdk.md) | Anthropic | harness | verified | active |
| [Codex SDK](tracks/framework/products/codex-sdk.md) | OpenAI | harness | verified | active |
| [CopilotKit](tracks/framework/products/copilotkit.md) | CopilotKit | harness | verified | active |
| [CrewAI](tracks/framework/products/crewai.md) | CrewAI Inc | harness | verified | active |
| [Deep Agents](tracks/framework/products/deepagents.md) | LangChain | harness | verified | active |
| [Drake](tracks/framework/products/drake.md) | Robot Locomotion Group / MIT | harness | verified | active |
| [DSPy](tracks/framework/products/dspy.md) | Stanford NLP / Databricks | harness | verified | active |
| [ElizaOS（Eliza）](tracks/framework/products/elizaos.md) | ElizaOS 社区（Eliza Research） | harness | verified | active |
| [Gazebo Sim](tracks/framework/products/gazebo.md) | Open Robotics | local-app | verified | active |
| [Genesis](tracks/framework/products/genesis.md) | Genesis Embodied AI | harness | verified | active |
| [Google ADK（Agent Development Kit）](tracks/framework/products/google-adk.md) | Google | harness | verified | active |
| [Haystack](tracks/framework/products/haystack.md) | deepset | harness | verified | active |
| [Hermes Agent](tracks/framework/products/hermes-agent.md) | Nous Research | harness | verified | active |
| [Isaac Lab](tracks/framework/products/isaac-lab.md) | NVIDIA | harness | verified | active |
| [Isaac Sim](tracks/framework/products/isaac-sim.md) | NVIDIA | local-app | verified | active |
| [LangChain](tracks/framework/products/langchain.md) | LangChain, Inc. | harness | verified | active |
| [LangChain4j](tracks/framework/products/langchain4j.md) | LangChain4j 社区 | harness | verified | active |
| [LangGraph](tracks/framework/products/langgraph.md) | LangChain Inc | harness | verified | active |
| [LeRobot](tracks/framework/products/lerobot.md) | Hugging Face | harness | verified | active |
| [Letta / MemGPT](tracks/framework/products/letta.md) | Letta, Inc. | harness | verified | active |
| [LlamaIndex Framework](tracks/framework/products/llamaindex.md) | LlamaIndex（run-llama） | harness | verified | active |
| [Mastra](tracks/framework/products/mastra.md) | Mastra AI | harness | verified | active |
| [MetaGPT](tracks/framework/products/metagpt.md) | DeepWisdom（深度赋智，国产） | harness | partial | maintenance |
| [Microsoft Agent Framework](tracks/framework/products/microsoft-agent-framework.md) | Microsoft | harness | verified | active |
| [MoveIt 2](tracks/framework/products/moveit2.md) | MoveIt | harness | verified | active |
| [MuJoCo](tracks/framework/products/mujoco.md) | Google DeepMind | harness | verified | active |
| [Nav2](tracks/framework/products/nav2.md) | ROS Navigation | harness | verified | active |
| [Open Interpreter](tracks/framework/products/open-interpreter.md) | Open Interpreter（开源社区） | harness | verified | active |
| [OpenAI Agents SDK](tracks/framework/products/openai-agents-sdk.md) | OpenAI | harness | verified | active |
| [OpenHands Agent Canvas](tracks/framework/products/openhands.md) | OpenHands（All-Hands-AI） | harness | verified | active |
| [PyBullet](tracks/framework/products/pybullet.md) | Bullet Physics | harness | verified | active |
| [Pydantic AI](tracks/framework/products/pydantic-ai.md) | Pydantic | harness | verified | active |
| [ROS 2](tracks/framework/products/ros2.md) | Open Robotics | harness | verified | active |
| [Semantic Kernel（SK）](tracks/framework/products/semantic-kernel.md) | Microsoft | harness | verified | active |
| [smolagents](tracks/framework/products/smolagents.md) | Hugging Face | harness | verified | active |
| [Spring AI](tracks/framework/products/spring-ai.md) | Spring（VMware/Broadcom） | harness | verified | active |
| [Strands Agents SDK](tracks/framework/products/strands-agents.md) | AWS | harness | verified | active |
| [SWE-agent](tracks/framework/products/swe-agent.md) | Princeton / Stanford（学术团队） | harness | verified | active |
| [Vercel AI SDK 7](tracks/framework/products/vercel-ai-sdk.md) | Vercel | harness | verified | active |
| [Vercel eve（1.0）](tracks/framework/products/vercel-eve.md) | Vercel | harness | partial | active |
| [Webots](tracks/framework/products/webots.md) | Cyberbotics | local-app | verified | active |

### 给 AI 装的工具 —— 33 份

MCP 服务器与工具生态。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [1Password Environments MCP Server](tracks/mcp/products/1password-mcp.md) | 1Password | mcp | verified | active |
| [Atlassian Remote MCP Server（Jira/Confluence）](tracks/mcp/products/atlassian-mcp.md) | Atlassian | mcp | verified | active |
| [Brave Search MCP Server](tracks/mcp/products/brave-search-mcp.md) | Brave | mcp | verified | active |
| [Browserbase MCP Server](tracks/mcp/products/browserbase-mcp.md) | Browserbase | mcp | verified | active |
| [Chrome DevTools MCP](tracks/mcp/products/chrome-devtools-mcp.md) | Google（Chrome DevTools 团队） | mcp | verified | active |
| [Cloudflare MCP Server](tracks/mcp/products/cloudflare-mcp.md) | Cloudflare | mcp | verified | active |
| [Context7](tracks/mcp/products/context7.md) | Upstash | mcp | verified | active |
| [Datadog MCP Server](tracks/mcp/products/datadog-mcp.md) | Datadog | mcp | verified | active |
| [Everything MCP Server](tracks/mcp/products/everything.md) | Model Context Protocol | mcp | verified | active |
| [Exa MCP Server](tracks/mcp/products/exa-mcp.md) | Exa | mcp | verified | active |
| [Fetch MCP Server](tracks/mcp/products/fetch.md) | Model Context Protocol | mcp | verified | active |
| [Figma MCP Server](tracks/mcp/products/figma-mcp.md) | Figma | mcp | verified | active |
| [Filesystem MCP Server](tracks/mcp/products/filesystem.md) | Model Context Protocol | mcp | verified | active |
| [Firecrawl MCP Server](tracks/mcp/products/firecrawl-mcp.md) | Firecrawl | mcp | verified | active |
| [Git MCP Server](tracks/mcp/products/git.md) | Model Context Protocol | mcp | verified | active |
| [GitHub MCP Server](tracks/mcp/products/github-mcp.md) | GitHub | mcp | verified | active |
| [Grafana MCP Server](tracks/mcp/products/grafana-mcp.md) | Grafana Labs | mcp | verified | active |
| [Intercom MCP Server](tracks/mcp/products/intercom-mcp.md) | Intercom | mcp | verified | active |
| [Knowledge Graph Memory Server](tracks/mcp/products/memory.md) | Model Context Protocol | mcp | verified | active |
| [Linear MCP](tracks/mcp/products/linear-mcp.md) | Linear | mcp | verified | active |
| [MongoDB MCP Server](tracks/mcp/products/mongodb-mcp.md) | MongoDB | mcp | verified | active |
| [Neon MCP Server](tracks/mcp/products/neon-mcp.md) | Neon | mcp | verified | active |
| [Notion MCP](tracks/mcp/products/notion-mcp.md) | Notion | mcp | verified | active |
| [Playwright MCP Server](tracks/mcp/products/playwright.md) | Microsoft | mcp | verified | active |
| [Sentry MCP / Toolkit](tracks/mcp/products/sentry-mcp.md) | Sentry | mcp | verified | active |
| [Sequential Thinking MCP Server](tracks/mcp/products/sequential-thinking.md) | Model Context Protocol | mcp | verified | active |
| [Serena](tracks/mcp/products/serena.md) | oraios | mcp | verified | active |
| [Shopify Dev MCP Server](tracks/mcp/products/shopify-mcp.md) | Shopify | mcp | verified | active |
| [Slack MCP Server](tracks/mcp/products/slack-mcp.md) | Slack（Salesforce） | mcp | verified | active |
| [Stripe Agent Toolkit / MCP](tracks/mcp/products/stripe-mcp.md) | Stripe | mcp | verified | active |
| [Supabase MCP](tracks/mcp/products/supabase-mcp.md) | Supabase | mcp | verified | active |
| [Time MCP Server](tracks/mcp/products/time.md) | Model Context Protocol | mcp | verified | active |
| [Zapier MCP](tracks/mcp/products/zapier-mcp.md) | Zapier | mcp | verified | active |

### 本地模型运行器 —— 21 份

在自己机器上跑开源模型的桌面应用。

| 名字 | 厂商 | 形态 | 数据可信度 | 上游状态 |
|---|---|---|---|---|
| [Docker Model Runner](tracks/runner/products/docker-model-runner.md) | Docker | local-app | verified | active |
| [ExLlamaV3](tracks/runner/products/exllamav3.md) | turboderp-org | cli | verified | active |
| [GPT4All](tracks/runner/products/gpt4all.md) | Nomic AI | local-app | partial | maintenance |
| [Jan](tracks/runner/products/jan.md) | Menlo Research | local-app | verified | active |
| [KoboldCpp](tracks/runner/products/koboldcpp.md) | LostRuins（KoboldAI 社区） | local-app | verified | active |
| [Lemonade](tracks/runner/products/lemonade.md) | AMD / Lemonade 社区 | local-app | verified | active |
| [llama.cpp](tracks/runner/products/llama-cpp.md) | ggml-org | cli | verified | active |
| [LlamaEdge](tracks/runner/products/llamaedge.md) | LlamaEdge 社区（WasmEdge / Second State 生态） | cli | partial | maintenance |
| [LM Studio](tracks/runner/products/lm-studio.md) | Element Labs | local-app | verified | active |
| [LocalAI](tracks/runner/products/localai.md) | Mudler T.（mudler） | cli | verified | active |
| [MLC LLM](tracks/runner/products/mlc-llm.md) | MLCEngine（CMU 系，mlc-ai） | cli | verified | active |
| [MLX（mlx-lm）](tracks/runner/products/mlx.md) | Apple | cli | verified | active |
| [Msty](tracks/runner/products/msty.md) | Msty（CloudStack, LLC） | local-app | verified | active |
| [NVIDIA TensorRT-LLM](tracks/runner/products/tensorrt-llm.md) | NVIDIA | cli | verified | active |
| [Ollama](tracks/runner/products/ollama.md) | Ollama Inc. | cli | verified | active |
| [OpenVINO](tracks/runner/products/openvino.md) | Intel | cli | verified | active |
| [SGLang](tracks/runner/products/sglang.md) | LMSYS / sgl-project | cli | verified | active |
| [TabbyAPI](tracks/runner/products/tabbyapi.md) | Royal Lab（theroyallab） | cli | verified | active |
| [Text Generation Inference（TGI）](tracks/runner/products/tgi.md) | Hugging Face | cli | partial | archived |
| [text-generation-webui / textgen](tracks/runner/products/text-generation-webui.md) | oobabooga | local-app | partial | maintenance |
| [vLLM](tracks/runner/products/vllm.md) | vLLM 项目（PyTorch 基金会） | cli | verified | active |


<!-- INDEX:END -->

## 实测规模（A8）

<!-- STATS:BEGIN generated, do not edit -->
| 项 | 实测值 |
|---|---|
| 档案总数 | 287 份 |
| 大类分布 | coding 42 · chat 23 · image 15 · video 14 · audio 19 · research 11 · office 15 · automation 24 · framework 44 · mcp 33 · runner 21 · safety 26 |
| 形态分布（form） | web 109 · harness 41 · mcp 33 · cli 30 · cloud 29 · local-app 25 · ide 19 · app 1 |
| 对比维度 | 8 维（mcp 大类另加传输 / 认证 / 范围 3 维） |
<!-- STATS:END -->
