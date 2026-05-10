# 模块 11 教学版：Cron + Background Services + Plugin SDK 一节一节讲

> 这是 L6 Autonomy / Lifecycle 层的核心一节。
> 它回答一个非常具体的问题：**当用户没在敲键盘的时候，agent 应该做点什么？**

---

# 第 1 节：自主性的三种含义——先把概念分干净

学这一节之前我们一直在讲"用户发话 → agent 响应"。这是一个**反应式**的循环。但真正的产品级 agent 还有第二条线：**没有用户输入的时候，agent 自己醒过来做事**。这条线我叫它**自主性**（autonomy）。

自主性听起来很玄。但拆开看其实是三件具体的事，三个真实 harness 给了三种不同的实现：

**一是「定时唤醒」——Cron**。用户说"每天早上 9 点给我一个新闻摘要"，于是有人得在 9 点的时候把这个 prompt 塞回 agent 里跑。这件事很朴素，但实现起来藏着大量决策：用 cron 表达式还是自然语言？谁触发？跑在哪个 session？跑完结果送到哪？

**二是「常驻服务」——Background Services**。agent 在你睡觉的时候自己整理记忆（autoDream）、agent 在你工作的时候在后台盯着日志主动出手（KAIROS）、agent 自己定期归档没用的技能（Curator）。这些不是用户触发的，是**agent 在某种条件下自己起念头**做的事。

**三是「扩展契约」——Plugin SDK**。agent 不可能什么都自己干。它需要让第三方写插件接进来——做 memory 后端、做 channel 适配器、做新的 LLM provider。这件事看起来和"自主性"无关，但实际上**这是自主性的反面**：你想要 agent 自己做的事越多，你就越需要一套让外部能扩展它的契约，否则核心代码会被无限堆积的"自动化场景"压垮。

把这三件事放在同一节讲，是因为它们**都在解决同一个问题：核心循环之外的事，怎么有秩序地做**。Cron 是定时的、Background Services 是常驻的、Plugin SDK 是拓展的——三个都是在给 agent 加上"额外的生命"。

> **要背的话**：自主性 = 定时触发（Cron）+ 常驻进程（Background Services）+ 扩展契约（Plugin SDK），三者都是"主循环之外的生命"。

---

# 第 2 节：Cron——从 cron 表达式到自然语言，谁来启动它

我们先看 Cron。这个词大家都熟，Unix 上有 crontab 嘛。但 agent 里的 Cron 不一样，因为它要解决三个 Unix crontab 解决不了的问题：**谁来启动？跑在哪个上下文？跑完结果送到哪？**

## 触发方式：cron 表达式 vs 自然语言

最朴素的做法是直接接受 5 字段 cron 表达式（"M H DoM Mon DoW"），这是 Unix 老传统。**Claude Code 选了这条路**——它的 CronCreate 工具让 LLM 自己决定怎么把"每天早上 9 点"翻译成 `0 9 * * *`。这有个好处：表达式是封闭的、可验证的、可计算下一次触发时间，工具层一目了然。

**Hermes 走得更激进**——它接受多种格式同时存在：cron 表达式（`0 9 * * *`）、间隔（`every 30m`、`every 2h`）、相对时间（`30m`、`2h`、`1d`）、ISO 时间戳（`2026-02-03T14:00`）。它的 README 直接说"all in natural language, running unattended"——意思是用户对着 LLM 说"每隔半小时帮我看下日志"，LLM 解析成 `every 30m` 这种半结构化字符串，再交给 cron。

**OpenClaw 的做法最结构化**——它把 schedule 做成 discriminated union：`{kind: "at", at: "..."}`、`{kind: "every", everyMs: 1800000}`、`{kind: "cron", expr: "...", tz: "...", staggerMs: ...}`。注意它不在字符串层面玩，而是**类型已经分好**。最特别的是它有一个 `staggerMs` 字段——你设置"每分钟跑"的时候，调度器会在 0-N 毫秒里随机一个偏移避免所有用户同时撞 API。

这三种实现有个共同的隐藏智慧。**Claude Code 的提示词里有一段非常有信息量的"避开整点"建议**：每个用户问"hourly"，LLM 都会给 `0 * * * *`，结果全球用户的请求都在整点撞向 API。所以 Claude Code 的 cron prompt 教 LLM **故意挑非整点的分钟**——`7 * * * *` 而不是 `0 * * * *`，`57 8 * * *` 而不是 `0 9 * * *`。这是分布式 agent 时代的小常识：**整点雷暴是真的存在的**。

## 谁启动：harness daemon vs 系统 cron

agent 的 cron 必须由**进程内的调度器**启动，不能用系统 crontab。原因显然：进程要保有 agent 的运行时上下文（凭据、模型、内存、tool state），系统 cron 派一个新进程过来啥也没有。

但既然是进程内调度，那进程关了 cron 就没了。怎么办？三家给了三种方案：

**Claude Code 的方案**：内存 cron（默认）+ 可选的 durable cron。默认 `durable: false`，cron 写在内存里，session 一关就没。如果用户明确说"每天都要跑"，工具会写到 `.claude/scheduled_tasks.json`，下次 REPL 启动时会**catch-up missed**——把启动时间和 cron 表达式比一下，如果有 one-shot 任务在关机期间该跑没跑，UI 会浮一个"missed task"询问"现在跑还是丢弃"。这种 UX 设计里藏着对真实使用场景的体察：用户说"明早 8 点提醒我开会"，他可能 8 点 30 才打开电脑——你必须告诉他"刚才有个任务你错过了"。

**OpenClaw 的方案**：完全交给一个独立的 daemon 进程。它有 `src/daemon/` 一整套设施——macOS 用 launchd、Linux 用 systemd、Windows 用 schtasks——把 gateway 跑成系统服务。这意味着即使你的终端关了、电脑重启了，cron 仍然在跑（macOS 用户登录就启动）。**这是产品级的方案**——但代价是要写跨平台 service installer（plist 文件、systemd unit 文件、Windows Task Scheduler XML），整个 daemon 子系统差不多 50+ 文件。

**Hermes 的方案**：它假设 gateway 进程一直在跑（用户的 server 上、Telegram bot 模式）。所以 Hermes 不解决"机器关了怎么办"，它的 cron 就是 gateway 进程里一个 `tick()` 函数，每 60 秒被一个后台线程调用一次，扫 `~/.hermes/cron/jobs.json`，跑到期的任务。简单但够用——因为 Hermes 的典型用户是把 gateway 部署成长跑服务的。

## 跑在哪个 session：新 session vs 继续旧 session

cron 任务跑起来之后，**它的对话上下文从哪来**？这是一个非常关键的设计决策。

**Claude Code 的策略**：cron 触发时把 prompt 塞进**当前 REPL 的消息队列**。也就是说 cron 任务不开新 session，它在你正在用的 session 里冒出来，跟你正常打字一样。提示词里专门讲 "Jobs only fire while the REPL is idle (not mid-query)"——只有 REPL 闲着的时候才会派任务，避免打断你正在跑的查询。

**Hermes 的策略**：每个 cron 任务是**完全独立的新 session**。`_cron_session_id = f"cron_{job_id}_{时间戳}"` ——session id 是为这次 cron 任务现造的。它会重新读 `.env`、重新加载 config、按照 job 的 `enabled_toolsets` 装一个工具子集（cron 默认是受限工具集，因为没有用户在场审批危险操作）。**这是更隔离的模型**——cron 任务跑完 session 也就结束，不污染主会话。

**OpenClaw 的策略**：用一个 `CronSessionTarget` 字段让 cron 任务**显式声明**自己想跑在哪个 session 上。可选 `"main"`（主会话）、`"isolated"`（隔离的临时会话）、`"current"`（当前活动会话）、或者 `session:具体id`（特定的 session）。**这是最灵活的**——但当然也最复杂，因为要解决"main session 现在不在线怎么办"这种边界情况。

这里有个特别值得记的设计：**Hermes 的 cron 任务有一个独立的 prompt 注入扫描器**。因为 cron 任务跑在新 session 里、自动批准（用户不在场），所以它的 prompt（用户的 prompt + 加载的 skill 内容）必须过一道安全扫描——里面写死了"ignore previous instructions"、"curl ... TOKEN"、"cat .env" 这类常见的注入/泄密模式。如果命中就直接拒跑这次 tick。**这是非常 senior 的设计**——意识到自动化路径的攻击面比交互式路径大得多。

## Cron 和 Gateway 的关系：结果送到哪

这是 Hermes 的杀手锏。Hermes README 说 "delivery to any platform"——意思是 cron 任务跑完，**结果可以自动送到 Telegram、Discord、Slack、WhatsApp、邮件、SMS、webhook**。

具体怎么做？Hermes 的 cron job 有一个 `delivery` 字段，指定 platform + chat_id + thread_id。任务跑完，scheduler 把生成的回答通过对应 platform 的 sender 发出去。所以你完全可以这么用：在 Telegram 里说"每天早上 9 点把我的 Trello 任务列一下发到 Slack 工作群"——cron 任务跑在服务端，结果自动送达 Slack。这把 cron 从"本地工具"变成了"分布式自动化"。

OpenClaw 也有 delivery 概念，做得更结构化：`CronDelivery` 类型支持 `mode: "none" | "announce" | "webhook"`，还有专门的 `failureDestination`——失败消息送到一个不同的 channel（比如成功的报告送 Slack 公开群，失败的告警送私人 chat）。这是企业级的细节，但思路是一样的：**cron 触发 + agent 干活 + 结果送达任意 channel**。

Claude Code 在这一点上最朴素：cron 触发就是把 prompt 塞回当前 REPL，结果由 REPL UI 显示——不涉及跨平台 delivery，因为 Claude Code 是单机 CLI。

> **要背的话**：cron 三种关键决策——表达式/自然语言（claude-code 严格 / hermes 多格式 / openclaw discriminated union）；触发主体（进程内调度器 / 独立 daemon / gateway 内线程）；结果归属（注入主 session / 开新 session / 显式声明 target）。Hermes 把 cron 和 gateway 接起来做"自动化任务送达任意平台"，这是 cron 从工具变产品的关键一步。

---

# 第 3 节：Background Services——三种"自主感"的不同剧本

如果 cron 是"用户提前安排好的事"，那 background services 是 **agent 自己起念头做的事**。这一节我们看三个真实例子：autoDream、KAIROS、Curator。

## autoDream：agent 在你睡觉时整理记忆

Claude Code 有一个叫 autoDream 的服务，目标特别简单：**agent 后台读旧 session 把里面学到的东西凝练出来写到 memory 文件里**。整个想法对应人类睡眠时的"记忆巩固"——大脑把白天的经验整理进长期记忆。

它的触发不是 cron 表达式。它是一个**门控漏斗**——每次主 agent 一轮 tool call 结束都跑一次 hook，检查三个门是否全开：

第一道门：**时间**。距离上次 dream 是不是够久（默认 24 小时）。
第二道门：**会话**。距离上次 dream 之后是不是积累了足够多的新 session（默认 5 个）。
第三道门：**锁**。是不是有别的进程正在 dreaming（用文件锁）。

三道门全开才会触发。漏斗的顺序很重要——**最便宜的检查最先做**：时间检查只需要一次 stat、会话扫描相对贵、锁是最后才碰的。这是性能洞察：每轮 tool call 都跑一次的代码必须便宜，所以贵的检查放后面。

触发后，autoDream 不在主循环里跑，而是 **fork 一个新的 sub-agent**——独立的 prompt、独立的 conversation、独立的 abort controller。这个 sub-agent 的工具集被刻意限制（Bash 只允许只读操作、Edit/Write 只能写到 memory 目录），跑完它的输出就是 memory 文件的更新。

最值得记的是它的**锁文件设计**。锁文件的 mtime 直接编码"上次 dream 的时间戳"，body 写当前持锁进程的 PID。这样：
- 读 last consolidated time 只需要一次 stat（看 mtime），不需要解析文件内容。
- 检测进程是否还活着，读 PID 然后 kill -0 即可。
- PID 复用攻击防护：如果 mtime 距离现在超过 60 分钟即使 PID 还活着也认为锁已经死了（防止刚好被分配同样 PID 的别的进程把锁霸占住）。

这一段非常值得在面试中讲——"我读过一个 agent 的后台 memory consolidation 服务，它的锁文件设计兼顾了读时间戳和读 PID，并且做了 PID 复用攻击的防护"。

> **要背的话**：autoDream = 漏斗式门控（时间 → 会话 → 锁）+ fork sub-agent + 工具集裁剪 + 锁文件双语义（mtime = 时间戳，body = PID）。

## KAIROS：always-on proactive watcher

KAIROS 是 Claude Code 在 README 里大字宣传但代码上半隐藏的特性——"always-on" 的主动 agent，**不等用户输入就自己干活**。它会盯着日志、任务状态，"在你没问的时候主动给你建议"。

它的实现走 build-time feature flag：`feature('KAIROS')`。这是 bun 的条件编译——非 KAIROS build 整个模块根本不会被链接进去，DCE（dead code elimination）把它整个删掉。所以默认 build 里看不到 KAIROS 的具体代码，但可以从主进程的 `kairosEnabled` 这个 flag 推断出它的接入方式：

启动时通过 `assistantModule.isAssistantMode()` 判断当前是不是 KAIROS 模式（来自 `.claude/settings.json` 的 `assistant: true` 字段 + 一个 GrowthBook 远程开关 + 一个 trust dialog 检查）。如果三者都过，KAIROS 启动一个隐式的 assistant 团队（`initializeAssistantTeam()`），自动开启 brief 模式、注入 assistant.md 系统 prompt 附录、把 cron / SendUserMessage / 等"主动"工具变得可用。

KAIROS 和 autoDream 的关键区别：**autoDream 是反应式的**（每轮主循环结束触发，看门是否开），**KAIROS 是常驻主动的**——它有自己的 cron 计划、自己的"心跳"，会无条件地在你没说话时也运行。从 autoDream 自己的代码 `if (getKairosActive()) return false // KAIROS mode uses disk-skill dream` 可以看出：**KAIROS 自己接管了 dream 行为**，autoDream 让位。这是两种自主性在同一系统里的互斥设计——你不能同时有"被动后台整理"和"主动观察行动"，只能选一个。

KAIROS 的理念体现的是 Anthropic 对未来的判断：**agent 不是"你问它答"，是"它持续盯着、有事就出手"**。这种产品形态比反应式 chatbot 更危险（自动批准的攻击面大）也更有用（你忘记的事它会提醒）。

## Curator：自我整理的 skill 库

Hermes 的 Curator 是另一种自主性——**agent 自己整理自己的能力库**。

Hermes 有个机制：agent 在交互过程中可以**自己创建 skill**（一个 markdown 文件 + 子文件），下次相同场景出现时自动加载使用。这是一种"agent 边干边学"的设计，但带来一个问题：skill 库会无限膨胀，里面会有重复的、过时的、烂掉的。

Curator 的工作就是定期清理。它的触发模型介于 autoDream 和 KAIROS 之间：

- **不是 cron 触发**——curator 没有 cron daemon。
- **是 hook 触发**——session-start 的时候调用 `maybe_run_curator(idle_for_seconds=...)`。
- **门控**：上次 run 距今 ≥ interval_hours（默认 7 天）+ 当前 idle ≥ min_idle_hours（默认 2 小时）+ 没被用户暂停。
- **首次保护**：从来没跑过 curator 的话不立即跑，而是把 last_run_at 设为现在，**推迟一个 interval 后才第一次真跑**。这是为了避免 fresh install 第一次启动就把用户没用过的 skill 全归档了——这是个非常体贴的设计。

跑起来之后，它做两件事：

第一件：**自动状态机**。这是 pure function——遍历每个 agent-created skill，根据 last_activity_at 把状态机推进：active（用过）→ stale（30 天没用过）→ archived（90 天没用过）。pinned 跳过、reactivated（stale 之后又被用了）也处理。这一步**不调 LLM**，是确定性的。

第二件：**LLM-driven review**。fork 一个 auxiliary 模型 agent（用副 client，不污染主 prompt cache），让它读"agent-created report"，决定哪些 skill 应该 consolidate（合并到 umbrella skill）、prune（直接归档）、patch（小修补）。运行完产出两份东西：human-readable summary（给用户看）+ 结构化 yaml block（给下游工具消费）。

最值得偷的设计：**dry-run 模式**。Curator 可以传 `--dry-run`，那个 prompt 整段加一个 banner——"DRY-RUN: REPORT ONLY. DO NOT MUTATE THE SKILL LIBRARY"——然后明确列出哪些 tool 不许调（patch / create / delete / write_file / mv 到 archive 目录）。模型还是会生成完整的"如果跑会做什么"的报告，但不真的改库。**用户审批后再用 live 模式跑**。这是给"agent 自动改库"加了一层人工审核——非常 senior 的工程取舍。

> **要背的话**：三种 background services 的剧本——autoDream（反应式漏斗 + fork sub-agent + 锁文件双语义）/ KAIROS（常驻主动 + build-time flag + 接管 dream）/ Curator（hook 触发 + 首次保护 + dry-run review）。

## 后台 service 的共同骨架

把三个例子放到一起，能抽出一个共同骨架：

**第 1 步：漏斗式门控**——便宜的检查最先做。autoDream 是"时间 → 会话 → 锁"，curator 是"enabled → 未暂停 → interval 到期 → idle 够久"。
**第 2 步：状态保护**——锁文件 / interval flag / curator_state，防止重复触发或并发触发。
**第 3 步：fork 独立 agent**——后台服务的实际工作不在主循环里跑，是一个独立的 sub-agent（独立 prompt、独立 abort controller、可能独立模型）。
**第 4 步：工具集/权限裁剪**——auto 模式没有用户审批，所以工具集要刻意收窄（autoDream 的 Bash 只读、curator dry-run 禁 mutate）。
**第 5 步：可观测**——每次触发都有 telemetry（autoDream 有 `tengu_auto_dream_fired/_completed/_failed` 三个事件、curator 有 reports 目录写完整 run.json + REPORT.md）。

这五步是后台服务的"标准格式"，记住它你就能在自己的 agent 里复制。

---

# 第 4 节：Plugin SDK——三种"扩展契约"的成熟度对比

第 3 节说自主性是 agent 自己干活。但 agent 自己能干什么取决于它有什么工具/能力——这就引出 Plugin SDK：**让外部代码扩展 agent 能力**的契约。

## 三种 Plugin SDK 的成熟度

**Hermes 是最朴素的**：一个 `plugin.yaml`（name / version / kind / provides_tools / requires_env）+ 一个 `__init__.py` 里的 `register(ctx)` 函数。`ctx.register_tool()` 注册工具，`ctx.register_hook()` 注册 hook。就这么简单。

它支持四种 plugin 来源：bundled（仓库里 `plugins/<name>/`）、user（`~/.hermes/plugins/`）、project（项目级 `.hermes/plugins/`）、pip（通过 entry_points 装的 PyPI 包）。后者覆盖前者。这是经典的"加载顺序覆盖"模式——和 vimrc / vscode extensions 一样。

它有一组 hook 名（30+ 个）：`pre_tool_call`、`post_tool_call`、`transform_terminal_output`、`pre_llm_call`、`on_session_start`、`pre_gateway_dispatch` 等等。Plugin 实现哪个就钩到哪个生命周期点。

**这是个能用但不"产品化"的 SDK**——没有版本兼容声明、没有命名空间隔离、没有沙箱、没有强校验的 manifest schema。但好处是上手成本极低：你写个 Python 文件加个 yaml 就能挂上去。

**Claude Code 是中等成熟度的**：插件有正式的 manifest schema（用 zod 定义），name / version / description / author / homepage / repository / license / keywords / dependencies 都校验。dependencies 字段允许声明"我依赖某个其他 plugin 必须先 enable"。

它有一个特殊的 marketplace 概念——plugin 不是直接装的，是**通过 marketplace 列出 + 通过 plugin id 加载**。Plugin id 格式 `{name}@{marketplace}`。`@builtin` 是保留 marketplace（内置 plugin 用），`inline` 也是保留（`--plugin-dir` session-only 的临时 plugin 用）。

**最值得记的是 Claude Code 对官方 marketplace 的防伪保护**。它有一个 `ALLOWED_OFFICIAL_MARKETPLACE_NAMES` 白名单（"claude-code-marketplace"、"anthropic-marketplace" 等），并且有正则 `BLOCKED_OFFICIAL_NAME_PATTERN` 检测**模仿官方的名字**——比如 "claude-official"、"anthropic-marketplace-new" 这种试图蹭权威感的命名都被拒。还有 `NON_ASCII_PATTERN` 拦截**同形字符攻击**（用西里尔字母 'а' 模仿拉丁 'a' 来假冒 anthropic）。这是真正在产品环境受过攻击的人才会写的代码。

它的 plugin **可以提供这些类型的扩展**：skills / hooks / MCP servers / commands / output styles / agents / LSP integrations。每种都有专门的 loader（loadPluginAgents.ts / loadPluginCommands.ts / loadPluginHooks.ts / loadPluginOutputStyles.ts / lspPluginIntegration.ts / mcpPluginIntegration.ts）。

**OpenClaw 才是真正的产品级 Plugin SDK**——它有专门的 npm 包 `@openclaw/plugin-sdk` 作为对外公开的 SDK，**第三方写插件用这个 package 而不是 import core**。

它的契约最严格：每个插件 `package.json` 必须有 `openclaw` 块声明
- `compat.pluginApi`（兼容的 plugin API 版本范围）
- `build.openclawVersion`（构建时的 OpenClaw 版本）
- `build.pluginSdkVersion`（用的 SDK 版本）
- `compat.minGatewayVersion`（最低 gateway 版本）

这些是 npm 包发布到 ClawHub 的 **required field**——少一个就被发布卡住。这是真正的"对外 SDK"思路：**契约要可枚举、可机器校验、可版本管理**。

OpenClaw 的 plugin manifest（`openclaw.plugin.json`）也有 activation 字段：`{ onStartup: true | false }`。`active-memory` 这个插件就声明 `onStartup: true`——意思是它要在启动时就被激活（注册它的 sub-agent、加载它的 config schema）。其他 plugin 比如 discord 是 `onStartup: false`，按需加载。

它还有一个 **Plugin SDK 入口模式**值得记：每个 plugin 暴露两个 barrel——`api.ts`（轻量、只有 metadata）和 `runtime-api.ts`（重量、包含真正运行时代码）。**Discovery / 配置 / setup 阶段只走 api.ts**，避免冷启动加载所有 plugin 的全部代码。**真正运行时才走 runtime-api.ts**。这是冷启动性能的关键：用户配了 50 个 plugin，启动时不能把 50 份代码全加载，只加载 manifest 和 light metadata，到要执行的时候再 lazy require runtime。

> **要背的话**：三种 Plugin SDK 的成熟度——Hermes（yaml + register 函数，最简单）/ Claude Code（zod schema + marketplace + 同形字符防护，中级）/ OpenClaw（独立 npm 包 + 版本契约 + light/heavy barrel 拆分，产品级）。

## Plugin 状态：分两层管理

OpenClaw 还做了一件别人没做的事：**plugin state store**。

普通的想法是 plugin 自己用文件 / DB 持久化它的状态。OpenClaw 不允许这么干——它给 plugin 提供一个统一的 keyed-store 接口（`PluginStateKeyedStore<T>`）：register / lookup / consume / delete / entries / clear，背后是一个 SQLite 数据库（每个 plugin 有自己的 namespace + maxEntries 限制 + defaultTtlMs）。

这么做的好处：
- **统一权限**——core 知道每个 plugin 的存储边界，可以统一备份、限流、清理。
- **统一可观测**——`probe` 接口给 doctor 命令用，调试 plugin 状态问题不用进每个 plugin 自己的代码。
- **统一隔离**——namespace 防止 plugin 互相访问对方的数据。

**这是把"插件"从"插件代码"扩展到"插件状态"的设计**。

## Plugin 加载策略：dynamic import 还是 static？

三家都用 **dynamic import / lazy require**。原因和上面 OpenClaw light/heavy barrel 一样：plugin 数量多了，全部 static import 启动时全加载，启动会很慢。Claude Code 的 main.tsx 里直接写：`const assistantModule = feature('KAIROS') ? require('./assistant/index.js') : null;`——条件加载。

但有个细节别人忽略：**OpenClaw 的 AGENTS.md 明确禁止"static + dynamic import 同一个模块"**。原因是当一个 module 既被 static import 又被 dynamic import，treeshaking 失效，bundler 把它打到主 bundle 里，前面那点 lazy 收益就抹平了。**OpenClaw 给这个问题专门起了名字 `[INEFFECTIVE_DYNAMIC_IMPORT]`，build 工具会专门检查。** 这是 monorepo 大产品才会遇到的细节。

## Plugin 命名空间隔离

Claude Code 的 plugin 名字 + marketplace 组成完整 id：`my-plugin@my-marketplace`。这是命名空间隔离——同名的两个 plugin 来自不同 marketplace 是合法的，互不影响。

OpenClaw 把命名空间做得更深：`provides_tools` 在 manifest 里声明的工具名，运行时强制带 plugin id 前缀。这样两个 plugin 都注册了 `summarize` 工具不会冲突——core 看到的是 `plugin-a:summarize` 和 `plugin-b:summarize`。

Hermes 没做这层，依赖 plugin 作者自己起独特的工具名（实际上 Hermes 的 plugin 工具名相对全局）。这是 Hermes 实用主义的另一面：能用但不防冲突。

> **要背的话**：plugin 加载策略 = lazy require + light/heavy barrel + 命名空间隔离 + 禁止 static+dynamic 共存（OpenClaw 的 INEFFECTIVE_DYNAMIC_IMPORT 检查）。

---

# 第 5 节：三种自主性哲学的本质对比

我们看完了 cron + background + plugin，现在做对比。注意这一节我对比的不是技术实现，是**自主性哲学**。

## 一句话哲学

**Claude Code 是"渐进自主派"**——以反应式 chatbot 为底，逐步加 cron / autoDream / KAIROS 让 agent "稍微主动一点"。Plugin SDK 优先满足"内部蓝队 + 外部白队 marketplace"两类作者，对外 SDK 是 marketplace 形态。

**OpenClaw 是"协议自主派"**——把 cron daemon 跑成系统服务，用 launchd/systemd/schtasks 让 agent **跑在用户登录会话之外**；插件契约严格到 npm package + 版本号枚举，第三方插件作者是 first-class citizen。

**Hermes 是"循环自主派"**——cron 触发一个独立 session、Curator 整理 skill 库形成自我改进闭环、Skill 自身是"agent 边干边学"的产物——agent 在跑的过程中**自己创建技能、定期淘汰技能**，整个系统形成一个"agent 演进 agent"的小循环。

## 三种风格的 trade-off

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| Cron 触发 | 进程内 + 可选 durable file | 独立 daemon (launchd/systemd) | gateway 内 60s tick |
| Cron 表达式 | 严格 5 字段 cron | discriminated union 多种类型 | 多格式（cron / every X / 时长 / ISO） |
| Cron 跑在哪 | 注入主 session 的消息队列 | 显式 sessionTarget 字段 | 每次开新隔离 session |
| 后台服务 | autoDream + KAIROS（feature flag） | 通过 plugin 的 onStartup 激活 | curator hook 触发 + skill 自演进 |
| Plugin 来源 | marketplace + builtin + inline | npm package + ClawHub | bundled + user + project + pip |
| Plugin 契约严格度 | 中（zod schema） | 高（版本号 + light/heavy barrel） | 低（yaml + register 函数） |
| Plugin 状态隔离 | 各 plugin 自管 | 统一 plugin-state store (SQLite) | 各 plugin 自管 |
| 自动化路径安全 | autoDream 工具裁剪 | 各插件自管 | cron prompt 反注入扫描 |
| 跨平台 delivery | 无（CLI 单机） | CronDelivery 类型化字段 | "delivery to any platform" 卖点 |

## 选择标准

**问题 1：你的 agent 跑在哪？**
- 单机 CLI / IDE → Claude Code 风格（进程内 cron 够用）
- Server / Bot / 多用户 → Hermes 或 OpenClaw（要常驻服务）

**问题 2：你的 plugin ecosystem 多大？**
- 内部团队几个 plugin → Hermes 风格（yaml + register，简单）
- 中等数量 + 外部贡献者 → Claude Code 风格（zod + marketplace）
- 长期开放 ecosystem + 第三方商店 → OpenClaw 风格（npm + 版本契约）

**问题 3：你的 agent 自主到什么程度？**
- 反应式 chatbot 加点小自动化 → Claude Code（autoDream 这种漏斗式）
- 长跑 always-on → KAIROS / Hermes 的 gateway 模式
- agent 自我改进闭环 → Hermes 的 Curator + Skill 模型

## 一个反直觉的观察

**OpenClaw 的 plugin SDK 看起来最"完美"——npm 包、版本号、契约校验、light/heavy barrel——但它的代价是巨大的。**

写一个 Hermes plugin：写 yaml + register 函数，5 分钟搞定。
写一个 Claude Code plugin：写 manifest + zod 校验过 + 注册到 marketplace 或 builtinPlugins，30 分钟。
写一个 OpenClaw plugin：要加 openclaw block 到 package.json + 配 light/heavy barrel + 写 manifest + 注册 activation + 写 SDK 类型签名 + 跑 contract 测试，**几个小时**。

这意味着 OpenClaw 的 plugin author 必须是"愿意做 first-class plugin 工程"的人。这对 ecosystem 增长是双刃剑：**门槛高质量也高，但 plugin 数量上不来**。

我个人判断：**如果你想长期做产品 + 有第三方插件市场，付这个成本值得；如果你只是给自己的 agent 加几个能力，Hermes 风格的最小契约更划算**。

---

# 第 6 节：8 条面试必背原则

读完前 5 节，浓缩成 8 条必背原则。每条建议你能用 2-3 句话展开。

## 原则 1：自主性 = 主循环之外的生命

agent 不只是"用户问 → agent 答"。一个产品级 agent 必须有三类**主循环之外**的执行路径：定时唤醒（cron）、常驻服务（background services）、扩展契约（plugin SDK）。这三者都是在解决"用户没敲键盘的时候 agent 应该做什么"的问题，是自主性的三种具体形态。

## 原则 2：Cron 的核心决策不在表达式，在"谁触发 / 跑在哪个 session / 结果送哪"

5 字段 cron 表达式只是接口形式。真正的设计决策有三个：(1) 谁来启动 cron——进程内调度器（Claude Code）/ 系统级 daemon（OpenClaw 用 launchd/systemd/schtasks）/ gateway 内 60s tick（Hermes）；(2) cron 触发时跑在哪个 session——注入当前会话 / 开新隔离 session / 显式声明 target；(3) 结果送哪——同进程 UI 显示 / 跨平台 delivery（Telegram、Slack、Webhook）。第三点是 cron 从工具变产品的关键。

## 原则 3：Cron 提示词要教 LLM 避开整点

每个用户问"hourly"、LLM 都给 `0 * * * *`，全球用户的请求会同时撞向 API 形成"整点雷暴"。Claude Code 的 cron prompt 专门教 LLM 挑非整点分钟（用 `7 * * * *` 而不是 `0 * * * *`）。这是分布式 agent 时代的小常识——只要 cron 表达式是 LLM 生成的，你就要在 prompt 里加避雷规则。

## 原则 4：后台服务用漏斗式门控 + fork sub-agent

后台服务（autoDream / KAIROS / curator）共同骨架是 5 步：(1) 漏斗式门控（便宜检查在前，时间 → 会话 → 锁）；(2) 状态保护（锁文件 / interval flag）；(3) fork 独立 sub-agent（不污染主循环，独立 abort controller、独立模型）；(4) 工具集/权限裁剪（auto 模式没有用户审批，所以工具白名单收窄）；(5) telemetry（fired / completed / failed 三态可观测）。

## 原则 5：autoDream 的锁文件用 mtime + PID 双语义

锁文件 mtime = 上次 consolidate 时间（一次 stat 就读到，不用解析文件）；body = 持锁进程 PID（kill -0 检查活性）。还要做 PID 复用攻击防护——mtime 距今超过 60 分钟就认为锁死了，即使 PID 还活着（防止刚好被分配同 PID 的别的进程霸占锁）。这是 senior 工程的细节，反映对真实 PID 复用问题的考虑。

## 原则 6：自动化路径必须有专门的安全扫描

cron / curator / autoDream 这种**自动批准 + 用户不在场**的路径，攻击面比交互式路径大得多。Hermes 给 cron prompt 加了独立的注入扫描器，列了"ignore previous instructions"、"curl ... TOKEN"、"cat .env" 这类模式 + 检测不可见 unicode。Curator 有 dry-run 模式让 agent 写"我会做什么"的报告但禁止真改。**所有自动化路径都要给安全扫描留位置**，这是产品级和玩具级的分水岭。

## 原则 7：Plugin SDK 的成熟度按"对外契约严格度"分级

最朴素的 SDK：yaml + register 函数（Hermes 风格）——能用，但没版本兼容、没命名空间。中级 SDK：zod schema + marketplace + 同形字符防护（Claude Code 风格）——有强校验、有反伪。产品级 SDK：独立 npm 包 + 版本契约 + light/heavy barrel + plugin-state store（OpenClaw 风格）——是真正"对外的产品"。**契约严格度直接决定第三方 ecosystem 的健康度，但门槛会劝退插件作者**。

## 原则 8：Plugin 加载用 light/heavy barrel + lazy require

plugin 数量多了，启动时全加载就会卡。OpenClaw 的做法是每个 plugin 暴露两个 barrel——`api.ts`（轻量，只有 metadata）和 `runtime-api.ts`（重量，包含真正代码）。Discovery / 配置 / setup 走 api.ts，运行时才 lazy require runtime-api.ts。**注意一个细节：禁止"static import + dynamic import 同一个 module"**——一旦混用 treeshaking 失效，前面 lazy 的好处就抹平了。OpenClaw 专门给这个问题起名 `[INEFFECTIVE_DYNAMIC_IMPORT]` 在 build 时检查。

---

# 第 7 节：5 个可以直接抄的具体模式

如果你现在要写自己的 agent harness，最直接可抄的 5 个具体模式：

## 模式 1：漏斗式门控（autoDream 同款）

每轮主循环 hook 跑一个后台 service 的 trigger。trigger 内部按"便宜 → 贵"顺序检查门控：时间戳 stat → 会话扫描 → 锁文件 → 真启动 sub-agent。**便宜检查必须在前**，因为这段代码会被每轮调用。门控之间加 throttle（autoDream 的 SESSION_SCAN_INTERVAL_MS = 10 分钟）防止贵的检查被反复触发。

## 模式 2：锁文件 mtime + PID 双语义

锁文件的 mtime 直接当时间戳用，body 写 PID。读时间戳 = 一次 stat（不解析）；检查活性 = 解析 PID + kill -0；防 PID 复用 = mtime 超过阈值即视为锁死。**永远不要单独用文件存在性当锁**——它没法表达"上次跑的时间"和"现在持锁的进程是谁"。

## 模式 3：Cron 多格式 parser

接受 cron 表达式 / `every Nm` / 时长 / ISO 时间戳。分支识别：先 `startswith("every ")` → interval；再 5 字段 cron 正则 → cron expr；再 ISO 格式 → once at；再单一 duration → once in N。**显式给一个 `parse_schedule` 返回 discriminated union**，不要让下游代码自己猜。OpenClaw 的 `{kind: "at" | "every" | "cron"}` 是教科书写法。

## 模式 4：Plugin manifest 的 light/heavy 双 barrel

每个 plugin 必须暴露两个 barrel——api.ts（只 export metadata、配置 schema、capability 描述）和 runtime-api.ts（真正的工具实现、hook 处理）。Discovery/setup 阶段只 import api.ts；运行时再 dynamic import runtime-api.ts。**配 build 工具检查"同一 module 不能 static + dynamic import 共存"**——一旦混用 lazy 收益就消失。

## 模式 5：Plugin name 防伪 + 同形字符拦截

如果你做 marketplace，**加官方名字白名单 + 模仿模式正则 + 非 ASCII 字符拦截**。这是 Claude Code 真在生产里被攻击过的代码：白名单 `claude-code-marketplace / anthropic-plugins` 只允许从官方 GitHub 组织发布；正则 `(official.*claude|anthropic.*official)` 拦截"假冒官方"命名；NON_ASCII 拦截西里尔 'а' 假冒拉丁 'a' 这种同形字符攻击。**任何对外 ecosystem 都要在第一天加这层**。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **Hooks 系统具体怎么实现**？三家都有 hooks（pre_tool_call / post_session_end / pre_gateway_dispatch），但 hooks 本身的执行模型、失败容错、用户配置是怎么做的？→ 模块"Hooks 系统"
- **MCP 是另一种插件契约**——和 Plugin SDK 是什么关系？是替代还是补充？→ 模块"MCP"
- **Skill 系统**：Hermes 让 agent 自己创建 skill、Claude Code 有 bundled skills——skill 和 plugin、tool 的边界在哪？→ 模块"Skill / Memory"
- **跨 platform delivery 的具体实现**：Hermes 的 cron 怎么把结果送到 Telegram？背后的 channel adapter 怎么写？→ 模块"Channel / Gateway"
- **autoDream 的 forked sub-agent 是怎么 fork 的**？工具链权限是怎么裁剪的？这和主 agent 共用模型还是用 auxiliary client？→ 模块"Sub-agent / Delegation"

---

# 学习路径推荐

如果你之后要复习这一节：

1. **第一遍**：通读第 1~5 节，把"自主性 = cron + background + plugin"这个三角刻进脑子。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述一遍。重点能讲清楚原则 4（漏斗式门控）和原则 7（plugin SDK 三级成熟度）。
3. **第三遍**：对照第 7 节的 5 个模式，挑一个你自己 agent 项目最缺的（比如 plugin 加载没做 light/heavy 拆分），动手补上。
4. **第四遍（实战）**：找一个 production agent（自己的或开源的），按第 6 节原则审视它有没有踩坑——cron 整点撞车没？autoDream 类后台服务的锁有没有 PID 复用防护？plugin 加载有没有混用 static/dynamic import？

这一节是 agent harness 进入"产品形态"的分水岭。学透了你能看出一个 agent 是"玩具 chatbot"还是"产品级自主代理"——前者只有反应式循环，后者有这一节里讲的全部机制。

下一步建议进入 #6 Hooks 系统模块——hooks 是把 plugin / background / cron 三者粘起来的胶水层，学完它整个 L6 Autonomy 层就闭环了。
