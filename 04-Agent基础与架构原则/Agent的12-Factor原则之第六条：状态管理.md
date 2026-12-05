# Agent的12-Factor原则之第六条：状态管理

**日期**: 2026-12-05 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

12-Factor Agents是HumanLayer提出的构建生产级LLM Agent的十二条工程原则，第六条核心思想是：将Agent状态建模为动作序列的子类型，用状态机/Reducer模式管理状态。

关键要点：
1. Agent的状态（State）应定义为所有动作（Action）的累积结果，即 state = reduce(actions)，而非散落在各处的临时变量。
2. 每次LLM调用或工具执行都产生一个结构化的Action，通过reducer函数将其应用到当前状态，得到新状态。
3. 这种模式使状态转换可预测、可回放、可测试，便于调试和审计。
4. 状态应显式持久化（如存入数据库），支持断点恢复、时间旅行调试和人工接管。
5. 与隐式地在对话历史中携带状态相比，显式状态机让控制流更清晰，避免长上下文导致的状态漂移。

实践意义：在LangGraph等框架中，图节点接收State并返回更新，本质就是这一原则的体现；自己写Agent时也应把'用户输入、工具结果、中间结论'都纳入统一的State结构。

常见追问：状态与上下文窗口的关系是什么？状态是持久化的真相来源，上下文窗口只是状态的投影，应从状态重建而非依赖对话历史。

## 核心考点

- 状态机/Reducer模式
- State是Action的累积结果
- 显式状态持久化
- 可回放与可测试性
- 状态与上下文窗口分离

## 常见追问

> 如何设计一个支持断点恢复的Agent状态存储方案？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-6-launch-pause-resume.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-6-launch-pause-resume.md)
