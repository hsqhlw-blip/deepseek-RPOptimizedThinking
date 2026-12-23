# deepseek-RPOptimizedThinking

> 别让 DeepSeek 在长程对话里像个冷冰冰的客服、复读机，或算 KPI 的效率机器。**不只是 RP 能用**——这是一套基于 **v4.2.3（声线版）** 的状态化长程对话、双模型审校、SQLite 持久记忆与本地 OpenAI 兼容代理工程套件，同样适用于长篇创作、游戏 NPC、AI 伴侣/助教、以及需要“流式输出 + 可靠状态落盘”的 LLM 应用。
>
> *Don't let DeepSeek act like a cold customer-service bot, parrot, or KPI machine in long-horizon conversations. **Not just for Roleplay (RP)**—this is a **v4.2.3 (Voice Edition)** engineering suite featuring **stateful long-context orchestration, Actor–Director dual-model supervision, local SQLite persistent memory, and a FastAPI OpenAI-compatible proxy**.*

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

> **重要提醒**：当前生效版本为 **v4.2.3（声线版）** 代理源码包与已对齐合并归档档（仓库保留的旧版文档与单文件脚本仅作历史对照）。使用前请先完整阅读文档内的**免责声明（v2.1）**；因未遵守免责声明导致的风险与问题，作者概不负责。顺手点个 Star 呗 ~

### 勘误与致歉声明

在此前发布的文档版本中，本人误将 Google 模型名称写为 **“Gemini 4 Nano”**，正确名称应为 **“Gemini 4 Neno”**。现已在 **v4.2.3 已对齐合并版**及本仓库说明中完成更正，特此说明。

对于因拼写疏漏给各位读者、使用者及参与审阅的开发者带来的困扰与误解，在此致以诚挚歉意。后续发布前会加强文档校对，避免类似错误再次发生。

### 基本信息

- **制作者**：潜水橘猫（QQ：`3958031820`）
- **共同整理与研发参与模型**：`Gemini 4 Nano`、`GPT 6.1 Sol`、`Claude`、DeepSeek V4 Pro / Flash（结合本人最初文本与实际算力、资金投入调试产出）
- **主要适配模型**：`deepseek-flash`（`DeepSeek-V4.1-Flash-1214`）与 `deepseek-v4-pro`（`DeepSeek-V4-Pro-0813`）
- **当前版本状态**：文档 / 代理工程包为 **v4.2.3（声线版，2026-12-22：34 个源码文件）**；主 System Prompt 维持 **v4.2.2** 静态正文，以保持云端 Prefix Cache 命中率与原有数据库匹配键兼容
- **授权与传播边界**：半开源状态（仅由作者单人发行）。允许免费下载、学习、个人部署，以及在遵守声明与适用法律前提下非商业二次修改与衍生创作（须保留原作者署名、原始出处链接及完整免责声明）；严禁未经书面许可的商业售卖、付费代搭、付费社群门槛捆绑、收费分发或冒用原作者身份。

### 不只是 RP：还能用在哪些场景？

虽然这套套件最初针对角色扮演打磨，但它的核心架构是**通用的长程状态化 LLM 工程模板**，可直接迁移或改造用于：

- **长篇小说 / 互动叙事 / 剧本连载助手**：用 `<state_ledger>` 追踪人物关系、伤势、物品、未解伏笔与信息迷雾，用独立导演模型做跨章节连续性审计。
- **游戏 NPC 对话与任务状态机**：把“四阶好感状态机”替换为任务阶段、阵营声望或 NPC 信任度；利用本地 SQLite 按玩家存档/NPC 隔离保存状态。
- **AI 陪伴、语言陪练与个性化学习导师**：利用“人格基线 + 当前情绪/进度 + 长期轨迹 + 场合化表达”，避免每次开新窗口或长聊裁剪后“失忆归零”。
- **双模型协同审校流水线（Actor–Director / Maker–Checker）**：复用 `director.py` 的 JSON 数据通道隔离模式（将待审内容放进 `user` JSON 而非直接拼接进 `system` 提示），降低提示注入风险。
- **带安全护栏与 SSE 防脏写落盘的本地 API 代理**：把 `deepseek_rp_proxy` 直接当作通用 FastAPI OpenAI 兼容网关，支持流式输出完整收尾（收到 `[DONE]` 且非截断）后才保存状态、并发/体积限制、精确 CORS 白名单以及非目标请求原样透传。

### v4.2.3 更新与核心特性

1. **会话记忆与节点回溯（v4.2.3 新增修复）**
   - 按请求历史中实际存在的角色回复匹配状态节点（账本哈希，客户端剥离账本时自动回退正文哈希），上下文裁剪后仍能找回；重 roll / 划动 / 删消息可回到对应时间点，不再带入被丢弃回复的情绪。
   - 无聊天 ID 的全新聊天不再继承开场相同的旧聊天。
   - 沿用本地 SQLite（默认 `./data/emotion_memory.sqlite3`），新增 `emotion_nodes`、`emotion_tickets` 节点与请求序列表，兼容读取 v4.2.2 旧库。
2. **并发防覆盖与流式落库**
   - 每条回复单独保存状态节点；“最新状态”按请求发起顺序写入，晚完成的旧请求不能覆盖新状态。
   - 非流式与 SSE 均限制仅在 `finish_reason` 为 `None` 或 `"stop"` 时落库；SSE 流式回复在发出 `[DONE]` 之前完成保存。
3. **五字段账本完整性校验**
   - 情绪基线、当前情绪状态、情绪表现策略、情感触发记录、长期情绪轨迹五项任一缺失或留空即拒绝覆写，保留上一版有效记忆。
4. **提示注入边界收敛**
   - 历史情感记忆数据不再进入 `system` 消息，改为转义 `<`、`>`、`【`、`】` 后的 JSON 资料块置于本轮 `user` 消息开头（降低风险，但不能完全杜绝语义层面的诱导）。
5. **危机声线与鲁棒性修复**
   - 软级、硬级与跟进期指令新增角色声线引导，三级全程不出戏、避免客服腔；硬级附独立 `<safety_note>` 角标（中国大陆可拨全国统一心理援助热线 `12356`）。
   - 修复“不想活了，没开玩笑”等后置强调语未升级硬级、数据库读写异常导致整次请求失败、以及数据库放在已有目录时改动父目录权限等问题。
6. **Prefix Cache、导演审校与安全默认值**
   - 静态提示词与角色卡置顶，动态账本与简报置尾，配合 `0-49 / 50-69 / 70-89 / 90-100` 四阶行为状态机。
   - 独立导演模型可调、可关，命中危机路由或跟进期自动跳过。
   - 默认仅监听 `127.0.0.1`；远程监听须同时配置 `RP_ALLOW_REMOTE=1` 与 ≥24 位 `RP_PROXY_ACCESS_TOKEN`，上游不跟随重定向。
   - *说明：实现的是可持久化的虚构角色/会话状态模拟，不宣称模型具有意识或人类主观感受。*

### 仓库文件说明

- `DeepSeek_RP_Proxy_v4.2.3_voice_fixed.zip`：解压即用的 **v4.2.3 模块化代理工程包（34 个文件）**，已修复真实依赖测试问题并清理临时缓存。
- `Deepseek_RP_Suite_V4_2_3_声线版_已对齐合并.txt`：单 TXT 归档发行档（含免责声明 v2.1、提示词正文、历史对照脚本、完整 34 文件源码附录 A 与已重算的附录 A-1 SHA-256 校验清单）。

### 快速上手

```bash
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DEEPSEEK_API_KEY="你的 DeepSeek API Key"   # PowerShell: $env:DEEPSEEK_API_KEY="..."
python deepseek_rp_proxy.py
```

- OpenAI 兼容 Base URL：`http://127.0.0.1:8765/v1`（健康检查：`GET /health`）
- 强烈建议客户端为每个会话传递唯一 `X-RP-Conversation-ID` 请求头（或 `metadata.conversation_id` / `chat_id`）。

### 常用环境变量

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | 上游 API 地址 |
| `RP_PROXY_HOST` / `RP_PROXY_PORT` | `127.0.0.1` / `8765` | 本地监听地址与端口 |
| `RP_ALLOW_REMOTE` | `0` | 设为 `1` 允许远程监听（须同时配置 ≥24 位令牌） |
| `RP_ACTOR_MODEL` / `RP_DIRECTOR_MODEL` | `deepseek-flash` | 演员与导演默认模型 |
| `RP_DIRECTOR_ENABLED` / `RP_DIRECTOR_EVERY_N` | `1` / `1` | 导演开关与调用频率 |
| `RP_DIRECTOR_EFFORT` / `RP_DIRECTOR_TIMEOUT` | `high` / `90` | 导演思考档位与超时秒数 |
| `RP_REQUIRE_KERNEL_MARKER` | `1` | 仅对含内核标记的 RP 请求启用改写 |
| `RP_VULN_REQUIRE_OOC` | `1` | 脆弱陪伴路由是否要求 OOC 标记 |
| `RP_EMOTION_MEMORY_ENABLED` | `1` | 是否启用本地 SQLite 情感记忆 |
| `RP_EMOTION_DB_PATH` | `./data/emotion_memory.sqlite3` | 本地数据库路径 |
| `RP_EMOTION_MEMORY_MAX_CONTEXT_CHARS` | `24000` | 注入记忆上下文的最大字符数 |

### 本地测试与隐私提醒

```bash
python3 -m compileall -q deepseek_rp_proxy tests deepseek_rp_proxy.py
python3 -m unittest discover -s tests -v
```

- **真实依赖验证**：在 `Python 3.11.2 / FastAPI 0.139.2 / Uvicorn 0.35.0 / HTTPX 0.23.3 / Pydantic 2.13.5 / SQLite3` 环境下已完成合并后两遍完整校验：`compileall` 与全量 `ast.parse()` 零错误，**74 项单元测试全部通过**（已修复 `tests/test_app.py` 因 `httpx` 默认 `ensure_ascii=True` 转义中文导致测试请求体达 1086 bytes 超过 `max_request_bytes=1024` 返回 `413` 的夹具问题）。
- **尚待真实环境验收**：尚未用真实 DeepSeek API 凭证联调、尚未验证真实 SillyTavern 中 `X-RP-Conversation-ID` 请求头透传、尚未完成长程盲测与压力测试。
- **隐私提醒**：虽然 SQLite 数据库保存在本机且不保存 API Key，但恢复的账本内容仍会随正常请求发往你配置的上游 API，请勿将其视为全离线方案；也切勿把真实 API Key 或聊天数据库提交到仓库。

---

## English

[Back to top](#deepseek-rpoptimizedthinking) | [切换至简体中文](#简体中文)

> **Important**: The active release is the **v4.2.3 (Voice Edition)** modular source package and aligned single-file archive (legacy docs and single-file scripts remain archived for reference). Please read the **Disclaimer (v2.1)** carefully before use.

### Errata & Apology

In a previous version of the documentation, the Google model name was mistakenly written as **"Gemini 4 Neno"**. The correct name is **"Gemini 4 Nano"**. This has now been corrected in the aligned **v4.2.3** archive and this README.

I sincerely apologize for any confusion or inconvenience caused by this typo to readers, users, and reviewers. Proofreading checks will be tightened before future releases to prevent similar mistakes.

### Overview

`deepseek-RPOptimizedThinking` (**v4.2.3 Voice Edition**, 2026-12-22) is a prompt engineering and local FastAPI OpenAI-compatible proxy suite optimized for `deepseek-flash` (`DeepSeek-V4.1-Flash-1214`) and `deepseek-v4-pro` (`DeepSeek-V4-Pro-0813`).

- **Author**: 潜水橘猫 (QQ: `3958031820`)
- **Contributing Models**: `Gemini 4 Nano`, `GPT 6.1 Sol`, `Claude`, DeepSeek V4 Pro / Flash (with author-provided base drafts, compute, and testing budget)
- **Active Versions**: Documentation & Proxy Package **v4.2.3 (34 source files)**; main System Prompt remains static at **v4.2.2** to preserve cloud Prefix Cache hits and existing DB keys.
- **License / Usage**: Semi-open source (single-author distribution). Free to download, study, self-host, and create non-commercial modifications/derivatives with attribution, source link, and full disclaimer preserved. Commercial resale, paid deployment/hosting, paid community bundling, or impersonation without written permission is strictly prohibited.

### Not Just for Roleplay: Other Practical Use Cases

Although originally tuned for RP, the core architecture is a **reusable blueprint for stateful, long-horizon LLM apps**:

- **Long-form fiction, interactive storytelling & scriptwriting**: Use `<state_ledger>` to track relationships, injuries, items, unresolved plot threads, and information fog, while the Director model audits cross-chapter continuity.
- **Game NPC dialogue & quest state machines**: Repurpose the 4-tier affinity state machine into quest stages, faction reputation, or NPC trust backed by per-save SQLite isolation.
- **AI companions, language tutors & coaching bots**: Maintain persona baseline, mixed emotional/progress cues, long-term history, and context-aware expression across restarts and context pruning.
- **Dual-model Actor–Director / Maker–Checker pipelines**: Reuse `director.py`'s JSON data-channel pattern (passing audited context in a `user` JSON payload instead of concatenating into the director `system` prompt) to reduce prompt-injection risk.
- **Hardened local OpenAI-compatible proxy with SSE-safe persistence**: Use `deepseek_rp_proxy` as a general FastAPI gateway featuring atomic state writes only after complete SSE `[DONE]` termination, request/response size and concurrency caps, strict CORS allowlists, and true passthrough for non-targeted requests.

### What's New in v4.2.3 & Key Features

1. **Node-Matched Session Continuity (v4.2.3)**
   - Matches stored states against assistant replies actually present in request history (ledger hash, falling back to visible prose hash when clients strip ledgers), preserving continuity after context pruning.
   - Regenerating, swiping, or deleting messages rolls back to the matching point without carrying over discarded replies. New chats without a conversation ID no longer inherit old chats sharing the same opening.
   - Persists locally in SQLite (`./data/emotion_memory.sqlite3`) with new `emotion_nodes` and `emotion_tickets` tables while staying compatible with v4.2.2 databases.
2. **Concurrency Safety & Clean SSE Persistence**
   - Each reply stores its own state node; the latest-state pointer advances strictly by request-start ticket order so late older requests never overwrite newer states.
   - Non-streaming and SSE writes both require `finish_reason in (None, "stop")`; SSE flushes to SQLite **before** yielding `[DONE]`.
3. **5-Field Ledger Integrity Check**
   - Missing or blank entries in any of the five required fields reject the update and preserve the previous valid ledger.
4. **Tighter Prompt-Injection Boundary**
   - Restored emotion memory no longer enters `system`; it is prefixed to the latest `user` message as a JSON data block with `<`, `>`, `【`, and `】` escaped *(reduces injection risk, does not fully eliminate semantic steering)*.
5. **In-Character Crisis Voice & Hardening**
   - Soft, hard, and follow-up crisis directives now include character-voice guidance to stay fully in character and avoid customer-service phrasing, with an independent `<safety_note>` footer on hard-tier triggers.
   - Fixed post-phrase emphasis escalation, DB error isolation so I/O failures do not abort the request, and avoided `chmod` on pre-existing parent directories.
6. **Prefix Cache Layout, Director Supervision & Safe Defaults**
   - Keeps static prompts pinned at the top and dynamic ledgers/briefs at the tail with `0-49 / 50-69 / 70-89 / 90-100` behavioral tiers.
   - Optional Actor–Director supervision (auto-skipped during crisis/follow-up turns); binds to `127.0.0.1` by default (`RP_ALLOW_REMOTE=1` + 24+ char `RP_PROXY_ACCESS_TOKEN` required for remote bind; upstreams do not follow redirects).
   - *Simulates persistent structured state for fictional characters; does not claim model consciousness or subjective feelings.*

### Repository Layout

- `DeepSeek_RP_Proxy_v4.2.3_voice_fixed.zip`: Runnable **v4.2.3** modular Python proxy (**34 files**), cleaned and test-verified.
- `Deepseek_RP_Suite_V4_2_3_声线版_已对齐合并.txt`: Single-file TXT archive containing full docs, Appendix A (all 34 files), and updated Appendix A-1 SHA-256 manifest.

### Quick Start

```bash
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DEEPSEEK_API_KEY="YOUR_DEEPSEEK_API_KEY"   # PowerShell: $env:DEEPSEEK_API_KEY="..."
python deepseek_rp_proxy.py
```

- OpenAI-compatible Base URL: `http://127.0.0.1:8765/v1` (Health check: `GET /health`)
- Recommended: send a unique `X-RP-Conversation-ID` header (or `metadata.conversation_id` / `chat_id`) per chat to avoid fallback key collisions.

### Common Environment Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | Upstream API base URL |
| `RP_PROXY_HOST` / `RP_PROXY_PORT` | `127.0.0.1` / `8765` | Local bind host and port |
| `RP_ALLOW_REMOTE` | `0` | Set `1` for remote bind (requires 24+ char token) |
| `RP_ACTOR_MODEL` / `RP_DIRECTOR_MODEL` | `deepseek-flash` | Default Actor / Director models |
| `RP_DIRECTOR_ENABLED` / `RP_DIRECTOR_EVERY_N` | `1` / `1` | Director toggle and cadence |
| `RP_DIRECTOR_EFFORT` / `RP_DIRECTOR_TIMEOUT` | `high` / `90` | Director reasoning effort and timeout (s) |
| `RP_REQUIRE_KERNEL_MARKER` | `1` | Rewrite only RP requests with the kernel marker |
| `RP_VULN_REQUIRE_OOC` | `1` | Require OOC markers for vulnerability routing |
| `RP_EMOTION_MEMORY_ENABLED` | `1` | Enable local SQLite emotion memory |
| `RP_EMOTION_DB_PATH` | `./data/emotion_memory.sqlite3` | Local SQLite database path |
| `RP_EMOTION_MEMORY_MAX_CONTEXT_CHARS` | `24000` | Max restored memory context characters |

### Local Verification & Limitations

```bash
python3 -m compileall -q deepseek_rp_proxy tests deepseek_rp_proxy.py
python3 -m unittest discover -s tests -v
```

- **Verified locally (two full passes)**: `compileall` and `ast.parse()` across all 28 `.py` files passed with zero syntax errors; **74/74 unittest tests passed** on real `Python 3.11.2 / FastAPI 0.139.2 / Uvicorn 0.35.0 / HTTPX 0.23.3 / Pydantic 2.13.5 / SQLite3` (after fixing `tests/test_app.py` where `httpx`'s default `ensure_ascii=True` bloated a test payload to 1086 bytes past `max_request_bytes=1024`).
- **Still pending real-world verification**: Live DeepSeek API end-to-end runs, verifying `X-RP-Conversation-ID` header forwarding in real SillyTavern setups, and long-horizon/load testing.
- **Privacy note**: While SQLite stores ledgers locally (without API keys), restored memory text is sent back to your configured upstream API with each normal request. Never commit real API keys, access tokens, or local SQLite chat databases to Git.
