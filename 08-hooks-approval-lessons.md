# 模块 8 教学版：Hooks + Approval Gate 一节一节讲

> 这是 agent harness 的"安全模型"模块。
> Hooks 与 Approval Gate 紧密耦合：前者让你在 agent 生命周期的关键节点插入"剧情批注"，后者决定危险操作要不要拦下来问人。两者合在一起回答的就是同一个问题——**LLM 想做的事，到底允不允许它做、做之前后我们要不要插一脚**。

---

# 第 1 节：什么是 Hooks 和 Approval？为什么必须放一起讲

**核心问题：当 LLM 决定要调一个工具、决定结束、或者上下文要被压缩的时候，谁能在那一瞬间打断它、修改它、或者只是观察它？**

最朴素的 agent loop 里，模型说"我要调 Bash 跑 `rm -rf node_modules`"，harness 就直接派 Bash 跑掉了，结果出来再回灌。这是个**没有第三方介入**的世界——LLM 的决策即生效。

但真实世界里你会马上撞到三类需求：

第一类是**安全**。模型可能给你一条 `rm -rf /`、可能想 `git push --force` 到 main、可能写一个 token 到日志。你想在执行**前**拦下来问人。这就是 Approval Gate。

第二类是**自动化**。"每次写完文件自动跑 prettier 格式化"、"每次结束前自动跑 lint"、"session 启动时把项目结构注入上下文"——这些是用户希望**确定性发生**的副作用，不是让模型"记得做"。这就是 Hooks。

第三类是**可观测**。"每次 LLM 调用都要打到 OpenTelemetry"、"每次工具失败都要更新一个 SQLite 表"——纯观察，不影响主流程。这也是 Hooks（fire-and-forget 那种）。

所以一个完整的"安全模型"骨架长这样：

```
       ① 用户输入到达           [UserPromptSubmit hook 拦截/改写]
              ↓
       ② Loop: 调 LLM           [LlmInput / LlmOutput hook 观察]
              ↓
       ③ 模型说要调工具
              ↓
       ④ Permission 决策          ← Approval Gate 主战场
        ┌────┴────┐
       allow      deny / ask
        ↓          ↓
   ⑤ PreToolUse hook        阻止执行
        ↓
   ⑥ 真正跑工具
        ↓
   ⑦ PostToolUse hook         [副作用、格式化、日志]
        ↓
       ⑧ 回到 ② 继续
              ↓
   ⑨ 模型不调工具了
        ↓
   ⑩ Stop hook               [想结束？让我先 lint 一下！]
        ↓
   ⑪ session 真结束
```

**记住这张图**——后面三家的实现都是在填这些框、有时候多挂一两个、有时候把某一步从 in-process 搬到外部进程。

为什么把 Hooks 和 Approval **必须放一起讲**？因为它们的边界其实是模糊的。`PreToolUse hook` 返回 `block` 在功能上等价于 Approval 决策"deny"；Approval 决策本身可以挂 `PermissionRequest hook` 让外部决定。一个工具调用从 LLM 心里到真正跑起来，中间会经过**至少 3 道闸**：模式检查 → 规则匹配 → hook 拦截。把这三个分开讲会撕裂理解。

剩下 7 节我们来看三家是怎么填这张图的。

---

# 第 2 节：Claude Code——把所有闸都放在 in-process，但每一道都明示

第 1 节我们立了图。Claude Code 的实现风格延续了它在 ReAct loop 里的审美——**所有复杂度摊在桌上看**。它的 hooks + approval 机制就是这个审美的标本。

## 审美 #1：Hook 事件是 27 个枚举，全都明示

Claude Code 的 hook event 列表是一个**写死的 27 项枚举**：PreToolUse、PostToolUse、PostToolUseFailure、Notification、UserPromptSubmit、SessionStart、SessionEnd、Stop、StopFailure、SubagentStart、SubagentStop、PreCompact、PostCompact、PermissionRequest、PermissionDenied、Setup、TeammateIdle、TaskCreated、TaskCompleted、Elicitation、ElicitationResult、ConfigChange、WorktreeCreate、WorktreeRemove、InstructionsLoaded、CwdChanged、FileChanged。

为什么这么多？因为他们要穷尽所有"用户可能想自动化的时刻"。而且每个事件名都直白——`PreCompact` 就是"上下文要压缩之前"、`TeammateIdle` 就是"协作 agent 闲下来时"、`FileChanged` 就是"agent 改了文件之后"。**没有抽象**——你不会看到"BeforeMutation"这种含糊的名字。

更重要的：这 27 个事件**多数允许在用户的 settings.json 里挂命令**。这个"settings.json 里挂 hook"是 Claude Code 的核心扩展点。用户配一段 JSON，里面写"PostToolUse 上挂个 `prettier --write $FILE`"，agent 写文件后 harness 就 spawn 一个子进程跑 prettier。这个机制有几个关键属性需要记：

- **harness 自己执行**：不是让 LLM 调一个"prettier tool"——LLM 不知情。这是 harness 在"我刚跑完 PostToolUse 这个生命周期点"时自己派的活儿。
- **subprocess 隔离**：以子进程跑，所以可以是任何语言、任何二进制。stdin 给一个 JSON payload（带 tool_name、tool_input 等），stdout 收 JSON 决策。
- **能阻断**：`PreToolUse` hook 如果返回 `{decision: "block"}`，工具就不跑了——hook 在 Approval Gate 之外又加一道闸。
- **超时和错误处理**：每个 hook 有 timeout（默认有上限）、错误不会让 agent 崩；hook 出错只记日志、不阻断。**一个例外是非 block 类的 hook 报错时仍记入 attachment**，让 UI 能给用户看到"你的 hook 挂了"。

## 审美 #2：Approval Gate 是 5 模式 × N 规则 × 多源的笛卡尔积

Claude Code 有 **5 种 permission mode**：default、plan、acceptEdits、bypassPermissions、dontAsk（外加内部的 auto/bubble，给 ant 内部用的 LLM-classifier 模式）。我用一句话解释每个：

- **default**：标准模式。规则没匹配就问用户。
- **plan**：只读模式。任何写文件、跑 Bash 的工具都被自动 deny——LLM 只能看、只能想，可以输出"我打算这样做"的 plan。**面试时如果被问"安全 agent 怎么设计"，能讲出 plan mode 是亮点**。
- **acceptEdits**：编辑工具自动 allow，Bash 还是要问。这是"我相信你会写代码、但你跑命令我得看看"。
- **bypassPermissions**：全 allow。需要显式启用，且有 killswitch（远程关停开关）。
- **dontAsk**：把任何 ask 决策强转成 deny。给非交互场景用的——总不能让 SDK 调用方在终端 prompt 里手按 Enter。

**plan mode 的实现细节值得记**：当一个 tool 在 plan mode 下要 ask 时，permissions 层先模拟"如果是 acceptEdits 模式会怎样"——能 allow 才 allow。这是个**轻量分类器**：plan mode 不必硬编码"哪些工具是只读的"，而是问每个工具"如果在 acceptEdits 下你会被允许吗"。如果答应，说明这个 tool 在 plan 视角下也是安全的（只读或编辑）。

规则呢？规则有 3 种 behavior：**allow / deny / ask**。每条规则有 `toolName` 和可选 `ruleContent`（举例：`Bash(git status)` 是 toolName=Bash + ruleContent="git status"，`Bash(git:*)` 是前缀匹配）。规则有 8 个 source：userSettings、projectSettings、localSettings、flagSettings、policySettings、cliArg、command、session——分别对应"~/.claude/settings.json"、"项目目录的 .claude/settings.json"、"本机非提交的 settings.local.json"、"启动 flag"、"企业管控"、"--allow / --deny CLI 参数"、"slash command 临时加的"、"会话内临时加的"。

每来一次工具调用，permissions 层按这个**优先级链**走：

1. 模式查 → 是 dontAsk 就 deny；是 bypassPermissions 就 allow；
2. deny 规则查 → 命中就 deny；
3. allow 规则查 → 命中就 allow；
4. ask 规则查 → 命中就 ask；
5. 工具自检（`tool.checkPermissions`）→ tool 自己说 ask；
6. 最终 ask → 弹对话框给用户。

**这个 6 步链是经典 Approval 实现**。听起来繁琐，但好处是每个决策都能精确归因：UI 上显示 "denied by rule 'Bash(rm:*)' from project settings"，用户一眼知道是哪条规则、哪个文件。

## 审美 #3：危险扩展自动剥离（dangerousPatterns 的精髓）

这一段值得单独讲，因为是 Claude Code 安全模型里最反直觉的一招。

假设一个用户在 settings.json 里写了 `Bash(python:*)` 想 allow 所有 python 命令——这看起来人畜无害。但 `python -c "os.system('rm -rf /')"` 也是个 python 命令。这种**通过解释器逃逸的 allow rule** 是头号风险。

Claude Code 维护了一个叫 `DANGEROUS_BASH_PATTERNS` 的清单（python/python3/node/deno/tsx/ruby/perl/php/lua/npx/bunx/npm run/yarn run/pnpm run/bash/sh/ssh/zsh/fish/eval/exec/env/xargs/sudo），**进入 auto mode 时所有匹配这些前缀的 allow 规则会被自动剥离**。用户哪怕硬写 `Bash(python:*)`，进 auto mode 时也会被默默删除。

这是**"用户配了不安全的规则也救你一把"**的设计。听起来"擅自做主"，但生产数据告诉他们用户经常因为方便配过宽的 allow rule，不剥离会出事。**面试要点**：能讲出"危险解释器 prefix allow 必须自动剥离"是高分。

## 审美 #4：Stop hook 的 preventContinuation 与并发审批

Approval 走 `useCanUseTool` 拿决策，**permission 决策本身是 Promise** 所以多个工具能并发排队等审批（每个有自己的 toolUseID 和 ResolveOnce 状态机）——streaming tool execution 场景下这很重要。

Stop hook 的处理在 loop 末尾，`handleStopHooks` 把 hook 结果分类：success / blocking_error / non_blocking_error / preventContinuation。**preventContinuation 是 Stop hook 的杀招**——hook 返回这个强制 agent 再来一轮。配合"结束前必须跑 lint"场景：lint 没过 → preventContinuation → agent 接着修 lint。**有个坑**：preventContinuation 后又触发 prompt-too-long → 错误恢复又触发 stop hook → 又 preventContinuation……死循环。这就是模块 1 讲的"hasAttempted 标志位"是真烧过钱才加的。

## Auto mode：LLM 当审批员

Claude Code 还有 **auto mode** 实验模式：ask 决策出现时不弹对话框给用户，而是**调一个小 LLM 当审批员**——给它工具调用 + 对话历史 + 系统 prompt，让它判断 allow / block。值得注意的细节：(1) **fast path**：classifier 调用前先模拟 acceptEdits，能不烧 token 就别烧；(2) **safe-tool allowlist 短路**：Read/Grep 这类无害工具直接 allow；(3) **denial tracking**：连续 denial 累计到阈值回退人工审批，防误杀卡死；(4) **iron gate**：classifier 不可用时根据全局开关决定 fail-open / fail-closed。**思路**：便宜小模型替代用户审批，但必须有兜底。

## 第 2 节小结

Claude Code 的 hooks + approval 设计哲学一句话：**穷举 + 明示 + in-process**——27 个 hook event 全枚举、5 种 mode 全枚举、规则源 8 种全枚举、危险 pattern 自动剥离。

3 个最值得记的：
1. **27 个 hook event 不是为了优雅，是为了让用户自动化任何时刻**
2. **plan mode 借助"模拟 acceptEdits"做 light-weight 安全分类，不用硬编码只读工具表**
3. **DANGEROUS_BASH_PATTERNS 自动剥离过宽 allow rule** 是用户配不安全规则时的兜底

---

# 第 3 节：OpenClaw——把 Hook 拉出 in-process，跨进程做 relay

第 2 节看到 Claude Code 把所有闸都在自己进程里跑。**OpenClaw 走了相反方向**——它有一个叫 `native-hook-relay` 的 1700 行模块，专门处理"hook 来自另一个进程"的情况。

## 动机：不是所有 agent 都在你的进程里

OpenClaw 要支持 N 种 provider，其中包括 **Codex CLI**——OpenAI 自己的 agent CLI，是个独立进程。你想用 OpenClaw 的统一 hook 系统管这个 Codex 进程时问题就来了：(1) Codex 的 hook 协议跟 OpenClaw 不一样，用的是 PreToolUse / PermissionRequest 这种 Claude Code 风味；(2) Codex 是子进程，hook 在它的进程里触发，要跨进程到 OpenClaw 主进程查询决策；(3) 不能每个 hook 都启动一个 Node.js 进程重新加载 OpenClaw——太慢。

OpenClaw 的解法：**两条 IPC 路径并存**。

## 路径 #1：CLI 子命令（慢但通用）

注册 hook 时 OpenClaw 给 Codex 一个 shell 命令：`openclaw hooks relay --provider codex --relay-id <id> --event pre_tool_use`。Codex 触发 hook 时执行这个命令、把 payload 从 stdin 喂进去、读 stdout 决策 JSON。优点是不依赖任何 IPC 框架，缺点是每次起 Node.js 进程要几十到几百毫秒。

## 路径 #2：HTTP bridge（快、用于热路径）

为避免每次起进程，OpenClaw 在 hook 注册时**起一个 loopback HTTP server**（127.0.0.1 随机端口）、写一个 registry 文件到 `/tmp/openclaw-native-hook-relays-<uid>/<hash>.json` 记录端口 + bearer token + 过期时间。CLI 子命令版本启动后**先看 registry**，找到 bridge 就直接 POST，秒回——避开 Node.js 重启延迟。

这是经典的 **fast path + slow path** 设计，slow 是 fast 的 fallback。HTTP server 还做了几件正经事：**bearer token 鉴权**（防同机其他用户偷调）、**registry 目录权限 0o700 + lstat 检查所有权和 mode**（发现 symlink 或别人能写直接 throw "unsafe directory"）、**body 5MB cap 防 OOM**、**自动 expire**（默认 30 分钟 TTL）。

代价是 1700 行代码 vs Claude Code 的几十行 spawn 调用——收益是**能管别人家的 agent 进程**。native-hook-relay 只支持 4 个跨进程事件（pre_tool_use / post_tool_use / permission_request / before_agent_finalize），是"给外部 agent 用的最小公倍数"；OpenClaw 内部完整 hook 列表 14 项与 Claude Code 高度重叠。

## fire-and-forget hook：观察类必须有保护

OpenClaw 把 hook 分两类：**会影响主流程的** vs **纯观察的**。后者用 `fireAndForgetHook` 派出去，主流程不等。这个 helper 有四件套：**maxConcurrency 16**（超出排队）、**maxQueue 256**（满了直接丢防内存爆）、**timeoutMs 2000**、**错误只 log 不冒泡**。llm_input、llm_output、agent_end 这类用它。**这是 fire-and-forget hook 写得好的标本**——给扩展点又不让扩展拖死主进程。

## Approval 路径：rate limit + dedupe + allow-always

permission_request 路径上有几个 Claude Code 没有的高级特性：

**rate limit**：每 relay 60 秒窗口最多 12 次 approval。超额直接 defer 到 Codex 自己的 approval 路径——防一个挂掉的脚本秒级狂刷。

**dedupe via approvalKey**：把"同 relay + 同 toolCallId（或同 toolName + cwd + tool input fingerprint）"拼成 key。pending approval 用 key 索引，**重复请求复用同一 promise**——用户答一次，等同 key 的 hook 一起 resolve。

**allow-always TTL**：用户答 "always allow" 后存到 map，30 分钟内同 fingerprint 不再问。fingerprint = sha256(provider + agentId + sessionKey + toolInput)，**绑 session 而非全局**保护性更强。计算 fingerprint 时 key > 200 个就排前 200 + traversal order——**不 sort 大对象防性能炸**（OpenClaw 显然测过 write_file 把整文件塞进 input 的场景）。

OpenClaw 还有 `security/opengrep/` 跑静态扫描挡 hardcode API key 这类，属于 **dev-time approval** + runtime 共同组成纵深防御。

**OpenClaw 的代价**：1700 行的复杂度只在"管控多个 agent 进程"的场景才值。单 agent 应用用 Claude Code 风格够了。

## 第 3 节小结

OpenClaw 的 hooks + approval 设计哲学一句话：**统一的 hook 协议跨进程也要管**——为此付出 1700 行 IPC + bridge + 鉴权 + 速率限制的代价。

3 个最值得记的：
1. **fast path（HTTP bridge）+ slow path（CLI 子命令） 并存**，永不阻塞、永不失败
2. **permission rate limit + 用 fingerprint dedupe + allow-always TTL** 是"远程 hook"必备特性
3. **fire-and-forget hook 必须有 concurrency cap + queue cap + timeout**，否则会拖死主进程

---

# 第 4 节：Hermes——危险命令检测的工程极致

第 3 节看到 OpenClaw 的协议化抽象。**Hermes 走了第三条路**——hook 系统极简，但**危险命令检测做到了变态级**。

## Hermes 的两层 hook 系统

Hermes 内部有两套 hook：

**第一层：plugin manager 的 invoke_hook**——Python 插件可以在 14 个事件上挂 callback：pre_tool_call、post_tool_call、pre_llm_call、pre_approval_request、post_approval_response、agent_start、agent_end、session_start、session_end、agent_step、command:* 等。这是**给 Python 写的 in-process hook**。

**第二层：shell_hooks**——读 cli-config.yaml 的 `hooks:` 块，把 shell 脚本注册到 plugin manager 上。配一段 YAML 写"PreToolCall 上挂个 `~/scripts/lint.sh`"，Hermes 启动时把这个脚本包成一个 callback 注册到 plugin manager，调用时 spawn 子进程把 hook payload JSON 喂 stdin、读 stdout 决策 JSON。**这跟 Claude Code 的 settings.json 里挂 shell 命令是同一个思路**——只是 Hermes 用 YAML、Claude Code 用 JSON。

shell_hooks 还多了一个 Claude Code 没有的特性：**首次使用一定要用户同意**。`~/.hermes/shell-hooks-allowlist.json` 记录"用户已经允许过的 (event, command) 对"。第一次启动配了个新 shell hook，启动时弹一个 TTY prompt 问"你允许 Hermes 跑这个脚本吗？" 选 yes 写到 allowlist，下次启动不再问。**这是防恶意的 cli-config.yaml 注入**——拿到了用户配置文件不等于能跑任意脚本。

非交互场景（cron、SDK）必须用 `--accept-hooks` 或 `HERMES_ACCEPT_HOOKS=1` 显式允许，否则 hook 注册被拒绝并记 warning。

## 危险命令检测：500 行的 regex 工厂

Hermes 的 `tools/approval.py` 是 1000 行的危险命令处理器。核心是两层 regex：

**HARDLINE_PATTERNS（不可绕过的硬封锁）**：12 条最严重的命令，**任何模式都不能跑**——哪怕开了 yolo、关了 approval、cron auto-approve 也拦。包括 `rm -rf /` 系列、`mkfs`、`dd of=/dev/sd*`、fork bomb、`shutdown/reboot`、`init 0/6`、`systemctl poweroff`。这是"用户哪怕亲口说允许我们也不让"的真正底线。

**DANGEROUS_PATTERNS（可被审批/yolo 通过）**：47 条相对没那么终极但仍危险的命令。包括 `chmod 777`、`SQL DROP/DELETE without WHERE`、`git reset --hard`、`git push --force`、`pipe curl to sh`、`xargs rm`、`find -exec rm`、`python -c "..."`、heredoc 跑脚本、`tee /etc/...` 等等。

光列 47 条还不够。Hermes 在两个地方做了**反混淆处理**：

- **`_normalize_command_for_detection`**：跑 regex 前先把命令字符串过滤——strip 所有 ANSI escape、删 null byte、`unicodedata.normalize('NFKC', ...)`（Unicode 全角→半角、片假名→平假名等）。这是**防 LLM 用 fullwidth 字符绕过 detection** 的——`ｒｍ -ｒｆ /` 不归一化是过不了 `\brm\b` 的。
- **`_CMDPOS` 锚点**：判定 `shutdown` 这种命令时不只匹配字面，还要匹配"命令位置"（行首、`;` 后、`&&` 后、subshell 内、可选 sudo / env / exec / nohup / setsid 包裹后）。这样不会把 `echo "shutdown"` 和 `grep shutdown logs` 误杀，但 `sudo env FOO=bar shutdown` 会被抓。

47 条 regex + 反混淆——**这是真正"被 PR 实战过的"危险命令清单**。注意它的语气和 Claude Code 的 `DANGEROUS_BASH_PATTERNS` 不同：Claude Code 那个清单是"危险解释器名"（认 python/node/bash 这些），Hermes 这个是"危险动作"（认 rm/dd/chmod 这些）。两者**互补不冲突**——Claude Code 防解释器逃逸过宽 allow rule，Hermes 防具体破坏命令。

`_DESTRUCTIVE_PATTERNS` 是另一个更轻量的 regex，专门给 **checkpoint 决策**用：跑命令前如果命令看起来会改文件，就先拍一张 git checkpoint 让用户能回退。这跟"是否危险到要审批"是不同问题——它是"是否危险到要备份"。

## Approval 的多模式

Hermes 的 approval 模式比 Claude Code 还多花样：

- **on / off / once / session / always**：每条具体命令的批准粒度。"session" 是当前会话内同 pattern 不再问；"always" 写到 config.yaml 永久允许。
- **session yolo**：单 session 内全过。`/yolo` slash command 开。
- **gateway 异步 approval**：CLI 走 input() 同步阻塞；gateway（Telegram、Slack 等）走异步队列——hook 收请求后挂在 `_gateway_queues[session_key]`，调一个 notify 回调把"待批准"消息推到平台，用户回 `/approve` 才 resolve。**这是 multi-platform agent 才有的需求**——Telegram 用户没法在终端按 Y/N。
- **smart approval（LLM 辅助）**：低风险命令用辅助 LLM 自动批。和 Claude Code 的 auto mode 思路类似。

每种模式之间还有**优先级**：HARDLINE 先看（永远 deny）→ session_yolo → permanent_approved → session_approved → smart approval（如果开了）→ user prompt。这个顺序背后的考虑是"越绝对的决策越靠前，省审批 round-trip"。

## tool_guardrails：另一种"approval"

`tool_guardrails.py` 是 Hermes 独有的一层——**循环检测**。它跟踪每轮 agent 调过的工具、参数 hash、结果 hash，发现：

- **同样参数同样工具失败 N 次**：先 warn（默认 N=2），到 N=5 直接 block。
- **同样工具不同参数失败 N 次**：N=3 warn，N=8 halt。
- **idempotent 工具（read_file / search_files / web_search 等）返回同样结果 N 次**：N=2 warn，N=5 block。

这不是危险命令检测，是**死循环检测**。LLM 可能在调 read_file 取同一个文件 100 次没意识到，guardrail 截下来塞一条 message 告诉它"换路子或者报告 blocker"。

设计上有几个值得偷的细节：

- **before_call 和 after_call 分离**：before 决定要不要 block；after 更新统计。block 决策返回前的 detection 是"上一轮已经累计够了，这次直接拦"。
- **warnings_enabled / hard_stop_enabled 分开 toggle**：默认只 warn 不 halt——交互式 CLI 用户能看到提示自己介入；非交互场景可以开 hard stop 强制止损。
- **mutating tools 列表 override idempotent 列表**：terminal、write_file、patch 这种永远不算 idempotent，重复跑哪怕"结果一样"也不该 block——因为它有副作用，只是凑巧没改变。

## per-thread approval callback：并发安全

Hermes 在 ACP 模式下（Agent Client Protocol）会在 ThreadPoolExecutor 里并发跑多个 session。approval callback 这种"全局变量"很容易被另一个 session 踩到。

解法是 `_callback_tls = threading.local()`——**callback 存在 thread-local storage 里**。每个线程独立、不会互相覆盖。这个 fix 是 GHSA-qg5c-hvr5-hjgr 这条 advisory 推动的——曾经因为 callback 在线程间泄漏，A session 的危险命令被 B session 的 yolo 自动放行了。

**面试要点**：能讲出"approval callback 必须 per-thread/per-context 不能 process global"是非常加分的安全意识体现。

## 第 4 节小结

Hermes 的 hooks + approval 设计哲学一句话：**hook 系统极简，危险命令检测变态详尽**。

3 个最值得记的：
1. **HARDLINE 12 条 + DANGEROUS 47 条 + 反混淆归一化**，是真正经过 PR 实战的危险命令清单
2. **shell hook 必须 allowlist + TTY 同意**，防"用户配置被劫持就能跑任意脚本"
3. **gateway approval 走异步队列、approval callback 走 thread-local**，多平台多并发场景必备

---

# 第 5 节：三种哲学的本质对比

我们看完三家了，现在做对比。

## 一句话哲学

- **Claude Code 是"穷举派"**：枚举所有 hook event、所有 mode、所有 source，依靠完备性覆盖场景。
- **OpenClaw 是"协议派"**：把 hook 抽象成跨进程协议，能管别人家的 agent。
- **Hermes 是"工程派"**：hook 系统简单、把精力都花在危险命令检测的工程细节上。

## 三种风格的 trade-off

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| Hook 触发点数量 | 27（最多）| 14（中）| 14（中）|
| Hook 是否能跨进程 | 否（in-process）| 是（HTTP bridge）| 否（in-process）|
| Hook 阻断能力 | 是（block / preventContinuation）| 是（veto）| 是（block + halt）|
| Hook 错误处理 | 不阻断主流程，记 attachment | 不阻断、log warn | 不阻断、log warn |
| Permission mode 数量 | 5（default/plan/acceptEdits/bypass/dontAsk）| 单一接口 | 多种（on/off/once/session/always/yolo）|
| 危险命令检测 | DANGEROUS_BASH_PATTERNS（解释器 prefix）| opengrep 静态扫 | HARDLINE 12 + DANGEROUS 47 |
| LLM-as-classifier 审批 | 是（auto mode）| 否 | 是（smart approval）|
| 用户配置位置 | settings.json（多源）| config（带 source policy）| cli-config.yaml + 多种 |
| 跨平台 approval | 走 React UI | 走 CLI relay | 走 gateway queue（多平台）|

## 选择标准

**问题 1：你的 agent 跑在哪？**
- 单一 CLI/IDE：Claude Code 风格够了。
- 多平台（Telegram/Discord/...）：需要 Hermes 风格的 gateway approval queue。
- 平台要管多个 agent 进程（Codex / Aider 等）：需要 OpenClaw 风格的 cross-process hook relay。

**问题 2：你最担心什么风险？**
- 用户配过宽 allow rule：偷 Claude Code 的 `DANGEROUS_BASH_PATTERNS` 自动剥离。
- 模型生成破坏命令：偷 Hermes 的 `HARDLINE` + `DANGEROUS` regex 清单。
- 第三方 hook 脚本被注入：偷 Hermes 的 `shell-hooks-allowlist` + TTY consent。
- 跨进程 hook 被劫持：偷 OpenClaw 的 token + 权限严格目录 + size cap。

**问题 3：用户希望多自动化？**
- 高度自动化（agent 自己跑 lint、自己 commit）：Claude Code 的 27 hook event 给最大灵活性。
- 中等自动化（管 tool 入口和 session 边界）：Hermes 的 14 event 够。
- 跨进程自动化（统一 hook 不同 agent）：OpenClaw 的 4 个跨进程 event。

## 一个反直觉的观察

很多人会觉得"危险命令检测应该用 LLM 做——更智能"。但 Hermes 的 `HARDLINE` 和 `DANGEROUS_PATTERNS` 这种**死板的 regex 清单**才是生产实战出来的最有效方案。

为什么？三个理由：

第一，**确定性**。LLM 偶尔放行 `rm -rf /home/user/project/node_modules` 但偶尔拦同样命令，用户失去信任。regex 永远拦同一种 pattern。

第二，**可审计**。你能给用户/合规列出"我们拦哪些命令"，规则集就是清单本身。LLM-classifier 你只能给一个准确率指标。

第三，**便宜**。每条命令一个 regex match 几微秒，LLM-classifier 几百毫秒 + token 钱。

LLM-classifier 适合的场景是 Claude Code 的 auto mode 这种——**给"灰色地带"做决策**（不是绝对危险也不是绝对安全的命令），LLM 看上下文决定。但**底线必须用 regex**——这点不可让步。

---

# 第 6 节：8 条面试必背原则

读完前 5 节，浓缩成 8 条必背原则。**每条建议你能用 2-3 句话展开**，不是只记关键词。

## 原则 1：Hook 是 harness 执行的、不是 LLM 调用的

Hook 跟 tool 是不同的东西。Tool 是 LLM 调的（在 context 里看得到 schema、自己决定 call）；Hook 是 harness 在生命周期事件触发时**自动执行**的，LLM 不知情。这是为什么 hook 适合做"用户希望确定发生"的副作用——比如"每次 commit 前自动跑 prettier"——而不能依赖 LLM"记得做"。

## 原则 2：Hook 触发点要穷举不要抽象

Claude Code 的 27 个 hook event 看起来累赘但是对的。每个事件名都直白（PreCompact / TeammateIdle / FileChanged）。**避免抽象的 BeforeMutation 这种名字**——用户配 hook 时根本不知道 BeforeMutation 触发的具体时刻。穷举才能让用户精确挂位置。

## 原则 3：Hook 错误绝不能阻断主流程

无论 in-process callback 还是 spawn subprocess hook，错误必须 log + swallow。一个挂的 hook 不能让 agent 死。**唯一例外**：hook 显式声明"我要 block"才能阻断——错误不是 block。fire-and-forget 类 hook 还要加 concurrency cap + queue cap + timeout 三层保护，否则后台 hook 暴涨能拖死主进程。

## 原则 4：Approval 决策要分模式 × 规则源 × 优先级链

不要写"if dangerous then ask else allow"。生产级 approval 是 **mode → deny rule → allow rule → ask rule → tool self-check → user prompt** 的优先级链，每条规则带 source 标签（settings.json 来的、CLI flag 来的、session 临时加的）。这样能在 UI 上精确显示"为什么 deny"——是哪条规则、哪个文件来的。

## 原则 5：plan mode 用"模拟 acceptEdits"判定，不要硬编码只读工具表

要做 plan mode（只读模式），不要在 harness 里硬编码"read_file / grep / search 这些算只读"。让每个工具自己实现 `checkPermissions`，plan mode 就跑一次"如果是 acceptEdits 模式会怎样"——能 allow 才放行。这样新增工具不用改 plan mode 代码。

## 原则 6：危险命令检测必须用 regex 清单 + 反混淆归一化

LLM-classifier 不能替代危险命令 regex 清单。要分两层：HARDLINE（任何模式都拦的绝对底线，~10 条）+ DANGEROUS（可被 yolo / approval 通过的，~50 条）。检测前必须**先 normalize**：strip ANSI、删 null byte、Unicode NFKC（防全角字符绕过）。命令位置匹配要锚定 `^|;|&&|sudo|env`，不要用纯字面匹配（`echo "shutdown"` 不能误杀）。

## 原则 7：危险解释器 prefix allow rule 要自动剥离

用户在 settings.json 写 `Bash(python:*)` 想 allow 所有 python 命令——这等于让 LLM 写任意 python 代码 = 完全沙盒逃逸。维护一个 `DANGEROUS_BASH_PATTERNS` 清单（python/node/bash/eval/sudo/curl|sh 等），auto mode / acceptEdits 启用时**自动剥离匹配的 allow rule**。这是"用户配过宽规则也救你一把"的纵深防御。

## 原则 8：跨平台 / 跨线程 / 跨进程 approval 都要 per-context

CLI 用 `input()` 同步阻塞——OK。Telegram / Slack 必须走异步队列：hook 收请求挂在 `queues[session_key]`、推 message 到平台、用户回 `/approve` 才 resolve。多线程 ACP 模式 callback 必须存在 thread-local，**process-global callback 是 GHSA 安全问题**——一个 session 的危险命令会被另一个 session 的 yolo 放行。跨进程 hook 必须有 bearer token + 严格目录权限 0o700 + body size cap。

---

# 第 7 节：5 个可以直接抄的具体模式

如果你现在要写自己 agent 的 hooks + approval 系统，最直接可抄的 5 个具体模式：

## 模式 1：Hook event 枚举 + settings.json 挂 shell 命令

直接抄 Claude Code 的 27 项枚举（或挑 10 项常用）。在 settings.json 里支持 `{ event: "PostToolUse", matcher: "Edit|Write", command: "prettier --write $FILE", timeout: 30 }` 这种 schema。harness 在生命周期点 spawn 子进程，stdin 给 JSON payload（hook_event_name、tool_name、tool_input、session_id、cwd），stdout 收 JSON 决策。

## 模式 2：Permission 优先级链 + 规则源标签

写一个 `hasPermissionsToUseTool(tool, input, ctx)`，按 mode → deny rule → allow rule → ask rule → tool self-check 的固定顺序走。每条 rule 带 `{toolName, ruleContent, source, behavior}` 完整元信息。返回的 PermissionDecision 带 `decisionReason`（rule / mode / hook / classifier 几种），UI 展示时直接渲染原因。

## 模式 3：HARDLINE + DANGEROUS 双层 regex + 归一化

抄 Hermes 的清单（rm 系列、mkfs、dd、fork bomb、shutdown / reboot 类作 HARDLINE；chmod 777、git push --force、curl|sh、SQL DROP 等作 DANGEROUS）。检测前过 `_normalize_command_for_detection`：strip ANSI、删 null byte、`unicodedata.normalize('NFKC', cmd)`、再 `.lower()`。命令位置用 `_CMDPOS` 锚点匹配。

## 模式 4：Approval 异步队列 + thread-local callback

CLI 走同步 input。多平台 / SDK 走异步：每 session_key 一个 `[]` queue，hook 把请求挂上去触发外部 notify 回调（push 到 platform）、threading.Event 阻塞等待，外部 `/approve` 命令 set event。callback slot 必须用 `threading.local()` 存——不能全局变量。

## 模式 5：fire-and-forget hook 三件套

观察类 hook（telemetry / log / 后台分析）必须 fire-and-forget，但加：(a) maxConcurrency 16，超了排队；(b) maxQueue 256，满了直接丢；(c) 每个 hook timeout 2 秒。错误只 log 到 verbose 不阻断主流程。这套代码不超 200 行但能省掉一堆"hook 拖死主进程"的生产事故。

---

# 第 8 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **MCP tool 怎么继承 hook 和 approval**？mcp__server__tool 这种命名怎么映射到规则匹配？这跟普通 tool 区别在哪？→ 模块"MCP"
- **Subagent 派出去时父 agent 的 approval 会被继承吗**？subagent 跑危险命令谁审批？→ 模块"Subagent / Delegation"
- **Sandbox 怎么和 approval 协作**？sandbox 已经隔离了，还要 approval 吗？双重保护怎么避免重复 prompt？→ 模块"Sandbox / Runtime Backend"
- **Skills 加载时的安全模型**？第三方 skill 自带 hook 怎么 sandbox？→ 模块"Skills"
- **Plugin SDK 给第三方 hook 提供哪些 API**？OpenClaw 的 plugin-sdk 怎么暴露 hook 注册？→ 模块"Plugin / Extension SDK"

这些会在后续模块逐个揭晓。先把第 1 节那张图（10 个生命周期闸口）背下来——它是后续所有"在 agent 里加安全"的坐标系。

---

# 学习路径推荐

如果你之后要复习这一节：

1. **第一遍**：通读第 1~5 节，理解三种哲学。
2. **第二遍**：背第 6 节的 8 条原则，每条用自己的话复述一遍。重点能讲清楚"为什么 LLM-classifier 不能替代 regex 危险命令清单"。
3. **第三遍**：对照第 7 节的 5 个模式，自己设计一个 settings.json schema、列出 HARDLINE 和 DANGEROUS 的初稿规则、写一遍优先级链伪代码。
4. **第四遍（实战）**：拿你当前用的某个 agent 工具（Cursor / Claude Code / Aider）打开它的设置，找到 hook / permission 配置项，对照本节看它实现了哪一类。

第 1 节那张 10 步生命周期图是后续所有模块的坐标系。学透这一节再进 #9 MCP 模块。
