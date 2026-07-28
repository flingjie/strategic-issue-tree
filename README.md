# strategic-issue-tree

> 用 MECE 问题树方法帮助结构化复杂技术战略决策 —— 个人版 McKinsey Problem Solving Agent。

一个 [Claude Code](https://claude.ai/code) Skill，不直接给答案，而是帮用户构造"如何思考问题"的框架。

## 核心理念

传统 ChatGPT 模式：你问"要不要转AI方向？"→ 它给一堆建议。

这个 Skill：**把模糊问题拆解为结构化问题树，找到关键杠杆点，并生成行动方案。**

```
             是否转AI方向？
                    |
     --------------------------------
     |              |               |
  方向机会       个人匹配        风险约束
     |              |               |
 市场增长      技能可迁移性     财务缓冲
 技术周期      内在动机        时间窗口
 天花板        学习成本        机会成本

                    ↓
            关键判断节点
                    ↓
             战略选择 (2-3 scenarios)
                    ↓
         行动方案 (战略树 + 2周行动)
```

## 工作流程

5 个阶段，严格线性推进，每阶段确认后才进入下一步：

| 阶段 | 做什么 | 产出 |
|------|--------|------|
| **Phase 1** | 问题重构 —— 你真正在纠结什么？ | 2-3 个重构版本供选择 |
| **Phase 2** | Issue Tree 展开 —— MECE 4 维度全树展示 | 结构化问题树 |
| **Phase 3** | 假设驱动诊断 —— 锁定关键决策节点 | 1-2 个核心判断 |
| **Phase 4** | 战略选择 —— 2-3 个 scenario 对比 | 条件/风险/第一步 |
| **Phase 5** | 行动方案 —— 战略树 + 2 周行动 | 可直接执行 |

## 设计原则

- **MECE**（Mutually Exclusive, Collectively Exhaustive）—— 不重复、不遗漏
- **Hypothesis-Driven** —— 先提假设再验证，不全量分析
- **Leverage-First** —— 找"这个明确了，其他就不重要了"的节点
- **不替用户做决定** —— 呈现结构和选项，选择权归用户

## 目录结构

```
strategic-issue-tree/
├── SKILL.md                         # 核心 Skill 指令
├── frameworks/
│   └── tech-strategy.yaml           # MECE 框架：维度、追问、默认假设
├── templates/
│   ├── issue_tree.md                # Issue Tree 输出模板
│   └── action_plan.md               # 行动方案输出模板
└── analyses/                        # 分析记录（不提交到 git）
```

## MVP 范围

当前仅支持 **个人技术战略决策**，例如：

- 要不要转 AI 方向？
- 深入 Agent 还是继续做后端？
- 下一个技术方向该如何选择？

后续版本将支持项目选择、创业决策等更多场景。

## 灵感来源

- [McKinsey Issue Tree](https://en.wikipedia.org/wiki/Issue_tree) —— 问题结构化
- 好战略，坏战略 (Rumelt) —— 找关键挑战
- ONE Thing (Keller) —— 找最大杠杆
- 深度工作 (Newport) —— 执行路径
- 优秀到不能被忽视 (Newport) —— 能力积累
