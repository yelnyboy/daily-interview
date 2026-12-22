# [Agent] 十二要素原则之第十条

**日期**: 2026-12-22 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

十二要素Agent（12-Factor Agents）是 Phillip Liu 总结的构建可靠LLM Agent的工程原则，第十条强调：将Agent的'控制流'与'业务逻辑'分离，即用代码而非提示词来编排流程。核心要点：1. Agent的决策（何时调用工具、何时结束）应由确定性代码控制，而不是让LLM自由发挥；2. 提示词只负责单步任务（如抽取信息、生成回复），流程编排交给传统代码（状态机、while循环）；3. 这样做的好处是行为可预测、可测试、可回放调试；4. 便于设置超时、重试、降级等工程化控制；5. 与'Agent即循环'的思想一致：Agent本质是一个while循环，LLM只是循环内的一个函数调用。常见追问：如何在自主性与可控性之间权衡；哪些场景适合让LLM自主规划（如开放式任务），哪些必须代码控制（如支付、审批等关键流程）。

## 核心考点

- 控制流与业务逻辑分离
- 代码编排
- 可测试性
- 状态机
- Agent即循环

## 常见追问

> 什么场景下应该放宽控制，让LLM自主决定执行路径？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-10-small-focused-agents.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-10-small-focused-agents.md)
