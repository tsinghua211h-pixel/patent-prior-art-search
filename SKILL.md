---
name: patent-prior-art-search
description: >
  Perform patent prior-art searches and preliminary novelty/inventive-step analysis
  for invention and utility-model proposals. Use when the user provides a claim,
  disclosure, technical proposal, product concept, or known patent and wants prior-art
  searching, novelty checking, inventive-step risk analysis, conflicting-application
  screening, claim-feature comparison, or claim-amendment suggestions.
license: MIT
compatibility: >
  Requires network access and a host capable of web/patent-database search.
  Legal rules and bibliographic dates must be verified against current authoritative sources.
metadata:
  version: "1.0.0"
  language: "zh-CN"
  primary-jurisdiction: "CN"
---

# Patent Prior Art Search

本 Skill 用于专利申请前的现有技术检索、新颖性初判与创造性初判。

## 路由

按顺序读取并执行：

1. `prompts/intake.md`
2. `prompts/claim_decomposition.md`
3. `prompts/search_strategy.md`
4. `prompts/prior_art_evaluation.md`
5. `prompts/report.md`

需要具体格式、术语和中国规则注意事项时，再读取：

- `references/output_schema.md`
- `references/search_terms.md`
- `references/cn_patent_rules.md`

## 触发条件

用于：专利查新、prior art search、新颖性检索、创造性风险分析、找类似专利、
D1/D2/D3 对比、抵触申请筛查、权利要求修改建议。

## 推荐输入

- 查新对象：发明 / 实用新型
- 目标国家或地区
- 拟申请日 / 优先权日
- 独立权利要求
- 核心创新点
- 已知相关专利（如有）
- 查新重点

若只有自然语言方案，不得停止；先提取“待查新技术特征集合”，再继续检索。

## 核心规则

### 新颖性
原则上看单篇对比文件是否直接或必然披露全部必要技术特征及其组合关系。
不得用 D1+D2+D3 拼接否定新颖性。

### 创造性
至少分析：
1. 最接近现有技术；
2. 区别特征；
3. 技术效果；
4. 客观技术问题；
5. 其他现有技术的技术启示；
6. 结合动机；
7. 组合后是否自然得到本方案。

禁止机械拼接 D1 + D2。

## 检索要求

- 先拆权利要求，再检索；
- 中文 + 英文；
- 同义词 + 上位概念 + 功能表达；
- 从高相关文献提取 IPC/CPC；
- 追踪家族、backward citations、forward citations；
- 关键日期和法律状态回到权威来源核验；
- 记录主要检索式；
- 对关键特征给出文献证据位置；
- 不得只凭标题或摘要作最终判断。

## 风险等级

统一使用：高风险 / 中风险 / 低风险 / 未确定。

禁止绝对化措辞，例如：
- 百分之百能授权
- 绝对没有现有技术
- 肯定不侵权

查新不等同于侵权分析。

## 完整结束条件

只有在已完成独权拆分、中英文检索、IPC/CPC、最接近现有技术阅读、
重要家族与引用检查、特征矩阵、新颖性与创造性初判、关键日期检查、
检索范围与局限说明后，才可称为一轮完整查新。
