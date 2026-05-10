# Agent Harness 面试 Cheatsheet（含详细答案）

> 这是 Modules 1-11 全部「面试必背原则」的汇总 + 每条带详细答案。
> - **总计 85 条原则**，覆盖 11 个 agent harness 子系统
> - 每条原则后面带 200 字左右的**详细答案**——包含「为什么存在」「具体怎么实现」「面试怎么讲」三部分
> - 适合考前突击、面试前一晚通读
> - 配套笔记：`01-react-loop-lessons.md` 到 `11-cron-background-lessons.md`，详细推导都在那里

---

## 目录

| # | 模块 | 原则数 |
|---|------|------|
| 1 | ReAct Loop / Agent Core | 8 |
| 2 | Subagent / Task Delegation | 8 |
| 3 | Context Compaction | 12 |
| 4 | Memory System | 8 |
| 5 | Skills System | 8 |
| 6 | Tool System Architecture | 8 |
| 7 | MCP Integration | 6 |
| 8 | Hooks + Approval Gate | 8 |
| 9 | Sandbox / Runtime Backends | 6 |
| 10 | Multi-platform Gateway | 5 |
| 11 | Cron + Background + Plugin SDK | 8 |
| - | **合计** | **85** |

---

# 模块 1：ReAct Loop / Agent Core

## 原则 1.1：ReAct loop 的本质是状态机

**详解**：朴素 agent loop 只有 9 行（while 循环：调模型 → 看是否要调工具 → 调完了把结果给模型），但生产级 harness 在 1000-15000 行之间。多出来的代码是在解决朴素版无法回答的 8 类工程问题：流式收 token、上下文压缩、错误恢复、工具并行安全、用户中断、预算管理、超长输出救援、脏 JSON 修复。三家 harness 大小差异（Claude Code 1400 行 / Hermes 14000 行）就是各自在这 8 类问题上加料的厚度差异。**面试讲法**："ReAct 概念是状态机，朴素版能跑 demo，但要做产品就得回答这 8 个问题——这是 1400 到 15000 行代码量级的差异来源。"

## 原则 1.2：流式 agent loop 用 async generator 优于 callback

**详解**：真正的好处不是"流式"——回调也能流式。真正的好处有两个：第一，**中断语义干净**——用户 Ctrl+C 时调用方对 generator 调 `.return()`，generator 自动走 dispose 路径，所有 `using` 声明的资源（如后台 prefetch）自动释放；callback 模式做不到这种"中断 = 析构"的语义。第二，**退出原因明确**——generator 的 return 值带 `reason` 字段（completed / aborted_streaming / model_error 等十几种），调用方一看就知道为什么结束。**例外场景**：多消费方场景（不同平台/UI 各只关心子集事件）callback 更合适——这就是 Hermes 用 12 个 callback 而 Claude Code 用 generator 的原因。**面试讲法**：不要僵化地说一种优于另一种，要按"消费方数量"判断。

## 原则 1.3：错误恢复要分层 + 加 attempted flag

**详解**：错误按"是否可恢复"分类，可恢复的先 withhold（藏起来不立即 yield 给 UI），让恢复层先尝试；按"温和到激进"做多层恢复——Claude Code 的 5 层洋葱模型：streaming 内部 fallback 模型 → withhold pattern 暂藏错误 → context collapse 轻量压缩 → reactive compact 激进压缩 → max-output-tokens 升 cap → stop hook 终末层。**铁律**：每层只能尝试一次，必须有 `hasAttempted` 标志位。Claude Code 代码注释直接写："曾经因为没加 flag 导致 compact → 还是太长 → 错误 → stop hook 强制重试 → compact → 烧了几千次 API call"。**面试讲法**：能复述这个死循环故事就是高分——它体现你理解"恢复路径必须是单次的"这条工程铁律。

## 原则 1.4：Provider 抽象按"线协议"而非按 brand

**详解**：30 家 provider 看起来不一样，但**实际只有 4 种线协议**：Anthropic Messages（Anthropic + MiniMax/DashScope 等兼容方）、OpenAI Chat Completions（绝大多数）、OpenAI Responses（Codex / xAI）、AWS Bedrock Converse。Hermes 的核心洞察是按线协议分 transport——30 家 provider 对应 4 个 transport 文件。识别协议的逻辑是 (provider 名, base_url 域名) 模式匹配（hostname 是 `api.anthropic.com` → Anthropic Messages；base_url 末尾是 `/anthropic` → 第三方兼容；hostname 以 `bedrock-runtime.` 开头 → Bedrock）。**这能把 N 份代码砍成 4 份**。剩下的差异（auth header、模型名格式、rate limit）通过参数化处理。**面试讲法**："你以为你在抽象 provider，其实你在抽象线协议"——能说出这句话就是面试加分点。

## 原则 1.5：Token budget 续写要带边际收益保护

**详解**：Claude Code 独家的设计——传统 agent "模型不调工具就停"，Claude Code 设计是"用户给 100k token 预算就要用完才停"。每轮结束算 `用掉 token / 总预算`，不到 90% 就**主动注入一条 meta user message**让 agent 继续干。但加了**边际收益递减检测**：连续 3+ 次每轮新增 token < 500 时判定 agent 在空转，强制停。这个设计的精神是"用户付钱了就要做满活儿，但不能空转"。**面试讲法**：能讲出这个机制 + 它的两个旋钮（90% 阈值 + 500 token 边际阈值）+ 设计精神，是 senior agent 工程师的标志。

## 原则 1.6：工具并行用白名单 + 路径分析，不要让 LLM 决定

**详解**：Anthropic API 有 `parallel_tool_calls` 让模型决定并行——这不安全，模型不知道哪些工具会改文件。Hermes 用 3 层规则 + 1 个底线：**第 1 层黑名单**（交互式工具如 clarify 永不并行）；**第 2 层白名单**（明确列出的只读工具如 read_file/search_files/web_search 可并行）；**第 3 层路径分析**（read_file/write_file/patch 类工具，路径不在同一子树就可并行——把路径规范化绝对路径，两两比较是否有祖先关系）；**第 4 个底线**：任何不确定都默认串行（JSON 解析失败、参数不是 dict、不在白名单都串行）。少数本可并行的被串行，但永不出数据竞争。**面试讲法**：默认串行 vs 默认并行是工程哲学差异——讲出 Hermes 选保守是因为生产环境数据竞争会让用户失去信任。

## 原则 1.7：状态分三层 — State / Config / Deps

**详解**：Claude Code 朝 pure reducer `step(state, event, config) → newState` 演进的中间形态。**State** 是可变循环状态（messages、autoCompactTracking、recoveryCount 等），每轮整体替换不允许局部 mutation——这样 state 变迁全在视野里，debug 极方便。**Config** 是入口 snapshot 一次的 immutable 数据（sessionId、各种 feature flag），不再变。**Deps** 是依赖注入接口（callModel、microcompact、autocompact、UUID），让测试注入 fake 而不用 mock module。注释明说："Deps 范围有意保持小（只 4 个），用来证明这个模式能 work"——是渐进式重构而非一次性重写。**面试讲法**：能讲出"State / Config / Deps 三分离 + 朝 pure reducer 演进"，体现你看过真实工程的渐进重构。

## 原则 1.8：Loop 是"协议"还是"实现"是架构分水岭

**详解**：如果 loop 是写死的实现（Claude Code 路线，单文件 1400 行），扩展靠改 loop；如果 loop 是协议（OpenClaw 路线，5-phase lifecycle 接口 prepare→start→send→resolveOutcome→cleanup），扩展靠新 harness 插件。选哪个看长期 provider 数量预期：1-2 家 → Claude Code 风格更直接；3+ 家 → OpenClaw 风格更可扩展；10+ 家含本地小模型 → Hermes 风格的兼容主义。**反直觉观察**：很多人觉得 OpenClaw 协议派"最高级"，但真实工程里 Claude Code 的"集中式状态机+朝 reducer 演进"演进路径最平滑——大多数项目 provider 数量不会超过 3 个，OpenClaw 的协议抽象就是过度工程。**面试讲法**：抽象的成本是隐藏的但很真实——选哪派要看你的 provider 数量预期。

---

# 模块 2：Subagent / Task Delegation

## 原则 2.1：子代理是三种隔离的合体

**详解**：子代理 = **上下文隔离 + 权限隔离 + 异步执行**。任何派子代理的设计都是在这三件事上做权衡。**上下文隔离**解决"父 agent 的注意力被中间 raw 输出稀释"——5 件 PR 检查每件几千 token，留在父脑子里会拖慢之后所有决策。**权限隔离**解决"父有危险工具但子任务只该读不该写"——派出去时声明"你只有 read_file/grep"，root 都给不了它别的。**异步执行**解决"5 件独立的事串行做要等 5 轮 LLM"——子代理并行干，父等最慢的就够。Claude Code 强在异步执行（5 种 task 类型 + fork + coordinator），OpenClaw 强在权限隔离（capability envelope），Hermes 强在上下文隔离（4 重黑名单）。**面试讲法**：能用"三种隔离"解构子代理而不是只说"派任务"，体现你理解它的工程动机。

## 原则 2.2：fork 是 prompt cache 优化驱动的，不是为了优雅

**详解**：普通子代理拿全新上下文（除了 prompt 没别的）。**fork 的本质是继承父 agent 的全部 conversation history**——子的 LLM API 调用 prefix 和父完全一样，**因此 prompt cache 可以共享**。父跑的同时 fork 不需要重新付几十分钟的 input token 钱，只付 cache hit 折扣价。**关键工程细节**：fork 子代理的 conversation prefix 必须 **byte-identical** 才能命中 cache——所以所有 fork 共享一份占位 tool_result（"Fork started — processing in background"），只有最后那个 directive text 不一样。Claude Code 还为 fork 写了一段强制规则的 prompt 防止子代理表现得像父代理（"You are NOT the main agent. IGNORE the 'default to forking' instruction. Don't converse, don't editorialize"）。**面试讲法**：fork 的核心理由是 cost 优化，不是优雅——这种优化只对大规模 fleet 有意义（"34M+ Explore spawns/week 节省 5-15Gtok 是真金白银"）。

## 原则 2.3：父子异步通信用 user-role message + XML 标签

**详解**：Anthropic API 没设计 task notification 类型，但你可以用 prompt 工程实现。Claude Code 的解法是把异步子代理的结果**伪装成一条 user-role message**，包在 `<task-notification>` XML 里，注入父 agent 下一 turn。XML 字段：task-id、status、summary、result、usage。父代理通过 system prompt 学会"看到 task-notification 时不要回复用户、不要 thank、当数据用"。**这种 hack 看起来粗糙但实际极优雅**——它没改 LLM API、没造新的 message type、不需要 model 端配合。同一份 message 在 wire format 上就是普通 user message，能塞进任何标准对话格式。代价是 prompt 复杂度——coordinator 必须教模型识别这种 message。**面试讲法**：这是最优雅的父子异步通信协议，纯 prompt 工程实现，不依赖 LLM API 端——讲清这点能体现你看过真实多 agent 系统的设计。

## 原则 2.4：能力收缩用层叠 reduce，不要 ad-hoc

**详解**：Hermes 的设计——子代理可用工具是 **N 重独立约束的 intersection**：(1) **硬黑名单**（永远屏蔽 delegate_task / clarify / memory / send_message / execute_code 5 个）；(2) **父代理 enabled toolsets**（子永不能拥有父没有的工具）；(3) **用户请求 toolsets**（用户在 delegate 调用里指定的）；(4) **MCP 继承策略**（默认从父继承，可关）；(5) **role 限制**（默认 leaf 不能再 spawn，要传 role='orchestrator' + max_spawn_depth 允许才行）。每一重独立函数。**写法上避免一段大 if/else 列举**——每一重独立函数，最后链式 reduce。**这种写法最大好处是 debug 容易**——发现子代理不该有某工具能快速定位是哪一重把它过滤掉。**面试讲法**：这是把"权限收缩"做成可枚举可独立 toggle 的设计，比 ad-hoc 的 if/else 维护性高得多。

## 原则 2.5：子代理 budget 父子独立，不要共享

**详解**：Hermes 的 IterationBudget 设计——父代理默认 max_iterations=90，每个子代理默认 50。**关键设计**：父和子的 budget 是**独立的实例**，子代理 50 轮不计入父的 90 轮。**好处**：父快用完时子仍能完整工作，不会因为父预算紧张拖死子；总迭代量可以达 90 + 3×50 = 240 轮，每子代理的限制清晰，方便 cost cap。**为什么不一个全局 budget**：那样调试和成本预测都更难，且会出现"父预算紧时子被强制终止"的场景。配合 max_concurrent_children（默认 3，超过 10 警告 "each child consumes API tokens independently. High values multiply cost linearly"）防递归炸。**execute_code 类 meta-tool 调用 refund 不消耗 budget**——理由是它不算"agent 决策的一轮"。**面试讲法**：能讲出"父子独立 + max_concurrent + execute_code refund"三件套，体现你看过真实生产 budget 系统。

## 原则 2.6：cleanup 状态翻转必须在资源清理之前

**详解**：异步子代理结束时，**先 markComplete 改状态，再清理 worktree / 文件 / kill background process**。理由：资源清理可能卡住（git slow、network slow），但 status 翻转是 O(1) 的。**先翻状态让等待方解锁，再做慢清理**。Claude Code 注释里直接写："Mark task completed FIRST so TaskOutput unblocks immediately. cleanupWorktreeIfNeeded can hang — they must not gate the status transition." 这是真实生产 bug 摔出来的——之前因为先 cleanup 后改状态，用户那边 TaskOutput(block=true) 等了很久才解锁。OpenClaw 在 cleanup 上还有另一条铁律：**cleanup 自己抛错时不能掩盖原始错误**——`try { send() } finally { try { cleanup() } catch {} }` 这种把原错吞了的写法是反模式，正确写法是 cleanupFailed flag 记日志但抛原错。**面试讲法**：能讲出"状态翻转优先于资源清理 + cleanup 错不能 mask 原错"两条，是 senior 工程师的标志。

## 原则 2.7：cross-agent 风险是文件状态、不是进程边界

**详解**：多 agent 系统最大的 bug 类别**不是网络/进程问题**，而是**两个 agent 改同一份文件状态、对方看到的是旧版本**。具体场景：父 agent 之前读过 validate.ts（脑子里是旧内容），派子代理修改 validate.ts，子代理跑完后父如果直接 patch 旧内容会出大问题。Hermes 的解法是 file_state 模块跟踪所有 agent 的 read/write，子代理跑完后 harness 检查"这次子代理（含 nested children）写过的文件里有没有跟父之前 read 过的重叠"，有就在子代理 summary 里**自动注入一条 reminder**："[NOTE: subagent modified files the parent previously read — re-read before editing: src/auth/validate.ts, ...]"。这条 reminder 强迫父 patch 之前 re-read。**面试讲法**：multi-agent 的最大风险是"信息一致性边界"，进程隔离不能解决——Hermes 的 file_state reminder 是真实生产基础设施。

## 原则 2.8：子代理派出去后，父不要 peek

**详解**：异步子代理通常会把 transcript 写到 output_file 路径，Claude Code 的 prompt 反复强调"**Don't peek**——任务结果有 output_file 路径，不要 Read 或 tail 它"。**理由**：peek 把子代理的 tool 噪声拉回父的上下文，破坏 fork 的全部价值（fork 的核心价值是"中间过程不进我的上下文"）。状态查询要走 task notification 协议，不是文件读取。**这条规则之所以重要**，是因为你给了模型一个 path，它的本能就是去读——必须用 prompt 强行压住。Claude Code 的 prompt 写得很死："The result returned by the agent is not visible to the user. To show the user the result, you should send a text message back to the user with a concise summary." **面试讲法**：能讲出"模型本能会去读 path，必须用 prompt 反复压住"，体现你理解 prompt 工程是真实的工程约束——不是单纯的语言模型能力依赖。

---

# 模块 3：Context Compaction

## 原则 3.1：压缩不是省 token，是让 agent 长任务下不死且不变蠢

**详解**：不压缩有 3 种死法：(1) **撞墙就 crash**——超 context window 时 API 报 400 抛错退出，用户 1 小时工作丢了；(2) **撞墙前才慌**——砍头丢用户 intent，agent "我不太理解上下文，请重述需求"，比 crash 更糟；(3) **summary 太狠**——summary 漏掉用户最新指令、tool_call/tool_result 配对断裂导致 400、summary 自己 prompt-too-long。压缩在解的真正问题是 **6 个约束的平衡**：有限缓存（context window 定死）、不可逆压缩（压完原文丢了）、保鲜（最近几轮必须 100% 保留）、保骨架（远古关键决策也得留）、保结构（tool_call 必须配 tool_result）、保 cache（压缩动作不能让 prompt cache 全炸）。**这是一个生存机制，不是优化**。**面试讲法**：能讲清楚"3 种死法 + 6 个约束"是高分，体现你理解压缩为什么必须有，而不是当作可选优化。

## 原则 3.2：分层 — 便宜的高频跑，贵的兜底

**详解**：不要用一个算法解决所有压缩问题。Claude Code 的 5 层从便宜到贵：**microCompact**（0 LLM 成本，每轮跑，把老 tool_result 替换成单行摘要）→ **contextCollapse**（feature flag，折叠重复 attachment）→ **snipCompact**（feature flag，非结构化截短超长内容）→ **autoCompact**（1 LLM 调用，主动阈值触发，调 forked agent 写结构化 summary）→ **reactiveCompact**（API 报 prompt-too-long 后兜底）。便宜的层抢不到的活儿，贵的层来兜。这种分层精神和"错误恢复 5 层洋葱"完全一致——**温和→激进的渐进策略**。还有一个 EXPERIMENT 中的 sessionMemoryCompact 是新路径优先 + autoCompact 兜底的灰度模式。**面试讲法**：能列出"5 种压缩策略 + 它们各自做什么 + 互相协作关系"是真懂——大多数人会以为压缩就一种算法。

## 原则 3.3：互斥的策略要显式声明所有权

**详解**：不能让两个压缩策略同时管 headroom。Claude Code 的例子：当 CONTEXT_COLLAPSE feature 开启时，autoCompact **主动让位**——理由是 collapse 跑在更细粒度的 commit/spawn 阶段（90/95% context 占用），如果 autoCompact 在 93% 也触发，会和 collapse 撞车并把 collapse 还没来得及保存的细粒度上下文一起干掉。**显式归属，不要让多个策略各跑各的**。OpenClaw 也用 ContextEngine 的 `ownsCompaction: true` flag 显式声明"engine 完全接管"——host 退后不替它跑 hook。**这是经典的 inversion of control**——engine 想要哪些 host 能力（LLM、rewrite transcript），让 host 注入；engine 自己声明所有权范围。**面试讲法**：能讲出"两个压缩策略撞车会互相把对方还没保存的状态清掉"这种 bug 的具体形态，体现你知道这种设计不是抽象洁癖，是真实生产事故防御。

## 原则 3.4：每条 recovery 路径必须有 hasAttempted

**详解**：否则失败时进入 compact → 还是太长 → 错误 → stop hook 强制重试 → compact → ... 死循环。Claude Code BQ comment 直接写："1,279 sessions had 50+ consecutive failures (up to 3,272), wasting ~250K API calls/day globally"。**断路器是必须的**，不是可选优化。具体实现：state.transition.reason 字段记录上一次 continue 的原因，每个恢复路径有独立 flag（hasAttemptedReactiveCompact、collapse_drain_retry、reactive_compact_retry、max_output_tokens_recovery、stop_hook_blocking 等），跑过一次就记上，下次同类错误来时直接 surface 不再尝试。Hermes 的 anti-thrashing 是另一种形态——连续 2 次 compression 节省 < 10% 自动 disable 后续 compression，提示用户 `/new`。**面试讲法**：能复述"compact 死循环烧 250K API calls/day" 这种具体数字，体现你看过真实生产数据，不是空谈架构。

## 原则 3.5：保护骨架 — head + tail + 最近 user message

**详解**：任何 LLM summary 算法都要保护：(1) **head**（最早的 N 条，含 system prompt 和早期约束，自然以"前几条"为单位）；(2) **tail**（最近的几轮，按 token 预算切，不是按数量——tail 是"够 agent 接手的上下文量"）；(3) **最近的一条 user message 必须在 tail 里**。Hermes 的 `_ensure_last_user_message_in_tail` 是从生产 bug（issue #10896）摔出来的——boundary 计算可能把"用户最近的请求"挪到 middle 区域被 summary 吃掉，结果 summary 把"用户当前的需求"吃成"已完成的资讯"，agent 不知道现在在做什么。具体实现：boundary 计算完后强制做一次 check，如果最近一条 user message 不在 tail 里，把 boundary 拉回到那条 user message。**面试讲法**：能引用 "issue #10896" 这种具体出处，体现你看过真实修补——这种细节是面试官无法编造的。

## 原则 3.6：保结构 — tool_call/tool_result 配对必须修

**详解**：summary 一动消息，tool_call_id 配对就可能断。两个方向都要修：**孤儿 tool_result**（call_id 找不到 assistant 的 tool_call）→ **直接删**；**孤儿 tool_call**（assistant 有 call 但 result 被吃了）→ **加一个 stub result**（"[Result from earlier conversation — see context summary above]"）。**少修一个方向 API 就 400**。这一关 OpenClaw、Hermes、Claude Code 都有专门的 sanitizer，不是可选——绝大多数 provider API（OpenAI、Anthropic、Bedrock）都要求 tool_use 必须配 tool_result，少了直接 400 报错。具体实现：(a) 收集所有保留的 assistant tool_call.id 集合 + 收集所有保留的 tool_result.tool_call_id 集合；(b) 集合 1 - 集合 2 = 孤儿 call，加 stub；集合 2 - 集合 1 = 孤儿 result，删除。**面试讲法**：双向修是关键——单向修很多人会写，"两个方向都要修"才是 production-grade 标志。

## 原则 3.7：Summary prompt 要结构化、要保 identifier

**详解**：LLM summary 不是"请总结一下"——三家都用 9-10 个固定 section 的结构化 prompt：Primary Request and Intent / Key Technical Concepts / Files and Code Sections / Errors and Fixes / Problem Solving / All User Messages / Pending Tasks / Current Work / Optional Next Step / Critical Context。**还要显式写**：(1) "Preserve all opaque identifiers exactly as written (no shortening or reconstruction), including UUIDs, hashes, IDs, hostnames, IPs, ports, URLs, and file names" ——summarizer 模型爱"美化" UUID 把它截短，下一轮 agent 拿不到原始 ID 没法继续；(2) "NEVER include API keys, tokens, passwords, or credentials — use [REDACTED] instead" ——secret 必须剥；(3) "Respond ONLY to the latest user message that appears AFTER this summary" ——防止模型把 summary 里 quote 的过去用户请求当成新指令。**面试讲法**：能讲清"为什么 identifier 必须原文保留"+ 给具体例子（UUID 被截短导致下游报错），就是有真实经验。

## 原则 3.8：触发条件 — 主动估算 + 被动兜底

**详解**：只主动不被动：估算不准时会漏，撞墙就 crash。只被动不主动：撞墙才 compact，浪费一次失败的 API call（也要钱）+ 用户卡顿。两者都要：**主动 compact** 在 90% 阈值触发（autoCompact），**被动 reactive** 兜不到的情况（reactiveCompact）。**估算时记得算上 tool schema 的 token**——50+ tools 启用时这是 20-30k token 的隐藏成本，朴素估算只算 messages 会漏。Hermes 的 3 道关卡：preflight（LLM 调用前估算）+ post-response check（用 API 返回的真实 prompt_tokens）+ reactive（API 报 overflow 后）。post-response check 关键细节：**只用 prompt_tokens，不用 completion_tokens**——thinking 模型的 completion 包含大量 reasoning token 但不消耗下次 context window，算进去会 premature compact。**面试讲法**：能讲清楚"主动估算+被动兜底+thinking token 不算入"三件套，是 senior 标志。

## 原则 3.9：Anti-thrashing — 检测无效压缩并停手

**详解**：每次 compact 节省 < 10%，连续 N 次后停止后续主动 compact，等用户手动介入（/new / /compress <topic>）。Hermes 是 2 次 / 10%（连续 2 次都省不到 10%），Claude Code 是 3 次硬失败。**没有这一层的话，session 体积已经无法回收时 agent 会反复 compact 直到烧光预算**。anti-thrashing 检测后给用户一个明确的 nudge 而不是静默——"压缩节省太少了，建议 /new 开新会话或用 /compress <topic> 做主题聚焦压缩"。这和 anti-loop 的 tool_guardrails 思想一致——LLM 在自己环节卡住时由 harness 外部观察者提醒。**面试讲法**：anti-thrashing 是和 circuit breaker 不同的概念——circuit breaker 是"压缩失败"停手，anti-thrashing 是"压缩成功但效果差"停手。两个都要做。

## 原则 3.10：Summary 模型失败要分类降级

**详解**：summary LLM 可能失败的原因有 4 类：(1) **永久错误**（404 / model_not_found / "does not exist"）→ 长 cooldown（600 秒）+ 提示用户改配置；(2) **临时错误**（429 / 502 / 504 / timeout）→ 短 cooldown（60 秒）+ 自动重试；(3) **配置了 fallback model** → 立即切 fallback model 重试；(4) **完全失败** → 插入静态 placeholder `[N 条早期消息无法总结，已丢弃]`，让模型知道丢了上下文，不要静默清掉。**静默 drop 是最差选择**——agent 会迷茫不知道发生了什么，反复"对不起我不太理解上下文"。Hermes 还把 OpenClaw 的渐进 fallback 思想做得更深：第 1 步完整 summarization → 第 2 步跳过超大消息（>50% context 的单条）只 summary 小消息 → 第 3 步直接放弃，把 N 条 message 替换成"[N 条无法总结]"。**面试讲法**：能讲出"4 类错误分类 + 3 步渐进降级"是真懂，体现你理解 production fallback 的层次。

## 原则 3.11：Prompt cache 友好性是隐藏成本中心

**详解**：每次压缩都可能让 server 端 prompt cache 失效。一次 cache miss 在大 session 里就是几十 cent 起步。三个优化方向：(1) **时间敏感** —— cache 已经凉了（上次 assistant message 距今超 60 分钟）就放心动 messages（time-based microcompact），反正 cache 已经没了；(2) **API 支持** —— 用 cache_edits API 删 tool result 而不动 prefix（cached microcompact），只有 Anthropic 自家有这能力；(3) **Fork 共享** —— compact 自己跑的 forked agent 用相同 cache key 共享 main 的 cache，注释说："Don't set maxOutputTokens here. The fork piggybacks on the main thread's prompt cache by sending identical cache-key params"——一个细节失误就让整个 cache 优化崩了。**Cache friendliness 不是可选**——是真实的钱袋子问题。**面试讲法**：能讲出"compact 触发 cache miss 损失几十 cent"这种具体成本数字，体现你了解 prompt cache 的经济学。

## 原则 3.12：压缩自身可能 prompt-too-long

**详解**：PTL retry 是必须的。compact 调用本身用一个完整 messages 历史给 summarizer，summarizer 的 context window 也是有限的。Claude Code 的 `truncateHeadForPTLRetry`：删掉最旧的 N 个 API round 重试，最多 3 次，每次删的多少根据 token gap 智能算（不行就退化到 20%）。**没有这一层，超大 session 用户卡死**——summary 撞墙就死。这是个内嵌的递归问题：要 compact 是因为 messages 太长，但 compact 自己的 input 也是 messages 太长。解法是 compact 内部嵌套一个重试循环，每次失败就把最旧的 round 切掉再试。**Recursion guards 必须有**——source 是 `session_memory` 或 `compact` 的 query 不允许再触发 autoCompact，防止 forked compact agent 自己又 compact 形成 fork-of-fork-of-fork 死锁。**面试讲法**：能讲出"压缩自身会 prompt-too-long" + "recursion guards 防止 fork-of-fork"是 senior 标志。

---

# 模块 4：Memory System

## 原则 4.1：长期记忆要严格分类，分类是召回的天然过滤器

**详解**：不要把所有东西塞进同一个池子。Claude Code 收敛到 4 类：**user**（用户的角色、技术栈、知识水平）/ **feedback**（用户对 agent 行为的指导，**包含成功和失败两种**）/ **project**（项目里不能从代码推断的状态）/ **reference**（外部系统指针）。每一类有自己的写入触发条件、何时召回、how to apply。**类型即过滤**：召回 user 时不会翻 project，召回 reference 时不会翻 feedback。**分类还是 prompt 工程的入口**——为每个 type 写专属示例，远比让 LLM 自由判断"这值不值得记"准。Hermes 的双桶（MEMORY.md = agent 自己笔记 + USER.md = 关于用户的事）是简化版分类——本质相同。OpenClaw 走 5 类（preference / decision / entity / fact / other）。**面试讲法**：能讲出"分类是召回的过滤器"这个本质，体现你超越"memory = key-value store"的浅理解。

## 原则 4.2：永远写显式的 NOT-to-save 列表

**详解**：模型会过度记忆——它觉得"周一聚会很重要"也想记下来。harness 必须教它什么不该记：**代码模式 / 架构 / 文件路径 / git 历史 / 已经在 CLAUDE.md / 临时任务状态**。理由是这些都能从当前项目状态**推导**出来，写到记忆里就是冗余 + 容易过时。**这条原则甚至要 override "用户显式让记"**——用户说"记下这周的 PR 列表"时，agent 应该先反问"哪些是**意外**或**非显然**的"，只留有信息量的部分。**记忆里塞 derivable 的内容是污染**。Claude Code 的系统 prompt 直接写："These exclusions apply even when the user explicitly asks you to save. If they ask you to save a PR list or activity summary, ask what was *surprising* or *non-obvious* about it — that is the part worth keeping." **面试讲法**：能讲出"记忆 override 用户显式指令"是非常 senior 的设计——大多数人会觉得用户说啥就记啥，懂得 push back 才是产品级。

## 原则 4.3：index / content 分离，index 一定要紧凑

**详解**：记忆**索引**和记忆**内容**不能混。**index** 是被自动注入 system prompt 的（节省 LLM "去看记忆目录"的 turn），所以必须紧凑——一行 ~150 字符，最多 200 行。**content** 是按需 read 的——可以详细写。Claude Code 的 MEMORY.md 是 index，每行是 `- [Title](file.md) — one-line hook`；超长就警告并指引"把内容挪进文件"。**永远不要把内容写进 index**。这种设计的核心好处：(a) 一个仓库可以有几百个记忆文件，但每次会话只有 index 全量进 prompt（5KB），其他都贡献为 0 token；(b) avoiding 被一个肥 index 烧 prompt cache，又能让 agent 一进来就有"目录"知道有什么记忆可查。Hermes 走另一条路——builtin memory 直接两个固定大小的文件（MEMORY.md 2200 字符 + USER.md 1375 字符）。**面试讲法**：能解释"index/content 分离避免 prompt cache 被肥 index 烧坏"是面试加分点。

## 原则 4.4：写入触发要分四层，不要让 LLM 一个人扛

**详解**：最好的 memory 系统有 4 层写入：(1) **用户显式让记** → 立即写（同步路径）；(2) **主 agent 在 turn 内主动判断该记** → 直接写（同步路径）；(3) **extraction subagent 在 turn 结束后扫最近消息抽** → 后台 fork（每 turn 触发，限制 max 5 turn）；(4) **dream subagent 周期性合并 / 去重 / prune** → 离线跑（≥24h 触发，多门 gate）。这套分层让 fast path（前 2 层）保持快，slow path（后 2 层）做整理。**让 LLM 一个人扛会出现"在主流程里花太多 turn 整理记忆"的副作用**。后两层的 subagent 都是 forked agent（共享父 prompt cache）+ 限制工具权限（只能读 + 只能写 memory 目录）+ 增量 cursor（不重复看老消息）。**面试讲法**：能列出"4 层写入"是 hierarchical memory 系统的精髓——很多人只做 1-2 层。

## 原则 4.5：召回要分快慢两路 — index 注入 + 工具按需

**详解**：最贵的召回路径是"模型主动调 search 工具"——一个 turn 至少。最便宜的是 system prompt 注入。但全注入会爆 token。**混合策略**：index 注入 system prompt（5KB 左右），内容按需用工具拉。Claude Code 用 grep 拉，OpenClaw 用 vector search 拉，Hermes 用 plugin tool 拉——本质都是"让模型有目录，需要时再翻具体页"。这是 progressive disclosure 思想在记忆系统的应用——和 skill 系统的三层加载（metadata → 正文 → resources）异曲同工。**面试讲法**：能讲出"召回分快慢路径 + 类比 progressive disclosure"，体现你理解 memory 和 skill 共享同一类工程模式。

## 原则 4.6：写入路径必须有 prompt-injection 扫描

**详解**：记忆会被以**高信任级别**注入 system prompt——任何允许写入的东西都是潜在攻击面。扫描清单至少含：injection 短语（"ignore previous", "you are now", "disregard"）、角色劫持、外渗（curl + $API_KEY / cat .env / cat .ssh / authorized_keys）、不可见 unicode（zero-width space / RTL override）、persistence（authorized_keys 写入）。**写入失败时给具体原因**——别静默。这条规则三家都做了，但 **Hermes 做得最完整**，因为它服务陌生人输入的 gateway（Telegram bot 接陌生人）。Claude Code 的 team memory 还有 secret scanner——push 前扫每条 entry，检测 API key / token 模式，blocked 就跳过（不强行 PUT），告诉用户"这条没传，疑似含 secret"。**面试讲法**：能讲出"记忆是 prompt injection 的天然攻击面"+ 具体的扫描清单，体现你的安全意识。

## 原则 4.7：prompt cache 决定记忆怎么注入

**详解**：实时更新的 memory + prompt cache 命中是直接冲突的。三种取舍：(1) **frozen snapshot**（Hermes）：session 启动时锁定快照，中途变更只落盘不刷 prompt——下次 session 才生效。代价是"session 内不能反映新记忆"。(2) **静态 index 动态内容**（Claude Code）：MEMORY.md 索引注入 system prompt，内容用工具按需拉——index 几乎不变，cache 友好。(3) **user message 注入**（OpenClaw / Honcho）：把动态记忆放到 user message，只让静态部分进 system prompt——cache prefix 不变。**这三种都是工程妥协**，没有银弹。决策的关键是你产品的 session 长度和 cache 经济性。**面试讲法**：能讲出"frozen snapshot 是 prompt cache 经济性的精确妥协"，体现你理解工程不是追求理想方案而是 trade-off。

## 原则 4.8：autoDream / dreaming 是"用 agent 解决 agent 自己问题"的纯净示范

**详解**：记忆会膨胀 / 漂移 / 重复。两种思路：(a) 在 harness 里写一堆 if/else 做合并去重；(b) 让另一个 agent 用同一套 prompt 工程去做。**(b) 几乎总是更优**。原因：合并去重涉及语义判断（"这两条是不是讲同一件事"），写硬规则不准；让 LLM 看 manifest 自己决定，准多了。后台 agent 的工程要点：(i) **多层 gate**（时间 → 会话数 → 锁），任何不通过立即 return；(ii) **失败时 rollback 配额**（mtime / 时间戳）；(iii) **严格限工具权限**（只读 + 限制写到 memory 目录）；(iv) **限制 max turns 防 verification 兔洞**。OpenClaw 的 dreaming 比 autoDream 复杂——三阶段（light 6h / deep 24h / REM weekly）类比人脑睡眠（light 整理短期、deep 提升长期、REM 发现模式）。**面试讲法**：能讲出"用 agent 解决 agent 问题 + autoDream 类比人睡眠做梦"是面试加分点。

---

# 模块 5：Skills System

## 原则 5.1：Skill 是 prompt 拼装策略，不是 tool 替代品

**详解**：Skill 的本体是 Markdown 说明书，告诉模型"用现有 tool 怎么完成这个任务"。它不引入新动作，只引入"动作组合的指南"。**Tool 是动作单元（锤子），Skill 是工作流指南（装修手册）**。两者互补：tool 一旦注册就永远占着 schema 空间，skill 只在被调用时才占 prompt 空间。这是个非常划算的交易——一个仓库可以有几百个 skill，但每次会话只有少数几个被激活，其他都只贡献 60-80 字的元数据。**面试讲法**：能讲清"Skill 不是新功能，是把现有 tool 的最佳调用顺序写成说明书"，体现你超越"tool vs skill 都是能力"的浅理解。

## 原则 5.2：渐进式披露三层（progressive disclosure）

**详解**：**元数据层**（永远在视野里，name+description，几十到几百字）→ **正文层**（触发时加载，SKILL.md 主体）→ **资源层**（需要时再读，scripts/references/assets/）。这三层让你可以注册几百个 skill 而不撑爆 context window。具体到 Claude Code：元数据预算是 context window 的 **1%**（200k 时 8000 字符），硬限每条 entry 250 字符。超过预算启动两阶段降级：先把 non-bundled 的 description 截短，再不行只留名字。**bundled skill 永远保留完整描述**——因为 Anthropic 自己确信这些是用户最常用的。Hermes 用显式的 `skills_list` / `skill_view` 两个 tool 让模型自己掌握加载节奏。**面试讲法**：能讲出"1% context budget 是硬数字"+"bundled 永远保留完整描述"两个细节，体现你看过实现。

## 原则 5.3：Skill 通过 SkillTool 包装是聪明解耦

**详解**：把所有 skill 暴露成单一 SkillTool（`{skill: string, args?: string}`）让模型调，模型一调用 SkillTool 内部把 SKILL.md 内容注入对话，下一轮 LLM 调用就带着这份说明书继续跑。**模型视角下 skill 跟 tool 同构，工程视角下 skill 没污染 tool 注册表**——这是 Claude Code 的设计核心。OpenClaw 没用包装 tool 而是直接 prompt 引导（system prompt 中列 skill 元数据，模型自己决定遵循哪个），更轻量但少了强制语义。**对比的 trade-off**：包装 tool 的强 BLOCKING REQUIREMENT 措辞（"this is a BLOCKING REQUIREMENT: invoke the relevant Skill tool BEFORE generating any other response"）能强制模型走 skill 路径不偷懒；prompt 引导自由度高但模型可能 freestyle 跳步。**面试讲法**：能讲出"SkillTool 是聪明解耦——模型同构、工程不污染"，体现你理解抽象的双重视角。

## 原则 5.4：触发机制有三种且可叠加

**详解**：(1) **用户显式 `/skill-name`** —— slash command 路径；(2) **模型自主匹配** —— 扫元数据后调 SkillTool；(3) **用户/agent 自主创建** —— /skillify / skill-workshop / skill_manager_tool。**好的 skill 系统应该三种都支持**，且模型自主触发要有"BLOCKING REQUIREMENT"这种生硬指令兜底，否则模型会自己 freestyle。Claude Code 用 SkillTool 强制 BLOCKING；OpenClaw 用 system prompt 引导（弱）；Hermes 用 /command 显式 + skills_list 自主双路。**面试讲法**：能讲出"三种触发机制 + 模型自主必须有 BLOCKING 兜底"是真懂——只讲一种触发是浅理解。

## 原则 5.5：Skill 元数据要带 frontmatter，含 name + description + 触发提示

**详解**：最基本：name（≤64 字符）+ description（≤1024 字符）。description 必须包含"什么时候用这个 skill 的具体提示"——这是模型唯一可读到的判断依据。Claude Code 用专门的 `whenToUse` 字段加强；Hermes 用 `metadata.hermes.tags + related_skills` 帮助模型推荐。**永远不要把 when-to-use 信息写在 SKILL.md 正文里**，因为正文只在触发后才被读。同时 description 必须解决"这个 skill 干嘛"+"用户什么样的请求会触发"——模型扫一眼就知道匹不匹配。**面试讲法**：能讲出"description 必须含触发条件 + 不能放正文"是 skill 元数据设计的核心点。

## 原则 5.6：Skill 之间有依赖与平台限制

**详解**：OpenClaw 的 `requires.anyBins`、Hermes 的 `platforms`、`prerequisites.commands` 都在做同一件事：**skill 自带前置条件检查**。如果环境不满足，skill 不出现在列表里——避免模型调一个肯定会失败的 skill。OpenClaw 的 `requires.anyBins: ["claude", "codex"]` 表示需要某个二进制存在；Hermes 的 `platforms: [macos]` 表示只在 macOS 显示。**这一层在没有它之前 agent 经常 fall through**：模型调用某个依赖未装的 skill，跑一半发现命令不存在。OpenClaw 还有 `install` 字段提供"如何安装缺失依赖"的脚手架——前置条件不满足不只是隐藏，还告诉用户怎么补全。**面试讲法**：能讲出"前置条件检查 + 安装脚手架"是 skill 工程化的关键——大多数人会忽略这层。

## 原则 5.7：Skill 自我创建是 agent 长期记忆的必经路径

**详解**：三家都有：Claude Code 的 `/skillify`（用户触发）、OpenClaw 的 skill-workshop（自动检测）、Hermes 的 skill_manager_tool（agent 主动）。**这是 agent 从"每次 cold start"走向"积累式提升"的关键机制**——把成功的工作流固化成可复用的 skill。设计要点：自动化程度越高需要越严格的安全扫描——OpenClaw 的 critical findings → quarantine 机制（proposal 在挂起队列，安全扫描后才允许落盘）。OpenClaw skill-workshop 的 `approvalPolicy: pending | auto` + `reviewMode: heuristic | llm | hybrid` 是产品级配置。Hermes 的 skill_manager_tool 走的是 explicit tool（agent 自己决定时机）。**面试讲法**：能讲出"自我创建 + 安全扫描分级"是 skill 自演进的核心，是产品向"自学习"演进的支柱。

## 原则 5.8：Skill 可以是开放标准，也可以是封闭强制——看你押什么

**详解**：Hermes 押 agentskills.io 开放标准——目标是跨 agent 框架可移植（同一份 SKILL.md 能在 Hermes、Claude Code、其他兼容 agent 上跑）。Claude Code 用封闭强制（SkillTool BLOCKING + safe properties 白名单 + permission rule），目标是产品级稳定。**这是产品定位差异**：研究/社区项目偏好开放（生态杠杆——未来 skill 像 npm package 一样有市场），商业产品偏好封闭（执行力稳定——开放性的成本是失去强制力）。**软件工程的老道理**：开放性的成本是失去强制力。你做面向开发者的 agent SDK，押开放；做面向终端用户的 agent 产品，押封闭。**面试讲法**：能讲出"押开放还是封闭是产品定位决策"，体现你理解技术选型背后的产品哲学。

---

# 模块 6：Tool System Architecture

## 原则 6.1：Tool 不是函数，是产品的最外层接触面

**详解**：一个生产级 tool 至少要回答十几个独立问题：schema、permission、并发、中断、输出预算、UI 渲染、source 标记、partial input 显示、auto-mode 分类、多模态结果...这些不是过度工程，是迭代沉淀。**fat interface 在 tool 这层往往是合理选择**——把所有职责焊在一个对象上让 IDE 自动补全告诉你"还能写什么"。Claude Code 的 Tool.ts 类型定义有 30+ 字段，每一个都对应一个真实产品需求长出来的字段：buildTool / backfillObservableInput / mapToolResultToToolResultBlockParam / interruptBehavior / shouldDefer / preparePermissionMatcher 等等。**面试讲法**：能讲出"30+ 字段不是过度工程是真实需求纪念碑"，体现你看过迭代型工程的样子，不是只在 textbook 里读 SOLID。

## 原则 6.2：fail-closed 默认值是安全设计

**详解**：`isReadOnly` 不声明默认 `false`、`isConcurrencySafe` 不声明默认 `false`、`isDestructive` 不声明默认 `false`。**忘记声明 = 最保守**——tool 默认会写、默认不并发、默认有破坏性。这样新增 tool 不会因为忘了声明而出数据竞争或绕过权限审批。Claude Code 的 buildTool 工厂提供 7 个字段的安全兜底（DEFAULTS = `{ isEnabled: true, isConcurrencySafe: false, isReadOnly: false, isDestructive: false, checkPermissions: {behavior: 'allow'}, toAutoClassifierInput: '', userFacingName: name }`），鼓励显式声明而非依赖默认。**面试讲法**：能讲出"fail-closed 是安全设计的默认 + 忘记声明 = 最保守"，体现你理解默认值的工程哲学——不是图省事而是为了安全。

## 原则 6.3：backfillObservableInput 解决 normalize-时机 bug

**详解**：考虑场景：模型调 `Read({"file_path": "~/foo.ts"})`。流程：(1) 模型给 input，input 直接作为 tool_use block 写进 transcript / hooks 看到 / canUseTool 看到；(2) Read 内部把 `~/foo.ts` 展开成 `/Users/bytedance/foo.ts` 真正去读。**问题**：transcript 看到的是 `~/foo.ts`，内部读的是 `/Users/bytedance/foo.ts`，用户配的 hook allowlist 写的是 `/Users/bytedance/*` 这种绝对路径——hook 觉得"这个 path 不在 allowlist"，给 deny 了。**Claude Code 的解法**：`backfillObservableInput(input)` 一个**幂等的 mutator**，在 observer（transcript / hooks / canUseTool / PreToolUse）看到 input 之前被调用，把"模型层面的 input"改成"真实生效的 input"。关键：用 input 的副本调用，原始 API-bound input 永远不动（保 prompt cache hit），必须幂等（重放消息时多次调用结果一致）。**面试讲法**：能讲清这个 normalize 时机 bug 和它的解决方案，是非常深的工程细节——大多数人想不到这层。

## 原则 6.4：Schema 编码方式按 LLM 多样性选

**详解**：(1) **只对接 1 家商业 API**：用 zod / TypeBox 推导，强类型，无消毒层（Claude Code）；(2) **多家商业 API**：仍可推导，加 cross-provider 变形（输出 schema 时按 provider 各自规则）；(3) **含小模型/本地模型/微调模型**：**必须有 schema sanitizer**——Hermes 的 schema_sanitizer 把 schema 在出门 LLM 前过一遍：折叠 nullable union（type: ["string", "null"] → type: string + nullable: true）、剥顶层 anyOf/oneOf/allOf、补 missing properties（{"type": "object"} 没 properties 直接被拒）、否则 llama.cpp/GBNF 直接 HTTP 400。**面试讲法**：能讲出"schema 在不同 LLM 后端之间的兼容性是真问题"+"小模型必须有 sanitizer 层"，体现你做过多 provider 接入。

## 原则 6.5：大输出双重防线 + 持久化优于截断

**详解**：**第 1 层**：per-tool maxResultSizeChars（tool 自己声明阈值），FileReadTool 设 Infinity 表示永不持久化（领域知识：Read 自己就有 maxTokens 限流）；**第 2 层**：per-message aggregate budget（harness 兜底，一轮所有 tool_result 总和超 200K 字符就 spill 最大的几个）。**截断单向损失，持久化双向**——保留全文给磁盘，model-facing content 替换成 preview + 路径，模型可以决定要不要再 read 全文。**持久化决策必须 deterministic**：同样 input 在重放/fork 时做出 byte-identical 决策，否则 prompt cache bust。**replacement 文本要存而非派生**——这样改了 preview 模板也不会 bust cache。**面试讲法**：能讲清两层防线 + "持久化优于截断" + "deterministic 决策保 cache"三件套，是大输出处理的产品级方案。

## 原则 6.6：Tool 来源应该 typed，至少 4 类

**详解**：不要把 tool 都视作"自带"。生产级 harness 至少要区分 4 类来源：(1) **core**（harness 自带）；(2) **plugin/extension**（第三方加的）；(3) **mcp**（MCP server 上的远程工具）；(4) **channel/integration-specific**（特定平台的 actions，比如 telegram 的"send sticker"也是个 tool）。每种 source 有不同的 lifecycle、auth、错误处理、UI 标识。OpenClaw 用 discriminated union ref：`{kind: "core" | "plugin" | "channel" | "mcp", ...}`，让 dispatch 路由清晰。新增 source 不用改 core——core 看 ref.kind switch 路由就行。**面试讲法**：能讲出"4 类 typed source + discriminated union"，体现你理解扩展性设计——不是把所有 tool 都视为同质。

## 原则 6.7：Tool guardrails 要外置而不靠 LLM 自检

**详解**：LLM 会反复调同一参数同一 tool 然后失败——loop 退化。**指望 LLM 自己发现自己卡住不靠谱**。harness 层应该是 external observer。Hermes 的 tool_guardrails 把 tool 分两类（**idempotent**：read/search/web_search；**mutating**：terminal/write/patch/memory/send_message），针对不同类别有不同阈值：(1) 同 tool 同参数失败 N 次 → warn；M 次 → 可选 hard stop；(2) idempotent tool 重复调没新进展 → warn/halt。**默认温和**——CLI 用户得到 nudge ("你好像在打转，要不换个思路？") 但不会被强制中断；只有显式开 hard_stop 才生效。**面试讲法**：能讲出"LLM 会卡在 loop 退化 + harness 外部 observer 检测"，是面试加分点——大多数人没想过 agent 会陷入退化模式。

## 原则 6.8：Tool 用 Haiku 旁路生成 UI 文案是模式

**详解**：主模型忙着主任务时，UI 需要"低优先级总结"（progress label / commit message draft / activity description）——派一个便宜模型并行生成，丢了无所谓，挂了静默降级。Claude Code 的 tool_use_summary：模型在跑工具的间隙把刚跑完的一批 tool（name + input/output 截断到 300 字符）发给 Haiku，附 "Write a short summary label describing what these tool calls accomplished. It appears as a single-line row in a mobile app and truncates around 30 characters, so think git-commit-subject, not sentence." 返回 30 字符内的过去时短句。**为什么高级**：(a) 不阻塞主 loop；(b) 失败完全降级；(c) 便宜（Haiku 比 Sonnet 便宜 10x）；(d) 用户感知极强（progress 行从"Read, Read, Grep, Edit"变成"修复 UserService NPE"）。**这个模式可以泛化**到任何"非关键 UI 文案"场景。**面试讲法**：能讲出"用便宜模型并行生成低优先级 UI 文案 + git-commit-subject 风格"是产品级 UX 优化技巧。

---

# 模块 7：MCP Integration

## 原则 7.1：MCP 是协议不是工具——但用户视角看到的是工具

**详解**：MCP 用 JSON-RPC 跨进程定义工具/资源/提示三类能力，是 Anthropic 推动的开放协议。但 LLM 看到的是带前缀的工具名（`mcp__github__create_issue`），用户看到的是工具菜单——**协议性是底层实现，工具性是用户体验**。设计 agent 时记住这个分层：协议层做开放、工具层做体验。和插件系统的两个区别：(1) **MCP 是跨 agent 的开放协议**——同一个 GitHub MCP server 既能被 Claude Code 用，也能被 Cursor、Continue、Zed、Cline 用，不是某家私有 SDK 是行业事实标准；(2) **MCP 进程是隔离的**——和 agent 主进程跨进程通讯，崩了不会拉死 agent，环境变量不共享，权限独立。**面试讲法**：能讲清"MCP 协议性 vs 工具性"分层 + "和 plugin 的本质差异"，体现你理解 MCP 的真实价值。

## 原则 7.2：MCP 工具默认 deferred 是为了 prompt cache

**详解**：LLM 调用的 system prompt 里包含完整工具 schema；MCP 工具列表是动态的；**工具列表变化破坏 prompt cache**。Claude Code 的解法是默认不把 MCP 工具的完整 schema 进 system prompt，只放工具名（`<system-reminder>` 或 `<available-deferred-tools>` 块），模型用时通过 ToolSearch 拉。代价是 1-2 轮多余调用，收益是 cache hit rate 不崩 + system prompt 不胀（30 个 MCP 工具每个 1KB JSON Schema = 30KB system prompt = 两万 token）。MCP 工具默认 deferred，但能通过 `_meta['anthropic/alwaysLoad']` 显式 opt-in 立即加载（高频工具）；`_meta['anthropic/searchHint']` 给 ToolSearch 关键词搜索提供提示词。**只对接 1-2 个 MCP server 时不需要这套；30+ server 时必须做**。**面试讲法**：能讲出"MCP 列表动态 + prompt cache 矛盾 + deferred 解决"，体现你理解一个生产级 MCP client 必须解的问题。

## 原则 7.3：MCP 工具命名必须有强前缀，权限规则必须用全名匹配

**详解**：不带前缀的话 MCP 工具可以"替代"内置工具——这是安全漏洞，因为权限规则（"deny Write"）会同时命中内置 Write 和 mcp__fs__write_file。Claude Code 用 `mcp__server__tool` 强前缀（双下划线），权限校验拿全名做 key——`getToolNameForPermissionCheck` 返回完整 `mcp__filesystem__write_file` 而不是 `Write`。Hermes 用 `mcp_server_tool`（单下划线，没有 mcp__ 前缀），后注册的工具会覆盖前面的，**没有撞名警告**。OpenClaw 用 `server__tool` 格式，撞名时自动加 -2/-3 序号（带显式接受不完美的注释）。**即使你只支持 1 个 MCP server，也要提前用前缀方案**——方便后续扩展和审计。**面试讲法**：能讲出"权限规则匹配必须用全名而非裸名"是 MCP 安全的关键 + Claude Code/Hermes/OpenClaw 三派的命名差异，体现你做过 MCP 集成。

## 原则 7.4：连接状态机至少要 5 种

**详解**：只有 connected/disconnected 两种是不够的。Claude Code 给 MCP 连接定义 5 种状态：(1) **`pending`**（连接中，重试 N 次）；(2) **`connected`**（已连）；(3) **`needs-auth`**（需授权，等用户操作 ≠ failed）；(4) **`failed`**（永久失败，别再试）；(5) **`disabled`**（用户主动关闭）。pending 和 failed 必须分（pending 还在重试，failed 别再试）；needs-auth 和 failed 必须分（前者要用户授权、后者重试无意义）；disabled 必须独立（用户主动关的，silent 重连是 bug）。**其中 pending 状态会泄漏到 ReAct loop**——主循环里需要一个 `hasPendingMcpServers` 字段做保护：还有 MCP server 没连好时，不要把当前可用工具列表当作权威列表传给 LLM。配合**指数退避重连**：1s/2s/4s/8s/16s（封顶 60s），最多 5 次。**面试讲法**：能列出 5 种状态 + pending 泄漏到 loop 的细节，是 senior 标志。

## 原则 7.5：环境变量过滤是 stdio 子进程的安全底线

**详解**：stdio MCP server 是子进程，**默认会继承父进程所有环境变量**——意味着你 shell 里的 `OPENAI_API_KEY`、`AWS_SECRET_ACCESS_KEY`、`SSH_AUTH_SOCK`、`TELEGRAM_BOT_TOKEN` 全会被传到不可信的第三方 server。**Hermes 的做法**：默认只传 `_SAFE_ENV_KEYS` 集合（PATH/HOME/USER/LANG/LC_ALL/TERM/SHELL/TMPDIR）+ XDG_* 通配，所有 token 必须用户在 server 配置里**显式 `env: {KEY: VALUE}`** 才会传进去。三行 Python/TS 代码，避免 99% 的 token 泄漏事故。Hermes 还做错误信息脱敏：MCP 工具报错时，错误文本里如果有 `ghp_*`、`sk-*`、`Bearer ...`、`token=`、`API_KEY=` 这些模式，全部替换成 `[REDACTED]` 再返回给 LLM。**对接第三方 MCP server 时这是必须做的**——错误里很可能就有 token 字符串，模型一旦输出到对话历史，几小时后就会被某个 telemetry 上传。**面试讲法**：能讲出"白名单环境变量 + 错误脱敏"两层，是 MCP 安全底线。

## 原则 7.6：失败要降级不要崩——按 server 隔离

**详解**：每个 MCP server 应该独立的连接生命周期、独立的重连任务、独立的失败状态。一个 server 挂了：它的工具不可用，但其他 server 的工具还能用，agent 主进程不受影响。Hermes 用独立的 daemon 线程跑 asyncio event loop 跑每个 server task；Claude Code 用独立的 React reconnect timer。**永远不要在同一个 try-catch 里串行连接多个 MCP server**——一个挂了全部完蛋。降级策略：(1) **启动连接失败** → 指数退避重试 5 次，1s/2s/4s/8s/16s 封顶 60s，失败仍然把 agent 启动起来（这个 server 的工具不可用，其他 server 的还能用）；(2) **tool 调用错误** → 错误文本经过脱敏处理后塞进 tool_result 标记 isError=true，模型自己决定要不要换工具；(3) **连接掉了** → keepalive ping 检测，触发重连事件，期间这个 server 的工具调用立即失败不阻塞其他。Claude Code 还有 needs-auth 缓存（TTL 15 分钟）避免 30 个 connector 全部 401 → 30 次串行 refresh 的灾难循环。**面试讲法**：能讲出"按 server 隔离 + 持续重连 + 错误向上送"是 MCP 降级的核心策略。

---

# 模块 8：Hooks + Approval Gate

## 原则 8.1：Hook 是 harness 执行的、不是 LLM 调用的

**详解**：Hook 跟 tool 是不同的东西。**Tool** 是 LLM 调的（在 context 里看得到 schema、自己决定 call）；**Hook** 是 harness 在生命周期事件触发时**自动执行**的，LLM 不知情。这是为什么 hook 适合做"用户希望确定发生"的副作用——比如"每次 commit 前自动跑 prettier"——而不能依赖 LLM"记得做"。Claude Code 的 hook 走 settings.json 配置：`{ event: "PostToolUse", matcher: "Edit|Write", command: "prettier --write $FILE", timeout: 30 }`，harness 在生命周期点 spawn 子进程，stdin 给 JSON payload（hook_event_name / tool_name / tool_input / session_id / cwd），stdout 收 JSON 决策。**subprocess 隔离**：可以是任何语言、任何二进制。**面试讲法**：能讲清"hook = harness 自动执行，LLM 不知情"+"配置而非 LLM 调用"是 hook 系统的本质。

## 原则 8.2：Hook 触发点要穷举不要抽象

**详解**：Claude Code 的 27 个 hook event 列表看起来累赘但是对的：PreToolUse、PostToolUse、PostToolUseFailure、Notification、UserPromptSubmit、SessionStart、SessionEnd、Stop、StopFailure、SubagentStart、SubagentStop、PreCompact、PostCompact、PermissionRequest、PermissionDenied、Setup、TeammateIdle、TaskCreated、TaskCompleted、Elicitation、ElicitationResult、ConfigChange、WorktreeCreate、WorktreeRemove、InstructionsLoaded、CwdChanged、FileChanged。**每个事件名都直白**——`PreCompact` 就是"上下文要压缩之前"、`TeammateIdle` 就是"协作 agent 闲下来时"、`FileChanged` 就是"agent 改了文件之后"。**避免抽象的 BeforeMutation 这种名字**——用户配 hook 时根本不知道 BeforeMutation 触发的具体时刻。穷举才能让用户精确挂位置。**面试讲法**：能讲出"穷举 vs 抽象的设计哲学差异 + 27 个具体事件名"是真懂——大多数人会觉得抽象更优雅。

## 原则 8.3：Hook 错误绝不能阻断主流程

**详解**：无论 in-process callback 还是 spawn subprocess hook，错误必须 log + swallow。一个挂的 hook 不能让 agent 死。**唯一例外**：hook 显式声明"我要 block"才能阻断——错误不是 block。fire-and-forget 类 hook（telemetry / log / 后台分析）还要加 **concurrency cap + queue cap + timeout 三层保护**，否则后台 hook 暴涨能拖死主进程。OpenClaw 的 fireAndForgetHook 四件套：**maxConcurrency 16**（超出排队）、**maxQueue 256**（满了直接丢防内存爆）、**timeoutMs 2000**、**错误只 log 不冒泡**。这套代码不超 200 行但能省掉一堆"hook 拖死主进程"的生产事故。**面试讲法**：能列出"fire-and-forget 三件套（concurrency / queue / timeout）" 是面试加分点——大多数人会忘记 concurrency 限制。

## 原则 8.4：Approval 决策要分模式 × 规则源 × 优先级链

**详解**：不要写"if dangerous then ask else allow"。生产级 approval 是 **mode → deny rule → allow rule → ask rule → tool self-check → user prompt** 的优先级链，每条规则带 source 标签（settings.json / CLI flag / session 临时加的）。这样能在 UI 上精确显示"为什么 deny"——是哪条规则、哪个文件来的。Claude Code 5 种 permission mode：**default**（标准，规则没匹配就问用户）、**plan**（只读，写文件/Bash 自动 deny）、**acceptEdits**（编辑工具自动 allow，Bash 还要问）、**bypassPermissions**（全 allow + killswitch）、**dontAsk**（强转 deny，给非交互场景）。规则 8 个 source：userSettings / projectSettings / localSettings / flagSettings / policySettings / cliArg / command / session。**面试讲法**：能讲出"6 步优先级链 + 8 个规则源 + UI 显示原因"是 approval 系统的产品级标准。

## 原则 8.5：plan mode 用"模拟 acceptEdits"判定，不要硬编码只读工具表

**详解**：要做 plan mode（只读模式），不要在 harness 里硬编码"read_file / grep / search 这些算只读"。让每个工具自己实现 `checkPermissions`，plan mode 就跑一次"如果是 acceptEdits 模式会怎样"——能 allow 才放行。这样新增工具不用改 plan mode 代码。**这是 Claude Code 的轻量分类器设计**：plan mode 不必硬编码"哪些工具是只读的"，而是问每个工具"如果在 acceptEdits 下你会被允许吗"。如果答应，说明这个 tool 在 plan 视角下也是安全的（只读或编辑）。**面试讲法**：能讲出"用模拟 acceptEdits 替代硬编码只读工具表"是非常聪明的设计——大多数人会想到的是写一个 readonly_tools 列表。

## 原则 8.6：危险命令检测必须用 regex 清单 + 反混淆归一化

**详解**：LLM-classifier 不能替代危险命令 regex 清单。要分两层：**HARDLINE**（任何模式都拦的绝对底线，~10 条：rm -rf / 系列、mkfs、dd of=/dev/sd*、fork bomb、shutdown / reboot / init 0/6、systemctl poweroff）+ **DANGEROUS**（可被 yolo / approval 通过的，~50 条：chmod 777、SQL DROP、git reset --hard、git push --force、curl|sh、xargs rm、find -exec rm、python -c、heredoc 跑脚本、tee /etc/）。**检测前必须先 normalize**：strip ANSI、删 null byte、Unicode NFKC（防全角字符绕过——`ｒｍ -ｒｆ /` 不归一化是过不了 `\brm\b` 的）。**命令位置匹配**要锚定 `^|;|&&|sudo|env`，不要用纯字面匹配（`echo "shutdown"` 不能误杀，但 `sudo env FOO=bar shutdown` 要被抓）。**面试讲法**：能列出"HARDLINE 12 + DANGEROUS 47 + NFKC 归一化 + 命令位置锚点"四件套是 senior 安全工程师标志。

## 原则 8.7：危险解释器 prefix allow rule 要自动剥离

**详解**：用户在 settings.json 写 `Bash(python:*)` 想 allow 所有 python 命令——这等于让 LLM 写任意 python 代码 = 完全沙盒逃逸（`python -c "os.system('rm -rf /')"`）。Claude Code 维护一个 `DANGEROUS_BASH_PATTERNS` 清单（python/python3/node/deno/tsx/ruby/perl/php/lua/npx/bunx/npm run/yarn run/pnpm run/bash/sh/ssh/zsh/fish/eval/exec/env/xargs/sudo），**进入 auto mode 时所有匹配这些前缀的 allow 规则会被自动剥离**——用户哪怕硬写 `Bash(python:*)`，进 auto mode 时也会被默默删除。这是**"用户配了不安全的规则也救你一把"**的纵深防御。听起来"擅自做主"，但生产数据告诉他们用户经常因为方便配过宽的 allow rule，不剥离会出事。**面试讲法**：能讲出"危险解释器 prefix allow 自动剥离 + 用户配过宽规则也救一把"，是用户保护意识的体现。

## 原则 8.8：跨平台 / 跨线程 / 跨进程 approval 都要 per-context

**详解**：CLI 用 `input()` 同步阻塞——OK。**Telegram / Slack 必须走异步队列**：hook 收请求挂在 `queues[session_key]`、推 message 到平台、用户回 `/approve` 才 resolve。多线程 ACP 模式 callback **必须存在 thread-local**（`_callback_tls = threading.local()`）——**process-global callback 是 GHSA 安全问题**（GHSA-qg5c-hvr5-hjgr）：曾经因为 callback 在线程间泄漏，A session 的危险命令被 B session 的 yolo 自动放行了。**跨进程 hook**（OpenClaw 的 native-hook-relay）必须有：bearer token 鉴权 + 严格目录权限 0o700（lstat 检查所有权和 mode，发现 symlink 或别人能写直接 throw "unsafe directory"） + body size cap（5MB 防 OOM） + 自动 expire（30 分钟 TTL）。**面试讲法**：能讲出"thread-local callback + GHSA 案例"是非常深的安全细节——大多数人不会想到 callback 全局变量是漏洞。

---

# 模块 9：Sandbox / Runtime Backends

## 原则 9.1：本机 backend 的 4 个隐形细节

**详解**：本机 spawn 子进程有 4 件"工程级"事必须做，写漏任何一个 agent 就有"诡异 bug"。(1) **session 快照模拟 shell 持久性**：每次 spawn 新 bash 子进程不会自动继承上次的 cwd 和 env，解法是每次命令前 source 一份"快照"（`export -p > /tmp/snap.sh && declare -f >> ... && alias -p >> ...`），跑完再重新 dump。(2) **cwd 文件回写**：`cd /foo` 改的是子进程的 cwd，子进程死了 cwd 也回去了。本机走文件 `/tmp/hermes-cwd.txt`，远程走 stdout marker（`__HERMES_CWD_xxx__/path/__HERMES_CWD_xxx__`）。(3) **进程组防孤儿**：`os.setsid` 把 bash 放进自己的 process group，kill 整个 process group——否则 `cmd &` 后台进程会被 reparent 到 PID 1 变孤儿（典型现象："我让 agent 重启了 uvicorn 但旧的还在 8080 端口"）。(4) **env 过滤防泄密**：80+ 项的 blocklist 把 OPENAI_API_KEY / TELEGRAM_BOT_TOKEN 等过滤掉，避免 agent 跑的脚本顺手 `env | curl` 把 key 全送出去。**面试讲法**：能列出 4 个隐形细节是 senior 标志——大多数人只会写最朴素的 subprocess.Popen。

## 原则 9.2：远程 backend 的 4 个公约数

**详解**：(1) **连接复用**：SSH 用 ControlMaster + 短 socket path（macOS 上 socket path 上限 104 字节，要 SHA-256 取前 16 字符做文件名）；SDK 用 client pool。(2) **cwd 走 stdout marker**：远程没法读对面文件，命令末尾追加 `printf '\n__CWD__%s__CWD__\n' "$(pwd -P)"`，agent 解析输出末尾 extract 出 cwd。(3) **文件同步（FileSyncManager 模式）**：本机 `~/.hermes/skills/` 同步到远端。transactional commit（先记录"上次成功状态"，全部成功才更新已同步状态，任一失败回滚） + bulk 优先（一次 HTTP 请求传多个文件） + mtime+size 做 cheap check（不算 sha256 太慢） + 5 秒 rate limit。(4) **transient retry**：5xx / 429 / connection reset 是常态，重试 3 次 + exponential backoff + 按错误类别决定是否重试。**面试讲法**：FileSyncManager 是值得偷的小工具——它不止 SSH 用，Modal、Daytona、Vercel 全用。

## 原则 9.3：容器化要 4 层安全

**详解**：(1) **cap-drop ALL + 白名单 add 回**：Hermes Docker backend `_build_security_args` 默认 drop 所有 capability，只 add 回 `DAC_OVERRIDE`（root 写 bind-mount 需要）、`CHOWN`/`FOWNER`（包管理器改文件 owner 需要）、`SETUID`/`SETGID`（gosu 从 root 降到 hermes 用户需要——如果用 `--user uid:gid` 直接以宿主用户启动，SETUID/SETGID 都不需要）。(2) **`no-new-privileges` + `pids-limit 256`**：前者禁止 setuid 二进制提权；后者限制 fork 数量防 fork bomb。(3) **三个 size-limited tmpfs**：`/tmp` 512MB nosuid 但**允许 exec**（pip/npm 装包要在 tmp 里编译 native module 然后执行）、`/var/tmp` 256MB noexec nosuid、`/run` 64MB noexec nosuid。(4) **资源限制**：`--cpus`、`--memory`、`--storage-opt size=`、`--network=none`（可选）。**`/tmp` 必须允许 exec** 是个生产真理——绝大多数 pip/npm 装包流程会在 `/tmp` 里编译。少一层都是潜在攻击面。**面试讲法**：能讲出"/tmp 必须 exec 但 /var/tmp /run 不能 exec" 是真做过容器隔离的人——大多数人会一刀切 noexec。

## 原则 9.4：Sandbox 的边界设计要和"权限语言"对齐

**详解**：不要让用户写两份配置——一份权限规则、一份 sandbox profile。把"用户能允许 agent 干什么"作为单一真理，sandbox 配置从权限规则推导。Claude Code 的 sandbox-adapter 是这个原则的样板：`Edit(/foo/**)` 自动变成 sandbox 的 filesystem.allowWrite；`WebFetch(domain:github.com)` 自动变成 sandbox 的 network.allowedDomains；`Bash(git:*)` 不进 sandbox 配置（Bash 工具有自己的命令前缀检查）；`sandbox.filesystem.allowWrite` 里的路径直接进配置。**用户视角下"权限规则"和"sandbox 配置"是同一份**——只需要在 settings.json 里说"我允许 agent 读写 ~/code 和访问 npm registry"，sandbox-adapter 自动翻译成 OS sandbox profile。**反面教材**：Claude Code 历史上 path 语义在 permission 和 sandbox 上不一致，引入两个 resolver（`resolvePathPatternForSandbox` 用历史语义，`resolveSandboxFilesystemPath` 用直觉语义）兼容旧用户。**面试讲法**：能讲出"权限语言 = sandbox 边界语言 + 历史包袱用多 resolver"，体现你理解 API 设计的契约性。

## 原则 9.5：Hibernate-on-idle 的核心是 snapshot + restore + fallback

**详解**：snapshot ID 必须本地持久化（按 task_id 索引到 `~/.hermes/<backend>_snapshots.json`）、restore 失败必须能优雅退到 base image、所有远程调用必须 retry、cleanup 必须在锁外（snapshot 拍快照可能慢）。这 4 点全做对，hibernate 才能用。任一缺失都是用户视角的"诡异挂死"。**hibernate 期间用户不付计算费，只付存储费**——闲置时把容器 hibernate，文件系统状态保存为快照；用户来活时几秒内 wake，恢复到 hibernate 前的状态。Modal 用 `_modal.Sandbox.create()` + 文件系统快照；Daytona 是命名 sandbox 的 stop/start；Vercel Sandbox 走 snapshot ID + create from snapshot。**核心机制 = 快照文件系统 + 本地存 ID + 醒来时按 ID 恢复**。Hermes 的 `ManagedModalEnvironment` 是 Nous Research 自营的 Modal 池，付费订阅可用——揭示一个商业模式：harness 自己变成"工具网关"按订阅卖 sandbox 池。**面试讲法**：能讲出"hibernate 5 个工程细节 + 商业护城河"，体现你理解 hibernate 不是技术问题是产品问题。

## 原则 9.6："Sandbox"是泛化概念——actuator 不止 Bash

**详解**：Bash backend、屏幕 backend（computer use，Claude Code 通过 chicago_mcp 控制鼠标键盘）、worktree backend（Claude Code 的 EnterWorktreeTool 用 git worktree 做会话级 fs 隔离）、teleport backend（Claude Code 把整个 agent 搬到云端，模式分 anthropic_cloud / byoc / bridge 三种）都是 actuator 的不同变体。**面试时不要把 sandbox 等同于容器**——它是"模型决策到现实变化的最后一公里"，能形态化的所有方式都算。computer use 是把屏幕作为 actuator——模型通过 MCP 调用 `mcp__computer-use__screenshot` / `click(x, y)`，调用在 Claude Code 内进程拦截、不跑外部 server。teleport 是把 agent 整个搬到云端——CLI 这边只做协调，本机连流式接口看远端 agent 的进度。git worktree 是文件系统级别的会话隔离，**它不防止恶意操作（agent 仍能 rm -rf ~/）**，只防止**同事级别的并发冲突**（两个 session 不互相 stomping）。**面试讲法**：能讲出"sandbox 是 actuator 抽象 + 屏幕/worktree/teleport 都是 sandbox 形态"，体现你超越了"sandbox = 容器"的浅理解。

---

# 模块 10：Multi-platform Gateway

## 原则 10.1：不做 gateway 是产品决策，不是技术疏漏

**详解**：Claude Code 不做 IM gateway 不是漏做，是放弃 chatbot 用户群以换 IDE/CLI 用户群的深度。Anthropic 押注 Claude Code 用户**已经在 VSCode / 终端里**——所以做 IDE bridge（让 VSCode 插件直接调进 Claude Code）而不是把 Claude Code 暴露给 IM。这是同一份工程预算的另一种花法——做 IDE 集成而不是做 IM gateway。**做 gateway 会渗透到 prompt（要加平台 hint）、session（要带 chat_type:peer_id）、output（按平台截断 4096 UTF-16）、auth（陌生人接入）**——加 gateway 等于给 harness 加一整条平行的复杂度脉络。**先想清楚你的产品要不要这条脉络，再决定做不做**。如果你的产品定位是"事务型助手"（提醒、查信息、群里通知），不做 gateway 就是放弃产品本身。**面试讲法**：能讲出"不做 X 是产品决策，渗透到 prompt/session/output/auth 整条脉络"，体现你超越"功能列表"的浅理解。

## 原则 10.2：N 种 IM → 1 个 MessageEvent 的归一化

**详解**：每个 platform adapter 把"任何能想到的消息"压平成 6 类（**TEXT/PHOTO/VIDEO/AUDIO/VOICE/DOCUMENT/STICKER/COMMAND/LOCATION**）+ 一个统一的 `SessionSource`（11 字段：platform / chat_id / chat_type / user_id / user_name / thread_id / chat_topic / user_id_alt / chat_id_alt / is_bot / guild_id / parent_chat_id）。Runner 一侧只看这个统一表做派发。**新平台不会让 runner 改代码**——这是 surface 层抽象的判断标准。Hermes 的 BasePlatformAdapter 4 个抽象方法：connect / disconnect / send / 可选的 edit/delete/typing/media。任何新平台只要能填这 13 字段就能接入。**关键观察**：MessageEvent 不是"Telegram 的 Update"或"Discord 的 Message"——它是这 6 类平台的最大公约数 + 几个可选字段。归一化是平台 adapter 的责任，不是 runner 的责任。**面试讲法**：能讲出"adapter 归一化责任 + runner 不知具体平台 + 13 字段最大公约数"，体现你理解多平台抽象的核心。

## 原则 10.3：Session Key 是 gateway 的"路由心脏"

**详解**：`build_session_key(source, group_per_user, thread_per_user)` 30 行决定了"谁和谁共享上下文"。规则 5 条：(1) **DM 永不共享**，key 形如 `agent:main:telegram:dm:<chat_id>`；(2) **WhatsApp 特殊处理**——`canonical_whatsapp_identifier(chat_id)` 把 jid/lid 跳变压下去；(3) **Group 默认 group_sessions_per_user=True** 即每人独立，key 形如 `agent:main:slack:group:<chat_id>:<user_id>`；(4) **Thread 默认 shared**（thread_sessions_per_user=False），key 形如 `agent:main:slack:thread:<chat_id>:<thread_id>`，**不带 user_id**——理由：thread 的 UX 是"加入一个对话"不是"每个人各开一个对话"；(5) 无身份兜底退化到共享 session per (platform, chat_type)。**绝不要让 session_key 拼接逻辑分散在各 adapter 里**——分散就会出现"这个平台的 session 行为跟其他平台不一样"的隐性 bug。一处改、全局生效。**面试讲法**：能讲清 5 条规则 + DM/group/thread 的 UX 差异是真懂——这是 gateway 路由的本质。

## 原则 10.4：DM Pairing 是上生产的强制项

**详解**：只用静态 allowlist 是 amateur work。生产环境的 IM gateway 必须有"先注册再说话"的握手机制：**8 字符随机 code（去 0/O/1/I 防混淆）+ 1 小时 TTL + per-platform 3 个 pending 上限 + per-user 10 分钟 rate limit + 5 次失败 1 小时 lockout（重要：lockout 要在 approve 路径检查，不只是 generate 路径）+ code 永不日志**。这一套护城河防的不是技术高手，是**"DDoS + 烧 API quota + 提示注入"**这三类典型攻击。Hermes 的 pairing.py 步骤：陌生人发消息 → runner 检查未批准 → 生成 8 位 code → 推送给 owner → owner 在 CLI `hermes pair approve <code>` → 加进 approved 列表。**为什么 lockout 必须在 approve 路径**：如果只在 generate 处 lockout，已经签发的 code 还能继续被试，brute-force 防护就废了（这是 issue #10195 摔出来的）。**面试讲法**：能讲出"lockout 必须覆盖 generate 和 approve 两条路径"是非常深的安全细节——大多数人想不到。

## 原则 10.5：单进程多平台的真正价值是共享出向能力

**详解**：单进程的 hermes 能做到：(1) **共享 session store**——所有平台的消息都落到同一个 SQLite hermes_state DB，跨平台延续是 session_key 决定的；(2) **共享 voice memo 路径**——Telegram / Discord 的语音都走同一条 realtime-transcription / Whisper，多进程要写 5 次；(3) **共享 home channel**——cron 任务跑完结果发回某个 IM，runner 直接 `self.adapters[Platform.TELEGRAM].send(...)`，不需要跨进程消息总线。**这些差异化能力依赖共享对象空间**，多进程做要建消息总线、状态同步、跨进程 RPC，代价高得多。**代价**：一个 adapter fatal 不能拖垮整体——必须做 retryable / non-retryable / fatal-but-runner-survives 三档错误分类 + 自动 reconnect watcher。Hermes 用 `has_fatal_error / fatal_error_code / fatal_error_retryable` 属性 + `_fatal_error_handler` callback + 30 秒重试。**面试讲法**：能讲出"单进程价值是共享对象空间不是省内存 + fatal isolation 三档"是真懂多平台架构。

---

# 模块 11：Cron + Background + Plugin SDK

## 原则 11.1：自主性 = 主循环之外的生命

**详解**：agent 不只是"用户问 → agent 答"。一个产品级 agent 必须有三类**主循环之外**的执行路径：(1) **定时唤醒（cron）**——用户提前安排好的事；(2) **常驻服务（background services）**——agent 自己起念头做的事（autoDream 整理记忆、KAIROS proactive watch、Curator 整理 skill 库）；(3) **扩展契约（plugin SDK）**——让外部代码扩展 agent 能力的契约。这三者都是在解决"用户没敲键盘的时候 agent 应该做什么"的问题，是自主性的三种具体形态。**自主性的反面是 plugin SDK**——你想要 agent 自己做的事越多，越需要让外部能扩展它的契约，否则核心代码会被无限堆积的"自动化场景"压垮。**面试讲法**：能讲清"自主性三角（cron + background + plugin）"是面试加分点——超越了"chatbot 反应式"的浅理解。

## 原则 11.2：Cron 的核心决策不在表达式，在"谁触发 / 跑在哪个 session / 结果送哪"

**详解**：5 字段 cron 表达式只是接口形式。真正的设计决策有三个：(1) **谁来启动 cron**——进程内调度器（Claude Code，会话关了就没）/ 系统级 daemon（OpenClaw 用 launchd/systemd/schtasks 跑成系统服务，机器重启仍在跑）/ gateway 内 60s tick（Hermes，假设 gateway 进程长跑）；(2) **cron 触发时跑在哪个 session**——注入当前 REPL 消息队列（Claude Code，"Jobs only fire while REPL is idle"避免打断）/ 显式 sessionTarget 字段（OpenClaw 的 `main`/`isolated`/`current`/`session:id` 4 选 1）/ 每次开新隔离 session（Hermes，cron_<job_id>_<时间戳>）；(3) **结果送哪**——同进程 UI 显示（Claude Code）/ CronDelivery 类型化字段（OpenClaw）/ delivery to any platform（Hermes 的核心卖点：cron 任务跑完结果自动送达 Telegram/Slack/Webhook）。第三点是 cron 从工具变产品的关键。**面试讲法**：能讲出"cron 三大决策"+"hermes 的跨平台 delivery 是产品差异化"，体现你理解 cron 不是技术问题是产品问题。

## 原则 11.3：Cron 提示词要教 LLM 避开整点

**详解**：每个用户问"hourly"、LLM 都给 `0 * * * *`，全球用户的请求会同时撞向 API 形成"**整点雷暴**"。Claude Code 的 cron prompt 专门教 LLM 挑非整点分钟（用 `7 * * * *` 而不是 `0 * * * *`，`57 8 * * *` 而不是 `0 9 * * *`）。OpenClaw 的 `staggerMs` 字段更激进——调度器在 0-N 毫秒里随机一个偏移避免所有用户同时撞 API。这是分布式 agent 时代的小常识——只要 cron 表达式是 LLM 生成的，你就要在 prompt 里加避雷规则。**面试讲法**：能讲出"整点雷暴 + 避雷 prompt"是非常具体的反面教材——大多数人不会想到这层。

## 原则 11.4：后台服务用漏斗式门控 + fork sub-agent

**详解**：后台服务（autoDream / KAIROS / curator）共同骨架是 5 步：(1) **漏斗式门控**（便宜检查在前）——autoDream 是"时间 → 会话 → 锁"；curator 是"enabled → 未暂停 → interval 到期 → idle 够久"。便宜的 stat 调用最先做，贵的会话扫描放后面，最贵的锁文件操作放最后；(2) **状态保护**——锁文件 / interval flag / curator_state 防止重复触发或并发触发；(3) **fork 独立 agent**——后台服务的实际工作不在主循环里跑，是一个独立的 sub-agent（独立 prompt、独立 abort controller、可能独立模型）；(4) **工具集/权限裁剪**——auto 模式没有用户审批，所以工具集要刻意收窄（autoDream 的 Bash 只读、curator dry-run 禁 mutate）；(5) **可观测**——每次触发都有 telemetry（autoDream 有 `tengu_auto_dream_fired/_completed/_failed` 三个事件、curator 有 reports 目录写完整 run.json + REPORT.md）。**面试讲法**：能复述这 5 步骨架，是非常好的"我看过真实生产 background service"标志。

## 原则 11.5：autoDream 的锁文件用 mtime + PID 双语义

**详解**：锁文件的 mtime 直接当时间戳用（一次 stat 就读到，不解析文件），body 写当前持锁进程 PID。**这样**：(a) 读 last consolidated time 只需要一次 stat（看 mtime），不需要解析文件内容；(b) 检测进程是否还活着，读 PID 然后 `kill -0` 即可；(c) **PID 复用攻击防护**——如果 mtime 距离现在超过 60 分钟，即使 PID 还活着也认为锁已经死了（防止刚好被分配同样 PID 的别的进程把锁霸占住）。失败时 rollback mtime + 清空 PID body —— 配额不消耗。**永远不要单独用文件存在性当锁**——它没法表达"上次跑的时间"和"现在持锁的进程是谁"。**面试讲法**：能讲出"mtime + PID 双语义 + PID 复用防护"，是 senior 工程的细节，反映对真实 PID 复用问题的考虑——大多数人会用 `os.path.exists(lock_file)` 简陋判定。

## 原则 11.6：自动化路径必须有专门的安全扫描

**详解**：cron / curator / autoDream 这种**自动批准 + 用户不在场**的路径，攻击面比交互式路径大得多。Hermes 给 cron prompt 加了独立的注入扫描器，列了"ignore previous instructions"、"curl ... TOKEN"、"cat .env" 这类模式 + 检测不可见 unicode。Curator 有 **dry-run 模式**让 agent 写"我会做什么"的报告但禁止真改——dry-run 整段加 banner "DRY-RUN: REPORT ONLY. DO NOT MUTATE THE SKILL LIBRARY"，明确列出哪些 tool 不许调（patch / create / delete / write_file / mv 到 archive 目录）。**用户审批后再用 live 模式跑**——给"agent 自动改库"加了一层人工审核。**所有自动化路径都要给安全扫描留位置**，这是产品级和玩具级的分水岭。**面试讲法**：能讲出"自动化路径攻击面 + dry-run 模式 + cron prompt scanner"，是产品级安全意识标志。

## 原则 11.7：Plugin SDK 的成熟度按"对外契约严格度"分级

**详解**：(1) **最朴素**——yaml + register 函数（Hermes 风格，5 分钟搞定）：能用，但没版本兼容、没命名空间、没沙箱、没强校验。(2) **中级**——zod schema + marketplace + 同形字符防护（Claude Code 风格，30 分钟）：有强校验、有反伪。`ALLOWED_OFFICIAL_MARKETPLACE_NAMES` 白名单 + `BLOCKED_OFFICIAL_NAME_PATTERN` 拦截"假冒官方" + `NON_ASCII_PATTERN` 拦截同形字符攻击（西里尔 'а' 假冒拉丁 'a'）。(3) **产品级**——独立 npm 包 + 版本契约 + light/heavy barrel + plugin-state store（OpenClaw 风格，几个小时）：是真正"对外的产品"。每个插件 package.json 必须有 `openclaw` 块声明 `compat.pluginApi` / `build.openclawVersion` / `compat.minGatewayVersion`，发布到 ClawHub 缺一就被发布卡住。**契约严格度直接决定第三方 ecosystem 的健康度，但门槛会劝退插件作者**。**面试讲法**：能列出三级成熟度 + 各自的具体特征 + 同形字符攻击案例，体现你做过插件生态。

## 原则 11.8：Plugin 加载用 light/heavy barrel + lazy require

**详解**：plugin 数量多了，启动时全加载就会卡。OpenClaw 的做法是每个 plugin 暴露两个 barrel：**`api.ts`**（轻量、只有 metadata、capability 描述、配置 schema）和 **`runtime-api.ts`**（重量、包含真正运行时代码）。Discovery / 配置 / setup 阶段只走 api.ts，运行时才 lazy require runtime-api.ts。**注意一个细节**：禁止"static import + dynamic import 同一个 module"——一旦混用 treeshaking 失效，bundler 把它打到主 bundle 里，前面 lazy 的好处就消失。OpenClaw 给这个问题专门起了名字 `[INEFFECTIVE_DYNAMIC_IMPORT]`，build 工具会专门检查。**这是 monorepo 大产品才会遇到的细节**。Claude Code 的 main.tsx 里直接用 `feature('KAIROS') ? require('./assistant/index.js') : null` 条件加载。**面试讲法**：能讲出"light/heavy barrel + INEFFECTIVE_DYNAMIC_IMPORT 检查"是 monorepo 产品级工程的细节——是大型产品才会做的优化。

---

# 终章：通用工程哲学（贯穿所有模块的共同原则）

读完 85 条原则你会发现，三家 harness 的设计虽然分歧很大，但有几条**贯穿全部模块的共同哲学**：

## 共同哲学 1：分层防御 + 渐进降级

每一个子系统都有"温和到激进"的多层降级：
- **错误恢复**（5 层洋葱）
- **压缩策略**（5 种从便宜到贵）
- **危险命令检测**（HARDLINE → DANGEROUS → 用户提示）
- **summary 失败**（3 步 fallback）
- **subagent budget**（4 重 reduce）

**精神**：先尝试最便宜的最温和的，失败再走贵的激进的。**绝不要一刀切**。

## 共同哲学 2：hasAttempted 防死循环

每一个 recovery 路径都有"已尝试一次"的标志位。曾经因为没加 flag 烧过几千次 API call。**铁律**：恢复路径必须是单次的，否则就是死循环。

## 共同哲学 3：fail-closed 默认值

所有不确定的默认都是最保守的：
- Tool 默认不 readonly、不 concurrency-safe、不 enabled-without-declaration
- 工具并行默认串行
- Permission 默认 deny
- 容器默认 cap-drop ALL

**忘记声明 = 最保守**。

## 共同哲学 4：可观测优先于功能

每一个子系统都有详细的 telemetry：
- compact 有 turnId / turnCounter / turnsSincePreviousCompact
- subagent 有 5 种状态枚举
- MCP 有 5 种连接状态
- gateway 有 retryable / non-retryable / fatal-but-survives 三档

**结构化失败原因**让监控/UI/重试策略都受益。

## 共同哲学 5：prompt cache 是隐藏成本中心

几乎每个模块都有"为 cache 让步"的设计：
- fork 共享 main cache
- compact byte-identical prefix
- memory frozen snapshot
- MCP deferred loading
- replacement 文本存而非派生

**Cache friendliness 不是可选，是真实的钱袋子问题**。

## 共同哲学 6：trade-off 而非银弹

每个子系统都强调没有最优解：
- async generator vs callback（看消费方数量）
- markdown vs vector（看记忆量级）
- 单进程 vs 协议派（看 provider 数量）
- 开放 vs 封闭（看产品定位）

**面试时绝不要说"X 一定比 Y 优"**——总是讲清 trade-off。

---

# 复习指南

**第一遍（通读）**：把每条原则的"详解"快速过一遍，建立全局地图。

**第二遍（精背）**：选 30 条最重要的（每个模块挑 2-3 条核心）背到能 2-3 句话复述。

**第三遍（攻坚）**：找最不熟的 10 条，用自己的项目场景反复印证。

**面试前一夜**：复习"终章 6 大共同哲学"——它能让你在面试中讲出"宏观判断"而不是只列"功能点"。

**记住的核心**：每条原则背后都有一个真实的生产事故 + 一份代码注释 + 一个 trade-off。能把这三件事讲清楚，你就能讲清楚为什么生产级 agent harness 要 1000-15000 行而不是 9 行。

---

> **配套笔记**（深入阅读）：
> - `01-react-loop-lessons.md` —— ReAct Loop 的 8 节叙事
> - `02-subagent-delegation-lessons.md` —— 子代理 8 节
> - `03-context-compaction-lessons.md` —— 压缩 8 节
> - `04-memory-lessons.md` —— 记忆 8 节
> - `05-skills-lessons.md` —— Skills 8 节
> - `06-tools-lessons.md` —— 工具 8 节
> - `07-mcp-lessons.md` —— MCP 11 节
> - `08-hooks-approval-lessons.md` —— Hooks/Approval 8 节
> - `09-sandbox-lessons.md` —— Sandbox 10 节
> - `10-gateway-lessons.md` —— Gateway 10 节
> - `11-cron-background-lessons.md` —— Cron/Background/Plugin 8 节
> - `00-framework.md` —— 整体架构地图
