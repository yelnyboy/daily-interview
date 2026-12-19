# Agent设计模式实战：ShopGenie 购物助手项目解析

**日期**: 2026-12-19 | **类型**: Theory | **原始分类**: Agent设计模式 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 高级 | **来源**: GitHub

## 解答

ShopGenie 是一个典型的电商购物 Agent 项目，其设计综合运用了多种 Agent 设计模式，是面试中考察 Agent 架构能力的常见案例。

1. ReAct 模式：核心循环为 Reason（思考）→ Act（调用工具）→ Observe（观察结果）→ 再思考，Agent 根据用户需求（如"帮我找性价比最高的耳机"）逐步推理并决定调用哪个工具。

2. 工具使用模式：通常封装搜索商品、查询价格、比较规格、下单等工具，每个工具有清晰的输入输出 Schema，LLM 通过 Function Calling 选择工具。

3. 规划-执行模式：复杂任务先拆解为子任务列表（Plan），再逐个执行（Execute），失败时可重规划（Replan）。

4. 记忆模式：短期记忆保存对话上下文和中间结果（如候选商品列表），长期记忆存储用户偏好（预算、品牌倾向）。

5. 反思模式：执行后对结果进行自我评估，如发现商品不符合预算约束则回溯调整。

架构要点：需要处理工具调用失败重试、多轮工具链式调用、用户确认环节（如下单前的确认），以及输出结构化（JSON）保证可解析。

常见追问：如何防止 Agent 误下单（引入人工确认门控/Human-in-the-loop）；如何评估 Agent 效果（端到端任务成功率、工具调用准确率）。

## 核心考点

- ReAct模式
- 工具调用与Function Calling
- 规划-执行-重规划
- 短期/长期记忆设计
- Human-in-the-loop确认机制

## 常见追问

> 如果用户需求模糊（如"买个性价比高的礼物"），ShopGenie 应如何通过多轮交互和记忆来澄清并完成推荐？

**参考链接**: [https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/ShopGenie.ipynb](https://github.com/NirDiamant/GenAI_Agents/blob/main/all_agents_tutorials/ShopGenie.ipynb)
