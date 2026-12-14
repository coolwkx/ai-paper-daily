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
├── translations/              # 论文完整中文译本与配图
└── weekly/                    # 每周主题横向对比与复盘
```

## 三、 论文阅读索引

| 日期 | 编号 | 论文标题 | 类型 | 所属模块 | 核心关键词 | 笔记链接 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-01 | Day 01 | ReAct: Synergizing Reasoning and Acting in Language Models | 经典奠基 | Agent 架构 | Thought-Action-Observation, 幻觉抑制, 轨迹推理 | [Day01-ReAct.md](papers/2026-12/Day01-ReAct.md) | 已完成 |
| 2026-12-01 | Day 02 | Agent-as-a-Judge: Evaluate Agents with Agents | 近期前沿 | Agent 评测 | 主动取证裁判, DevAI, 轨迹与需求级评测 | [Day02-Agent-as-a-Judge.md](papers/2026-12/Day02-Agent-as-a-Judge.md) | 学习中 |
| 2026-12-02 | Day 03 | MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework | 经典奠基 | Multi-Agent | SOP 流水线, 结构化通信, Pub-Sub 消息池 | [Day03-MetaGPT.md](papers/2026-12/Day03-MetaGPT.md) | 学习中 |
| 2026-12-03 | Day 04 | Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models | 近期前沿 | 上下文工程 | Evolving Playbook, 增量 Delta 更新, 防上下文坍缩 | [Day04-ACE.md](papers/2026-12/Day04-ACE.md) | 学习中 |
| 2026-12-04 | Day 05 | Let's Verify Step by Step | 经典奠基 | 推理与 RL | PRM vs ORM, PRM800K, 过程监督, Best-of-N, 主动学习 | [Day05-LetsVerifyStepByStep.md](papers/2026-12/Day05-LetsVerifyStepByStep.md) | 学习中 |
| 2026-12-04 | Day 06 | Time to Ground: Can GUI Grounding Match Human Efficiency? (ScreenSpot-Efficiency) | 近期前沿 | Agent 评测 | GUI Grounding, ScreenSpot-Efficiency, H-GATE, 延迟-准确率权衡 | [Day06-ScreenSpot-Efficiency.md](papers/2026-12/Day06-ScreenSpot-Efficiency.md) | 学习中 |
| 2026-12-08 | Day 07 | Reflexion: Language Agents with Verbal Reinforcement Learning | 经典奠基 | Agent 架构 | 口头强化学习, 自我反思, 情景记忆, 评估器瓶颈 | [Day07-Reflexion.md](papers/2026-12/Day07-Reflexion.md) | 学习中 |
| 2026-12-09 | Day 08 | Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents | 近期前沿 | GUI Agent | Mixture-of-Grounding, 前瞻式分层规划, 通才-专才组合, OSWorld | [Day08-Agent-S2.md](papers/2026-12/Day08-Agent-S2.md) | 学习中 |
| 2026-12-10 | Day 09 | SWE-bench: Can Language Models Resolve Real-World GitHub Issues? | 经典奠基 | Agent 评测 | 真实仓库级基准, Docker 沙盒, FAIL_TO_PASS/PASS_TO_PASS, SWE-bench Verified | [Day09-SWE-bench.md](papers/2026-12/Day09-SWE-bench.md) · [完整译本](translations/SWE-bench/SWE-bench_ICLR2024_完整中文译本.md) | 学习中 |
| 2026-12-14 | Day 10 | Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning | 近期前沿 | 推理与 RL | 交替推理检索, Retrieved Token Masking, PPO vs GRPO, 结果奖励 | [Day10-Search-R1.md](papers/2026-12/Day10-Search-R1.md) | 学习中 |
