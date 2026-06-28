# Claude Code《Steering Claude Code》系列笔记

> **笔记来源**:Anthropic 官方文档 [Best practices for Claude Code](https://www.anthropic.com/engineering/claude-code-best-practices)
> **整理目的**:把"指令不要只放在 CLAUDE.md"这件事讲清楚——七种(其实是八种)配置/扩展途径,放对才有效。

---

## 为什么 CLAUDE.md 不够?

CLAUDE.md 是 Claude Code 在**每次会话开始**就加载到 context 的"项目记忆"文件。
听起来很强大,但有两个致命缺陷:

1. **每次都加载**——写多了直接撑爆 context,反而让 Claude"看不见"真正重要的规则
2. **只是建议(advisory)**——Claude 可能会忘、可能会忽略,没有任何强制力

所以官方说:**指令应该按性质分门别类,放到不同的地方**。

---

## 七种配置/扩展途径(官方"Configure your environment"章节)

| # | 途径 | 位置 | 加载时机 | 性质 | 何时用 |
|---|------|------|---------|------|-------|
| 1 | **CLAUDE.md** | `~/.claude/CLAUDE.md`(全局)<br>`./CLAUDE.md`(项目)<br>`./CLAUDE.local.md`(个人)<br>父/子目录 | **每次会话开头自动注入** | 建议(advisory) | 通用项目规则、代码风格、worktree 约定 |
| 2 | **Permissions** | `/permissions` 命令<br>`auto mode` 分类器<br>`/sandbox` 系统级隔离<br>`settings.json` | 工具调用前判定 | 强制 + 自动化 | 高频安全命令、CI/CD 流水线 |
| 3 | **CLI tools** | `gh`、`aws`、`gcloud`、`sentry-cli` 等系统已装 CLI | 工具调用时按需 | 上下文最省 | 对接 GitHub、AWS、监控等服务 |
| 4 | **MCP servers** | `claude mcp add` 命令<br>`.mcp.json` 配置文件 | 工具调用时按需 | 外部工具集成 | 让 Claude 操作 Notion、Figma、数据库、API |
| 5 | **Hooks 钩子** | `.claude/settings.json` 配置 | **关键事件触发时强制执行脚本** | 强制(deterministic) | 每次 Edit 后跑 lint、提交前格式化、写入 migrations 拦截 |
| 6 | **Skills 技能** | `.claude/skills/<name>/SKILL.md`(可附带 reference.md、forms.md 等) | **按需加载**(progressive disclosure) | 建议 + 工作流 | 团队规范、特定工作流(PR、Issue、Code Review) |
| 7 | **Subagents 子代理** | `.claude/agents/<name>.md` | 主代理显式调用 | 隔离上下文 | 大型代码库探索、并行验证、专业化(security-reviewer) |
| 🎁 | **Plugins 插件** | `/plugin` 命令安装 | 一次性安装整套 | 打包集合 | 想用社区现成的整套方案 |

> 注:严格说官方列了 8 种(包含 Plugins),核心是 7 种。UP 主讲的"七种"应该是指 Plugins 之前的核心扩展点。

---

## 三大关键对比(官方原话)

### ① CLAUDE.md vs Skills:每次加载 vs 按需加载

> "CLAUDE.md is loaded every session, so only include things that apply broadly. For domain knowledge or workflows that are only relevant **sometimes**, use **skills** instead. Claude loads them **on demand** without bloating every conversation."
>
> — Anthropic 官方文档

**翻译**:
- CLAUDE.md = 每次都加载,只放**普遍适用**的规则
- Skills = 按需加载,放**偶尔用**的领域知识和工作流

→ **关键原则**:"Would removing this cause Claude to make mistakes?" 如果不会,就删掉。臃肿的 CLAUDE.md 会让 Claude 忽略真正的指令!

### ② CLAUDE.md vs Hooks:建议 vs 强制

> "Unlike CLAUDE.md instructions which are advisory, hooks are **deterministic** and **guarantee** the action happens."

**翻译**:
- CLAUDE.md = 建议(Claude 可能忘)
- Hooks = 强制(脚本必跑,零例外)

→ **判断标准**:如果某个动作"必须每次都发生,不能漏",就用 Hook,不要写 CLAUDE.md。

### ③ Skills 的高级用法:渐进式披露(Progressive Disclosure)

Skills 不是单个文件,而是一个**目录**,可以分层:

```
.claude/skills/pdf/
  SKILL.md        ← 第一层:Claude 启动时只看到 metadata (name + description)
  reference.md    ← 第二层:Claude 按需读取
  forms.md        ← 第三层:Claude 更按需读取
```

**核心设计原则**:
- SKILL.md 只放"何时触发 + 任务摘要"(几十行)
- 具体内容放引用文件
- Claude 启动时只看 metadata,真正用到时才深入读取

→ **效果**:理论上技能可以包含**无限量**的上下文,因为 Claude 不会一次性全读。

---

## 官方给出的具体示例

### CLAUDE.md 范例(官方推荐)

```markdown
# Code style
- Use ES modules (import/export) syntax, not CommonJS (require)
- Destructure imports when possible (eg. import { foo } from 'bar')

# Workflow
- Be sure to typecheck when you're done making a series of code changes
- Prefer running single tests, and not the whole test suite, for performance
```

**CLAUDE.md 应该包含 ✅**:
- Bash 命令(Claude 猜不到的)
- 项目特有的代码风格
- 测试指令和首选测试运行器
- 仓库礼仪(分支命名、PR 规范)
- 开发环境怪癖(必需的环境变量)
- 常见的坑或不明显的行为

**CLAUDE.md 应该排除 ❌**:
- Claude 看代码就能懂的东西
- 标准语言约定(Claude 已经知道)
- 详细的 API 文档(链到文档即可)
- 频繁变化的信息
- 长篇解释或教程
- 文件逐个的代码库描述
- 自明的实践(如"写干净的代码")

### Skills 范例(可调用工作流)

`.claude/skills/fix-issue/SKILL.md`:

```markdown
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---

Analyze and fix the GitHub issue: $ARGUMENTS.

1. Use `gh issue view` to get the issue details
2. Understand the problem described in the issue
3. Search the codebase for relevant files
4. Implement the necessary changes to fix the issue
5. Write and run tests to verify the fix
6. Ensure code passes linting and type checking
7. Create a descriptive commit message
8. Push and create a PR
```

运行 `/fix-issue 1234` 即可调用。

> **官方技巧**:对于有副作用的工作流,用 `disable-model-invocation: true`,这样 Claude 不会自动触发,只能手动调用。

### Subagents 范例(隔离上下文)

`.claude/agents/security-reviewer.md`:

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---

You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XXSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling

Provide specific line references and suggested fixes.
```

调用方式:`Use a subagent to review this code for security issues.`

---

## 官方推荐的决策流程

**问自己三个问题**:

1. **这个指令是每次会话都需要,还是偶尔用?**
   - 每次都需要 → CLAUDE.md
   - 偶尔用 → Skills

2. **这个指令是建议性的,还是必须强制执行的?**
   - 建议性 → CLAUDE.md / Skills
   - 必须强制 → Hooks

3. **这个任务需要隔离上下文吗?**
   - 需要(比如大型代码库探索)→ Subagents
   - 不需要 → 主对话直接做

---

## 对照 Hermes Agent 的覆盖度

Hermes Agent 的配置思路与 Claude Code 高度同构。从已部署的配置看:

| 途径 | Hermes Agent 对应 | 状态 |
|------|------------------|------|
| 系统提示/MEMORY | `~/.hermes/memory.md` + user profile | ✅ 已有 |
| Skills | `~/.hermes/skills/` (12个) | ✅ 已有 |
| Cron 定时任务 | cronjob 多个 job | ✅ 已有 |
| MCP servers | Bot2 config 已配 | ✅ 已有 |
| **项目级 CLAUDE.md 等价物** | `AGENTS.md`? | ❓ 待确认 |
| **Hooks(确定性强制动作)** | 当前未见 | ❓ 待确认 |
| **Subagents(隔离上下文)** | `delegate_task` 已支持 | ✅ 已有 |

**优化方向**:
1. 检查 Hermes Agent 是否支持 `AGENTS.md` 或类似项目级指令文件
2. 把 Skills vs Memory 边界理清楚——Memory 只放"会重复出现的偏好和环境事实",Skills 才是"复杂流程"
3. 当前 memory 使用率 96%,可能需要拆分到 Skills

---

## 参考资料

- [Best practices for Claude Code - Anthropic Engineering](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Effective context engineering for AI agents - Anthropic Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Equipping agents for the real world with Agent Skills - Anthropic Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Claude Code 官方文档](https://docs.claude.com/en/docs/claude-code/overview)

---

## 许可

本文档基于 Anthropic 官方公开文档整理,采用 MIT 许可。