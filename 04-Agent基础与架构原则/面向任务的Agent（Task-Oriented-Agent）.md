# 面向任务的Agent（Task-Oriented Agent）

**日期**: 2026-12-17 | **类型**: Theory | **原始分类**: Agent设计模式 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

面向任务的Agent是围绕完成特定用户目标而设计的智能体，典型代表是任务型对话系统（如订票、客服、日程管理）。其核心要点如下：

1. 核心目标：理解用户意图（Intent Detection），并填充完成任务所需的槽位（Slot Filling），最终执行动作（Action）完成任务。
2. 经典架构：NLU（自然语言理解）→ 对话状态跟踪（DST）→ 对话策略学习（Policy）→ NLG（自然语言生成），形成闭环。
3. LLM时代的演进：传统方法依赖意图分类器和规则，现在可用 LLM 直接做意图识别和槽位提取，通过 Prompt + Few-shot 即可实现，泛化能力更强。
4. 任务分解：复杂任务需要规划（Planning），将大任务拆解为子任务序列，逐个执行并校验结果，常用 ReAct（推理+行动）模式。
5. 工具调用：任务执行通常依赖外部工具/API，如查询数据库、调用订票接口，Agent 需要决定何时调用、如何传参、如何处理失败。
6. 状态管理：多轮对话中需维护对话历史和任务进度，判断任务是否完成或需要澄清（如缺少必要槽位时主动追问）。

常见追问点：如何处理用户意图不明确的情况（澄清策略）？任务失败如何回退重试？如何评估任务完成率？与传统聊天机器人的区别是什么？

## 核心考点

- 意图识别
- 槽位填充
- 对话状态跟踪
- 任务规划
- 工具调用

## 常见追问

> 在LLM时代，如何用Prompt工程替代传统的NLU管道来实现意图识别和槽位填充？

**参考链接**: [https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/task_oriented_agent.ipynb](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/task_oriented_agent.ipynb)
