# Agent 工具使用（Tool Use）

**日期**: 2026-12-21 | **类型**: Theory | **原始分类**: 工具使用 | **路线图模块**: 05-工具使用与集成 | **难度**: 中级 | **来源**: GitHub

## 解答

工具使用是 Agent 区别于纯 LLM 对话的核心能力，指模型通过调用外部工具（搜索、计算器、API、代码执行器等）来扩展自身能力边界。关键要点：1) 工具定义：通常以 JSON Schema 描述工具的名称、功能、参数和返回值，注入到系统提示或专用 API 中；2) 调用流程：用户输入 → 模型判断是否需要工具 → 生成结构化调用（函数名+参数）→ 运行时执行工具 → 将结果回填给模型 → 模型生成最终回答，形成 ReAct 式循环；3) Function Calling：OpenAI/Anthropic 等提供原生函数调用接口，模型输出保证可解析的结构化 JSON，比提示词解析更可靠；4) 工具选择：模型基于语义匹配选择工具，工具过多时需做检索或分层路由；5) 错误处理：工具执行失败时需将错误信息返回模型让其重试或换方案。常见追问点：如何设计工具描述让模型准确调用？工具数量很多时怎么办（工具检索/RAG over tools）？如何防止模型生成非法参数（Schema 校验、重试机制）？并行工具调用如何实现？工具调用结果过长如何截断或摘要？

## 核心考点

- Function Calling
- 工具 Schema 定义
- ReAct 循环
- 工具结果回填
- 错误处理与重试

## 常见追问

> 当 Agent 可用工具超过几十个时，如何设计工具检索与路由机制来保证调用准确率？

**参考链接**: [https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/04-tool-use](https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/04-tool-use)
