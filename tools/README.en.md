# AI Tools (ai-handbook / tools)

> 中文版：[README.md](./README.md)

**An atlas of AI tools** · plain Markdown · open source

Records the capability boundaries, runtime location and official evidence for
**AI tools** (coding agents, chat assistants, image/video/audio creation, agent
frameworks, MCP tools…), organized in one fixed coordinate
system, so that choosing becomes a traceable judgement rather than a hunch.

This repository **holds data only, it does not emit conclusion pages**. The conclusion layer
is consumed by tools.specul.com (v8 · since 2026-10-21 the content is reorganized into
**12 categories**; the former three divisions agents / harness / tools are retired):

| Category | Subject |
|---|---|
| `coding` | AI coding — agents living in editors, terminals, or a vendor cloud, working autonomously on codebases |
| `chat` | Chat assistants — general-purpose chat products, including Chinese ones |
| `image` · `video` · `audio` | AI creation — images, video, audio and voice |
| `research` · `automation` | AI search & research, automation & workflows |
| `framework` | Agent frameworks & runtimes — the base you use to build your own agent |
| `mcp` | Tools for your AI — MCP servers |
| `runner` | Local model runners |

**Why "atlas"**: not a pile of tool names, but a map that can place all 225 objects.

**Three families** (homepage card grouping, not a directory layer): ready-made (coding / chat /
image / video / audio / research / automation) · build-your-own (framework / runner) ·
plug-in-and-run (mcp). The three families answer different questions — no ranking across them.

Category definitions and boundary rulings: see [categories.md](./categories.md).

---

## This is not another awesome list

Projects of this kind are usually a column of links. This repository takes a different route:

| Common practice | This repository |
|---|---|
| Sorted by stars / popularity | **No overall rankings** |
| Copying vendor marketing copy | Only capability boundaries verifiable from official sources |
| Leaving it blank when not found | **"Unknown" is a valid answer**, with the reason given |
| One flat list | **The same 8 questions for every object**, so they can be compared |
| Nobody notices dead links | Every judgement cites an official source with a verification date |

**Verified snapshots, not a claim of live measurement.**

---

## How to read this

### Practice with files

Four bilingual workflows include fictional inputs, designed references and acceptance checks in [samples/](./samples/README.md). References are not OCR, ASR or product measurements.

- [PDF/scan to table](./guides/playbook-pdf-table.md): leading zeros, wrapped cells, missing prices and arithmetic.
- [Multi-table merging](./guides/playbook-table-merge.md): keys, duplicates, conflicts, ambiguous dates and unmatched records.
- [Document review](./guides/playbook-document-review.md): version locations, units, negation and internal conflicts.
- [Meeting notes](./guides/playbook-meeting-notes.md): synthetic WAV, transcription checks, proposals/decisions and action status.

There are 225 profiles here. Most people need three of them. Pick the lane that matches the problem in front of you:

| What you are trying to solve | Where to go |
|---|---|
| "Which coding agent should I use?" | First work out whether it's an IDE, a CLI or a vendor cloud — then look in [`tracks/coding/`](./tracks/coding/) |
| "I want a chat assistant or a creation tool" | [`tracks/chat/`](./tracks/chat/) · [`tracks/image/`](./tracks/image/) · [`tracks/video/`](./tracks/video/) · [`tracks/audio/`](./tracks/audio/) — read the "commercial license" line first |
| "I want to build my own agent" | Go straight to [`tracks/framework/`](./tracks/framework/): where state lives, how context gets compressed, how far permissions reach |
| "My agent needs to reach the outside world" | [`tracks/mcp/`](./tracks/mcp/) — the MCP server ecosystem |
| "I want to know how two things actually differ" | Read [`axes/`](./axes/) to see what each of the 8 questions asks, then compare side by side |

One trap worth naming up front: a ready-made tool and a build-your-own base are not the same
kind of thing. The first question is "which one is nicer to use"; the second is
"where do I keep state, how do I fit the context in, how much permission do I
grant". Mixing the two produces a comparison that means nothing.

Live version: <https://tools.specul.com/>

---

## The methodology

In one line: **do not let unmeasured things look like they have conclusions.**

Four core rules:

| Rule | How it is applied |
|---|---|
| **Abandon the aggregate score** | Without reproducible measurement under a shared input, budget and environment, no total ranking is given |
| **The same questions for everyone** | Every object answers the same 8 questions; no custom scoring |
| **Unknown is a valid answer** | When it cannot be found, write "unknown" plus the reason; never fill in by guesswork |
| **Every judgement carries evidence** | Judgements trace back to first-party official sources, distinguishing announcement / verification / effective dates |

The full methodology is in [METHODOLOGY.md](./METHODOLOGY.md).

---

## Quick start

### I want to look up one tool's capability boundary

1. See what each of the 8 questions asks in [axes/](./axes/)
2. Find the entry under that category's `products/` (category definitions: [categories.md](./categories.md))
3. Follow the entry's `sources` back to the official text

### I want to add a tool

1. Read [SCHEMA.md](./SCHEMA.md) for the field format (v2: directory = category, `form:` has 8 values)
2. Copy any entry in the same category as a template
3. Answer the 8 questions according to the criteria in [axes/](./axes/)
4. Open a PR with links to the official sources you read

### I want to correct a piece of data

Open an Issue stating the entry id, the field name, and a link to your evidence.
Corrections without a source are not accepted.

### I want to run a measurement round

Read the matching `protocols/_protocol.md` (three protocols: coding / framework / mcp) and follow it.

---

## Layout

```
tools/ (ai-handbook subtree)
├── METHODOLOGY.md              methodology
├── SCHEMA.md                   data format spec (v2)
├── categories.md               the 12 categories: definitions and boundary rulings
├── CONTRIBUTING.md             how to contribute
├── SOURCES.md                  source index
├── axes/                       definitions and criteria for the 8 questions (incl. consumer readings)
│   ├── model-access.md         models and access conditions
│   ├── runtime.md              where it runs
│   ├── local-files.md          local files
│   ├── background.md           tasks that survive shutdown
│   ├── tools.md                tools and extensions
│   ├── context.md              context and memory
│   ├── permissions.md          permissions and limits
│   └── fit.md                  what tasks it suits
├── tracks/
│   ├── coding/                 AI coding category
│   │   ├── _category.md        category declaration (criteria + form rulings + object table)
│   │   └── products/           42 objects
│   ├── chat/                   chat assistants (21 objects)
│   ├── image/ · video/ · audio/  three creation categories (15 + 14 + 17 objects)
│   ├── framework/              agent frameworks & runtimes (44 objects)
│   ├── mcp/                    MCP ecosystem (3 additional axes, 33 objects)
│   └── research/ · automation/ · runner/  search & research, automation, local runners (11 + 23 + 21 objects)
├── protocols/                  measurement protocols (coding / framework / mcp)
├── scripts/                    validators (validate / audit / quality)
└── CHANGELOG.md                data-layer changelog
```

### `family` grouping in the framework category

The framework objects are grouped into three sets by **abstraction level** — the most
important distinguishing axis for this category:

| family | Meaning | Objects |
|---|---|---|
| `coding-base` | Bases aimed directly at programming tasks | Claude Agent SDK · Codex SDK · OpenAI Agents SDK · Pydantic AI · smolagents · Open Interpreter |
| `orchestration` | Orchestration / graph-execution frameworks | CrewAI · Google ADK · LangGraph · LlamaIndex · Microsoft Agent Framework · AG2 · Mastra · MetaGPT · Agno · Semantic Kernel |
| `general-harness` | General-assistant style, or shipping a complete runtime | Deep Agents · Hermes Agent · OpenHands · ElizaOS |

Grouping is not a ranking — frameworks in the same group solve different problems, so they
cannot be compared directly.

---

## Data confidence tiers

Every entry carries two independent markers:

### `confidence` — how reliable this site's data is

| Value | Meaning |
|---|---|
| `verified` | All 8 questions have official sources, and the verification date is within 90 days |
| `partial` | Some questions are marked unknown, or verification is older than 90 days |
| `stale` | Upstream has released significant changes that we have not yet verified |

### `lifecycle` — the state of the object itself

This matters more than `last_verified` for the question "will this data still be useful
tomorrow".

| Value | Meaning |
|---|---|
| `active` | Upstream had commits or releases in the last 30 days |
| `maintenance` | Upstream updated in the last 90 days, but the pace has clearly slowed |
| `archived` | Upstream is archived, stopped updating, or transferred maintenance |
| `unknown` | No changelog / no repository to judge by |

**Neither caps the other**: a product going quiet does not mean the facts were never checked. `archived` can still be `verified`; the page shows “8 questions answered” and “archived” separately.

**Why it is a separate field**: an object may have been verified today and still become
useless tomorrow if upstream has been quiet for six months.

Example: an open-source CLI tool whose last push was 4 months ago — that fact must be
recorded explicitly, and not hidden behind a fresh verification date.

**When you cite data from this repository, include `confidence`, `lifecycle` and
`last_verified` together.**

---

## Known limits

Stating honestly what this repository **cannot** do:

| Not doing | Why |
|---|---|
| No single overall ranking | Without unified cross-tool measurement, a ranking would mislead |
| No guessing at unverified information | "Unknown" is more useful than an invented number |
| No cross-currency conversion | Exchange rates, regions and account differences get hidden by conversion |
| No objects without official documentation | Objects that cannot be verified do not enter the repository |
| No paid measurement (currently) | The protocol is ready; no conclusions are published until it is run |
| No guarantee of complete coverage | Recording density varies with each object's upstream activity |
| Data may go stale | Every entry carries `lifecycle` and `last_verified`; check both |

---

## License

Content is licensed under [CC BY 4.0](./LICENSE).

**Requirements**: attribute "ai-coding-agent-atlas contributors" and link back to this
repository. **Product names and trademarks belong to their respective owners; this repository
and its sites use them for identification and commentary only** (the L3 notice, same wording as
the site-wide footer).

---

## Raw material is not committed

Web page snapshots captured during collection (Cursor / Windsurf / Copilot pricing pages and
changelogs, roughly 480KB) are **not included in this repository**, because the copyright of
third-party site content is not ours to redistribute.

**This does not hurt verifiability**: every entry lists the corresponding official source URL
and verification date, and anyone can visit the original to check.

If you need the raw snapshots for research, please contact us via an Issue.

---

## Related projects

| Project | Role |
|---|---|
| **specul.com** | Brand site (投机 · 推演 — speculation · inference) |
| **nav.specul.com** | Conclusion layer: AI site directory |
| **tools.specul.com** | Conclusion layer: AI tools across 12 categories |
| **learn.specul.com** | Conclusion layer: AI glossary |
| **models.specul.com** | Conclusion layer: quantized model index for local deployment |
| **vg.specul.com** | Conclusion layer: making games with AI |

**Methodology prototype**: this repository's three rules — abandon aggregate scores, make
"unknown" legitimate, attach evidence to every judgement — are borrowed from
[AgentClash](https://aiagentclash.com/), but the question set and category definitions
are independently designed here.

<!-- INDEX:BEGIN generated, do not edit -->

## Content index

### AI coding — 42

Coding agents in your editor, terminal, or a vendor cloud

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Baidu Comate (Wenxin Kuaima)](tracks/coding/products/baidu-comate.md) | Baidu | ide | verified | active |
| [Aider](tracks/coding/products/aider-cli.md) | Aider-AI | cli | verified | maintenance |
| [Aider (Watch mode)](tracks/coding/products/aider.md) | Aider-AI | ide | verified | maintenance |
| [Amazon Q Developer](tracks/coding/products/amazon-q-developer.md) | AWS | ide | partial | maintenance |
| [Amp](tracks/coding/products/amp.md) | Amp Frontier Corporation (spun out of Sourcegraph, Dec 2025) | cli | verified | active |
| [Augment Code](tracks/coding/products/augment-code.md) | Augment Code | cloud | verified | active |
| [Bolt.new](tracks/coding/products/bolt-new.md) | StackBlitz | cloud | verified | active |
| [Claude Code CLI](tracks/coding/products/claude-code-cli.md) | Anthropic | cli | verified | active |
| [Claude Code (IDE extension)](tracks/coding/products/claude-code.md) | Anthropic | ide | verified | active |
| [Cline](tracks/coding/products/cline.md) | Cline Bot | ide | verified | active |
| [CodeBuddy](tracks/coding/products/codebuddy.md) | Tencent Cloud | ide | verified | active |
| [Codex CLI](tracks/coding/products/codex-cli.md) | OpenAI | cli | verified | active |
| [Codex (IDE extension)](tracks/coding/products/codex-ide.md) | OpenAI | ide | verified | active |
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
| [Qoder](tracks/coding/products/qoder.md) | Alibaba Cloud | ide | verified | active |
| [Qoder CN (formerly Lingma)](tracks/coding/products/qoder-cn.md) | Alibaba Cloud | ide | verified | active |
| [Replit Agent](tracks/coding/products/replit-agent.md) | Replit | cloud | verified | active |
| [Trae](tracks/coding/products/trae.md) | ByteDance | ide | verified | active |
| [v0](tracks/coding/products/v0.md) | Vercel | cloud | verified | active |
| [Warp](tracks/coding/products/warp.md) | Warp | cli | verified | active |
| [Windsurf / Devin Desktop](tracks/coding/products/windsurf.md) | Cognition | ide | verified | active |
| [xAI Grok Bot](tracks/coding/products/grok-bot.md) | xAI | cloud | verified | active |
| [Zed](tracks/coding/products/zed.md) | Zed Industries | ide | verified | active |

### Chat assistants — 23

General-purpose chat assistants, web/app, including Chinese products

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Doubao](tracks/chat/products/doubao-chat.md) | ByteDance | web | verified | active |
| [Hailuo AI](tracks/chat/products/hailuo-chat.md) | MiniMax (Xiyu Jizhi) | web | verified | active |
| [StepFun (Step Chat)](tracks/chat/products/stepfun.md) | StepFun | web | verified | active |
| [Tencent Yuanbao](tracks/chat/products/yuanbao-chat.md) | Tencent | web | verified | active |
| [Tongyi Qianwen (Qwen Chat)](tracks/chat/products/tongyi-qianwen.md) | Alibaba | web | verified | active |
| [Wenxin](tracks/chat/products/wenxin.md) | Baidu | web | verified | active |
| [iFlytek Spark](tracks/chat/products/xinghuo-spark.md) | iFlytek | web | verified | active |
| [ChatGLM (Zhipu Qingyan)](tracks/chat/products/chatglm-chat.md) | Zhipu AI | web | verified | active |
| [ChatGPT](tracks/chat/products/chatgpt.md) | OpenAI | web | verified | active |
| [Claude (chat app)](tracks/chat/products/claude-chat.md) | Anthropic | web | verified | active |
| [DeepSeek Chat](tracks/chat/products/deepseek-chat.md) | DeepSeek | web | verified | active |
| [Gemini (chat app)](tracks/chat/products/gemini-chat.md) | Google | web | verified | active |
| [Grok](tracks/chat/products/grok-chat.md) | xAI | web | verified | active |
| [HuggingChat](tracks/chat/products/huggingchat.md) | Hugging Face | web | verified | active |
| [Kimi](tracks/chat/products/kimi-chat.md) | Moonshot AI | web | verified | active |
| [Le Chat](tracks/chat/products/le-chat.md) | Mistral AI | web | verified | active |
| [LibreChat](tracks/chat/products/librechat.md) | LibreChat AI | web | verified | active |
| [Manus](tracks/chat/products/manus.md) | Manus AI (Monica team) | web | verified | active |
| [Meta AI](tracks/chat/products/meta-ai.md) | Meta | web | verified | active |
| [Microsoft Copilot](tracks/chat/products/microsoft-copilot.md) | Microsoft | web | verified | active |
| [Open WebUI](tracks/chat/products/open-webui.md) | Open WebUI Community | web | verified | active |
| [Poe](tracks/chat/products/poe.md) | Quora | web | verified | active |
| [Reka Chat (Reka Playground / Edge Chat)](tracks/chat/products/reka-chat.md) | Reka AI, Inc. | web | verified | active |

### Image creation — 15

Text-to-image and AI image editing

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Jimeng AI](tracks/image/products/jimeng.md) | ByteDance (Jianying/CapCut team) | web | verified | active |
| [Tongyi Wanxiang (Wan)](tracks/image/products/tongyi-wanxiang.md) | Alibaba | web | verified | active |
| [Adobe Firefly](tracks/image/products/adobe-firefly.md) | Adobe | web | verified | active |
| [Clipdrop](tracks/image/products/clipdrop.md) | Jasper (formerly InitML; via Stability AI 2023, sold to Jasper Feb 2024) | web | verified | active |
| [FLUX (Black Forest Labs)](tracks/image/products/flux.md) | Black Forest Labs | cloud | verified | active |
| [Ideogram](tracks/image/products/ideogram.md) | Ideogram | web | verified | active |
| [Krea](tracks/image/products/krea.md) | Krea | web | verified | active |
| [Leonardo AI](tracks/image/products/leonardo-ai.md) | Leonardo (acquired by Canva, Jul 2024) | web | verified | active |
| [Microsoft Designer](tracks/image/products/microsoft-designer.md) | Microsoft | web | verified | active |
| [Midjourney](tracks/image/products/midjourney.md) | Midjourney, Inc. | web | verified | active |
| [Playground](tracks/image/products/playground.md) | AI Playground, Inc. | web | verified | active |
| [Recraft](tracks/image/products/recraft.md) | Recraft | web | verified | active |
| [SeaArt](tracks/image/products/seaart.md) | Haiyi (Chengdu Haiyi Huyu) | web | verified | active |
| [Stability AI (Stable Image platform)](tracks/image/products/stability-ai.md) | Stability AI | web | verified | active |
| [Tensor.Art](tracks/image/products/tensor-art.md) | ECHO INTERNATIONAL HK LIMITED（Tensor.Art） | web | verified | active |

### Video creation — 14

Text/image-to-video generation and AI-native video editing

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Hailuo Video](tracks/video/products/hailuo-video.md) | MiniMax (Xiyu Jizhi) | web | verified | active |
| [Kling AI](tracks/video/products/kling.md) | Kling AI Pte. Ltd. (Kuaishou) | web | verified | active |
| [D-ID](tracks/video/products/d-id.md) | D-ID | web | verified | active |
| [Genmo](tracks/video/products/genmo.md) | Genmo | web | verified | active |
| [HeyGen](tracks/video/products/heygen.md) | HeyGen | web | verified | active |
| [Higgsfield](tracks/video/products/higgsfield.md) | Higgsfield AI | web | verified | active |
| [invideo AI](tracks/video/products/invideo.md) | invideo | web | verified | active |
| [Luma (Dream Machine)](tracks/video/products/luma.md) | Luma AI | web | verified | active |
| [Pika](tracks/video/products/pika.md) | Pika Labs | web | verified | active |
| [PixVerse](tracks/video/products/pixverse.md) | Aishi Technology | web | verified | active |
| [Runway](tracks/video/products/runway.md) | Runway AI, Inc. | web | verified | active |
| [Synthesia](tracks/video/products/synthesia.md) | Synthesia | web | verified | active |
| [Veo (Google)](tracks/video/products/veo.md) | Google | cloud | verified | active |
| [Vidu](tracks/video/products/vidu.md) | Shengshu Technology (Tsinghua-linked) | web | verified | active |

### Audio & voice — 19

TTS, music generation, transcription products

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Moyin Workshop](tracks/audio/products/moyin.md) | Mobvoi | web | verified | active |
| [AIVA](tracks/audio/products/aiva.md) | AIVA Limited | web | verified | active |
| [AssemblyAI](tracks/audio/products/assemblyai.md) | AssemblyAI | cloud | verified | active |
| [Cartesia](tracks/audio/products/cartesia.md) | Cartesia AI, Inc. | web | verified | active |
| [CosyVoice](tracks/audio/products/cosyvoice.md) | Alibaba FunAudioLLM (open source) | local-app | verified | active |
| [Deepgram](tracks/audio/products/deepgram.md) | Deepgram | cloud | verified | active |
| [ElevenLabs](tracks/audio/products/elevenlabs.md) | ElevenLabs | web | verified | active |
| [F5-TTS](tracks/audio/products/f5-tts.md) | SWivid / SJTU X-LANCE et al. (open source) | local-app | verified | active |
| [fish audio](tracks/audio/products/fish-audio.md) | fish.audio | web | verified | active |
| [MiniMax Audio (Hailuo Voice)](tracks/audio/products/minimax-audio.md) | MiniMax (Xiyu Jizhi) | web | verified | active |
| [Murf](tracks/audio/products/murf.md) | Murf AI | web | verified | active |
| [Otter.ai](tracks/audio/products/otter.md) | Otter.ai | web | verified | active |
| [Resemble AI](tracks/audio/products/resemble.md) | Resemble AI | web | verified | active |
| [SOUNDRAW](tracks/audio/products/soundraw.md) | SOUNDRAW Inc. | web | verified | active |
| [Suno](tracks/audio/products/suno.md) | Suno Inc. | web | verified | active |
| [Udio](tracks/audio/products/udio.md) | Udio | web | verified | active |
| [Whisper](tracks/audio/products/whisper.md) | OpenAI (open source) | local-app | verified | active |
| [Wispr Flow](tracks/audio/products/wispr-flow.md) | Wispr Flow | web | verified | active |
| [Yogurt](tracks/audio/products/yogurt.md) | Frigade | local-app | verified | active |

### Search & research — 11

Citation-first search and research products

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Metaso AI Search](tracks/research/products/metaso.md) | Metaso (Shanghai Metaso Network Technology) | web | verified | active |
| [Tiangong AI Search](tracks/research/products/tiangong.md) | Kunlun Tech | web | verified | active |
| [Andi Search](tracks/research/products/andi.md) | Andi | web | verified | active |
| [Consensus](tracks/research/products/consensus.md) | Consensus | web | verified | active |
| [Devv](tracks/research/products/devv.md) | Devv AI | web | verified | active |
| [Elicit](tracks/research/products/elicit.md) | Elicit | web | verified | active |
| [Genspark](tracks/research/products/genspark.md) | Genspark | web | verified | active |
| [Kagi](tracks/research/products/kagi.md) | Kagi | web | verified | active |
| [NotebookLM](tracks/research/products/notebooklm.md) | Google | web | verified | active |
| [Perplexity](tracks/research/products/perplexity.md) | Perplexity AI | web | verified | active |
| [You.com](tracks/research/products/you-com.md) | You.com | web | verified | active |

### Automation & workflows — 24

Visual AI-app builders and workflow automation platforms

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Coze](tracks/automation/products/coze.md) | ByteDance | web | verified | active |
| [Activepieces](tracks/automation/products/activepieces.md) | Activepieces Inc. | web | verified | active |
| [AutoGPT (now the Experts AI-team platform)](tracks/automation/products/autogpt.md) | AutoGPT (operated by Determinist Ltd) | web | verified | active |
| [Bedrock Agents / AgentCore](tracks/automation/products/bedrock-agents.md) | AWS | web | verified | active |
| [Botpress](tracks/automation/products/botpress.md) | Botpress | web | verified | active |
| [Dify](tracks/automation/products/dify.md) | LangGenius (China-origin, global-facing) | web | verified | active |
| [FastGPT](tracks/automation/products/fastgpt.md) | labring (Huanji Cloud, China-origin) | web | verified | active |
| [Flowise](tracks/automation/products/flowise.md) | FlowiseAI, Inc. | web | verified | active |
| [Google Opal](tracks/automation/products/opal.md) | Google Labs | web | partial | archived |
| [Gumloop](tracks/automation/products/gumloop.md) | Gumloop | web | verified | active |
| [Langflow](tracks/automation/products/langflow.md) | DataStax (formerly Langflow AI) | web | verified | active |
| [Lindy](tracks/automation/products/lindy.md) | Lindy | web | verified | active |
| [Make](tracks/automation/products/make.md) | Make (formerly Integromat) | web | verified | active |
| [MaxKB](tracks/automation/products/maxkb.md) | Fit2Cloud (China-origin) | web | verified | active |
| [Microsoft Copilot Studio](tracks/automation/products/copilot-studio.md) | Microsoft | web | verified | active |
| [Microsoft Power Automate](tracks/automation/products/power-automate.md) | Microsoft | web | verified | active |
| [n8n](tracks/automation/products/n8n.md) | n8n GmbH | web | verified | active |
| [Pipedream（Connect / Workflows）](tracks/automation/products/pipedream.md) | Pipedream | web | verified | active |
| [Relevance AI](tracks/automation/products/relevance-ai.md) | Relevance AI (Sydney) | web | verified | active |
| [Salesforce Agentforce](tracks/automation/products/agentforce.md) | Salesforce | web | verified | active |
| [SmythOS](tracks/automation/products/smythos.md) | SmythOS | web | partial | maintenance |
| [Vertex AI Agent Builder](tracks/automation/products/vertex-agent-builder.md) | Google | web | verified | active |
| [Voiceflow](tracks/automation/products/voiceflow.md) | Voiceflow | web | verified | active |
| [Zapier](tracks/automation/products/zapier.md) | Zapier | web | verified | active |

### Agent frameworks & runtimes — 44

Building blocks for your own agent

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [AG2](tracks/framework/products/ag2.md) | ag2ai | harness | verified | active |
| [AgentScope](tracks/framework/products/agentscope.md) | Alibaba (ModelScope) | harness | verified | active |
| [Agno (formerly Phidata)](tracks/framework/products/agno.md) | Agno Inc. | harness | verified | active |
| [Claude Agent SDK](tracks/framework/products/claude-agent-sdk.md) | Anthropic | harness | verified | active |
| [Codex SDK](tracks/framework/products/codex-sdk.md) | OpenAI | harness | verified | active |
| [CopilotKit](tracks/framework/products/copilotkit.md) | CopilotKit | harness | verified | active |
| [CrewAI](tracks/framework/products/crewai.md) | CrewAI Inc | harness | verified | active |
| [Deep Agents](tracks/framework/products/deepagents.md) | LangChain | harness | verified | active |
| [Drake](tracks/framework/products/drake.md) | Robot Locomotion Group / MIT | harness | verified | active |
| [DSPy](tracks/framework/products/dspy.md) | Stanford NLP / Databricks | harness | verified | active |
| [ElizaOS（Eliza）](tracks/framework/products/elizaos.md) | ElizaOS community (Eliza Research) | harness | verified | active |
| [Gazebo Sim](tracks/framework/products/gazebo.md) | Open Robotics | local-app | verified | active |
| [Genesis](tracks/framework/products/genesis.md) | Genesis Embodied AI | harness | verified | active |
| [Google ADK（Agent Development Kit）](tracks/framework/products/google-adk.md) | Google | harness | verified | active |
| [Haystack](tracks/framework/products/haystack.md) | deepset | harness | verified | active |
| [Hermes Agent](tracks/framework/products/hermes-agent.md) | Nous Research | harness | verified | active |
| [Isaac Lab](tracks/framework/products/isaac-lab.md) | NVIDIA | harness | verified | active |
| [Isaac Sim](tracks/framework/products/isaac-sim.md) | NVIDIA | local-app | verified | active |
| [LangChain](tracks/framework/products/langchain.md) | LangChain, Inc. | harness | verified | active |
| [LangChain4j](tracks/framework/products/langchain4j.md) | LangChain4j community | harness | verified | active |
| [LangGraph](tracks/framework/products/langgraph.md) | LangChain Inc | harness | verified | active |
| [LeRobot](tracks/framework/products/lerobot.md) | Hugging Face | harness | verified | active |
| [Letta / MemGPT](tracks/framework/products/letta.md) | Letta, Inc. | harness | verified | active |
| [LlamaIndex Framework](tracks/framework/products/llamaindex.md) | LlamaIndex（run-llama） | harness | verified | active |
| [Mastra](tracks/framework/products/mastra.md) | Mastra AI | harness | verified | active |
| [MetaGPT](tracks/framework/products/metagpt.md) | DeepWisdom (China-origin) | harness | partial | maintenance |
| [Microsoft Agent Framework](tracks/framework/products/microsoft-agent-framework.md) | Microsoft | harness | verified | active |
| [MoveIt 2](tracks/framework/products/moveit2.md) | MoveIt | harness | verified | active |
| [MuJoCo](tracks/framework/products/mujoco.md) | Google DeepMind | harness | verified | active |
| [Nav2](tracks/framework/products/nav2.md) | ROS Navigation | harness | verified | active |
| [Open Interpreter](tracks/framework/products/open-interpreter.md) | Open Interpreter (open-source community) | harness | verified | active |
| [OpenAI Agents SDK](tracks/framework/products/openai-agents-sdk.md) | OpenAI | harness | verified | active |
| [OpenHands Agent Canvas](tracks/framework/products/openhands.md) | OpenHands（All-Hands-AI） | harness | verified | active |
| [PyBullet](tracks/framework/products/pybullet.md) | Bullet Physics | harness | verified | active |
| [Pydantic AI](tracks/framework/products/pydantic-ai.md) | Pydantic | harness | verified | active |
| [ROS 2](tracks/framework/products/ros2.md) | Open Robotics | harness | verified | active |
| [Semantic Kernel（SK）](tracks/framework/products/semantic-kernel.md) | Microsoft | harness | verified | active |
| [smolagents](tracks/framework/products/smolagents.md) | Hugging Face | harness | verified | active |
| [Spring AI](tracks/framework/products/spring-ai.md) | Spring（VMware/Broadcom） | harness | verified | active |
| [Strands Agents SDK](tracks/framework/products/strands-agents.md) | AWS | harness | verified | active |
| [SWE-agent](tracks/framework/products/swe-agent.md) | Princeton / Stanford (academic teams) | harness | verified | active |
| [Vercel AI SDK 7](tracks/framework/products/vercel-ai-sdk.md) | Vercel | harness | verified | active |
| [Vercel eve (1.0)](tracks/framework/products/vercel-eve.md) | Vercel | harness | partial | active |
| [Webots](tracks/framework/products/webots.md) | Cyberbotics | local-app | verified | active |

### Tools for your AI — 33

MCP servers and the tool ecosystem

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [1Password Environments MCP Server](tracks/mcp/products/1password-mcp.md) | 1Password | mcp | verified | active |
| [Atlassian Remote MCP Server（Jira/Confluence）](tracks/mcp/products/atlassian-mcp.md) | Atlassian | mcp | verified | active |
| [Brave Search MCP Server](tracks/mcp/products/brave-search-mcp.md) | Brave | mcp | verified | active |
| [Browserbase MCP Server](tracks/mcp/products/browserbase-mcp.md) | Browserbase | mcp | verified | active |
| [Chrome DevTools MCP](tracks/mcp/products/chrome-devtools-mcp.md) | Google (Chrome DevTools team) | mcp | verified | active |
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
| [Slack MCP Server](tracks/mcp/products/slack-mcp.md) | Slack (Salesforce) | mcp | verified | active |
| [Stripe Agent Toolkit / MCP](tracks/mcp/products/stripe-mcp.md) | Stripe | mcp | verified | active |
| [Supabase MCP](tracks/mcp/products/supabase-mcp.md) | Supabase | mcp | verified | active |
| [Time MCP Server](tracks/mcp/products/time.md) | Model Context Protocol | mcp | verified | active |
| [Zapier MCP](tracks/mcp/products/zapier-mcp.md) | Zapier | mcp | verified | active |

### Local model runners — 21

Desktop apps that run open-weight models on your machine

| Name | Vendor | Form | Confidence | Lifecycle |
|---|---|---|---|---|
| [Docker Model Runner](tracks/runner/products/docker-model-runner.md) | Docker | local-app | verified | active |
| [ExLlamaV3](tracks/runner/products/exllamav3.md) | turboderp-org | cli | verified | active |
| [GPT4All](tracks/runner/products/gpt4all.md) | Nomic AI | local-app | partial | maintenance |
| [Jan](tracks/runner/products/jan.md) | Menlo Research | local-app | verified | active |
| [KoboldCpp](tracks/runner/products/koboldcpp.md) | LostRuins (KoboldAI community) | local-app | verified | active |
| [Lemonade](tracks/runner/products/lemonade.md) | AMD / Lemonade community | local-app | verified | active |
| [llama.cpp](tracks/runner/products/llama-cpp.md) | ggml-org | cli | verified | active |
| [LlamaEdge](tracks/runner/products/llamaedge.md) | LlamaEdge community (WasmEdge / Second State ecosystem) | cli | partial | maintenance |
| [LM Studio](tracks/runner/products/lm-studio.md) | Element Labs | local-app | verified | active |
| [LocalAI](tracks/runner/products/localai.md) | Mudler T. (mudler) | cli | verified | active |
| [MLC LLM](tracks/runner/products/mlc-llm.md) | MLCEngine (CMU lineage, mlc-ai) | cli | verified | active |
| [MLX（mlx-lm）](tracks/runner/products/mlx.md) | Apple | cli | verified | active |
| [Msty](tracks/runner/products/msty.md) | Msty（CloudStack, LLC） | local-app | verified | active |
| [NVIDIA TensorRT-LLM](tracks/runner/products/tensorrt-llm.md) | NVIDIA | cli | verified | active |
| [Ollama](tracks/runner/products/ollama.md) | Ollama Inc. | cli | verified | active |
| [OpenVINO](tracks/runner/products/openvino.md) | Intel | cli | verified | active |
| [SGLang](tracks/runner/products/sglang.md) | LMSYS / sgl-project | cli | verified | active |
| [TabbyAPI](tracks/runner/products/tabbyapi.md) | Royal Lab（theroyallab） | cli | verified | active |
| [Text Generation Inference（TGI）](tracks/runner/products/tgi.md) | Hugging Face | cli | partial | archived |
| [text-generation-webui / textgen](tracks/runner/products/text-generation-webui.md) | oobabooga | local-app | partial | maintenance |
| [vLLM](tracks/runner/products/vllm.md) | vLLM project (PyTorch Foundation) | cli | verified | active |


<!-- INDEX:END -->

## Measured size (A8)

<!-- STATS:BEGIN generated, do not edit -->
| Item | Measured value |
|---|---|
| Total profiles | 287 |
| By category | coding 42 · chat 23 · image 15 · video 14 · audio 19 · research 11 · office 15 · automation 24 · framework 44 · mcp 33 · runner 21 · safety 26 |
| By form | web 109 · harness 41 · mcp 33 · cli 30 · cloud 29 · local-app 25 · ide 19 · app 1 |
| Comparison axes | 8 (the mcp category adds 3 more: transport / auth / scope) |
<!-- STATS:END -->
