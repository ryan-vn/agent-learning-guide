---
title: Prompt Engineering 实战
week: 1
day: 3
duration: 2小时
---

# Prompt Engineering 实战

> 第 1 周 / Day 3 | 预计 2小时

## 学习目标

今天深入学习 Prompt Engineering 的核心技巧：System Prompt 设计、Few-shot Prompting 和 Chain of Thought。你将动手设计 5 个不同场景的 Prompt，并建立自己的 Prompt 模板库。

## 学习内容

### 1. 学习 System Prompt 的设计技巧

System Prompt 是你和模型之间的「协议」，它定义了模型的角色、行为规则和输出格式。一个精心设计的 System Prompt 可以显著提升输出质量。

**好的 System Prompt 包含以下要素：**

```python
system_prompt = """
你是一个资深的前端技术面试官。你的职责是：
1. 根据候选人的回答评估技术水平
2. 给出专业、客观的评价
3. 指出回答中的亮点和不足
4. 提供改进建议

输出格式：
- 评分：1-10分
- 评价：2-3句话
- 改进建议：具体可执行的建议

注意事项：
- 回答要简洁，不超过200字
- 评价要客观，不带个人偏见
"""
```

**设计原则：**
- 明确角色定位（你是一个...）
- 定义职责范围（你的职责是...）
- 指定输出格式（以 JSON 格式输出...）
- 设定约束条件（不超过200字、使用中文...）
- 给出边界条件（如果不确定，请说「我不确定」...）

### 2. 学习 Few-shot Prompting（给示例让模型学习）

Few-shot Prompting 就是通过提供几个示例来教模型理解你期望的输出格式和风格。这比单纯描述规则有效得多。

**零样本 vs 少样本对比：**

零样本（Zero-shot）——只给指令，不给示例：
```
请将以下中文翻译为英文，风格要专业商务：
输入：我们公司提供一站式解决方案。
```

少样本（Few-shot）——给 2-3 个示例：
```
请将以下中文翻译为英文，风格要专业商务。

示例1：
输入：我们公司提供一站式解决方案。
输出：Our company provides one-stop solutions.

示例2：
输入：期待与您合作共赢。
Output: We look forward to a win-win partnership.

输入：本次合作将实现优势互补。
```

**什么时候用 Few-shot？**
- 需要特定输出格式时（如特定的 JSON 结构）
- 需要特定风格或语气时（如品牌文案风格）
- 任务描述不够精确时，用示例来补充说明

注意：Few-shot 示例会增加 Token 消耗，通常 2-3 个示例就足够了。

### 3. 学习 Chain of Thought（让模型逐步推理）

Chain of Thought（CoT）是一种让模型「分步思考」的技术，能显著提升复杂推理任务的准确率。

**简单指令触发 CoT：**
```
请一步一步地思考并回答以下问题：
一个商店原价 100 元的商品先打 8 折，再打 9 折，
最后加收 5% 的税，最终价格是多少？
```

**自动 CoT（不需要你手动加指令）：**
很多现代模型（包括 GLM-4）已经内置了推理能力，对于数学、逻辑类问题会自动进行分步推理。

**CoT 为什么有效？**
- 将复杂问题拆解为简单步骤，降低每步的推理难度
- 中间步骤可以作为「检查点」，方便发现错误
- 类似你写代码时先写伪代码再写具体实现——分步思考更可靠

**实践建议：**
- 简单任务不需要 CoT（浪费 Token）
- 数学、逻辑、代码分析类任务强烈建议用 CoT
- 可以在 System Prompt 中加入「请逐步推理」作为默认行为

### 4. 练习：设计 5 个不同场景的 Prompt

动手设计以下 5 个场景的 Prompt，每个都要包含 System Prompt 和示例：

1. **代码生成**：输入需求描述，输出 React 组件代码
2. **文案写作**：输入产品信息，输出营销文案
3. **数据提取**：输入非结构化文本，输出 JSON 格式的结构化数据
4. **翻译**：支持多语言翻译，保持特定术语一致性
5. **总结**：输入长文章，输出结构化摘要

## 动手任务

- [ ] 设计一个角色明确的 System Prompt 并测试效果
- [ ] 用 Few-shot 技术实现一个数据提取 Prompt
- [ ] 用 Chain of Thought 解决 3 个逻辑推理问题
- [ ] 设计 5 个场景的完整 Prompt 模板
- [ ] 对比「无 Prompt 技巧」和「用 Prompt 技巧」的输出质量差异

## 推荐资源

1. [Prompt Engineering 指南（中文版）](https://www.promptingguide.ai/zh) - 最全面的 Prompt Engineering 教程，覆盖各种技巧
2. [Prompt Engineering Guide (GitHub)](https://github.com/dair-ai/Prompt-Engineering-Guide) - 开源的 Prompt 工程指南，持续更新

## 前端类比

- **Prompt 设计很像前端组件设计**：你设计一个 React 组件时，需要明确：它接收什么 props（输入）、输出什么 UI（输出）、有什么约束条件（如字数限制、样式要求）。设计 Prompt 也是一样——明确输入格式、输出格式、约束条件。
- **Few-shot 类似给组件传 props 示例**：就像你在 Storybook 中写组件的使用示例一样，Few-shot 就是在告诉模型「我期望的输入输出长这样」。看了示例，模型（和使用组件的开发者）就能理解你的意图。
- **System Prompt 就像组件的 propTypes 定义**：propTypes 定义了组件接收什么类型的 props、哪些是必填的。System Prompt 定义了模型应该扮演什么角色、遵循什么规则、输出什么格式。它们都是「接口协议」。

## 今日产出

写一个 Prompt 模板库：代码生成、文案写作、数据提取、翻译、总结

## 复习问题

1. 什么是 Few-shot Prompting？什么时候用？
2. Chain of Thought 为什么能提升推理效果？
3. 好的 System Prompt 应该包含哪些要素？
