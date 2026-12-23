# deepseek-RPOptimizedThinking

> 别让 DeepSeek 在长程对话里像个冷冰冰的客服、复读机，或算 KPI 的效率机器。  
> **不只是 RP 能用**——这是一套基于 **v4.2.3 声线版** 的状态化长程对话、双模型审校、SQLite 持久记忆与本地 OpenAI 兼容代理工程套件，同样适用于长篇创作、游戏 NPC、AI 伴侣/助教，以及需要“流式输出 + 可靠状态落盘”的 LLM 应用。
>
> *Don't let DeepSeek act like a cold customer-service bot, parrot, or KPI machine in long-horizon conversations.*  
> ***Not just for Roleplay (RP)***—*this is a **v4.2.3 voice-edition** engineering suite featuring stateful long-context orchestration, Actor–Director dual-model supervision, local SQLite persistent memory, and a FastAPI OpenAI-compatible proxy.*

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

> **酒馆用户 / 新手小白 / 纯提示词用户直达（必看）：**  
> 如果你是用 **SillyTavern（酒馆）**、刚接触的小白，或者**只想直接复制提示词使用**，**请直接下载 `DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip`**，**不需要去看、也不用折腾工程 Python 文件！**  
> 该压缩包已将完整 v4.2.3 声线版提示词拆成 6 份纯 `.txt` 文本（去除了大段代码堆砌，保留完整效果，`<character>` 等标签可直接粘贴到酒馆），照着 `00_小白使用说明_必看.txt` 复制粘贴即可上手。

> **重要提醒：** 当前生效版本为 **v4.2.3 声线版**（工程包共 **34 个源码文件**，主 System Prompt 仍保持静态 v4.2.2 以兼容 Prefix Cache 与既有数据库）。仓库保留的旧版文档与单文件脚本仅作历史对照。使用前请先完整阅读仓库内的**免责声明（v2.1）**；因未遵守免责声明导致的风险与问题，作者概不负责。顺手点个 Star 呗 ~

### 勘误与致歉声明

此前部分文档与说明中，误将参与协作整理的模型名称 **`Gemini 4 Neno`** 错写为了 `Nano`。**正确名称始终为 `Gemini 4 Neno`**。对因此造成的混淆与不便深表歉意！当前仓库中最新发布的 `v4.2.3` 对齐合并版文档与酒馆小白纯提示词包已全部更正为 **`Gemini 4 Neno`**（工程源码包本身不含该字段）。

### 基本信息

- **制作者：** 潜水橘猫（QQ：`3958031820`）
- **共同整理与研发参与模型：** `Gemini 4 Neno`、`GPT 6.1 Sol`、`Claude`、DeepSeek V4 Pro / Flash（结合本人最初文本与实际算力、资金投入调试产出）
- **主要适配模型：** `deepseek-flash`（`DeepSeek-V4.1-Flash-1214`）与 `deepseek-v4-pro`（`DeepSeek-V4-Pro-0813`）
- **当前版本状态：** 文档 / 酒馆纯提示词包 / 模块化代理包均为 **v4.2.3 声线版**（含 34 个源码文件，已修复真实依赖测试中 `ensure_ascii=True` 导致请求体超限的问题，74/74 单元测试通过）
- **授权与传播边界：** 半开源状态（仅由作者单人发行）。允许免费下载、学习、个人部署，以及在遵守声明与适用法律前提下非商业二次修改与衍生创作（须保留原作者署名、原始出处链接及完整免责声明）；严禁未经书面许可的商业售卖、付费代搭、付费社群门槛捆绑、收费分发或冒用原作者身份。

### 不只是 RP：还能用在哪些场景？

虽然这套套件最初针对角色扮演打磨，但它的核心架构是**通用的长程状态化 LLM 工程模板**，可直接迁移或改造用于：

- **长篇小说 / 互动叙事 / 剧本连载助手：** 用 `<state_ledger>` 追踪人物关系、伤势、物品、未解伏笔与信息迷雾，用独立导演模型做跨章节连续性审计。
- **游戏 NPC 对话与任务状态机：** 把“四阶好感状态机”替换为任务阶段、阵营声望或 NPC 信任度；利用本地 SQLite 按玩家存档/NPC 隔离保存状态。
- **AI 陪伴、语言陪练与个性化学习导师：** 利用“人格基线 + 当前情绪/进度 + 长期轨迹 + 场合化表达”，避免每次开新窗口或长聊裁剪后“失忆归零”。
- **双模型协同审校流水线（Actor–Director / Maker–Checker）：** 复用 `director.py` 的 JSON 数据通道隔离模式（将待审内容放进 `user` JSON 而非直接拼接进 `system` 提示），降低提示注入风险。
- **带安全护栏与 SSE 防脏落盘的本地 API 代理：** 把 `deepseek_rp_proxy` 直接当作通用 FastAPI OpenAI 兼容网关，支持流式输出完整收尾（收到 `[DONE]` 且非截断）后才保存状态、并发/体积限制、精确 CORS 白名单以及非目标请求原样透传。

### v4.2.3 声线版核心特性

1. **上下文心理评估 + 本地 SQLite 长期记忆**
   - 移除旧版以关键词候选检测作为情感引擎主体的做法，改由 Actor 模型结合完整对话、角色卡与当前场景进行上下文评估。
   - 维护三张本地表：`emotion_state`、`emotion_snapshots`、`emotion_events`（默认 `./data/emotion_memory.sqlite3`），跨回合、跨代理重启自动恢复。
   - 聊天与角色严格隔离：优先通过 `X-RP-Conversation-ID` 请求头或 `metadata.conversation_id` / `chat_id` + 角色系统指纹派生 SHA-256 会话键。
   - 防脏写保护：非流式响应成功时保存；SSE 仅在收到 `[DONE]`、无断流/限长错误、`finish_reason` 非截断且账本完整时保存。
   - *说明：实现的是可持久化的虚构角色/会话状态模拟，不宣称模型具有意识或人类主观感受。*
2. **自然表达与四阶行为状态机：** 治理“冷大过热”、电报式碎句、翻译腔与“木头人”，配合 `0–49 / 50–69 / 70–89 / 90–100` 四阶行为与质变阈值。
3. **思考链定向与 Prefix Cache 优化：** 引导 `thinking` 先定调再生成；静态提示词与角色卡置顶、动态账本与简报后置，减少前缀缓存失效。
4. **独立导演审校（可调、可关，v4.2.3 增强）：** 新增情绪连续性审计（`emotional_continuity_audit`）与场景表达语境（`scene_expression_context`）；支持控制启用开关、调用频率（每 N 轮）与思考档位；命中危机路由或跟进期时自动跳过导演。
5. **脆弱情绪陪伴与双级危机声线分流（独立 `safety.py`）：** 默认需带 OOC 标记触发陪伴路由；软/硬双级危机全程保持声线护栏（`CRISIS_VOICE_GUIDE`），硬级附带独立 `<safety_note>` 角标（中国大陆可拨全国统一心理援助热线 `12356`），危机后默认 2 轮跟进保护。
6. **灵活接入与安全默认值：** 支持纯酒馆直接粘贴提示词、v4.2.3 模块化代理或纯 API 自定义编排；代理默认仅监听 `127.0.0.1`，远程监听须同时配置 `RP_ALLOW_REMOTE=1` 与 ≥24 位 `RP_PROXY_ACCESS_TOKEN`，上游不跟随重定向。

### 仓库文件说明

- **`DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip`（酒馆 / 小白 / 纯提示词首选！）：** 无需任何 Python 环境，解压即用的 6 份纯提示词 `.txt` 文本：
  - `00_小白使用说明_必看.txt`：文件对应关系与导入顺序
  - `01_免责声明与版本说明.txt`：作者署名、模型说明与免责声明 v2.1
  - `02_代码审核与版本迭代说明.txt`：版本迭代记录与实测说明
  - `03_AI回复端_主提示词与角色卡模板.txt`：主 System Prompt、首轮锚点、角色卡模板、6 条酒馆 Regex JSON、API 参数建议及无代理纯酒馆 Depth 0 提示词
  - `04_AI思考端_情绪评估与危机声线提示词.txt`：State Ledger 账本模板、Depth 0 门控、5 项必填情绪评估触发提示、危机声线引导与 5 条脆弱情绪陪伴路由
  - `05_导演端_独立导演提示词.txt`：v4.2.3 独立导演提示词、JSON 输入边界规则与 v4.2.2 基础对照
- **`DeepSeek_RP_Proxy_v4.2.3_voice_fixed.zip`：** 解压即用的 v4.2.3 模块化 Python 代理工程包（共 34 个文件，适合需要本地跑代理、SQLite 持久记忆与双模型导演审校的进阶用户）。
- **`Deepseek_RP_Suite_V4_2_3_声线版_已对齐合并.txt`：** 单 TXT 归档发行档（含完整文档、源码附录 A 与 34/34 SHA-256 校验清单）。
- *历史归档：* 仓库保留的旧版 v4.2.2 文档与工程包仅作历史对照。

### 快速上手（进阶：本地代理工程包）

> 纯酒馆小白用户可跳过本节，直接看上面的 `DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip`。

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DEEPSEEK_API_KEY="你的 DeepSeek API Key"   # PowerShell: $env:DEEPSEEK_API_KEY="..."
python deepseek_rp_proxy.py
```

- OpenAI 兼容 Base URL：`http://127.0.0.1:8765/v1`（健康检查：`GET /health`）
- 强烈建议客户端为每个会话传递唯一 `X-RP-Conversation-ID` 请求头（或 `metadata.conversation_id` / `chat_id`）。

### 常用环境变量

| 环境变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | 上游 API 地址 |
| `RP_PROXY_HOST` / `RP_PROXY_PORT` | `127.0.0.1` / `8765` | 监听地址与端口 |
| `RP_ALLOW_REMOTE` | `0` | 设为 `1` 允许远程监听（须同时配 ≥24 位 `RP_PROXY_ACCESS_TOKEN`） |
| `RP_ACTOR_MODEL` / `RP_DIRECTOR_MODEL` | `deepseek-flash` | 演员/导演模型名 |
| `RP_DIRECTOR_ENABLED` / `RP_DIRECTOR_EVERY_N` | `1` / `1` | 导演开关与调用频率 |
| `RP_DIRECTOR_EFFORT` / `RP_DIRECTOR_TIMEOUT` | `high` / `90` | 导演思考档位与超时秒数 |
| `RP_REQUIRE_KERNEL_MARKER` | `1` | 是否校验内核标记 |
| `RP_VULN_REQUIRE_OOC` | `1` | 脆弱陪伴路由是否需 OOC 标记触发 |
| `RP_EMOTION_MEMORY_ENABLED` | `1` | 本地 SQLite 情感记忆开关 |
| `RP_EMOTION_DB_PATH` | `./data/emotion_memory.sqlite3` | SQLite 数据库路径 |
| `RP_EMOTION_MEMORY_MAX_CONTEXT_CHARS` | `24000` | 恢复账本的最大字符数 |

### 本地测试与隐私提醒

```bash
pip install -r requirements-dev.txt
python -m compileall -q deepseek_rp_proxy tests
python -m unittest discover -s tests -q
```

- **本地验证：** `compileall` 通过，`unittest` **74/74 passed**（真实 Python 3.11.2 / FastAPI / Uvicorn / HTTPX / Pydantic / SQLite3 环境，基于模拟上游测试）。
- **尚待真实环境验收：** 尚未用真实 DeepSeek API 凭证联调、尚未验证真实 SillyTavern 中 `X-RP-Conversation-ID` 请求头透传、尚未完成 50–100 轮不同人格长程盲测。
- **隐私提醒：** 虽然 SQLite 数据库保存在本机且不保存 API Key，但恢复的账本内容仍会随正常请求发往你配置的上游 API，请勿将其视为全离线方案；也切勿把真实 API Key 或聊天数据库提交到仓库。

---

## English

> **For SillyTavern Beginners & Prompt-Only Users (Start Here!):**  
> If you use **SillyTavern**, are a **beginner**, or **just want the prompts directly**, go straight to **`DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip`**—**you do NOT need to touch or read the Python engineering files!**  
> It splits the full v4.2.3 voice-edition prompts into 6 ready-to-paste `.txt` files (no Python code dumps, full effectiveness preserved, real `<character>` tags ready for SillyTavern). Follow `00_小白使用说明_必看.txt` inside to get started in minutes.

> **Important:** The active release is **v4.2.3 voice edition** (**34 source files**; main System Prompt remains static at v4.2.2 for Prefix Cache and database compatibility). Legacy docs and single-file scripts remain archived for reference. Please read the **Disclaimer (v2.1)** carefully before use.

### Errata & Apology

In earlier documentation, the collaborating model name **`Gemini 4 Neno`** was mistakenly written as `Nano`. **The correct name has always been `Gemini 4 Neno`.** I sincerely apologize for the confusion this caused! All updated v4.2.3 documentation and the SillyTavern beginner prompt package now correctly state **`Gemini 4 Neno`** (the Python proxy package itself contains no references to that name).

### Overview

`deepseek-RPOptimizedThinking` (**v4.2.3 voice edition**) is a prompt engineering and local FastAPI OpenAI-compatible proxy suite optimized for `deepseek-flash` (`DeepSeek-V4.1-Flash-1214`) and `deepseek-v4-pro` (`DeepSeek-V4-Pro-0813`).

- **Author:** 潜水橘猫 (QQ: `3958031820`)
- **Contributing Models:** `Gemini 4 Neno`, `GPT 6.1 Sol`, `Claude`, DeepSeek V4 Pro / Flash (with author-provided base drafts, compute, and testing budget)
- **License / Usage:** Semi-open source (single-author distribution). Free to download, study, self-host, and create non-commercial modifications/derivatives with attribution, source link, and full disclaimer preserved. Commercial resale, paid deployment/hosting, paid community bundling, or impersonation without written permission is strictly prohibited.

### Not Just for Roleplay: Other Practical Use Cases

Although originally tuned for RP, the core architecture is a **reusable blueprint for stateful, long-horizon LLM apps**:

- **Long-form fiction, interactive storytelling & scriptwriting:** Use `<state_ledger>` to track relationships, injuries, items, unresolved plot threads, and information fog, while the Director model audits cross-chapter continuity.
- **Game NPC dialogue & quest state machines:** Repurpose the 4-tier affinity state machine into quest stages, faction reputation, or NPC trust backed by per-save SQLite isolation.
- **AI companions, language tutors & coaching bots:** Maintain persona baseline, mixed emotional/progress cues, long-term history, and context-aware expression across restarts and context pruning.
- **Dual-model Actor–Director / Maker–Checker pipelines:** Reuse `director.py`'s JSON data-channel pattern (passing audited context in a `user` JSON payload instead of concatenating into the director `system` prompt) to reduce prompt-injection risk.
- **Hardened local OpenAI-compatible proxy with SSE-safe persistence:** Use `deepseek_rp_proxy` as a general FastAPI gateway featuring atomic state writes only after complete SSE `[DONE]` termination, request/response size and concurrency caps, strict CORS allowlists, and true passthrough for non-targeted requests.

### Key Features (v4.2.3 Voice Edition)

1. **Context-Driven Psychological State & Local SQLite Persistence:** Replaces keyword-only candidate detection with per-turn contextual evaluation by the Actor model. Persists three local tables (`emotion_state`, `emotion_snapshots`, `emotion_events`) in `./data/emotion_memory.sqlite3`, isolated by SHA-256 keys derived from `X-RP-Conversation-ID` (or metadata/opening-turn fallback) plus the system-prompt fingerprint. Updates are saved only after a successful non-streaming response or a clean, non-truncated SSE `[DONE]`. *(Simulates persistent structured state for fictional characters; does not claim model consciousness or subjective feelings.)*
2. **Anti-Robotic Prose & 4-Tier Behavior State Machine:** Reduces flat/cold delivery, choppy phrasing, and overly passive responses via `0–49 / 50–69 / 70–89 / 90–100` behavioral tiers.
3. **Thinking-Chain Guidance & Prefix Cache Friendly Layout:** Guides thinking to lock tone and stage before output; keeps static prompts pinned at the top and dynamic ledgers/briefs at the tail.
4. **Optional Actor–Director Supervision (Enhanced in v4.2.3):** Adds `emotional_continuity_audit` and `scene_expression_context`. Configurable toggle, cadence (`RP_DIRECTOR_EVERY_N`), reasoning effort, and timeout; automatically skipped during crisis routes or post-crisis follow-up turns.
5. **Independent Safety & Two-Tier Crisis Voice Routing (`safety.py`):** Decoupled from the emotion engine. Supports OOC-gated companion routes and in-character soft/hard crisis escalation with preserved voice guidance (`CRISIS_VOICE_GUIDE`), an independent `<safety_note>` footer on hard-tier triggers, and a default 2-turn post-crisis cooldown.
6. **Flexible Deployment & Safe Defaults:** Supports prompt-only SillyTavern copy-paste, the v4.2.3 modular proxy, or custom API orchestration. Binds to `127.0.0.1` by default; remote binding requires both `RP_ALLOW_REMOTE=1` and a 24+ character `RP_PROXY_ACCESS_TOKEN`. Upstreams do not follow redirects.

### Repository Layout

- **`DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip` (Best for SillyTavern / Beginners / Prompt-Only!):** 6 pure `.txt` prompt files with no Python code required:
  - `00_小白使用说明_必看.txt` — Setup order & guide
  - `01_免责声明与版本说明.txt` — Credits, version info & Disclaimer v2.1
  - `02_代码审核与版本迭代说明.txt` — Version changelog & audit report
  - `03_AI回复端_主提示词与角色卡模板.txt` — Main System Prompt, opening anchor, character card template, 6 SillyTavern regex JSON rules, API parameter tips & proxy-less Depth 0 prompts
  - `04_AI思考端_情绪评估与危机声线提示词.txt` — State Ledger template, Depth 0 gate, 5-field emotion evaluation trigger hint, crisis voice routing & 5 vulnerability companion routes
  - `05_导演端_独立导演提示词.txt` — v4.2.3 Director prompt, JSON boundary rules & v4.2.2 baseline reference
- **`DeepSeek_RP_Proxy_v4.2.3_voice_fixed.zip`:** Runnable v4.2.3 modular Python proxy package (34 files, for advanced users running the local proxy and SQLite persistence).
- **`Deepseek_RP_Suite_V4_2_3_声线版_已对齐合并.txt`:** Single-file TXT archive containing full docs, Appendix A source code, and 34/34 SHA-256 manifest.
- *Legacy Archive:* Older v4.2.2 docs and packages remain for historical reference only.

### Quick Start (Advanced: Local Proxy)

> SillyTavern beginners can skip this section and use `DeepSeek_RP_Suite_v4.2.3_声线版_酒馆小白纯提示词包.zip` directly.

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DEEPSEEK_API_KEY="YOUR_DEEPSEEK_API_KEY"   # PowerShell: $env:DEEPSEEK_API_KEY="..."
python deepseek_rp_proxy.py
```

- OpenAI-compatible Base URL: `http://127.0.0.1:8765/v1` (Health check: `GET /health`)
- Recommended: send a unique `X-RP-Conversation-ID` header (or `metadata.conversation_id` / `chat_id`) per chat to avoid fallback key collisions.

### Local Verification & Limitations

```bash
pip install -r requirements-dev.txt
python -m compileall -q deepseek_rp_proxy tests
python -m unittest discover -s tests -q
```

- **Verified locally:** `compileall` passes; `unittest` reports **74/74 passed** (against mock upstream responses in Python 3.11.2 / FastAPI / Uvicorn / HTTPX / Pydantic / SQLite3).
- **Still pending real-world verification:** Live DeepSeek API end-to-end runs, verifying `X-RP-Conversation-ID` header forwarding in real SillyTavern setups, and 50–100 turn blind evaluations across distinct personas.
- **Privacy note:** While SQLite stores ledgers locally (without API keys), restored memory text is sent back to your configured upstream API with each normal request. Never commit real API keys, access tokens, or local SQLite chat databases to Git.
