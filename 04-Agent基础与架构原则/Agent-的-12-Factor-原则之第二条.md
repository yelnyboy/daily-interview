# Agent 的 12-Factor 原则之第二条

**日期**: 2026-11-30 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

背景：12-Factor Agents 是一套构建可靠 LLM Agent 的工程实践原则（由 Humanlayer 提出），借鉴软件工程的 12-Factor 方法论，用于指导 Agent 的设计、开发和运维。

第二条原则的核心内容："Own your control flow（掌控你的控制流）"，即不要把 Agent 的控制流完全交给 LLM 或框架的黑盒循环，开发者应该自己编写控制流代码，让 LLM 只负责单步决策。

要点分述：
1. 传统做法是把 prompt 扔进一个 while 循环让 LLM 自主决定何时结束，这会导致行为不可预测、难以调试。
2. 正确做法是用普通代码（如 Python 的 if/else、for 循环）编排流程，LLM 只在需要智能判断的节点被调用。
3. 这样可以精确控制重试次数、退出条件、超时和降级策略。
4. 便于编写单元测试：控制流是确定性代码，可以 mock LLM 调用来测试。
5. 便于观测和调试：每一步的输入输出都可被显式记录。

常见追问：这与 ReAct 循环是否矛盾？不矛盾，ReAct 可以作为控制流中的一个子环节由代码显式驱动，而不是隐藏在框架内部。

## 核心考点

- Own your control flow
- LLM 单步决策
- 确定性代码编排
- 可测试性
- 可观测性

## 常见追问

> 如果完全由框架托管控制流，会带来哪些调试和可靠性上的具体问题？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-2-own-your-prompts.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-2-own-your-prompts.md)
