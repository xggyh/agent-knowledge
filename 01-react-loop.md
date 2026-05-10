# 模块 1: ReAct Loop / Agent Core — 三 Repo 设计哲学拆解

> 这是为面试和构建自己 agent 准备的学习笔记。文字优先，原理优先，结论可背诵。

---

## 〇、为什么 ReAct Loop 是 agent harness 的"心脏"

任何 agent harness 的核心都是一个循环：模型说话 → 看是否要调工具 → 调完了把结果给模型 → 让模型再说一句 → 直到不需要调工具为止。这个循环在论文里叫 ReAct（Reasoning + Acting）。

朴素版本只要 9 行伪代码：拿到用户输入，调模型，模型如果给了 tool_call 就跑工具、把结果加回 messages、再调模型；模型不给 tool_call 就结束。

但真正能用的 agent harness 都在 1000 到 15000 行之间。**多出来的代码不是在做循环本身，是在解决朴素版无法回答的 8 个问题：**

1. LLM 是流式输出的，怎么收？怎么边收边渲染、边收边派工具？
2. 上下文有上限，长了怎么压缩、什么时候压缩、压缩失败了怎么办？
3. 模型容量挂了或限流了，怎么干净地切到 fallback model？
4. 多个工具能不能并行跑？哪些可以、哪些会出数据竞争？
5. 用户 Ctrl+C 时正好流到一半，已经派出去的工具怎么办？API contract 怎么保？
6. agent 怎么知道自己"做完了"？模型不调工具就算完吗？
7. 输出 token 触顶（max output tokens）怎么救？
8. 模型给的 tool_call 参数是脏 JSON 怎么办？

**这 8 个问题，就是这一节要研究的全部内容。** 三个 repo 给了三种风格的回答。

---

## 一、Claude Code：把所有复杂度摊在一个文件里

### 1.1 架构哲学：单文件状态机，朝 pure reducer 演进

Claude Code 把整个 agent loop 写在一个 1400 行的 async generator 函数里。它不分 class、不抽象成多个组件。这看起来反直觉——按"软件工程教科书"应该拆——但是有意为之。

他们的设计目标在代码注释里写得很清楚：**最终要把 loop 重构成一个 pure reducer**，形式是 `step(state, event, config) → newState`。这是 Redux 风格的思路——每一步都是一个纯函数，所有依赖（模型调用、压缩函数、UUID 生成）都得作为参数显式传入，不能藏在闭包里。

为什么追求这个？因为 agent loop 里的"状态"特别多：本轮已经流过的 message、本轮收到的 tool_use 块、压缩计数、各种 recovery flag、token 用量、降级标记……这些状态如果散在多个对象里互相耦合，bug 极难追。把它们聚成一个 immutable State 对象、每次进入下一轮就**整体替换**这个 State，能极大降低心智负担。代价是单文件体量大。

他们目前还没完全做到 pure reducer，但已经做了一件关键的拆分：把代码分成 **State / Config / Deps** 三层。State 可变（每轮重建）；Config 是 loop 入口取一次的不变 snapshot（比如 sessionId、各种 feature flag）；Deps 是依赖注入接口（callModel、microcompact、autocompact、UUID）——后者让测试可以方便地注入 fake 而不用 mock module。

注释里有一句很有信息量的话："Deps 范围有意保持小（只 4 个），用来证明这个模式能 work。后续 PR 会把 runTools、handleStopHooks、queue ops 也搬进来。" 这是真实工程里渐进式重构的样子——**不是一次性重写，是先抠 4 个最常被 mock 的依赖出来，验证 pattern，再扩大**。

### 1.2 流式：async generator 而不是 callback

Claude Code 的 loop 不是返回结果的普通 async 函数，而是 async generator。它跑的过程中会持续 `yield` 各种 event：模型流来的文本块、工具执行结果、错误消息、tombstone（让 UI 移除某条消息）、tool use summary 等等。UI 在外面用 `for await` 消费这些 event 实时渲染。

为什么不用 callback 模式？两个关键原因：

**第一，中断语义干净。** 用户 Ctrl+C 时，调用方对 generator 调 `.return()`，generator 自然走它的 dispose 路径——所有用 `using` 声明的资源（比如后台跑的 memory prefetch）会自动释放。callback 模式做不到这种"中断 = 析构"的语义，你得手动追每个还在跑的异步任务、写一堆 cleanup 逻辑。

**第二，退出原因明确。** generator 的最终返回值是一个 Terminal 对象，里面带 `reason` 字段，可能的值有十几种：`completed`、`blocking_limit`、`aborted_streaming`、`aborted_tools`、`model_error`、`prompt_too_long`、`hook_stopped`、`stop_hook_prevented`、`image_error` ……这意味着每次 loop 结束，调用方都能知道**为什么**结束的，不用猜，也不用从最后一条消息内容反推。这对 telemetry、debug、自动续写决策都极有用。

**面试要点**：流式 agent loop 用 async generator 是事实标准，背后真正的理由不是"流式"——是中断语义和退出原因清晰。

### 1.3 错误恢复的"洋葱模型"：5 层

这是 Claude Code 整个 loop 里最值得学的部分。它在 loop 里嵌了 5 层错误恢复，每层处理不同类型的故障，按从内到外的顺序触发。

**第一层在 streaming 内部。** 如果 Anthropic 服务端因为容量问题把请求降级（high demand fallback），底层会抛 FallbackTriggeredError。loop 抓住这个错误，切换到 fallback model，把已经累积的部分消息全扔掉（重要：thinking signature 和模型绑定，不能跨模型重放，所以要 strip 掉），重建 streaming tool executor，然后用新模型重试整段。

**第二层是 withhold 模式。** 模型可能在流到一半时返回可恢复错误，比如"prompt too long"、"max output tokens"、"image too large"。这类错误**先不立刻 yield 给 UI**——藏起来，等流结束后看下面的恢复层能不能救。如果救得了，UI 永远不会看到这个错误；救不了再 surface。这是用户体验上的关键设计：**用户不应该看到本可以自动恢复的错误**。

**第三层是 prompt-too-long 双重救援。** 上下文超了（API 返回 413），先尝试 context collapse drain（把暂存的折叠操作落实，腾空间但保留细粒度结构），不行再做 reactive compact（生成单一总结消息替换所有历史）。两层是渐进式的——第一层温和、保留信息密度，第二层激进、保命。

**第四层是 max-output-tokens 救援。** 模型输出 token 触顶，先把 max 升到 64k 重试一次；不行就注入一条 meta user message："输出 token 限额已到，直接接着说，不要道歉不要重述。把剩下的工作拆成更小的片段。"——让模型在新一轮里继续，但提示它别浪费 token 在客套上。

**第五层是 stop hooks。** 如果用户配了 stop hook（比如"每次结束前跑 lint"），hook 可以阻止结束、强制再来一轮、注入新的 user message（比如 lint error 让模型修）。

**最关键的设计原则：每层恢复必须是单次的。** 代码里有 `hasAttemptedReactiveCompact` 这种 flag，已经试过的恢复路径不能再试第二次。注释里直接写了为什么："这里曾经有一个无限循环：compact → 还是太长 → 错误 → stop hook 强制重试 → compact → ……烧了几千次 API call"。这条规则必须背下来：**恢复路径必须是单次的，否则就是死循环**。

### 1.4 Token Budget 续写：让 agent 自己挤进度

传统 agent 的停止条件是"模型不调工具就停"。Claude Code 不一样——它有一个 token budget 系统：用户给一个 token 预算，agent 没花完前不许停。

具体逻辑：每轮结束算 `用掉的 token / 总预算`。如果连 90% 都没到，就**注入一条 meta user message**告诉模型"你还有 X token 预算，继续干活"，强制再来一轮。

但这样会无限磨蹭，所以加了"边际收益递减"检测：如果连续 3 轮以上每轮新增的 token 都不到 500，就判定 agent 在空转，强行停。

这个设计的核心思想：**用户付了钱就要让 agent 做满活儿**，不让它早停（早停常常是因为模型偷懒）；但也不能无限磨蹭，所以加保护。

这不是普通的 ReAct loop 必须有的功能，是 Claude Code 这种"高 effort"使用场景的产物。但思路很值得借鉴：把"什么时候停"做成可配置的策略，而不是"模型说停就停"。

### 1.5 Streaming Tool Execution：藏起来的延迟

普通 ReAct loop 的工具执行流程是：模型把整个 message 流完 → 解析所有 tool_use → 一次性派发所有工具 → 等所有工具跑完 → 进入下一轮。这是串行的两段时间：模型流式时间 + 工具执行时间。

Claude Code 在 feature flag 后面藏了一个"流式工具执行"模式：模型流到一半，**每个 tool_use block 一旦流完整就立刻派发**，不等整个 message 流完。模型还在流文本（包括后续可能的 tool_use）的时候，前面的工具已经在后台跑了。等模型流完，大多数工具已经跑完，直接收结果。

这个设计能省的延迟通常是 30-50%，因为模型流式时间（5-30 秒）和工具执行时间（数百毫秒到几秒）本来串行，现在重叠了。

实现上的复杂点是中断处理：被中断的工具必须**产生一个合成 tool_result block 占位**，否则下一轮 API 调用会因为"有 tool_use 没有对应 tool_result"而 400 报错——Anthropic 的 API contract 要求两者必须配对。

**面试要点**：streaming tool execution 是 latency 杀手锏，但实现复杂；不是必备，是优化。

### 1.6 Claude Code 的另一个小聪明：下一轮 ToolUseSummary 旁路并行

Claude Code 想给用户显示"上一轮总结"（用便宜的 haiku 模型生成 1 句话总结刚跑了什么工具），但又不想阻塞下一轮主流。它的做法是：**当前轮结束时启动 haiku 生成上一轮总结的 promise，但不 await**；下一轮主流（5-30 秒的 sonnet/opus 调用）开始流的时候，haiku 一般 1 秒就跑完了，下一轮快结束时直接 yield 这个总结。

这是一种典型的"用主流时间隐藏副流时间"的优化。在系统设计面试里讲这种技巧能加分。

---

## 二、OpenClaw：把 loop 本身做成可插拔接口

### 2.1 架构哲学：核心要 provider-agnostic

OpenClaw 在它的 AGENTS.md 里有一句话定下了整个架构基调："**core stays extension-agnostic**" —— 核心不能知道任何具体 provider 的存在。

具体到 ReAct loop，这意味着 loop 不能写成"对接 Anthropic API 的循环"，而必须写成一个**接口**，由各个扩展（extension）实现。这种思路在传统软件工程里叫 strategy pattern，把变化点抽成接口让具体策略外置。但 OpenClaw 把它推得很彻底：**整个 ReAct loop 都是策略**，核心只定义协议。

### 2.2 Lifecycle 协议：5 个 phase

OpenClaw 定义了一个叫 AgentHarness 的接口，把一次 agent attempt 拆成 5 个阶段：

- **prepare**：根据请求参数准备一个 PreparedRun 对象。还没开始跑，只是把上下文装配好。
- **start**：从 PreparedRun 启动一个 Session，生命周期正式开始。
- **send**：在 Session 里执行真正的 ReAct loop——这一步对应 Claude Code 的整个 1400 行。
- **resolveOutcome**：把 send 的原始结果分类成统一的 outcome——completed / aborted / timed_out / error 之一。
- **cleanup**：清理资源。**必须执行，即使前面失败也要 cleanup。**

调度器负责把这 5 个 phase 串起来跑，并在每个 phase 边界发 diagnostic event：started、phase 名、outcome、errorCategory、durationMs 等。这样**监控/debug/可观测性就和具体 harness 解耦了**——不管你接 Anthropic 还是 OpenAI 还是 Codex，监控看到的都是同一个生命周期事件流。

注意 cleanup 的健壮性设计：如果 send 抛错，cleanup 也要跑，但 cleanup 自己抛错时**不能掩盖原始错误**。日志里要把两个错都记下来，但抛出去的是原始错误。这是常被忽略的细节——很多代码 cleanup 失败时把原错吞了，给生产环境留坑。

### 2.3 真正的 loop 实现住在哪？

`harness.send()` 这一步对应 Claude Code 的整段 loop 逻辑。但在 OpenClaw 的代码组织里，**这一步不在核心**——它在每个具体 extension 里。`extensions/anthropic/` 里有一份 send 实现（处理 Anthropic Messages API），`extensions/openai/` 里有另一份（处理 Chat Completions），`extensions/codex/` 里又一份（处理 OpenAI Responses API），等等。

**这种设计的优势：当你要支持一个全新的 LLM 协议**（比如 OpenAI 又出新接口），你不需要改核心代码——写一个新 extension、注册一个 harness 实现就完事。Claude Code 想加新协议得改 query.ts，碰整段 loop。

**代价：首次实现要写更多脚手架**——lifecycle 协议、注册表、selection 逻辑、diagnostic event 类型、cleanup 健壮性……这些只对接一家 provider 的项目都用不上。

**所以选择标准是这样：如果你的产品长期会接 N 种 LLM 协议（>3 种），用 OpenClaw 风格；如果你只对接 1-2 家，用 Claude Code 风格更快。**

### 2.4 Selection 机制：哪个 harness 处理哪个请求

有 N 个 harness 实现的话，怎么决定用哪个？OpenClaw 让每个 harness 实现一个 `supports(ctx)` 方法，返回它**能不能**处理当前请求 + 一个置信分。selection 模块拿所有候选 harness，调它们的 supports，按分排序选最高的。这是经典的 plugin discovery 模式。

举例：当请求里 `provider == "anthropic"` 时，anthropic harness 的 supports 返回 `{can: true, score: 100}`，其他 harness 返回 `{can: false}`，于是 anthropic harness 被选中。当请求里 `provider == "kimi"` 时，**Kimi 走的是 OpenAI 兼容接口**，所以 openai-compatible harness 也支持，可能 anthropic-compatible harness 也支持（kimi 也提供 anthropic 兼容 endpoint），最后按 score 决出。

---

## 三、Hermes：30 家 provider 都要兼容的工程主义

### 3.1 架构哲学：兼容压倒优雅

Hermes 是 Nous Research 的产品，目标是**让任何模型都能在它的 harness 上跑**——OpenAI、Anthropic、Bedrock、本地 vLLM、Ollama、Kimi、Qwen、DeepSeek、xAI、各种小模型。所以它的设计不是追求架构纯粹，而是**追求兼容性**。

体现在代码上就是：14000 行的单文件 + 14000 行的单类。所有 provider 的怪癖都在这一个类里抹平。这个量级意味着它没有 Claude Code "朝 reducer 演进"的奢侈，**但也意味着它处理过最多奇葩 provider 的真实行为**。

### 3.2 transport 抽象：按"线协议"分组而不是按 provider 分组

Hermes 的关键洞察：**30 家 provider 的 API 看起来不一样，但实际上只有 4 种线协议**。

- **Anthropic Messages 协议**：Anthropic 自己 + 兼容它的第三方（MiniMax、DashScope、智谱的某些 endpoint）。
- **OpenAI Chat Completions 协议**：绝大多数 provider 的默认协议。最广泛。
- **OpenAI Responses 协议**：OpenAI 的新版接口（codex 用）+ xAI + 部分新模型。
- **AWS Bedrock Converse 协议**：AWS Bedrock 专用。

所以 Hermes 不为每家 provider 写一份代码，而是**为每种线协议写一份 transport**。30 家 provider 最终对应 4 个 transport 文件。

判断当前请求用哪个 transport 的逻辑是这样的：
1. 先看用户是否显式指定了 api_mode。指定了就用，尊重用户意图。
2. 没指定就根据 `provider 名` + `base_url 域名` 做模式匹配。
3. 比如 `provider == "anthropic"` 或 hostname 是 `api.anthropic.com` → Anthropic Messages。
4. base_url 末尾是 `/anthropic` → 第三方 anthropic 兼容。
5. hostname 是 `chatgpt.com` 且路径含 `/backend-api/codex` → Codex Responses（OpenAI 反向工程）。
6. hostname 以 `bedrock-runtime.` 开头 → Bedrock Converse。
7. 都不匹配 → 默认 Chat Completions。

**这个洞察非常重要，是面试加分点：你以为你在抽象 provider，其实你在抽象线协议。**如果你认清楚这点，N 家 provider 不会让你写 N 份代码，会让你写 4 份。剩下的差异（auth header、模型名格式、rate limit 行为）通过参数化处理。

### 3.3 IterationBudget：跨父子 agent 共享的轮数预算

Claude Code 用 token budget。Hermes 用 iteration budget——直接限制"这个 agent 最多调多少轮 tool"。默认父 agent 90 轮，每个 subagent 50 轮。

关键设计：**父和子各有独立 budget**，所以总和可以超过父的上限。这给 subagent 适当的独立性——主 agent 自己快用完时仍然可以派子任务，不会因为父的 budget 紧张就把子也卡死。但子 budget 和父 budget 是同一个类的不同实例，方便统一调试和 cost cap。

还有一个细节：`execute_code`（让 LLM 写代码片段调工具的 meta-tool）这种调用**不消耗** budget，会被 refund 回去。理由是它不算"agent 决策的一轮"，只是 agent 的一次"批量动作"。

iteration budget vs token budget 的取舍：iteration budget 更容易理解、调试、做 cost cap；token budget 更精细但需要预先估算成本。**自己 agent 起步建议用 iteration budget**。

### 3.4 工具并行的"白名单+路径分析"模型（最值得偷的一段）

让模型自己决定哪些工具可以并行（Anthropic API 有 `parallel_tool_calls` 参数）是不安全的——模型不知道哪些工具会改文件、哪些有共享状态。Hermes 不让 LLM 决定，而是 harness 层用 **3 层规则**判断：

**第一层是黑名单**：交互式工具（比如 `clarify`，需要问用户）永远不并行。理由是它们要打断主流程、和用户 IO 交互，并行只会让 UI 错乱。

**第二层是白名单**：明确列出"只读且无共享状态"的工具，无条件可以并行。比如 `read_file`、`search_files`、`web_search`、`web_extract`、`session_search`、`vision_analyze` 等。**显式列出来**，新增工具默认不在名单里。

**第三层是路径分析**：对 `read_file` / `write_file` / `patch` 这类操作具体路径的工具，如果它们的路径不在同一个子树里，就可以并行。具体逻辑：把每个 tool_call 解析出来的路径规范化成绝对路径，然后两两比较是否有"祖先关系"（一个是另一个的前缀）。`/a/b/c.ts` 和 `/a/b/d.ts` 不重叠（兄弟）；`/a/b` 和 `/a/b/c` 重叠（祖先关系）。重叠就只能串行。

**第四个底线：任何不确定都默认串行。** JSON 解析失败？串行。参数不是 dict？串行。工具不在白名单也不属于路径分析名单？串行。这是一个非常重要的工程哲学：**保守的并行决策**——少数本可以并行的场景被串行了，但**永远不会因为并行导致数据竞争**。这种 trade-off 在生产环境里非常值钱。

### 3.5 JSON 修复：现实主义的代价

Hermes 有专门的几层代码处理"模型给的 tool_call 参数是脏 JSON"。常见问题包括：缺逗号、字符串里没 escape 引号、unicode surrogate pair 错乱（`\uD800-\uDFFF` 范围）、非 ASCII 字符被错误编码等。

为什么需要这层？因为 Hermes 要兼容本地小模型、各种微调的开源模型。这些模型的 JSON 输出能力远不如 GPT-4 / Claude，**给出半合法的 JSON 是常态**。如果直接 `json.parse` 失败就报错，agent 直接卡死。

修复策略分两条：
1. **先消毒**：替换非法 unicode（surrogate 字符 `json.dumps` 会崩）、可选地剥掉所有非 ASCII。
2. **再尝试修复**：用启发式规则（补缺失的引号、修复字符串里的 escape）尝试把脏 JSON 转成合法 JSON。修复失败就当作"这次 tool_call 烂掉了"，注一个标记到 conversation 里继续，而不是 crash。

Claude Code 完全没有这一层——因为它只对接 Anthropic API，输出严格符合 schema。**面试要点：要对接小模型/本地模型时，JSON 修复层是必须的；只对接顶级商业 API 时不需要。**

### 3.6 12 个 callback：为什么和 Claude Code 反着来

Claude Code 用 async generator yield event，Hermes 用 callback——比如 `tool_progress_callback`、`stream_delta_callback`、`thinking_callback`、`clarify_callback`、`step_callback` 等总共大概 12 个。这是和 Claude Code 完全相反的接口风格。

**为什么 Hermes 反着来？** 因为它不只是 CLI——还要支持 Telegram、Discord、Slack、WhatsApp 等多个 gateway。每个平台有自己的渲染逻辑，关心的事件子集不同。让 platform 层注入 callback 比让它消费 generator 简单：它只关心自己关心的事件，其他事件 callback 是 None 就跳过；不用写一个 dispatcher 把 generator 的 event 分发给各种处理器。

这是一个**接口风格根据使用场景选择**的好例子：
- 单一消费方（CLI/UI 一对一）→ async generator 更优雅。
- 多消费方且各自只关心子集 → callback 更直接。

---

## 四、三种设计哲学的本质对比

如果让我用一句话概括三者的设计哲学差异：

- **Claude Code 是"集中式状态机派"**：所有复杂度摊在一个文件、一个 generator 函数里，朝着 pure reducer 演进。优势是 debug 时所有上下文都在视野里，状态变迁可追踪；劣势是单文件巨大、对多 provider 不友好。
- **OpenClaw 是"协议派"**：把 ReAct loop 抽象成 5-phase 生命周期接口，让各 provider extension 自己实现。优势是真正可扩展、不同 LLM 风格能并存；劣势是首次实现复杂度高，简单场景被过度设计。
- **Hermes 是"工程主义派"**：不追求架构纯粹，把所有 provider 兼容性问题都在一个超大类里手工抹平。优势是支持的 provider 最多、对脏输入最鲁棒；劣势是代码可读性差、改一处风险大。

**选择标准：**
- 目标是快速做 demo + 支持一家 provider → 抄 Claude Code 形态。
- 目标是做长期产品 + 长期接多种 LLM 协议 → 抄 OpenClaw 形态。
- 目标是做对接尽可能多模型的研究/开源工具 → 抄 Hermes 形态。

---

## 五、面试时能讲清楚的 8 条原则（必背）

读完这一节，你能在面试里讲清楚的事：

**1. ReAct loop 的本质是状态机，朴素版只有 9 行，但生产级别的 loop 是在解决 8 类工程问题：流式、错误恢复、并行、压缩、中断、预算、超长输出、脏 JSON。** 朴素版能跑但不能用。

**2. 流式 agent loop 优先用 async generator 而不是 callback。** 真正的理由不是流式，是中断语义干净（dispose 自动跑）和退出原因明确（return value 带 reason）。多消费方场景例外。

**3. 错误恢复要分层 + 加 attempted flag。** 每层只处理一类错误，每层只能尝试一次，可恢复错误用 withhold 模式延后 yield 给 UI。**已尝试 flag 必须有，否则就是死循环。**

**4. Provider 抽象按"线协议"而非按 brand。** 30 家 provider 通常只对应 4 种线协议（Anthropic Messages / Chat Completions / Responses / Bedrock）。抽象 transport 层，按协议分文件。

**5. Token budget 续写要带边际收益保护。** 不到预算就续写，但连续 N 次进度极小自动停。这把"什么时候停"做成了可配置策略。

**6. 工具并行用白名单 + 路径分析，不要让 LLM 决定。** 默认串行，显式列入安全名单或证明路径不冲突才并行。任何不确定都默认串行。

**7. 状态分三层：State / Config / Deps。** State 可变（每轮重建）+ Config 不变（入口 snapshot）+ Deps 是依赖注入。可以朝 pure reducer 演进。

**8. Loop 是"协议"还是"实现"是架构分水岭。** 如果 loop 是写死的实现，扩展靠改 loop（Claude Code 路线）；如果 loop 是协议，扩展靠新 harness 插件（OpenClaw 路线）。选哪个看你长期 provider 数量预期。

---

## 六、可以拿来直接用的 5 个具体模式

如果你现在要写自己的 agent，最直接可抄的 5 个具体模式：

1. **State 对象 + 每轮整体替换**：所有循环状态聚成一个不可变对象，进入下一轮时构造一个新对象赋值给 `state`，不要散在多个变量里。
2. **退出 reason 枚举**：定义所有可能的退出原因（completed/aborted/error/blocking_limit/...），把"为什么结束"显式编码到返回值里。
3. **withhold + recover 模式**：可恢复错误先藏起来不 yield 给 UI，让恢复层先尝试；恢复失败再 yield。
4. **并行白名单 + 路径分析**：直接照抄 Hermes 的 3 层判断，最保守的并行决策，永远不会出数据竞争。
5. **transport 按线协议分**：识别你要支持的 provider 实际只有几种线协议，按协议分 transport，而不是按 brand 分。

---

## 七、留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- 三者的 system prompt 模板怎么组织？personality / output style / context files 怎么编排？→ 模块"Prompt 工程"
- compaction 具体算法（microcompact / autocompact / context collapse / snip）怎么实现？→ 模块"上下文压缩"
- subagent 派出去后怎么回收结果、怎么共享 budget？→ 模块"Subagent / Delegation"
- StreamingToolExecutor 内部实现细节？→ 模块"工具系统"
- MCP 工具怎么动态加载到 toolset 里？→ 模块"MCP"
