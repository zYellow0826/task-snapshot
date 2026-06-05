# task-snapshot

> Claude Code Skill — 跑大型任务时强制把中间过程下沉到 subagent，主 agent 只保留「任务开始」「任务结束」两个快照，防止开发机 OOM 卡死/重启。

[English](./README.md) · 简体中文

---

## 这是什么

一个 [Claude Code](https://docs.claude.com/claude-code) 的 **Skill**。

跑大重构 / 批量迁移 / 全仓库扫描的时候，主 agent 会把每一次 `Read`、`Grep`、`Bash` 输出、每一步思考都堆在 context 里。token 越堆越多，编辑器进程和模型上下文同时膨胀——大型项目里轻则卡顿，重则把开发机内存吃光、IDE / 系统重启。

这个 skill 的约束很简单：

> **主 agent 是导演，不是演员。导演只记「开机 / 杀青」，戏交给演员（subagent）演完自己消化。**

具体来说：

- 触发后，主 agent **立刻**把脏活派给一个或多个 subagent
- subagent 在隔离 context 里读文件、改代码、跑测试，过程对主 agent 不可见
- subagent 只回结构化摘要，禁止回灌完整 diff / 源码 / 流水账
- 主 agent 在任务开始 / 结束各打一个 **真实时间戳 + git short hash**，作为审计 / 回滚锚点
- 即便所有过程都被丢弃，用户也能凭起止 hash 用 `git log <start>..<end>` 和 `git diff <start>..<end>` 精确还原

## 起因

作者用 Claude Code 跑大型项目重构，**电脑被跑重启 3 次**。这个 skill 是给主 agent 加的一条死规矩，避免再发生。

## 安装

```bash
git clone https://github.com/zYellow0826/task-snapshot.git
mkdir -p ~/.claude/skills
cp -r task-snapshot/task-snapshot ~/.claude/skills/
```

或者直接把 `task-snapshot/SKILL.md` 拷到 `~/.claude/skills/task-snapshot/SKILL.md` 即可。

Claude Code 启动时会自动加载 `~/.claude/skills/` 下的所有 skill。

## 触发方式

满足任一条件时自动触发：

- 预计涉及 **>10 个文件** 的改动 / 检查
- 预计要跑 **>5 次** Read/Grep/Bash 才能完成
- 用户说「整个项目 / 全仓库 / 批量 / 大重构 / 迁移」这类词
- 用户抱怨 **内存 / 卡 / 重启 / 性能 / 占用**

也可以直接对 Claude 说 `用 task-snapshot 模式跑这个` 强制启用。

## 工作流概览

```
┌─────────────────────────────────────────────────┐
│ Step 1  主 agent: date + git rev-parse          │
│         输出「任务开始」快照（≤15 行）             │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│ Step 2  Agent() 派发 N 个 subagent               │
│         · 并行/串行执行                          │
│         · 阶段性 git commit                      │
│         · 只回结构化摘要（≤200 字）              │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────┐
│ Step 3  主 agent: date + git rev-parse          │
│         输出「任务结束」快照（≤30 行）            │
│         附带 git log/diff/reset 现成命令         │
└─────────────────────────────────────────────────┘
```

## 严禁主 agent 做的事

- ❌ 用 `Read` 一次性读多个大文件来"先了解一下"
- ❌ 用 `Grep` 大范围扫描后把上千行结果留在上下文里
- ❌ 用 `TodoWrite` 写 20+ 条流水任务清单
- ❌ 在每个 subagent 返回后复述"它做了什么、我同意，然后下一步…"
- ❌ 跑长 `Bash` 并把完整输出留在上下文

## 不适用的场景

- 单文件小改、问答、查一个符号 —— 直接做更快
- 用户明确要求「你一步步给我看过程」 —— 遵从用户，但提醒一次内存代价
- 步骤之间强依赖主 agent 推理的多轮判断任务

## License

MIT
