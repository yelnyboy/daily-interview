# 从零实现Agent的思考预算（Thinking Budgets）

**日期**: 2026-12-24 | **类型**: Theory | **原始分类**: Agent设计模式 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 高级 | **来源**: GitHub

## 解答

思考预算（thinking budget）是控制推理型LLM（如Claude extended thinking、DeepSeek-R1）在生成最终答案前允许消耗的思考token上限的机制。从零实现要点如下：

1. 核心原理：推理模型输出分为思考片段（thinking）与最终回答（answer），预算通过API参数（如max_tokens、thinking.budget_tokens）或提示词约束思考长度。
2. 实现方式一（API层）：调用支持思考的模型时设置budget参数，模型在预算内自我截断思考并强制输出结论。
3. 实现方式二（提示层）：在系统提示中明确要求'用不超过N个token思考'，并配合输出解析器截取思考与回答的分隔标记（如<think>...</think>）。
4. 预算动态调整：根据任务难度分级设定预算——简单任务低预算节省成本，复杂任务高预算提升质量；可先用小预算试探，失败后升级重试（escalation策略）。
5. 成本与延迟权衡：思考token同样计费且增加首token延迟，需在准确率与成本间做权衡，可通过评估集找到最优预算点。

常见追问：预算用尽但模型没得出结论怎么办？——需实现强制收尾逻辑，如注入'请立即总结'的提示或截断后重新发起低预算请求。

## 核心考点

- 思考token预算控制
- 推理模型extended thinking
- 成本与质量权衡
- 动态预算分配
- 思考与回答分段解析

## 常见追问

> 如何根据任务难度自动动态调整思考预算以平衡成本与准确率？

**参考链接**: [https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/thinking_budgets_from_scratch.ipynb](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/thinking_budgets_from_scratch.ipynb)
