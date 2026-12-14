# [Day 05] Let's Verify Step by Step

- **论文原文**：Let's Verify Step by Step (arXiv 2023 / ICLR 2024)
- **作者 / 机构**：Hunter Lightman, Vineet Kosaraju, Yura Burda, Harri Edwards, Bowen Baker, Teddy Lee, Jan Leike, John Schulman, Ilya Sutskever, Karl Cobbe / OpenAI
- **论文链接**：https://arxiv.org/abs/2305.20050
- **开源代码**：有（数据集与标注规范开源：https://github.com/openai/prm800k ）
- **类型**：经典奠基
- **所属模块**：推理与 RL（Reasoning & RL / Test-time Compute / Reward Models）
- **阅读日期**：2026-12-04
- **个人难度反馈**：待填写（太基础 / 刚刚好 / 偏硬核）

---

## 1. 破冰速览（小白视角）

- **一句话总结**：在复杂多步推理任务中，与其只看最后答案对不对来给模型打分（Outcome Supervision，结果监督），不如像数学老师批改大题那样**逐行检查每一步推导是否正确（Process Supervision，过程监督）**——OpenAI 用近 80 万条人类步骤级标注证明：过程奖励模型（PRM）在测试时搜索（Best-of-N）上的效果和泛化性显著碾压结果奖励模型（ORM）与多数投票（Majority Voting）。
- **解决什么痛点**：
  - **“蒙对过程”的虚假正确（Spurious Solutions / False Positives）**：如果只看最终答案对不对，模型经常会用错误的中间推理“歪打正着”蒙对答案；ORM 无法识别这种脆弱逻辑，训练和采样都会被误导。
  - **信用分配模糊（Credit Assignment Problem）**：一道 10 步的题做错了，ORM 只返回一个 `0` 分，模型和验证器根本不知道错在第 2 步还是第 9 步。
- **直觉类比**：
  - **ORM（结果监督）**：期末考试只看选择题填涂卡——学生即使草稿纸上一团糟、靠蒙选对了 C，也拿满分；做错了也不知道卡在哪个知识点。
  - **PRM（过程监督）**：奥数教练批改解答题——每写一行公式就打一个 `✓ / ~ / ✗`（Positive / Neutral / Negative）。只要第 3 步开始算错，后面哪怕瞎猫撞上死耗子蒙出正确答案，教练也会在过程分里直接拦下来。
- **为什么值得读**：它是大模型 **Reasoning、Test-Time Compute（测试时计算扩展）与 Agent 轨迹评测** 的奠基之作。今天我们讨论的 OpenAI o1/o3、DeepSeek-R1（以及学术界“过程监督 vs 结果 RL”路线之争）、以及 Agent 的 Step-level Evaluator / Trajectory Reward Model，源头都绕不开这篇论文定义的 PRM vs ORM 范式与 PRM800K 实验方法论。

---

## 2. 技术脉络（前后引文定位）

- **前世（Backward Lineage）**：
  - 承接自 **Cobbe et al. (2021) GSM8K Verifier**（首次系统性提出用结果验证器 + Best-of-N 提升数学推理）以及 **Wei et al. (2022) CoT**、**Wang et al. (2022) Self-Consistency（Majority Voting）**。
  - 此前主流做法都是“生成 N 条推理链 → 要么靠多数投票取众数，要么用只看最终答案的 ORM 重排”，尚未在大规模高难度竞赛题（MATH）上系统验证“步骤级人类监督”是否值得高昂的标注成本。
- **今生（Core Delta）**：
  1. **系统对比 PRM 与 ORM**：在同源 GPT-4 底座（经 MathMix 1.5B tokens 数学续训）与受控小规模模拟实验（$\text{PRM}_{\text{large}}$ 充当合成标注器生成 $\text{PRM}_{\text{small}}$ 数据）上，证明 PRM 在 MATH 与域外 STEM 考试上均显著优于 ORM 和 Majority Voting。
  2. **三分类步骤标注 + Active Learning（主动学习）**：将每一步标为 `Positive / Negative / Neutral`，并在 Phase 2 改为“遇到第一个错误步骤即终止标注”，同时优先抽取“当前 PRM 打高分但最终答案错误（Convincing Wrong-Answer Solutions）”的轨迹送人工标注，使数据效率提升约 **2.6×**。
  3. **开源 PRM800K 数据集**：释放了覆盖 12,000 道 MATH 题、约 75,000 条解答轨迹、800,000 个步骤级人工标签的数据集。
- **后世（Forward Impact）**：
  - **推理模型与测试时搜索**：直接启发了 Best-of-N、Beam Search、MCTS（如 Tree-of-Thoughts / LATS / Monte Carlo Lookahead）中利用 PRM 剪枝和选优的工程范式。
  - **自动化/合成过程监督**：因人类标注 PRM 成本极高，后续催生了 **Math-Shepherd**、**OmegaPRM**（用蒙特卡洛 rollout 自动估算某一步之后做对的概率，免人工标注）。
  - **RL 后训练的路线分叉**：后续 DeepSeek-R1 等工作则发现，在可验证领域（Verifiable Math/Code）用大规模纯结果 RL（RLVR）能避免 PRM 被“Reward Hacking”或标注瓶颈限制——这使得“何时用 PRM（高价值测试时选优 / 不可验证过程约束），何时用 ORM/RLVR”成为今天 Agent RL 与评测的核心权衡。

---

## 3. 核心方法拆解（工程师视角）

### 整体流程图（数据采集 → PRM 训练 → Test-time Best-of-N 推理）

```mermaid
flowchart TB
    A["Generator（微调后按换行分步输出）"] -->|"生成 N 条候选推理轨迹"| B["Step-by-Step 轨迹切分（按换行符划分 s1..sK）"]
    B -->|"训练期：主动学习筛选<br/>（高 PRM 置信度但最终答案错）"| C["人类标注员（Phase 2：首个负向步即停）"]
    C -->|"PRM800K: 800k 步骤标签<br/>(Positive / Neutral / Negative)"| D["PRM 训练<br/>（每个步骤末尾预测 3 分类概率）"]
    D -->|"推理期：Best-of-N 打分重排"| E["聚合整条轨迹得分<br/>Score = ∏ P(step_i 为正)"]
    E -->|"选得分最高 / 加权投票"| F["输出最终解答"]
```

### 关键机制详解

1. **底座与生成器规范化（Format-Aligned Generator）**：
   - 研究者先用约 **1.5B tokens 的 MathMix 数据集**（包含数学问题、分步题解、LaTeX 网页文本与数学讨论）对基础模型进行数学领域续训。
   - **关键工程细节**：为了让奖励模型与人类标注员有清晰的“步骤边界”，Generator 经过少样本提示与微调，被约束为**以换行符分隔每一步推理（newline-delimited steps）**。这在工程上消除了语义切分歧义。
2. **两阶段人类标注与主动学习（Phase 1 → Phase 2 + Active Learning）**：
   - **三类标签**：
     - `Positive`：该步骤正确且合理；
     - `Neutral`：该步骤不严格错误但模糊、冗余或未推进求解；
     - `Negative`：该步骤存在明确逻辑或计算错误。
   - **Phase 1 vs Phase 2**：Phase 1 允许标注员在模型出错时手动输入替代步骤继续往下写，导致标注极慢且容易陷入重复循环；Phase 2 改为**预先生成完整解答，标注员只需逐行打标，一旦遇到第一个 `Negative` 步骤就立即终止当前轨迹的标注**，大幅提升吞吐量。
   - **主动学习（Active Learning）**：不随机抽样，而是专门挑选“当前 PRM 觉得很对（高分）、但最终答案却是错的”样本交给人标——专抓 PRM 最容易被骗的盲区，带来约 **2.6× 的数据效率提升**。
3. **PRM 与 ORM 的打分聚合方式**：
   - **PRM 推理期评分**：模型在每一步 $s_i$ 结束的特殊 token 位置预测该步正确的概率 $p(s_i \text{ is positive} \mid x, s_{1..i})$（实验中将 `Neutral` 也视为非负向或按实验设定映射到正类概率；详见原论文细节）。整条包含 $K$ 步的轨迹总分为各步概率的**连乘积（Product）**：
     $$\text{Score}_{\text{PRM}}(x, s_{1..K}) = \prod_{i=1}^{K} P(\text{step}_i = \text{correct} \mid x, s_1, \dots, s_i)$$
     - *符号释义*：$x$ 为原始问题，$s_i$ 为第 $i$ 步推理文本，$K$ 为总步数。
     - *工程直觉*：连乘相当于“一票否决制”——只要中间有一步概率跌到 $0.05$，整条轨迹分就会崩塌；论文同时也测试了取最小值（$\min_i P(\text{step}_i)$），两者表现相近，以连乘作为标准做法。
   - **ORM 基线对比**：ORM 仅使用每条轨迹最终答案是否正确作为二分类监督信号，对整条完整解答输出单一成功概率，无法定位具体出错步骤。
4. **双尺度受控实验设计（$\text{PRM}_{\text{large}}$ vs $\text{PRM}_{\text{small}}$）**：
   - 大尺度模型基于 GPT-4 底座；为了低成本做大量消融，研究者还在约 GPT-4 计算量 $1/200$ 的小尺度模型上，用训练好的 $\text{PRM}_{\text{large}}$ 作为“合成教师”自动给小模型生成的轨迹打步骤分，从而在受控预算下完成主动学习与数据规模缩放实验。

---

## 4. 实验与证据审计（评测专家视角）

### 评测基准与基线（Benchmarks & Baselines）

| 评测集 | 规模与采样预算 | Majority Voting | ORM（结果监督） | PRM（过程监督） | 关键说明 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MATH Test 子集** | 500 题（Best-of-1860） | 69.6% | 72.4% | **78.2%** | PRM 领先 ORM +5.8%，随 $N$ 增大优势持续扩大 |
| **OOD：AP Calculus** | 45 题（Best-of-100） | 80.0% | 68.9% | **86.7%** | 2023 年后新增真题，防预训练泄漏 |
| **OOD：AP Chemistry** | 60 题（Best-of-100） | 71.7% | 68.9% | **80.0%** | 跨学科迁移到化学计算推理 |
| **OOD：AP Physics** | 45 题（Best-of-100） | 82.2% | 77.8% | **86.7%** | ORM 在多个 AP 科目上甚至不如 Majority Voting |
| **OOD：AMC10 / AMC12** | 84 题（Best-of-100） | 32.8% | 49.1% | **53.2%** | 高难度竞赛题上差距尤为明显 |
| **OOD Aggregate** | 234 题（原文正文描述为 224 题集，表 1 分项之和为 234） | 61.3% | 63.8% | **72.9%** | PRM 显著优于 ORM (+9.1%) 与多数投票 (+11.6%) |

*(注：以上数值均核对自论文公开结果与 Table 1；文中正文提及 224 题 OOD 集，而 Table 1 各分项 $45+60+45+84=234$，表格内以 Table 1 原表分项为准。)*

### 核心结果与消融实验（Ablations）

1. **Test-Time Scaling 曲线差异**：在 Best-of-N 中，随着候选样本数 $N$ 从几十扩展到 $1860$，Majority Voting 很快进入平台期，ORM 增速放缓，而 **PRM 的准确率随 $N$ 增大持续爬升**，展现出更高的测试时计算上限。
2. **主动学习（Active Learning）消融**：在小尺度模拟与数据采集实验中，采用主动学习筛选“高 PRM 分但错答案”的轨迹进行标注，比随机均匀采样提高了约 **2.6 倍**的数据利用效率。
3. **跨学科域外泛化（OOD）**：即使 PRM800K 全部是纯数学（MATH）标注，训练出来的 PRM 依然在物理、化学等完全未见过的 STEM 科目上保持大幅领先；反观 ORM，在 AP Calculus / Chemistry / Physics 上甚至掉到比无奖励模型的 Majority Voting 还低。

### 证据审计与挑刺（Peer-Review Lens）

- **论文已证明**：
  - 在**固定 Generator + 测试时 Best-of-N 重排**设定下，高质量步骤级监督（PRM）在 MATH 及跨学科 STEM 竞赛题上显著优于只看终值的 ORM 与多数投票；
  - 主动学习 + “首错即停（Phase 2）”能大幅压缩人类过程标注成本。
- **潜在局限 / 评测盲区 / 成本隐藏项**：
  1. **只测了 Test-Time 重排，未验证在线 RL 策略优化（Policy RL）**：论文的核心结论建立在固定生成器做 Best-of-N 之上。一旦把 PRM 真的放进 PPO/GRPO 等在线 RL 训练闭环里反复优化策略，生成器极易学会 **Reward Hacking**（比如用符合人类阅读习惯、看似工整的废话步骤骗取 PRM 高分）。后续 DeepSeek-R1 等工作正是因此对 PRM 用于在线 RL 持谨慎态度。
  2. **高昂的隐性标注与推理成本**：80 万条步骤级人类高质量标注的金钱与时间门槛极高，非大厂难以复刻；此外 Best-of-1860 意味着每道题生成上千条完整轨迹再逐一打分，**Token 成本与延迟爆炸**，远非普通在线 Agent 业务可承受。
  3. **强依赖“单线、显式换行步骤”的格式假设**：真实 Agent 轨迹包含工具调用、环境报错、多轮回溯与分支探索，步骤之间并非数学证明那样线性独立，“各步概率连乘”的独立性假设在长轨迹 Agent 中会因长度惩罚（越长乘积越小）产生严重偏差。
  4. **未覆盖开放式、无标准答案任务**：MATH 和 STEM 考试均有唯一标准答案（便于 Phase 2 主动学习筛选“错答案”），但代码工程、Deep Research 等真实 Agent 场景往往没有绝对 Ground Truth，主动学习的触发信号需要重新设计。

---

## 5. 工程落地映射（实战视角）

### 现代工程版伪代码 / 核心 Prompt 结构

在现代 Agent 开发与评测体系中，我们可以将 PRM 的思想落地为两件事：**（1）推理时低成本 Beam/Best-of-K 局部校验**；**（2）Agent 轨迹评测中的“首错定位器（First-Error Step Verifier）”**。

```python
from typing import Literal
from pydantic import BaseModel

class StepVerdict(BaseModel):
    step_index: int
    reasoning: str
    verdict: Literal["positive", "neutral", "negative"]
    confidence: float  # 0.0 ~ 1.0, 对应正/非负概率估算

def score_trajectory_prm(
    task: str,
    steps: list[str],
    step_judge_llm,
    early_stop: bool = True,
) -> dict:
    """
    工程化 PRM 评估器：按步骤累积置信度，并支持 Phase 2 的“首错即停”归因。
    """
    product_score = 1.0
    verdicts: list[StepVerdict] = []
    history = ""

    for idx, step in enumerate(steps, start=1):
        verdict: StepVerdict = step_judge_llm.with_structured_output(StepVerdict).invoke(
            prompt=f"""
            任务：{task}
            已完成历史步骤：\n{history or '（无）'}
            当前待审核第 {idx} 步：\n{step}
            
            请判断当前步骤在逻辑、工具参数或事实推理上是否成立：
            - positive: 正确且有效推进任务
            - neutral: 未出错但冗余/信息不足
            - negative: 存在明确错误、幻觉或无效动作
            """
        )
        verdicts.append(verdict)
        product_score *= max(verdict.confidence, 1e-4)
        history += f"\n[Step {idx}] {step}"

        # 工程优化：评测归因时类似 Phase 2，首个明确错误即可定位根因并节省后续评估成本
        if early_stop and verdict.verdict == "negative":
            return {
                "score": 0.0,
                "first_error_step": idx,
                "verdicts": verdicts,
            }

    return {"score": product_score, "first_error_step": None, "verdicts": verdicts}
```

### 对 Agent 开发的启发
1. **将“验证”前移到中间步骤，而非等 20 步跑完再重试**：在工具调用或长链条规划中，对关键节点（如 SQL 生成后执行前、代码 Patch 生成后运行测试前）引入轻量级 Step Verifier，在出错当步直接剪枝或局部重采样（Step-level Retry），比整条轨迹失败后从头重跑更省 Token。
2. **明确切分步骤边界**：给 Agent 设计结构化的 `Thought / Tool Call / Observation` 边界（类似论文强制换行分步），是后续一切过程监控、Step Caching 与局部回滚的前提。

### 对 Agent 评测的启发
1. **从“只看最终 Pass/Fail（ORM）”升级为“首错定位（First-Error Attribution）”**：线上 Agent 失败率高时，如果 Eval 只报 `Task Success = 42%`，研发根本无从下手。引入类似 PRM Phase 2 的**首错即停标注/LLM-Judge 流水线**，可以直接产出 `第 2 步工具选择错占 35%、第 5 步参数格式错占 40%` 的精准归因分布。
2. **用主动学习抓“高置信幻觉”**：在构建内部 Eval 集时，优先捞取“裁判模型（或用户）最初打高分、但线上最终业务指标失败”的 Bad Case（即 Convincing Failure Trajectories）做人工复核，标注 ROI 最高。

### 成本、延迟与稳定性权衡
- **延迟与成本**：Best-of-N + 全步 PRM 延迟随步数 $K$ 和采样数 $N$ 呈 $O(N \cdot K)$ 增长，**绝不能直接套在低延迟对话 Agent 的主路径上**；工程上更适合用于：
  1. 离线构建高质量微调数据（Rejection Sampling / 合成数据过滤）；
  2. 高价值异步任务（如代码修复、深度研报）的小规模 $N=4 \sim 8$ 树搜索或关键检查点验证；
  3. 离线 Agent 评测系统的细粒度故障归因。
- **长度偏差控制**：直接用连乘 $\prod p_i$ 会天然惩罚步骤更多的合法长轨迹（$0.95^5 \approx 0.77$ vs $0.95^{20} \approx 0.36$）。落地到多步长方差较大的 Agent 场景时，常需结合 $\min_i p_i$ 或几何平均 $(\prod p_i)^{1/K}$ 做长度归一化。

---

## 6. 费曼检验（思考与内化）

1. **【概念题】**：为什么这篇论文里会出现“在某些 OOD 科目（如 AP Calculus / AP Physics）上，训练了专门的 ORM 反而比没有任何奖励模型的 Majority Voting（多数投票）表现更差”？用自己的话解释 ORM 的失效机制。
2. **【架构设计题】**：假设你正在开发一个企业级 **Text-to-SQL + 数据分析 Agent**（典型轨迹 5~10 步：意图拆解 → 查表 Schema → 写 SQL → 执行报错修复 → 总结图表）。你不可能让模型每次生成 1860 条完整轨迹。如果要把这篇论文的 **“过程监督 + 主动学习 + Phase 2 首错即停”** 思想迁移到你的系统里，你会如何低成本改造你的**在线运行时**与**离线迭代飞轮**？
3. **【评测挑刺题】**：如果把论文里的连乘公式 $\prod_{i=1}^K P(\text{step}_i = \text{correct})$ 直接照搬用来给一个**支持自我纠错（Self-Correction）的 ReAct Agent** 轨迹打分，会出现什么严重的评测误判？你会如何修正评分聚合规则，才能既惩罚“未纠正的逻辑错误”，又不误杀“先试错、第 3 步发现工具报错并成功修复”的好轨迹？

---

## 7. 个人复盘与问答记录
> 记录对话讨论中的关键收获、纠偏与疑问解答。
