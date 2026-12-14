# [Day 09] SWE-bench: Can Language Models Resolve Real-World GitHub Issues?

- **论文原文**：SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (ICLR 2024 Oral / arXiv 2023.10)
- **作者 / 机构**：Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan（Princeton University 等）
- **论文链接**：https://arxiv.org/abs/2310.06770
- **完整中文译本**：[SWE-bench_ICLR2024_完整中文译本.md](../../translations/SWE-bench/SWE-bench_ICLR2024_完整中文译本.md)
- **开源代码**：有 — [SWE-bench/SWE-bench](https://github.com/SWE-bench/SWE-bench)（原 `princeton-nlp/SWE-bench`）
- **类型**：经典奠基
- **所属模块**：Agent 评测（Coding Agent 真实软件工程评测基准）
- **阅读日期**：2026-12-10
- **个人难度反馈**：待填写（太基础 / 刚刚好 / 偏硬核）

---

## 1. 破冰速览（小白视角）

- **一句话总结**：别再用“几十行孤立函数填空题”（如 HumanEval）吹大模型写代码多厉害了——SWE-bench 直接从 GitHub 真实开源仓库捞出 **2,294 个历史 Issue 与 PR**，要求模型在完整仓库上下文中定位问题、跨文件修改代码，并放进 Docker 沙盒里通过真实的单元测试（`FAIL_TO_PASS` & `PASS_TO_PASS`），一举戳破了早期大模型“刷题 80%+、真实修 Bug 不足 5%”的幻觉。
- **解决什么痛点**：
  1. **传统代码基准与真实工程严重脱节**：HumanEval、MBPP 等题库往往是自包含的几十行算法题，上下文极短、没有跨文件依赖、也没有第三方库和历史遗留设计约束。
  2. **静态评测容易“看起来对、跑起来崩”**：用 BLEU、CodeBLEU 或人工主观打分无法真正检验补丁是否修复了 Bug、是否把仓库里别的功能改坏了（Regression）。
  3. **基准过快饱和（Saturation）**：早期模型在基础代码生成上迅速逼近满分，社区急需一个面向真实软件工程（长上下文、仓库检索、补丁生成、环境执行验证）的“试金石”。
- **直觉类比**：
  以前的编程评测就像是**“驾校倒车入库闭卷笔试”**——题干把所有条件都写好，你只需要在空白纸上默写出一段标准函数；而 **SWE-bench** 相当于**“把一个刚入职的工程师丢进一个几十万行代码的陌生老项目里，给他甩一张用户的线上报错工单（GitHub Issue）”**：
  - 没人告诉你该改哪几个文件（需要自己检索/定位）；
  - 改完后不能只靠嘴说“我觉得修好了”，必须把代码合进指定版本（`base_commit`）的真实 Docker 容器里，既要把之前报错的新增测试用例跑通（`FAIL_TO_PASS`），又不能让原有的几百个回归测试用例挂掉（`PASS_TO_PASS`）。
- **为什么值得读**：
  1. **Agent 评测史上的里程碑基建**：它是今天几乎所有 Coding Agent（SWE-agent、Devin、OpenHands、Claude Code 等）和推理模型发布必跑的“高考题”，确立了 **Execution-based（基于执行环境）+ Dual-Test（修复测试 + 回归测试）** 的 Agent 评测黄金范式。
  2. **极佳的评测反面教材与演化案例**：它不仅教会我们如何从真实世界构造自动化基准（三段式过滤漏斗），它后续暴露出的评测缺陷（如 SWE-bench Verified 清理出大量描述不清与过度严苛测试、PatchDiff 揭示的“测试通过但语义偏离”）更是每个 Agent 评测工程师必学的“排雷手册”。

---

## 2. 技术脉络（前后引文定位）

- **前世（Backward Lineage）**：
  - **函数级静态/单元测试基准**：以 **HumanEval**（Chen et al., 2021）和 **MBPP**（Austin et al., 2021）为代表，检验模型“根据 docstring 写单个 Python 函数”的能力；后续虽有 APPS、DS-1000 等扩展，但仍局限于**单文件、无真实仓库依赖、无 Issue-PR 演化历史**的孤立问题。
  - **早期静态补丁数据集**：部分代码修复基准仅比对生成补丁与参考补丁的文本相似度（Exact Match / BLEU），无法处理“同一个 Bug 有多种等价修复写法”的问题。
- **今生（Core Delta）**：
  1. **真实世界任务自动化构造管线（3-Stage Pipeline）**：系统化地从 12 个大型开源 Python 仓库的历史 PR 中抓取“自然语言 Issue 描述 + 独立测试补丁（`test_patch`）+ 源码修复补丁”，并自动构建可复现的 Docker 历史环境。
  2. **双集合执行验收准则（`FAIL_TO_PASS` + `PASS_TO_PASS`）**：首创将 PR 中拆出的测试集作为“验证器”，要求补丁同时满足“修复目标缺陷”与“零回归破坏”，摆脱了文本匹配偏见。
  3. **把“无 Agent 脚手架的纯 RAG 基线”压在地上摩擦**：证明了在没有交互式工具调用（执行测试、看报错、反复迭代）的情况下，哪怕给大模型 **Oracle 级别（直接告诉它改哪个文件）** 的上下文，Claude 2 也只能解决 **4.80%**、GPT-4 只有 **1.74%**。
- **后世（Forward Impact）**：
  - **直接催生 Agent-Computer Interface (ACI) 与 Coding Agent 爆发**：同一批作者随后推出了 **SWE-agent**（NeurIPS 2024），证明把同样的大模型放进专为其设计的命令行/文件编辑 Agent 循环里，解决率瞬间从 <2% 暴涨到两位数，直接推动了 OpenHands、Devin、Cursor/Claude Code 等工作流的发展。
  - **衍生出完整的评测家族与审计方法论**：包括降本加速的子集 **SWE-bench Lite**（300 题）、OpenAI 人工清洗后的 **SWE-bench Verified**（500 题）、多模态版本 **SWE-bench Multimodal**、多语言版本 **SWE-bench Multilingual**，以及面向污染与防作弊的 **SWE-bench+** / **PatchDiff** 差分评测框架。

---

## 3. 核心方法拆解（工程师视角）

### 整体构造与评测流水线（Mermaid）

```mermaid
flowchart TB
    subgraph Build["阶段一：基准自动化构造（3-Stage Funnel）"]
        S1["Stage I: 仓库筛选与抓取<br/>12 个高星 Python 仓库 (~90,000 PRs)"]
        S2["Stage II: 属性过滤 (Attribute Filtering)<br/>1) PR 显式关联/关闭了 Issue<br/>2) PR 同时修改了测试文件"]
        S3["Stage III: 执行过滤 (Execution Filtering)<br/>构建 base_commit 容器，分离源码补丁与 test_patch<br/>验证存在稳定的 FAIL_TO_PASS 跃迁"]
        D["SWE-bench 核心测试集<br/>2,294 个可执行任务实例"]
        S1 --> S2 --> S3 --> D
    end

    subgraph Eval["阶段二：单实例沙盒评测流程 (Docker Harness)"]
        I["输入：Issue 描述 + base_commit 代码库<br/>(基线测试：BM25 检索 / Oracle 给定文件)"]
        M["待测模型 / Coding Agent<br/>生成统一 diff 补丁 (model_patch)"]
        Apply{"git apply model_patch<br/>+ git apply test_patch"}
        Run["容器内执行完整测试套件"]
        Judge{"双集合判定:<br/>1) 所有 FAIL_TO_PASS 通过?<br/>2) 所有 PASS_TO_PASS 通过?"}
        Pass["Resolved (通过)"]
        Fail["Unresolved (失败 / 格式错误 / 超时 / 回归)"]

        I --> M --> Apply
        Apply -->|"应用成功"| Run --> Judge
        Apply -->|"diff 格式损坏/冲突"| Fail
        Judge -->|"全部满足"| Pass
        Judge -->|"任一失败"| Fail
    end

    D --> I
```

### 关键机制详解

#### 1. 三段式数据构造漏斗（从 90,000 PR 到 2,294 任务）
为了不靠昂贵的人工出题，又能保证每道题“有明确问题、有真实答案、可自动判分”，作者设计了严格的三级漏斗：
- **Stage I（仓库筛选与抓取）**：挑选 12 个活跃且测试体系完善的知名 Python 开源仓库：`astropy`、`django`、`flask`、`matplotlib`、`pylint`、`pytest`、`requests`、`scikit-learn`、`seaborn`、`sphinx`、`sympy`、`xarray`，共抓取约 90,000 条历史 PR。
- **Stage II（属性过滤）**：只保留满足两个硬条件的 PR：
  1. PR 正文或元数据明确关联了某个 GitHub Issue（如 `Fixes #1234`），以此作为自然语言需求输入；
  2. PR 中包含对测试文件（如 `tests/` 目录下文件）的修改——这一步**极其关键**，它把 PR diff 天然拆分成两部分：**源码修改（作为参考答案，评测时隐藏）** 与 **测试修改（`test_patch`，评测时作为裁判注入）**。
- **Stage III（执行过滤）**：针对每个候选实例，在 `base_commit`（PR 合入前的父提交）上恢复 Python 运行环境。执行两轮测试：
  - *仅应用 `test_patch` 前*：运行测试记录基线状态；
  - *应用 `test_patch` 但不应用源码修复*：必须存在至少一个原本不存在或失败的测试（即构成 `FAIL_TO_PASS` 集合），且排除环境安装失败、超时或随机波动（Flaky）的实例。最终沉淀出 **2,294 个**任务实例。
- *训练集防污染扩展*：为了微调开源基线 **SWE-Llama (7B / 13B)**，作者在**另外 37 个互不重叠的 Python 仓库**上运行简化流程（不强制要求 PR 包含测试文件修改），收集了约 **19,000 条 Issue–PR 对**用于监督微调（SFT）。

#### 2. 评测核心公式 / 判定逻辑（无复杂数学，纯工程硬规约）
对于每个实例 $i$，给定基线代码状态 $C_{\text{base}}$、模型生成的补丁 $\Delta_{\text{model}}$ 以及隐藏的官方测试补丁 $\Delta_{\text{test}}$，沙盒依次执行：
1. 应用补丁：$C' = \text{Apply}(C_{\text{base}}, \Delta_{\text{model}} \cup \Delta_{\text{test}})$（若 `git apply` 失败直接判为未解决）。
2. 定义两个测试子集：
   - $T_{\text{F2P}}$（`FAIL_TO_PASS`）：在 $C_{\text{base}} + \Delta_{\text{test}}$ 上**失败**、在官方完整 PR 上**通过**的测试集合（验证“真把 Bug 修好了”）。
   - $T_{\text{P2P}}$（`PASS_TO_PASS`）：在 $C_{\text{base}} + \Delta_{\text{test}}$ 上原本就**通过**的测试集合（验证“没把别处改崩”）。
3. 实例通过条件：
   $$\text{Resolved}(i) = \mathbb{I}\Big(\forall t \in T_{\text{F2P}} \cup T_{\text{P2P}},\ \text{Pass}(C', t) = 1\Big)$$
   最终基准得分为所有实例的解决率均值 **% Resolved**。

#### 3. 基线实验的两种上下文供给范式
论文在推出早期还没有成熟的交互式工具 Agent，因此重点测试了“单轮检索 + 生成 unified diff”的两种设置：
- **BM25 Retrieval**：用传统词法检索根据 Issue 文本从仓库里召回最相关文件，拼装进模型的上下文窗口（论文对比了不同窗口上限如 13K / 27K / 40K tokens 的影响）。
- **Oracle Retrieval**：作弊级的“理想上界”设置——直接把**标准答案 PR 实际修改过的文件**喂给模型，彻底剥离“找文件”的难度，专门测量“给你看对代码，你能不能写对跨文件 diff 补丁”。

---

## 4. 实验与证据审计（评测专家视角）

### 评测基准与基线（Benchmarks & Baselines）

在原论文的 **SWE-bench 完整版（2,294 个真实 GitHub Issue）** 上，早期单轮生成（RAG + Patch Generation）基线表现如下（指标为 **% Resolved**）：

| 模型 | BM25 检索设置 (% Resolved) | Oracle 理想文件检索 (% Resolved) | 关键观察 |
| :--- | :---: | :---: | :--- |
| **Claude 2** | **1.96%** | **4.80%** | 早期闭源长上下文模型表现最佳，但仍低于 5% |
| **GPT-4-Turbo** | 1.31% | —（注：早期 GPT-4 为 **1.74%**） | 上下文受限与长 diff 格式错误严重拉低表现 |
| **SWE-Llama 13B**（SFT） | 0.70% | 3.97% | 仅在 19K 训练对微调后，Oracle 下反超 GPT-4 |
| **SWE-Llama 7B**（SFT） | 未进前列（论文重点报告 13B 为 0.70%） | 3.01% | 小模型经专向微调可学会 unified diff 格式 |
| **ChatGPT (GPT-3.5)** | 0.17% | 0.52% | 几乎无法完成真实仓库跨文件修复 |

*(注：上述百分比均来自论文公开的 BM25 与 Oracle 主评测结果；个别跨版本 GPT-4 vs GPT-4-Turbo 在不同上下文窗口子表中的细微差异，以原论文 Table 5 不同 token 预算分栏为准。)*

### 核心结果与消融分析（Ablations & Error Analysis）

1. **检索瓶颈 vs 生成瓶颈的解耦**：
   - 将 BM25 换成 Oracle 理想文件后，Claude 2 从 `1.96%` 提升至 `4.80%`（提升超 2.4 倍），SWE-Llama 13B 从 `0.70%` 升至 `3.97%`（提升超 5.6 倍）。这直接证明：**“精准文件定位（Localization）”是 Coding Agent 的第一道生死关**。
   - 但即便给到 Oracle 文件，最高解决率仍只有 `4.80%`，说明**单轮盲写代码补丁（Open-loop generation）而不允许看测试报错、不能运行调试、不能看完整仓库调用链**，根本无法胜任真实软件工程。
2. **上下文长度与指令遵循陷阱**：
   - 论文发现，把上下文预算盲目拉长（如塞入 40K tokens 的 BM25 噪声文件）并不总是正收益，反而容易分散模型注意力；同时，大量失败并非逻辑不会写，而是大模型输出 **unified diff (`git diff`) 格式损坏**（行号偏移、`@@` hunk header 计算错误、缩进空格丢失），导致 `git apply` 直接报错出局。
3. **跨仓库分布差异**：
   - 12 个仓库的难度极不均衡，像 `django`、`sympy` 这类体量庞大、历史包袱重、隐式耦合多的仓库，远比 `requests`、`flask` 等小型库更难解决。

### 证据审计与挑刺（Peer-Review Lens）

- **论文已证明**：
  1. 函数级代码生成基准（HumanEval 等）的成绩无法外推到真实仓库级软件工程任务；
  2. 基于真实历史 Issue + PR + Docker 容器回归测试的自动化基准构建管线是可行的；
  3. 仅靠静态单轮检索（BM25）或静态文件上下文（Oracle）的闭环前 LLM 无法在仓库级修 Bug 任务上达到可用水平，必须走向“能探索环境、运行测试、反复试错”的 Agent 范式。

- **潜在局限 / 评测盲区 / 成本隐藏项（后续社区实锤的四大深坑）**：
  1. **题目质量与测试过拟合陷阱（SWE-bench Verified 实锤）**：
     OpenAI 在 2024 年 8 月组织人类工程师对原 SWE-bench 候选样本进行逐条人工审计后发现：**38.3%** 的样本存在“问题描述信息不足（Underspecified）”，**61.1%** 的样本存在“单元测试过于苛刻/不公平（会误杀合法修复方案）”，最终整体淘汰了 **68.3%** 的样本才清洗出 500 题的 **SWE-bench Verified**。换言之，原始 SWE-bench 上限本身被题目噪音锁死了一大截。
  2. **“测试通过 ≠ 真正修对”（PatchDiff 审计实锤）**：
     后续差分测试研究 **PatchDiff**（Wang, Pradel & Liu）对 SWE-bench Verified 上榜单方案审计后发现：**7.8%** 被判定为 Resolved 的补丁其实在开发者完整测试套件的某些部分上存在失败，且高达 **29.6%** 的“貌似合理补丁”在运行时行为上与人类标准答案（Oracle Patch）存在语义偏离（其中约 46.8% 属实现语义偏差、27.3% 属过度修改/Over-editing），导致榜单分数存在约 **6.2–6.4 个百分点** 的虚高。
  3. **数据污染与时间截断漏洞（Contamination & Git History Leakage）**：
     所有 12 个仓库均来自知名开源项目（2023 年前后的公开 GitHub 记录），新模型的预训练语料大概率见过这些 Issue 讨论甚至 PR 源码；此外，若沙盒容器隔离不严（如未清理 git log / reflog / future commits），Agent 可能直接通过 `git log` 偷看答案。
  4. **脚手架混淆与高昂的容器运行成本（Scaffold Confounding & Cost）**：
     SWE-bench 榜单测的早已不是“纯模型智商”，而是“模型 + 检索器 + Edit 工具格式 + 重试策略 + 上下文裁剪”整个 **Agent Harness** 的联合体；同时跑一次全量 2,294 题需要拉起数千个 Docker 容器并消耗巨额多轮 Token，这也是后来社区不得不切出 **SWE-bench Lite（300 题）** 和 **Verified（500 题）** 的根本原因。

---

## 5. 工程落地映射（实战视角）

### 现代工程版核心逻辑：SWE-bench 沙盒评测 Harness 与防作弊规范

在现代 Agent 开发与评测工程中，不要再让大模型手写容易算错行号的 `git diff`，而应将**工具接口（Search/Replace 编辑）**与**隔离的执行评测器**解耦：

```python
from dataclasses import dataclass
import subprocess

@dataclass
class TaskInstance:
    instance_id: str
    repo: str
    base_commit: str
    problem_statement: str
    test_patch: str
    fail_to_pass: list[str]
    pass_to_pass: list[str]

def evaluate_agent_patch(instance: TaskInstance, model_patch: str, docker_image: str) -> dict:
    """
    SWE-bench 核心评测逻辑映射：
    1. 隔离沙盒复位到 base_commit（务必剥离未来 git 历史防止作弊）
    2. 先应用模型补丁，再应用评测专用的 test_patch（禁止 Agent 在推理期接触 test_patch）
    3. 同时校验 FAIL_TO_PASS（修复有效）与 PASS_TO_PASS（无回归）
    """
    # 伪代码示意在隔离容器内的验证步骤
    apply_model = run_in_container(docker_image, f"git apply - << 'EOF'\n{model_patch}\nEOF")
    if apply_model.returncode != 0:
        return {"resolved": False, "reason": "PATCH_APPLY_ERROR"}

    # 注入测试补丁，防止模型靠修改测试文件作弊
    apply_test = run_in_container(docker_image, f"git apply - << 'EOF'\n{instance.test_patch}\nEOF")
    if apply_test.returncode != 0:
        return {"resolved": False, "reason": "TEST_PATCH_CONFLICT"}

    test_results = run_pytest_in_container(
        docker_image,
        targets=instance.fail_to_pass + instance.pass_to_pass,
        timeout_sec=300
    )

    f2p_ok = all(test_results.get(t) == "PASSED" for t in instance.fail_to_pass)
    p2p_ok = all(test_results.get(t) == "PASSED" for t in instance.pass_to_pass)

    return {
        "resolved": f2p_ok and p2p_ok,
        "f2p_passed": f2p_ok,
        "p2p_passed": p2p_ok,
        "reason": "RESOLVED" if (f2p_ok and p2p_ok) else "TEST_FAILED"
    }
```

### 对 Agent 开发的启发
1. **文件编辑接口决定下限（ACI 设计法则）**：SWE-bench 的失败分析表明，直接让 LLM 输出带精确行号偏移的 unified diff 极其脆弱。在生产级 Coding Agent 中，应提供 **Search-and-Replace 块匹配**、**AST 级函数替换**或带行号回显的 `view_file` / `edit_file` 工具，并把语法校验（Linter）直接嵌入工具返回值中实现即时自纠错。
2. **先做高精度检索定位，再做代码修改**：Oracle vs BM25 超过 2 倍的差距证明，给 Agent 装备结构化代码搜索工具（如 `ripgrep`、符号跳转 LSP / ctags、目录树浏览）远比硬塞 100K 无关上下文更有效、更省钱。
3. **闭环反馈优于单轮“一步到位”**：允许 Agent 在沙盒内自行编写复现脚本（Repro script）并运行局部单元测试，能把“盲写”变成“实验-报错-修正”的闭环工程流。

### 对 Agent 评测的启发
1. **永远采用 `FAIL_TO_PASS` + `PASS_TO_PASS` 双轨验收**：评测任何会修改状态/代码/数据库的 Agent 时，只测“新需求是否完成”远远不够，必须配对回归测试防止 Agent “拆东墙补西墙”（例如把某个校验条件直接删掉来通过测试）。
2. **区分“题目质量问题”与“模型能力问题”**：构建企业内部私有 Agent 基准时，必须像 **SWE-bench Verified** 那样加入人工复核环节——剔除需求歧义（Underspecified）与断言过拟合（把变量名、异常文案写死导致合法方案被误杀）的用例。
3. **防范评测期作弊（Anti-Reward-Hacking）**：评测用的 `test_patch` 必须在 Agent 交卷后由外部 Harness 注入，严禁出现在 Agent 工作区；同时要清理 `.git` 未来提交历史与环境变量泄露，并关注“只通过了部分弱测试”的假阳性风险。

### 成本、延迟与稳定性权衡
- **评测成本极高**：真实容器化评测涉及镜像构建、依赖隔离、多轮 Agent 交互 Token 与单题数十至数百秒的测试运行时间。工程实践中通常采用 **分层评测漏斗**：日常 PR 迭代跑 **快速 Smoke 集（50 题左右）**，发版前跑 **SWE-bench Lite / Verified（300–500 题）**，并开启容器层缓存与并发调度。

---

## 6. 费曼检验（思考与内化）

1. **【概念题】**：在 SWE-bench 的评测逻辑中，为什么光有 `FAIL_TO_PASS` 测试还不够，必须同时引入 `PASS_TO_PASS` 测试？如果在你的日常 Agent 开发中不小心漏掉了 `PASS_TO_PASS`，Agent 最容易出现什么“偷懒作弊”或“破坏性修复”行为？
2. **【架构设计题】**：论文显示即便给到 **Oracle 理想文件**，早期模型单轮生成补丁的解决率也只有 1.74%–4.80%，而后来加上 **Agent 脚手架（如 SWE-agent）** 后指标飙升。假如你现在要从零设计一个面向公司内部微服务仓库的 Bug 修复 Agent，你会重点改造哪 3 个工程模块（工具接口、上下文机制、验证循环）来突破原论文的瓶颈？
3. **【评测挑刺题】**：OpenAI 在清洗出 **SWE-bench Verified** 时淘汰了原数据集近 68.3% 的题目（主要因为描述不清或单元测试过于严苛），而 **PatchDiff** 又发现即使通过了 Verified 的测试，仍有近三成补丁与人类写法存在行为偏差。如果老板让你基于公司真实历史 GitLab/GitHub 工单搭建一套内部 Coding Agent 评测集，你会设计哪些质检规则来同时防住“题目描述不清 / 测试过严”与“Patch 投机取巧通过弱测试”这两种误差？

---

## 7. 个人复盘与问答记录
> 记录对话讨论中的关键收获、纠偏与疑问解答。
