# 模块 7 教学版：MCP 集成一节一节讲

> 这是配套 MCP 模块的教学版。
> - 风格对齐 `01-react-loop-lessons.md`：叙事化、可背诵、按节推进。
> - 三家：Claude Code（TS）、OpenClaw（TS）、Hermes Agent（Python）。

---

# 第 1 节：MCP 是什么——一句话讲清楚

**MCP（Model Context Protocol）是 Anthropic 在 2024 年底推开的开放协议，目的是让外部进程作为「工具/资源/提示」的提供方接入 agent**。它解决的是一个非常具体的工程问题：你写了一个 agent，agent 想用 GitHub 的 API、Slack 的 API、文件系统、数据库……每加一种就要在 agent 里写一段适配代码。**MCP 把这个适配从 agent 里搬出去，变成一个独立进程**。

进程之间用 JSON-RPC 2.0 走标准方法 (`initialize`、`tools/list`、`tools/call`、`resources/list`、`resources/read`、`prompts/list`、`prompts/get`)，传输层可以选 stdio、SSE、Streamable HTTP、WebSocket，agent 这边只需要会说协议，**不需要知道服务方具体是 GitHub 还是 Slack**。

讲到这里你会问：那 MCP 和「插件系统」有什么区别？区别在两点：

第一，**MCP 是跨 agent 的开放协议**。同一个 GitHub MCP server 既能被 Claude Code 用，也能被 Cursor、Continue、Zed、Cline、你自己写的 agent 用。它不是某家 agent 的私有 SDK，是行业事实标准。

第二，**MCP 进程是隔离的**。它和 agent 主进程跨进程通讯——崩了不会拉死 agent，环境变量不共享，权限是独立的。这是 plugin 永远做不到的。

但这个表述还没完。**MCP 在用户视角下不是「协议」，是「工具」**——用户在 Claude Code 里看到的不是 "MCP 协议"，是 `mcp__github__create_issue` 这种带前缀的工具名混在内置工具里。这就引出了贯穿本节的核心张力：**MCP 是协议，但 LLM 看到的是工具**。三家 harness 的所有设计选择，都是在调和这个张力。

---

# 第 2 节：为什么需要 MCP——和「内置工具」的根本区别

要理解 MCP 的设计，得先想清楚它替代了什么。

朴素 agent 的工具是这么注册的：你写一个 `read_file` 函数、一个 `bash` 函数、一个 `web_search` 函数，全部塞到 agent 的工具列表里。每加一个工具，agent 代码就长一行。这种叫**内置工具**。

内置工具的好处显而易见：调用零开销（同一个进程一次函数调用）、错误可控（异常都在 try/catch 里）、类型安全（编译期检查）。**但有四个致命缺点**：

第一，**生态封闭**。你公司有个内部 Jira 系统，你想让 agent 能查 Jira，必须等 agent 厂商支持。永远等不到。

第二，**升级强耦合**。GitHub API 改了一次签名，agent 整版要重新发——因为 GitHub 适配是编译进 agent 的二进制里。

第三，**权限失控**。一个内置工具崩了能拉死整个 agent；一个内置工具拿到了你的所有环境变量；写一个新内置工具需要改 agent 源码，没有沙箱可言。

第四，**冷启动臃肿**。你装了一个 agent，里面已经塞了 GitHub、Slack、Jira、PagerDuty、Notion、Linear……各家适配代码。你只用 GitHub，剩下全是死重。

MCP 一次解决这四个问题：**新功能由第三方写一个 server 进程发布到 npm/PyPI，用户在配置文件里写一行 server 启动命令，agent 启动时拉起这个子进程，通过 stdio JSON-RPC 拉取它能提供的工具列表，把工具暴露给 LLM**。

这个设计有个反直觉的代价：**调用每一个 MCP 工具都要经过一次 JSON-RPC 序列化 + 跨进程通讯**。比内置工具慢，比 HTTP 慢（HTTP 至少有连接复用，stdio 还多一层管道）。但工程界没人在乎这点延迟——50ms 的额外开销在一个会跑几十秒的 agent 任务里可以忽略。**真正在乎的是开放、隔离、按需**。

> **要背的话**：MCP 不是为了快，是为了开放、隔离、按需。它换来的开放生态比一两百毫秒延迟珍贵得多。

---

# 第 3 节：三种集成姿态——Claude Code 的「全套」、OpenClaw 的「双向」、Hermes 的「客户端」

三家 harness 都做 MCP，但实现的姿态完全不同。这一节是地图。

## Claude Code：全套客户端，把 MCP 当成一等公民

Claude Code 的 MCP 子系统大约 22 个文件、12000 行代码。是三家中最重的。它把 MCP 当成「外部能力的标准入口」——MCP 服务可以来自 6 种 scope（local、user、project、dynamic、enterprise、claudeai、managed），传输协议支持 stdio、SSE、HTTP、WebSocket、SDK in-process、claude.ai proxy 共 6 种，连接状态有 5 种（connected、failed、needs-auth、pending、disabled），还有 OAuth、XAA（Cross-App Access）、token 自动刷新、断线指数退避重连、动态 elicitation（server 反过来问 client 一个问题）。

它甚至把自己的 Computer Use（控制鼠标键盘的能力）和 Chrome 控制都做成了**进程内 MCP server**——agent 进程内部跑一个 MCP server，再用一对内存管道（InProcessTransport）当客户端和服务端的传输层。功能内嵌但接口对齐 MCP 标准。这是一个很有趣的「dogfooding」：他们自己最重要的两个能力都走 MCP 协议，证明 MCP 真的能当一等公民。

## OpenClaw：双向，但重点在「server 侧」

OpenClaw 的 MCP 子系统才 12 个文件、2300 行——比 Claude Code 小一个数量级。但读它你会发现一个反转：**OpenClaw 这部分代码主要不是「连接 MCP server」，而是「自己当 MCP server」**。

具体说，OpenClaw 提供两种 stdio MCP server：

- 第一种把 OpenClaw 的多平台 channel 能力（Telegram、Discord、Slack、iMessage 等）暴露为 MCP server。这样别的 agent（比如官方 Claude Code）就能通过 MCP 协议「借用」OpenClaw 的多端能力——别人就能在 Claude Code 里发 Telegram 消息了。
- 第二种把 OpenClaw 自己的插件工具（比如向量记忆插件的 memory_recall）暴露为 MCP server，让 ACP 协议的下游 agent 调用。

至于「连接外部 MCP server」的客户端能力，OpenClaw 把它放在 agents 目录下面（按 transport 拆成 stdio transport、http transport、统一 resolver），逻辑也比 Claude Code 简洁很多——支持 stdio、SSE、Streamable HTTP 三种传输，没有 OAuth，没有 5 状态机（连接成功就是成功，失败就直接报告，没有「需要授权」这种中间态）。

这个组织方式说明 OpenClaw 的姿态：**MCP 是双向的桥，但我更关心把自己的能力 expose 出去给生态用**。这和它做「多 platform、多 provider」的产品定位匹配——它要让自己成为 hub。

## Hermes：纯客户端，纯实用主义

Hermes 的 MCP 是单文件 3400 行 Python。架构上和它的 ReAct loop 同款风格：**所有逻辑都堆在一个文件里，但每个细节都有真实生产经验**。

它支持 stdio、Streamable HTTP、SSE 三种传输，做了 OAuth（核心 OAuth 流程 632 行加 token 管理 607 行），做了断线重连，做了 sampling（server 反向请求 LLM 完成）。最有趣的是它做了三件 Claude Code 没做的事：

- **环境变量过滤**：只把 `PATH`、`HOME`、`USER`、`LANG`、`SHELL`、`TMPDIR`、`XDG_*` 这些「无害基线」传给 stdio 子进程，所有 API key 必须用户在 server 配置里显式写 `env:` 才会传进去。这是为了防止 agent 主进程的环境变量泄漏到不可信的第三方 MCP 子进程。
- **错误信息脱敏**：MCP 工具报错时，错误文本里如果有 `ghp_*`、`sk-*`、`Bearer ...`、`token=`、`API_KEY=` 这样的模式，全部替换成 `[REDACTED]` 再返回给 LLM。
- **工具描述扫描**：MCP 工具的 description 字段会被扫一遍，看是不是混了 prompt injection（"ignore previous instructions"、"you are now a..."、`curl http://...`、`base64.b64decode`、`exec(...)`）。命中就 WARNING 日志，不阻止——但留痕。

**这套是生产环境真正会被攻击之后才长出来的代码**。说明 Nous Research 的人吃过亏。

## 三种姿态对比

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 主要角色 | 全套 client + 把内部能力做成 in-proc server | server 侧为主 + 简洁 client | 纯 client |
| 代码量 | 12000 行 | 2300 行（server 侧）+ 1500 行（client 侧） | 3400 行单文件 + 1200 行 OAuth |
| 状态机 | 5 状态 | 2 状态（连或不连） | 主要 connected + 重连中 |
| 传输 | stdio/SSE/HTTP/WS/SDK/proxy | stdio/SSE/streamable-http | stdio/streamable-http/SSE |
| 杀手锏 | scope 6 层 + OAuth + XAA + 进程内 server | 把自己变成生态供给方 | 安全脱敏（env/error/desc 三层） |

> **要背的话**：三家做 MCP 的姿态不同——Claude Code 用它做能力入口、OpenClaw 用它做能力出口、Hermes 用它做安全输入。同一协议，三种价值定位。

---

# 第 4 节：动态加载——MCP 工具列表为什么必须运行时拉

朴素 agent 的工具列表是**编译时**确定的——一个数组，里面是 `[ReadFile, Bash, WebSearch, ...]`。MCP 把这个改成**运行时**确定的：agent 启动后才知道连了哪些 server、每个 server 暴露了哪些工具。

这个改动有四个连锁后果：

第一，**启动慢了**。agent 启动时要拉起所有 stdio 子进程、和它们 handshake、调 tools/list、把工具描述聚合好。一个 npm 包安装的 stdio MCP server 第一次启动可能要 10 秒（npm 解压加 node 加载加协议握手）。Hermes 默认连接超时 60 秒——这暗示真实世界这个数有多大。

第二，**工具列表不稳定**。MCP server 可以随时通过 notifications/tools/list_changed 通知 client「我的工具列表变了」（比如 OAuth 后多了几个工具，或者动态生成的工具新增）。client 必须重新拉。Claude Code 专门有一个回调监听这个通知，触发整个工具列表重新计算。

第三，**prompt cache 友好性破了**。这是最致命的——LLM 调用的 system prompt 里有完整工具定义；prompt cache 是按 prefix 算的；工具列表变一变，prefix 就变，cache 全 miss。Anthropic API 的 prompt cache 命中率一旦掉到 80% 以下，token 成本翻 2-3 倍。

第四，**LLM 上下文胀了**。30 个 MCP 工具每个 1KB JSON Schema，就是 30KB 的 system prompt——光工具描述就吃掉两万 token。

针对第三和第四个问题，**Claude Code 引入了一个非常巧妙的机制：deferred tools + ToolSearch**。

逻辑是这样的：MCP 工具默认**不进 system prompt**——只把工具名（不含描述、不含 schema）以一个 `<system-reminder>` 或 `<available-deferred-tools>` 块的形式注入给模型，告诉它「这些名字的工具存在，但要用得先调 ToolSearch 拿 schema」。

模型如果决定要用某个 MCP 工具，就调内置 `ToolSearch` 工具，参数是 `select:slack_send_message`。ToolSearch 这时才把那个工具的完整 JSON Schema 取出来塞进 result，模型下一轮就能正常调用。

这个设计的好处：

- **system prompt 短了**——内置工具的完整 schema 始终在；MCP 工具只占一个名字。
- **prompt cache 友好了**——MCP 工具列表变化只影响 deferred-tools 注入块的位置，schema 不影响 prefix。
- **代价是 1-2 轮多余调用**——模型第一次用某个 MCP 工具要先 ToolSearch。但工具一旦被 ToolSearch 拿出来，schema 就在 conversation 里了，后续调用没额外成本。

**MCP 工具默认 deferred，但能通过 `_meta['anthropic/alwaysLoad']` 显式 opt-in 到「立即加载」**——server 作者如果觉得自己的工具高频、必须立刻可用，可以在 metadata 里标这个。同时 `_meta['anthropic/searchHint']` 给 ToolSearch 的关键词搜索提供提示词。

这是 MCP 协议作者和 agent 作者深度配合才能玩出来的设计。Hermes 和 OpenClaw 都没做——它们直接把 MCP 工具完整 schema 塞 system prompt。**Claude Code 的这一招，本质上是承认了 MCP 工具列表的「动态性」会破坏 LLM API 的 prompt cache，然后用一层间接来弥补**。

> **要背的话**：MCP 工具列表是动态的，会破坏 prompt cache。Claude Code 用「deferred + ToolSearch」把 schema 推迟到模型真正要用时才加载，省 token 也保 cache。这是一个产品级才会遇到的问题，但解法可以照抄。

---

# 第 5 节：命名空间冲突——MCP 工具和内置工具同名了怎么办

把工具列表搞动态了，下一个问题立刻浮出来：**MCP 工具和内置工具撞名怎么办**？

举个具体场景：你已经有内置 `Write` 工具（写本地文件），你装了一个 `mcp-server-filesystem`，它也暴露了一个 `write_file`。LLM 看到 system prompt 里有两个「写文件」工具，怎么选？更糟糕的：如果两个都叫 `Write`（不带前缀），LLM 调谁？

三家给出了三种不同的解法：

**Claude Code：双下划线前缀 + 「永不撞内置」**

Claude Code 用 `mcp__<serverName>__<toolName>` 格式给所有 MCP 工具加前缀。`buildMcpToolName('github', 'create_issue')` 出来是 `mcp__github__create_issue`。

第一个细节是 **server 名要先 normalize**——MCP 协议允许 server 名包含点、空格、各种字符（比如 claude.ai 的 connector 就叫 `claude.ai Slack`）。但工具名要符合 LLM API 的 `^[a-zA-Z0-9_-]{1,64}$`，所以非法字符全替换成下划线。

第二个细节是 **解析时按 `__` 分两次**——`mcp__my__server__tool` 拆成 `mcp` / `my` / `server__tool`，server 名只取一段，剩下的是工具名。这有个**已知 bug**：如果 server 名本身含 `__`（比如 `my__server`），会解析错误。代码里直接加了一段 comment 说「这种情况罕见，先不管」。

第三个细节是 **权限规则匹配用全名**：用户在 settings 里写 `deny: Write` 不会误命中 `mcp__filesystem__write_file`，因为权限校验调用 `getToolNameForPermissionCheck` 拿到的是 `mcp__filesystem__write_file` 而不是 `Write`。这是一条非常关键的安全语义——**MCP 工具能不能覆盖同名内置工具的权限规则，是一个安全漏洞维度**。Claude Code 选择「不能」。

第四个细节是 **SDK 模式可以 opt-out 前缀**——如果 server 是「SDK in-process」类型且 `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` 环境变量为真，工具用原名注册，**这种模式下 MCP 工具可以覆盖同名内置工具**。给的理由是 SDK 用户明确知道自己在做什么、想用 MCP 实现自定义版本的内置工具。

**Hermes：低分隔符 + 字符替换**

Hermes 用「mcp 加一个下划线加 server 名加一个下划线加 tool 名」的格式（单下划线，不是双下划线）。命名规则也简单粗暴：把所有非字母数字下划线的字符全部替换成下划线，包括连字符、点都不放过。

举例：服务器 my-api、工具 fetch.data 最终注册成 mcp_my_api_fetch_data。

这种方案的弱点是**命名空间撞了不报警**——两个不同 server 的工具 normalize 之后同名时会硬撞，后注册的覆盖前面的。但因为 Hermes 的设计是 Python 注册中心动态注册，这种撞名场景在文档里要求用户自己规避。

**OpenClaw：双下划线 + 撞名加序号**

OpenClaw 用「safeServerName 加双下划线加 safeToolName」格式，但**带撞名探测**——拼名字的函数维护一个 reserved 集合（包含所有内置工具名加已注册的 MCP 工具名）。如果新工具撞了已有名字，自动加 -2、-3 后缀直到不撞。

它还设了硬上限：工具全名不超 64 字符（LLM API 限制）、server 名前缀不超 30 字符、超长就截断。

OpenClaw 在命名相关代码里有一句很值得学的注释：「无法修复命名冲突：上面的冲突后缀是顺序相关的」——它知道自己的撞名 fallback 是顺序敏感的（先注册的工具不带后缀，后注册的带 -2），但显式接受这个不完美：相比 Hermes 静默覆盖，至少 OpenClaw 给后注册的工具一个独立名字。

**对比小结**：

| 维度 | Claude Code | Hermes | OpenClaw |
|------|-------------|--------|----------|
| 前缀格式 | `mcp__server__tool` | `mcp_server_tool` | `server__tool`（无 mcp 前缀） |
| 分隔符 | `__` | `_` | `__` |
| 撞名处理 | 不会撞内置（前缀强制） | 后注册覆盖（无警告） | 自动加序号 |
| 权限隔离 | 强（用全名做 key） | 弱 | 中 |

> **要背的话**：MCP 工具命名前缀有三派——「mcp 前缀派」（Claude Code）、「server 前缀派」（OpenClaw）、「下划线宽松派」（Hermes）。最重要的不是符号选择，是**权限规则匹配时用全名而不是裸名**——否则 MCP 工具能绕过内置工具的 deny 规则，是安全漏洞。

---

# 第 6 节：连接状态机——为什么需要 5 种状态

第 4、5 节解决了「工具列表怎么进 LLM」，第 6 节回到下层：**MCP server 进程本身在 agent 视角是什么状态**？

Claude Code 在类型定义里给 MCP 连接定义了 5 种状态：

1. **`pending`**（连接中）——已经在尝试连，但还没建立 session。带一个 `reconnectAttempt` 字段（重连第几次）。
2. **`connected`**（已连）——握手完成、capabilities 已知、可以调用。
3. **`needs-auth`**（需授权）——server 返回了 401 / OAuth 流程没完成。这个状态不是 failed，是「等用户操作」。
4. **`failed`**（失败）——连接失败且不是认证问题。带一个 `error` 字符串。
5. **`disabled`**（已禁用）——用户主动关掉了，不会尝试连。

为什么需要 5 种？换问法：朴素方案下你只会写两种——`connected` 和 `not connected`。但这立刻不够用，因为：

- `not connected` 里需要区分「**临时**没连成（会重试）」和「**永久**失败（别再试了）」——重试和不重试的策略完全不同。
- `not connected` 里还要区分「**应用问题**（重启会好）」和「**用户问题**（要交互）」——前者重试有意义，后者重试只会反复弹错误对话框。
- `not connected` 里还要区分「**用户主动关闭**」和「**系统自动关闭**」——前者要保留用户意图、不能 silent 重连。

5 个状态正好覆盖这四个差异：
- pending 是「正在重试」（临时）
- failed 是「永久失败」
- needs-auth 是「等用户授权」
- disabled 是「用户关了」
- connected 是「成功」

最有意思的是 **`pending` 状态的隐藏作用**。Claude Code 的 ReAct loop 里有一个字段叫 hasPendingMcpServers，它的值就是「当前 MCP 客户端列表里有没有任何一个状态是 pending 的」。这个布尔值会传到 query layer。它的意思是「**还有 MCP server 没连好**」。如果有，agent 在派发 tool call 之前会做一些保护——比如不要急着把当前可用工具列表当作权威列表传给 LLM（因为 30 秒后可能又会多 5 个工具）、不要 cache prompt（cache 会在工具列表稳定后失效）。

这是一个非常生产级的小细节：**异步连接状态会泄漏到主循环**。三家里只有 Claude Code 把它做出来了。Hermes 在工具发现入口里直接同步等所有 server 连完才返回——简单但启动慢；OpenClaw 用 lazy session 模型（要用时才连），所以根本没有「pending」概念。

`pending` 状态还配合**指数退避重连**：第一次 1 秒后重试，第二次 2 秒，第三次 4 秒……上限 60 秒，最多重 5 次。重连时状态卡在 `pending`，UI 上显示「Reconnecting (3/5)」——用户能看到正在干啥。

> **要背的话**：MCP 连接状态需要 5 种是因为「失败」要分四类（临时/永久/等用户/用户主动关）。其中 pending 状态会泄漏到 ReAct loop——hasPendingMcpServers 是一个生产级 agent 才会遇到的字段。

---

# 第 7 节：Auth、Scope、降级——产品级 MCP 的三个深水区

最后一节讲三个深水区，都是单一 demo 项目永远不会遇到的。

## 7.1 Auth：OAuth 不是「功能」，是「全栈麻烦」

MCP server 越多越大，越来越多需要 auth。stdio 服务器靠环境变量传 token（`GITHUB_PERSONAL_ACCESS_TOKEN`），但 SSE/HTTP 服务器没法走环境变量——必须走 OAuth 2.0。

Claude Code 的 OAuth 文件是 2465 行——比许多公司的整个 OAuth client SDK 还长。它处理：

- **Discovery**：MCP server 第一次返回 401 时，client 要发现它的 OAuth 配置（issuer、authorization endpoint、token endpoint、scopes）。MCP 用 OAuth 2.1 的 `/.well-known/oauth-authorization-server` 标准。
- **Dynamic Client Registration**（DCR）：client 没预注册的话，可以现场注册一个 client_id。这是 OAuth 2.0 RFC 7591。
- **PKCE**：移动端/CLI 没有 client_secret 的安全位置，必须用 PKCE 防 code 被偷。
- **Local callback server**：用户授权完跳转回 localhost 的某个端口的 /callback 路径，client 起一个 HTTP server 接 code。端口必须是空闲的——所以有专门的 findAvailablePort 函数扫端口。
- **Token storage**：tokens 必须存在 OS keychain 里，不能存明文。Claude Code 用 macOS Keychain / Windows Credential Manager / libsecret。
- **Refresh on 401**：tool 调用返回 401 时，client 自动 refresh token 重试一次。但要小心**惊群效应**——30 个 server 同时 401，30 次并发 refresh 会撞死 Anthropic 的 rate limiter。Claude Code 有 lockfile + memoize 串行化 refresh。
- **XAA（Cross-App Access）**：这是 SEP-990 标准，让 MCP server 能验证「这个调用来自一个被信任的 IdP 用户」。Claude Code 实现了一整套 IdP token 缓存 + 共享在多个 server 间。

**Hermes 的 OAuth 实现只有 632 行——少了 75%**。它做了 PKCE、做了本地 callback、做了文件系统的 token 存储（不是 keychain）、做了刷新——但没做 XAA、没做 dynamic client registration、没做并发 refresh 串行化。**够用但不够商业级**。

OpenClaw 完全没做 OAuth——它的客户端只支持 stdio 和裸 HTTP+预设 header。理由是 OpenClaw 的客户端 MCP 主要给「自己的插件」用，OAuth 走插件层（每个 provider 插件自己处理）。这是一个职责划分的选择：MCP 子系统不背 OAuth，留给上层。

## 7.2 Scope：6 层配置怎么合并

Claude Code 的 MCP server 配置可以来自 7 个 scope：local、user、project、dynamic、enterprise、claudeai、managed。这 7 个 scope 在 config 加载逻辑里按一个具体规则合并：

- **enterprise scope 是「独占」**——如果存在 enterprise 配置文件，**所有其他 scope 都被忽略**。这是给企业管理员的 kill switch：他们不想让员工用任何非批准的 MCP server。
- **managed policy 可以锁到「插件 only」**——本地、用户、项目、动态 scope 全失效，只剩插件提供的 server。
- **project scope 需要审批**——项目根目录下的 mcp 配置，只有用户在 UI 里手动 approve 过的 server 才会启动。这是防止 git clone 一个 repo 就立即跑陌生 MCP server。
- **plugin server 用 plugin 冒号 name 冒号 server 命名空间**——和手工 server 不会撞名。
- **plugin server 之间会去重**——两个插件都装了同名 GitHub server，先装的那个赢，后面的会上报「duplicate-suppressed」事件给 UI。
- **claude.ai 的 connector 走另一条路径**——它要发网络请求才知道用户在 claude.ai 上启用了哪些 connector。这个请求和 plugin loading 并行跑。
- **合并优先级是 plugin 小于 user 小于 project 小于 local**——同名时 local 赢。

这一整套规则是为了**真实企业场景里的多源配置**：管理员能用 enterprise 锁死、企业能给员工预装一堆、员工能在 user 级加自己的、项目能要求一组特定 server、本地实验性配置覆盖一切。

Hermes 只有一个 scope：用户主目录下的 hermes 配置文件。OpenClaw 主配置一个 scope（用户主目录下的 openclaw 配置），但允许插件 bundle 内带 mcp 配置（用于 Claude、Codex、Cursor 三家 bundle 格式兼容）。

**这一节的认知点**：MCP 配置 scope 不是「把多个文件合并」那么简单——是**信任层级 + 重写规则 + 网络请求 + 撞名 dedup** 的组合策略。但小项目用一个 scope 就够。**别在你的产品 v0 上加 6 层 scope，等被企业用户骂了再加**。

## 7.3 降级：MCP 失败了怎么办

最后是降级。MCP 是外部进程，会挂、会卡、会拒绝连接。降级策略决定 agent 的鲁棒性。

**Hermes 的策略最直接**：

- 启动时连接失败 → 指数退避重试 5 次，1s/2s/4s/8s/16s（封顶 60s）。失败仍然把 agent 启动起来——这个 server 的工具不可用，其他 server 的工具该用还能用。
- tool 调用时返回错误 → 错误文本经过脱敏函数处理后塞进 tool_result 的 content 字段，标记 isError 为 true。模型看到「该工具失败了」，自己决定要不要换工具。
- 连接掉了 → keepalive ping 检测到，触发重连事件，server task 自己进入重连循环。期间这个 server 的工具调用会立即失败，**不阻塞其他 server**。

**Claude Code 多了一层「needs-auth 缓存」**：server 返回 401 时记录到一个本地缓存文件，TTL 15 分钟。这 15 分钟内重启 agent 不会立即重试这个 server——因为知道它需要授权，重试只会再次失败。这避免了「30 个 connector 全部 401 → 30 次串行 refresh → 全失败 → 用户重启 → 又 30 次 refresh」的灾难循环。

Claude Code 还有**「MCP 错误不能 mask 到 telemetry」**这个细节：MCP SDK 的错误对象有 `code`（JSON-RPC error code，比如 -32000 = ConnectionClosed、-32001 = SessionNotFound、-32601 = MethodNotFound），普通 JS Error 没有这个。Claude Code 在 catch 时区分两类：MCP error 把 code 编进 telemetry message，普通 Error 只编 message slice。**为什么这件事关键**：用户报错说「我的 MCP server 不工作」，运维拿到 telemetry 一看是 -32001，立刻知道是 session 过期，让用户重连即可；如果只看到 "Error" 三个字母，要从一万行日志里挖。

OpenClaw 的降级最极端：**catalog 是 lazy 的**。第一次有 agent 任务用到 MCP 时才连接所有 server，建立 catalog（工具列表），后续 idle 10 分钟没用就 dispose 整个 runtime。下次再用又重新连。**好处是不浪费资源**（不用的 server 不连）；**代价是首次延迟显著**。这种策略适合 OpenClaw 的多端 agent 模型：每个会话生命周期可能很短，常驻所有连接没必要。

> **要背的话**：MCP 降级有三种风格——Hermes 的「持续重连+错误向上送」、Claude Code 的「needs-auth 缓存+错误分类」、OpenClaw 的「lazy session+idle 回收」。不要在产品 v0 同时实现三种，**先选「持续重连+错误向上送」最简单也最够用**。

---

# 第 8 节：6 条面试必背原则

## 原则 1：MCP 是协议不是工具——但用户视角看到的是工具

MCP 用 JSON-RPC 跨进程定义工具/资源/提示三类能力，是开放标准。但 LLM 看到的是带前缀的工具名（`mcp__github__create_issue`），用户看到的是工具菜单——**协议性是底层实现，工具性是用户体验**。设计 agent 时记住这个分层：协议层做开放、工具层做体验。

## 原则 2：MCP 工具默认 deferred 是为了 prompt cache

LLM 调用的 system prompt 里包含完整工具 schema；MCP 工具列表是动态的；**工具列表变化破坏 prompt cache**。Claude Code 的解法是默认不把 MCP 工具的完整 schema 进 system prompt，只放工具名，模型用时通过 ToolSearch 拉。代价是 1-2 轮多余调用，收益是 cache hit rate 不崩 + system prompt 不胀。**只对接 1-2 个 MCP server 时不需要这套；30+ server 时必须做**。

## 原则 3：MCP 工具命名必须有强前缀，权限规则必须用全名匹配

不带前缀的话 MCP 工具可以「替代」内置工具——这是安全漏洞，因为权限规则（"deny Write"）会同时命中内置 Write 和 mcp__fs__write_file。Claude Code 用 `mcp__server__tool` 强前缀，权限校验拿全名做 key。即使你的产品只支持 1 个 MCP server，也要提前用前缀方案——方便后续扩展和审计。

## 原则 4：连接状态机至少要 5 种——pending、connected、failed、needs-auth、disabled

只有 connected/disconnected 两种是不够的。pending 和 failed 必须分（pending 还在重试，failed 别再试）；needs-auth 和 failed 必须分（前者要用户授权、后者重试无意义）；disabled 必须独立（用户主动关的，silent 重连是 bug）。其中 **pending 状态会泄漏到 ReAct loop**——主循环里需要一个 `hasPendingMcpServers` 字段做保护。

## 原则 5：环境变量过滤是 stdio 子进程的安全底线

stdio MCP server 是子进程，**默认会继承父进程所有环境变量**——意味着你 shell 里的 `OPENAI_API_KEY`、`AWS_SECRET_ACCESS_KEY`、`SSH_AUTH_SOCK` 全会被传到不可信的第三方 server。Hermes 的做法是默认只传 PATH/HOME/USER/LANG/SHELL/TMPDIR/XDG_*，所有 token 必须用户在 server 配置里显式 `env:` 声明。**对接第三方 MCP server 时这是必须做的**。

## 原则 6：失败要降级不要崩——按 server 隔离，不能让一个 server 拉死整个 agent

每个 MCP server 应该独立的连接生命周期、独立的重连任务、独立的失败状态。一个 server 挂了：它的工具不可用，但其他 server 的工具还能用，agent 主进程不受影响。Hermes 用独立的 daemon 线程跑 asyncio event loop 跑每个 server task；Claude Code 用独立的 React reconnect timer。**永远不要在同一个 try-catch 里串行连接多个 MCP server**。

---

# 第 9 节：5 个可以直接抄的具体模式

## 模式 1：进程内 MCP server + 内存管道

如果你的某个内置能力（截屏、控制鼠标、调用某 SDK）想做成 MCP，但又不想真起子进程，**用一对内存管道当 transport**：clientTransport 的 send 触发 serverTransport 的 onmessage，反之亦然。就是 Claude Code 的 `InProcessTransport` 模式。代价是没有进程隔离的安全边界；好处是开发出一个 MCP 接口、未来想搬出去成独立进程时**接口零改动**。Claude Code 自己的 Computer Use 和 Chrome 控制就是这么做的。

## 模式 2：deferred tools + ToolSearch 二级加载

接 5+ MCP server 时直接抄。工具名进 system prompt，schema 不进；模型用时调 ToolSearch 拉 schema。Claude Code 在 prompt 末尾的 `<system-reminder>` 块里塞 deferred 工具名，ToolSearch 是一个普通内置工具——实现门槛极低，省 token 极有效。

## 模式 3：环境变量白名单

stdio 子进程不要 inherit 整个 environ。维护一个 `_SAFE_ENV_KEYS` 集合（`PATH HOME USER LANG LC_ALL TERM SHELL TMPDIR`）+ `XDG_*` 通配，外加用户显式声明的 `env: {KEY: VALUE}`。三行 Python/TS 代码，避免 99% 的 token 泄漏事故。

## 模式 4：5 状态连接机 + 指数退避

照抄 Claude Code 的 5 状态：pending（带 reconnectAttempt）、connected、needs-auth、failed、disabled。重连用 1s/2s/4s/8s/16s 上限 60s，最多 5 次。把状态变化通过事件 broadcast 到 UI，让用户能看到「重连中 3/5」。

## 模式 5：错误信息脱敏

任何从 MCP 子进程返回的错误文本，过一遍 regex 替换再返回给 LLM。需要覆盖的模式至少包括：GitHub PAT 形态（ghp 开头加随机串）、OpenAI 形态（sk 开头加随机串）、Bearer Token、以及 token=、key=、password=、secret=、api_key= 这种通用键值对。命中就替换成 [REDACTED]。MCP server 出错时把 stack trace 直接塞回模型 context 是一个常见但危险的反模式——**错误里很可能就有 token 字符串**，模型一旦把它输出到对话历史，几小时后就会被某个 telemetry 上传。

---

# 第 10 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **MCP 工具的执行结果怎么 collapse 到 UI**？search 类工具的输出和 write 类工具的输出展示策略不同 → 模块「Tool UI」
- **MCP 的 sampling（server 反向请求 LLM）怎么和 agent 自己的 LLM 调用共享 context budget**？→ 模块「Token Budget」
- **MCP server 提供的 prompts 怎么注入 slash command 体系**？→ 模块「Slash Commands」
- **MCP server 提供的 resources（文件、URL）怎么和 agent 自己的 context 合并**？→ 模块「Context Engine」
- **plugin 提供的 MCP server 怎么和 plugin 系统的生命周期联动**？→ 模块「Plugin SDK」

---

# 第 11 节：本节总结

MCP 是 agent 生态的「USB-C 接口」——一个开放协议把外部能力变成可插拔的工具/资源/提示提供方。

三种 harness 用三种姿态接入它：
- **Claude Code 全套客户端**：6 种传输 + 5 状态机 + OAuth/XAA + scope 6 层 + deferred tools + 进程内 server，是迄今最完整的 MCP client 实现。
- **OpenClaw 双向但偏服务端**：自己当 MCP server 把多端 channel 暴露给生态，客户端做最简实现。是 hub 模型。
- **Hermes 纯客户端**：环境变量过滤 + 错误脱敏 + injection 扫描，从安全角度反复打磨。是「能跑且不出事」的工程主义。

读完三家的代码我有一个跨项目的洞察：**MCP 的工程难度不在协议本身，在 LLM API 的限制和真实生产环境的混乱**。LLM API 的 prompt cache 让你必须做 deferred 加载；真实用户的环境变量和 OAuth 让你必须做安全脱敏；真实第三方 server 的不稳定让你必须做 5 状态机和指数退避。**协议是简单的；让协议能在生产环境里跑稳是难的**。

如果你之后要在自己的 agent 里加 MCP：

1. 第一步抄模式 5（错误脱敏）和模式 3（环境变量白名单）——这俩是底线。
2. 第二步抄模式 4（5 状态机 + 重连）——你的产品上线第二周就会需要。
3. 第三步看你接多少 server——少于 5 个不需要 deferred；大于 10 个必须做 deferred。
4. 最后才是 OAuth——除非用户明确要求，不要主动做 OAuth，因为它会从 632 行膨胀到 2400 行。

学透这一节，你下次面试被问「你们的 agent 怎么做 MCP 集成」时，可以从「连什么传输 → 工具怎么命名避撞 → schema 怎么不破 cache → 失败怎么降级 → 如何不泄漏 token」一路讲到生产细节。这些细节在博客上是看不到的——**只有读过三家的源码才能讲出来**。
