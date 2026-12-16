# [Agent] 12-Factor 原则第 2 条

**日期**: 2026-12-16 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

12-Factor Agents 是将传统 12-Factor 应用方法论扩展到 AI Agent 系统的设计原则，用于指导构建可维护、可部署的生产级 Agent。第 2 条 Factor 强调：将 Agent 视为可中断、可恢复的持久化过程，而不是一次性的请求-响应。核心要点：1) Agent 的运行状态（对话历史、中间结果）应持久化到外部存储（如数据库、日志），而不是只存在于内存中；2) 每个状态转换都应是原子的、可重放的，崩溃后可从检查点恢复；3) Agent 的执行被建模为状态机，LLM 调用只是状态转移的驱动器，业务逻辑不依赖单次 LLM 输出的偶然性；4) 通过持久化实现人机协作（HITL）：Agent 可在任意状态暂停等待人类审批，再继续执行；5) 便于调试、审计和回放。常见追问：为什么不能把 Agent 写成简单的同步函数调用？如何设计状态检查点（checkpoint）的粒度？持久化存储选型（关系库 vs 事件日志）如何权衡？

## 核心考点

- Agent状态持久化
- 可中断可恢复
- 状态机建模
- 检查点与重放
- 人机协作HITL

## 常见追问

> 如何设计 Agent 的检查点粒度，才能在恢复成本与一致性之间取得平衡？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-02-own-your-prompts.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-02-own-your-prompts.md)
