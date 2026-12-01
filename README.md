# AI Agent & LLM 每日论文精读知识库

> **目标**：每天精读 1 篇高价值论文，覆盖 **Agent 开发、Agent 评测、大模型应用开发** 三大方向，实现“从小白到深入理解”并反哺工程实战。

## 一、 学习体系约定

- **选题配比**：经典奠基（40%）+ 近期前沿（40%）+ 工业界系统/评测报告（20%），经典与前沿交替推进。
- **深度控制**：适度深入——确保完全理解核心机制、实验设计、消融结论与工程落地边界，不堆砌无意义的纯数学推导。
- **学习方式**：先输出完整的五步精读笔记并归档，再通过对话式问答与费曼检验深化理解。
- **周节奏（5 + 1 + 1）**：
  - 周一至周五：每天 1 篇精读。
  - 周六：本周 5 篇横向对比与复盘（存放在 `weekly/`）。
  - 周日：弹性补课、代码复现或休息。

## 二、 目录结构

```text
ai-paper-daily/
├── README.md                  # 总览与论文索引表
├── templates/
│   └── paper-note-template.md # 单篇论文标准笔记模板
├── papers/
│   └── YYYY-MM/               # 按月归档的每日论文笔记
└── weekly/                    # 每周主题横向对比与复盘
```

## 三、 论文阅读索引

| 日期 | 编号 | 论文标题 | 类型 | 所属模块 | 核心关键词 | 笔记链接 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-01 | Day 01 | ReAct: Synergizing Reasoning and Acting in Language Models | 经典奠基 | Agent 架构 | Thought-Action-Observation, 幻觉抑制, 轨迹推理 | [Day01-ReAct.md](papers/2026-12/Day01-ReAct.md) | 已完成 |
| 2026-12-01 | Day 02 | Agent-as-a-Judge: Evaluate Agents with Agents | 近期前沿 | Agent 评测 | 主动取证裁判, DevAI, 轨迹与需求级评测 | [Day02-Agent-as-a-Judge.md](papers/2026-12/Day02-Agent-as-a-Judge.md) | 学习中 |
