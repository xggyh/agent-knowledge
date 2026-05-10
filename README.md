# 🧠 Agent Harness 学习笔记

> 一套围绕 **Agent Harness 七层架构**（L0 Surface → L6 Autonomy）系统化拆解的学习笔记，配套 **85 条面试原则 cheatsheet**。
>
> 参考工程：`claude-code` / `openclaw` / `hermes-agent`

---

## 🚀 快速开始

- **第一次学**：从 [📐 七层架构 Framework](00-framework.md) 开始建立全局视图
- **考前突击**：直接刷 [🎯 面试 Cheatsheet (85 条)](00-cheatsheet-with-answers.md)
- **深挖某个子系统**：左侧栏按 L2~L6 分组进入对应 lessons 文档
- **🔍 搜索**：左上角搜索框支持全文检索（首次加载时建索引）

---

## 📚 内容结构

### L2 · Agent Core ★ "the brain"

| 文档 | 主题 |
|------|------|
| [01a · ReAct Loop 笔记](01-react-loop.md) | 调 LLM → 解析 tool_use → 派发执行 → 回灌 result → 判停 |
| [01b · ReAct Loop Lessons](01-react-loop-lessons.md) | ReAct 循环的关键决策点和易错点 |
| [03 · Context Compaction](03-context-compaction-lessons.md) | token 预算、滑窗、消息合并、auto-compact |

### L3 · Capabilities

| 文档 | 主题 |
|------|------|
| [02 · Subagent / Delegation](02-subagent-delegation-lessons.md) | 主 agent 把子任务派发给子 agent，隔离上下文 |
| [05 · Skills System](05-skills-lessons.md) | 用户/项目级技能注入 |
| [06 · Tool System](06-tools-lessons.md) | 内建工具的形态与权限模型 |
| [07 · MCP Integration](07-mcp-lessons.md) | Model Context Protocol 接入第三方能力 |
| [08 · Hooks + Approval Gate](08-hooks-approval-lessons.md) | 危险操作放行、生命周期 hook |

### L4 · Execution Substrate

| 文档 | 主题 |
|------|------|
| [09 · Sandbox / Runtime](09-sandbox-lessons.md) | local / Docker / SSH / Modal 等执行后端 |

### L5 · Persistence

| 文档 | 主题 |
|------|------|
| [04 · Memory System](04-memory-lessons.md) | 跨会话记忆、文件式 memory、检索策略 |

### L0 · Surface

| 文档 | 主题 |
|------|------|
| [10 · Multi-platform Gateway](10-gateway-lessons.md) | Telegram / Discord / Slack 多端接入 |

### L6 · Autonomy / Lifecycle

| 文档 | 主题 |
|------|------|
| [11 · Cron + Background + Plugin SDK](11-cron-background-lessons.md) | 定时任务、后台服务、插件扩展 |

---

## 🔧 本地预览

由于 docsify 通过 `fetch` 加载 markdown，需要起一个本地 HTTP 服务器（不能直接 `file://` 打开）：

```bash
# 任选其一
python3 -m http.server 3000
npx serve .
npx http-server -p 3000
```

然后访问 [http://localhost:3000](http://localhost:3000)。

## 📝 日常更新

```bash
git add . && git commit -m "Update notes" && git push
```

GitHub Pages 会在 1~2 分钟内自动重新部署。

---

> 站点用 [docsify](https://docsify.js.org/) 渲染，零编译，源文件就是 markdown。
