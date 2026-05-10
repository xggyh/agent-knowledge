# 模块 5 教学版：Skills 系统一节一节讲

> 这是 L3 Capabilities 层的核心模块。
> - 上一模块讲了"工具"（Tool）——agent 拿着锤子敲钉子。
> - 这一模块讲"技能"（Skill）——你给 agent 一本说明书，告诉它什么时候该敲、敲多深、敲完怎么验收。
>
> 风格延续 01-react-loop-lessons.md：叙事、可背、带 trade-off。

---

# 第 1 节：Skill 是什么？为什么 Tool 不够

**核心问题：模型已经能调用 Read、Bash、Grep 这些工具了，为什么还要发明一个叫"技能"的东西？**

考虑一个真实场景：用户说"帮我把这份 PDF 里的表格转成 Excel"。这件事拆开看，需要 5 步：先 read PDF，再 OCR 不规整的扫描页，找到表格区域，按行列结构抽出数据，最后写到 xlsx。每一步都用现成 tool 做得到，但**模型不一定知道这个组合次序、不一定知道要用哪个库、不一定知道遇到合并单元格该怎么办**。

把这 5 步、连同库选型、连同注意事项写到 system prompt 里？太长了，每次对话都得带，浪费 token。写到一个独立的文件、用户提到 PDF 时再读进来？这就是 Skill。

**Skill 是一份"按需加载的领域说明书"**：

- 它**不是**代码——它的主体是 Markdown 文本，模型读完照做。
- 它**不是**新增的 tool——它告诉模型"用现有 tool 怎么完成这个任务"。
- 它**不是**预先全部塞进 prompt 的——只有在用户/模型判断"该用这个 skill"时才加载。

这一点必须立刻钉死：**Skill 是 prompt 拼装策略，不是 tool 替代品**。它的核心创新点是**渐进式披露**（progressive disclosure）——三个层次的加载粒度：

1. **元数据层**（永远在视野里）：name + description，几十到几百字。模型扫一眼就知道有这个 skill 存在，知道大概什么时候用。
2. **正文层**（触发时加载）：SKILL.md 的 markdown 主体。讲清"具体怎么做"。
3. **资源层**（需要时再读）：scripts/、references/、assets/ 这些子目录，模型用 Read tool 自己取。

这三层是**为了节省 context window 而设计的**。一个仓库可以有几百个 skill，但每次会话只有少数几个被激活，其他都只贡献 60-80 字的元数据。这跟 tool 完全是两种哲学：**tool 一旦注册就永远占着 schema 空间，skill 只在被调用时才占 prompt 空间**。

## 为什么这个区分重要

想象一下：如果把所有 skill 都塞成 tool，模型就要带着 50 个 schema 跑。50 个 schema 占的 token 不少，且模型选择起来更难（"我现在到底是该用 read_pdf 还是 ocr_pdf？"）。

而如果都做成 skill，元数据列表是 8KB 文本（hardcoded 1% context budget——见 Claude Code 的 `SKILL_BUDGET_CONTEXT_PERCENT = 0.01`），全程驻留。**只有当模型决定"我要用 pdf 这个 skill"时，才把那一份完整 SKILL.md 拉进来**。这是个非常划算的交易。

> **要背的话**：Skill = 渐进式披露的 markdown 说明书，三层加载（元数据→正文→资源）。它和 tool 互补不替代——tool 是动作单元，skill 是动作组合的指南。

---

# 第 2 节：Claude Code 的"Skill 即命令"派——把 skill 包装成 SkillTool

第 1 节我们建了 skill 的概念。Claude Code 的实现非常具体：**所有 skill 都通过一个名叫 SkillTool 的工具来调用**。

这听起来很奇怪——刚才不是说 skill ≠ tool 吗？读下去。

## SkillTool 的接口看起来像 tool，本质是 prompt 注入器

模型看到的 SkillTool 长这样：

```
{
  name: "Skill",
  inputSchema: { skill: string, args?: string },
  description: "Execute a skill within the main conversation"
}
```

模型一调用 `Skill({ skill: "pdf", args: "table.pdf" })`，SkillTool 内部做的事不是真的执行什么——它**把 pdf skill 的 SKILL.md 内容拼进对话上下文**，然后把控制权交还给主 loop。下一轮 LLM 调用就带着这份完整说明书继续跑。

**这是一个非常聪明的解耦**：从模型视角看，调 skill 跟调任何 tool 一样规整。从工程视角看，skill 没污染 tool 注册表，只是注入了一段 prompt。SkillTool 是唯一一个对所有 skill 都通用的"包装 tool"。

## 三种 skill 来源：bundled / disk / mcp / remote

Claude Code 把 skill 来源分得很清楚：

**Bundled skills**（程序里写死的）：编译进二进制的 skill，比如 `/skillify`、`/simplify`、`/debug`。它们用 `registerBundledSkill()` 在启动时注册，可以包含 TypeScript 代码生成 prompt（比如 `/lorem-ipsum` 内置一个 token 计数算法），也可以附带 `files` 字段在第一次调用时把参考文件解压到磁盘。

**Disk skills**（文件系统加载的）：从三个位置扫描 `<dir>/skill-name/SKILL.md`：
- 项目级：`./.claude/skills/`
- 用户级：`~/.claude/skills/`
- 策略级（公司管理员配的）：`getManagedFilePath()/.claude/skills/`

**Plugin skills**（第三方市场来的）：通过 plugin 系统加载，带 `pluginInfo` 字段标明出处。

**MCP skills**（远程 MCP 服务器暴露的 prompt）：从 `loadedFrom: 'mcp'` 标识。

**Remote canonical skills**（实验中，ant-only）：通过 `_canonical_<slug>` 命名空间从 GCS/AKI 后端动态拉取。这是 Claude Code 在探索的新方向——**skill 不一定本地存在，可以按需从云端 fetch**。

## 元数据 budget：1% context window

这个数字我希望你死记：**Claude Code 给 skill 列表的 prompt 预算是 context window 的 1%**。200k 上下文就是 8000 字符（见 `DEFAULT_CHAR_BUDGET = 8_000`）。

为什么是 1%？因为再多就挤占任务空间，再少又装不下基本元数据。1% 是一个**保留性的小预算**，迫使每个 skill 的 description 写得简洁——硬限制每条 entry 250 字符（`MAX_LISTING_DESC_CHARS`）。超过预算就启动两阶段降级：先把 non-bundled skill 的描述截短，再不行就只留名字。**bundled skill 永远保留完整描述**——因为 Anthropic 自己确信这些是用户最常用的，必须给完整信号。

## 触发机制：用户 vs 模型

Claude Code 同时支持两条触发路径：

**用户显式触发**：在 CLI 里输入 `/pdf table.pdf`。这是一条 slash command 路径，被 `processPromptSlashCommand()` 处理，跟模型自主调用走的是不同入口但最终拼出同样的 messages。

**模型自主触发**：模型扫描 skill 列表（在 system reminder 里），判断匹配，调用 SkillTool。Claude Code 在 prompt 里写了一行非常生硬的指令：

> "When a skill matches the user's request, this is a BLOCKING REQUIREMENT: invoke the relevant Skill tool BEFORE generating any other response about the task"

"BLOCKING REQUIREMENT" 这种措辞很罕见——Anthropic 在告诉模型："别想自己临场发挥，匹配到就老实调"。这是因为 skill 设计精良时，照做比模型自己重新推一遍要稳得多。

## 两种执行 context：inline vs fork

skill 的 frontmatter 可以声明 `context: inline` 或 `context: fork`：

- **inline**（默认）：skill 内容直接拼进当前对话。**模型还是同一个 agent**，只是被注入了说明书。
- **fork**：起一个 sub-agent，把 skill 内容当作它的 system prompt + user message，独立 token budget 跑完拿结果回来。

inline 适合"用户想中途插嘴指导"的工作流；fork 适合"自包含的、不需要交互的批处理"。**这是延续了 ReAct loop 的 subagent 模式**——skill 既可以是当前 loop 的 prompt 增强，也可以是衍生新 loop 的入口。

> **要背的话**：Claude Code 的 skill 系统 = SkillTool（统一包装）+ 多源加载（bundled/disk/plugin/mcp/remote）+ 1% context budget + inline/fork 两种执行模式。设计核心是"skill 是可替代 tool 调用的接口，但本质是 prompt 注入"。

---

# 第 3 节：OpenClaw 的"Skill 即工作流文档"派——分层目录 + 自动捕获

第 2 节看 Claude Code 把 skill 包装成 tool。**OpenClaw 完全不一样**——它把 skill 直接当成可读文档，配一套半自动的"workshop"机制让 agent 从对话里**学习并提议**新 skill。

## 直接看结构：50+ 顶层 skill 目录

打开 OpenClaw 的 `skills/` 目录，你会看到 50 多个并列的子目录，每个一份 `SKILL.md`：

- `coding-agent/` ——指导 agent 如何后台调用 Codex/Claude Code/OpenCode 干活
- `taskflow/` ——多步任务编排
- `imsg/`、`apple-notes/`、`bear-notes/`、`obsidian/` ——具体平台集成
- `model-usage/`、`session-logs/` ——观测类工作流
- `skill-creator/` ——用 skill 教 agent 怎么写 skill（meta）

**每个 skill 是一份独立 README**。文件结构大概是：

```
skill-name/
├── SKILL.md           # 必需，YAML frontmatter + markdown 主体
├── scripts/            # 可选，可执行脚本
├── references/         # 可选，参考资料
└── assets/             # 可选，输出资源（模板、图片等）
```

frontmatter 里除了 `name` / `description`，OpenClaw 还有一个独特字段：

```yaml
metadata:
  openclaw:
    emoji: "🧩"
    requires:
      anyBins: ["claude", "codex", "opencode", "pi"]
      config: ["skills.entries.coding-agent.enabled"]
    install: [...]
```

`requires` 里声明这个 skill **依赖什么二进制存在、什么配置项打开**——如果 `claude` CLI 没装，这个 skill 在列表里就不显示。`install` 字段甚至可以提供"如何安装缺失依赖"的脚手架。这是 OpenClaw 把 skill 当成"插件式能力"的体现：**skill 自带前置条件检查与安装指引**，不是写死的 prompt 片段。

## .agents/skills：仓库专属的 agent 操作手册

除了 `skills/`（功能性的），OpenClaw 还有 `.agents/skills/` 目录：

- `openclaw-pr-maintainer/` ——OpenClaw 项目维护者的 PR 处理流程
- `openclaw-secret-scanning-maintainer/`、`openclaw-test-heap-leaks/` ——具体维护任务
- `crabbox/`、`parallels-discord-roundtrip/` ——本地化测试套路

**这些 skill 不是给所有用户的——是给"在 OpenClaw 项目里干活的 agent"看的项目专属操作手册**。读 `.agents/skills/openclaw-ghsa-maintainer/SKILL.md` 你会看到诸如"先读 SECURITY.md，再 gh api 查 GHSA body，再核对 shipped tag"这种**领域知识 + 命令清单**的混合体。

这是 OpenClaw 的核心洞察：**skill 不只是功能性的，更是组织流程的载体**。一个项目的 onboarding 手册、一个 oncall 的处理 SOP、一个特定 bug 类型的 triage 步骤——都可以做成 skill 让 agent 自动遵循。

## skill-workshop：agent 自己学着写 skill

这是 OpenClaw 最有想象力的一块。`extensions/skill-workshop/` 是一个 plugin，它在每个 agent turn 之后做两件事：

1. **自动捕获**（`autoCapture`）：用启发式 + 偶尔的 LLM 评审检测"这一段对话里用户做了什么样的纠正/给了什么可复用的指令"。
2. **生成 SkillProposal**：把检测到的可复用工作流写成一份 SKILL.md 草稿，进入"pending"队列。

它的配置（看 `openclaw.plugin.json`）非常工程化：
- `approvalPolicy: pending | auto`：默认"挂起等审"，可改成"自动落盘"。
- `reviewMode: off | heuristic | llm | hybrid`：检测时用哪种判定。
- `reviewInterval`、`reviewMinToolCalls`：多少 turn / tool call 之后才触发一次评审，避免每轮都跑 LLM 烧钱。
- `maxPending`、`maxSkillBytes`：上限保护。
- 安全扫描：critical 级别的发现会让 proposal 进入 `quarantined` 状态，**不能直接落盘**。

**这条线把 skill 系统从"静态资产"变成了"agent 在使用中自我增长的记忆"**。每次用户纠正 agent，潜在地都会变成下次的 skill。这跟 Hermes 的 skill_manager_tool 思路一致（见第 4 节），但 OpenClaw 走得更远——**自动检测 + 评审 + 落盘**，agent 不需要被显式 prompt"快把这个工作流存下来"。

## 触发与加载：靠 system prompt 注入

OpenClaw 没有像 Claude Code 那样搞一个 SkillTool 包装。**模型怎么知道 skill 存在**？答案是：在 system prompt 里有一段"available skills"的元数据列表，里面是 name + description + emoji + 触发条件提示。模型自己识别"这个用户请求匹配 coding-agent skill"之后，**直接按照 SKILL.md 里写的步骤干活**——它不调任何包装 tool，就是顺着说明书一步步执行。

这跟 Claude Code 形成有趣对比：**Claude Code 用 tool 的强制语义把 skill 拉进来；OpenClaw 用 prompt 引导让模型自觉遵循**。前者更确定（模型必须显式调 tool），后者更轻量（不消耗一个 tool slot）。

## OpenClaw 的代价

代价是模型可能不严格按 skill 执行，因为没有"调用了 tool"这种硬证据。如果 skill 写得不够明确，模型可能跳过几步、自己 freestyle。Anthropic 在 Claude Code 里加 "BLOCKING REQUIREMENT" 那种生硬措辞就是为了规避这个问题。

> **要背的话**：OpenClaw 的 skill 系统 = 大量目录式 skill（功能性 skills/ + 项目专属 .agents/skills/）+ requires/install 元数据 + skill-workshop 自动捕获机制。设计核心是"skill 是组织流程载体 + agent 自我增长的记忆"。

---

# 第 4 节：Hermes 的"Skill 即开放标准"派——agentskills.io + 渐进披露 + 终极开放

第 3 节看到 OpenClaw 把 skill 当组织流程载体。**Hermes 走得更远**——它声称兼容 [agentskills.io](https://agentskills.io) 这个第三方开放标准，把 skill 系统设计成跨 agent 框架可移植的格式。

## agentskills.io 是什么

agentskills.io 是一个由 Anthropic 推动、社区积极参与的"AI agent 技能开放标准"。规范的核心几条：

1. **目录约定**：`skill-name/SKILL.md` + 可选 `references/`、`scripts/`、`assets/`、`templates/`。
2. **frontmatter 字段**：必需 `name`（≤64 字符）、`description`（≤1024 字符）；可选 `version`、`license`、`compatibility`、`platforms`、`metadata`。
3. **渐进式披露三层**：metadata → 正文 → 链接资源。

Hermes 完全照这套做。`tools/skills_tool.py` 顶部明确写："Inspired by Anthropic's Claude Skills system with progressive disclosure architecture"，并把字段限制写得严格：`MAX_NAME_LENGTH = 64`、`MAX_DESCRIPTION_LENGTH = 1024`。

**为什么 Hermes 在意这个**？因为 Hermes 的目标用户是研究者 + 个人爱好者，他们的 skill 可能来自多个上游：自己写的、Anthropic 官方的、第三方仓库的。**遵循开放标准意味着同一份 SKILL.md 能在 Hermes、Claude Code、其他兼容 agent 上跑**——这是一个生态杠杆。Hermes 押注"未来 skill 像 npm package 一样有市场",所以协议上保持兼容比追求自定义功能更重要。

## skill 分桶：bundled / optional / 用户创建 / 第三方

Hermes 的 skill 来源比 OpenClaw 还多一个维度——**社区市场**：

**Bundled**（仓库里 `skills/` 目录的）：按行业分桶（apple/、devops/、productivity/、software-development/、creative/、research/...）。安装时复制到 `~/.hermes/skills/`，**所有用户默认有**。

**Optional**（仓库里 `optional-skills/` 目录的）：分类同上，但**默认不复制到本地**。这些是"官方策划但不是每个人都需要"——比如某个 niche 集成、需要付费 API key 的那种。用户通过 `hermes skills install` 显式装。

**用户创建**：用户自己在 `~/.hermes/skills/` 写的，或通过 skill_manager_tool 让 agent 写的。

**第三方 hub**（`tools/skills_hub.py`）：从 GitHub 仓库、Anthropic 官方 marketplace、ClawHub、LobeHub 等远程源拉取。每个 source 有 `trust_level: builtin | trusted | community`——**信任级别决定要不要做安全扫描**。

这种**多源 + trust level + 显式安装**的设计是从包管理器（npm/cargo/brew）借鉴的。Hermes 把 skill 当成"agent 的 lib 包"——可以搜、可以装、可以版本化、可以验证签名。

## 关键文件：skills_tool.py、skill_commands.py、skill_preprocessing.py

三段代码各管一摊：

**`skills_tool.py`**：暴露给 agent 的 `skills_list` / `skill_view` 两个 tool。`skills_list` 返回所有 skill 的 name+description（tier 1 元数据），`skill_view(name)` 返回单个 skill 完整内容（tier 2），`skill_view(name, file_path)` 加载 references/ 里的某个文件（tier 3）。**这是显式的渐进披露 API**——模型自己掌握节奏。

**`skill_commands.py`**：扫描 `~/.hermes/skills/` 把每个 skill 变成 `/skill-name` slash command（注意：Telegram 命令名不能有 hyphen，所以 `/claude-code` 在 Telegram 里会被注册成 `/claude_code`——见 `resolve_skill_command_key`）。**Hermes 同时支持模型自主调（用 skills_list+skill_view）和用户显式调（/skill-name）**。

**`skill_preprocessing.py`**：处理 SKILL.md 加载时的两类替换：
1. `${HERMES_SKILL_DIR}` / `${HERMES_SESSION_ID}` 模板变量替换
2. `` !`shell command` `` 内联 shell 执行（受 `inline_shell_timeout` 保护，输出截断到 4000 字符）

**这层预处理 Claude Code 也有**（loadSkillsDir.ts 里替换 `${CLAUDE_SKILL_DIR}`），思路一致。

## 自主 skill 创建：skill_manager_tool

Hermes 给 agent 提供了一个名叫 `skill_manager_tool` 的工具，它有 6 个 action：`create / edit / patch / delete / write_file / remove_file`。**agent 可以在不同 conversation 里通过这个工具自己写 skill**——比如 user 让 agent 做完一个复杂任务，agent 主动说"我把这次的步骤存成 skill 吧，下次类似的任务可以直接调"。

这跟 OpenClaw 的 skill-workshop 思路一样，但 Hermes 把它做成 **explicit tool**——模型自己决定什么时候创建 skill，没有自动检测层。安全角度，Hermes 的设计哲学是"agent 反正能通过 terminal tool 跑任意代码，再加一层 skill scan 没意义"——所以 `guard_agent_created` 默认是关的，但用户可以打开做"belt-and-suspenders"防御。

## 平台过滤与配置变量声明

Hermes 还有两个独特设计：

**platforms 字段**：skill frontmatter 里写 `platforms: [macos]`，apple-notes 这种 macOS-only 的 skill 在 Linux 上自动被过滤——既不在 skills_list 里出现，也不能通过 /command 调用。这是**让 skill 库跨平台共存**的简洁解法。

**config 声明**：skill 可以在 frontmatter 里声明它需要的配置项，比如：
```yaml
metadata:
  hermes:
    config:
      - key: wiki.path
        description: Path to the LLM Wiki directory
        default: "~/wiki"
        prompt: Wiki directory path
```

启动时 Hermes 扫所有 skill 收集 config 声明，统一注入到 config.yaml schema。skill 加载时 `_inject_skill_config` 自动把当前值拼进 prompt（"[Skill config: wiki.path = /Users/foo/wiki]"），**模型不需要再去读 config.yaml**。这是把"配置即上下文"做到了极致。

> **要背的话**：Hermes 的 skill 系统 = agentskills.io 开放标准 + 多源市场（bundled/optional/hub） + skills_list/skill_view 显式渐进披露 + skill_manager_tool 自主创建 + platforms 过滤 + config 声明。设计核心是"skill 是可移植、可分发、可版本化的 agent 能力包"。

---

# 第 5 节：三种哲学的本质对比

我们看完三家了，做对比。

## 一句话哲学

- **Claude Code 是"Skill 即包装 Tool"派**：所有 skill 通过 SkillTool 注入，强制 BLOCKING 调用语义，1% context budget 严控元数据。
- **OpenClaw 是"Skill 即工作流文档 + 自我增长"派**：大量目录式 skill（含项目专属 .agents/），workshop 自动捕获新 skill。
- **Hermes 是"Skill 即开放标准包"派**：押注 agentskills.io 跨框架兼容，多源市场化，agent 自主创建。

## 对比矩阵

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| Skill 本体 | Markdown + 内置 TS（bundled） | Markdown + 元数据 requires/install | Markdown，遵循 agentskills.io |
| 加载策略 | 元数据列表全注入（1% budget） | system prompt 中列出 | skills_list tool 显式查询 |
| 触发机制 | SkillTool 强制 BLOCKING | system prompt 引导 | /command 或 skill_view |
| 多来源 | bundled / disk / plugin / mcp / remote | skills/ + .agents/skills/ + plugin | bundled / optional / hub / 用户创建 |
| 自我创建 | /skillify（用户 invoke） | skill-workshop（自动 propose） | skill_manager_tool（agent 主动） |
| 跨框架兼容 | 否 | 否 | 是（agentskills.io） |
| 平台过滤 | 否（看 isEnabled） | 看 requires.anyBins | platforms 字段 |
| 安全模型 | safe properties 白名单 | proposal 安全扫描 + quarantine | trust level + skills_guard 扫描 |

## 三个真问题及三家的答案

**问题 1：什么时候触发 skill？**
- Claude Code：模型扫元数据自主决定 + 可强制 BLOCKING
- OpenClaw：模型读 system prompt 自主决定
- Hermes：用户 /command 显式 + 模型用 skills_list 看再 skill_view

**问题 2：skill 怎么"长大"？**
- Claude Code：用户调 /skillify 把当前会话存成 skill
- OpenClaw：workshop 自动检测对话里的可复用模式生成 proposal
- Hermes：agent 在合适时机主动调 skill_manager_tool 写 skill

**问题 3：第三方 skill 怎么进来？**
- Claude Code：通过 plugin 系统，pluginInfo 字段标识
- OpenClaw：自己复制到 skills/ 目录即可
- Hermes：通过 hub 安装（GitHub source/marketplace），有 trust level 与扫描

## 一个反直觉观察

很多人会觉得 Hermes 的 agentskills.io 兼容是"最先进"——开放标准、生态思维。**但实际工程里，Claude Code 的封闭做法可能跑得最稳**。

为什么？因为开放标准意味着你不能强制语义。Hermes 的 skill 一旦被加载，模型自己消化——如果 skill 写得不严格，可能跳步。Claude Code 用 SkillTool 强制 BLOCKING + safe properties 白名单 + permission rule（`allow Skill(commit:*)` 这种细粒度规则），**每一步都有兜底**。

这是软件工程的老道理：**开放性的成本是失去强制力**。Hermes 选了开放，OpenClaw 选了灵活，Claude Code 选了严格——三种选择没有绝对对错，看你产品要什么。

---

# 第 6 节：8 条面试必背原则

读完前 5 节，浓缩成 8 条原则。每条建议你能用 2-3 句话展开。

## 原则 1：Skill 是 prompt 拼装策略，不是 tool 替代品

Skill 的本体是 Markdown 说明书，告诉模型"用现有 tool 怎么完成这个任务"。它不引入新动作，只引入"动作组合的指南"。Tool 是动作单元，Skill 是工作流。两者互补：tool 是锤子，skill 是装修手册。

## 原则 2：渐进式披露三层（progressive disclosure）

元数据（永远在视野，name+description）→ 正文（触发时加载，SKILL.md 主体）→ 资源（需要时再读，scripts/references/assets）。这三层让你可以注册几百个 skill 而不撑爆 context window。具体到 Claude Code，元数据预算是 context window 的 1%（200k 时 8000 字符），硬限每条 entry 250 字符。

## 原则 3：Skill 通过 SkillTool 包装是聪明解耦

把 skill 暴露成一个统一的 SkillTool，模型用 `Skill({skill: "pdf"})` 调用，内部其实是把 SKILL.md 内容注入对话——**模型视角下 skill 跟 tool 同构，工程视角下 skill 没污染 tool 注册表**。这是 Claude Code 的设计核心。OpenClaw 没用包装 tool 而是直接 prompt 引导，更轻量但少了强制语义。

## 原则 4：触发机制有三种且可叠加

(1) **用户显式 `/skill-name`**——slash command 路径；(2) **模型自主匹配**——扫元数据后调 SkillTool；(3) **用户/agent 自主创建**——/skillify、skill-workshop、skill_manager_tool。**好的 skill 系统应该三种都支持**，且模型自主触发要有"BLOCKING REQUIREMENT"这种生硬指令兜底，否则模型会自己 freestyle。

## 原则 5：Skill 元数据要带 frontmatter，含 name + description + 触发提示

最基本：name（≤64 字符）+ description（≤1024 字符）。description 必须包含"什么时候用这个 skill 的具体提示"——这是模型唯一可读到的判断依据。Claude Code 用专门的 `whenToUse` 字段加强；Hermes 用 `metadata.hermes.tags + related_skills` 帮助模型推荐。**永远不要把 when-to-use 信息写在 SKILL.md 正文里**，因为正文只在触发后才被读。

## 原则 6：Skill 之间有依赖与平台限制

OpenClaw 的 `requires.anyBins`、Hermes 的 `platforms`、`prerequisites.commands` 都在做同一件事：**skill 自带前置条件检查**。如果环境不满足，skill 不出现在列表里——避免模型调一个肯定会失败的 skill。**这一层在没有它之前 agent 经常 fall through**：模型调用某个依赖未装的 skill，跑一半发现命令不存在。

## 原则 7：Skill 自我创建是 agent 长期记忆的必经路径

三家都有：Claude Code 的 /skillify（用户触发）、OpenClaw 的 skill-workshop（自动检测）、Hermes 的 skill_manager_tool（agent 主动）。**这是 agent 从"每次 cold start"走向"积累式提升"的关键机制**——把成功的工作流固化成可复用的 skill。设计要点：自动化程度越高需要越严格的安全扫描（OpenClaw 有 critical findings → quarantine 机制）。

## 原则 8：Skill 可以是开放标准，也可以是封闭强制——看你押什么

Hermes 押 agentskills.io 开放标准，目标是跨 agent 框架可移植。Claude Code 用封闭强制（SkillTool BLOCKING + safe properties 白名单），目标是产品级稳定。**这是产品定位差异**：研究/社区项目偏好开放（生态杠杆），商业产品偏好封闭（执行力稳定）。如果你做面向开发者的 agent SDK，押开放；做面向终端用户的 agent 产品，押封闭。

---

# 第 7 节：5 个可以直接抄的具体模式

如果你现在要写自己的 skill 系统，最直接可抄的 5 个模式：

## 模式 1：三层目录约定

```
skill-name/
├── SKILL.md           # 必需，YAML frontmatter + markdown 主体
├── references/         # 可选，模型按需 Read
├── scripts/            # 可选，可执行
└── assets/             # 可选，输出资源（模板等）
```

这是 agentskills.io 标准。直接照抄能让你的 skill 兼容生态。

## 模式 2：1% context budget + 元数据降级

给 skill 列表一个**硬上限**（1% context window 是个好起点）。超了就分两阶段降级：先把 non-bundled 的 description 截短，再不行就只留 name。bundled（核心）的永远保留完整描述。

## 模式 3：SkillTool 统一包装 + permission rule

把所有 skill 暴露成单一 SkillTool（`{skill: string, args?: string}`）让模型调。这样 skill 不污染 tool 注册表。配套的 permission rule 用 `Skill(commit)` 或 `Skill(review:*)` 这种语法管理细粒度权限。

## 模式 4：渐进披露 API 三件套

`skills_list()` → 返回所有 skill 的 name+description；`skill_view(name)` → 返回单个 skill 完整 SKILL.md；`skill_view(name, file_path)` → 加载 references/ 里某个文件。**让模型自己掌握加载节奏**，不要全部一次塞进 prompt。

## 模式 5：自我创建工具 + 安全扫描兜底

提供一个让 agent 写 skill 的 tool（create/edit/patch/delete/write_file）。如果 agent 自动创建：加一个安全扫描层（critical 级别 → quarantine）。如果用户审核后才落盘：可以省掉扫描，但要有清晰的 pending → applied 流程。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答：

- **Plugin 系统怎么和 skill 集成**？plugin 自带的 skill 怎么注册、怎么权限隔离？→ 模块"Plugin / 扩展系统"
- **MCP 怎么把远程 skill 暴露成本地 skill**？mcpSkillBuilders 内部细节？→ 模块"MCP 协议"
- **fork context 的 sub-agent 跟 main agent 怎么共享 skill 列表**？skill 嵌套调用的 query depth 控制？→ 模块"Subagent / Delegation"
- **skill 用法 telemetry 怎么收**？recordSkillUsage 影响什么排序？→ 模块"Telemetry / Analytics"
- **skill 的 system prompt 注入和 system reminder 是什么关系**？→ 模块"Prompt 工程"

这些会在后续模块逐个揭晓。先把第 1-2 节学透——它们是 skill 系统的坐标系。

---

# 学习路径推荐

如果你之后要复习这一节：
1. **第一遍**：通读第 1~5 节，理解三种哲学。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述一遍。
3. **第三遍**：对照第 7 节的 5 个模式，自己设计一个迷你 skill（比如"git rebase 助手"），写 SKILL.md 全过程。
4. **第四遍（实战）**：在三个 repo 里各挑一个 skill 仔细读 SKILL.md，体会三家不同的写作风格——Claude Code 偏命令式、OpenClaw 偏流程式、Hermes 偏教程式。

第 1-2 节是后续 plugin/MCP/subagent 模块的坐标系。学透 skill 怎么从 markdown 变成模型可调用的能力，才能理解上层 plugin 系统怎么搭建。
