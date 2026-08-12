# patent-prior-art-search

面向发明 / 实用新型的 Agent Skill，用于专利查新、Prior Art Search、
新颖性初判、创造性风险分析、抵触申请筛查、技术特征对比和权利要求修改建议。

## 目录

```text
patent-prior-art-search/
├── SKILL.md
├── README.md
├── INSTALL.md
├── LICENSE
├── prompts/
│   ├── intake.md
│   ├── claim_decomposition.md
│   ├── search_strategy.md
│   ├── prior_art_evaluation.md
│   └── report.md
├── references/
│   ├── output_schema.md
│   ├── search_terms.md
│   └── cn_patent_rules.md
├── examples/
│   └── cn_utility_model.md
└── tests/
    └── smoke_tests.md
```

根目录 `SKILL.md` 只保留路由和关键判断规则，详细流程放在 `prompts/`，
输出格式和司法辖区注意事项放在 `references/`。
