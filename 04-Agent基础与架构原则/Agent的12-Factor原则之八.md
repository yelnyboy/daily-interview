# Agent的12-Factor原则之八

**日期**: 2026-12-29 | **类型**: Theory | **原始分类**: Agent基础 | **路线图模块**: 04-Agent基础与架构原则 | **难度**: 中级 | **来源**: GitHub

## 解答

12-Factor Agents是Phillip Liu提出的构建可靠LLM Agent的工程原则，借鉴了12-Factor App的思想。第8条原则是"Own your prompts（掌控你的提示词）"：将提示词视为一等公民的代码资产，而不是隐藏在框架内部的黑盒。核心要点如下：1. 提示词是Agent行为的核心逻辑，必须由开发者显式拥有和版本控制，像管理源代码一样管理提示词；2. 不要完全依赖框架自动生成的提示词，框架内置提示词往往针对通用场景优化，无法适配特定业务需求；3. 提示词应存储在版本控制系统中，配合评估（eval）体系进行回归测试，每次修改都能验证行为变化；4. 将提示词模块化组织，明确系统提示、工具描述、上下文注入等各部分职责；5. 在生产环境中对提示词进行灰度发布和A/B测试，追踪不同版本的效果指标。实践建议：把提示词放在独立文件中而非硬编码，建立提示词变更的评审流程，配合evals防止提示词退化。常见追问：如何评估提示词修改的效果？答案是需要建立自动化评估集，用回归测试对比修改前后的任务成功率。

## 核心考点

- 提示词工程
- 版本控制
- Agent框架
- 评估回归测试
- 提示词所有权

## 常见追问

> 如何为提示词建立自动化评估（evals）体系以防止修改导致行为退化？

**参考链接**: [https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-8-own-your-control-flow.md](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-8-own-your-control-flow.md)
