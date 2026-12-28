# Agent 的 12-Factor 原则第 5 条

**日期**: 2026-12-28 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

Agent 的 12-Factor（借鉴 Web 应用的 12-Factor 方法论）是构建可靠 LLM Agent 的工程原则。第 5 条通常是「将状态持久化（Stateless processes / Persistent state）」，即：Agent 的执行过程应尽量无状态化，所有对话状态、记忆、中间结果都应外置到持久化存储（数据库、缓存、检查点文件）中。

核心要点：
1. 无状态设计：Agent 进程本身不保存会话状态，便于水平扩展和故障恢复。
2. 状态外置：会话历史、工具调用记录、任务进度存入外部存储，如 Redis、Postgres。
3. 可恢复性：进程崩溃或重启后，能从检查点恢复执行，实现断点续跑。
4. 可观测性：状态外置便于审计、回放和调试 Agent 的完整执行轨迹。
5. 与记忆系统配合：短期记忆（会话上下文）与长期记忆（向量库）分离管理。

常见追问：
1. 如何设计 Agent 的检查点机制（如 LangGraph 的 checkpoint）。
2. 状态序列化时如何处理不可序列化的对象（如文件句柄、连接）。
3. 多实例部署时如何保证会话粘性或状态一致性。

## 核心考点

- 无状态设计
- 状态持久化
- 检查点与恢复
- 水平扩展
- 可观测性

## 常见追问

> 如果 Agent 执行到一半进程崩溃，如何基于外置状态实现断点续跑？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-5-unify-execution-state.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-5-unify-execution-state.md)
