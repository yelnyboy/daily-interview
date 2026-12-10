# 使用 PydanticAI 构建简单对话型 Agent

**日期**: 2026-12-10 | **类型**: Theory | **原始分类**: Agent框架 | **路线图模块**: 08-Agent框架与生态系统 | **难度**: 中级 | **来源**: GitHub

## 解答

PydanticAI 是一个基于 Pydantic 的 Python Agent 框架，核心特点是利用类型安全和结构化输出来构建 LLM 应用。要点如下：
1. Agent 定义：通过 Agent(model, instructions=...) 创建 Agent 实例，instructions 相当于系统提示词，定义 Agent 的角色和行为。
2. 模型抽象：支持多种模型后端（OpenAI、Anthropic、Groq 等），通过模型字符串或模型对象注入，切换模型无需改业务代码。
3. 类型安全：依赖 Pydantic 进行输入输出验证，可定义 result_type 为 Pydantic 模型，让 LLM 输出结构化 JSON 并自动校验。
4. 工具调用：使用 @agent.tool 装饰器注册函数，Agent 运行时可自主决定调用，函数签名和 docstring 会作为工具描述传给 LLM。
5. 运行与依赖注入：通过 agent.run() 或 agent.run_sync() 执行，支持 deps 参数注入运行时依赖（如数据库连接），便于测试。
6. 对话记忆：使用 message_history 参数传入历史消息实现多轮对话，框架本身无状态，便于水平扩展。

常见追问：与 LangChain 相比 PydanticAI 的优势是什么（类型安全、更轻量、Pydantic 原生集成）？如何做流式输出（run_stream）？如何测试工具函数（直接单测普通函数）？

## 核心考点

- Agent与instructions系统提示
- Pydantic结构化输出校验
- 工具注册装饰器
- 依赖注入与可测试性
- 多轮对话message_history

## 常见追问

> PydanticAI 与 LangChain/LangGraph 在类型安全和结构化输出方面有什么差异？

**参考链接**: [https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/simple_conversational_agent-pydanticai.ipynb](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/simple_conversational_agent-pydanticai.ipynb)
