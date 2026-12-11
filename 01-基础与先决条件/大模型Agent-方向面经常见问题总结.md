# 大模型/Agent 方向面经常见问题总结

**日期**: 2026-12-11 | **类型**: Theory | **原始分类**: 基础与先决条件 | **路线图模块**: 01-基础与先决条件 | **难度**: 中级 | **来源**: GitHub

## 解答

这类面经通常考察候选人综合基础，常见问题可归纳为以下几类：

1. Transformer 基础：Self-Attention 的计算过程、QKV 的含义、多头注意力作用、位置编码（正弦编码 vs RoPE）。
2. 大模型训练与微调：预训练/微调/RLHF 三阶段区别，LoRA 等参数高效微调原理，常见微调数据构造方式。
3. 推理优化：KV Cache 原理，量化（INT8/INT4），解码策略（greedy、top-k、top-p、temperature）。
4. RAG 与 Agent：向量数据库选型、Embedding 模型、召回与重排流程；Agent 的规划-工具-记忆基本架构，ReAct 模式。
5. 工程基础：Python 异步编程、并发处理、Prompt 注入等安全问题。

回答建议：
- 先给结论再展开，体现结构化表达；
- 结合自己做过的项目举例，说明技术选型原因；
- 对不确定的问题坦诚说明思路，展示推理过程而非硬背。

常见追问：
- 你在项目中遇到过什么 LLM 相关的坑，如何解决？
- 如何评估一个 RAG 系统的效果？
- Agent 的记忆机制有哪些实现方式？

## 核心考点

- Transformer 基础
- 微调与 LoRA
- 推理优化
- RAG 流程
- Agent 架构

## 常见追问

> 请结合你的项目经验，说明一次完整的 LLM 应用从需求到上线的流程。

**参考链接**: [https://github.com/wolverinn/Waking-Up](https://github.com/wolverinn/Waking-Up)
