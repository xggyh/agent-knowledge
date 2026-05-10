# 模块 9 教学版：Sandbox / Runtime Backends 一节一节讲

> 这是 L4 Execution Substrate 的教学版。
> 上一层（L3）告诉你 agent 能调哪些工具；这一层告诉你这些工具**实际跑在哪台机器、哪个进程、哪个文件系统视图里**。
> 三家在这一层分歧最大：claude-code 把"沙箱"当成宿主机的安全壳，hermes 把"沙箱"做成 7 种异构后端的统一抽象，openclaw 把"沙箱"做成可选部署形态——同一份代码可以裸跑、Docker 跑、Podman rootless 跑、k8s 跑。

---

# 第 1 节：为什么 agent 必须区分"在哪里跑"

**核心问题：当 agent 决定调一个 Bash tool 跑 `rm -rf /tmp/build && npm install`，这个命令真的应该跑在你的笔记本上吗？**

如果你写一个朴素 agent，你不会想这个问题。`exec("npm install")` 直接 spawn 子进程，跑就完了。这能用吗？能。能用三天。第四天 agent 误删你的 `~/.aws/credentials`、或者把 `node_modules` 删到 home 目录、或者下载一个含恶意脚本的 npm 包污染你的全局 PATH——你会立刻明白"agent 跑在哪里"这件事不是工程小事，是**安全和可观测性的根本边界**。

具体到要解决的问题，至少有 5 类：

第一是**数据泄露隔离**。agent 调 Bash 时不应该能 `cat ~/.ssh/id_rsa` 然后 `curl` 出去。这要求 agent 能读的文件、能访的网络、能写的目录都要可配置。

第二是**误操作防爆**。模型可能写出 `rm -rf $UNDEFINED_VAR/`，扩展成 `rm -rf /`。在隔离环境里这只能毁掉容器，在你笔记本上是要重装系统的。

第三是**可重复性**。同一段代码在 macOS 上能跑、在 Linux CI 上挂——agent 调试这种事比人调试还难，因为它没有"啊我之前 brew install 过那个"的隐式知识。容器化的环境意味着**每次都是同一个干净起点**。

第四是**资源约束**。一个 agent 要 spawn 一个无限循环、或者 fork bomb、或者写满磁盘——本机模式下这能让你整台机器卡死。容器/cgroup 提供 CPU、内存、磁盘、PID 数量的硬性 cap。

第五是**可弹性**。如果你想让 agent 持续待命但不烧钱（用户每天只用一小时），你需要一种"闲置时挂起、来活时秒级唤醒"的形态——这是 Modal / Daytona / Vercel Sandbox 这类 serverless 容器的核心价值，是本机模式根本做不到的事。

这 5 类问题各有适合的方案，没有一种 backend 全能解决。**这就是为什么 hermes 要做 7 种 backend、claude-code 要做 sandbox-runtime + teleport、openclaw 要做 podman quadlet + k8s manifest**——他们都明白这一层不能写死。

把"沙箱"理解成**宿主机和 agent 之间的一层 indirection**，可调度、可替换。下面 5 节按演进顺序讲：本机直跑 → 本机加壳 → 容器 → 远程持久 → serverless 挂起。

---

# 第 2 节：本机直跑——最便宜也最危险的起点

**所有 agent 的最朴素 backend 都是"本机 spawn 子进程"**。Hermes 叫它 `LocalEnvironment`，是 7 种 backend 中代码最少、行为最接近用户期待、也最不安全的那个。

它本质就是 `subprocess.Popen("bash -c <cmd>")`，但"工程级"的本机 backend 比这个一句话多了 4 件事：

**第一件事：session 快照**。Agent 是多轮的——上一轮跑了 `cd /tmp && export FOO=bar`，下一轮你期望 `echo $FOO` 还能看到 `bar`。但每次 spawn 一个新 bash 子进程是不会自动继承上一次的 cwd 和 env 的。Hermes 的解法是**每次命令前 source 一份"快照"**：第一次启动时 `export -p > /tmp/hermes-snap.sh && declare -f >> ... && alias -p >> ...`，把 env vars / functions / aliases 全 dump 出来；之后每次跑命令前先 `source /tmp/hermes-snap.sh`，跑完再 `export -p > /tmp/hermes-snap.sh` 重新 dump。这是一个**spawn-per-call + snapshot-per-call 的伪持久 shell**。

代价是显式快照不能 100% 复刻 bash 的 readline 历史、`set -e` 状态、shell options 之类。好处是你**永远不会因为前一次跑死的进程毒化下一次的 shell 状态**——每次都是新进程。

**第二件事：cwd 持久化**。`cd /foo` 改的是子进程的 cwd，子进程死了 cwd 也回去了。Hermes 的解法是命令末尾追加一个 `pwd -P > /tmp/hermes-cwd.txt`，每次执行后从这个文件读出新 cwd 写回 agent 状态；远程 backend 因为没有共享文件系统，改用 stdout 里的 marker 字符串（`__HERMES_CWD_xxx__/path/__HERMES_CWD_xxx__`）来传 cwd。**这个细节体现了"本机和远程哪些行为可以共用"的设计思考**：cwd 状态是逻辑上一样的，但传输介质不同——本机用文件系统，远程用 stdout 通道。

**第三件事：cwd 不存在时的兜底**。如果上一次跑了 `rm -rf $(pwd)`，下一次 spawn 时 cwd 已经不存在了，`subprocess.Popen(cwd=...)` 会直接 `FileNotFoundError`，agent 整个挂掉。Hermes 的 `_resolve_safe_cwd` 会**沿父目录往上找第一个存在的目录**，找不到就退到系统 temp dir。这是"工程 vs 学术"的典型分水岭——学术 paper 不会写这种代码，但生产 agent 必须有。

**第四件事：进程组隔离**。如果 agent 跑了一个 `cmd &` 把进程后台化，bash 会立刻退出但子进程还活着。如果你只 `proc.kill()` bash，那个孙子进程会被 reparent 到 PID 1（init），变成孤儿继续跑——典型现象是用户反映"我让 agent 重启了 uvicorn 但旧的还在 8080 端口"。Hermes 的解法是 `os.setsid` 把 bash 放进自己的 process group，然后 kill 整个 process group。这个细节用户从来不会感谢你写对，但写错就是 P0 bug。

还有一个**敏感环境变量过滤**：Hermes 的 LocalEnvironment 维护一个 80+ 项的 blocklist，每次 spawn 子进程前把宿主机环境里的 `OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`TELEGRAM_BOT_TOKEN`、`MODAL_TOKEN_SECRET` 等等全过滤掉，避免 agent 跑的脚本顺手 `env | curl` 把你的 key 全送出去。这种 blocklist 本身要随着接的 provider 数量动态构建——所以不是一份硬编码列表，是**从 provider 注册表 + tool 注册表 + 设置元数据**派生出来的。

**第 2 节小结**

本机直跑是所有 backend 的对照组。它的 4 个工程要点全是"看不见的细节"：snapshot 模拟 shell 持久性、cwd 文件回写、process group 防孤儿、env 过滤防泄密。这 4 点写漏任何一个，agent 就会有"诡异 bug"。

---

# 第 3 节：本机加壳——claude-code 的 sandbox-runtime + macOS Seatbelt

第 2 节的本机模式是"不加壳"的，安全完全依赖 agent 不作恶。Claude Code 走了第二条路——**仍然在本机跑，但加一层 OS 级别的壳**。

它的 sandbox 不是容器，是**让宿主 OS 自带的隔离机制（macOS sandbox-exec / Linux Landlock + bubblewrap）来拒绝 agent 的越权操作**。这是个独立 npm 包 `@anthropic-ai/sandbox-runtime`，CLI 端只做配置层适配。

## 为什么不直接上容器

容器很重——启动需要 docker daemon、镜像几百兆、对 macOS 用户是 Docker Desktop 的额外开销。Claude Code 的核心使用场景是**程序员对着自己的代码库工作**，启动几秒钟就要响应、文件改动要立刻在编辑器里看到。容器在这个场景下的延迟和心智负担都太重。

OS 自带的 sandbox 就轻得多：sandbox-exec 是 macOS 内置的（同款机制保护你的 Safari），不用装东西、启动几乎零开销，但能精确限制"哪些路径允许写、哪些网络域名允许访问、哪些子进程能 spawn"。Linux 上是 Landlock + bubblewrap 类似机制。

## 配置怎么来

Claude Code 不让用户直接写 sandbox profile（OS 各家语法不一样、写错就是 deny-all），而是把配置从用户**已经在写的 settings.json 权限规则**里推导出来：

- `permissions.allow` 里的 `Bash(git:*)` → 不进 sandbox 配置（Bash 工具有自己的命令前缀检查）
- `permissions.allow` 里的 `WebFetch(domain:github.com)` → 进 sandbox 的 `network.allowedDomains`
- `permissions.allow` 里的 `Edit(/foo/**)` → 进 sandbox 的 `filesystem.allowWrite`
- `sandbox.filesystem.allowWrite` 里的路径 → 直接进配置

也就是说**"权限规则"和"sandbox 配置"在用户视角是同一份**——你只需要在 settings.json 里说"我允许 agent 读写 ~/code 和访问 npm registry"，sandbox-adapter 自动把它翻译成 OS sandbox profile。这是个**用户体验和安全模型对齐的设计**：用户不需要懂两套东西，权限语言就是边界语言。

## 三种 path 语义的尴尬

这一层有个历史包袱我得讲一下，因为它体现了"长期演进 vs 一致性"的工程取舍。Claude Code 的权限规则历史上用 `//path` 表示"绝对路径"、`/path` 表示"相对于 settings 目录"、`~/path` 表示 home。但用户真实写 `sandbox.filesystem.allowWrite` 时直觉是"`/Users/foo/.cargo` 当然是绝对路径"——结果 sandbox 把它解释成 settings-relative，allowWrite 失效。

修复方案是引入两个独立的 resolver：`resolvePathPatternForSandbox`（用于权限规则，保留历史语义）和 `resolveSandboxFilesystemPath`（用于 sandbox 字段，用直觉语义）。同一个 `/path` 在两个上下文里有不同含义。

**这是个值得记的反面教训**：路径语义是**契约**——一旦上线就不能轻易改。如果当初用 `abs:/foo`、`rel:/foo`、`~/foo` 三种 prefix 显式标注，就不会有这个问题。能不能"`/foo` 永远是绝对路径"？理论上能，但需要破坏旧用户的 settings.json，所以选了"加一份新 resolver 同时保留旧的"。

## Computer Use：屏幕也算 backend

Claude Code 还有一个被很多人忽略的"沙箱"—— `computerUse` 模块。这一层让 agent 能**控制本机的鼠标、键盘、看屏幕截图**。它是另一种"backend"——不是 Bash 跑在哪里，而是**模型的输出转化成屏幕事件，发到本机**。

实现是两个原生模块：`@ant/computer-use-input`（Rust + enigo 库做鼠标键盘）和 `@ant/computer-use-swift`（Swift + ScreenCaptureKit 做截图、NSWorkspace 找应用）。模型通过 MCP 调用 `mcp__computer-use__screenshot` / `mcp__computer-use__click(x, y)`，这些调用在 Claude Code 内进程拦截、不跑外部 server。

为什么"computer use"也算 backend？因为它和 Bash backend 一样，是**模型决策到现实世界变化的最后一公里**。Bash backend 把"模型想跑 ls"翻译成"在某个 fs 视图里执行 ls"；computer use backend 把"模型想点击屏幕坐标 (300, 400)"翻译成"在某个屏幕的某个时间点发一个鼠标事件"。它们都是 actuator，只是接口不同。

## Teleport：让 agent 跑在云端

Claude Code 还有一个更激进的 backend——`teleport`。它**让整个 agent loop 跑在 Anthropic 云端的环境里**，不是某个工具单独跑远程，是 agent 进程本身在云端。

模式分三种：`anthropic_cloud`（Anthropic 提供的全托管环境）、`byoc`（"bring your own cloud"，绑你自己的 AWS/GCP）、`bridge`（你的某台机器作为桥头堡）。CLI 这边的代码主要做三件事：列出环境（`fetchEnvironments`）、选默认（基于 settings 的 `defaultEnvironmentId`）、把当前 git 仓库打成 bundle 上传（`gitBundle.ts`：`git bundle create --all` → `/v1/files` 上传 → 远程环境 seed）。

这是和 hermes 的远程 backend **本质不同的设计**：hermes 的 Modal/Daytona 是"工具跑在云端、agent 跑在本机"——本机进程通过 SDK 把命令转发到云端 sandbox 执行。Claude Code 的 teleport 是"agent 整个搬到云端"——CLI 只做协调、本机连一个流式接口看远端 agent 的进度。两种模式各有适用场景：hermes 模式延迟低、控制权强；teleport 模式更适合长跑任务（你笔记本关机也无所谓）。

## 第 3 节小结

Claude Code 的设计哲学一句话：**OS 级隔离 + 配置语言统一 + 多种 actuator 抽象**。它没有走容器路线，而是用 OS 自带机制 + 一套配置把"权限"和"沙箱边界"对齐。computer use 是屏幕 actuator，teleport 是把整个 agent 搬到远端的形态。

3 个最值得记的：
1. **OS sandbox 比容器轻**，但需要 OS 各自实现，跨平台心智成本不小
2. **权限规则就是 sandbox 配置**——同一份语言、两套 resolver 兼容历史包袱
3. **"backend"是泛化概念**：Bash 后端、屏幕后端、远端 agent 后端都是同一种抽象的不同 actuator

---

# 第 4 节：容器化执行——一份接口、三种部署

第 3 节是 OS 加壳，第 4 节我们看真容器。容器是工业界对"agent 跑在哪"最普遍的答案——它把"环境"、"安全边界"、"资源限制"三件事一起解决。

## OpenClaw 的姿态：容器是部署选项

OpenClaw 的 sandbox 不是工具内的概念，是**部署形态**——同一份代码可以裸跑、Docker compose、Podman rootless、Kubernetes、systemd 服务。它的取舍是**让用户自己决定隔离强度**：你想跑得快？裸装。想要隔离？docker run。想 rootless？podman quadlet。想分布式？k8s manifest。

这种姿态的代码体现是：core 几乎没有 sandbox 概念，sandbox 配置全在 `scripts/` 下的部署脚本里。`scripts/clawdock/` 是 docker compose 的封装命令（`clawdock-start` / `clawdock-stop` / `clawdock-shell`），`scripts/podman/openclaw.container.in` 是一份 systemd quadlet 模板，`scripts/k8s/manifests/` 是 Kubernetes deployment YAML，`scripts/systemd/openclaw-auth-monitor.service` 是直接 systemd unit。每种部署独立、互不依赖。

工具内只保留一个**容器逃生通道** `--container <name>`：当 OpenClaw CLI 在用户终端里跑、但 gateway 在容器内跑时，CLI 可以 `docker exec` 或 `podman exec` 进容器里执行。这一层只关心"如何把命令从外面送进容器"，不关心容器是怎么起的、用什么 runtime。代码里有意思的是 `candidateContainerRuntimes()` 同时尝试 podman 和 docker，**让两种 runtime 透明可换**——这是 OpenClaw 一贯的"core 不知道具体实现"风格的延续。

OpenClaw 容器镜像本身（`scripts/docker/sandbox/Dockerfile`）极其简洁：debian-slim + bash + ca-certs + curl + git + jq + python3 + ripgrep，跑一个非 root 的 `sandbox` 用户，`CMD ["sleep", "infinity"]`。它**不是 agent 的运行环境**，是**给 agent spawn 子进程时用的一次性 sandbox 镜像**——和 hermes Docker backend 的镜像角色一样。

## Hermes 的姿态：容器是 BaseEnvironment 的一种实现

Hermes 走完全相反的路线——**容器是统一接口的一种实现**，和本机、SSH、Modal、Daytona 平等。所有 backend 都继承 `BaseEnvironment`，实现 `_run_bash()` + `cleanup()` 两个抽象方法，剩下的 session 快照、cwd 跟踪、process polling、interrupt、timeout 全是基类提供的。

`DockerEnvironment` 的代码值得一看，因为它**列出了真正生产级容器配置的全部细节**——这一段我建议你截图存档。安全方面有 4 层：

第一层 **cap-drop ALL + 白名单** add 回 `DAC_OVERRIDE`、`CHOWN`、`FOWNER`、`SETUID`、`SETGID`。绝大多数 capability 不需要，但 root 写 bind-mount 需要 DAC_OVERRIDE，包管理器（pip/npm/apt）改文件 owner 需要 CHOWN/FOWNER，gosu 从 root 降到 `hermes` 用户需要 SETUID/SETGID。如果用 `--user uid:gid` 直接以宿主用户启动，SETUID/SETGID 都不需要——所以是 `_build_security_args(run_as_host_user)` 动态决定。

第二层 **`no-new-privileges` + `pids-limit 256`**。前者是 Linux kernel 的安全机制，禁止 setuid 二进制提权；后者限制 fork 数量防 fork bomb。

第三层 **三个 size-limited tmpfs**：`/tmp` 512MB nosuid 但允许 exec（pip 装包要 exec）、`/var/tmp` 256MB noexec nosuid、`/run` 64MB noexec nosuid。**`/tmp` 必须允许 exec** 是个生产真理——绝大多数 pip/npm 装包流程会在 `/tmp` 里编译 native module 然后执行。

第四层 **资源限制**：`--cpus`、`--memory`、`--storage-opt size=`（仅在 overlay2 + XFS + pquota 时支持，所以要先探测）、`--network=none`（可选，跑不需要联网的命令时用）。

文件系统方面有两种模式。**非持久模式**：`/workspace` 用 tmpfs（10GB），`/home` 和 `/root` 各 1GB tmpfs——容器停就全没。**持久模式**：在宿主 `~/.hermes/sandboxes/docker/<task_id>/` 里建 `home/` 和 `workspace/` 目录，bind-mount 进容器。这样一个 task 多次启动 sandbox 看到的是同一份文件系统，**装好的 pip 包不用每次重装**。

还有可选的 `--user $UID:$GID` 让容器以宿主用户身份跑——好处是写到 bind-mount 里的文件归属正确（不是 root：root 让你 host 上 chmod 不掉）。Hermes 还非常细心地处理了 macOS / Windows 这些没有 POSIX uid/gid 的平台：`_resolve_host_user_spec()` 拿不到时退回 image default user 并发警告。

最后是**镜像凭据挂载**：skill 注册的 OAuth token 文件、cache 目录都以 readonly 挂进容器，让容器能 `gh auth status` 这种事但不能写坏宿主凭据。

Singularity backend 是 Docker 的"HPC 表亲"——HPC 集群常常没有 docker daemon，但有 Apptainer/Singularity（无需 root daemon、可以解析 docker:// URL 自动转 SIF 镜像）。代码逻辑和 Docker 90% 重合，差异主要在 `--containall --no-home` 这种 Singularity 特有的隔离选项、以及 SIF 镜像构建缓存。

## 容器化的代价

容器不是免费的。三个代价值得记：

**冷启动**。`docker run` 第一次拉镜像几十秒到几分钟，启动 1-3 秒。Hermes 的解法是**镜像层面的 `_active_environments` registry + `_cleanup_inactive_envs` 后台清理**，让多次同 task 共用同一容器，5 分钟无活动才销毁。

**bind-mount 的权限地狱**。host UID 1000 写进容器里、容器内是 root（UID 0）写宿主里——文件归属乱套。`run_as_host_user` 是这个问题的解法之一。

**网络拓扑**。容器内的 `127.0.0.1` 不是宿主的 `127.0.0.1`。OpenClaw 的 `assertContainerProxyUrlIsReachable` 专门检查"用户配的 proxy URL 是不是 loopback"——是的话拒绝，因为容器看到的 loopback 是它自己。

## 第 4 节小结

容器是 sandbox 的"工业默认答案"。三种姿态：
- **OpenClaw**：容器是部署形态选项，core 不知道；6 种部署脚本各自独立。
- **Hermes**：容器是 BaseEnvironment 接口的一种实现；和本机、SSH、Modal 平等。
- **Claude Code**：不走容器路线，用 OS sandbox 替代。

3 个最值得记的：
1. **生产级容器要 4 层安全**（cap-drop + no-new-privs + tmpfs size + resource cap），少一层都是坑
2. **持久 vs 非持久**是面向使用频度的取舍——开发用持久（不重装包）、CI 用非持久（每次干净）
3. **冷启动 + uid 错位 + 网络拓扑**是容器化绕不开的三个代价

---

# 第 5 节：远程 SSH 与文件同步——把"本地文件"投影到远端

第 4 节的容器跑在本机宿主上，有 docker daemon 就行。但有时你需要 agent 跑在**另一台真机**上——比如开发机不能跑大模型推理、得跑在带 GPU 的服务器上；或者你笔记本只想做协调、计算放云端 VM。这是 SSH backend 的舞台。

Hermes 的 `SSHEnvironment` 是个不错的样本，因为它**完整地暴露了"远程"和"本机"的核心差异**——本机 backend 假设的几乎所有东西都得重新设计。

## ControlMaster：一连接多次复用

朴素 SSH 每次都要握手 + 鉴权，几百 ms 起步。agent 一轮可能调 20 次 tool，全是 SSH 就是几秒延迟。OpenSSH 自带的 ControlMaster 机制可以**第一次连接建立一个长寿命 socket，后续 SSH 命令复用这个 socket，跳过握手**。Hermes 的 `_build_ssh_command` 给每条 ssh / scp 都加 `ControlPath / ControlMaster=auto / ControlPersist=300`，让 5 分钟内的命令全用同一连接。

ControlPath 的细节小坑：它是 Unix domain socket，macOS 上路径长度上限 104 字节。如果用户名 + host + port 拼出来太长（IPv6 + 长用户名），加上 SSH 自己附的 16 字节随机后缀就溢出。Hermes 的解法是 **SHA-256(`user@host:port`) 取前 16 字符**作为文件名，既保持稳定又控制长度。这种细节是真的踩过坑才会写的。

## CWD 怎么过去

本机的 cwd 用文件 `/tmp/hermes-cwd-{session}.txt` 传，因为本机 agent 进程能直接读这个文件。SSH 下不行——文件在远端、agent 在本端读不到。所以远程 backend 的 cwd 走**stdout marker**：命令末尾追加 `printf '\n__HERMES_CWD_xxx__%s__HERMES_CWD_xxx__\n' "$(pwd -P)"`，agent 解析每次命令的输出末尾，extract 出 cwd 写回状态。这样**一次 SSH 调用同时拿到 stdout、return code、新 cwd**，不需要额外往返。

## 文件同步是真问题

本机 backend 不需要文件同步——agent 看到的文件 = 工具看到的文件，**同一个 fs**。SSH backend 完全不一样。Agent 的本机有用户的 skills 目录、credentials 目录、cache 目录；这些**远端机器没有**。如果 skill 里有一段 Python 脚本要在远端跑，这段代码必须先**传过去**。

Hermes 把这个问题抽象成 `FileSyncManager`：

```
本机 ~/.hermes/skills/{a.py, b.py}      远端 ~/.hermes/skills/{a.py, b.py}
本机 ~/.hermes/credentials/.token       远端 ~/.hermes/credentials/.token
本机 ~/.hermes/cache/...                远端 ~/.hermes/cache/...
```

它每隔 5 秒检查一次本机这些路径下文件的 `(mtime, size)` 元组，发生变化就 `scp` 同步过去；远端有但本机没了的文件 `rm` 掉。这套**本机增量、远端被动**的同步模型有几个值得记的设计：

**第一是 transactional commit**。同步的时候先记录"上一次成功状态"，开始上传/删除，**全部成功**才更新已同步状态；任一失败回滚——下次同步会重试整批。这避免了"本机改了 A、B，A 上传成功 B 失败，本机记成 A 已同步、B 没同步、然后 A 又改了"这种脏状态。

**第二是 bulk 优先**。如果 transport 提供 `bulk_upload_fn`（一次 HTTP 请求传多个文件），优先用它；没有再 fallback 到一个一个文件传。SSH backend 实现 bulk 是 `tar | scp`，Modal/Daytona 是各自 SDK 的批量 API。

**第三是 mtime+size 而非 hash**。每次同步检查只对比 `(mtime, size)`，不算 sha256——hash 太慢。但**真正传输前会算一次 sha256 存起来**，作为"我传过去的版本"指纹。这是 cheap-check + expensive-record 的组合：常态轻量、需要时有完整记录。

**第四是 rate limit**。默认 5 秒内不重复 sync。这避免了 agent 连续 10 次调 tool 触发 10 次同步。

**第五是 "bind-mount backends 不需要 file_sync"**。Docker 和 Singularity 因为是 bind-mount（容器看到的就是宿主路径），文件改完容器内立刻看到，根本不用 sync。这种"只在需要时启用"的能力划分是好抽象的标志。

## 第 5 节小结

SSH backend 是从"本机"到"远程"的第一步，引入了三个本机不需要的东西：

1. **连接复用**（ControlMaster + 短 socket path）
2. **cwd 走 stdout marker**（没法读对面文件）
3. **文件同步**（transactional + bulk + mtime check + bind-mount 跳过）

`FileSyncManager` 是个**值得偷的小工具**——它不止 SSH 用，Modal、Daytona、Vercel 全用。这是 hermes 接口设计的胜利：**找到所有远程 backend 的公约数（都需要同步本地文件到远端），抽出来共享**。

---

# 第 6 节：Serverless 持久化——hibernate-on-idle 的诱惑

第 5 节的 SSH 假设你有一台 always-on 的远程机器。但 always-on 意味着 always-pay。如果 agent 99% 时间在等用户输入、1% 时间真跑命令——你为另外 99% 也付着钱。

**这是 Modal、Daytona、Vercel Sandbox 这类 serverless 容器的核心价值**：闲置时把容器 hibernate，文件系统状态保存为快照；用户来活时几秒内 wake，恢复到 hibernate 前的状态。这是 Hermes 在这一层最强、最差异化的部分——README 明说"Daytona 和 Modal 提供 serverless persistence——agent 环境闲置时 hibernate，按需 wake，几乎不花钱"。

## 三家的 hibernate 模型

**Modal** 用的是 `_modal.Sandbox.create()` + 文件系统快照：第一次启动一个 sandbox 镜像、跑命令、cleanup 时拍一个 snapshot 存到 Modal 服务、ID 记到本地 `~/.hermes/modal_snapshots.json`。下次同 task_id 启动时优先从 snapshot 恢复——所有文件、装好的依赖都在。**hibernate 期间用户不付计算费，只付存储费**。

**Daytona** 是更直接的"sandbox 持久化"——给每个 task_id 一个命名 sandbox，cleanup 时 `sandbox.stop()`（不销毁），下次启动 `sandbox.start()` 直接恢复运行。Daytona SDK 把整个生命周期封装好了。

**Vercel Sandbox** 也走 snapshot 路线：`sandbox.snapshot()` 拿快照 ID 存本地、`Sandbox.create(source={"type": "snapshot", "snapshot_id": ...})` 恢复。Vercel 还有个细节——它强制 sandbox 至少 5 分钟 timeout（minimum running budget），超时容器自动停。

## hibernate 的工程现实

听起来很美：闲置不收钱、来活秒级 wake。**但工程现实里有 5 个细节决定它能不能用**：

**第一是 snapshot ID 持久化**。snapshot ID 必须存哪里？存内存就重启 agent 丢失。存 `~/.hermes/<backend>_snapshots.json` 是 hermes 的解法——按 task_id 索引，下次同 task 优先恢复。这要求**task_id 是稳定的**——通常是项目路径的 hash、或者用户显式给。

**第二是 snapshot 失败的 fallback**。如果远端的 snapshot 已经被 GC、或者 image schema 变了无法恢复——必须有 fallback 路径。Hermes 的模式是 try restore → 失败就 delete 本地 snapshot 记录 → 启动 base image。**永远不能因为 snapshot 失败让用户卡死**。

**第三是 transient error retry**。这些 SDK 都是网络调用，5xx / 429 / connection reset 是常态。Hermes 的 vercel_sandbox 模块有 `_retry_vercel_call`，重试 3 次、exponential backoff、按错误类别决定是否重试。**任何远程 backend 都需要这一层**——否则一个偶发网络抖动就让 agent 挂了。

**第四是 file_sync 在 hibernate 之上**。第 5 节的 FileSyncManager 在这里继续起作用——sandbox 醒来时本地的 `.hermes` 目录可能已经变了（用户更新了 skill），`sync(force=True)` 在 init 时强制把本地状态推过去。

**第五是 cleanup 的"不可见时间"**。snapshot 拍快照可能要十几秒。如果 cleanup 阻塞着这十几秒，下一个 tool call 必须等。Hermes 的 `_cleanup_inactive_envs` 在锁外面跑 cleanup（先把 env 从 registry 移除、释放锁、再调 cleanup），避免阻塞主路径。

## Modal 的 managed mode：一道商业护城河

Hermes 的 Modal backend 还有个 `ManagedModalEnvironment`——这是 Nous Research 自己运营的 Modal 池子，付费 hermes 订阅可以用。它的存在揭示一个商业模式：**agent harness 本身可以变成"工具网关"，用户付费使用 harness 维护方提供的 sandbox 池**。

selection 逻辑是 `_get_modal_backend_state()`：用户配置 `TERMINAL_MODAL_MODE=managed`/`direct`/`auto`，managed 需要 Nous 订阅 + 网关在线，direct 需要用户自己的 Modal 凭据，auto 优先 managed 没的话退 direct。这是个**商业产品级的 backend selection**——不是技术问题，是产品问题。

## 第 6 节小结

Serverless persistence 是 sandbox layer 的"高级形态"。它把"agent 环境"从 always-on 服务器变成 on-demand 资源：

- **核心机制**：snapshot 文件系统 + 本地存 ID + 醒来时按 ID 恢复
- **5 个工程细节**：ID 持久化、snapshot 失败 fallback、transient retry、file_sync 在之上、cleanup 在锁外
- **商业含义**：harness 自己可以做成"工具网关"，按订阅卖 sandbox 池

3 个最值得记的：
1. **hibernate-on-idle 的本质是"快照 + 唤醒"**——所有这类 backend 都是这两个 SDK 操作的封装
2. **任何远程 backend 都需要 retry 层**——transient error 是常态不是异常
3. **fallback 必须有**——snapshot 失败要能优雅退到 base image，这是底线

---

# 第 7 节：Git Worktree——文件系统级别的会话隔离

前 6 节都在讲"agent 跑在哪台机器哪个进程"。**第 7 节讲一个 Claude Code 独有的小机制**：让多个 agent session **在同一台机器上但看到不同的 git worktree**。这是文件系统级别的会话隔离，不需要容器、不需要 OS sandbox，只需要 git。

## 问题：并发 session 改同一份代码

假设你同时跑两个 Claude Code session：一个在重构 auth 模块、一个在加新 feature。两个都要 checkout 不同分支、都要 npm install、都要跑 tests。它们如果共用同一个 git working tree，会**互相覆盖修改**——你切到 auth 分支跑，另一个 session 突然 git status 看到一堆莫名修改。

## Git worktree 是 git 的内置答案

`git worktree add ../foo branch-x` 会创建一个**新的 working tree 目录**，共享 .git 仓库（不复制 objects），但有独立的 HEAD、index、working files。两个 worktree 可以 checkout 不同分支互不干扰。这是 git 2010 年代加的功能、专门为这种场景设计。

Claude Code 在 `EnterWorktreeTool / ExitWorktreeTool` 里把这个能力包成 LLM 可调的工具：用户说"start a worktree to work on this feature"，模型调 EnterWorktreeTool，CLI 在 `.claude/worktrees/<slug>/` 下创建一个 worktree，session 的 cwd 切过去。所有后续的 Bash、Edit、Read 都在新目录里跑，**主仓库零污染**。

## 为什么不直接用 branch 切换

你完全可以让 agent `git checkout -b feature-x` 然后干活。问题在于**你的 IDE / 编辑器 / 跑着的 dev server 都在主目录里**——每次 agent 切换分支都会让你的环境跟着变，文件全变了、import 路径错位、dev server 重启。Worktree 完美解决了这个问题：你在主目录正常工作，agent 在隔离目录改另一个分支的代码。

## 这一层的架构含义

Worktree 是 sandbox 层一个**便宜但局部**的隔离手段。它**不防止恶意操作**（agent 仍能 `rm -rf ~/`），只防止**同事级别的并发冲突**（两个 session 不互相 stomping）。它和容器/sandbox-runtime 是**正交的**——你可以同时在 worktree 里 + 在 OS sandbox 里 + 在 Docker 容器里跑同一个 agent。每一层防一类问题。

`EnterWorktreeTool` 还允许跑外部 hook（不在 git 仓库时也能用）—— `WorktreeCreate`/`WorktreeRemove` 钩子。这把"工作树隔离"的概念**抽象到 VCS 之外**：你的项目用 mercurial、svn、或者纯文件系统的某种快照机制？写一对 hook 就行。Claude Code 的工具内置 git 实现 + 委托给 hook 处理 git 之外的情况——这是它"hook 是一等公民"哲学的延续。

---

# 第 8 节：三种哲学的对比 + 6 个面试要背的原则

## 一句话哲学

- **Claude Code**：**OS-level + Cloud-native 双轨**——本机用 OS sandbox（轻、快、内嵌权限语言），远程用 teleport 整个 agent 上云。不走容器路线。
- **OpenClaw**：**Sandbox 是部署形态**——core 不知道 sandbox 存在，6 种部署脚本（compose/podman/k8s/systemd/...）让用户选；工具内只有"如何穿透容器"的逃生通道。
- **Hermes**：**统一 BaseEnvironment 接口 + 7 种实现**——本机 / Docker / SSH / Singularity / Modal / Daytona / Vercel 平等可换；hibernate-on-idle 是核心差异化。

## 三种风格的 trade-off

| 维度 | Claude Code | OpenClaw | Hermes |
|------|-------------|----------|--------|
| 抽象边界 | 工具内有 SandboxManager；teleport 单独模块 | 几乎无 sandbox 抽象，全在 scripts/ | BaseEnvironment 7 子类 |
| 隔离强度 | OS sandbox（轻）+ teleport（重） | 用户选（podman > docker > 裸跑） | 7 档（local 最弱、Modal/Daytona 最隔离） |
| 持久化能力 | teleport 长跑、本机靠 git | bind-mount 持久 | snapshot-based hibernate（独门） |
| 加新 backend | 改 sandbox-runtime（外部包） | 加部署脚本 | 写 BaseEnvironment 子类 |
| 心智成本 | 中（要懂 OS sandbox + teleport） | 低（用户照着脚本部署） | 高（7 种各有 SDK） |

## 选择标准

**问题 1：你的 agent 主要在哪种环境跑？**
- 本地开发为主 → Claude Code 风格（OS sandbox 最轻）
- 多种部署形态 → OpenClaw 风格（脚本各自独立）
- 多种远程后端 → Hermes 风格（统一接口）

**问题 2：用户是不是程序员、能不能配置容器？**
- 是，能配置 → 容器路线 OK
- 否，零配置 → OS sandbox 或裸机 + 软隔离（worktree）

**问题 3：是否需要 hibernate-on-idle？**
- 是 → Modal/Daytona/Vercel Sandbox 类必须
- 否 → 用本机/SSH/Docker 就够

## 6 条面试必背原则

### 原则 1：本机 backend 的 4 个隐形细节

session 快照模拟 shell 持久性、cwd 文件回写、process group 防孤儿（`os.setsid` + kill group）、env 过滤防泄密。这 4 点写漏任何一个 agent 就有"诡异 bug"。**面试时如果让你设计本机 Bash 工具，这 4 点都说出来是高分**。

### 原则 2：远程 backend 的 4 个公约数

连接复用（SSH 用 ControlMaster、SDK 用 client pool）、cwd 走 stdout marker（不能读对面文件）、文件同步（FileSyncManager 模式）、transient retry（5xx/429 重试 + exponential backoff）。这 4 点是任何远程 backend 都需要的——抽出来做基类，每个 backend 不要重复写。

### 原则 3：容器化要 4 层安全

cap-drop ALL + 白名单 add 回少数几个 + `no-new-privileges` + `pids-limit` + size-limited tmpfs 三个（tmp/var-tmp/run）+ 资源限制（cpu/memory/disk）+ 凭据 readonly 挂载。少一层都是潜在攻击面。**`/tmp` 必须允许 exec**——pip/npm 装包要在 tmp 里编译。

### 原则 4：Sandbox 的边界设计要和"权限语言"对齐

不要让用户写两份配置——一份权限规则、一份 sandbox profile。把"用户能允许 agent 干什么"作为单一真理，sandbox 配置从权限规则推导。Claude Code 的 sandbox-adapter 是这个原则的样板：`Edit(/foo/**)` 自动变成 sandbox 的 filesystem.allowWrite。

### 原则 5：Hibernate-on-idle 的核心是 snapshot + restore + fallback

snapshot ID 必须本地持久化（按 task_id 索引）、restore 失败必须能优雅退到 base image、所有远程调用必须 retry、cleanup 必须在锁外（snapshot 拍快照可能慢）。这 4 点全做对，hibernate 才能用。任一缺失都是用户视角的"诡异挂死"。

### 原则 6："Sandbox"是泛化概念——actuator 不止 Bash

Bash backend、屏幕 backend（computer use）、worktree backend（fs 隔离）、teleport backend（整个 agent 上云）都是 actuator 的不同变体。**面试时不要把 sandbox 等同于容器**——它是"模型决策到现实变化的最后一公里"，能形态化的所有方式都算。

---

# 第 9 节：5 个可以直接抄的具体模式

如果你现在要写自己的 agent harness 的 sandbox 层，最直接可抄的 5 个模式：

## 模式 1：BaseEnvironment + 抽象方法 + 共享 polling

抽象方法只有两个：`_run_bash(cmd) -> ProcessHandle` 和 `cleanup()`。基类提供 session snapshot、cwd 跟踪、`_wait_for_process` 的 select-based polling、interrupt 处理、timeout 强制。**这种最小接口让新增 backend 的成本极低**——hermes 加 vercel_sandbox 时主要工作就是写 SDK 调用 + 实现 file_sync 回调，session/cwd/polling 全免费。

## 模式 2：ProcessHandle + ThreadedProcessHandle 双形态

本机 backend 直接返回 `subprocess.Popen`（满足 ProcessHandle 协议）。SDK backend（Modal、Daytona）没有真正的 subprocess，包一层 `_ThreadedProcessHandle`：在后台线程跑 SDK 阻塞调用、用 os pipe 把 stdout 流出来、`kill()` 调 SDK 的 cancel。**对外接口完全一样**，基类的 polling 代码不用区分。

## 模式 3：FileSyncManager 转 transactional commit

每次 sync 前 snapshot 旧状态、全部成功才 commit、任何失败回滚。bulk 优先、mtime + size 做 cheap check、sha256 留 record。bind-mount backend 直接跳过这一层（不创建 manager）。**直接抄这个 manager**——它是经过生产验证的远程文件同步。

## 模式 4：Sandbox 配置从权限规则推导

不要让用户写两份。`permissions.allow / deny` 是单一真理，sandbox profile 从这里推。如果有 path 语义历史包袱，加多个 resolver（per-context），不要破坏旧 user 的 settings。

## 模式 5：Snapshot ID 用 task_id 索引 + 本地 JSON 存

`~/.hermes/<backend>_snapshots.json` 是 `{task_id: snapshot_id}`。restore 失败 → 删本地记录 → 退到 base image。这个**3 行 JSON file** 是 hermes hibernate 能力的地基。简单到不可置信、但少了它一切都散架。

---

# 第 10 节：留给后续模块的疑问

这些问题在本节没回答，会在对应模块解决：

- **agent 怎么决定哪个工具调用走哪个 backend**？（同一 agent 能否一部分工具本机跑、一部分远程跑？）→ 模块"工具系统"
- **agent 状态本身（messages、memory）跨 backend 怎么持久化**？→ 模块"Sessions / Persistence"
- **多 agent / subagent 时每个 agent 用独立 backend 还是共享**？→ 模块"Subagent / Delegation"
- **sandbox 的网络隔离怎么和 MCP 服务器（远程 HTTP MCP）兼容**？→ 模块"MCP"
- **claude-code 的 teleport 协议细节**：远端 agent 怎么向本机流式回 progress？→ 模块"通信协议"

---

# 学习路径推荐

如果你之后要复习这一节：

1. **第一遍**：通读第 1~7 节，理解从本机 → 容器 → 远程 → serverless 的演进逻辑。
2. **第二遍**：背第 8 节的 6 条面试原则，每条用自己的话讲一遍。
3. **第三遍**：对照第 9 节的 5 个模式，给自己的 agent harness 起一个 sandbox 抽象层骨架。
4. **第四遍（实战）**：读 hermes 的 `BaseEnvironment` 和 `LocalEnvironment` 源码，看自己写的 backend 在哪些细节上不如它健壮。

第 5 节的 FileSyncManager + 第 6 节的 hibernate-on-idle 是这一层最具差异化的工程价值，**也是面试时最能展现"你懂 production agent harness"的两段**。如果时间紧，至少把这两节背透。
