# 模块 2 教学版：子代理 / 任务委托一节一节讲

> 这是 ReAct Loop 之后的第二个深下钻模块。
> - **本文风格**：叙事化、可背诵、按节推进
> - **回答的核心问题**：当 agent 觉得"这个事我不该亲自干"时，发生了什么？

---

# 第 1 节：为什么需要子代理？从"一个万能 agent"的局限讲起

**核心问题：为什么不让一个 agent 把所有事做完？让它有所有工具，开个长上下文，慢慢做不就行了？**

朴素直觉是对的——大多数任务确实不需要子代理。但当任务变复杂，单 agent 会撞到三堵墙，**这三堵墙正是子代理存在的全部理由**。

**第一堵墙：上下文污染。** 假设用户问"这个 PR 能 ship 吗"。要回答必须做：(1) 看 git diff，(2) 看 CI 状态，(3) 检查测试覆盖率，(4) 翻 lint 报告，(5) 查 GrowthBook gate 配置。这五件事每件都会往上下文里塞几千 token 的 raw 输出，但用户最后只想要一个判断结论。**这些中间噪声留在 agent 的脑子里，会拖慢之后所有的决策**——后续每一轮 LLM 调用都要把这堆 git diff 重新编码进 prompt cache，付钱、占带宽、稀释注意力。

子代理是对这堵墙的回答：**让另一个 agent 去看那五件事，回来只交一份 200 字的结论给我，中间过程不进我的上下文**。

**第二堵墙：并行性。** 同样是上面那个 PR 检查，5 件事如果完全独立，串行做要等 5 轮 LLM；并行做只要等最慢的那轮。但单个 agent 的 ReAct loop 是顺序的——它一次只想一件事。要并行就必须有"另一个执行体"。

**第三堵墙：能力隔离与权限收缩。** 父 agent 可能配了一堆危险工具（删文件、推 git、改数据库）。但你想让某个具体子任务"只能读不能写"——比如让一个 reviewer agent 看代码，绝不能让它误改文件。**子代理是天然的权限边界**：派出去时声明"你只有 read_file、grep、search"，root 都给不了它别的。

把这三堵墙翻译成软件工程的标准答案：

> 子代理 = 进程隔离 + 上下文隔离 + 权限隔离 + 异步执行

**这个等式套进真实 harness 之后会发生有意思的事**：三家厂商各自抓重了等式里的不同项。Claude Code 抓的是"进程隔离 + 异步执行 + 父子协作"，做出了 6 种 task 类型 + coordinator/worker 模式。OpenClaw 抓的是"权限隔离 + 跨 session 路由"，做出了一个能跨 channel/protocol 的 spawn 系统。Hermes 抓的是"上下文隔离 + 并行性 + 安全保守"，做出了一个 2600 行单文件的 delegate_tool。

后面 4 节我们看每家怎么填这个等式。

---

# 第 2 节：Claude Code 的子代理体系——最完整、最分层

第 1 节我们说子代理是三种隔离的组合。**Claude Code 的特点是把"派子代理"和"管子代理"做成了完整产品级体系**——它有 6 种 task 类型、3 套并存的派出模式（task tool、coordinator、ultraplan）、6 个配套工具（TaskCreate、TaskGet、TaskList、TaskOutput、TaskStop、TaskUpdate），还有一个完整的"父和子怎么沟通"的协议。

这一节我会按"派出方式 → 隔离类型 → 通信协议 → 失败恢复"四个维度讲它。

## 派出方式之一：Agent tool（最常用，也最聪明）

最朴素的派子代理的方式就是一个工具叫 Agent。模型 tool_call("Agent", {description, prompt, subagent_type, run_in_background})，harness 收到后启动一个新的 agent 实例，跑 ReAct loop，结束后把最终消息回给父 agent。

但 Claude Code 的 Agent tool 内部其实有 **5 条不同的执行路径**，由参数组合决定走哪条：

1. **同步子代理（默认）**：父 agent 阻塞等待子 agent 跑完，结果 inline 回到当前 tool_result。这是 Anthropic API 最自然的形态——一个 tool_call 对应一个 tool_result。
2. **异步背景子代理**（`run_in_background=true`）：父 agent 立刻拿到 `status: 'async_launched'` + 一个 agentId，**继续干自己的活**。子代理跑完后，结果**作为一条 user-role message 注入到父 agent 的下一个 turn**——格式是 `<task-notification>` XML。
3. **In-process teammate**（`team_name` + `name` 都给）：把子代理当成"同事"而非"短工"，**它持续存在，可以被 SendMessage 工具寻址、来回对话**。这种 teammate 跑在同一个 Node.js 进程里，用 AsyncLocalStorage 隔离身份。
4. **Tmux teammate**（`team_name` + `is_splitpane`）：teammate 跑在另一个真实的 tmux pane 里，**用户能直接看到子代理的终端**。这是个非常聪明的设计——它把"agent 的可观测性"外包给了 tmux，避免在主 UI 里渲染嵌套对话。
5. **Remote isolated**（`isolation: 'remote'`）：子代理被 teleport 到 Anthropic 的 CCR（远程容器）里跑，主进程只剩一个轮询器。这种是为长任务、需要全新 sandbox 的场景准备的——比如让一个子代理花 30 分钟做大重构。

**这 5 条路径的关键洞察**：harness 不去改 Agent tool 的 schema，而是在 **call() 方法里根据参数组合分流**。模型只看到一个工具名，但实际行为有 5 种。这避免了模型在 tool 选择阶段做太多 judgement——选哪条路径由 harness 决定。

## 派出方式之二：Fork yourself（Claude Code 最独特的发明）

第二条派出方式是 fork——**一个比子代理还激进的概念**。普通子代理拿到一个全新的上下文（除了 prompt 没别的），fork 是**继承父 agent 的所有 conversation history、所有 system prompt、所有 messages**。

为什么需要这个？看个真实场景：父 agent 已经研究了一个 bug 30 分钟、读了 8 个文件、跑了 5 个测试。现在它觉得"我下一步要修这个 bug 但中间有个独立的小研究问题——我要不要也顺便看下登录路径有没有同样的问题"。

如果开普通子代理：要把 30 分钟攒的全部上下文用一两段话压缩进 prompt 转交给它，**这一压缩就丢信息**。

Fork 的解法：**子代理直接拿你这 30 分钟的所有 history**，加一句指令"现在你去看登录路径"。它的 LLM API 调用 prefix 和你完全一样——**这意味着 prompt cache 可以共享**。父代理在跑的同时，fork 不需要重新付那 30 分钟的 input token 钱，只付 cache hit 的折扣价。

这里有个关键的工程细节，**面试讲到 fork 时一定要提**：fork 子代理的 conversation prefix **必须 byte-identical** 才能命中 cache。所以 Claude Code 做了一件事——所有 fork 子代理共享一份**占位 tool_result**（"Fork started — processing in background"），只有最后那个 directive text 不一样。这样 N 个并行 fork 在 prompt cache 上看起来全是同一个前缀，每个 fork 的 incremental cost 极低。

Fork 还有一段非常重要的 prompt 工程，是它给子代理注入的强制规则。我引用一段：

> "STOP. READ THIS FIRST. You are a forked worker process. You are NOT the main agent.
> 1. Your system prompt says 'default to forking.' IGNORE IT — that's for the parent. You ARE the fork. Do NOT spawn sub-agents; execute directly.
> 2. Do NOT converse, ask questions, or suggest next steps
> 3. Do NOT editorialize or add meta-commentary
> ...
> Your response MUST begin with 'Scope:'. No preamble, no thinking-out-loud."

**这一整段 prompt 的精神是"防止子代理变成一个伪父代理"**——因为它继承了父的 system prompt，原本就被训练成"会反思、会和用户聊天、会建议下一步"。fork 必须明确告诉它"你不是那个角色了"。

> **要背的话**：fork 是 prompt cache 优化驱动的子代理形态。本质是"继承上下文 + 改 directive + 共享 cache"。代价是要写防变身 prompt。

## 派出方式之三：Coordinator + Worker（多 agent 编排）

第三种是 coordinator 模式——**整个会话被切换成"主代理只协调、不动手"**。当 `CLAUDE_CODE_COORDINATOR_MODE` 环境变量打开时，主 agent 拿到一份特殊 system prompt，被要求只调度、不实施。它的"每个回合"基本就是：派几个 worker 去做事，等 `<task-notification>` 回来，综合结果，再派下一批。

这种模式针对的场景是**复杂多文件改动**——一个人做容易迷失，几个人分工干清楚。Coordinator 的 system prompt 里写得很细：

- "Workers can't see your conversation. Every prompt must be self-contained."
- "Never write 'based on your findings' — synthesize the findings yourself, then write a spec."
- "After workers report research findings, you must understand them before directing follow-up work."
- "Continue workers (via SendMessage) when context overlap is high; spawn fresh when context overlap is low."

**这里有一句话我希望你重点记住**："**Never delegate understanding**. Don't write 'based on your findings, fix the bug.' Those phrases push synthesis onto the agent instead of doing it yourself. Write prompts that prove you understood: include file paths, line numbers, what specifically to change."

这句话在面试时讲多 agent 系统是绝对加分。它戳穿了一个常见反模式——人们以为"派个子代理，让它自己看着办"是优雅的，**实际上把综合判断的责任也丢给子代理就是责任偷懒，质量必然下降**。Coordinator 的核心义务是"**自己负责综合，子代理只负责取数据和打杂**"。

## 隔离与共享——子代理拿到什么、又拿不到什么

子代理派出去之后，它的运行时跟父 agent 是什么关系？Claude Code 在这里做了**5 个维度的精细控制**：

**1. AbortController 是否共享**：同步子代理用父的 abort signal——用户 Ctrl+C 主进程，子代理也跟着死。**异步子代理拿独立的 abort controller**——这意味着用户中断主线程，背景任务不死，必须显式 `chat:killAgents` 才停。**这个设计有真实场景：用户在主线程问别的问题时，不想把背景研究任务弄死**。

**2. AppState 是否共享**：sync agent 共享父的 `setAppState`，子代理调 TodoWrite、注册 hooks、跑后台 bash 都直接写到根 store。async agent **完全隔离**——子代理的 todos 不污染父的 todos 列表，但仍通过一条特殊通道 `setAppStateForTasks` 注册任务可见性。

**3. File state cache（已读文件缓存）**：fork 子代理 clone 父的整个 file cache（同上下文嘛）；普通子代理拿一个空的全新 cache（避免污染）。**这里有个特别好的细节**：cache 的清理是在子代理 finally 块里调用 `agentToolUseContext.readFileState.clear()`——确保子代理的内存最终被释放。

**4. MCP servers**：子代理可以**额外**声明自己需要的 MCP server（在 frontmatter 里），harness 在派出时把"父的 MCP clients + 子声明的 MCP clients"合并给它，**子代理结束时只 cleanup 自己新建的 client**，不动父的。这是一个非常成熟的"叠加式" capability 模型。

**5. Permission mode**：子代理可以声明自己的 permission mode（plan / acceptEdits / bypassPermissions / bubble）。**bubble 模式特别巧**——子代理跑异步，但它的 permission prompt 会"冒泡"到父代理的终端让用户决定。这避免了"我是 background 我没有 UI 所以默认拒绝"的死板逻辑。

**6. CLAUDE.md（项目记忆）**：read-only 子代理（如 Explore、Plan）的 system prompt 里**故意去掉 CLAUDE.md**——理由很有意思：这俩 agent 只搜索不动手，CLAUDE.md 里那些"commit、PR、lint 规则"它们用不到。注释里写了具体数字："Saves ~5-15 Gtok/week across 34M+ Explore spawns."——**fleet-wide 优化的真实账单**。

## 父子通信：`<task-notification>` 协议

异步子代理跑完之后，结果怎么交给父代理？这里 Claude Code 用了一个**纯 prompt 工程的解法**——它把子代理的结果**伪装成一条 user-role message**，包在 `<task-notification>` XML 里：

```
<task-notification>
<task-id>agent-a1b</task-id>
<status>completed</status>
<summary>Agent "Investigate auth bug" completed</summary>
<result>Found null pointer in src/auth/validate.ts:42...</result>
<usage>
  <total_tokens>N</total_tokens>
  <tool_uses>N</tool_uses>
</usage>
</task-notification>
```

父代理看到这种 user message 时，coordinator system prompt 已经教过它了：**这看起来是 user 但其实是 task notification，不要回复用户、不要 thank、把它当数据用**。

**这个解法看起来 hacky 但实际上极优雅**——它没改 LLM API、没造新的 message type、不需要 model 端配合。同一份 message 在 wire format 上就是普通 user message，能塞进任何标准对话格式。代价是 prompt 复杂度——coordinator 必须有一段教模型识别这种 message 的规则。

**还有一个相关设计要说**：父代理派子代理时，prompt 里特意写了"**Don't peek**——任务结果有 output_file 路径，不要 Read 或 tail 它"。理由是子代理的 tool 噪声会污染父代理的 context，**peek 就破坏了 fork 的全部价值**。这条规则之所以重要，是因为你给了模型一个 path，它的本能就是去读——必须用 prompt 强行压住。

## 失败恢复——5 种状态、5 种处理

子代理跑挂了怎么办？Claude Code 把 task 状态枚举成 5 种：completed、failed、killed、aborted、pending。每种对应不同 notification：

- **completed**：正常结束，result 字段有内容。
- **failed**：throw 出来的错，error 字段有内容，summary 是 "failed: {error}"。
- **killed**：用户主动 stop（TaskStop tool 或 Ctrl+C），summary 是 "was stopped"，**部分结果仍会被 extractPartialResult() 抽出来塞进 finalMessage**——因为子代理可能已经做了 80% 的活，丢了可惜。
- **aborted**：内部信号取消（很少见）。
- **pending**：还没开始（在队列里）。

**有一个细节非常体现工程深度**：transition status 必须在 worktree cleanup **之前**做。注释里写："Mark task completed FIRST so TaskOutput(block=true) unblocks immediately. cleanupWorktreeIfNeeded can hang — they must not gate the status transition."

翻译：worktree 清理可能卡几秒（git 慢），但用户那边可能在等 TaskOutput 解锁。如果先清理后改状态，用户会看到"任务卡住"。**先翻状态再清理**。这就是 production 工程的精微之处。

## 第 2 节小结

Claude Code 的子代理一句话哲学：**最分层的"子代理 = 工具"模型**。

3 个最值得记的：
1. **5 条 Agent tool 路径 + fork yourself + coordinator mode**——同一个工具内部有 5 种行为
2. **fork 的关键是 byte-identical prefix 共享 prompt cache**，外加防变身 prompt
3. **`<task-notification>` 是纯 prompt 工程实现的父子异步通信**，不需要 LLM API 端配合

---

# 第 3 节：OpenClaw 的子代理体系——sessions_spawn 和跨协议路由

第 2 节看到 Claude Code 把所有子代理都当作"在我这台机器上跑"。**OpenClaw 完全相反**——它的子代理可能跑在不同 channel、不同 sandbox、甚至完全不同的 ACP harness 里。它的目标是"统一的 spawn 入口，路由到任何后端"。

## 核心抽象：sessions_spawn 和 4 种 runtime

OpenClaw 把子代理派出去叫 `sessions_spawn`，它接受一个 runtime 参数，**4 个值**：

- **subagent**：OpenClaw 自己的子代理，本进程内一个新 agent loop。
- **acp**：派给一个 ACP（Agent Communication Protocol）harness——比如 codex、claude、droid、gemini、opencode。**这意味着 OpenClaw 可以把一个子任务交给完全不同公司、用完全不同协议的另一个 agent harness 去执行**。
- **cli**：子代理是一个 CLI 进程（exec 出去）。
- **cron**：cron 调度的远期任务。

**这个设计的灵魂在于第二个**——`runtime: 'acp'`。它意味着：你的父 agent 可以是 OpenClaw，但子代理是 codex；或者父是 claudecode，子是 gemini。OpenClaw 的 spawn 系统不假设子代理跟自己是同一种程序。

为什么这么设计？因为 OpenClaw 是一个长期产品，要支持**异构 agent 生态**。它的核心 AGENTS.md 第一条写"core stays extension-agnostic"——核心绝不能写死任何一种 runtime。`sessions_spawn` 把"派出去"和"派给谁"完全解耦：core 只负责调度、状态、计费，runtime 是插件。

## Spawn 上的层层闸门

`spawnAcpDirect` 函数走完一次 spawn 要经过的检查列表非常长，我数了下大概 **9 个 gate**：

1. **ACP policy gate**：当前 OpenClaw 配置允不允许用 ACP。
2. **Runtime policy gate**：sandbox session 不许 spawn ACP（因为 ACP 跑在 host 上）。
3. **Spawn mode gate**：mode='session' 时必须有 thread binding（要把 session 绑到 channel thread）。
4. **Target agent gate**：目标 agentId 必须存在 + 必须是合法的 ACP runtime。
5. **Agent-specific policy gate**：被禁止的 agentId 直接拒绝。
6. **Subagent envelope gate**：父 session 的 subagent 配置允不允许它再 spawn。
7. **Depth gate**：当前递归深度已经到 max（默认 3）了？拒绝。
8. **Concurrent children gate**：父已经有 N 个活着的子代理（默认 5）？拒绝。
9. **Resume authorization gate**：如果 resume 的话，被 resume 的 session 必须是这个 requester 创建的——**防止跨用户偷 session**。

这 9 个 gate 看起来繁琐，但每一个都解决一个真实问题。**特别要讲的是第 6 个 subagent envelope gate**——它体现了 OpenClaw 对"子代理是什么"的细颗粒度建模。一个 session 的 capability 包含：

- `spawnDepth`：自己在 spawn 树里的深度。
- `subagentRole`：是 orchestrator（可以再 spawn）还是 leaf（不能 spawn）。
- `subagentControlScope`：控制范围是 children（能管自己孩子）还是 none（不能）。

这三个字段加起来定义了一个子代理的"capability envelope"——它能做什么、不能做什么、能往下委托多深。**面试时如果讲到子代理权限模型，OpenClaw 这套是教科书级的**。

## 跨 channel 路由：spawn 的最难部分

OpenClaw 子代理最难处理的一段是**结果该送回到哪个 channel/thread**。父 agent 可能是从 Telegram 触发的，也可能是 Discord 触发的，也可能是 Slack。子代理跑完后结果如果直接 println 到 stdout，用户根本看不到。

OpenClaw 的解法是**"requester origin" 跟着 spawn 一路传递**。当 user message 进入 OpenClaw 时，gateway 记下 `(channel, accountId, to, threadId, groupSpace, memberRoleIds)`——这是这次请求的 origin。Spawn 子代理时，origin 进入 task record。子代理跑完后，结果通过 `deliveryContext` 路由回 origin。

中间还有一些精妙的子情况：

- **Thread binding**：mode='session' 的子代理必须绑定到一个 channel thread。这样后续在这个 thread 里说话直接进入这个 ACP session，不需要每次重新 spawn。
- **Inline delivery vs background**：mode='session' 的 spawn 把 bootstrap 输出直接送到 thread；mode='run' 的不送，让父代理收到后自己决定。
- **Stream to parent**：可选 `streamTo: 'parent'`——子代理的中间事件实时流到父代理的 transcript。
- **Heartbeat relay**：父代理 idle 等子代理时，子代理的 heartbeat 通过 relay 送到父的 channel，让用户看到"还在干"。

这些处理全部围绕一个目标：**让"子代理派出去后用户怎么感知到进度"在不同 channel 上都自然**。Telegram 用户得在 thread 里看进度，Discord 用户在 forum 里看，Slack 用户在 thread 里看。

## 任务系统：runtime + status + delivery 三层状态机

OpenClaw 把"子代理任务"抽象成 `TaskRecord`，里面有三个独立的状态字段：

- **status**：`queued / running / succeeded / failed / timed_out / cancelled / lost`（7 种）
- **runtime**：`subagent / acp / cli / cron`（4 种）
- **deliveryStatus**：`pending / delivered / session_queued / failed / parent_missing / not_applicable`（6 种）

**为什么把 status 和 deliveryStatus 拆开**？因为"任务是否完成"和"通知是否送达"是两个独立维度。一个 task 可以 status=succeeded 但 deliveryStatus=session_queued——任务做完了，但父 session 还没空收消息（也许它正在另一段对话里）。第二个 task 可以 status=succeeded 但 deliveryStatus=parent_missing——做完了但父 session 已经退出了，**结果归档到磁盘上等下次父 session 复活时再 deliver**。

**这个三状态机模型是 OpenClaw 子代理系统最值得偷的设计**。多数 harness 把这俩混成一个字段，结果发生"父代理掉线导致子代理没法 mark complete"这种 bug。OpenClaw 把它们分开，每一种组合都有明确语义。

## Cleanup 在错误路径上的纪律

OpenClaw 的 cleanup 写得非常严谨。`spawnAcpDirect` 的 try/catch 块里有 9 个不同失败点，**每一个都对应不同的 cleanup 子集**：

- spawn 失败但 session 还没创建 → 不删 session、不删 transcript
- spawn 失败且 session 已创建 → 删 session、删 transcript
- spawn 成功但 thread binding 失败 → 删 session、删 transcript、释放 binding
- agent dispatch 失败 → 删 session、删 transcript、disposeparentRelay
- ……

每条路径都明确："这步失败，已经创建的资源是哪些"。这是真实生产中处理 spawn 复杂度的样子——**不是写一段大 try/catch 兜底，而是每个失败点都精确知道当前已分配了哪些资源、要 cleanup 哪些**。

## 第 3 节小结

OpenClaw 的子代理一句话哲学：**协议派 + 跨运行时 spawn**。

3 个最值得记的：
1. **runtime 是参数化的**——同一个 sessions_spawn 入口可以派出 OpenClaw 子代理、ACP harness、CLI、cron
2. **status / runtime / deliveryStatus 三层独立状态机**——任务完成和通知送达是不同维度
3. **subagent capability envelope**（depth + role + controlScope）——子代理权限是建模出来的、不是硬编码的

---

# 第 4 节：Hermes 的子代理体系——保守的安全模型 + 完整的 TUI 可观测

第 3 节看完了 OpenClaw 的协议派。**Hermes 走的是第三条路**：用 Python ThreadPoolExecutor，把所有子代理都跑在父进程的工作线程里，不追求隔离的物理性，但极度强调**安全保守**和**实时可视化**。

## 核心：delegate_task 工具与 4 重 black-listing

Hermes 派子代理只有一个入口工具叫 `delegate_task`。它接受 goal/context/toolsets/tasks（batch）。听起来简单，但内部做了 4 重严密的能力收缩：

**第 1 重：硬编码黑名单**。子代理永远不能拿到这 5 个工具：

- `delegate_task`（不许递归 delegate）
- `clarify`（不许问用户）
- `memory`（不许写共享 MEMORY.md）
- `send_message`（不许跨平台外发消息）
- `execute_code`（不许写脚本，必须一步一步推理）

**这 5 个工具被屏蔽的精神**是"让子代理变成一个聚焦的、无副作用的执行单元"。它做完事报告、不留下任何全局状态变更。

**第 2 重：toolset 交集**。父代理有什么 toolset、子代理才能要什么 toolset。子代理 request 的 toolsets 跟父代理的实际 enabled_toolsets 做集合交集，**子代理永远不能拥有父代理没有的工具**。

**第 3 重：MCP 继承策略**。MCP toolsets 默认从父代理继承（用户配的 MCP server，子代理也用得上），但可关。这是一个 sane default：用户配过的远程能力子代理用得着，但用户能 opt-out。

**第 4 重：默认 leaf 角色**。子代理默认是 leaf，**不能再 spawn**。要让子代理变 orchestrator 必须显式传 `role='orchestrator'`，且**全局 max_spawn_depth 也必须允许**（默认 1，最大 3）。这意味着开箱即用的 Hermes 是"扁平 spawn 树"——根能 spawn 子，子不能 spawn 孙。这个保守默认避免了一类经典 bug：模型 looking 模式炸开成无限递归 spawn。

> **这一节最值得偷的设计**：把"子代理能做什么"用 4 重独立的 reduce 层叠加（黑名单 ∩ 父能力 ∩ MCP 策略 ∩ 角色限制）。每一重都有独立的关闭开关，方便 debug。

## 共享但独立的 IterationBudget

Hermes 用 IterationBudget 做 cost cap。父代理默认 max_iterations=90，每个子代理默认 50。**关键设计**：父和子的 budget 是**独立的实例**——父的 90 不和子的 50 共享，子代理 spawn 后**仍能跑 50 轮**，即使父代理已经用了 89 轮。

这意味着父代理派 3 个并行子代理时，理论上总迭代量可以达到 90 + 3 × 50 = 240 轮。**用户控制每子代理的 cap**，不是一个全局 cap。

为什么这样？**因为 Hermes 假设 budget 用来防失控、不是 cost cap**。一个 task 总共要花多少轮，提前估算很难——但"每个 agent 不能超过 N 轮"是清晰的边界。父子独立 budget 也避免了一个 bug：**父代理快用完时，子代理仍能完整工作**，不会被父的预算紧张拖死。

注意有个 nuance：**execute_code 这种 meta-tool 调用会被 refund**，不消耗预算。理由是 execute_code 不是 agent 的"决策一轮"——它是 agent 的一次"批量动作"。这个细节体现了 Hermes 对真实使用模式的体察。

## ThreadPoolExecutor 模型与并行控制

子代理在 Hermes 里的物理形态是 **ThreadPoolExecutor 里的 worker thread**。当父代理调 delegate_task(tasks=[...3 tasks...])，harness：

1. 在主线程上构造 3 个 child AIAgent 对象（thread-safe construction）。
2. 把每个 child 提交给 `ThreadPoolExecutor(max_workers=max_concurrent_children)`。
3. 主线程进入 polling 循环，每 0.5 秒检查 futures。

**为什么不用 process？为什么不用 asyncio？** Python 的现实约束：subprocess 起来慢、GIL 不影响 IO-bound 工作（agent 大部分时间等 LLM 网络）、threading 跟现有的 sync code 兼容好。**Hermes 选了 thread 是务实选择**，不是因为它最优雅。

**并发数限制**：`delegation.max_concurrent_children` 默认 3。配置 > 10 时会打 warning（"each child consumes API tokens independently. High values multiply cost linearly"）——很贴心的成本提示。

**相互通信？没有。** Hermes 的子代理之间彼此不知道对方存在，全部并行做完后父代理拿到 results 数组。这跟 Claude Code 的 SendMessage（teammates 互相对话）形成鲜明对比——Hermes 的子代理是**真正的"短工"**，做完即逝。

## 子代理在主线程的 ThreadPool 死锁陷阱

Hermes 处理了一个非常隐蔽但致命的 bug：**子代理跑在 worker thread 里，但 CLI 的交互式 approval callback 是存在 main thread 的 threading.local() 里**——worker thread 看不到。

这意味着：子代理跑了一个危险命令（比如 `rm -rf`），需要用户授权。它调 `prompt_dangerous_approval()`。但 callback 取 None，fall back 到 `input()`——**input() 在 worker thread 调用时会去抢 stdin，但 stdin 已经被父代理的 prompt_toolkit TUI 占住了，于是死锁**。父代理 UI freeze，子代理永远等不到输入。

Hermes 的解决方案：在 ThreadPoolExecutor 创建时通过 `initializer=` 给每个 worker thread 装一个**非交互式 callback**——默认是 `_subagent_auto_deny`（直接拒绝，子代理收到 'deny' 字符串后能正常处理），可选配置 `subagent_auto_approve: true` 切换成 `_subagent_auto_approve`（YOLO 模式给 cron/batch 用）。

**这个 bug 和它的修复是个非常好的面试故事**。它体现了"agent 在多线程里跑时，TLS 不传 + stdin 抢占 = 死锁"这种隐藏陷阱。修复也很优雅——不靠 callback 传递，靠 ThreadPoolExecutor 的 initializer 给每个 worker 强行装一份 callback。

## Heartbeat 与 stale 检测

Hermes 有个非常细致的 heartbeat 机制，专门处理"子代理跑得很久"的 case。每 30 秒：

- 子代理的 activity tracker 状态被读出来（current_tool、api_call_count）
- 如果有进展（iteration 涨了 / tool 变了）→ 重置 stale counter
- 如果没进展，stale counter +1
- **idle 状态**（current_tool=None）累计 15 个 cycle（450s）→ stale，停止 heartbeat（让 gateway timeout 自然 fire）
- **in-tool 状态**（current_tool 还设着）累计 40 个 cycle（1200s）→ stale

**为什么 idle 和 in-tool 用不同阈值**？因为 in-tool 状态可能是合法的长时间操作（一个 web fetch、一个大文件读、一个 terminal 命令）；idle 状态是 LLM API 卡住或者 agent 真的什么都不做。**两种 stale 的真实概率不同，应当用不同 threshold 处理**。

这个设计的精神：**stale 检测必须语义化，不能一刀切**。一个跑 20 分钟的 grep 不是 bug，一个 20 分钟没动的 idle 子代理是 bug。

## 实时 TUI 可观测性

Hermes 子代理最有特色的部分是 TUI 集成。每个子代理生成一个稳定的 `subagent_id`（格式 `sa-<index>-<8 char uuid>`），这个 id 在所有事件里穿针引线：spawn_requested、tool_started、thinking、progress、tool_completed、subagent.complete。

TUI 收到这些事件能：

- 重建实时 spawn 树（`/agents` 命令打开 overlay）
- 按 subagent_id kill 单个子代理（`subagent.interrupt(sid)` RPC）
- 全局 pause spawn（`set_spawn_paused(True)`，不影响活的子代理，只阻止新 spawn）
- 看每个子代理实时的 token 数、API call 数、当前工具、最近 12 条 tool result preview

**这一整套是为人盯着 batch 跑的场景设计的**——典型场景：用户给 10 个 task batch delegate，开 TUI 看 10 个并行子代理的实时进度。每行一个 spinner、emoji、当前工具名、累计耗时。这种 UX 在 CLI agent harness 里非常少见——很多 harness 只让你看到"子代理在跑"然后就 silent 等结束。Hermes 的 TUI 是产品级体验。

## 文件状态协调（cross-agent file-state reminder）

**这个设计是 Hermes 的隐藏宝石**。父代理在 spawn 子代理之前会拍一个 snapshot：父代理已经 read 过哪些文件。子代理跑完后，harness 检查：**这次子代理（或它的 nested children）写过的文件里，有没有跟父代理之前 read 过的重叠**？

如果有，就在子代理的返回 summary 里**自动注入一条 reminder**：

> "[NOTE: subagent modified files the parent previously read — re-read before editing: src/auth/validate.ts, src/auth/types.ts, ...]"

为什么需要这个？因为 LLM 有 stale cache 问题——如果父代理之前读过 validate.ts 那现在它脑子里的内容是旧的。子代理刚改完 validate.ts 后，父代理如果直接 patch 旧内容会出大问题。这条 reminder 强迫父代理在 patch 之前 re-read。

**这是一个非常深刻的工程洞察**：multi-agent 的最大风险不是网络 / 进程边界，而是**信息一致性边界**。两个 agent 改同一份文件状态会导致一个看到的是旧版本。Hermes 通过 file_state 模块跟踪所有 agent 的 read/write，自动检测并通过 prompt 提醒。

## 第 4 节小结

Hermes 的子代理一句话哲学：**保守 + 实时 + 文件一致性**。

3 个最值得记的：
1. **4 重黑名单**（硬黑名单 ∩ 父能力 ∩ MCP 策略 ∩ 默认 leaf）——能力收缩用层叠 reduce
2. **TLS callback 死锁修复 via ThreadPoolExecutor initializer**——多线程 agent 的隐藏陷阱
3. **cross-agent file-state reminder**——子代理改了父代理读过的文件时自动提醒

---

# 第 5 节：三种哲学的本质对比

我们看完三家了，现在做对比。

## 一句话哲学

- **Claude Code 是"分层多形态派"**：6 种 task 类型 + fork + coordinator，把"派子代理"做成完整产品。
- **OpenClaw 是"协议路由派"**：一个 spawn 入口，runtime 是参数，子代理可能是 OpenClaw / ACP harness / CLI / cron。
- **Hermes 是"保守隔离派"**：thread-based 单进程并行，4 重能力收缩，强调 file 一致性和实时观测。

## 派出方式 / 隔离 / 通信对比表

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 物理形态 | in-process / tmux / remote 5 选 1 | in-process / 独立 ACP runtime / CLI 进程 | in-process ThreadPoolExecutor |
| 上下文继承 | fork（继承全部） / 普通（仅 prompt） | session 继承 spawnedBy 链 | 完全独立（fresh prompt） |
| 通信协议 | `<task-notification>` XML user message | requesterOrigin 跨 channel 路由 | results 数组 + tool_progress callback |
| Budget 模型 | token budget（continuation message） | task lifecycle hook | IterationBudget（父子独立） |
| 并行 | 多 tool_call 并发 + isolation worktree | 同一 owner 多 active task | ThreadPoolExecutor + 显式 batch |
| 同时数限制 | 通过 task registry 软限 | maxChildrenPerAgent + maxSpawnDepth | max_concurrent_children + max_spawn_depth |
| 失败策略 | 5 状态枚举 + handoff classifier | status × deliveryStatus 双状态机 | timeout 诊断 dump + auto-deny callback |
| 父能可见性 | 实时 streaming + TaskOutput tool | 跨 channel 进度 relay | 完整 TUI overlay + 实时 spawn 树 |

## 三种风格的 trade-off

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 添加新子代理 runtime | 写一份新 Task 类型 + UI | 注册一个 runtime handler | 不可能（thread-only） |
| 跨 channel 路由 | 不支持（CLI-first） | 一等公民 | 不支持 |
| 调试难度 | 中（async 路径多但每条清晰） | 高（gate 多、跨 session） | 低（单进程内 debug 容易） |
| 子代理可观测 | 文件输出 + VS Code panel | 跨 channel relay | TUI overlay 最强 |
| Prompt 复杂度 | 极高（fork prompt + coordinator prompt） | 中（buildSubagentSystemPrompt） | 低（statically compiled） |

## 选择标准

**问题 1：你的子代理需要跑在另一台机器/另一种 harness 上吗？**
- 不需要 → Claude Code 或 Hermes 风格
- 需要 → OpenClaw 风格（runtime 抽象）

**问题 2：你做 CLI 还是多 channel 产品？**
- 纯 CLI → Hermes 风格（最简洁）
- 有 IDE / 多 channel → Claude Code 或 OpenClaw

**问题 3：用户会不会盯着 batch 跑 10 个并行子代理？**
- 会 → Hermes 风格（TUI overlay 最成熟）
- 不会 → Claude Code（fork + coordinator 已够）

**问题 4：子代理之间需不需要通信？**
- 需要持续多轮对话的 teammate 模型 → Claude Code（in-process teammates + SendMessage）
- 子代理一次性产出报告 → Hermes 或 OpenClaw

## 一个反直觉的观察

直觉上 OpenClaw 最高级——它能 spawn 任何东西。但**真实工程里 Claude Code 的 fork 模式可能价值最大**。

为什么？因为 fork 是**前两节都没人做出来**的优化：通过 byte-identical prompt prefix 让多个子代理共享 prompt cache。这意味着派子代理的边际成本可以接近 0——付的是 cache hit 价格，不是新会话的 cold cost。

这种 cost 优化在大规模 fleet 上是几个数量级的省钱。"34M+ Explore spawns / week" 这种数字下，每个 spawn 节省 5-15Gtok，累计起来是真金白银。

所以三种哲学的最终建议：

- 单纯 CLI agent + 中等复杂度 → 选 Hermes 风格起步，必要时往 Claude Code 拢。
- 多 channel 产品 + 异构 runtime → OpenClaw。
- 大规模 fleet + 重视成本 → Claude Code 的 fork 是天然优势。

---

# 第 6 节：8 条面试必背原则

读完前 5 节，浓缩成 8 条必背原则。每条建议你能用 2-3 句话展开。

## 原则 1：子代理是三种隔离的合体

子代理 = 上下文隔离 + 权限隔离 + 异步执行。任何派子代理的设计都是在这三件事上做权衡。Claude Code 强在异步执行（5 种 task 类型），OpenClaw 强在权限隔离（capability envelope），Hermes 强在上下文隔离（4 重黑名单）。

## 原则 2：fork 是 prompt cache 优化驱动的，不是为了优雅

fork 子代理继承父的全部上下文。本质不是"上下文方便"，而是"prefix byte-identical 让 prompt cache hit"。代价是要写防变身 prompt（"You are NOT the main agent"）防止子代理表现得像父。**这种优化只对大规模 fleet 有意义，单实例项目不需要**。

## 原则 3：父子异步通信用 user-role message + XML 标签

Anthropic API 没设计 task notification 类型，但你可以用 prompt 工程实现。父代理派异步子代理后，子代理结束时往父的下一个 turn 注入一条 user-role message，包在 `<task-notification>` 里。父代理通过 system prompt 学会"看到 task-notification XML 时不要回复用户"。**这种 hack 比改 LLM API 优雅得多**。

## 原则 4：能力收缩用层叠 reduce，不要 ad-hoc

子代理拿什么工具是 N 重独立约束的 intersection：硬编码黑名单 ∩ 父代理能力 ∩ 用户请求 ∩ MCP 继承策略 ∩ 角色限制。每一重都有独立开关。**写法上避免一段大 if/else 列举**——每一重独立函数，最后链式 reduce。

## 原则 5：子代理 budget 父子独立，不要共享

父代理 90 轮、每个子代理 50 轮。**父子 budget 独立的好处**：父快用完时子仍能完整工作，不会因为父预算紧张拖死子。代价是总迭代量可能爆炸（90 + 3 × 50 = 240），所以要加 max_concurrent_children 上限。**不要把它做成一个全局 budget**——那样调试和成本预测都更难。

## 原则 6：cleanup 状态翻转必须在资源清理之前

异步子代理结束时，**先 markComplete 改状态，再清理 worktree / 文件 / kill background process**。理由：资源清理可能卡住（git slow、network slow），但 status 翻转是 O(1) 的。**先翻状态让等待方解锁，再做慢清理**。Claude Code 注释里写："Mark task completed FIRST so TaskOutput unblocks immediately. cleanupWorktreeIfNeeded can hang."

## 原则 7：cross-agent 风险是文件状态、不是进程边界

多 agent 系统最大的 bug 类别不是网络/进程问题，而是**两个 agent 改同一份文件状态、对方看到的是旧版本**。Hermes 的解法是 file_state 模块跟踪所有 agent 的 read/write，子代理改完后自动检查 overlap、给父代理注入 "re-read before editing" reminder。**这一层是真实多 agent 系统的必要基础设施**。

## 原则 8：子代理派出去后，父不要 peek

异步子代理通常会把 transcript 写到 output_file。Claude Code 的 prompt 反复强调"**Don't peek**——任务结果有 output_file 路径，不要 Read 或 tail 它"。**理由**：peek 把子代理的 tool 噪声拉回父的上下文，破坏隔离价值。状态查询要走 task notification 协议，不是文件读取。**这是一条容易被忽略但极重要的纪律**。

---

# 第 7 节：6 个可以直接抄的具体模式

如果你现在要写自己的子代理系统，最直接可抄的 6 个模式：

## 模式 1：Agent tool 内部 5 路分流

一个 Agent tool，schema 里只有 description + prompt + 几个 optional 参数。call() 内部根据参数组合 dispatch 到 5 条路径：sync local、async local、in-process teammate、tmux teammate、remote isolated。**模型只看到一个工具，但 harness 决定走哪条**。这避免模型在 tool 选择阶段做太多 judgment。

## 模式 2：`<task-notification>` XML 协议

异步子代理结束时把结果包在 `<task-notification>` 里，作为 user-role message 注入父代理下一 turn。XML 字段：task-id、status、summary、result、usage。父代理 system prompt 教模型："看到 task-notification 时不要回复用户、不要 thank、当数据用"。**这是最优雅的父子异步通信协议，不依赖 LLM API 端**。

## 模式 3：状态 × delivery 双状态机

把 TaskRecord 的 `status` 和 `deliveryStatus` 做成两个独立字段。status 是任务执行结果（succeeded/failed/...），deliveryStatus 是通知是否送达（pending/delivered/parent_missing/...）。**任何"任务成功但父代理不在线"的场景需要这两层分离**。

## 模式 4：4 重 reduce 控权限

子代理可用工具 = 硬黑名单 ∩ 父代理 enabled toolsets ∩ 用户请求 toolsets ∩ MCP 继承策略 ∩ role 限制。每一重独立函数。**这种写法最大好处是 debug 容易**——发现子代理不该有某工具，能快速定位是哪一重把它过滤掉了。

## 模式 5：父子独立 budget + global max_concurrent

不要写一个全局 token bank，而是父代理一个 IterationBudget、每个子代理自己一个。**通过 max_concurrent_children 限总并发数，通过 max_spawn_depth 限递归深度**。这两个上限组合起来防递归炸。`execute_code` 这种 batch tool 调用 refund 不消耗。

## 模式 6：subagent_id 串穿所有事件

每个子代理生成一个稳定 ID（`sa-{index}-{uuid8}`）。从 spawn_requested 到 tool_started、thinking、progress、tool_completed、subagent.complete，每个事件都带这个 ID 和 parent_id。**TUI / observability 层可以重建 spawn 树、按 ID 路由控制**（kill / pause / status 单个分支）。这一套是产品级 multi-agent 可观测性的基础。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **fork 子代理的 prompt cache 命中具体如何度量**？API 端有什么观测手段？→ 模块 "Cache 与成本监控"
- **MCP 在子代理生命周期里的连接管理**——子代理 spawn 时新建 client、结束时 cleanup 的具体实现？→ 模块 "MCP"
- **worktree 隔离的具体 git 操作**——agent 怎么用 git worktree 创建临时工作树、检测 changes、删除？→ 模块 "Sandbox / 工作树"
- **VS Code subagent panel 的协议**——前端怎么通过 task_progress 事件实时显示子代理树？→ 模块 "IDE 桥协议"
- **跨 channel 路由的 deliveryContext 完整数据结构**——OpenClaw 的 (channel, accountId, threadId, groupSpace, memberRoleIds) 在不同 platform 上具体长什么样？→ 模块 "Gateway 与多端"
- **autoDream 是不是子代理**——它派出 agent 整理 memory，行为像子代理但又是后台触发，归在哪类？→ 模块 "Autonomy / 后台"

这些会在后续模块逐个揭晓。先把第 1-5 节学透——它是后面所有"多 agent 协作"模块的坐标系。

---

# 学习路径推荐

如果你之后要复习这一节：
1. **第一遍**：通读第 1-5 节，理解三种哲学。重点画一张三人对比表（派出方式、隔离、通信、budget、可视化）。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述一遍。
3. **第三遍**：对照第 7 节的 6 个模式，用伪代码自己写一遍 delegate / spawn 函数骨架。
4. **第四遍（实战）**：拿一个真实多 agent 项目（比如 LangGraph / CrewAI），按第 6 节原则审视它有没有踩坑——特别是原则 6（cleanup 顺序）和原则 7（file 一致性）。

第 2 节（Claude Code）和第 4 节（Hermes）值得反复读——前者是"产品级广度"的样板，后者是"安全保守 + 可观测性"的样板。这两套思路加起来覆盖了大多数自建 multi-agent 系统的设计决策。
