# 模块 3 教学版：上下文压缩（Context Compaction）一节一节讲

> 这是 L2 Agent Core 里第三个核心模块。第 1 节先把"为什么这玩意必须存在"讲透，再看三家怎么各自实现。
>
> 配套上一节的 ReAct loop：压缩这件事就发生在阶段 ①（PRE-LLM 准备）和阶段 ② 出错时的恢复路径上。

---

# 第 1 节：上下文压缩在 agent harness 里的角色

**核心问题：你跟 agent 聊一个小时，messages 数组涨到 80 万 token，模型上下文窗口 200k token。这一秒会发生什么？**

如果 harness 不做任何事，下一次 API 调用会返回 400：`prompt too long`。然后 ReAct loop 抛错，agent 死掉。用户看到一个"agent 崩了"的红字。

这个崩溃会出现得比你想象的早得多。一个真实的工程会话里：
- 一次 `read_file` 100 行的源码 ≈ 2k token
- 一次 `bash` 跑了 `npm test` 全输出 ≈ 5-15k token
- 一个 `grep -r` 搜出来 50 处匹配 ≈ 3k token
- 一次 web fetch 一个文档 ≈ 5-20k token
- 几张截图一张 ≈ 1.6k token

**几十轮就吃满 200k**。所以"上下文压缩"不是一个可选优化，是 agent 能不能跑长任务的**生死线**。

## 不压缩的三个崩法

把"不压缩"这个反面教材展开看三种死法，理解为什么真实 harness 在这上面投了几千行代码：

**死法 1：撞墙就 crash**。最朴素的实现 = 不管 token，照常往后塞 messages。撞到 context window 上限时 API 报 400，agent 抛错退出。用户的 1 小时工作丢了。

**死法 2：撞墙前才慌**。稍微聪明一点的实现 = 监控 token，超阈值时砍头（比如砍掉前一半 messages）。问题：模型一觉醒来发现"我刚才在做什么完全不知道了"，把已经做完的事重做一遍，或者直接说"我不太理解上下文，请重述需求"。**用户眼里的体验比 crash 更糟**——agent 看似活着但智商断崖。

**死法 3：summary 太狠**。再聪明一点 = 把前面的对话用另一个 LLM 总结成一段话，替换掉。问题来了：
- summary 漏掉用户的最新指令（比如 5 分钟前用户说"重点关注 typescript"）
- summary 没保住 tool_call/tool_result 的成对关系，下一次 API 调用直接 400（"No tool call found for function call output with call_id ..."）
- summary 自己跑 LLM 也要 token，结果 summary 请求本身也撞 prompt-too-long
- summary 一直触发，每次进度只省 5%，agent 在原地反复总结消耗成本

**这三种死法的反面，就是真实 harness 在做的事**。压缩不是"省 token"——压缩是**让 agent 能在长任务里活下来还保持智商，并且自己不要吃成本黑洞**。

## 抽象：压缩到底在解什么问题

把"上下文压缩"抽象成一个经典工程问题：**有限缓存、不可逆压缩、既要保鲜又要保骨架**。

- **有限缓存**：context window 是定死的（128k / 200k / 1M）。
- **不可逆压缩**：压完原文就丢了，错了不能撤回。
- **保鲜**：最近的几轮必须 100% 保留——agent 当下在做什么不能丢。
- **保骨架**：远古的几个关键决策（用户的核心 intent、project 的关键约束）也得留。
- **保结构**：tool_call 必须配 tool_result，少一个 API 就 400；user/assistant 必须交替（多数 provider 这么要求）。
- **保 cache**：压缩动作本身有可能让 server 端的 prompt cache 全炸——cache miss 一次就是几十美分的开销。

**任何一个真实的压缩策略，都是在这 6 个约束里找平衡**。本文剩下的内容就是看 Claude Code / OpenClaw / Hermes 三家怎么各自找平衡。

---

# 第 2 节：Claude Code 的 5 层压缩——把"压缩"分解成 5 件事

第 1 节我们看到压缩有 6 个约束。Claude Code 的回答是：**别想用一个算法解决所有问题，把压缩拆成 5 个独立子系统，每个解决一类问题，互相之间用清晰的边界协作**。

这 5 层从轻到重排开：

**第 1 层 microCompact**——最便宜、最频繁、不调 LLM。  
**第 2 层 contextCollapse**——内部状态里悄悄合并冗余项。  
**第 3 层 snipCompact**——把超长内容截短，不动结构。  
**第 4 层 autoCompact**——主动 LLM summary（防御性，撞墙前就触发）。  
**第 5 层 reactiveCompact**——被动 LLM summary（撞墙后才触发，作为 4 的兜底）。

我们一层一层讲清楚每一层在做什么、什么时候触发、为什么必须存在。讲完会回头总结它们怎么互相组合。

## 2.1 microCompact：最便宜的那层，每轮都跑

**它做什么**：把"老的、重复的 tool_result 内容"替换成一行字，比如 `[Old tool result content cleared]`。**不调 LLM、不动消息结构、保留 tool_use/tool_result 配对**。

**为什么需要**：tool_result 是 token 大户。一个 `read_file` 读完 200 行代码 = 2k token；用户连读 10 个文件就 20k token。但其中可能 9 个 agent 早就用过、不会再回看。把这 9 个的 content 替成一行字，瞬间省下十几 k token，**而且对 agent 的当前决策毫无影响**——agent 拿到的还是最近那个 `read_file` 的完整结果。

**触发条件有两种**：

1. **基于数量阈值**（cached microcompact）：维护一个全局状态，记录所有可压缩工具的 tool_use_id。当未删除的 tool_result 数量超过阈值（比如 N 个）时，删除最旧的几个、保留最近几个。
2. **基于时间阈值**（time-based microcompact）：如果距离上次 assistant message 超过一个阈值（默认 60 分钟），server 端的 prompt cache 几乎肯定过期了——下一次请求反正要全量重写 prefix——那么趁现在就把老 tool_result 清掉，下次重写的内容就更小。

**关键巧思**：什么是"可压缩"工具？Claude Code 显式列了一个白名单：`Read / Bash / Grep / Glob / WebFetch / WebSearch / Edit / Write`。**只有"读取信息"和"幂等写入"的工具才被列入**。`AskUser` 这种交互式工具的结果绝对不能清——清了就丢了用户的回答。新加工具默认不在名单里，需要人工 review。这是一个**默认不压缩**的安全设计。

**它和 prompt cache 的微妙关系**：cached microcompact 走的是 Anthropic 自家的 cache_edits API——可以**在不让 cache prefix 失效的前提下**删除某些 tool_result。这个 API 是 Anthropic 自己的能力，外部 build 没法用。Time-based microcompact 反过来——它知道 cache 已经凉了，所以放心地直接改 message content，不用担心打破 cache（cache 已经没了）。

**何时该用 / 何时不该用**：
- 该用：所有 agent。这一层成本几乎为零（不调 LLM），收益巨大。
- 不该用：tool_result 总是被 agent 反复回看的场景（少见）。

## 2.2 contextCollapse：把同一类信息的多次 emission 折叠成一次

这一层在外部 build 里没看到完整源码，是 feature gate 后面的能力，但能从代码注释里推断它的本质。

**它做什么**：处理"多次重复 emit 的状态信息"。比如 agent 在过去几轮里 5 次列出 available tools，每次列表都一样——把前 4 次都折叠成"参考最新一次"。或者 agent 在 attachment 里 4 次 inject 同一个 skill 的内容——折叠成 1 次。

**为什么需要**：很多 attachment（skill listing / tool listing / MCP instructions / agent listing）会随着上下文变化被 harness 反复重新注入。注入是必要的（让模型知道当前可用什么），但**历史上的旧版本对 agent 毫无价值**——它早就被新版本替代了。

**触发条件**：每轮 agent 调用 LLM 之前都会跑一次 collapse 检查，发现可折叠的就折叠。在 90% context 占用时主动 commit，95% 时阻塞 spawn。

**和 autoCompact 的特殊关系**：当 `CONTEXT_COLLAPSE` feature 开启时，`autoCompact` 会主动让步——理由是 collapse 跑在更细粒度的 commit/spawn 阶段（90/95），如果 autoCompact 在 93% 也触发，会和 collapse 撞车并把 collapse 还没来得及保存的细粒度上下文一起干掉。**两个压缩策略不能同时主导同一个会话**——必须有清晰的所有权。

**何时该用**：你的 system prompt / attachment / tool listing 有较高的变化频率，每轮都重新注入的场景。
**何时不该用**：上下文都是一次性的、不会重复的内容（罕见）。

## 2.3 snipCompact：定向截短超长内容

这一层也是 feature gate 后的（`HISTORY_SNIP`），但从 query.ts 的接线能看清它的角色。

**它做什么**：扫描整个 messages，找出"特别长但本质上可截短"的项目（比如某个 tool_result 输出了 10 万行日志），就地截短到合理长度。**不删消息、不调 LLM**。

**何时触发**：在 LLM 调用前。snip 跑完，会把"省下了多少 token"作为 `snipTokensFreed` 传给 autoCompact——告诉 autoCompact "我已经清掉 N k token 了，你的阈值检查记得减去这个"。这个细节很妙：**autoCompact 看的是模型 API 报告的 input_tokens，但 input_tokens 是基于压缩前算的**——不告诉 autoCompact "snip 已经压过了"，autoCompact 会重复触发。

**snip 和 microCompact 的差别**：
- microCompact 是**结构化的**：识别工具类型，按白名单清理 tool_result content。
- snip 是**非结构化的**：单纯按长度切，不管这是什么类型的内容。

它们**不互斥**，可以同一轮一起跑：`messagesForQuery → snipCompact → microCompact → autoCompact`。

**何时该用**：会话里偶尔会出现单条超大消息（大 log、大 dump、大 paste）的场景。
**何时不该用**：消息长度都是均匀的、没有特别长的，snip 就是空跑。

## 2.4 autoCompact：主动 LLM summary，撞墙前就跑

这是大多数人理解的"压缩"——**真的调 LLM 把历史压成一段总结**。

**核心算法**：
1. 每轮 LLM 调用前，估算 token 数。
2. 如果超过阈值（默认是 effective context window − 13k buffer），触发。
3. 调用一个 forked agent，给它 messages，让它写一个结构化的 summary。
4. summary 替换掉中间的 messages，保留最前面（system / 早期约束）和最后面（最近几轮）。
5. 同时重新注入文件读取状态、plan、skills 等"上下文骨架"作为 attachment。

**summary 的 prompt 极其精心设计**——这是 Claude Code 整个 compact 模块里最 prompt-engineering-heavy 的部分。让模型按 9 个固定 section 写：Primary Request and Intent / Key Technical Concepts / Files and Code Sections / Errors and Fixes / Problem Solving / All User Messages / Pending Tasks / Current Work / Optional Next Step。**还有一个 `<analysis>` 段作为模型的内部草稿**，会被 harness 在最终拼装时剥掉。

**为什么主动而非被动**：等 API 返回 prompt-too-long 再 compact，会浪费一次失败的 API 调用（也要钱），而且失败时模型还没生成任何 token，用户看到一个尴尬的等待。主动 = 在用户感受到任何卡顿前就完成了。

**但主动的代价**：每次 compact 都要花一次完整的 LLM 调用（典型 input 100k+ token，output 5-20k token，一次开销几十美分）。所以阈值不能设得太低，否则成本失控。Claude Code 用 `effective context window − 13k buffer` 这个保守阈值——几乎已经接近上限才触发。

**5 个我觉得很值得记的工程细节**：

**(1) 预留 output token**：触发阈值不是直接 = context window，而是 = context window − reserved_output_tokens。原因是模型回 summary 也要 token，得给它留地方写。20k 是基于线上数据 p99.99 的 summary 输出长度算出来的，不是拍脑袋。

**(2) 圆环：fork 自己 compact 自己**。compact 操作本身用 forked agent 跑（一个新的、隔离的 agent context）。如果这个 forked agent 自己的 compact 又触发——递归地 compact compact——会死锁。代码里有个 `recursion guards`：source 是 `session_memory` 或 `compact` 的 query 不允许再触发 autoCompact。**朴素实现一定会踩这个坑**。

**(3) 断路器**：如果连续 3 次 autoCompact 失败（context 已经无可挽回地 over），就关闭这个 session 后续所有 autoCompact 尝试。BQ comment 写："1,279 sessions had 50+ consecutive failures (up to 3,272) in a single session, wasting ~250K API calls/day globally"。**没有这个断路器，一个出问题的 session 一天能烧几千次 API call**。

**(4) PTL retry**：compact 请求自己也可能撞 prompt-too-long。Claude Code 在 compact 内部嵌套了一个重试循环——把最旧的 N 个 API round 删掉再重试，最多 3 次。这是个"压缩失败时的最后挣扎"。

**(5) Cache prefix sharing**：compact 是 fork 出来的，理论上和主线程不共享 prompt cache。但 Claude Code 把 fork 的 cache key 故意做成和主线程匹配（identical system / tools / messages prefix），让 forked compact agent 也能享受 cache hit。代码注释说："Don't set maxOutputTokens here. The fork piggybacks on the main thread's prompt cache by sending identical cache-key params"——一个细节失误就让整个 cache 优化崩了。

**何时该用**：所有运行长任务的 agent。这是核心保命机制。  
**何时不该用**：会话本身就很短（cron job、单次 query）的场景，主动压缩可能根本没机会触发。

## 2.5 reactiveCompact：被动救场，autoCompact 兜底

reactive 是 autoCompact 的**反面**——不主动监控阈值，而是等 API 真的报 prompt-too-long 错才行动。

**核心算法**：
1. ReAct loop 在 LLM 调用阶段拿到 prompt-too-long 错误。
2. **不立即把错误 yield 给 UI**，先 withhold（藏起来）。
3. 跑 reactiveCompact（实际就是 autoCompact 的"激进版"，专门按 tail 删 round）。
4. 重试整个 LLM 调用。
5. 成功 → UI 永远不知道发生过这件事；失败 → 这才把错误 yield 给 UI。

**为什么需要 autoCompact 之外还要 reactive**：autoCompact 看的是 token 估算，估算不准。或者 autoCompact 被关了（用户配置 / feature flag），一切都靠 reactive 兜底。还有一种场景：context-collapse 模式下 autoCompact 不会主动触发——这种情况下 reactive 是唯一的保险丝。

**和 autoCompact 的协作关系**——这一段超关键：

```
LLM 调用前  → autoCompact 看阈值，超了就主动压
LLM 调用中  → 撞 prompt-too-long
            ↓ withhold 错误
            尝试 contextCollapse drain（最便宜）
            尝试 reactiveCompact（中等代价）
            尝试 max_output_tokens recovery（如果是输出超）
            尝试 stop hook（用户配的最后兜底）
            都失败 → surface 原始错误
```

**两层 attempted flag 防死循环**：每个 recovery 路径都有 `hasAttempted` 标志。`hasAttemptedReactiveCompact = true` 之后 reactive 不会再跑第二次。代码里有句注释（在 ReAct loop 笔记里也引用过）："曾经因为没加 flag 导致 compact → 还是太长 → 错误 → stop hook 强制重试 → compact → 烧了几千次 API call"。

**何时该用 reactive**：你不想完全靠 autoCompact 的估算（估算可能不准、可能被 disable），需要一个保命兜底。  
**何时不该用**：你能接受偶发的 prompt-too-long crash（不太行）。

## 2.6 第 5 个："session memory compact"——一个还在 EXPERIMENT 阶段的新策略

代码顶部注释直接写 `EXPERIMENT: Session memory compaction`。这是一个**实验性的、和 autoCompact 互斥**的新策略。

**做什么**：和 autoCompact 不一样，**它不调用 LLM**。Claude Code 有一个独立的后台子系统 `SessionMemory`，会持续地、增量地把对话的关键信息提取到一个 markdown 文件。当需要 compact 时，session memory 直接读这个 markdown 当 summary，不再单独调一次 LLM。

**为什么实验**：autoCompact 每次都要花一次完整的 LLM 调用——慢、贵。session memory 是把"压缩"摊到每轮的后台增量提取里，到了 compact 触发时几乎是 0 延迟。代价是另一个后台子系统的复杂度，以及 markdown 文件可能漂移。

**触发顺序**：autoCompact 触发时，**先尝试 session memory compact**，成功就用它的结果；失败再 fall back 到传统 autoCompact。这是经典的"实验性新路径优先 + 旧路径兜底"模式——新路径上线不需要一刀切，可以渐进灰度。

## 2.7 5 层怎么协作——给一张总图

把上面 5 层放进 ReAct loop 的时间轴：

```
PRE-LLM 阶段（每轮都跑）
  ├── snipCompact              （非结构化截短）
  ├── microCompact             （结构化清理 tool_result）
  └── autoCompact 阈值检查
       ↓ 超阈值
       ├── 试 session memory compact（实验性新路径）
       └── 否则 → 调 LLM 跑 autoCompact

LLM 调用阶段（出错才跑）
  └── 如果 prompt-too-long
       ├── 先 contextCollapse drain
       ├── 再 reactiveCompact
       └── 都不行 → surface 错误
```

**5 个洞察一句话总结**：

1. **不要一个算法走天下**。压缩问题有"重复 / 超长 / 老旧 / 阈值 / 突发"5 个本质，对应 5 种策略。一锅炖会让代码里每个 branch 都难维护。
2. **便宜的先跑、贵的兜底**。snip / microcompact 是 0 LLM 成本，让它们高频跑；autoCompact 是 1 LLM 调用，让它低频但主动；reactive 是失败兜底。
3. **互斥要显式声明**。CONTEXT_COLLAPSE 开启时 autoCompact 主动让位，避免双方撞车——这种"两个策略哪个 own headroom"的归属必须显式写出来，不能让两边各跑各的。
4. **每条恢复路径必须 hasAttempted**。否则失败时会无限循环烧钱。
5. **压缩自己也可能 prompt-too-long**。compact 内部还要有 PTL retry，不然失败就是死路。

**Claude Code 的设计哲学一句话**：**分层防御**。每层一类问题，便宜先行、贵的兜底，互斥显式、循环防御。

---

# 第 3 节：OpenClaw 的 context-engine——把"压缩"做成插件接口

第 2 节看到 Claude Code 把压缩拆成 5 个独立子系统但都是写死的实现。OpenClaw 反过来——**把"压缩"本身做成一个接口**，让插件去实现。

## 3.1 动机：和 ReAct loop 一样的协议派审美

OpenClaw 的根 AGENTS.md 第一条就写："**core stays extension-agnostic**"——核心不能知道任何具体压缩策略的存在。这条原则推到压缩这件事，就是"core 不能写死任何压缩算法"。

为什么这么固执？因为 OpenClaw 想做长期产品，**预期会有 N 种压缩策略并存**：

- 默认的 LLM summary 派
- 向量化检索派（保留全部历史，按 query 检索相关 chunk）
- LCM（Liquid Context Manager）派（用专门的小模型管 context DAG）
- 第三方插件想做的奇思妙想

如果 core 写死了"summary 派"，每加一种就要重构 core。改成接口后，加一个新派 = 写一个新插件 = core 不动。

## 3.2 ContextEngine 接口长什么样

OpenClaw 把压缩抽象成一个 `ContextEngine` 接口（用 TypeScript 的 interface 定义），所有压缩实现必须满足。这个接口有 7 个核心方法（不是 1 个）：

**`bootstrap`**：会话开始时初始化 engine 的存储（比如读旧的 DAG、连接向量库）。可选。

**`ingest` / `ingestBatch`**：每个 message 或一批 message 进来时，让 engine 自己决定要不要存、怎么存。SessionManager 负责真正的磁盘存储，但 engine 可以复制一份到自己的索引里。

**`assemble`**：根据当前的 user prompt 和 token 预算，**组装出一个具体的 messages 数组送给 LLM**。这是核心——engine 在这里决定"我要让 LLM 看到哪些消息"。可以原样返回（legacy 模式），也可以重新选择、排序、注入 summary 等。

**`compact`**：被显式触发的压缩动作（用户手动 `/compact` 或 token 阈值触发）。返回 ok / compacted / reason / summary 等。

**`afterTurn`**：每轮 LLM 调用结束后回调，让 engine 做后处理（更新索引、决策下次是否压缩等）。

**`maintain`**：让 engine 请求一次"transcript 重写"——通过 `runtimeContext.rewriteTranscriptEntries()` 这个 host 提供的回调，engine 决定**什么是安全的重写**，host 负责真正的 DAG 更新。

**`prepareSubagentSpawn` / `onSubagentEnded`**：当父 agent 派出子 agent 时，让 engine 决定子 agent 拿到的 context 是 isolated / fork / 共享。

**`dispose`**：会话结束时清理资源。

**4 个我觉得最值得偷的设计点**：

**(1) `ownsCompaction` flag**：engine 可以在 `info` 里声明 `ownsCompaction: true`——意思是"我自己管完整的压缩生命周期，host 别帮我跑 hook"。这个 flag 让 host 知道是不是要替 engine 跑 `before_compaction` / `after_compaction` hook。**这是一个清晰的"所有权交接"机制**——engine 完全接管时 host 退后；engine 只想做轻量改动时 host 来做重活。

**(2) `runtimeContext` 双向传递**：host 给 engine 的 `compact()` 调用里传一个 `runtimeContext`，里面包含：
- `tokenBudget`（当前模型的 context window）
- `currentTokenCount`（最新估算的 token 数）
- `promptCache`（cache 状态：上次 retention、cache hit 数据、上次 cache 触摸时间）
- `rewriteTranscriptEntries`（一个回调：让 engine 请求 host 帮它重写 transcript）
- `llm.complete`（让 engine 借用 host 的 LLM 客户端）

**这是经典的 inversion of control**——engine 想要 LLM、想要重写 transcript，不自己拿，让 host 注入能力。这样不同 host（CLI / Gateway / Subagent）注入不同的 LLM 客户端，engine 代码不用改。

**(3) 5 种 compact reason 的分类**：runtime 把 compact 失败的原因映射到 5 类离散标签：`no_compactable_entries / below_threshold / already_compacted_recently / live_context_still_exceeds_target / guard_blocked / summary_failed / timeout / provider_error_4xx / provider_error_5xx / unknown`。和 ReAct loop 的 reason 枚举一个套路：**结构化失败原因，监控/UI/重试策略都受益**。"unknown" 还会附带 sanitize 过的原始错误前 100 字，方便定位。

**(4) Legacy compat proxy**：因为 ContextEngine 的接口在演进，老接口可能不接受新参数（比如 `sessionKey`、`prompt` 是后来加的）。OpenClaw 写了一个 proxy 包在每个 engine 外面：第一次调用如果 engine 报"unrecognized key"错，就把这个 key 标记为 rejected，下一次调用前主动剥掉。**插件版本和 host 版本不需要严格对齐就能工作**。这是真正考虑过开放生态的细节。

## 3.3 默认实现：LegacyContextEngine

OpenClaw 自己提供一个默认的 `LegacyContextEngine`，里面：
- `ingest`：no-op（让 SessionManager 管原始持久化）
- `assemble`：直接 pass-through（不重新选）
- `compact`：委托给 runtime 的 `compactEmbeddedPiSessionDirect`——这个 runtime 实现里跑的就是 LLM summary 派算法

也就是说，OpenClaw 的"默认体验"和 Claude Code 的 autoCompact 类似——LLM summary，但**整个流程被一层接口包住**，可以被插件替换。

## 3.4 真实的 LLM summary 算法（OpenClaw 自己的版本）

虽然在接口背后，但底层的 summary 算法值得看一下，和 Claude Code 比有 3 个差别：

**(1) 自适应 chunk 比例**：朴素 summary = 把全部历史一次塞给 summarizer。但 summarizer 也有 context 上限。OpenClaw 算法：
- 默认每个 chunk 占 context 的 40%
- 下限 15%
- 如果某条消息异常大（占 > context 的 10%），动态把比例调小，避免溢出

**(2) 安全 margin**：所有 token 估算都乘 1.2 安全系数（注释明确说："estimateTokens() inaccuracy" 的 buffer）。**永远不要相信 token 估算的精确度**——尤其是涉及多字节字符、code token、特殊 token 时。Claude Code 也有类似的 4/3 padding。

**(3) 渐进 fallback**：summary 失败时分 3 步降级：
- 第 1 步：完整 summarization（首选）
- 第 2 步：跳过"超大消息"（>50% context 的单条），只 summarize 小消息，对超大消息加一行 placeholder
- 第 3 步：什么都不 summarize，干脆把 N 条 message 替换成"[N 条早期消息无法总结，已丢弃]"

这个分层和 Claude Code 的"温和→激进" 5 层 recovery 是一个思路：**先尽力，逐步降级，最后兜底**。

**(4) Identifier 保护**：summary prompt 里专门写一段 "Preserve all opaque identifiers exactly as written (no shortening or reconstruction), including UUIDs, hashes, IDs, hostnames, IPs, ports, URLs, and file names." 这是大坑——summarizer 模型很爱"美化" UUID 把它截短，结果下一轮 agent 拿不到原始 ID 没法继续。**显式 prompt 强调"原文保留"是必须的**。

## 3.5 Compaction 生命周期（5 阶段）

OpenClaw 把一次 compact 也拆成了 5 个生命周期阶段，和它的 ReAct loop 5-phase 同构：

1. **bootstrap**：解析 session、解析 contextEngine、解析 contextTokenBudget。
2. **before_compaction hook**：跑用户配的 plugin hook，可以注入 custom instructions 或阻止压缩。
3. **engine.compact**：真正的压缩调用。
4. **after_compaction**：post-compact hook，可以做 cleanup。
5. **transcript rotation**：根据配置决定要不要把压缩前的 transcript 旋转到一个新文件（让原文档可追溯）。

**所有阶段都有 diagnostic event**——和 ReAct loop 一样，监控解耦。

**何时该用 OpenClaw 风格**：你预期会接 N 种压缩策略（含第三方），需要可插拔。
**何时不该用**：1-2 种压缩策略写死的简单 agent，接口成本不值。

## 3.6 OpenClaw 风格的代价

我说了半天好处，那它的代价：

**(1) 首次实现成本高**：要先写完整接口、注册表、selection 逻辑、5 阶段调度、runtime context、legacy compat proxy……几千行架构代码才能跑起来一个最简单的 engine。
**(2) Debug 难度高**：bug 可能在 host runtime 里、可能在 engine 实现里、可能在两者之间的 contract 上——状态分散在多个文件。
**(3) Engine 之间不能组合**：选了一个 engine 就用一种策略。Claude Code 的 5 层是同时跑、互相协作的——OpenClaw 风格更接近"二选一"。

**核心 trade-off**：OpenClaw 优化的是"加新策略的成本"；Claude Code 优化的是"已有策略协作的清晰度"。

---

# 第 4 节：Hermes 的 context_compressor——单类、长经验、防御为主

第 3 节看完 OpenClaw 的高度抽象。第 4 节看完全相反的另一极——Hermes 的 `context_compressor.py`，**1479 行的单类，把 N 种 provider 的真实压缩坑全部抹平**。

## 4.1 Hermes 的目标和 Claude Code/OpenClaw 不同

回忆一下 ReAct loop 那节的对比：Hermes 的核心目标是"**任何模型都能跑**"——OpenAI、Anthropic、本地 vLLM、Ollama、各种开源微调。所以 Hermes 的压缩面对的现实是：

- 模型很多，压缩 summarizer 模型可能是个小模型，给的 summary 质量参差不齐
- provider API 的兼容性很差：OpenAI 的 tool_call_id 格式、Anthropic 的 tool_use_id 格式、Bedrock 的格式各不相同
- 用户的配置千奇百怪：summary 用的 auxiliary 模型可能不可用、可能限流、可能根本没配
- 模型上下文窗口跨度极大：4k 到 1M 都有

**Hermes 的回答是不追求架构纯粹，追求鲁棒性**。所有的奇葩兼容性都在那个 1479 行的类里手工解决。

## 4.2 算法骨架——其实和 Claude Code autoCompact 同源

Hermes 的 `compress()` 主体算法 4 步：

1. **预处理 phase**：先跑一个非 LLM 的"prune old tool results"（和 Claude Code 的 microCompact 同思路）。把老的 tool result 替换成单行摘要：`[terminal] ran 'npm test' -> exit 0, 47 lines output` 这种结构化简介，让模型知道"曾经跑过、结果是这样"，但不浪费 token 在完整输出上。
2. **boundary 计算**：保护 head（默认 first 3）和 tail（按 token 预算决定，不是固定数量）。**tail 用 token 预算，head 用 message 数**——head 是"必须永远保留的早期上下文"，自然以"前几条"为单位；tail 是"最近的几轮工作"，自然以"够 agent 接手的上下文量"为单位。
3. **summary 生成**：调用 auxiliary LLM，prompt 极其结构化（10 个 section）：Active Task / Completed Actions / Active State / In Progress / Blocked / Key Decisions / Resolved Questions / Pending User Asks / Relevant Files / Remaining Work / Critical Context。**和 Claude Code 的 9-section 结构高度同源**——典型的"agent 压缩 prompt"业界共识。
4. **拼装压缩后的 messages**：保留 head + 一条 summary message + 保留 tail。最后跑 `_sanitize_tool_pairs` 修复任何被破坏的 tool_call/tool_result 配对。

## 4.3 我觉得 Hermes 最值得偷的 8 个细节

**(1) Anti-thrashing 检测**：连续 2 次 compression 节省都 < 10% 时，自动 disable 后续 compression，提示用户 `/new` 或 `/compress <topic>` 做手动聚焦压缩。**这个细节防止"agent 反复 compact 但每次只省一点点，烧成本永不停"的死循环**——和 Claude Code 的 `consecutiveFailures` 断路器异曲同工。

**(2) Summary failure cooldown**：summary 调用失败后，进入 600 秒（永久错误）或 60 秒（临时错误）的 cooldown，期间不再尝试 summary。如果有配置 auxiliary 模型 fallback，触发 fallback 后立即重试。**这个分类很细**：404/503/"model_not_found" 是永久错误（cooldown 长），408/429/502/504 是临时错误（cooldown 短，自动 fallback）。

**(3) JSON 修复**：tool_call.arguments 是个 JSON 字符串。压缩时把过大的 string field 截短，但**不能用裸字符串切割**——切错位置 JSON 就坏了，下一次 API 会一直 400。Hermes 的解法：解析 JSON 成对象，递归遍历缩短长 string，再 re-serialize。**这是一个 Claude Code 没有的层**——因为 Claude Code 只对接 Anthropic API（schema 严格），Hermes 要对接所有 provider 包括小模型（schema 经常出问题）。

**(4) Identifier preservation 通过 prompt 强制**：和 OpenClaw 一样，prompt 里专门写 "NEVER preserve API keys, tokens, passwords, or credentials — use [REDACTED] instead." 关键标识符必须原文保留，但 secret 必须被剥掉。

**(5) Deduplication 第一遍**：在 prune tool result 之前，**先按内容 MD5 hash 去重**。同一个文件被读 5 次只保留最新的完整内容，老的换成"[Duplicate tool output — same content as a more recent call]"。这是 Claude Code 的 microCompact 没有显式做的优化——agent 反复读同一个文件其实很常见。

**(6) Tool pair sanitizer 双向修复**：summary 后可能产生两种孤儿：
- assistant 有 tool_calls 但对应的 tool_result 被 summary 吃了 → 加一个 stub result `[Result from earlier conversation — see context summary above]`
- tool result 引用的 call_id 在 assistant 中找不到 → 直接 drop 这个 result

**两个方向都要修**——少修一个 API 就 400。这是真实工程里反复踩坑的细节。

**(7) "Last user message" 锚定**：boundary 计算里有个隐藏 bug——把 boundary 往前挪保护 tool group 时，可能把"用户最近的请求"挪到了 middle 区域，被 summary 吃掉。`_ensure_last_user_message_in_tail` 强制把 boundary 拉到能包住最近一条 user message 的位置。**注释里直接引用 issue #10896**——这是从生产里摔出来的 bug fix。

**(8) Summary message 的 role 选择**：summary 作为一条 message 插入压缩后的 messages 中间。但选 role 有讲究——
- 不能和前一条 head message 同 role（多数 provider 要求 user/assistant 严格交替）
- 不能和后一条 tail message 同 role
- 两个限制都满足不了时，把 summary 合并到 tail 第一条里（不再插入独立 message）

**还有更狠的细节**：当 summary 作为 user role 插入时，加一个显式 marker `--- END OF CONTEXT SUMMARY — respond to the message below, not the summary above ---`。**为什么**？因为 summary 里会原文 quote 用户过去的请求（"## Active Task: 用户要求实现 X"），弱模型会把这个 quote 当成"用户现在的请求"重新去做。Marker 是给模型的一个清晰边界信号。

## 4.4 Trigger 策略：3 道关卡

Hermes 的压缩触发不是单一阈值，是 3 道：

**关卡 1：preflight**（LLM 调用前）——如果 messages 估算 token 已经超过阈值，先 compact。包括 tool schema 的 token（"50+ tools enabled 时 schema 可能 20-30k token，朴素估算会漏掉"）。这一步是为"用户切换到小 context 模型"或"resume 一个超大旧 session"准备的。

**关卡 2：post-response check**（每轮 LLM 返回后）——拿到真实的 prompt_tokens（API 返回的实测值），如果超阈值，下一轮前 compact。关键：**只用 prompt_tokens，不用 completion_tokens**——thinking 模型（GLM-5.1、QwQ、DeepSeek R1）的 completion 包含大量 reasoning token，但这些不消耗下次的 context window，把它们算进去会 premature compact。

**关卡 3：reactive**（API 报 context overflow 后）——和 Claude Code 的 reactiveCompact 一样，分类为 `context_overflow` 时触发 compaction recovery。

**关卡 1 还有一个"多 pass" 设计**：preflight compact 单次可能不够，最多跑 3 pass，每次重新估算，直到 under threshold 或者无法再压。

## 4.5 Provider-specific 的 token 估算

Hermes 用 chars/4 作为基本估算（最朴素的 tokenizer 假设）。但有几个 provider-specific 修正：

- **图片**：每张图按 1600 token 算（高于 Claude Code 的 2000——更保守，避免低估）。多模态 message 里逐个 part 累加。
- **redacted thinking**：按数据长度估算，不当作零成本
- **tool schemas**：必须算上，不然 50+ tools 一启用立刻撞墙

代码注释里明确："chars/4 heuristic misses multi-byte chars, special tokens, code tokens, etc."——所以用 1.2 safety margin 兜底。

**Hermes 的设计哲学一句话**：**经验主义 + 防御工程**。每个细节都是真实生产 issue 摔出来的，每个 hack 都对应一个现实兼容问题。

---

# 第 5 节：三种哲学的本质对比

## 5.1 一句话哲学

- **Claude Code = 分层防御派**：5 个独立子系统按"成本递增、互斥协作"组合。
- **OpenClaw = 协议接口派**：把"压缩"做成 ContextEngine 接口，让插件实现。
- **Hermes = 单类经验派**：1500 行单类把所有 provider 兼容坑手工抹平。

## 5.2 Trade-off 矩阵

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| **触发条件** | 主动（autoCompact 阈值） + 被动（reactiveCompact 撞墙） + 时间（time-based MC） | 由 engine 决定，host 提供 trigger 调用 | 主动（preflight + post-response） + 被动（context overflow recovery） |
| **算法核心** | LLM summary（autoCompact）+ 机械删除（microCompact / snip） | 由 engine 决定，默认 LLM summary | LLM summary，附带大量机械预处理 |
| **粒度** | 多种粒度共存：per-tool-result（microCompact） / per-message-range（autoCompact） / per-block（contextCollapse） | 由 engine 决定 | per-message-range（compact）+ per-tool-result（pre-prune）+ per-tool-arg（JSON shrink） |
| **保护骨架** | 第一条 system + 最近几条 + readFileState 重新注入 + skill 重新注入 + plan 重新注入 | 由 engine 决定 | 前 N 条 + 按 token 预算的 tail + 必须包住最近 user message |
| **失败 fallback** | 5 层洋葱：collapse drain → reactive compact → escalate output cap → recovery message → stop hook | 5 类失败原因分类，由调用方决定重试 | 3 步降级：完整 → 跳过超大 → 完全静态 fallback；fail 时进 cooldown |
| **prompt cache 友好性** | 高度优化：cached microcompact 用 cache_edits API 不动 prefix；time-based MC 在 cache 必死时主动清；compact fork 共享 main cache | 由 engine + host 协作；runtimeContext 有 promptCache 状态供决策 | 中等：cache 不是核心目标，主要靠 head 保护和 deterministic ordering |
| **压缩时机** | streaming 前 + streaming 后 + 主动 `/compact` | 由 host 调度 | streaming 前（preflight）+ streaming 后（post-response check）+ 主动 `/compress` |
| **多策略组合** | 5 层同时跑、互相显式让位 | 选一个 engine（不组合） | 1 个类内的多个 phase 顺序跑 |
| **新增策略成本** | 高（要改主流程） | 低（写新插件，core 不动） | 高（要改 1500 行单类） |
| **debug 难度** | 中（5 层但都在一个目录、状态显式） | 高（跨 host/engine/contract） | 高（单类太大） |
| **目标受众** | 1-2 个 provider，深度优化体验 | 长期 N 种压缩策略并存 | N 种 provider 兼容性优先 |

## 5.3 反直觉观察

很多人会觉得 OpenClaw 的设计"最高级"——抽象、可插拔、有协议。但**真实工程里 Claude Code 的"分层防御派"很可能生命力最强**。

为什么？因为大多数 agent 项目的压缩策略数量不会超过 2-3 个。**OpenClaw 的协议派抽象在小项目里是过度工程**——为了"将来可能加新 engine"付出的接口成本，可能永远收不回来。

而 Claude Code 的分层防御能跨度极大：从"只用 microCompact"的最简实现（10 行代码），到"5 层全开 + cache_edits"的完整版本，**所有层都用同一个 messages 数组、同一组 token 估算函数**——演进路径极平滑。

Hermes 走极端的另一面：它放弃所有架构纯粹性，**用经验密度换鲁棒性**。如果你的目标是"任何模型都能跑稳定"，这条路可能比另外两条都对——因为兼容性问题不是抽象能解决的，必须有人去摔每一个具体的坑。

## 5.4 怎么选

**问题 1：你的 agent 有多少种压缩策略？**
- 1 种 → Hermes 风格的单文件实现最直接
- 2-5 种 → Claude Code 的分层防御
- 5+ 种或第三方扩展 → OpenClaw 的接口派

**问题 2：你接几个 provider？**
- 1-2 个商业 API → Claude Code 风格够了
- 3+ 个含本地/小模型 → 你需要 Hermes 那一层 JSON 修复 / 兼容性抹平
- 想做插件生态 → OpenClaw

**问题 3：你的会话有多长？**
- 短会话（< 10 轮）→ 不需要主动 compact，reactive 就够
- 中会话（10-100 轮）→ 至少需要 microCompact + autoCompact
- 长会话（100+ 轮）→ 5 层全要

---

# 第 6 节：12 条面试必背原则

## 原则 1：压缩不是省 token，是让 agent 长任务下不死且不变蠢

不压缩的 3 种死法：撞墙就 crash / 砍头丢 intent / summary 太狠把 active task 吃掉。压缩在解的真正问题是"有限缓存 + 不可逆 + 既要保鲜又要保骨架 + 保结构 + 保 cache"6 个约束的平衡。**这是一个生存机制，不是优化**。

## 原则 2：分层 — 便宜的高频跑，贵的兜底

不要用一个算法解决所有压缩问题。从便宜到贵分层：
- microCompact / snipCompact / contextCollapse（0 LLM 成本，每轮跑）
- autoCompact（1 LLM 调用，主动阈值触发）
- reactiveCompact（1 LLM 调用，撞墙后兜底）

**便宜的层抢不到的活儿，贵的层来兜**。这种分层的精神和"错误恢复 5 层洋葱"完全一致——温和→激进的渐进策略。

## 原则 3：互斥的策略要显式声明所有权

不能让两个压缩策略同时管 headroom。Claude Code 的例子：CONTEXT_COLLAPSE 开启时 autoCompact 主动 disable，否则两者会在 90-95% 区间打架，互相把对方还没保存的状态清掉。**显式归属，不要让多个策略各跑各的**。

## 原则 4：每条 recovery 路径必须有 hasAttempted

否则失败时进入 compact → 还是太长 → 错误 → stop hook 强制重试 → compact → ... 死循环。Claude Code BQ comment 直接写："1,279 sessions had 50+ consecutive failures (up to 3,272), wasting ~250K API calls/day globally"。**断路器是必须的**，不是可选优化。

## 原则 5：保护骨架 — head + tail + 最近 user message

任何 LLM summary 算法都要保护：
- head（最早的 N 条，含 system prompt 和早期约束）
- tail（最近的几轮，按 token 预算切，不是按数量）
- **最近的一条 user message 必须在 tail 里**——否则 summary 会把"用户当前的需求"吃成"已完成的资讯"，agent 就不知道现在在做什么

Hermes 的 `_ensure_last_user_message_in_tail` 是从生产 bug 里摔出来的，记住这点。

## 原则 6：保结构 — tool_call/tool_result 配对必须修

summary 一动消息，tool_call_id 配对就可能断。两个方向都要修：
- 孤儿 tool_result（call_id 找不到 assistant 的 tool_call）→ 直接删
- 孤儿 tool_call（assistant 有 call 但 result 被吃了）→ 加一个 stub result

**少修一个方向 API 就 400**。这一关 OpenClaw、Hermes、Claude Code 都有专门的 sanitizer，不是可选。

## 原则 7：Summary prompt 要结构化、要保 identifier

LLM summary 不是"请总结一下"——三家都用 9-10 个固定 section 的结构化 prompt。
**还要显式写**：
- "Preserve all opaque identifiers exactly as written"——summarizer 爱截短 UUID
- "NEVER include API keys, tokens, passwords"——secret 必须剥
- "Respond ONLY to the latest user message that appears AFTER this summary"——防止模型把 summary 里的 quote 当成新指令

## 原则 8：触发条件 — 主动估算 + 被动兜底

只主动不被动：估算不准时会漏。只被动不主动：撞墙才 compact，浪费 API call、有用户卡顿。两者都要：主动 compact 在 90% 阈值触发，被动 reactive 兜不到的情况。**估算时记得算上 tool schema 的 token**——50+ tools 启用时这是 20-30k token 的隐藏成本。

## 原则 9：Anti-thrashing — 检测无效压缩并停手

每次 compact 节省 < 10%，连续 N 次后停止后续主动 compact，等用户手动介入（`/new` / `/compress <topic>`）。Hermes 是 2 次 / 10%，Claude Code 是 3 次 hard fail。**没有这一层的话，session 体积已经无法回收时 agent 会反复 compact 直到烧光预算**。

## 原则 10：Summary 模型失败要分类降级

summary LLM 可能失败的原因有 4 类：
- 永久错误（404 / model_not_found / "does not exist"）→ 进入长 cooldown，提示用户改配置
- 临时错误（429 / 502 / 504 / timeout）→ 短 cooldown，自动重试
- summary 模型不可用但配置了 fallback model → 立即切 fallback model 重试
- 完全失败 → 插入静态 placeholder `[N 条早期消息无法总结，已丢弃]`，让模型知道丢了上下文，不要静默清掉

**静默 drop 是最差选择**——agent 会迷茫不知道发生了什么。

## 原则 11：Prompt cache 友好性是隐藏成本中心

每次压缩都可能让 server 端 cache 失效。一次 cache miss 在大 session 里就是几十 cent 起步。三个优化方向：
- 时间敏感：cache 已经凉了（gap > TTL）就放心动 messages（time-based microcompact）
- API 支持：用 cache_edits API 删 tool result 而不动 prefix（cached microcompact）
- Fork 共享：compact 自己跑的 forked agent 用相同 cache key 共享 main 的 cache

**Cache friendliness 不是可选**——是一个真实的钱袋子问题。

## 原则 12：压缩自身可能 prompt-too-long

PTL retry 是必须的。compact 调用本身用一个完整 messages 历史给 summarizer，summarizer 的 context window 也是有限的。Claude Code 的 `truncateHeadForPTLRetry`：删掉最旧的 N 个 API round 重试，最多 3 次，每次删的多少根据 token gap 智能算（不行就退化到 20%）。**没有这一层，超大 session 用户卡死**。

---

# 第 7 节：8 个可以直接抄的具体模式

如果你现在要写自己的 agent harness，以下 8 个模式可以直接复用：

## 模式 1：分层压缩

至少分 2 层（必备）：
- **L1 机械层**：维护一个"可压缩工具"白名单（FileRead / Bash / Grep / WebFetch / Edit / Write 等），每轮检查老的 tool_result 数量，超阈值时把最老的 content 替换成单行摘要。**0 LLM 成本**。
- **L2 LLM summary 层**：token 超阈值时调用 LLM 写结构化 summary，替换中间 messages，保留 head + tail。

如果有余力，加 L3：
- **L3 reactive 层**：API 报 prompt-too-long 时进入 recovery，先 withhold 错误，跑 emergency compact，重试后再决定是否 surface。

## 模式 2：Token 估算的 1.2 safety margin

任何基于 token 估算的决策都乘 1.2 safety margin。理由：
- chars/4 漏了 multi-byte / 特殊 token / code token
- tool schema 经常被漏掉（50+ tools = 20-30k token）
- 图片不能算 0 token（按 1600-2000 算每张）

宁可早点 compact，不要晚了撞墙。

## 模式 3：Token-budget tail，message-count head

head 用前 N 条（system + 早期约束的语义），tail 用 token 预算（最近 K token 的工作量语义）。**不要两个都用 message count 或两个都用 token**——它们语义不同。

## 模式 4：tail 必须包住最近 user message

boundary 计算完后强制做一次 check：最近一条 user role message 必须在 tail 里。如果不在，把 boundary 拉回来到那条 user message。这是 Hermes 的 `_ensure_last_user_message_in_tail`，从生产 bug 摔出来的。

## 模式 5：Tool pair 双向 sanitizer

压缩后跑：
- 收集所有保留的 assistant tool_call.id 集合
- 收集所有保留的 tool_result.tool_call_id 集合
- 集合 1 - 集合 2 = 孤儿 call，加 stub result
- 集合 2 - 集合 1 = 孤儿 result，删除

少修一个方向 API 直接 400，必须双向修。

## 模式 6：结构化 summary prompt 的 9 个 section

直接抄三家共识的 section 结构（Hermes / Claude Code / OpenClaw 大同小异）：

1. Active Task / Primary Request and Intent
2. Completed Actions
3. Key Technical Concepts
4. Files and Code Sections
5. Errors and Fixes
6. Pending Tasks / Pending User Asks
7. In Progress / Current Work
8. Critical Context
9. Optional Next Step

加 3 段必须的 instruction：
- "Preserve all opaque identifiers exactly as written"
- "NEVER include API keys, tokens, passwords"
- "Respond ONLY to messages AFTER this summary"

## 模式 7：Anti-thrashing + circuit breaker

两个独立的防护：
- **Anti-thrashing**：连续 N 次压缩节省 < 10%，停止主动 compact，提示用户手动 `/new`
- **Circuit breaker**：连续 N 次 compact 失败（不是无效，是真的报错），关闭 session 后续所有 compact

**这两个防护防止两种死循环模式**：低效循环（每次省一点点）和失败循环（每次都失败但反复试）。

## 模式 8：失败时降级而非 crash

任何 compact 失败都要给一个 visible fallback，不要静默放弃：
- summary 失败 → 插入 `[N 条早期消息无法总结，已丢弃，根据下方继续]` placeholder
- compact 全失败 → reactive 兜底
- reactive 也失败 → surface 原始 prompt-too-long 给用户，附带建议（"按 esc 回到几轮前重试"）

**模型最讨厌"突然不知道发生了什么"**——一个明确的"已丢失"标记 比静默清掉好得多。

---

# 第 8 节：留给后续模块的疑问

这些问题在压缩这一节没回答透，会在后续模块解决：

- **Memory 子系统怎么和压缩协作**？Claude Code 的 `extractMemories` / `SessionMemory` 都和 compact 紧密耦合——Memory 是主动从对话里抽取关键事实存到 markdown，compact 时直接用 memory 当 summary。这个"分布式增量压缩"的范式比集中式 compact 更值得深入。→ **模块"Memory"**

- **Session 持久化怎么处理 compact boundary**？compact 之后，磁盘上原始消息要不要留？OpenClaw 有 transcript rotation，Claude Code 有 reAppendSessionMetadata 保护 16KB tail——这些细节关系到 `--resume` 能不能正确恢复会话。→ **模块"Session 管理"**

- **Subagent 派出去时 context 怎么传**？OpenClaw 的 `prepareSubagentSpawn` 让 engine 决定 isolated / fork / 共享。Claude Code 的 forked agent 共享 cache key。Hermes 的 IterationBudget 父子独立。三家的 subagent context 策略本身就是一篇大文章。→ **模块"Subagent / Delegation"**

- **Skills / Plan / Attachments 怎么在 compact 后重新注入**？compact 会清掉 readFileState / loadedNestedMemoryPaths / sentSkillNames，post-compact 的 attachment 重建是一整套机制——决定了 agent compact 后还能不能"无缝续作"。→ **模块"Attachment 系统"**

- **Prompt cache 的 break 检测**？三家都有 cache_break_detection 模块，专门 check 这次 cache miss 是不是合法的（compact 触发的）还是 bug。这个观测系统单独成模块。→ **模块"Telemetry / Observability"**

- **多个 fork 之间的 cache key 共享**？compact 用 fork、autoDream 用 fork、subagent 用 fork——它们怎么协调 cache key 不互相干扰？→ **模块"Fork agent 设计"**

---

# 学习路径推荐

如果你之后要复习这一节：
1. **第一遍**：通读第 1-5 节，理解三种哲学和它们各自的 trade-off。
2. **第二遍**：背第 6 节的 12 条原则，每条用自己的话复述一遍。
3. **第三遍**：拿第 7 节的 8 个模式，用伪代码自己写一遍 compact() 函数的骨架，至少要能正确处理：
   - head + tail boundary 计算
   - 最近 user message 锚定
   - tool pair 双向修
   - summary 失败的 fallback
4. **第四遍（实战）**：审视一个真实 agent 项目（比如自己的），按 12 条原则 check 它有没有踩坑。常见 bug：
   - 没有 anti-thrashing → 大 session 反复 compact 烧钱
   - 没有 last_user_message 锚定 → agent 间歇性失忆
   - 没有 tool pair sanitizer → 偶发 400
   - 没有 PTL retry → compact 自己撞墙时直接死

---

# 一句话总结全模块

**压缩是 agent 长任务下的免疫系统**——分层、防御、自愈、可观测。Claude Code 用分层防御做到极致；OpenClaw 把它抽象成接口；Hermes 把它做成一个经验密集的单类。三种风格没有谁对谁错，**你的选择取决于你需要的策略数量、provider 复杂度、和团队规模**。但有 12 条原则是普世的：分层、互斥所有权、hasAttempted、保骨架、保结构、保 identifier、anti-thrashing、cache 友好、PTL retry、降级而非 crash、token estimation safety margin、token budget tail——这些是不管哪一派都要做的工程基本功。

学透这一节再进 #4 Memory 模块——Memory 和 Compact 是同源问题（都是"长会话下信息怎么留下来"），但解法的方向恰好相反：Memory 是**分布式增量提取**，Compact 是**集中式批量总结**。两个一起看才能彻底理解 long-context agent 的全部信息流。
