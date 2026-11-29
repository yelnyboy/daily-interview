# 探索主流 Agentic 框架（Explore Agentic Frameworks）

**日期**: 2026-11-29 | **类型**: Theory | **原始分类**: Agent框架 | **路线图模块**: 08-Agent框架与生态系统 | **难度**: 中级 | **来源**: GitHub

## 解答

主流 Agentic 框架对比分析：
1. LangChain/LangGraph：生态最完整，LangGraph 通过状态图（StateGraph）实现有循环的 Agent 流程，适合构建可控的多步骤工作流。
2. AutoGen（微软）：以多智能体对话为核心，支持人类介入（human-in-the-loop），擅长多角色协作任务。
3. CrewAI：基于角色（Role）和任务（Task）的抽象，用团队协作隐喻组织多个 Agent，上手简单。
4. LlamaIndex：除 RAG 外也提供 Agent 能力，与数据管道结合紧密。
5. OpenAI Agents SDK / Function Calling：轻量级方案，直接基于原生工具调用构建，适合简单场景。
6. Semantic Kernel（微软）：企业级，与 .NET/Python 生态集成好，支持规划（Planner）模式。
选择框架时的考量维度：是否需要多智能体协作、状态管理与持久化、流式输出支持、可观测性（如 LangSmith）、与现有技术栈的兼容性、调试与回放能力。趋势上，框架正从链式（Chain）走向图式（Graph）编排，强调可控性与人机协同。面试中常要求现场用某一框架实现一个 ReAct Agent 或对比各框架的优缺点。

## 核心考点

- LangGraph状态图
- AutoGen多智能体对话
- CrewAI角色任务
- 框架选型维度
- 可观测性与调试

## 常见追问

> 如果让你从零实现一个最小可用的 Agent 框架，你会设计哪些核心抽象？

**参考链接**: [https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/02-explore-agentic-frameworks](https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/02-explore-agentic-frameworks)
