# Agent Harness 统筹架构 — 三 Repo 横向地图

> 本文目的：在深入任何子系统之前，先把"一个完整 agent harness 由哪些模块组成"这个抽象层定下来，再把 claude-code（Anthropic 泄漏）/ openclaw / hermes-agent 三个真实工程映射到同一张图上。
>
> 后续每挑一个模块下钻，就在 `notes/NN-<模块名>.md` 里展开。

---

## 一、什么是"完整的 agent harness"

把"agent harness"理解成包裹在 LLM 外面、把它驯化成**可被人类用、可调度、可持久化、可扩展**的运行时。它不是一个 ReAct loop，而是一座**七层立交桥**：

```
╔═════════════════════════════════════════════════════════════╗
║  L0  SURFACE / I/O                                          ║
║      用户怎么和 agent 说话                                    ║
║      [TUI]  [Multi-Platform Gateway]  [IDE Bridge]          ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L1  ROUTING / SESSION                                       ║
║      用户输入到达 agent core 之前的调度层                     ║
║      [Slash Commands]  [Session Manager]  [Approval Gate]   ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L2  AGENT CORE  ←★ "the brain"                              ║
║      [ReAct Loop]  [Model Provider]  [Context Compaction]   ║
║      [System Prompt / Personality / Output Style]            ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L3  CAPABILITIES                                            ║
║      agent 能做什么——所有可调用的能力                        ║
║      [Built-in Tools]  [MCP]  [Skills]                       ║
║      [Subagent / Delegation]  [Hooks]                        ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L4  EXECUTION SUBSTRATE                                     ║
║      工具实际跑在哪里                                          ║
║      [Sandbox / Runtime Backend: local/Docker/SSH/Modal/…]  ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L5  PERSISTENCE                                             ║
║      跨会话留下来的东西                                        ║
║      [Memory]  [Sessions]  [Config / Secrets]                ║
╚═════════════════════════════════════════════════════════════╝
                            ⇅
╔═════════════════════════════════════════════════════════════╗
║  L6  AUTONOMY / LIFECYCLE                                    ║
║      不需要人在场也能跑的部分                                  ║
║      [Cron / Scheduler]  [Background Services]               ║
║      [Plugin / Extension SDK]  [Telemetry]                   ║
╚═════════════════════════════════════════════════════════════╝
```

---

## 二、模块定义（精简版，一句话讲清楚每个模块在管什么）

### L0 Surface
- **TUI**：终端里的多行输入、流式输出、自动补全、中断/重定向。
- **Multi-Platform Gateway**：让同一个 agent 能在 Telegram / Discord / Slack / WhatsApp / Signal / iMessage 上被消息驱动。
- **IDE Bridge**：VSCode / JetBrains 插件协议（diff 显示、文件打开、光标位置等）。

### L1 Routing / Session
- **Slash Commands**：`/help` `/clear` `/compact` `/model` 这类不进入 LLM 的客户端指令。
- **Session Manager**：一个会话的存读、resume、列表、跨会话搜索。
- **Approval Gate**：危险操作前的人工放行（执行前 prompt 用户、allowlist、dry-run）。

### L2 Agent Core ★
- **ReAct Loop**：调 LLM → 解析 tool_use → 派发执行 → 回灌 tool_result → 判断停止。心脏。
- **Model Provider**：同一个 agent 怎么对接 N 家 LLM（Anthropic / OpenAI / OpenRouter / 本地 vLLM…）。
- **Context Compaction**：token 预算、滑窗、消息合并、auto-compact 触发条件。决定 agent 能不能跑长任务。
- **System Prompt / Personality / Output Style**：人格化与领域定向。

### L3 Capabilities
- **Built-in Tools**：File / Bash / Web / Grep / Edit 这些"出厂自带"的工具。
- **MCP**：Model Context Protocol，把外部进程变成 tool/resource provider。
- **Skills**：可复用的"操作手册"（通常是 markdown），按需加载到上下文。
- **Subagent / Delegation**：父 agent 把子任务派给子 agent，结果回收。Task / Agent tool。
- **Hooks**：生命周期钩子（pre-tool / post-tool / session-start / stop / notify…），由 harness 自己执行而非 LLM 决策。

### L4 Execution Substrate
- **Sandbox / Runtime Backend**：tool（特别是 Bash）实际跑在哪——本机 / Docker / SSH / Daytona / Modal / Vercel Sandbox。决定 agent 是不是真的"和你的笔记本解耦"。

### L5 Persistence
- **Memory**：跨会话的事实/偏好/项目知识（典型实现：MEMORY.md + 多份分类文件）。
- **Sessions**：原始会话历史、可 resume。
- **Config / Secrets**：settings.json、env、API key 安全存储。

### L6 Autonomy / Lifecycle
- **Cron / Scheduler**：定时唤醒 agent 跑任务；或同一会话内自调度（ScheduleWakeup）。
- **Background Services**：autoDream（记忆整理）、KAIROS（proactive watcher）这类不被 LLM tool call 直接触发、由 harness 在后台跑的常驻进程。
- **Plugin / Extension SDK**：第三方扩展的契约（plugin.json / 动态加载）。
- **Telemetry**：埋点、cost tracking、debug trace。

---

## 三、横向矩阵：模块 × Repo

> 每格只填**模块在 repo 里的位置**和**一句辨识性观察**。深入留给后续单模块笔记。
> 标 `?` 的格子是看目录命名推测、还没读代码确认。

| 模块 | claude-code (TS, Anthropic 泄漏) | openclaw (TS, 多端产品) | hermes-agent (Python, Nous Research) |
|------|--------------------------------|------------------------|-------------------------------------|
| **TUI** | `src/ink/`, `src/components/`（React+Ink） | `src/tui/`, `src/terminal/`, `ui-tui/` | `tui_gateway/`, `ui-tui/` |
| **Gateway** | 不是它的设计点：CLI-first | `src/gateway/`, `src/channels/` + `extensions/{discord,slack,telegram,whatsapp,signal,...}` | `gateway/platforms/` + `gateway/builtin_hooks/` |
| **IDE Bridge** | `src/bridge/` ← Anthropic 自己的 IDE 插件协议 | `extensions/acpx`（ACP=Agent Communication Protocol） | `acp_adapter/`, `acp_registry/` |
| **Slash Commands** | `src/commands/<name>/` 一坨子目录（/agents /compact /context /effort /memory /model /skills /tasks /thinkback /ultraplan…） | `src/commands/` | `hermes_cli/`（CLI 入口） + skills 也走 `/<name>` |
| **Session Manager** | `src/services/SessionMemory/`, `src/state/` | `src/sessions/` | `tests/hermes_state/` 暗示有 state 层；具体路径待查 |
| **Approval Gate** | `src/hooks/toolPermission/`, `src/utils/permissions/`, `src/components/permissions/` | `src/security/`, `security/opengrep/` | `gateway/builtin_hooks/`（command approval）+ `hermes doctor` |
| **ReAct Loop** ★ | `src/QueryEngine.ts` + `src/query.ts` + `src/query/` | `src/agents/`, `src/flows/`, `src/chat/`, `src/interactive/` | `agent/` + `agent/transports/` |
| **Model Provider** | 单一 Anthropic（`src/services/api/`）；可推测含 Bedrock/Vertex 适配但未必启用 | `extensions/{anthropic, anthropic-vertex, openai, openrouter, deepseek, kimi-coding, mistral, moonshot, qwen, xai, zai, ollama, vllm, sglang, fireworks, groq, cerebras, perplexity, …}` ← **最丰富，~30+ provider** | `providers/` + `plugins/model-providers/` |
| **Context Compaction** | `src/services/compact/`, `src/services/extractMemories/`, `src/services/AgentSummary/`, `src/utils/messages/` | `src/context-engine/` ← 命名很直接 | `plugins/context_engine/`（与 openclaw 同名！强暗示血缘关系） |
| **Personality / Output Style** | `src/outputStyles/` | 看似散在 config | 内置 `/personality` 命令 + Honcho dialectic user model |
| **Built-in Tools** | `src/tools/<ToolName>/` 标准化（每个 tool 一个目录） | `src/tools/` + `tools/` | `tools/` + `tools/browser_providers/`, `tools/web_providers/` |
| **MCP** | `src/services/mcp/`, `src/utils/mcp/`, `src/tools/MCPTool/`, `src/tools/McpAuthTool/` | `src/mcp/` | `optional-skills/mcp/`, `skills/mcp/` |
| **Skills** | `src/skills/`, `src/skills/bundled/`, `src/tools/SkillTool/`, `src/commands/skills/` | `skills/<N 个>` 顶层 + `extensions/skill-workshop` | `skills/<分类>/` + `optional-skills/<分类>/` ← 分类粒度最大 |
| **Subagent / Delegation** | `src/coordinator/`（swarm）+ `src/utils/swarm/` + `src/utils/ultraplan/` + `src/tasks/{LocalAgent,RemoteAgent,InProcessTeammate,DreamTask}.ts` + `src/tools/AgentTool/` + `src/tools/Task*Tool/` ← **最成体系** | `src/tasks/`（细节待查） | `agent/transports/` 暗示 subagent 走 transport 抽象 |
| **Hooks** | `src/hooks/`, `src/utils/hooks/`, `src/components/hooks/`, `src/commands/hooks/` | `src/hooks/`, `git-hooks/` | `gateway/builtin_hooks/` |
| **Sandbox / Runtime Backend** | `src/utils/sandbox/`, `src/components/sandbox/`, `src/commands/sandbox-toggle/`, `src/utils/computerUse/`, `src/utils/teleport/` (远程跑) | `scripts/clawdock/`, `scripts/podman/`, `scripts/k8s/`, `scripts/systemd/` 暗示多种部署 | `tools/environments/`（local/Docker/SSH/Singularity/Modal/Daytona/Vercel — 文档说有 7 种） |
| **Memory** | `src/memdir/`, `src/utils/memory/`, `src/services/extractMemories/`, `src/services/SessionMemory/`, `src/services/teamMemorySync/`, `src/services/autoDream/` ← **最分层（含 dream 后台 consolidation）** | `extensions/{memory-core, memory-lancedb, memory-wiki, active-memory}` + `src/memory/`, `src/memory-host-sdk/`, `packages/memory-host-sdk` ← **可插拔 memory backend（含 lancedb 向量库）** | `plugins/memory/` |
| **Sessions Store** | `src/services/SessionMemory/` | `src/sessions/` | `tests/hermes_state/`、未确认主路径 |
| **Config / Secrets** | `src/utils/settings/`, `src/utils/secureStorage/`, `src/services/settingsSync/`, `src/services/remoteManagedSettings/` ← **含远程托管设置** | `src/config/`, `src/secrets/`, `config/` | `pyproject.toml` + 环境变量 + `hermes config set` |
| **Cron / Scheduler** | `src/tools/ScheduleCronTool/` + `src/tools/SleepTool/` | `src/cron/` | `cron/` |
| **Background Services** | `src/services/autoDream/`（记忆整理）、KAIROS / ULTRAPLAN（README 提到，路径待查） | `extensions/active-memory`, `src/daemon/` | （待查） |
| **Plugin / Extension SDK** | `src/plugins/`, `src/plugins/bundled/`, `src/services/plugins/`, `src/utils/plugins/`, `src/commands/plugin/` | **`packages/plugin-sdk/`, `packages/plugin-package-contract/`, `packages/sdk/`** ← 公开 SDK，鼓励第三方写扩展 | `plugins/<N 个内置>` + `pyproject.toml` 里的 entry points |
| **Telemetry** | `src/utils/telemetry/`, `src/services/analytics/`, `src/services/policyLimits/` | `extensions/diagnostics-otel`, `extensions/diagnostics-prometheus` | `plugins/observability/` |

---

## 四、看完矩阵的几条关键观察（先不展开，是后续下钻方向）

1. **三者血缘极强，几乎是同一架构思路的三种实现**：
   - openclaw 有 `extensions/migrate-claude` + `extensions/migrate-hermes`
   - hermes 有 `hermes claw migrate`
   - 都用 `context-engine` / `context_engine` 命名上下文压缩
   - 都把 skills、MCP、hooks、cron、subagent 列为一等公民
   ⇒ 假设：**openclaw 和 hermes 都从 claude-code 取经；hermes 出自 OpenClaw 团队或近亲**。

2. **关键差异在"开放度"**：
   | 维度 | claude-code | openclaw | hermes-agent |
   |------|------------|----------|--------------|
   | Model provider 数量 | 1（封闭） | ~30+（最开放） | ~10+（开放） |
   | Plugin SDK 是否对外 | 内部 | **有正式 SDK package** | 走 Python entry points |
   | Sandbox 后端 | 本机 + teleport | 多种部署脚本但未明示统一抽象 | **明确 7 种 backend** |
   | 多端 gateway | 不做 | 做（最广，含 iMessage/QQ/Zalo 等） | 做（5 主流 + email） |

3. **claude-code 独有的"奢侈"模块**（其他俩没有或弱）：
   - `coordinator/` + `utils/swarm/` + `utils/ultraplan/` — 多 agent 编排最完整
   - `services/autoDream/` — 后台记忆整理子 agent
   - `tasks/{LocalAgent,RemoteAgent,InProcessTeammate}` — task 多种执行后端的统一抽象
   - `bridge/` — 第一方 IDE 协议
   - `services/remoteManagedSettings/` — 企业级远程托管配置
   - `buddy/` — Tamagotchi 彩蛋 ：）

4. **openclaw 独有的"野心"**：
   - 30+ model provider extension 放进同一个 monorepo
   - `apps/{android,ios,macos,…}` — 不只是 CLI，是真正的多端 app
   - `packages/plugin-sdk` + `packages/plugin-package-contract` — 公开扩展契约
   - `extensions/memory-lancedb` — 向量数据库 memory backend

5. **hermes 独有的"研究气质"**：
   - `environments/`（含 `hermes_swe_env`, `terminal_test_env`） — RL 训练环境
   - `tinker-atropos/` — Atropos RL 框架对接
   - `optional-skills/{security, finance, mlops, …}` — 把 skills 按行业分包
   - 文档里强调"自我改进闭环"——skill 自我创建 + 自我优化（待验证实现）

---

## 五、下钻路径建议

按"对设计自己的 harness 帮助最大"排序，建议这样切：

1. **L2 Agent Core / ReAct Loop** — 心脏先看，三者各有写法（TS event-driven vs Python async）。
2. **L3 Subagent / Delegation** — 这是 claude-code 最强项（coordinator/swarm/tasks/Agent tool 一整套）。
3. **L2 Context Compaction** — 三者都叫 context-engine，看实现策略差异。
4. **L5 Memory** — 三者分歧最大：claude-code 走 markdown 文件 + autoDream consolidation；openclaw 走可插拔（含向量库）；hermes 走 plugin。
5. **L3 Skills** — agentskills.io 标准 vs claude-code bundled skills 的对比。
6. **L3 Hooks + L1 Approval Gate** — 安全模型。
7. **L3 MCP** — 三者都有，看是否已经趋同。
8. **L4 Sandbox / Runtime Backend** — hermes 7-backend 抽象 vs claude-code teleport。
9. **L0 Gateway** — 多平台路由，对比 openclaw 和 hermes。
10. **L6 Cron + Background Services** — autoDream 这种"agent 自己梦"的设计。

---

## 六、待解决的认知盲点

- [ ] openclaw 的 ReAct loop 主入口（`src/agents/` vs `src/flows/` vs `src/chat/` 哪个是真心脏）
- [ ] hermes `agent/transports/` 是 subagent transport 还是 model transport
- [ ] claude-code KAIROS 在源码里的具体路径
- [ ] 三者的 system prompt 模板长什么样、可不可对比
- [ ] claude-code `entrypoints/sdk/` 是不是 Anthropic Agent SDK 的源码
