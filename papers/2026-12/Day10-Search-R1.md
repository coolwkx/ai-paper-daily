# [Day 10] Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning

- **论文原文**：Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning (COLM 2025 / arXiv 2025.03)
- **作者 / 机构**：Bowen Jin, Hansi Zeng, Zhenrui Yue, Jinsung Yoon, Sercan Ö. Arık, Dong Wang, Hamed Zamani, Jiawei Han（UIUC, UMass Amherst, Google Cloud AI Research）
- **论文链接**：https://arxiv.org/abs/2503.09516
- **开源代码**：有 — [PeterGriffinJin/Search-R1](https://github.com/PeterGriffinJin/Search-R1)（基于 `verl` 框架实现）
- **类型**：近期前沿
- **所属模块**：推理与 RL（Agentic Search & Multi-Turn Tool-Use RL）
- **阅读日期**：2026-12-14
- **个人难度反馈**：待填写（太基础 / 刚刚好 / 偏硬核）

---

## 1. 破冰速览（小白视角）

- **一句话总结**：别再靠“写死提示词”教大模型什么时候去搜网页了——**Search-R1** 把搜索引擎当成强化学习（RL）环境，只用最终答案是否正确的简单结果奖励（Exact Match），就通过 PPO / GRPO 训练出会**自主交替执行“深度思考 (`<think>`) $\leftrightarrow$ 多次动态检索 (`<search>`)”**的原生搜索推理模型，并发现了一个决定生死的技术细节：**必须把检索回来的外部文本从梯度计算中 Mask 掉（Retrieved Token Loss Masking）**。
- **解决什么痛点**：
  1. **纯推理模型（如 o1 / DeepSeek-R1）的“知识孤岛”痛点**：数学、代码靠模型内部“慢思考”就能推导，但一旦碰到事实性、长尾或时效性问题，模型没有外部知识入口，只能越推理越自信地胡编（Hallucination）。
  2. **传统 RAG / Prompting Agent（如 ReAct、IRCoT）的“死板与高成本”痛点**：传统 RAG 只在开头搜一次，信息不够也无法补搜；而 IRCoT / Search-o1 依赖人工编写复杂的少样本 Prompt 或外挂总结模块，小模型（3B–7B）往往学不会在复杂多跳问题中拆解检索词、辨别搜索噪声并及时纠偏。
  3. **多轮外部环境交互下的 RL 训练崩溃痛点**：如果直接把 DeepSeek-R1 的单轮纯生成 RL 照搬到“生成 $\rightarrow$ 调用工具 $\rightarrow$ 注入外部文本 $\rightarrow$ 继续生成”的轨迹上，外部返回的网页噪声会污染策略梯度，导致训练极度震荡甚至崩溃。
- **直觉类比**：
  - **传统 RAG** 像是**“开考前只准去图书馆借 3 篇参考资料带进考场，答题途中发现资料缺关键一页也不准再去借”**。
  - **IRCoT / ReAct（Prompt 驱动）** 像是**“给考生发了一本《查资料操作手册》，规定先想一步再查一次”**，但考生自己并没有真正通过大量做题练出“查不到就换关键词再查”的肌肉记忆。
  - **Search-R1** 则是**“闭卷刷真题实战训练（RL）”**：考官不教考生中间每一步怎么查（不用过程标注 PRM，也不用昂贵的 SFT 轨迹蒸馏），只看最后交卷的答案对不对；同时教务处立了一条铁规矩——**老师批改复盘时（算梯度更新），只评估考生自己写的推理和搜索词，绝不把图书馆复印页上的字算成考生自己的文笔去强迫模型背诵（Retrieved Token Masking）**。
- **为什么值得读**：
  1. **Deep Research / Agentic RAG 的开源基石范式**：它是理解 OpenAI Deep Research、Perplexity 等新一代“搜索即推理”架构如何用端到端 RL 训练出来的最佳入门与实战范本（直接衔接 Day 05《Let's Verify Step by Step》的过程 vs 结果监督讨论）。
  2. **极高的工程含金量（`verl` 实操模板）**：论文没有堆砌华而不实的模块，而是精准击中了多轮工具调用 RL 的工程核心——**异步/多轮 Rollout 状态机、Retrieved Token Masking、极简 Rule-based Outcome Reward、Base vs Instruct 在 PPO/GRPO 上的收敛差异**。

---

## 2. 技术脉络（前后引文定位）

- **前世（Backward Lineage）**：
  - **推理-行动交替范式（ReAct, Yao et al., 2023；IRCoT, Trivedi et al., 2022）**：确立了让 LLM 交替生成思维链与检索动作（Thought $\rightarrow$ Search $\rightarrow$ Observation）的交互结构，但完全停留在冻结模型的 Prompting / 启发式流水线层面，遇到检索失败或关键词偏差时缺乏内生的策略自愈能力。
  - **纯推理 RL 范式（OpenAI-o1 / DeepSeek-R1, 2024–2025）**：证明了无需人工步骤标注，仅靠基于规则的结果奖励 + RL（PPO/GRPO）就能涌现自我反思与长程推理，但局限在封闭世界（数学/代码），无法与外部实时工具交互。
  - **Search-o1 (2025.01)**：早期将推理模型与 Agentic RAG 结合的推理期（Inference-time）方法，通过设计工作流与文档精炼模块增强检索，但仍未通过端到端 RL 训练策略模型本身。
- **今生（Core Delta）**：
  1. **原生多轮检索推理 RL 架构**：将搜索引擎 $\mathcal{R}$ 正式纳入 RL Rollout 环境，让模型用简单的 XML 标签（`<think>` / `<search>` / `<information>` / `<answer>`）自主决定**是否搜索、搜几次、搜什么词**。
  2. **Retrieved Token Loss Masking（检索词元损失掩码）**：通过二进制掩码 $I(y_t)$ 把环境注入的 `<information>...</information>` 文本完全屏蔽在策略梯度与 KL 惩罚之外，这是让多轮搜索 RL 稳定收敛的关键 Delta。
  3. **Base vs Instruct × PPO vs GRPO 的系统实证**：首次在同一多跳检索框架下，系统对比了 Base/Instruct 初始化与 PPO/GRPO 优化器的训练稳定性、收敛速度与最终泛化表现，证明无需 SFT 冷启动、直接从 Base 模型用 PPO 也能稳定学会多轮工具调用（且在 7B 上表现亮眼）。
- **后世（Forward Impact）**：
  - **R1-Searcher / R1-Searcher++**：沿用了“多轮搜索 + 结果奖励 RL”路线，进一步探索两阶段奖励设计（先学格式/检索调用，再学答案准确）以及外部知识向参数化记忆的内化。
  - **开源 DeepResearcher 生态（如 GAIR/DeepResearcher、CoSearch 等）**：把 Search-R1 的本地 Wikipedia 检索环境扩展到真实互联网搜索引擎（Serper/Google Search + 网页抓取浏览），成为构建开源 Deep Research Agent 的标准训练范式。
  - **多轮 Agentic RL 稳定性研究（如 RAGEN / StarPO 等）**：沿着 Search-R1 揭示的环境反馈扰动问题，社区进一步研究了更长视野、随机性环境下的 Trajectory-level RL 稳定机制（如 Echo Trap 分析与非对称裁剪）。

---

## 3. 核心方法拆解（工程师视角）

### 整体训练与多轮 Rollout 架构图（Mermaid）

```mermaid
flowchart TB
    Q["输入问题 x<br/>(System Prompt 规定 think/search/answer 标签)"] --> Gen["Policy LLM pi_theta<br/>自回归生成 token"]
    Gen --> StopCheck{"遇到停止标签?"}

    StopCheck -->|"&lt;/search&gt; 触发工具调用"| Extract["提取 &lt;search&gt; query &lt;/search&gt;"]
    Extract --> Ret["本地稠密检索器 R<br/>(E5-base-v2 + Wiki-18 FAISS, Top-3)"]
    Ret --> Inject["拼接 &lt;information&gt; passages &lt;/information&gt;<br/>回填至上下文 (标记 Mask I(y_t)=0)"]
    Inject --> Gen

    StopCheck -->|"&lt;/answer&gt; 或达最大轮次"| Reward["规则结果奖励 r(x, y)<br/>EM(a_pred, a_gold) 无需人工/神经裁判"]
    Reward --> Update["RL 参数更新 (PPO / GRPO)<br/>仅对 LLM 自生成 token (I(y_t)=1) 计算梯度"]
    Update -.->|"更新策略权重"| Gen
```

### 关键机制详解

#### 1. 四标签交互协议与极简 Prompt 设计
Search-R1 放弃了复杂的 JSON Schema 工具定义和繁琐的 Few-shot 示例，仅用一段极简指令定义多轮交互状态机（原论文 Table 1）：
```text
Answer the given question. You must conduct reasoning inside <think> and </think> first every time you get new information. After reasoning, if you find you lack some knowledge, you can call a search engine by <search> query </search>, and it will return the top searched results between <information> and </information>. You can search as many times as you want. If you find no further external knowledge needed, you can directly provide the answer inside <answer> and </answer> without detailed illustrations. For example, <answer> xxx </answer>.
```
- **工程亮点**：在 Rollout 循环中，解码器监听 `</search>` 作为停机信号（Stop Sequence），截取查询字符串请求检索服务，把返回的 Top-3 段落包裹在 `<information>...</information>` 中直接追加进当前 KV-Cache / 上下文序列，然后继续自回归生成。

#### 2. 核心公式：带 Retrieved Token Loss Masking 的策略优化目标
假设完整的多轮轨迹序列为 $y = (y_1, y_2, \dots, y_{|y|})$，其中既包含模型自己吐出的推理和检索词，也包含搜索引擎塞进来的网页段落。Search-R1 在 PPO 目标函数 $J_{\text{PPO}}(\theta)$ 中引入了二进制掩码指示器 $I(y_t)$：

$$J_{\text{PPO}}(\theta) = \mathbb{E}_{x \sim \mathcal{D},\, y \sim \pi_{\text{old}}(\cdot \mid x; \mathcal{R})} \left[ \frac{1}{|y|} \sum_{t=1}^{|y|} I(y_t) \cdot \min \left( r_t(\theta) A_t,\; \text{clip}\big(r_t(\theta), 1-\epsilon, 1+\epsilon\big) A_t \right) \right]$$

其中符号释义如下：
- $x \sim \mathcal{D}$：从训练集 $\mathcal{D}$（论文混合了 NQ 与 HotpotQA 的训练样本）中采样的原始问题；
- $\mathcal{R}$：外部检索引擎（作为确定性/环境转移函数参与轨迹生成，但不参与反向传播）；
- $r_t(\theta) = \frac{\pi_\theta(y_t \mid x, y_{<t}; \mathcal{R})}{\pi_{\text{old}}(y_t \mid x, y_{<t}; \mathcal{R})}$（注：部分实现亦配合 $\pi_{\text{ref}}$ 计算 KL 惩罚）：当前策略 $\pi_\theta$ 与旧策略在新旧分布上的重要性采样比率；
- $A_t$：基于优势函数（PPO 使用 Critic/GAE 估计；GRPO 使用组内多条轨迹奖励归一化估计）计算的优势值；
- $\epsilon$：PPO 裁剪超参（防止单步策略更新过大）；
- **$I(y_t) \in \{0, 1\}$（核心损失掩码）**：
  - 当 $y_t$ 为 **LLM 自主生成** 的词元（`<think>` 思考过程、`<search>` 检索指令、`<answer>` 最终答案）时，$I(y_t) = 1$；
  - 当 $y_t$ 为 **检索环境注入** 的外部文本（`<information>...</information>` 内的文档段落）时，$I(y_t) = 0$。

**为什么不加 Mask 会炸？**
如果不把 `<information>` 里的 token mask 掉，RL 的交叉熵梯度和 KL 散度就会直接作用在这些**根本不是模型自己选出来的外部文本**上：
1. 这些外部句子可能是 Wikipedia 里的随机百科风格长文本，强行对它们做策略梯度相当于让模型“去拟合或拒绝一段客观存在的网页片段”，引入巨大的梯度方差；
2. 模型学不到“因为我搜对了词才拿到了好文档”，反而会在优化过程中被检索文本的 token 概率分布带偏，最终导致训练坍缩。

#### 3. 极简的纯结果奖励函数（Outcome-Based EM Reward）
不同于很多工程方案会同时设计“格式惩罚 + 过程检索奖励 + 长度惩罚”，Search-R1 发现模型本身能较快学会标签格式，因此**完全不使用过程奖励模型（PRM）或神经裁判（LLM-as-a-Judge）**，仅使用纯规则的 **Exact Match（EM）**：
$$r(x, y) = \text{EM}(a_{\text{pred}}, a_{\text{gold}})$$
其中 $a_{\text{pred}}$ 是从 `<answer>...</answer>` 中正则提取的预测答案，$a_{\text{gold}}$ 是标准答案（匹配为 `1`，否则为 `0`）。这彻底杜绝了 Reward Hacking 神经裁判的风险，且判分开销几乎为零。

---

## 4. 实验与证据审计（评测专家视角）

### 评测基准与基线（Benchmarks & Baselines）

- **检索环境固定**：2018 Wikipedia 离线语料库（`wiki-18.jsonl`）+ `intfloat/e5-base-v2` 稠密检索 + FAISS 索引，每次检索固定返回 **Top-3** 段落。
- **7 大 QA 评测集（指标均为 Exact Match, EM）**：
  - **域内（In-Distribution）**：NQ、HotpotQA（训练集来源）；
  - **域外泛化（Out-of-Distribution）**：TriviaQA、PopQA（单跳/知识密集）、2WikiMultiHopQA、MuSiQue、Bamboogle（复杂多跳推理）。
- **对比基线类型**：无检索基线（Direct Inference、CoT）、静态/提示词检索基线（RAG、IRCoT、Search-o1）、监督微调与无检索 RL 基线（SFT、R1、Rejection Sampling）。
- **实验覆盖模型**：Qwen2.5-7B（Base/Instruct）、Qwen2.5-3B（Base/Instruct）、LLaMA-3.2-3B。

> **主实验相对提升（论文摘要与主表结论，已核验）**：
> - **Qwen2.5-7B**：相比标准 RAG / IRCoT 等基线，平均相对提升约 **24%–26%**（在特定基线/数据集对比中最高达 **41%**）；
> - **Qwen2.5-3B**：平均相对提升约 **20%–21%**；
> - **LLaMA-3.2-3B**：平均相对提升约 **10%**。
> *(注：Direct Inference、CoT、RAG、IRCoT、Search-o1 等基线在各子数据集上的逐格精确小数未在本次联网摘要中完整打印，为严守实证规范，此处不凭记忆补全单格数值，下表仅列出完整核验的 Table 3 与 Table 4 精确数值。)*

#### 已核验精确数据一：PPO vs GRPO 与 Base vs Instruct 对比（Qwen2.5-7B，论文 Table 3，Exact Match）

| 方法配置 | NQ | TriviaQA | PopQA | HotpotQA | 2Wiki | MuSiQue | Bamboogle | **Avg** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Search-R1-base (GRPO)** | 0.395 | 0.560 | 0.388 | 0.326 | 0.297 | 0.125 | 0.360 | **0.350** |
| **Search-R1-instruct (GRPO)** | 0.429 | 0.623 | 0.427 | 0.386 | 0.346 | 0.162 | 0.400 | **0.396** |
| **Search-R1-base (PPO)** | **0.480** | **0.638** | **0.457** | **0.433** | 0.382 | **0.196** | **0.432** | **0.431** |
| **Search-R1-instruct (PPO)** | 0.393 | 0.610 | 0.397 | 0.370 | **0.414** | 0.146 | 0.368 | **0.385** |

### 核心结果与消融实验（Ablations）

#### 消融 1：Retrieved Token Loss Masking 的决定性作用（Qwen2.5-7B-base + PPO，论文 Table 4）

| 方法 | NQ | TriviaQA | PopQA | HotpotQA | 2Wiki | MuSiQue | Bamboogle | **Avg** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Search-R1 w. mask**（开启检索词元掩码） | **0.480** | **0.638** | **0.457** | **0.433** | **0.382** | **0.196** | **0.432** | **0.431** |
| **Search-R1 w/o. mask**（关闭掩码） | 0.388 | 0.567 | 0.391 | 0.325 | 0.321 | 0.108 | 0.304 | **0.343** |

- **核心结论**：去掉 `Retrieved Token Masking` 后，7 个数据集全部大幅下跌，平均 EM 从 `0.431` 骤降至 `0.343`（绝对下降 **-0.088**，相对跌幅超 **20%**），多跳难题 MuSiQue（`0.196 -> 0.108`）和 Bamboogle（`0.432 -> 0.304`）几乎腰斩。这直接证明：**外部检索文本不参与梯度更新是多轮 Agent RL 成功的基石级前提**。

#### 消融 2：PPO vs GRPO 的训练动力学权衡
- **GRPO** 不需要训练单独的 Critic（Value）网络，显存开销小、前期收敛更快；但在多轮检索这种外部观测噪声较大的长轨迹下，GRPO 后期更容易出现优化不稳定（方差偏大）。
- **PPO** 凭借 Critic 网络提供逐 token 的基线估计，虽然收敛较慢、显存占用更高，但训练曲线更平滑，且在 `Qwen2.5-7B-base` 上跑出了全场最高的 `0.431` 平均分（反超 `GRPO-base` 的 `0.350` 达 8.1 个百分点）；有意思的是，在 `Instruct` 模型上，GRPO（`0.396`）反而略优于 PPO（`0.385`），说明底座模型初始策略分布与 Critic 初始化的匹配度会显著影响优化器表现。

### 证据审计与挑刺（Peer-Review Lens）

- **论文已证明**：
  1. 无需昂贵的多轮 SFT 轨迹标注或过程奖励模型（PRM），仅凭最终答案的 Exact Match 规则奖励 + RL，就能在 3B/7B 模型上自主涌现“多步拆解、二次改写查询、验证检索结果”的搜索推理能力；
  2. RL 训练出的搜索策略具有跨数据集泛化性（仅在 NQ + HotpotQA 训练，即可迁移至其余 5 个 OOD 评测集）；
  3. Retrieved Token Loss Masking 对稳定多轮检索 RL 具有不可替代的决定性贡献（Table 4 实锤）。

- **潜在局限 / 评测盲区 / 成本隐藏项**：
  1. **理想化静态检索沙盒 vs 真实开放互联网**：论文全程使用 **2018 年离线 Wikipedia 静态快照 + E5 本地向量库**，每次返回干净的 Top-3 段落，检索延迟极低且结果完全可复现。但真实生产中的 Google/Bing 搜索或企业内网检索充满广告、死链、反爬、过时网页、长 HTML 噪声及数百毫秒至数秒的 I/O 抖动——离线环境下的结论能否无损迁移到真实 Web 噪音场景，原论文并未直接验证。
  2. **Exact Match（EM）评测与奖励的局限性**：EM 仅适用于有简短实体/事实标准答案（Factoid QA）的问题（如“某人出生在哪一年”）。一旦推广到开放式调研、方案对比或代码/长文本生成任务，纯 EM 奖励立刻失效，仍需退回到 LLM-as-a-Judge 或 Rubric 评分，届时“无 Reward Hacking”的优势将面临严峻挑战。
  3. **Base vs Instruct 敏感性与“推理坍塌/无效搜索”隐藏成本**：Table 3 显示 `Search-R1-base (PPO)` 拿到 `0.431`，但 `Search-R1-instruct (PPO)` 反而掉到 `0.385`，而用 GRPO 时 `base` 只有 `0.350`、`instruct` 却是 `0.396`——优化器与底座的交互极其敏感。此外，**因为奖励函数里没有任何“搜索次数惩罚”或“Token 长度/延迟惩罚”**，模型为了稳拿 EM 奖励可能会学会“过度搜索”（本来自己知道也要多搜几次保底），在生产环境中带来隐性的 API 费用与端到端延迟膨胀。
  4. **训练期检索并发瓶颈**：虽然论文聚焦算法效果，但在 RL 训练的 Rollout 阶段，成百上千条轨迹同时在半途暂停并高频请求检索服务器，检索器很容易成为整个 GPU 集群的 I/O 吞吐瓶颈（这也是工程复现 `Search-R1` 时必须对检索端做异步批处理与本地缓存的原因）。

---

## 5. 工程落地映射（实战视角）

### 现代工程版伪代码：多轮工具交互 Rollout 与 Loss Masking 核心逻辑

在实际工程（如基于 `verl`、OpenRLHF 或自建 Agentic RL 管线）中，Search-R1 的核心闭环可抽象为以下两段关键代码：**带 Stop-Trigger 的多轮 Rollout 状态机** 与 **Token 级 Loss Mask 构造**。

```python
from dataclasses import dataclass

@dataclass
class RolloutOutput:
    prompt_ids: list[int]
    response_ids: list[int]
    loss_mask: list[int]      # 1 = LLM 自生成 token (算梯度), 0 = 外部环境注入 token (屏蔽梯度)
    search_turns: int
    final_answer: str | None

def rollout_search_r1(policy_llm, retriever, tokenizer, question: str, max_turns: int = 4) -> RolloutOutput:
    prompt_text = build_search_r1_system_prompt(question)
    prompt_ids = tokenizer.encode(prompt_text)

    response_ids: list[int] = []
    loss_mask: list[int] = []
    search_turns = 0

    for _ in range(max_turns):
        # 1. 模型自回归生成，监听 </search> 或 </answer> / EOS 作为停止符
        gen_ids, stop_reason = policy_llm.generate(
            input_ids=prompt_ids + response_ids,
            stop_strings=["</search>", "</answer>"]
        )
        # 模型自己生成的 token：loss_mask 全部记为 1
        response_ids.extend(gen_ids)
        loss_mask.extend([1] * len(gen_ids))

        gen_text = tokenizer.decode(gen_ids)

        if stop_reason == "</search>":
            search_turns += 1
            query = extract_tag_content(gen_text, "search")
            # 2. 调用外部检索工具（Top-3 文档）
            passages = retriever.search(query, top_k=3)
            obs_text = f"\n<information>\n{format_passages(passages)}\n</information>\n"
            obs_ids = tokenizer.encode(obs_text)

            # 3. 【核心机制】外部检索注入的 token：loss_mask 严格记为 0！
            response_ids.extend(obs_ids)
            loss_mask.extend([0] * len(obs_ids))
        else:
            # 生成了 </answer> 或自然结束
            break

    full_resp_text = tokenizer.decode(response_ids)
    final_answer = extract_tag_content(full_resp_text, "answer")
    return RolloutOutput(prompt_ids, response_ids, loss_mask, search_turns, final_answer)

def compute_masked_policy_loss(log_probs, old_log_probs, advantages, loss_mask, clip_eps=0.2):
    """仅在 loss_mask == 1 的位置计算 PPO 裁剪损失"""
    ratio = (log_probs - old_log_probs).exp()
    surr1 = ratio * advantages
    surr2 = ratio.clamp(1.0 - clip_eps, 1.0 + clip_eps) * advantages
    token_loss = -torch.min(surr1, surr2)

    # 关键：屏蔽所有 <information> 检索文档位置的梯度，并按有效 token 数归一化
    masked_loss = (token_loss * loss_mask).sum() / loss_mask.sum().clamp(min=1)
    return masked_loss
```

### 对 Agent 开发的启发
1. **从“Prompt 编排 RAG”升级为“RL 内化检索策略”**：如果你的业务场景存在固定工具集（例如企业内部知识库检索、SQL 查询、API 调用）且能拿到大量**最终对错可验证的任务数据**，不要只靠堆砌 System Prompt 和 Few-shot 教小模型什么时候调工具——用 Search-R1 范式对 7B 级模型做一轮多轮 RL，往往能在成本极低的情况下超越大模型的 Prompting 流水线。
2. **工具输出必须做“梯度隔离（Observation Masking）”**：在自建任何 Multi-Turn Agent RL（无论是 Coding Agent 跑终端报错、GUI Agent 看截图/DOM，还是 Search Agent 看网页正文）时，**环境观测（Observation）绝对不能参与自回归策略梯度计算**，这是防止策略崩溃的第一条工程红线。
3. **停机符（Stop-Sequence）驱动的流式工具调用**：相比让模型每次吐完整个 JSON 再重新发起一轮新对话请求，利用 `</search>` 作为生成中断符、在同一个 KV-Cache 上追加 `<information>` 后热启动续写，能极大复用 Prefill 缓存并降低多轮推理延迟。

### 对 Agent 评测的启发
1. **必须把“搜索效率 / 冗余调用率”纳入评测指标**：原论文只测了最终 EM 准确率，没有惩罚多余搜索。在业务评测中，必须同时监控 **Avg Search Turns（平均检索轮次）**、**Empty/Duplicate Query Rate（重复或无效查询率）** 与 **Search-to-Gain Ratio（检索前后的准确率净增量）**，防止模型学会“明明知道答案也要假装搜三次”的伪勤奋。
2. **区分“检索器召回失败”与“Agent 推理/改写失败”**：当 Agent 答错时，评测脚本应记录每一步 `<search>` 的实际命中情况（Recall@3），否则你分不清是 E5/向量库太弱，还是模型根本没问对问题。
3. **长尾 OOD 与实时噪声抗压测试**：如果训练时用的是干净的离线知识库，上线前评测集必须专门注入**冲突文档、过时网页、空召回结果**，检验模型在 `<information>` 质量劣化时能否通过 `<think>` 发现矛盾并二次改写 Query，而不是盲从第一条检索结果。

### 成本、延迟与稳定性权衡
- **训练成本**：`PPO` 效果天花板在 7B Base 上最高（`0.431`），但需要同时加载 Policy、Reference、Critic、Reward（此处纯规则免费）模型，显存压力大；若 GPU 资源受限，可优先尝试 `GRPO`（省掉 Critic 模型）配合 `Instruct` 底座起步（论文中 `GRPO-instruct` 为 `0.396`，显著优于 `GRPO-base` 的 `0.350`）。
- **推理延迟与预算**：多轮交替搜索会带来串行网络 I/O + 多次上下文重评估开销。生产部署时建议在 System Prompt 或解码控制层设置硬性的 **Max Search Budget（如最多 3–5 轮）**，并在达到上限时强制注入提示引导模型进入 `<answer>` 收敛输出，避免死循环搜不到结果导致超时。

---

## 6. 费曼检验（思考与内化）

1. **【概念题】**：在 Search-R1 中，作者引入了一个看似非常简单的技巧——**Retrieved Token Loss Masking（将 `<information>...</information>` 内的 token 从 PPO/GRPO 损失中 Mask 掉）**，消融实验显示去掉它之后平均 EM 会从 `0.431` 暴跌到 `0.343`。请你用通俗的语言解释：为什么不 Mask 掉检索结果会导致 RL 训练崩溃或效果暴跌？如果是在传统的 SFT（监督微调）而不是 RL 里，我们通常也会对 User/Observation 轮次做 Loss Mask，这两者背后的直觉有哪些异同？
2. **【架构设计题】**：假设你现在要为一个**金融/法律企业内部知识库问答 Agent** 复刻 Search-R1 的思路（模型用 7B 开源权重，外部工具有 `keyword_search` 和 `vector_search` 两种）。结合金融/法律场景“答案往往不是单一实体词、且检索失败代价高”的特点，你会如何改造原论文的三个核心组件：**① 奖励函数（原论文是纯字符串 Exact Match）**、**② 检索冗余/延迟控制**、**③ 面对搜不到或检索结果相互矛盾时的兜底机制**？
3. **【评测挑刺题】**：仔细看论文 Table 3 的一组反常数据：同样是 Qwen2.5-7B，使用 **PPO** 时 `Base` 模型（`0.431`）大幅领先 `Instruct` 模型（`0.385`）；但换成 **GRPO** 时却反过来了——`Instruct` 模型（`0.396`）显著领先 `Base` 模型（`0.350`）。假如你是该论文的审稿人或团队评测负责人，你会从**训练数据分布、基线模型先验（Prior）与优势估计机制（Critic vs 组内相对比较）**的角度，提出哪些猜想或消融实验来解释并定位这个现象？同时，你认为原论文仅用 2018 年 Wikipedia 静态快照做评测，会掩盖真实搜索 Agent 在生产环境中的哪些致命问题？

---

## 7. 个人复盘与问答记录
> 记录对话讨论中的关键收获、纠偏与疑问解答。
