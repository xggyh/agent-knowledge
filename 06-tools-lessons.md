# 模块 6 教学版：Tool 系统架构一节一节讲

> 这是配套 `06-tools.md` 的**教学版**（与模块 1 风格对齐）。
>
> 模块 1 讲的是"一个 ReAct loop 怎么把 tool 派出去、把结果回灌"。
> 本模块讲的是更里面那一层：**tool 自己长什么样**——一个 tool 是怎么被定义、注册、生成 schema、验证参数、编码结果、显示给用户、又一边流式跑一边汇报进度的。
>
> 三个 harness 在这一层的差异比 ReAct loop 的差异更大，因为这一层离"产品"最近。

---

# 第 1 节：什么是 tool？为什么不是写一个函数就完了？

**核心问题：当 LLM 说 "我要调 read_file"，从这一刻到 "read_file 跑完"，背后到底要做几件事？**

朴素思路：tool 不就是一个函数吗？

```
def read_file(path):
    return open(path).read()
```

LLM 给个 path，调用 read_file，把返回值塞回上下文。结束。

但只要你试图把这个东西放进真实产品，你会发现一个 tool 至少要回答 **十几个独立的问题**：

| 问题 | 谁问的 |
|------|------|
| 这个 tool 接受什么参数？什么类型？哪些必填？ | LLM 需要一个 JSON schema 才知道怎么调 |
| 调用前要不要让用户批准？ | Permission 系统 |
| 这个 tool 会不会改文件？会不会发送外部消息？ | 沙箱判断 / 自动批准分类器 |
| 同一轮里两个 read_file 能并行吗？read_file 和 write_file 呢？ | Concurrency 控制 |
| 用户现在按 Esc 中断，正在跑的 tool 是直接 cancel 还是让它跑完？ | UI 中断语义 |
| 跑出来 200KB 文本怎么办？塞回上下文炸窗口怎么办？ | 输出预算 |
| 输出里有图片怎么办？multimodal 内容怎么塞？ | 结果编码 |
| 跑到一半要不要给用户看进度？ | 流式 UI |
| 跑完了要不要在终端里渲染一个"读了 N 行"的小 chrome？要 verbose 时怎么显示？ | 多种渲染模式 |
| 跑挂了，用户看到的是 raw error 还是友好 message？ | Error UI |
| 模型在 stream 时还没把参数流完，UI 是等参数齐了再渲染还是边流边渲染？ | partial input 渲染 |
| 这个 tool 是不是 MCP 来的？是不是某个 skill 透明转发的？ | tool source 标记 |

**这十几个问题，就是为什么三个 harness 的 tool 抽象都不只是"一个函数"——它们都是某种"接口/协议/类"，里面声明了 5-30 个字段或方法。**

把这些问题归成 6 类，就是 tool 系统的标准骨架：

```
       ① 定义层（什么参数、什么输出 schema）
              ↓
       ② 元信息层（read-only? destructive? concurrency-safe? source?）
              ↓
       ③ 验证 + 权限层（参数合法吗？这次允许调吗？）
              ↓
       ④ 执行层（call(input) → output / progress 流）
              ↓
       ⑤ 结果编码层（output → tool_result block，带不带图片，超长怎么办）
              ↓
       ⑥ 展示层（UI 渲染：调用前/进度/结果/拒绝/错误）
```

**每个 harness 都要在这 6 层上做选择**：把它做成 class、object、还是 plain dict？schema 是手写还是从代码推？验证是 zod 还是手工？结果编码统一接口还是 ad-hoc？UI 嵌进 tool 还是抽到外面？

第 2-4 节看三家分别怎么填这 6 层。

---

# 第 2 节：Claude Code 是怎么填那 6 层的——把 30+ 个职责焊在一个对象上

Claude Code 把 tool 抽象成一个 TypeScript object 类型，**里面有 30 多个字段**——读那个类型定义本身就是一节面试课。

## 审美 #1：fat interface，把所有责任摊在一个对象上看

普通工程师会本能想拆：把执行抽出来叫 ToolExecutor，把渲染抽出来叫 ToolRenderer，把 schema 抽出来叫 ToolSchema，再用一个 ToolRegistry 把它们串起来。

Claude Code **故意不拆**。每个 tool 是一个 plain object，里面同时有：

- 一个 zod schema 描述输入
- 一个 zod schema 描述输出（可选）
- 一个 `call()` 异步函数跑实际逻辑
- 一个 `description()` 给 LLM 看的工具描述
- 一个 `prompt()` 给 system prompt 用的工具说明
- 一堆 `is*()` 标志：`isEnabled`、`isReadOnly`、`isConcurrencySafe`、`isDestructive`、`isOpenWorld`、`requiresUserInteraction`...
- `validateInput`（参数合法性，不显示 UI）
- `checkPermissions`（决定要不要弹权限框，里面塞 tool-specific 逻辑）
- `mapToolResultToToolResultBlockParam`（把 typed output 编码成 Anthropic API 的 tool_result block）
- 五六个 React 组件：`renderToolUseMessage`（调用前）/`renderToolUseProgressMessage`（运行中）/`renderToolResultMessage`（结果）/`renderToolUseRejectedMessage`（拒绝）/`renderToolUseErrorMessage`（错误）/`renderGroupedToolUse`（同种 tool 并行多个时的合并视图）
- `getActivityDescription`（spinner 转的时候显示"Reading foo.ts"）
- `getToolUseSummary`（compact 模式下显示一行摘要）
- `extractSearchText`（transcript 里搜索这个 tool 输出时返回什么）
- `userFacingName` / `userFacingNameBackgroundColor`（终端里显示的名字+底色）
- `interruptBehavior`（用户中断时该 cancel 还是 block）
- `isSearchOrReadCommand`（是搜索/读取类，UI 里能折叠）
- `getPath`（如果是文件类工具，返回操作路径——给权限和 hook 用）
- `preparePermissionMatcher`（hook 的 if 条件用这个匹配 pattern）
- `toAutoClassifierInput`（auto-mode 安全分类器看到这个 tool 会变什么样）
- `backfillObservableInput`（这个特别奇怪，下面专门讲）
- `maxResultSizeChars`（输出超过多少字符就持久化到磁盘）
- `isMcp` / `isLsp` / `isTransparentWrapper`（来源/包装类型标记）
- `shouldDefer` / `alwaysLoad`（ToolSearch 相关：要不要被延迟加载）
- `searchHint`（一行关键词描述，帮 ToolSearch 在 keyword 模式找到它）
- `aliases`（重命名后旧名继续可用）

这个 fat interface **30+ 字段** 不是"一开始就这么设计的"，是迭代多年后**每个真实需求都长成了一个字段**。

为什么 Claude Code 选择这种"什么都往里塞"的设计？

> **核心理由**：tool 是产品的最外层接触面。每个用户行为（点击、Esc、verbose 切换、transcript 搜索、auto-mode）都要 tool 报告自己的状态。**与其把状态分散到 N 个 registry 里查，不如让 tool 自己作为单一信息源**——查 tool 对象就够了。

## 审美 #2：buildTool 提供安全默认值，让常见 tool 不用写 30 个字段

如果每个 tool 都要写 30 个字段，工程师会疯。Claude Code 的解法是 `buildTool()` 函数：

它实质上是个加了类型魔法的 `{...DEFAULTS, ...def}`。`DEFAULTS` 里有 7 个字段的安全兜底：
- `isEnabled` 默认 `true`
- `isConcurrencySafe` 默认 `false`（**fail-closed**，不知道就当不安全）
- `isReadOnly` 默认 `false`（**fail-closed**，不知道就当会写）
- `isDestructive` 默认 `false`
- `checkPermissions` 默认 `{behavior: 'allow'}`（让上层 permission 系统兜底）
- `toAutoClassifierInput` 默认 `''`（auto-mode 看不到这个 tool）
- `userFacingName` 默认 = tool name

**注意"fail-closed"哲学**：不写 `isConcurrencySafe` 的 tool 默认不并发，不写 `isReadOnly` 的 tool 默认会写。这是安全设计——**忘记声明 = 最保守**。

> **要背的话**：Claude Code 的 fat tool interface 是"真实需求的纪念碑"——30+ 字段不是过度工程，是迭代沉淀。`buildTool` 提供 fail-closed 默认值让常见工具 6-10 行就能写完。

## 审美 #3：backfillObservableInput——为什么需要这个奇怪的钩子

这是 Claude Code 一个**特别值得讲的设计**。

考虑这个场景：模型调 `Read({"file_path": "~/foo.ts"})`。流程是：
1. 模型给出 input，**这个 input 直接作为 tool_use block 写进 transcript / hooks 看到 / canUseTool 看到**。
2. Read tool 内部把 `~/foo.ts` 展开成 `/Users/bytedance/foo.ts` 真正去读。

问题是：
- transcript 看到的是 `~/foo.ts`
- 内部读的是 `/Users/bytedance/foo.ts`
- 用户配的 hook allowlist 写的是 `/Users/bytedance/*` 这种绝对路径

**结果是 hook 觉得"这个 path 不在 allowlist"，给 deny 了，但其实它读的就是 allowlist 里的路径**。这是个典型的"normalize 时机"bug。

Claude Code 的解法是 `backfillObservableInput(input)` ——一个**幂等的 mutator**，在 observer（transcript / hooks / canUseTool / PreToolUse）看到 input **之前**被调用，把"模型层面的 input"改成"真实生效的 input"。

关键设计：
- 调用 backfillObservableInput 用的是 **input 的副本**——原始 API-bound input 永远不动。这点很重要：原始 input 不动才能保留 prompt cache hit。
- 必须**幂等**——重放消息时多次调用结果一致。
- 不在 hook/permission 返回 updatedInput 时再次应用（那种情况是上层主动改了 input，不应该再 backfill）。

**这个钩子的本质**：tool 内部的 normalization（path expand / relative→absolute / 默认值填充）必须在 observer 看到之前发生，否则 observer 看到的世界和 tool 实际跑的世界不一致，会出 normalize-时机 bug。

> **要背的话**：当你的 tool 在执行前要做参数 normalization（path 展开、默认值填充），**不要只在 call() 里做**——还要在 observer 看到 input 之前 backfill 一份，否则 hook/transcript 会用错路径做决策。

## 审美 #4：streaming tool execution——边流边派

这点和模块 1 已经讲过的"streaming tool execution"对应，但模块 1 讲的是 loop 怎么在流式时把 tool 派出去；本节讲的是 **派出去之后那个 executor 内部怎么并发**。

Claude Code 有一个 `StreamingToolExecutor` 类（约 530 行），**它的核心是一个有限状态机**：每个 tool 在执行队列里有 4 种状态：`queued` / `executing` / `completed` / `yielded`。

执行规则有 3 条：

**规则 1：concurrency-safe 的可以并行，但不能和非 concurrency-safe 的混跑**。具体逻辑：
- 当前 executing 列表为空 → 任何 tool 都能开跑
- 当前 executing 全是 concurrency-safe，新 tool 也是 concurrency-safe → 加入并行
- 否则等

**规则 2：order 在非 concurrency-safe 时必须保留**。如果遇到一个非 concurrency-safe 的 tool，前面没跑完，**就不能跨过它去跑后面的**——即使后面那些 tool 可以并行。

**规则 3：错误传染只在 BashTool 之间**。这点超级有意思。Bash 错误会触发 `siblingAbortController.abort('sibling_error')`，让所有还在跑的兄弟 Bash 进程（subprocess listen 这个 signal）立刻死。**但 read/web 等独立工具的错误不会触发这个**——一个 read 失败不应该 nuke 整个并行批次。

为什么单单 BashTool 这么特殊？因为 Bash 命令有**隐式依赖链**：`mkdir x && cd x && touch y` 三条命令并行跑时，第一条挂了后两条没意义。其他工具大多是独立的。

**这是个细节但非常工程主义**：parallel error semantics 不是一刀切，而是按 tool 类型差异化。

> **要背的话**：streaming tool executor 的 4 状态机（queued/executing/completed/yielded）+ 严格保序（非 concurrency-safe 阻塞后续 yield）+ Bash 专属的 sibling error 取消，三件事合起来才是一个生产级并行执行器。

## 审美 #5：大输出预算——双重防线

LLM 上下文有限，tool 输出可能很大（grep 一个大仓库出 200KB 文本是常事）。Claude Code 用**双重防线**：

**第一层：per-tool 阈值**。每个 tool 在定义里写 `maxResultSizeChars`，超过就持久化。FileReadTool 设 `Infinity` 表示**永不持久化**——理由超有意思：Read 自己就有 maxTokens 限流，把它的输出再持久化到一个文件让模型再 Read 是循环。这种领域知识必须 tool 自己声明。

**第二层：per-message aggregate budget**。一轮对话产出的所有 tool_result 加起来如果超过总预算（默认 200K 字符），harness 会**主动选最大的几个非持久化结果挤到磁盘**直到总量降到预算下。

第一层是 tool 作者的声明；第二层是 harness 兜底。**两层都有时机问题**：

- 持久化决策**必须 deterministic**——同样 input 的同样 message，跨多次重放（resume / microcompact / fork subagent）必须做出**字节级一样的决策**，否则 prompt cache 失效。
- Claude Code 用一个 `ContentReplacementState` 数据结构存"哪些 toolUseId 被持久化了 + 替换文本是什么"，跨 turn 复用。**replacement 文本是存下来的而非派生的**——这样改了 preview 模板也不会 bust cache。

**为什么持久化优于截断？** 截断是单向损失：模型再要看就要不到了。持久化保留全文 + 给模型一个文件 path——模型可以决定要不要 Read 它读全文。

> **要背的话**：tool 输出预算两层（per-tool 阈值 + per-message aggregate）。持久化优于截断，决策必须 deterministic 才能保 prompt cache。replacement 文本存 byte-for-byte 而非派生。

## 审美 #6：tool_use_summary 旁路生成——haiku 在主流期间的偷跑

这是个特别精致的设计，**面试可以加分讲**。

场景：用户在手机 app 里看 agent 干活。agent 跑了一批 tool（比如 read 了 5 个文件、grep 了 3 处、改了 1 个），手机里的 progress 行不能显示 8 个 tool name，要显示一个总结："修复 UserService 的空指针"。

普通做法：用主模型生成总结。但主模型还在思考下一步该干嘛——不能拿来生成 progress label。

Claude Code 的做法：**派 Haiku 旁路生成**。在主 loop 跑 tool 的间隙，把刚刚跑完的一批 tool（name + 截断到 300 字符的 input + 截断到 300 字符的 output）发给 Haiku，附一段 system prompt：

> "Write a short summary label describing what these tool calls accomplished. It appears as a single-line row in a mobile app and truncates around 30 characters, so think git-commit-subject, not sentence."

返回一个 30 字符以内的过去时短句。Haiku 是**便宜+快**，几百 ms 跑完。

**为什么这个设计高级**：
1. 不阻塞主 loop——主模型继续干活，summary 在背景生成。
2. 失败完全降级——summary 是非关键的，挂了 catch 住、log 一下、返回 null，UI 显示原 tool name 即可。
3. 便宜——Haiku 比 Sonnet 便宜 10x，summary 这种轻活完全够。
4. 用户感知极强——progress 行从"Read, Read, Grep, Edit"变成"修复 UserService NPE"，**让用户觉得 agent 知道自己在干嘛**。

**这个模式可以泛化**：当主模型忙着主任务、UI 需要一个"低优先级总结"时——派一个便宜模型并行跑，结果丢了也无所谓。

> **要背的话**：tool_use_summary 旁路是用便宜模型在主流期间生成"非关键 UI 文案"的经典模式。30 字符过去时短句，git-commit-subject 风格，挂了静默降级。

## 第 2 节小结

Claude Code 的 tool 系统一句话：**一个 tool = 一个 fat object，30+ 字段把执行/权限/UI/分析/MCP 全焊在一起**。

5 个最值得记的：
1. **fat interface 不是过度工程，是迭代沉淀**——每个字段都是一个真实产品需求
2. **buildTool 提供 fail-closed 默认值**——`isReadOnly` / `isConcurrencySafe` 不声明默认 false，鼓励显式
3. **backfillObservableInput 解决 normalize-时机 bug**——副本 mutate，幂等，原始 input 不动保 prompt cache
4. **maxResultSizeChars + per-message aggregate budget 双重防线**，持久化优于截断
5. **tool_use_summary 用 Haiku 旁路生成 UI 文案**，主 loop 不阻塞

---

# 第 3 节：OpenClaw 的"协议派"——把 tool 拆成 descriptor + executor + availability

第 2 节看到 Claude Code 把 30+ 字段焊在一个对象上。**OpenClaw 完全相反**，它把 tool 拆成三个独立概念：

## 三层分离：descriptor / executor / availability

OpenClaw 的核心 type 叫 `ToolDescriptor`，里面只有 schema 层信息：

- `name` / `title` / `description`
- `inputSchema`（plain JSON Schema 对象，不是 zod）
- `outputSchema`（可选）
- `owner`（这个 tool 是 core 自带、还是某 plugin 给的、还是某 channel 给的、还是某 MCP server 给的）
- `executor`（这个 tool 实际在哪跑——同样 4 种来源）
- `availability`（什么条件下这个 tool 可见，下面专门讲）
- `annotations`（杂项 metadata）
- `sortKey`（排序用）

**注意没有的东西**：没有 `call()` 函数。没有 `render*` 组件。没有 `validateInput`。没有 `checkPermissions`。没有 isReadOnly 之类的 flag。

这些"动态行为"全在另一处实现。Descriptor 里**只有静态声明**。

为什么这么设计？因为 OpenClaw 的 core **不能知道任何具体 tool 的存在**——同模块 1 第 3 节讲的"core stays extension-agnostic"。每个 tool 由 plugin / channel / MCP server / core 子系统提供，**core 只看 descriptor**。具体的 `call()` 通过 `executor` ref 派回去。

Owner 和 executor 的几种 ref 看起来很解耦：
- `{kind: "core", executorId: "..."}`
- `{kind: "plugin", pluginId: "...", toolName: "..."}`
- `{kind: "channel", channelId: "...", actionId: "..."}`
- `{kind: "mcp", serverId: "...", toolName: "..."}`

**这套设计的好处**：core 看到一个 tool descriptor，不需要知道它实际是 plugin 里的某个函数还是 MCP server 上的远程调用——dispatch 的时候按 ref 路由就行。

## availability 表达式：声明式可见性

OpenClaw 把"这个 tool 现在能不能用"变成了一个**声明式表达式**。每个 tool 的 availability 是一个 expression，可以是：

- `{kind: "always"}`（永远可见）
- `{kind: "auth", providerId: "github"}`（需要某 auth provider）
- `{kind: "config", path: ["foo", "bar"], check: "non-empty"}`（需要 config 中某 path 有值）
- `{kind: "env", name: "OPENAI_API_KEY"}`（需要某 env var）
- `{kind: "plugin-enabled", pluginId: "..."}`（需要某 plugin enabled）
- `{kind: "context", key: "...", equals: "..."}`（需要某运行时 context 匹配）

**这些信号可以组合**：
- `{allOf: [...]}`（全部满足）
- `{anyOf: [...]}`（满足任一）

举例：browser tool 的 availability 可能是 `{anyOf: [{kind: "env", name: "BROWSERBASE_API_KEY"}, {kind: "plugin-enabled", pluginId: "playwright-local"}]}` ——意思是有 cloud 凭据**或**本地 playwright 装好都能用。

planner 用这个 expression 评估每个 tool，把 plan 拆成两份：
- `visible[]`：满足条件，会暴露给 LLM
- `hidden[]`：不满足，附带 diagnostic 解释为什么

**为什么这设计很好**：
1. 声明式表达式可以**在不实例化 tool 的情况下评估**——你不用 import plugin runtime 就知道一个 tool 在当前 config 下能不能用。
2. **诊断友好**——为什么某个 tool 看不见？看 hidden[].diagnostics 里的 reason+message 就知道是缺哪个 key。
3. **测试友好**——availability 评估是纯函数，构造 mock context 测各种组合极简单。

OpenClaw 的 AGENTS.md 里有一句话很对应这个设计：**"manifest-first control plane; targeted runtime loaders"**。意思是先看 manifest（descriptor）做控制面决策，等到真要执行时再加载 plugin runtime。

## 三家在 availability 上的对比

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 可见性怎么判断 | `isEnabled()` 是函数，运行时调 | 声明式表达式，纯数据 | `check_fn` 是函数，TTL 30s 缓存 |
| 评估开销 | 每次调一次 | 只读数据 | 30s 缓存内零开销 |
| 测试 | mock isEnabled | 构造 mock context | mock check_fn |
| 诊断 | 黑盒 | 白盒（diagnostic 里有原因） | 黑盒 |

**审美差异一句话**：Claude Code 用过程式（每个 tool 自己写一段 isEnabled 代码），OpenClaw 用声明式（数据描述条件），Hermes 用过程式 + 缓存（避免重复 probe Docker / Modal SDK）。

## 5 种 owner，4 种 executor——不止 plugin

OpenClaw 把 tool 来源细分成：

- **core**：自带工具（read/write/bash 等）
- **plugin**：通过 plugin SDK 注册的（包括第三方）
- **channel**：来自具体 channel 的能力（telegram 的"send sticker"action 也是个 tool）
- **mcp**：MCP server 上的工具

**channel 类型很特别**——一个 telegram channel 可以暴露 channel-specific 的 actions（发图、发地理位置）作为 tool。这让 channel 不只是"输出层"还能是"工具层"。

> **要背的话**：OpenClaw 的 tool 系统三层分离（descriptor 静态/executor 动态/availability 声明式），核心目的是让 core 不需要知道任何具体 tool。声明式 availability 表达式可在不加载 plugin runtime 的情况下评估可见性。

## OpenClaw 的代价

代价和模块 1 一样：抽象成本前置。要写 plan 类型、availability 表达式 evaluator、planner、不重名校验、ToolPlanContractError 体系...这些只对接 1-2 家 provider 的项目都用不上。

但回报也清晰：当你要支持几十个 plugin、每个 plugin 暴露几个工具、availability 各不相同时，**这套架构让你的 control-plane 决策不需要触碰 runtime**。新 plugin 装上来，core 完全不用改。

## 第 3 节小结

OpenClaw 的 tool 系统一句话：**descriptor / executor / availability 三层分离，把"这个 tool 是什么"和"这个 tool 怎么跑"和"这个 tool 何时可见"切开**。

3 个最值得记的：
1. **descriptor 是静态数据，不含 call()** —— core 只看数据，dispatch 通过 owner/executor ref
2. **availability 是声明式表达式 + 组合子（allOf / anyOf）** —— 可在不加载 plugin runtime 时评估
3. **owner ref 5 种来源（core / plugin / channel / mcp）**，让 channel 也能贡献 tool

---

# 第 4 节：Hermes 的"工程主义派"——self-registration + dict-based + 老朋友的体察

第 3 节看到 OpenClaw 的高度抽象。Hermes 又是另一极：tool 是**plain Python dict + 模块级 register 调用**，没有 class，没有泛型，没有声明式 availability。

但 Hermes 在这一层有 Claude Code 和 OpenClaw 都没有的东西：**对真实模型行为的体察**——脏 JSON 修复、schema sanitize、tool guardrails 防 loop。

## self-registration：让"装一个 tool"变成"放一个 .py 文件"

Hermes 的 tool 注册模式是这样的：每个 tool 文件（比如 `tools/file_tools.py`）在**模块顶层**调 `registry.register(...)`。这意味着只要 import 那个模块，tool 就自己进了 registry。

启动时，`discover_builtin_tools()` 扫描 `tools/*.py` 目录，**用 AST 静态判断**这个文件是不是有顶层 `registry.register(...)` 调用——避免 import 那些纯辅助模块。然后 import 所有"真正的 tool 模块"，副作用就是每个 tool 自己注册进去。

**为什么用 AST 而不是直接 import 所有 .py**？因为 import 一个文件可能很慢（playwright 导入 5 秒、torch 导入 2 秒）。AST 扫描"这个文件有没有 register 调用"几毫秒就完成。

**这是 Python 生态典型的"依赖收集"模式**——靠模块 import 的副作用注册。比 Claude Code 的"中心 tools.ts 列举所有 tool"灵活，但牺牲了静态可见性（你光看 registry.py 不知道有哪些 tool，要扫整个 tools/ 目录）。

注册时传的字段：
```
register(name, toolset, schema, handler, check_fn, requires_env,
         is_async, description, emoji, max_result_size_chars)
```

10 个字段。和 Claude Code 的 30 个字段对比少很多——因为 Hermes 没有 React UI，UI 渲染是另一套（callback 拼字符串）。

`schema` 是一个 OpenAI 格式的 plain dict（type / properties / required），不是 zod 也不是 JSON Schema 一等公民——就是个 dict。

**这个设计的特点是简单粗暴**——注册一个 tool 用一行代码：

```
registry.register(name="read_file", toolset="file",
                  schema=READ_FILE_SCHEMA, handler=_handle_read_file,
                  check_fn=_check_file_reqs, emoji="📖",
                  max_result_size_chars=100_000)
```

## toolset 概念：组合管理而非单个 tool 管理

Hermes 不让用户开关单个 tool，而是开关 **toolset**——一组相关 tool 的集合。比如 `toolset="file"` 包含 read/write/patch/search_files 四个；`toolset="browser"` 包含 browser_open/click/type/snapshot 等十几个。

`hermes tools enable browser` / `disable browser` 是一组操作。理由是：**单个 tool 开关粒度太细，用户记不住** —— "我要不要开 search_files？我要不要开 patch？"——大多数情况要的是一整个能力域（"我要能浏览器化"）。

**toolset 还有自己的 check_fn**：browser toolset 的 check_fn 探测 playwright 装没装、Modal 装没装。失败了整个 toolset 的工具都隐藏。这个 check_fn 结果有 30 秒 TTL 缓存——避免每次 dispatch 都 probe Docker daemon。

## tool dispatch：Python 风格的简单粗暴

Claude Code 用 async generator 流式 yield update。OpenClaw 通过 executor ref 路由。Hermes 直接 `entry.handler(args, **kwargs)` 一把调过去——所有错误 catch 住，转成 `{"error": "..."}` JSON 字符串。

**为什么 Hermes 能这么简单**？因为 Hermes 的 tool 大多不需要流式 progress UI——CLI 模式不画那种花哨进度条；多 gateway 模式（Telegram/Discord）有自己的渲染层处理。所以 tool 只要返回最终结果字符串就行，不需要 yield 流。

但是有些 tool 确实需要进度（比如 web search、subagent 派遣）。Hermes 的解法是 callback——构造 AIAgent 时注入 12 个 callback（在模块 1 第 4 节讲过），tool 内部直接调 callback 报告进度。callback 是 None 就跳过。

**这是 callback vs generator 的又一个例子**：Hermes 选 callback 是因为它的消费场景多元（CLI / Telegram / Discord 各自要不一样的进度展示）；让 platform 注入自己关心的 callback 子集，比让所有 platform 都解析一个统一的 generator stream 简单。

## schema_sanitizer：现实主义补丁层

这是 Hermes 在 tool 系统里**最有工程价值**的一段，**面试可以单独讲**。

问题：Hermes 要支持各种本地/小/微调模型。这些模型的 tool-call schema 解析能力比 GPT-4/Claude 弱很多——它们用 grammar-based parsing（llama.cpp 的 GBNF），对 schema 形状很挑：

- `{"type": "object"}` 没有 properties → 拒绝
- `"type": ["string", "null"]` 数组形式 → 只接受单 string
- `anyOf`/`oneOf` 顶层组合 → 拒绝
- `"additionalProperties": "object"` 这种 MCP server 输出的奇形怪状 → 崩
- 嵌套的 `{"type": null}` → 崩

这些 schema 在 OpenAI/Anthropic API 上能跑，但 llama.cpp 直接 HTTP 400。

Hermes 写了一个 `schema_sanitizer.py`：在把 tool schemas 发给后端**之前**，深拷一份，把所有已知的 hostile 形状转成 LLM 后端能接受的形状：
- 把 nullable union 折叠回非空分支
- 把 `type: [X, "null"]` 拉平成 `type: X`，加 `nullable: true` 提示
- 给 `{"type": "object"}` 没 properties 的塞个空 properties
- 把顶层的 `anyOf/oneOf/allOf/enum/not` 整段剥掉
- 把 bare-string schema（`"object"`）替换成最小有效 dict

**为什么这层在 Claude Code 没有**？因为 Claude Code 只对接 Anthropic API——schema 只走 Anthropic 一条路，无脏数据问题。

**这层的精神**：你的"schema"在 LLM provider 之间的兼容性是真问题，不是理论问题。要支持小模型/本地模型，必须在 schema 出门前过一遍消毒。

## tool_guardrails：防止 LLM 在工具上打转

这是 Hermes 另一段**Claude Code 没有的东西**：检测 LLM 是不是在 tool 上空转。

观察到的真实失败模式：
- 模型连续调同一个 tool 同一个参数 5 次都失败（"我要 read /foo.ts" → ENOENT → "我要 read /foo.ts" → ENOENT → ...）
- 模型反复调 idempotent tool 拿同样结果，没有从结果学到东西（"我要 search xxx" → 0 结果 → "我要 search xxx" → 0 结果 → ...）
- 模型调 mutating tool 但参数完全相同（"我要 patch /foo.ts 把 A 替换成 B" → 不存在 A → 又调一次 → 仍不存在 A）

Hermes 把 tool 分两类：**idempotent**（read/search/web_search 等）和 **mutating**（terminal/write/patch/memory/send_message 等），针对不同类别有不同阈值：
- 同一 tool + 同一参数失败 N 次 → 警告（默认 N=2）
- 同一 tool + 同一参数失败 M 次 → 硬停（默认 M=5，且 hard_stop_enabled=true 才生效）
- idempotent tool 重复调没新进展 → 警告/硬停

**值得注意**：硬停默认关，warn 默认开。**默认温和**——CLI/TUI 用户得到一个 nudge ("你好像在打转，要不换个思路？") 但不会被强制中断；只有显式开 hard_stop 才生效。

这个设计的精神：**LLM 偶尔会陷入"把同样的事再做一遍"的退化模式**——人在累的时候也会。harness 层应该有**外部观察者**告诉 LLM "你卡住了"，而不是指望 LLM 自己发现。

> **要背的话**：tool guardrails 是 LLM 反复打转的检测器。idempotent vs mutating 分类、warn-then-hard-stop、默认硬停关。**外部 observer 检测 loop 比指望 LLM 自检靠谱**。

## 大输出三层防线

和 Claude Code 一样，Hermes 也有大输出处理，但分了**三层**：

**第 1 层：tool 内部预截断**。比如 search_files 自己控制返回行数；read_file 拒绝 > 100K 字符的请求要求 offset+limit。这是 tool 作者控制。

**第 2 层：per-result 持久化**。tool 返回后，超过 `max_result_size_chars`（注册时声明）就把全文 SCP 到 sandbox 里 `/tmp/hermes-results/{tool_use_id}.txt`，model 看到的是 preview + 路径。

**第 3 层：per-turn aggregate budget**。一轮中所有 tool result 加起来超 200K 字符就强制把最大的几个 spill 出去。

第 2-3 层和 Claude Code 几乎一样，**精神都来自同一个洞察**：截断丢信息不可逆，持久化丢信息可逆（model 可以读回）。

但有一个 Hermes 特有的细节：**写到 sandbox 而非 host**。因为 Hermes 的执行 substrate 是 Docker / Modal / SSH 等远程沙箱，结果文件要在沙箱里才能让后续 read_file 读到。Claude Code 写本地是因为它直接在 host 跑。

## 第 4 节小结

Hermes 的 tool 系统一句话：**dict-based + self-registration + 现实主义补丁层（脏 schema 消毒、loop 检测、三层输出预算）**。

3 个最值得记的：
1. **self-registration via AST 扫描** —— 模块 import 副作用注册，用 AST 避免 import 慢模块
2. **schema_sanitizer 是兼容小模型的必备层** —— llama.cpp/GBNF 不接受 nullable union / 顶层 anyOf
3. **tool_guardrails 检测 LLM loop** —— idempotent vs mutating 分类，warn-then-hard-stop，默认温和

---

# 第 5 节：三家的本质对比

## 一句话哲学

- **Claude Code 是"fat object 派"**：30+ 字段焊在一个 tool object 上，把 tool 当成产品的最外层接触面
- **OpenClaw 是"协议派"**：descriptor / executor / availability 三层分离，core 只看数据
- **Hermes 是"工程主义派"**：plain dict + self-register，外加脏 schema 消毒和 loop 检测

## 6 个维度的横向对比

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| Tool 抽象 | TS object 类型，30+ 字段 | descriptor 类型（数据），executor 引用，availability 表达式 | Python dict + ToolEntry，10 字段 |
| Schema 类型 | zod schema（强类型推导） | 手写 JSON Schema dict | 手写 OpenAI 格式 dict |
| Schema 生成方式 | zod 推导 + describe | 完全手写 | 完全手写 |
| 注册机制 | tools.ts 中心列举 + 条件 import | 通过 plugin manifest 加载 | self-registration via AST 扫描 |
| 验证机制 | zod safeParse + validateInput 钩子 | 由 executor 自己处理 | 由 handler 自己处理 |
| 结果编码 | mapToolResultToToolResultBlockParam（强类型） | 由 executor 决定 | 直接返回 string，handler 内部 json.dumps |
| 流式执行 | StreamingToolExecutor 4 状态机 | 主要靠 executor 实现 | 简单 dispatch 一把调，progress 走 callback |
| 并行决策 | 每个 tool 自己声明 isConcurrencySafe | descriptor 的 annotations | 模块 1 提到的白名单 + 路径分析（在 loop 里） |
| 大输出预算 | per-tool maxResultSizeChars + per-message aggregate（持久化） | 没看到统一抽象 | 三层（tool 内 / per-result / per-turn） |
| Schema 消毒 | 不需要（只对接 Anthropic） | 需要时 plugin 自己处理 | 集中的 schema_sanitizer | 
| Loop 检测 | 部分在 query layer | 不明显 | 集中的 tool_guardrails |

## 选择标准（继续模块 1 的决策树思路）

**问题 1：你的 tool UI 复杂度？**
- 极简 / CLI 文本 → Hermes 风格（plain dict + handler 返字符串）
- 多模态 / 图形终端 / 交互式批准 → Claude Code 风格（render* 系列方法）
- 多端 UI（mobile / web / channel）→ OpenClaw 风格（descriptor + 动态渲染层）

**问题 2：你的 tool 来源数量？**
- 1 类（自带 + 少量 MCP）→ Claude Code 风格够用
- 2-3 类（自带 + plugin + MCP）→ OpenClaw 风格的 owner ref 收益开始显现
- 4+ 类（自带 + plugin + channel + MCP + ...）→ OpenClaw 风格必须

**问题 3：你的目标 LLM 多样性？**
- 只对接 1 家商业 API → 不需要 schema sanitizer
- 多家商业 API → schema sanitizer 是 nice-to-have
- 含本地/小/微调模型 → schema sanitizer 是 must-have（Hermes 风格）

**问题 4：你的 tool 是否会重复跑？**
- agent 跑 1-2 步任务 → 不需要 loop 检测
- agent 跑长任务 / 自动续写 → tool guardrails 必须

## 一个反直觉的观察

很多人会觉得 OpenClaw 的"descriptor / executor / availability"分离最干净。但**实际写一个新 tool 时，Claude Code 的 fat object 反而最快**——因为所有字段都在一个对象里，IDE 自动补全告诉你还能写什么。

OpenClaw 的解法在**只跑 core 的人**眼里很优雅，但写 tool 的 plugin 作者要在 4-5 个文件之间跳：descriptor 在哪、executor 在哪、availability expression 在哪、UI render 在哪。

**这是抽象的成本——分离意味着多文件、多模块边界、IDE 跳转开销**。

Hermes 的 plain dict 风格其实最快——10 个字段一行 register，handler 写一个 def，完事。但代价是缺类型——传错 schema 形状只在运行时报错。

**没有银弹**：选哪种取决于你的迭代场景。如果 tool 多但变化少，OpenClaw 的强分离合适；如果 tool 不多但每个有大量产品需求（render / progress / permission），Claude Code 的 fat object 合适；如果 tool 主要是动态来源（用户配 N 个 MCP），Hermes 的 self-registration 合适。

---

# 第 6 节：8 条面试必背原则

## 原则 1：Tool 不是函数，是产品的最外层接触面

一个生产级 tool 至少要回答十几个独立问题：schema、permission、并发、中断、输出预算、UI 渲染、source 标记、partial input 显示、auto-mode 分类、多模态结果...这些不是过度工程，是迭代沉淀。**fat interface 在 tool 这层往往是合理选择**——把所有职责焊在一个对象上让 IDE 自动补全告诉你"还能写什么"。

## 原则 2：fail-closed 默认值是安全设计

`isReadOnly` 不声明默认 `false`、`isConcurrencySafe` 不声明默认 `false`、`isDestructive` 不声明默认 `false`。**忘记声明 = 最保守**——tool 默认会写、默认不并发、默认有破坏性。这样新增 tool 不会因为忘了声明而出数据竞争或绕过权限审批。

## 原则 3：backfillObservableInput 解决 normalize-时机 bug

如果 tool 内部要 normalize 参数（path 展开、相对→绝对、默认值填充），**仅在 call() 里做不够**——还要在 hook / transcript / canUseTool / PreToolUse 看到 input 之前 backfill 一份。否则 hook 用未展开的 path 做 allowlist 决策，结果和 tool 实际跑的不一致。**用副本 mutate，原始 input 不动保 prompt cache，必须幂等**。

## 原则 4：Schema 编码方式按 LLM 多样性选

只对接 1 家商业 API：用 zod / TypeBox 推导，强类型，无消毒层。多家商业 API：仍可推导，加 cross-provider 变形（输出 schema 时按 provider 各自规则）。含小模型/本地模型/微调模型：**必须有 schema sanitizer**——折叠 nullable union、剥顶层 anyOf、补 missing properties——否则 llama.cpp/GBNF 直接 HTTP 400。

## 原则 5：大输出双重防线 + 持久化优于截断

per-tool maxResultSizeChars（tool 自己声明阈值）+ per-message aggregate budget（harness 兜底）。**截断单向损失，持久化双向**——保留全文给磁盘，model-facing content 替换成 preview + 路径，模型可以决定要不要再 read 全文。**持久化决策必须 deterministic**：同样 input 在重放/fork 时做出 byte-identical 决策，否则 prompt cache bust。replacement 文本要存而非派生。

## 原则 6：Tool 来源应该 typed，至少 4 类

不要把 tool 都视作"自带"。生产级 harness 至少要区分：
- **core**（harness 自带）
- **plugin/extension**（第三方加的）
- **mcp**（MCP server 上的远程工具）
- **channel/integration-specific**（特定平台的 actions）

每种 source 有不同的 lifecycle、auth、错误处理、UI 标识。**用 discriminated union ref**（kind 字段 + source-specific 字段）让 dispatch 路由清晰。

## 原则 7：Tool guardrails 要外置而不靠 LLM 自检

LLM 会反复调同一参数同一 tool 然后失败——loop 退化。**指望 LLM 自己发现自己卡住不靠谱**。harness 层应该是 external observer：
- 区分 idempotent（read/search）和 mutating（write/patch）tool
- 同 tool 同参数失败 N 次 → warn；M 次 → 可选 hard stop
- 默认温和（warn 开 / hard stop 关）——CLI 用户得到 nudge 而非强制中断

## 原则 8：Tool 用 Haiku 旁路生成 UI 文案是模式

主模型忙着主任务时，UI 需要"低优先级总结"（progress label / commit message draft / activity description）——派一个便宜模型并行生成，丢了无所谓，挂了静默降级。**用 git-commit-subject 风格的 system prompt**："过去时短句，省略冠词连接词，30 字符以内"。这个模式可以泛化到任何"非关键 UI 文案"场景。

---

# 第 7 节：5 个可以直接抄的具体模式

## 模式 1：buildTool with fail-closed defaults

把所有 tool 写成 plain object 经过一个 `buildTool({...})` 工厂。工厂提供 fail-closed 默认值（isReadOnly=false / isConcurrencySafe=false / checkPermissions=allow）。让 tool 作者只写 5-10 个 override 就有完整 tool。**关键：default 是 fail-closed，不是 permissive**。

## 模式 2：lazySchema for circular import

zod schema 定义里如果引用其他 tool 的常量，会有循环依赖。Claude Code 的 `lazySchema(() => z.object(...))` 把 schema 包成 thunk，第一次 access 时才求值。tool 定义里 `get inputSchema() { return inputSchema(); }` getter 化暴露——Schema 体里的 import 时机就和 tool 模块加载时机解耦了。

## 模式 3：descriptor + executor ref split

如果你预期工具会从多个来源（plugin / MCP / channel）来：把"工具是什么"（descriptor，纯数据）和"工具在哪跑"（executor ref，dispatch 路由）分开。Core 只看 descriptor 做规划/可见性/UI，执行时按 executor.kind switch 路由。**新增 source 不用改 core**。

## 模式 4：per-result 持久化 + per-message aggregate budget

两层防线，**不要只做一层**：
- 第 1 层：每个 tool 注册时声明 `maxResultSizeChars`，超过就把全文写到磁盘/sandbox，content 替换成 preview + 路径
- 第 2 层：一轮所有 tool_result 加起来超总预算就 spill 最大的几个

实现关键：用 stable state（toolUseId → replacement string 的 Map），跨 turn 复用决策保 prompt cache。

## 模式 5：schema_sanitizer 函数管道

把 schema 出 LLM 之前过一个 sanitizer：
```
def sanitize(schema):
    schema = collapse_nullable_unions(schema)
    schema = strip_top_level_combinators(schema)
    schema = ensure_object_has_properties(schema)
    schema = drop_pattern_format_keywords_in_strict_mode(schema)
    return schema
```
即使你现在只对接顶级 API，**这个函数空跑也无害**；接小模型时立刻派上用场。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **MCP tool 怎么动态注入 schema、怎么处理 tool name 冲突、怎么响应 list_changed 通知**？→ 模块 "MCP"
- **Skill tool 怎么把 markdown 文档当成 tool 暴露给 LLM**？→ 模块 "Skills"
- **AgentTool / Task tool 怎么把 subagent 派遣包装成一个普通 tool 调用**？→ 模块 "Subagent / Delegation"
- **Permission 系统的具体规则匹配怎么算**（preparePermissionMatcher 返回的 closure 怎么用，wildcard 路径怎么匹配）？→ 模块 "Approval Gate / Permission"
- **Hooks 在 tool 执行前后是怎么 inject 的**（PreToolUse / PostToolUse / 失败 hook）？→ 模块 "Hooks"
- **Sandbox / runtime backend 怎么影响 tool 执行**（local vs Docker vs Modal 时 tool handler 看到什么 environment）？→ 模块 "Execution Substrate"

这些会在后续模块逐个揭晓。

---

# 学习路径推荐

如果你之后要复习这一节：
1. **第一遍**：通读第 1~5 节，理解三种哲学。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述。重点是原则 3（backfillObservableInput）和原则 7（tool guardrails）——这两个面试时最容易被深挖。
3. **第三遍**：参照第 7 节的 5 个模式，在自己项目里写一个 demo tool，跑通"声明 → 注册 → 调用 → 渲染"全链路。
4. **第四遍（实战）**：找一个 LLM 在你项目里反复调失败的真实场景，加一层 tool guardrails 试试。

记住贯穿全节的核心：**tool 是产品的最外层接触面**。它不只是个函数——它是 LLM 和你的产品/系统之间的协议层。每个字段都是产品需求长出来的。
