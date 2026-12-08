# AI Agent 的安全保障

**日期**: 2026-12-08 | **类型**: Theory | **原始分类**: Agent安全 | **路线图模块**: 11-安全与可信赖性 | **难度**: 高级 | **来源**: GitHub

## 解答

AI Agent 安全是部署自主智能体前必须解决的核心问题，主要风险与对策包括：
1. 提示注入（Prompt Injection）：攻击者在工具返回内容或用户输入中嵌入恶意指令，劫持 Agent 行为；对策是对工具输出做隔离与过滤、使用结构化输入、对指令与数据做明确区分。
2. 越权工具调用：Agent 可能被诱导执行危险操作（如删库、转账）；对策是最小权限原则、敏感操作需人工确认（Human-in-the-loop）、工具调用白名单与速率限制。
3. 数据泄露：Agent 可能在上下文中携带敏感信息并泄露给第三方工具或 API；对策是对上下文脱敏、限制外部传输内容、输出审查。
4. 间接注入与供应链风险：恶意网页、文档、代码仓库都可能成为注入载体；对策是沙箱执行、来源可信验证。
5. 记忆投毒：长期记忆被污染后影响后续决策；对策是对写入记忆的内容做校验与审计。
6. 可观测与审计：记录完整轨迹（trace）、工具调用日志，便于事后追溯与回滚。
7. 输出安全：对生成内容做内容安全过滤，防止生成有害信息。
常见追问：如何在 LangChain/LangGraph 中实现人工审批节点；提示注入与 SQL 注入的类比与差异；如何设计 Agent 的权限分级体系。

## 核心考点

- 提示注入防护
- 最小权限原则
- Human-in-the-loop
- 沙箱与隔离
- 审计与可观测性

## 常见追问

> 请设计一个方案，防止 Agent 在读取网页内容时被间接提示注入攻击。

**参考链接**: [https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/18-securing-ai-agents](https://github.com/microsoft/ai-agents-for-beginners/tree/main/translations/zh-CN/18-securing-ai-agents)
