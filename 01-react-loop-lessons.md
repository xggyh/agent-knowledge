# 模块 1 教学版：ReAct Loop 一节一节讲

> 这是配套 `01-react-loop.md` 的**教学版**。
> - `01-react-loop.md`：参考文档（条目化、可查阅、信息密集）
> - 本文：讲课版（叙事化、可背诵、按节推进）

---

# 第 1 节：什么是 ReAct loop？从最朴素的 9 行讲起

**核心问题：当 LLM 说完一句话之后，发生什么？**

最朴素的 agent loop 长这样（任何语言都能写）：

```
messages = [system_prompt, user_input]
while True:
    response = llm.call(messages, tools=available_tools)
    messages.append(response)
    
    if not response.tool_calls:        # LLM 没要调工具
        break                           # → 结束
    
    for tc in response.tool_calls:     # LLM 要调工具
        result = run_tool(tc)
        messages.append(result)
    # 回到 while 顶继续
```

就 9 行。这个 loop 有名字叫 **ReAct**（Reasoning + Acting）：模型 reason → act → 看到 act 结果 → 再 reason → 再 act → … 直到不需要 act。

**这个 9 行版本能跑吗？能。能用吗？不能。** 因为现实里马上会撞到一堆问题：

| 朴素版假设 | 现实里的麻烦 |
|----------|------------|
| `llm.call()` 一次返回完整结果 | 现实是流式（streaming），一个 token 一个 token 出 |
| 工具一定能跑成功 | 真有可能 timeout / crash / 用户中断 |
| `messages` 怎么塞都行 | 上下文有上限，长了得压缩 |
| 工具一个一个跑 | 慢，能并行的应该并行 |
| LLM 给的 tool_call 参数一定合法 | 小模型经常给烂 JSON |
| 模型不会"输出超长" | 真会，输出 token 也有上限 |
| 上下文不会超 | 用户聊一个小时就超了，得救 |
| 想让它停就停 | Ctrl+C 时正在流，怎么办？ |

**这 8 个麻烦，就是三个真实 harness 在 1400 行 / 14000 行代码里解决的事**。

把这 8 个麻烦归成 4 个阶段，就是 ReAct loop 的标准骨架：

```
       ① PRE-LLM 准备           （上下文压缩 / 预算 / 选模型）
              ↓
       ② LLM 调用（streaming）  （流式收 + 错误 withhold）
              ↓
       ③ 有 tool_use 吗？
        ┌────┴────┐
       NO         YES
        ↓          ↓
       ④ 停止     执行工具
       决策        （并行？安全？中断？）
        ↓          ↓
      Terminal   回到 ① 
```

**每个真实 harness 都在这 4 个阶段上"加料"。** 比如 claude-code 在阶段 ① 加了 5 层不同的压缩策略；hermes 在阶段 ③ 加了 3 层并行安全白名单；openclaw 直接把整个 loop 抽象成 5 个生命周期 phase 让你换实现。

---

# 第 2 节：Claude Code 是怎么填那 4 个阶段的

第 1 节我们建了一个 4 阶段骨架。Claude Code 在每个阶段上都加了料。**核心要记住的是它的两个审美**（不是功能列表，是审美）：

## 审美 #1：把所有复杂度摊在桌上看，不要藏在抽屉里

普通工程师看到一个 1400 行的函数会本能想拆。但 Claude Code 的人**故意不拆**——agent loop 最难调的 bug 都来自"状态在多个对象间隐式流动"，比如 A 文件改了一个 flag，B 文件读了这个 flag 决定是否重试，你 debug 时根本不知道这两件事相关。

他们的对策是把 loop 状态都聚成一个 `State` 对象，里面**所有字段都明示**。每轮迭代结束要进下一轮时，**整体构造一个新 State** 替换旧的，不允许局部 mutation。这样你看到 `state.transition.reason === 'reactive_compact_retry'`，就立刻知道"哦上一轮是因为 prompt 太长触发了 compact，所以现在要重试"——状态变迁全在视野里。

他们的最终目标是把这个 loop 写成 Redux 风格的 `step(state, event, config) → newState`——纯函数，没有副作用，所有依赖参数化。**现在还没完全做到，但他们已经把 callModel / microcompact / autocompact / UUID 这 4 个最常 mock 的依赖抽出来了**，作为渐进式重构的第一步。

代码注释里有一句很有信息量的话："Deps 范围有意保持小（只 4 个），用来证明这个模式能 work。后续 PR 会把 runTools、handleStopHooks、queue ops 也搬进来。" 这是真实工程里渐进式重构的样子——**不是一次性重写，是先抠 4 个最常被 mock 的依赖出来，验证 pattern，再扩大**。

> **要背的话**：Claude Code 的设计目标是 pure reducer，State / Config / Deps 三层分离是中间形态。这是一个产品级 agent loop 的演进方向。

## 审美 #2：错误恢复像剥洋葱

朴素 agent 遇到错误就 throw 给用户。Claude Code 把错误分了 **5 层处理**，从内到外：

**第 1 层（最里面，在 streaming 中）**：模型容量限流了 → 切 fallback 模型重试整段。**用户看不到任何错误**，只看到一条 "Switched to Sonnet" 的小提示。

**第 2 层（流刚结束）**：模型说"上下文太长"或"输出 token 超了"——这种是**可恢复**的错误。先藏起来（withhold），等下面层尝试救援。如果救得了，UI 永远不会看到这个错误。

**第 3 层（withhold 之后）**：上下文太长 → 第一次 try：折叠重复内容（轻量）；不行再 try：把整个历史压成一句总结（激进）。两次渐进，先温和再激进。

**第 4 层**：输出 token 超了 → 把上限升到 64k 重试一次；还不行就发一条 user message 给模型："输出限额到了，直接接着说，别道歉别重述"。

**第 5 层（最外面）**：用户配的 stop hook 可以阻止结束、强迫再来一轮（比如配了"结束前必须跑 lint"）。

每一层只能 **试一次**——这个限制极其重要。代码注释里有一句话我希望你背下来：

> "这里曾经有一个无限循环：compact → 还是太长 → 错误 → stop hook 强制重试 → compact → ……烧了几千次 API call"

所以每层都加了一个 `hasAttempted` 类型的标志位，已经试过的恢复路径不能再试第二次。**这是一个铁律：恢复路径必须是单次的，否则就是死循环。**

> **要背的话**：错误分类 → 可恢复的先 withhold 不给用户看 → 渐进式恢复（温和优先）→ 每层 hasAttempted 防死循环。

## 两个加分项（不是必备但有就高级）

### Token Budget 续写

普通 agent："模型不调工具就停"。Claude Code："用户给了 100k token 预算的话，agent 没花到 90% 不许停"——会**主动注一条 user message 让它继续干**。但加了边际收益检测：连续 3 次每轮新增 token 都 < 500，判定 agent 在空转，强行停。

这个设计的精神：**用户付钱了就要做满活儿，但不能空转**。

### Streaming Tool Execution

普通流程：模型流完 → 解析 tool_use → 派工具 → 等结果。两段时间串行。

Claude Code：模型流到一半，每个 tool_use block 完整了**立刻派出去**，不等整个 message 流完。等模型流完，工具基本也跑完了。**省 30-50% 延迟**。

代价是要处理"工具被中断时的合成 tool_result"，因为 Anthropic API 要求每个 tool_use 必须配对一个 tool_result，否则 400。

> **要背的话**：streaming tool execution 是延迟优化，不是必备。它的本质是把"模型流式时间"和"工具执行时间"从串行改并行。

## 第 2 节小结

Claude Code 的设计哲学一句话：**集中式状态机派**，把复杂度摊开，朝 pure reducer 演进。

3 个最值得记的：
1. **State / Config / Deps 三分离**，是 pure reducer 的过渡形态
2. **错误恢复 5 层洋葱**，每层 hasAttempted 防死循环
3. **async generator 的真正好处不是流式，是中断语义和退出原因清晰**

---

# 第 3 节：OpenClaw 的"协议派"——把 loop 本身做成可插拔接口

第 2 节看到 Claude Code 把所有东西摊在一个文件里。**OpenClaw 完全相反**——它把 loop 本身做成一个**接口**，让插件去实现。这听起来抽象，但有非常具体的动机。

## 动机：core 不能知道 provider 存在

OpenClaw 的 AGENTS.md 第一条就写："**core stays extension-agnostic**"——核心绝对不能知道任何具体 provider 的存在。

为什么这么固执？因为 OpenClaw 想做长期产品、要支持几十种 provider。每出一个新 LLM 协议（OpenAI 时不时出新接口、Anthropic 也加新功能），如果 core 写死了某种实现，每次都要重构 core——风险大、回归测试难。改成**接口**后，新协议 = 新 extension 实现 = core 不动。

具体到 ReAct loop：你不能在 core 里写"对接 Anthropic API 的 loop"，必须写"loop 接口的协议"，让 anthropic extension、openai extension、codex extension 各自实现。

## 5 个 Phase 的生命周期

OpenClaw 把"一次 agent attempt"拆成 5 个阶段：

**Phase 1 — prepare**：根据请求参数装配 PreparedRun 对象。这一步还没真跑，只是把上下文对齐——resolve model、resolve tool list、读 cookies、检查权限等。可以失败，失败就直接 cleanup 退出。

**Phase 2 — start**：从 PreparedRun 启动一个 Session 对象，生命周期"正式开始"。Session 包含运行时状态（tool 调用历史、token 累计等）。

**Phase 3 — send**：在 Session 里执行真正的 ReAct loop。**这一步对应 Claude Code 的整个 1400 行**——所有 LLM 流式调用、tool dispatch、recovery 逻辑都在这里。但因为是接口，每个 extension 自己写一份。

**Phase 4 — resolveOutcome**：把 send 的原始结果分类。原始结果可能是"模型说完了"、"被用户中断了"、"超时了"、"模型挂了"。resolveOutcome 把这些原始信号映射成 4 个统一类别：completed / aborted / timed_out / error。**这一步是为了让上层（监控、UI）只关心 4 类 outcome，不关心具体 provider 怎么报错**。

**Phase 5 — cleanup**：清理资源。**这一步必须执行，即使前面失败也要 cleanup**。

调度器把这 5 个 phase 串起来跑。每经过一个 phase 边界就发一个 diagnostic event：started、phase 名、outcome、errorCategory、durationMs 等。这样**监控/debug/可观测性就和具体 harness 解耦了**——不管你接什么 provider，监控看到的都是同一种事件流，仪表盘是统一的。

## Cleanup 健壮性的细节（被很多人忽略）

如果 send 抛错，cleanup 也要跑，但 cleanup 自己抛错时**不能掩盖原始错误**。日志里两个错都要记，但向上抛的是原始错误。

为什么这点重要？很多代码 cleanup 失败时把原错吞了：

```
try { send() }
finally { try { cleanup() } catch {} }   // 把 cleanup 错吞了
```

这样 send 抛错被 finally 里的 cleanup 错盖住了，生产环境出 bug 你只看到 cleanup 错，根本不知道真正的问题。OpenClaw 用一个 cleanupFailed flag 处理：cleanup 失败也记日志，但不 mask 原错。

**这是个很小的细节但能区分 senior vs junior 工程师。** 面试时如果让你描述"健壮的 cleanup 怎么写"，说出"cleanup 错不能掩盖原错"是加分点。

## 真 loop 实现住在哪？

`harness.send()` 这一步对应 Claude Code 的整段 loop。但 OpenClaw 的代码组织里这一步**不在 core**——它在每个 extension 里。anthropic extension 里有一份 send 实现处理 Anthropic Messages API，openai extension 里有一份处理 Chat Completions，codex extension 里又一份处理 OpenAI Responses API。

**新协议来了？写一个新 extension 注册一个 harness 实现，core 不动**。这就是"协议派"的本质。

## Selection 机制：怎么决定用哪个 harness

有 N 个 harness 实现的话，**怎么决定当前请求用哪个**？OpenClaw 让每个 harness 实现一个 `supports(ctx)` 方法，返回它**能不能**处理当前请求 + 一个**置信分**。selection 模块拿所有 harness，调它们的 supports，按分排序选最高的。

举例：
- 当请求里 `provider == "anthropic"`，anthropic harness 返回 `{can: true, score: 100}`，其他返回 `{can: false}`，选 anthropic。
- 当请求是 Kimi（同时提供 OpenAI 兼容和 Anthropic 兼容两种 endpoint），openai-compatible 和 anthropic-compatible 两个 harness 都说 `{can: true}`，按 score 决出。

这是经典的 plugin discovery 模式。重点是：**core 不用 if/else 列举所有 provider，让 harness 自己声明能力**。新增 provider 不需要改 core。

## OpenClaw 的代价

我说了半天 OpenClaw 的好处，那它的代价是什么？

**首次实现成本高**。要写 lifecycle 协议、注册表、selection 逻辑、diagnostic event 类型、cleanup 健壮性、各种类型契约……这些只对接一家 provider 的项目都用不上。

我个人判断：如果你的产品长期会接 N 种 LLM 协议（>3 种），用 OpenClaw 风格；如果你只对接 1-2 家，用 Claude Code 风格更快、更直接。

## 第 3 节小结

OpenClaw 的设计哲学一句话：**协议派**，把 loop 本身做成可插拔接口。

3 个最值得记的：
1. **core 不能知道 provider 存在 → loop 必须是协议而非实现**
2. **5-phase lifecycle**（prepare → start → send → resolveOutcome → cleanup），cleanup 必须执行且不能 mask 原错
3. **plugin discovery 用 supports() + score**，core 不要列举所有 provider

---

# 第 4 节：Hermes 的"工程主义派"——14000 行单类的现实主义

第 3 节看到 OpenClaw 的高度抽象，第 4 节我们看完全相反的另一极：Hermes——一个 14000 行的单类，把所有 provider 兼容性问题用蛮力抹平。

听起来很丑。但实际上 Hermes 的工程价值很大，因为它处理过最多奇葩的真实 provider 行为。

## Hermes 的核心目标：让所有模型都能跑

Hermes 是 Nous Research 的产品，他们的核心目标是：**任何模型都能在 Hermes harness 上跑**——OpenAI、Anthropic、AWS Bedrock、本地 vLLM、Ollama、Kimi、Qwen、DeepSeek、xAI、Mistral、各种开源模型微调版本……

这个目标和 OpenClaw 不一样：
- OpenClaw 假设"长期接 N 种 provider 协议"——协议是有限的、可枚举的。
- Hermes 假设"任何看起来像 LLM 的东西我都能接"——要处理大量奇葩的实现差异。

所以 Hermes 不追求架构纯粹，**追求兼容性**。所有 provider 的怪癖都在那一个 14000 行的类里手工抹平。

## Transport 抽象：按"线协议"而非按 brand 分（最重要的洞察）

这一段是整个第 4 节的灵魂，**也是面试加分的关键洞察**。

你直觉以为：30 家 provider 要写 30 份代码。错。**实际上只有 4 种线协议（wire protocol）：**

1. **Anthropic Messages 协议**：Anthropic 自己 + 兼容它的第三方（MiniMax、DashScope、智谱）。
2. **OpenAI Chat Completions 协议**：绝大多数 provider 的默认协议，最广。
3. **OpenAI Responses 协议**：OpenAI 新版接口（codex 用）+ xAI + 部分新模型。
4. **AWS Bedrock Converse 协议**：AWS Bedrock 专用。

所以 Hermes 不为每家 provider 写一份代码，而是为每种**线协议**写一份 transport。30 家 provider 最终对应 4 个 transport 文件。剩下的差异（auth header、模型名格式、rate limit 行为）通过参数化处理。

## api_mode 的自动识别

Hermes 在用户没显式指定 api_mode 时，根据 `provider 名` + `base_url 域名` 自动识别走哪个 transport：

- 显式指定了 api_mode → 用，尊重用户意图
- `provider == "anthropic"` 或 hostname 是 `api.anthropic.com` → Anthropic Messages
- base_url 末尾是 `/anthropic` → 第三方 anthropic 兼容 endpoint
- hostname 是 `chatgpt.com` 且路径含 `/backend-api/codex` → Codex Responses
- hostname 是 `api.x.ai` → Codex Responses（xAI）
- hostname 以 `bedrock-runtime.` 开头 → Bedrock Converse
- 其他 → 默认 Chat Completions

**这个洞察一句话讲清楚**：你以为你在抽象 provider，其实你在抽象线协议。如果你认清楚这点，N 家 provider 不会让你写 N 份代码，会让你写 4 份。

## IterationBudget vs Token Budget

Claude Code 用 token budget。Hermes 用 iteration budget——直接限制"这个 agent 最多调多少轮 tool"。默认父 agent 90 轮，每个 subagent 50 轮。

为什么不用 token budget？两个原因：
1. **更容易理解**："这个 agent 最多跑 90 轮"比"这个 agent 最多花 100k token"对用户更直观。
2. **更适合做 cost cap**：你给某个 agent 100 轮限额，它最多调 100 次 LLM——这个数字可以预算，token 数难以预测。

**关键设计**：父和子的 budget 是**独立**的实例。这意味着子 agent 50 轮不计入父 agent 的 90 轮。这给了 subagent 一定独立性——主 agent 自己快用完时仍可以派子任务，不会因为父 budget 紧张就把子卡死。

但子和父用的是**同一个 IterationBudget 类**，方便做统一调试和 cost cap（你可以在外层包一层全局 budget）。

还有一个细节：**execute_code 这种 meta-tool 调用不消耗 budget，会被 refund**。理由是它不算"agent 决策的一轮"，只是 agent 的一次"批量动作"。这个细节体现了 Hermes 对真实使用模式的体察。

## 工具并行的"白名单 + 路径分析"模型（最值得偷的一段）

这是整个第 4 节最值得偷的一段，**也是面试时我最推荐你讲的一段**。

**问题**：Anthropic API 有 `parallel_tool_calls` 参数，让模型自己决定哪些工具能并行。但模型不知道哪些工具会改文件、哪些有共享状态——让它决定不安全。

**Hermes 的解法**：harness 层用 **3 层规则 + 1 个底线**判断。

**第 1 层：黑名单**。交互式工具（比如 `clarify`，需要问用户）永远不并行。理由是它们要打断主流程、和用户做 IO 交互，并行只会让 UI 错乱。

**第 2 层：白名单**。明确列出"只读且无共享状态"的工具，无条件可以并行。比如 `read_file`、`search_files`、`web_search`、`web_extract`、`session_search`、`vision_analyze`。**显式列出来**，新增工具默认不在名单里——这是关键，新工具进白名单要人工 review。

**第 3 层：路径分析**。对 `read_file` / `write_file` / `patch` 这类操作具体路径的工具，如果它们的路径**不在同一个子树里**，就可以并行。具体逻辑：把每个 tool_call 解析出来的路径规范化成绝对路径，然后两两比较是否有"祖先关系"——一个是另一个的前缀。

举例：
- `/a/b/c.ts` 和 `/a/b/d.ts` 不重叠（兄弟文件）→ 可以并行
- `/a/b` 和 `/a/b/c` 重叠（前者是后者的祖先）→ 不能并行
- 同一个文件 → 不能并行

**第 4 个底线**：**任何不确定都默认串行**。

JSON 解析失败？串行。  
参数不是 dict？串行。  
工具不在白名单也不在路径分析名单？串行。  
路径里有变量替换没解析出来？串行。

这是一种**保守的并行决策**——少数本可以并行的场景被串行了，但**永远不会因为并行导致数据竞争**。

我反复强调这点：**默认串行 vs 默认并行是工程哲学差异**。Hermes 选了前者，因为他们知道一个数据竞争 bug 在 production 出现一次就能让用户失去信任。

## JSON 修复：现实主义的代价

Hermes 还有一层 Claude Code 没有的代码：处理"模型给的 tool_call 参数是脏 JSON"。

**为什么需要这层**？因为 Hermes 要兼容本地小模型、各种微调的开源模型。**这些模型的 JSON 输出能力远不如 GPT-4 / Claude，给出半合法的 JSON 是常态**。

常见问题：
- 缺逗号
- 字符串里的引号没 escape
- unicode surrogate pair 错乱（`\uD800-\uDFFF` 范围的字符 `json.dumps` 会崩）
- 非 ASCII 字符被错误编码

**修复策略分两条**：
1. **先消毒**：替换非法 unicode（surrogate 字符替成 U+FFFD）、可选地剥掉所有非 ASCII。
2. **再尝试修复**：用启发式规则补缺失的引号、修复字符串里的 escape，把脏 JSON 转成合法 JSON。修复失败就当作"这次 tool_call 烂掉了"，注一个标记到 conversation 里继续，**而不是 crash**。

Claude Code 完全没有这一层，因为它只对接 Anthropic API，输出严格符合 schema。

**面试要点**：要对接小模型/本地模型时 JSON 修复层是必须的；只对接顶级商业 API 时不需要。这能体现你对"目标用户决定架构"的理解。

## 12 个 Callback：为什么和 Claude Code 反着来

Claude Code 用 async generator yield event。Hermes 用 callback——构造 AIAgent 时传入大约 12 个 callback：tool_progress、stream_delta、thinking、reasoning、clarify、step、status、tool_start、tool_complete、interim_assistant、tool_gen、background_review。

**为什么 Hermes 反着来**？因为它不只是 CLI——还要支持 Telegram、Discord、Slack、WhatsApp 等多个 gateway。每个平台有自己的渲染逻辑、关心的事件子集不同。

让 platform 层注入 callback 比让它消费 generator 简单：它**只关心自己关心的事件**，其他事件 callback 是 None 就跳过；不用写一个 dispatcher 把 generator 的 event 分发给各种处理器。

**这是一个接口风格根据使用场景选择的好例子**：
- 单一消费方（CLI/UI 一对一）→ async generator 更优雅。
- 多消费方且各自只关心子集 → callback 更直接。

不要僵化地说"async generator 一定优于 callback"。**看场景**。

## 第 4 节小结

Hermes 的设计哲学一句话：**工程主义派**，兼容压倒优雅。

3 个最值得记的：
1. **transport 按"线协议"而非"brand"抽象**，30 家 provider → 4 种 transport
2. **IterationBudget 比 token budget 更适合 cost cap**，父子 budget 独立
3. **工具并行用白名单+路径分析+保守兜底**，默认串行是工程哲学

---

# 第 5 节：三种哲学的本质对比

我们看完三家了，现在做对比。

## 一句话哲学

- **Claude Code 是"集中式状态机派"**：所有复杂度摊在一个文件里，朝着 pure reducer 演进。
- **OpenClaw 是"协议派"**：把 loop 抽象成 5-phase 接口，让 extension 实现。
- **Hermes 是"工程主义派"**：不追求纯粹，把所有 provider 兼容性手工抹平。

## 三种风格的 trade-off

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 添加新 LLM 风格 | 改 1400 行 loop | 写新 extension | 加 transport（4 选 1 已有） |
| 调试难度 | 状态全在视野里，相对易 | 跨 phase 跨 extension，难 | 在 14000 行类里找，难 |
| 上手成本 | 中（要懂大量 flag） | 高（要懂协议） | 中（直接 init 就用） |
| 代码量 | 1400 行核心 | 协议+harness=多文件 | 14000 行单类 |
| 可读性 | 高（流程线性） | 中（看协议要跳） | 低（类太大） |

## 选择标准

我提炼出一个简单的决策树：

**问题 1：你的目标 provider 数量？**
- 1-2 家 → Claude Code 风格
- 3-10 家且都是知名商业 API → OpenClaw 风格
- 10+ 家或包括本地/小/微调模型 → Hermes 风格

**问题 2：你优先关心什么？**
- 优雅、可演进、易理解 → Claude Code
- 长期可扩展、清晰边界 → OpenClaw
- 兼容、鲁棒、能跑通就行 → Hermes

**问题 3：团队规模？**
- 小团队（1-3 人）：Claude Code 或 Hermes，避免高度抽象
- 大团队（5+）：OpenClaw 的明确边界更适合并行开发

## 一个反直觉的观察

很多人会觉得 OpenClaw 的设计"最高级"——抽象、可扩展、有协议。但**真实工程里，Claude Code 的形态生命力可能最强**。

为什么？因为大多数项目的 provider 数量不会超过 3 个。在这个量级，**OpenClaw 的协议抽象是过度工程**——付出的成本（首次实现成本、跨 phase debug 成本）超过收益。

而 Claude Code 的"集中式状态机+朝 reducer 演进"正好命中"中等复杂度、长期演进"的场景。它从一个简单形态（while 循环）能逐步演化到复杂形态（多层 recovery、streaming tool exec），但代码组织方式不变——还是那个 generator 函数。

**这是软件工程的一个老道理**：抽象的成本是隐藏的，但很真实。OpenClaw 的协议派合适但贵；Hermes 的工程主义粗糙但稳；Claude Code 的集中式状态机看似不优雅，但**演进路径最平滑**。

---

# 第 6 节：8 条面试必背原则

读完前 5 节，浓缩成 8 条必背原则。**每条建议你能用 2-3 句话展开**，不是只记关键词。

## 原则 1：ReAct loop 的本质是状态机

朴素版只有 9 行（while 循环：调模型 → 调工具 → 调模型）；生产级别的 loop 在 1000-15000 行之间，多出来的代码是在解决 8 类工程问题：流式收 token、上下文压缩、错误恢复、工具并行安全、用户中断、预算管理、超长输出救援、脏 JSON 修复。

## 原则 2：流式 agent loop 用 async generator 优于 callback

真正的好处不是"流式"——回调也能流式。真正的好处是两个：第一，**中断语义干净**——用户中断时 generator 自动走 dispose 路径释放资源；第二，**退出原因明确**——generator 的 return 值带 reason 字段，调用方一看就知道为什么结束。但**多消费方场景**（不同平台/UI 各只关心子集事件）callback 更合适。

## 原则 3：错误恢复要分层 + 加 attempted flag

把错误按"是否可恢复"分类，可恢复的先 withhold 不立即 yield 给 UI；按"温和到激进"做多层恢复（先轻量压缩再重压缩、先调高 cap 再注入 recovery message）；**每层只能尝试一次，必须有 hasAttempted 标志位防止死循环**。这条铁律的反面教材是真实 bug：曾经因为没加 flag 导致 compact → 还是太长 → 错误 → stop hook 强制重试 → compact 的死循环烧了几千次 API call。

## 原则 4：Provider 抽象按"线协议"而非按 brand

30 家 provider 看起来不一样，但**实际只有 4 种线协议**（Anthropic Messages / OpenAI Chat Completions / OpenAI Responses / AWS Bedrock Converse）。抽象 transport 层时按协议分文件，而不是按 brand 分。识别协议的逻辑用 (provider 名, base_url 域名) 模式匹配。**这能把 N 份代码砍成 4 份**。

## 原则 5：Token budget 续写要带边际收益保护

不到预算就主动注入 nudge message 让 agent 继续干活；但加边际收益检测——连续 N 轮新增 token 极少（<500）时判定 agent 在空转，强制停。这个设计的精神是"用户付钱了就要做满活儿，但不能空转"。

## 原则 6：工具并行用白名单 + 路径分析，不要让 LLM 决定

用 3 层规则判断 + 1 个底线：(1) 黑名单（交互式工具不并行）；(2) 白名单（显式声明的只读工具可并行）；(3) 路径分析（操作不同子树的文件工具可并行）；**(4) 任何不确定都默认串行**。这是保守的并行决策——少数本可并行的被串行，但永不出数据竞争。**让 LLM 自己决定不安全**。

## 原则 7：状态分三层 — State / Config / Deps

State 是可变的循环状态（messages、各种 flag），每轮整体替换不允许局部 mutation；Config 是入口取一次的 immutable snapshot（sessionId、feature flags）；Deps 是依赖注入接口（callModel、microcompact 等），让测试可以注入 fake。这种分层是朝 pure reducer `step(state, event, config) → newState` 演进的中间形态。

## 原则 8：Loop 是"协议"还是"实现"是架构分水岭

如果 loop 是写死的实现（Claude Code 路线），扩展靠改 loop；如果 loop 是协议（OpenClaw 路线），扩展靠新 harness 插件。选哪个看你的长期 provider 数量预期：1-2 家用 Claude Code 风格更直接；3+ 家用 OpenClaw 风格更可扩展；10+ 家或包括本地小模型用 Hermes 风格的兼容主义。

---

# 第 7 节：5 个可以直接抄的具体模式

如果你现在要写自己的 agent loop，最直接可抄的 5 个具体模式：

## 模式 1：State 对象 + 每轮整体替换

把所有循环状态聚成一个 immutable 对象（messages、autoCompactTracking、recoveryCount 等），进入下一轮时**构造一个新对象赋值给 state**，不要散在多个变量里。这样 state 变迁全在视野里，debug 极方便。

## 模式 2：退出 reason 枚举

定义所有可能的退出原因：completed、aborted_streaming、aborted_tools、blocking_limit、model_error、prompt_too_long、hook_stopped、stop_hook_prevented、image_error、max_turns_reached……

把"为什么结束"显式编码到返回值里。telemetry、UI 显示、自动续写决策都受益。

## 模式 3：withhold + recover 模式

可恢复错误（prompt-too-long、max-output-tokens、media-size）**先藏起来不 yield 给 UI**，让恢复层先尝试。恢复成功 UI 永远不知道；恢复失败再 surface。这是用户体验上的大杀器。

## 模式 4：并行白名单 + 路径分析

直接照抄 Hermes 的 3 层判断 + 默认串行底线。这是经过生产验证的并行决策模型。

## 模式 5：Transport 按线协议分

识别你要支持的 provider 实际只有几种线协议（通常 2-4 种）。按协议分 transport 文件，而不是按 brand 分。auth header / model name / rate limit 这些 provider 差异通过参数化处理。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **三者的 system prompt 模板怎么组织**？personality / output style / context files 怎么编排？→ 模块"Prompt 工程"
- **compaction 具体算法**怎么实现（microcompact / autocompact / context collapse / snip 各是什么差别）？→ 模块"上下文压缩"
- **subagent 派出去后怎么回收结果、怎么共享 budget**？claude-code 的 coordinator/swarm/ultraplan 怎么协调？→ 模块"Subagent / Delegation"
- **StreamingToolExecutor 内部实现细节**？→ 模块"工具系统"
- **MCP 工具怎么动态加载到 toolset 里**？→ 模块"MCP"

这些会在后续模块逐个揭晓。先把第 1 节学透——它是后面所有模块的**坐标系**。

---

# 学习路径推荐

如果你之后要复习这一节：
1. **第一遍**：通读第 1~5 节，理解三种哲学。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述一遍。
3. **第三遍**：对照第 7 节的 5 个模式，用伪代码自己写一遍 ReAct loop 骨架。
4. **第四遍（实战）**：拿一个真实 agent 项目（比如自己的），按第 6 节原则审视它有没有踩坑。

第 1 节是后续所有模块的坐标系。学透这一节再进 #2 子代理 / 委托 模块。
