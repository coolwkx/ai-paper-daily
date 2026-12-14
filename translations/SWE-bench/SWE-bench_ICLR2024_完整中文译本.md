# 《SWE-bench：语言模型能否解决真实的 GitHub 问题？》完整中文译本

> **原文版本核验说明**：本译本严格依据 ICLR 2024 Oral 官方正式会议终稿翻译（页眉标注 `Published as a conference paper at ICLR 2024`，对应 `arXiv:2310.06770v2` / OpenReview `VTF8yNQM66`，全文共 52 页，包含正文第 1–10 节、全部 69 篇参考文献以及附录 A–F、图 1–图 10、表 1–表 34）。注：arXiv 后续曾于 2024 年 11 月上传过一份未完成的 v3 草稿（存在小节截断与图文版本混杂问题），为保证严谨完整与官方会议版完全一致，本译本以正式会议定稿版为唯一底本。

---

## 一、论文基本信息卡

| 项目 | 内容 |
| :--- | :--- |
| **论文标题（中英对照）** | **《SWE-bench：语言模型能否解决真实的 GitHub 问题？》**<br>*SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* |
| **发表会议 / 时间** | **ICLR 2024**（第 12 届国际表征学习大会，入选最高级别 **Oral 口头报告**）；正式会议终稿发布于 **2024 年 4 月**（会议召开于 2024 年 5 月） |
| **核心作者与机构** | **Carlos E. Jimenez\***（普林斯顿大学 / 普林斯顿语言与智能中心）、**John Yang\***（普林斯顿大学 / 普林斯顿语言与智能中心）、**Alexander Wettig**（普林斯顿大学 / 普林斯顿语言与智能中心）、**Shunyu Yao**（姚顺雨，普林斯顿大学 / 普林斯顿语言与智能中心）、**Kexin Pei**（裴可欣，芝加哥大学）、**Ofir Press**（普林斯顿大学 / 普林斯顿语言与智能中心）、**Karthik Narasimhan**（普林斯顿大学 / 普林斯顿语言与智能中心）<br>*注：\* 表示共同第一作者；官方数据、代码与排行榜见 [swebench.com](https://swebench.com)* |
| **一句话核心贡献** | 构建了首个源自 12 个主流 Python 开源项目真实 GitHub Issue 与 Pull Request 的代码库级软件工程基准测试集 **SWE-bench**（含 **2,294** 个经单元测试自动验证的真实任务），并配套开源 19,000 条训练数据 **SWE-bench-train** 与微调模型 **SWE-Llama**，首次系统揭示了前沿大模型在真实仓库级软件工程任务中的巨大能力缺口（最佳模型 Claude 2 仅能解决 **1.96%** 的问题）。 |

---

## 二、5分钟速览（给基础薄弱读者的前置总结）

本文检验“大模型能否像真实程序员一样，在大型项目中修真实 Bug”。传统编程考题过于简单且已趋饱和，难以衡量真实研发水平，因此急需贴近工程实践的新基准。作者从 12 个主流 Python 开源库中自动筛选出 2,294 个真实 GitHub 问题构成 SWE-bench，要求模型读懂需求与庞大代码库、输出代码补丁，并通过项目自带的单元测试判分；同时开源训练集与微调模型 SWE-Llama。结果显示，顶尖模型普遍表现惨淡，最强的 Claude 2 在常规检索下也仅解决 1.96%。局限在于目前仅限 Python、基线较简单，且仅看测试通过难以全面评估代码质量。

---

## 三、完整中文译本（分章节）

> *发表于 ICLR 2024 会议论文集（Published as a conference paper at ICLR 2024）*
>
> **SWE-bench：语言模型能否解决真实的 GitHub 问题？**
> *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*
>
> **Carlos E. Jimenez\*$^{1,2}$ \quad John Yang\*$^{1,2}$ \quad Alexander Wettig$^{1,2}$**
> **Shunyu Yao$^{1,2}$ \quad Kexin Pei$^{3}$ \quad Ofir Press$^{1,2}$ \quad Karthik Narasimhan$^{1,2}$**
> $^{1}$普林斯顿大学（Princeton University） \quad $^{2}$普林斯顿语言与智能中心（Princeton Language and Intelligence） \quad $^{3}$芝加哥大学（University of Chicago）
>
> *首页脚注*：\* 表示共同第一作者。通讯邮箱：`{carlosej,jy1682}@princeton.edu`。数据、代码及排行榜发布于 [swebench.com](https://swebench.com)。

---

### 摘要（Abstract）

语言模型（Language Model，LM）【通俗理解：通过海量文本与代码训练出来、能理解并生成自然语言和程序代码的人工智能模型】的发展速度已经超过了我们对其进行有效评估的能力；但为了推动它们未来的进步，深入研究其能力边界至关重要。我们发现，**真实世界的软件工程是评估下一代语言模型的理想试金石——它既内容丰富、可持续更新，又极具挑战性**。为此，我们推出了 **SWE-bench**（软件工程基准测试，Software Engineering Benchmark），这是一个评估框架，包含从 **12 个热门 Python 代码仓库（repository）**【通俗理解：托管在 GitHub 上、存放整个软件项目源代码和修改历史的“总文件夹”】的真实 **GitHub Issue（问题工单）**【通俗理解：开源项目里用于报告程序漏洞（Bug）或提出新功能需求的在线“报修单/需求单”】及对应 **Pull Request（拉取请求，简称 PR）**【通俗理解：开发者修改好代码后，向项目主仓库提交的“代码合并申请”】中提取的 **2,294 个软件工程问题**。在评测时，系统会向语言模型提供一个代码库（codebase）以及一份待解决问题的描述，要求模型对代码库进行修改以解决该问题。**解决 SWE-bench 中的问题，往往需要模型同时理解并协调跨越多个函数、类甚至多个文件的改动**；这要求模型具备与执行环境（execution environment）【通俗理解：实际运行程序和测试代码的计算机软件环境】交互的能力、处理极长上下文（context）【通俗理解：模型一次需要阅读和记住的大量背景信息与代码】的能力，以及远超传统代码生成任务的复杂推理能力。我们的评测结果表明，**无论是当时最先进的闭源商业模型，还是我们专门微调（fine-tune）【通俗理解：拿特定领域的专业数据，对通用大模型进行针对性“特训”】的模型 SWE-Llama，都只能解决其中最简单的问题**。表现最好的模型 **Claude 2**（Anthropic 推出的闭源大语言模型），也仅仅能够解决 **1.96%** 的问题。在 SWE-bench 上取得的每一次突破，都标志着语言模型向更实用、更智能、更自主的方向迈出坚实一步。

---

### 1 引言（1 Introduction）

语言模型（LM）正以极快的速度被部署到聊天机器人、编程助手等商业产品中。与此同时，现有的基准测试（benchmark）【通俗理解：用来给不同 AI 模型统一打分和排名的“标准化考卷”】已逐渐趋于饱和（Kiela et al., 2021; Ott et al., 2022），**无法准确刻画最前沿语言模型到底“能做什么”和“不能做什么”**。学界和业界亟需更具挑战性、更能真实反映语言模型实际应用场景的基准测试，从而为它们未来的研发方向与实际使用提供指引（Srivastava et al., 2023）。

![图 1：SWE-bench 任务流程总览](figures/fig1_teaser.png)

> **图 1（Figure 1）**：SWE-bench 从真实的 Python 代码仓库中提取任务实例，将 GitHub Issue 与能够通过相关测试的已合并 Pull Request 解决方案关联起来。给定问题描述（Issue）和代码库快照，模型需要生成一个补丁（patch），随后由真实测试对其进行评估。

构建一个优秀的基准测试绝非易事：一方面，题目必须足够困难，能够难住现有模型；另一方面，模型的作答结果又必须易于验证对错（Martínez-Plumed et al., 2021）。编程任务之所以极具吸引力，正是因为它们对语言模型颇具难度，同时生成的解答又可以通过运行单元测试（unit test）【通俗理解：程序员编写的自动化小检查脚本，用来验证某段代码在给定输入下能否输出预期结果】来轻松校验。然而，现有的编程基准测试——例如 **HumanEval**（Chen et al., 2021，OpenAI 提出的经典 Python 函数级代码生成评测集）——**大多只包含彼此孤立的独立小题，往往写几行代码就能解决**。

但在现实世界中，软件工程绝非如此简单。修复一个漏洞（Bug）可能需要你在庞大的代码仓库里四处检索，理清分布在不同文件中的多个函数之间的交互关系，或者在错综复杂的代码中揪出一个细微错误。受此启发，我们提出了 **SWE-bench**——一个在真实软件工程场景下评估语言模型的基准测试。如图 1 所示，模型需要解决用户向热门 GitHub 仓库提交的真实 Issue（通常是故障报告或新功能请求）。**每项任务都要求模型生成一个补丁（patch）【通俗理解：一份只记录“在哪个文件的哪几行删除了什么、新增了什么”的精简修改说明书】，用于描述对现有代码库所做的更改；随后，修改后的代码库将交由该仓库自带的测试框架（testing framework）进行评估**。

相较于现有的语言模型编程基准测试，**SWE-bench 具备多项显著优势**：它依托真实场景，直接使用真实用户提交的问题与解决方案；输入形式丰富多样，涵盖来自 **12 个代码仓库**的独特编程难题；内置了稳健的基于执行的评估（execution-based evaluation）【通俗理解：不是只看代码表面长得像不像标准答案，而是真正把代码放到环境中运行测试来判分】框架；并且**只需极少的人工干预，即可持续纳入新的任务实例以不断更新基准**。

我们在 SWE-bench 上评测了多款最先进的语言模型，结果发现**它们除了最简单的问题之外几乎束手无策**。在使用 **BM25 检索器**（BM25 retriever，一种基于关键词频率匹配的经典信息检索算法）【通俗理解：类似搜索引擎，通过比对问题描述和代码文件里的关键词重合度，帮模型挑出最可能相关的代码文件】的情况下，**Claude 2 仅能解决 1.96% 的问题**。

除了 SWE-bench 本身，我们的另一项核心贡献是发布了配套的训练数据集 **SWE-bench-train**，这对于推动开源模型在该高难度领域的发展至关重要。**该训练集包含从 37 个代码仓库中提取的 19,000 个非测试集任务实例**。利用 SWE-bench-train，我们在 **CodeLlama**（Rozière et al., 2023，Meta 开源的代码大语言模型系列）的基础上，微调并发布了两款专用模型：**SWE-Llama 7b**（70 亿参数）和 **SWE-Llama 13b**（130 亿参数）。实验表明，**在某些设定下，SWE-Llama 13b 的表现可以与闭源的 Claude 2 相媲美，并且能够处理超过 100,000 个词元（token）【通俗理解：大模型阅读文本时的最小切分单位，英文中约 3~4 个字符或大半个单词算 1 个 token】的超长上下文**。

> 💡 **补充说明**：为什么说 HumanEval“饱和”了？因为像 GPT-4 这类顶尖模型在 HumanEval 上已经能拿 80%~90% 以上的高分，就像让大学生去做小学奥数题，大家分数都很高，根本看不出谁更适合去软件公司当工程师。SWE-bench 相当于把考场从“写一道孤立的算法题”直接升级成了“接手一个几十万行代码的成熟开源项目，帮真实用户修 Bug”。

---

### 2 SWE-bench

SWE-bench 是一个以热门开源代码仓库中的 GitHub **Issue**（报告程序故障或请求新功能）以及用于解决这些问题的 **Pull Request**（对仓库做出代码改动）为核心构建的基准测试。**该基准的任务目标，是针对给定的 Issue 生成一份 Pull Request 改动，使其既能解决该问题，又能通过与之相关的所有测试**。

#### 2.1 基准构建（2.1 Benchmark Construction）

GitHub 固然是软件开发数据的富矿，但上面的仓库、Issue 和 Pull Request 往往充满噪声、格式随意，或者缺乏良好的文档与维护。为了能够大规模筛选出高质量的任务实例，我们设计了一套 **三阶段流水线（3-stage pipeline）**，具体流程如下（见图 2）。

![图 2：SWE-bench 三阶段数据收集与筛选流水线](figures/fig2_collection_pipeline.png)

> **图 2（Figure 2）**：SWE-bench 任务实例源自已合并的 Pull Request，这些 PR 需同时满足：解决了某个 Issue、贡献了测试代码、且能够成功安装并运行通过测试。（图中三阶段依次为：1. 爬取 PR——12 个热门仓库、Python 代码占比超 90%；2. 属性过滤——解决 Issue ✓、贡献测试 ✓；3. 执行过滤——安装成功 ✓、PR 通过全部测试 ✓。）

**第一阶段：仓库选择与数据抓取（Stage I: Repo selection and data scraping）。** 我们首先从 GitHub 上选取 **12 个热门开源 Python 代码仓库**，收集其 Pull Request（PR），共计获取了约 **90,000 个 PR**。之所以聚焦热门仓库，是因为它们通常维护更规范、拥有清晰的贡献者指南，并且测试覆盖率（test coverage）【通俗理解：项目中被自动化测试代码检查到的源代码比例】更高。每个 PR 都通过其 **基础提交（base commit）**【通俗理解：Git 版本控制系统里精确标记某次修改之前项目状态的历史“时间快照”】对应到一个特定版本的代码库。

**第二阶段：基于属性的过滤（Stage II: Attribute-based filtering）。** 我们筛选出符合以下两个条件的 **已合并（merged）PR** 作为候选任务：（1）该 PR 解决了至少一个 GitHub Issue；（2）该 PR 修改了仓库中的测试文件——这表明开发者很可能专门补充了测试用例，用于检验该 Issue 是否已被真正解决。

**第三阶段：基于执行的过滤（Stage III: Execution-based filtering）。** 对于每一个候选任务，我们先将 PR 中的测试代码变动应用到代码库，然后分别记录在应用 PR 的其余代码修改 **之前** 和 **之后** 的测试运行结果。我们剔除所有不存在至少一项状态从 **失败（fail）转为通过（pass）** 的测试（下文简称为 **fail-to-pass 测试**，即失败转通过测试【通俗理解：修 Bug 前跑不过、打上标准补丁后能跑过的测试，用来证明问题确实被解决了】）的任务实例，同时也剔除那些在安装依赖或运行过程中出现报错的实例。

经过上述三个阶段的层层筛选，**最初的 90,000 个 PR 最终被精炼为构成 SWE-bench 的 2,294 个高质量任务实例**。这些任务实例在各个仓库中的最终分布情况见图 3，表 1 则总结了 SWE-bench 任务实例的关键统计特征。我们特别指出，**这些代码库体量极为庞大（平均包含数千个文件），且人类编写的参考 Pull Request 常常需要同时修改多个文件**。关于 SWE-bench 构建流水线的更多技术细节见附录 A，更详尽的数据集统计信息见附录 A.5。

> 💡 **补充说明**：第三阶段“基于执行的过滤”是 SWE-bench 最核心的质量护城河。如果不真正把历史代码装进电脑环境跑一遍，很容易混入“光看文字觉得对、实际装不上环境或测试根本测不出 Bug”的无效题目。从 93,139 个原始 PR 一路淘汰到只剩 2,294 道题（淘汰率约 97.5%），正是为了保证剩下的每一道题都能被客观、稳定地自动判分。

#### 2.2 任务形式化定义（2.2 Task Formulation）

**模型输入（Model input）。** 系统向模型提供一份 Issue 文本描述以及一个完整的代码库，要求模型对该代码库进行编辑以解决对应的问题。在实际操作中，**我们将代码编辑表示为补丁文件（patch file）**，它以精确格式指明需要对代码库中哪些文件的哪些行做出修改，从而解决该 Issue。

**评估指标（Evaluation metrics）。** 为了评估模型提交的解决方案，我们使用 Unix 系统的 `patch` 程序将模型生成的补丁应用到原始代码库中，随后执行该任务实例对应的单元测试和系统测试（system test）【通俗理解：验证整个软件模块或系统整体功能协作是否正常的测试】。**只有当补丁能够成功应用，且所有相关测试全部通过时，我们才判定该方案成功解决了该 Issue**。本基准的核心评估指标为 **成功解决的任务实例百分比（% Resolved，解决率）**。更多评估技术细节详见附录 A.4。

#### 2.3 SWE-bench 的特性（2.3 Features of SWE-bench）

自然语言处理（NLP）领域的传统基准测试通常仅涉及较短的输入与输出序列，且大多采用专门为评测而人为“编造”的题目。与之形成鲜明对比的是，**SWE-bench 源于真实的工程构建场景，使其具备以下多项独特属性**：

**真实的软件工程任务（Real-world software engineering tasks）。** 由于 SWE-bench 中的每个任务实例都由一个庞大复杂的代码库和一份真实问题描述构成，攻克 SWE-bench 需要模型展现出资深软件工程师才具备的综合技能与知识，而这些能力在传统代码生成基准中很少被考察。

**可持续更新（Continually updatable）。** 我们的数据收集流程几乎无需人工介入，即可轻松推广到 GitHub 上的任意 Python 仓库。因此，我们可以源源不断地用新产生的任务实例扩充 SWE-bench，并**专门用创建于某语言模型训练截止日期之后的 Issue 来评测该模型，从而确保标准答案绝不可能提前混入其训练语料中**（有效避免数据污染）。

**多样化的超长输入（Diverse long inputs）。** 问题描述通常较长且细节丰富（**平均长达 195 个单词**），而对应的代码库动辄包含数千个文件。想要解决 SWE-bench 中的问题，模型必须**在浩如烟海的上下文中精准定位到真正需要修改的那区区几十行代码**。

**稳健可靠的评估（Robust evaluation）。** 每个任务实例都至少包含 1 个用于检验参考答案的 fail-to-pass 测试，其中 **40% 的实例拥有至少 2 个 fail-to-pass 测试**，专门检验模型是否真正解决了 Issue 提出的问题。此外，**每个实例还会额外运行中位数达 51 个的已有测试**，用于核查修改后的代码是否破坏了项目原本的正常功能。

**跨上下文的代码编辑（Cross-context code editing）。** 以往的评测往往将编辑范围限定在单个函数或单个类内部（例如 Chen et al., 2021; Cassano et al., 2022），或者提供类似“完形填空（cloze-style）”的空白位置提示（例如 Lu et al., 2021; Fried et al., 2023）；而 **SWE-bench 绝不提供此类显式范围提示**。模型不再只需补全一小段代码，而是必须在庞大代码库的多个位置协同生成修改。统计显示，**SWE-bench 的参考答案平均需要修改 1.7 个文件、3.0 个函数以及 32.8 行代码（含新增与删除）**。

**广阔的解法探索空间（Wide scope for possible solutions）。** 仓库级代码编辑任务提供了一个公平的竞技场，可用于横向对比各种截然不同的技术路线——从基于检索的方法、长上下文模型，到能够在代码环境中自主推理与行动的决策智能体（decision-making agent）【通俗理解：不仅能“动嘴输出代码”，还能像人类程序员一样自己翻目录、敲命令、看报错再反复修改的 AI 系统】。此外，SWE-bench 也给予模型充分的创造自由：**模型可以生成与人类参考 PR 不同的创新解法，只要能通过全部测试即可得分**。

![图 3：SWE-bench 2,294 个任务在 12 个开源仓库中的分布](figures/fig3_task_distribution.png)

> **图 3（Figure 3）**：SWE-bench 任务（括号内为各仓库任务数）在 12 个开源 GitHub 代码仓库中的分布情况，每个仓库均对应一个热门且下载量极高的 PyPI（Python 官方第三方软件库索引）软件包。具体数量为：`django (850)`、`sympy (386)`、`scikit-learn (229)`、`sphinx (187)`、`matplotlib (184)`、`pytest (119)`、`xarray (110)`、`astropy (95)`、`pylint (57)`、`requests (44)`、`seaborn (22)`、`flask (11)`。

**表 1（Table 1）**：刻画 SWE-bench 任务实例各项属性的平均值与最大值。表中统计数据均为未按仓库分组直接计算的微平均（micro-average）【通俗理解：将全部 2,294 条样本混在一起直接算总平均】。

| 类别 | 属性指标 | 平均值（Mean） | 最大值（Max） |
| :--- | :--- | ---: | ---: |
| **问题描述文本（Issue Text）** | 长度（词数，Words） | **195.1** | 4,477 |
| **代码库（Codebase）** | 文件数（非测试文件，# Files） | **3,010** | 5,890 |
| | 代码行数（非测试文件，# Lines） | **438K** | 886K |
| **标准补丁（Gold Patch）** | 修改行数（# Lines edited） | **32.8** | 5,888 |
| | 修改文件数（# Files edited） | **1.7** | 31 |
| | 修改函数数（# Func. edited） | **3** | 36 |
| **测试（Tests）** | 失败转通过测试数（# Fail to Pass） | **9.1** | 1,633 |
| | 测试总数（# Total） | **120.8** | 9,459 |

---

### 3 SWE-Llama：面向 SWE-bench 微调 CodeLlama（3 SWE-Llama: Fine-tuning CodeLlama for SWE-bench）

在 SWE-bench 上，将开源模型与闭源商业模型放在一起进行基准测试同样非常重要。在本文撰写之时，仅有 **CodeLlama** 系列模型（Rozière et al., 2023）能够处理此类任务所需的超长上下文。然而我们观察到，**未经微调的原生 CodeLlama 变体无法遵循复杂指令去生成仓库级代码修改，往往只会输出占位符式的无效文本或毫不相干的代码**。为了更准确地评估这类开源模型的真实潜力，我们对 **70 亿参数（7B）和 130 亿参数（13B）的 CodeLlama-Python 模型进行了有监督微调（supervised fine-tuning，SFT）**【通俗理解：拿大量“问题+标准补丁”配对样本对通用代码模型进行专项特训】。最终得到的 **SWE-Llama** 系列模型是专门面向代码仓库编辑的实用模型，**甚至可以在消费级硬件上运行并解决真实 GitHub Issue**。

**训练数据（Training data）。** 我们沿用前文相同的数据收集流程，从另外 **37 个热门 Python 软件包仓库**中收集了 **19,000 组 Issue–PR 配对数据**。与第 2.1 节不同的是，在构造训练集时，我们不再强制要求 PR 必须包含测试文件的修改。这一放宽使我们能够构建规模大得多的有监督微调训练集。**为了彻底消除数据污染（data contamination）【通俗理解：评测题目提前泄露进训练数据里导致模型“背题得分”】的风险，训练集所选的 37 个仓库与评估基准的 12 个仓库完全互不重叠**。

**训练细节（Training details）。** 在微调阶段，我们将任务指令、GitHub 上的 Issue 文本以及相关代码文件拼成提示词（prompt）【通俗理解：输入给大模型的完整“题面与背景资料”】，训练 **SWE-Llama** 去生成能够解决该 Issue 的真实补丁——即 **标准补丁（gold patch）**【通俗理解：人类开发者在 GitHub 上实际提交并合入主分支的“标准答案补丁”】。为了节省显存开销，我们采用 **LoRA**（Low-Rank Adaptation，低秩自适应；Hu et al., 2022）【通俗理解：冻住大模型原本庞大的参数不动，只在旁边挂载极小的可训练“轻量化外挂矩阵”来进行高效微调】技术，仅对每个注意力子层（attention sublayer）的权重进行微调；同时剔除了超过 **30,000 个 token** 的超长训练样本，使最终实际参与训练的有效语料规模为 **10,000 个实例**。更多训练超参数与硬件细节见附录 B。

> 💡 **补充说明**：为什么训练时删掉了超过 30,000 token 的样本，但后面 SWE-Llama 却能处理超过 100,000 token 的输入？这是因为 CodeLlama 本身采用了支持长上下文外推的位置编码设计（RoPE 扩展），即使在 30K 长度内做 LoRA 微调，推理时也能把上下文窗口延展到 100K 以上。

---

### 4 实验设置（4 Experimental Setup）

本节介绍如何构造输入以运行 SWE-bench 评测，并对本文评测的所有模型进行概述。

#### 4.1 基于检索的方法（4.1 Retrieval-Based Approach）

SWE-bench 的每个任务实例向模型提供一份 Issue 描述和一个完整代码库。尽管 Issue 描述本身通常比较简短（如表 1 所示，平均仅 **195 个单词**），但整个代码库包含的 token 数量极为庞大（平均 **438K 行代码**），远远超出了大多数语言模型的 **上下文窗口（context window）**【通俗理解：大模型单次调用最多能同时“装进脑子里阅读”的文本总长度上限】。由此便引出了一个核心问题：**究竟该如何挑选出最相关的代码上下文提供给模型？**

为了构建基线系统（baseline）【通俗理解：用来设立初始参考标准的简单基础方案】，我们直接采用通用的信息检索系统来挑选要塞入上下文的文件。具体而言，我们在两种相关上下文检索设定下评测模型：**（1）稀疏检索（sparse retrieval）** 和 **（2）“神谕”检索（“oracle” retrieval）**。

**稀疏检索（Sparse retrieval）。** 稠密检索（dense retrieval）【通俗理解：用神经网络把文本和代码先转成数学向量，再计算语义相似度的检索方式】方法并不适用于我们的场景，因为这里的查询（query）和文档键（key）都非常长，更何况这是“用自然语言描述去检索程序代码文件”这一非典型设定。因此，我们选择使用 **BM25 检索**（Robertson et al., 2009）【通俗理解：一种经典的稀疏关键词检索算法，依据词语在文档中的出现频率与稀有度计算相关性，无需神经网络训练】为每个任务实例检索相关文件作为上下文。我们测试了 **三种不同的最大上下文长度限制（13k、27k、50k token）**，做法很简单：按相关性从高到低尽可能多地装入文件，直到达到长度上限。对于每个模型，我们在其上下文窗口所能容纳的所有长度上限下都进行了评测，并汇报其最佳成绩。从实验观察来看，**所有模型反而在最短的上下文窗口（13k）下表现最好**，具体结果见表 2。

**“神谕”检索（“Oracle” retrieval）。** 为了深入分析检索环节的影响，我们还设置了一种“神谕”设定（“oracle” setting）【通俗理解：一种带有“上帝视角”的理想化分析实验——直接把标准答案实际修改过的代码文件喂给模型，用来剥离“找文件”的难度，单独检验模型“改代码”的能力】：直接“检索”出 GitHub 上人类参考补丁实际编辑过的那些文件提供给模型。这种“神谕”设定并不符合现实情况，因为真实工程师在着手解决 Issue 时不可能事先知道究竟该改哪些文件。此外，**即便是“神谕”设定也未必包含全部所需信息**——仅仅看到被修改的那几个文件，可能仍不足以理解这些代码与代码库中其他未展示部分之间的交互行为。

表 3 将 BM25 检索的结果与“神谕”检索设定进行了对比。我们观察到：**在 27,000 token 的上下文限制下，BM25 在约 40%（精确为 39.83%）的实例中能够完整召回“神谕”文件的超集（即把所有需要改的文件全都找齐了）；但同样在这一限制下，有接近一半的实例（100% − 51.27% = 48.73%）中，BM25 连一个“神谕”文件都没能检索出来**。

> 💡 **补充说明**：如何看懂表 3 中的 `Avg.`、`All`、`Any` 三个召回率（recall）【通俗理解：在真正需要改的文件中，被检索系统成功找出来的比例】指标？
> - `All`（全召回）：把标准答案改到的**所有**文件一个不漏全找出来的任务占比；
> - `Any`（任一召回）：至少找对了**1 个**目标文件的任务占比；
> - `Avg.`（平均召回）：每个任务找对目标文件比例的平均值。
> 对比表 2 和表 3 会发现一个非常反直觉的现象：**BM25 给的上下文越长（13k → 50k），找对目标文件的概率越高（All 从 26.09% 涨到 45.90%），但大模型解题的正确率却一路下跌（Claude 2 从 1.96% 跌到 1.22%，SWE-Llama 直接跌到 0.00%）**！这说明塞进太多无关代码会严重干扰大模型的注意力。

**表 2（Table 2）**：不同最大上下文长度限制下，各模型使用 BM25 检索时的解决率（%）。

| 模型（Model） | 最大上下文 13k | 最大上下文 27k | 最大上下文 50k |
| :--- | :---: | :---: | :---: |
| **Claude 2** | **1.96** | **1.87** | **1.22** |
| **SWE-Llama 7b** | 0.70 | 0.31 | 0.00 |
| **SWE-Llama 13b** | 0.70 | 0.48 | 0.00 |

**表 3（Table 3）**：不同最大上下文长度限制下，BM25 检索相对于“神谕”文件的召回率（%）。

| 召回指标 | BM25 召回率（13k） | BM25 召回率（27k） | BM25 召回率（50k） |
| :--- | :---: | :---: | :---: |
| **Avg.（平均召回）** | 29.58 | 44.41 | 51.06 |
| **All（全部召回）** | 26.09 | 39.83 | 45.90 |
| **Any（任一召回）** | 34.77 | 51.27 | 58.38 |

#### 4.2 输入格式（4.2 Input Format）

通过上述两种检索方式之一选定相关文件后，我们按如下结构拼接模型输入：**任务指令 + Issue 描述文本 + 检索到的代码文件与文档 + 一份示例补丁文件 + 要求模型生成补丁文件的提示语**。具体的任务实例示例与提示词构造细节见附录 D。

#### 4.3 模型（4.3 Models）

由于任务需要处理极长的文本序列，当时仅有少数模型适合在 SWE-bench 上进行评测。因此，我们评测了 **ChatGPT-3.5**（`gpt-3.5-turbo-16k-0613`）、**GPT-4**（`gpt-4-32k-0613`）、**Claude 2** 以及 **SWE-Llama**（7b 和 13b），各模型的上下文长度上限及其覆盖率对比见表 4。

**表 4（Table 4）**：各模型最大上下文长度对比及其在“神谕”检索设定下所能完整容纳的任务实例比例。上下文窗口较短的模型天然处于劣势。需要注意的是，token 长度是一种相对而非统一的标准衡量方式（例如，同一段代码经 Llama 分词器切分后的序列长度，平均比经 GPT-4 分词器切分后长 **42%**）。

| 指标 | ChatGPT-3.5 | GPT-4 | Claude 2 | SWE-Llama |
| :--- | :---: | :---: | :---: | :---: |
| **最大词元数（Max. Tokens）** | 16,385 | 32,768 | 100,000 | $\ge$100,000 |
| **可容纳实例占比（% of Instances）** | 58.1% | 84.1% | **96.4%** | $\ge$94.8% |

---
### 5 实验结果（5 Results）

本节汇报各模型在不同检索机制与提示风格下的评测表现，并对模型能力与任务难度展开深入分析。表 5 总结了各模型在使用 BM25 检索时的整体成绩。**总体来看，所有模型在解决真实 Issue 时都举步维艰：表现最好的模型 Claude 2 也仅能解决 1.96% 的问题**。

为了分析检索器对整个系统最终表现的影响，我们在附录表 18 中展示了“神谕”检索下的实验结果。在直接给出正确目标文件的“神谕”检索设定下，**Claude 2 的解决率提升至 4.8%**。下文将进一步深入剖析上下文在其中的关键作用。

**表 5（Table 5）**：按第 4 节所述使用 BM25 检索器时，各模型的横向性能对比。$^*$注：受限于预算，GPT-4 仅在 SWE-bench 的 **25% 随机子集**上进行评测。

| 模型（Model） | 解决率（% Resolved） | 补丁成功应用率（% Apply） |
| :--- | :---: | :---: |
| **Claude 2** | **1.96** | 43.07 |
| **ChatGPT-3.5** | 0.17 | 26.33 |
| **GPT-4$^*$** | 0.00 | 14.83 |
| **SWE-Llama 7b** | 0.70 | 51.74 |
| **SWE-Llama 13b** | 0.70 | **53.62** |

> 💡 **补充说明**：表 5 中的两个指标含义如下——
> - **% Apply（补丁成功应用率）**：模型生成的 `.patch` 补丁在格式、行号和上下文上是否合法，能不能被 `git` / `patch` 工具顺利打进代码库而不报格式错误。可以看到，经过专门微调的开源小模型 SWE-Llama 13b 的格式合法率高达 **53.62%**，超过所有闭源大模型；
> - **% Resolved（解决率）**：补丁不仅要打得进去，还得真正跑过所有测试（包括 F2P 和 P2P 测试）才算过关。GPT-4 在 BM25 设定下解决率为 **0.00%**，很大程度上是因为它的最大上下文只有 32k，且在 BM25 27k 设定下有大量生成补丁未能正确应用（仅 14.83% 成功应用）。

![图 4：“神谕”检索设定下三个模型在 12 个仓库上的解决率对比](figures/fig4_per_repo_oracle.png)

> **图 4（Figure 4）**：“神谕”检索设定下，三款模型（ChatGPT-3.5、Claude 2、SWE-Llama 13b）在 SWE-bench 所涵盖的 12 个代码仓库上的问题解决率（% Resolved）。

**不同代码仓库的任务难度差异显著（Difficulty differs across repositories）。** 当我们将模型表现按代码仓库拆分时（如图 4 所示），所有模型在不同仓库间的难易趋势大致相似（例如各模型在 `psf/requests` 上普遍表现最好，而在 `mwaskom/seaborn` 上均难有建树）。**尽管整体趋势一致，但不同模型各自成功解决的题目集合重合度并不高**。例如，在“神谕”设定下，Claude 2 和 SWE-Llama 13b 的整体成绩旗鼓相当，分别解决了 **110 道**和 **91 道**题目；然而，在 SWE-Llama 13b 解决的题目中，**Claude 2 仅仅解出了其中的 42%**。

不同仓库的难度差异还可能与 Issue 中是否包含图片有关——在 GitHub 的 Markdown 格式 Issue 中，图片通常以嵌入式图片链接的形式出现（如 `![image][https://...]`）。某些偏重可视化绘图的仓库天然包含更多带图 Issue：例如，**`matplotlib` 中有 32% 的实例、`seaborn` 中有 10% 的实例在问题描述中嵌入了图片，而整个基准的总体平均比例仅为 2%**。要解决这类带图问题，未来可能需要多模态语言模型（multi-modal LM）【通俗理解：既能读文字代码、又能“看懂”图片和截图的 AI 模型】，或借助外部视觉工具来解析图像信息。

**任务难度与上下文长度显著相关（Difficulty correlates with context length）。** 对话模型虽然在预训练（pre-training）【通俗理解：大模型在海量互联网语料上进行的初始“通识教育”阶段】时接触过很长的代码序列，但在日常交互中，它们通常只被要求在较短的上下文里生成小段代码。如图 5 所示，**随着总输入上下文长度的增加，Claude 2 的解题表现急剧下降；我们在其他模型上也观察到了同样的规律**。在我们的评测设定中，模型会看到大量与当前 Issue 并无直接关系的冗余代码，它们常常在**定位究竟哪几行代码出了问题**这一步就陷入困境。这一结果与其他研究相互印证——此前研究已指出，模型容易被多余上下文分散注意力，并且对目标信息在长文本中的相对位置非常敏感（即“迷失在中间”现象，Liu et al., 2023b）。正因如此，**即便在 BM25 检索中放宽最大上下文上限能够提高目标文件的召回率，模型的最终解决率反而会下降（见表 2）**，因为模型根本无法在过长的上下文中有效定位出有问题的代码。

![图 5：Claude 2 按总输入长度与纯 Issue 长度划分的性能对比](figures/fig5_context_length.png)

> **图 5（Figure 5）**：按总输入词元长度（左图：`# of Input Tokens`，分为 `<20k`、`20k-50k`、`50k-100k`、`>100k` 四档）与仅按 Issue 描述长度（右图：`# of Issue Tokens`，分为 `<500`、`500-1k`、`1k-2k`、`>2k` 四档）划分任务时，Claude 2 的解决率（Resolved）与补丁应用率（Applied）对比。

**表 6（Table 6）**：“神谕”折叠检索（“Oracle”-collapsed）设定下的模型评测结果。该设定使用“神谕”文件，但将 PR 实际修改行 **前后 $\pm 15$ 行以外**的无关代码全部折叠隐藏。

| 模型（Model） | “神谕”折叠：解决率（Resolved） | “神谕”折叠：应用率（Applied） |
| :--- | :---: | :---: |
| **ChatGPT-3.5** | 1.09 | 40.93 |
| **Claude 2** | **5.93** | **68.18** |
| **GPT-4** | 3.40 | 48.65 |

为了进一步验证“长上下文干扰定位”这一假设，我们对“神谕”检索上下文进行了一项输入消融实验（input ablation）【通俗理解：科学研究中的“控制变量法”——故意简化或去除某一部分干扰因素，观察结果变化】，称之为 **“神谕”折叠（“oracle”-collapsed）**：将检索到的目标文件中未涉及修改的代码全部折叠隐藏，**仅保留真实 PR 实际改动行及其前后各 $\pm 15$ 行作为缓冲上下文**（结果见表 6）。在这一设定下，模型成绩显著攀升——**GPT-4 的解决率从 1.3% 跃升至 3.4%，Claude 2 则从 4.8% 提升至 5.9%**。

> 💡 **补充说明**：此处原文正文写作“GPT-4 从 1.3% 跃升至 3.4%”，对照附录表 18（GPT-4 在 25% 随机子集上的“神谕”检索解决率为 1.74%），两种基准口径略有差异但结论完全一致：一旦帮模型把无关代码折叠掉、大大缩小定位范围，模型解决率立刻成倍上升。这也反向说明，**哪怕不让模型大海捞针找文件，单单在“几千行单文件里定位错在哪、怎么改”这一步，大模型就已经很吃力了**。

**任务难度与 Issue 解决日期无明显相关性（Difficulty does not correlate with issue resolution date）。** 表 7 展示了在“神谕”检索设定下，按 PR 创建年份（2023 年之前 vs. 2023 年之后）划分的模型性能。我们发现，**除 GPT-4 之外，绝大多数模型在 2023 年前后的表现几乎没有差别**。我们认为这是一个非常积极的信号：**尽管模型在预训练阶段很可能接触过这些开源仓库的某个历史版本代码，但它们不太可能通过简单默写或“作弊”输出新版代码的方式来蒙混解决 SWE-bench 中的 Issue**。

**表 7（Table 7）**：“神谕”检索设定下，2023 年之前与 2023 年之后创建的任务实例性能对比（% Resolved）。大多数模型在两个时间段内表现差异极小。$^*$注：受限于预算，GPT-4 仅在 SWE-bench 的 25% 随机子集上评测，这可能会影响其分时段表现。

| 时间段 | Claude 2 | ChatGPT-3.5 | GPT-4$^*$ | SWE-Llama 7b | SWE-Llama 13b |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2023 年之前（Before 2023）** | **4.87** | 0.49 | **1.96** | 2.95 | **3.98** |
| **2023 年之后（After 2023）** | 4.23 | **0.77** | 0.0 | **3.46** | 3.85 |

**微调模型对上下文分布偏移非常敏感（Finetuned models are sensitive to context distribution shifts）。** 微调得到的 SWE-Llama 7b 和 13b 在面对 BM25 检索上下文时表现意外糟糕（解决率均降至 0.70%）。**由于这两款模型在微调阶段都是使用“神谕”检索作为上下文训练出来的，我们推测训练与测试之间的上下文分布偏移（context distribution shift）【通俗理解：平时练习时的“题干环境”与正式考试不一致，导致模型水土不服】使模型难以稳定发挥**。举个例子，SWE-Llama 在训练时学到的习惯是“上下文里给的每一个文件都需要修改”，但在 BM25 检索设定下，上下文里塞入的许多文件其实完全不需要改动。

**生成补丁比直接重写整个文件更容易（Generating patches is easier than generating whole files）。** 语言模型通常是在标准源代码文件上训练的，很少见到补丁（`.patch`）格式文件。尽管如此，我们总体上仍将任务设计为让模型生成补丁文件，而不是把整个代码文件连同改动一起重新生成一遍——因为补丁文件通常能更高效地表达局部代码修改。从表 5 可以看出，模型在生成格式规范的补丁文件方面确实仍存在困难。因此，我们也专门做了一组对照实验，改为要求模型直接重新生成修改后的完整代码文件。结果显示，**在直接重写整个文件的设定下，模型的表现反而普遍更差：例如在“神谕”检索下，Claude 2 重写整文件的解决率仅为 2.2%，远低于生成补丁时的 4.8%**。即便我们控制输入长度，仅在输入 token 最短的那一半任务实例上对比，**Claude 2 重写整文件的解决率也只有 3.9%，仍只有生成补丁（7.8%）的一半**。

**语言模型倾向于生成更短、更简单的代码改动（Language models tend to generate shorter, simpler edits）。** 与对应的标准补丁相比，模型生成的补丁往往新增和删除的代码行都要少得多。如表 8 所示，**在所有能够成功应用的模型生成补丁中，其平均总行数还不到所有标准补丁平均总行数的一半（74.5 行对比最高仅 30.1 行），而且模型极少同时修改超过 1 个文件**。

**表 8（Table 8）**：“神谕”检索设定下，各模型成功应用的生成补丁的平均修改规模统计。针对每个模型各自成功应用的任务实例子集，我们也同步计算了对应标准补丁（Gold）的相同统计值。`Avg Gold` 表示对各模型对应标准补丁统计值取宏平均（macro-average）【通俗理解：先算每个模型子集的标准补丁均值，再对这些均值取平均】；`All Gold` 表示不区分模型表现、在整个基准全部标准补丁上计算的统计值。

| 模型（Model） | 补丁总行数（Total Lines） | 新增行数（Added） | 删除行数（Removed） | 修改函数数（Functions） | 修改文件数（Files） |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Claude 2** | 19.6 | 4.2 | 1.9 | 1.1 | 1.0 |
| 　↳ 对应标准补丁（Gold） | 44.1 | 12.0 | 5.8 | 2.1 | 1.2 |
| **ChatGPT-3.5** | 30.1 | 3.8 | 2.7 | 1.6 | 1.0 |
| 　↳ 对应标准补丁（Gold） | 39.6 | 9.5 | 6.1 | 1.9 | 1.2 |
| **GPT-4** | 20.9 | 4.4 | 1.5 | 1.0 | 1.0 |
| 　↳ 对应标准补丁（Gold） | 33.6 | 8.4 | 3.8 | 1.9 | 1.1 |
| **SWE-Llama 13b** | 17.6 | 1.6 | 1.2 | 1.2 | 1.1 |
| 　↳ 对应标准补丁（Gold） | 37.8 | 10.0 | 4.4 | 1.9 | 1.1 |
| **SWE-Llama 7b** | 16.7 | 1.3 | 1.2 | 1.2 | 1.1 |
| 　↳ 对应标准补丁（Gold） | 40.2 | 11.3 | 4.9 | 1.9 | 1.1 |
| **各模型对应标准补丁均值（Avg Gold）** | 39.1 | 10.2 | 5.0 | 1.9 | 1.1 |
| **全部标准补丁均值（All Gold）** | **74.5** | **22.3** | **10.5** | **3.0** | **1.7** |

#### 5.1 SWE-Llama 生成结果的定性分析（5.1 A Qualitative Analysis of SWE-Llama Generations）

为了更深入地理解任务特点以及模型生成补丁的质量，我们从“神谕”检索设定下挑选了 **11 份来自 SWE-Llama 和 Claude 2 的生成结果**进行人工剖析。本节将重点讨论其中一个来自 SWE-Llama 的典型案例以及我们的总体发现，其余 10 个案例的详细剖析见附录 F。

![图 6：格式化任务实例、模型预测补丁与测试框架日志示例](figures/fig6_case_study.png)

> **图 6（Figure 6）**：一份经格式化处理的任务实例（Model Input）、标准补丁（Gold Patch）、模型预测补丁（Generated Patch）以及测试框架运行日志（Generated Patch Test Results）的完整示例。在补丁图中，红色高亮表示删除的代码行，绿色高亮表示新增的代码行。

我们考察来自 Sphinx 文档生成器的任务实例 `sphinx-doc__sphinx-8713`（如图 6 所示）。该 Issue 报告称：当配置项 `napoleon.use_param` 设为 `True` 时，Sphinx 的 `napoleon` 扩展插件未能正确格式化文档关键字“Other Parameters”。此外，Issue 文本中不仅给出了疑似出错源代码的详细片段，还附带了复现该错误的代码示例以及软件包版本等辅助信息。在这个具体实例上，**模型未能解决该任务，未能通过部分被标准补丁修复的测试用例**。

在“神谕”检索设定下，模型输入由该 Issue 文本、任务指令、标准补丁所编辑文件的完整内容，以及一份期望输出的 diff 补丁格式示例组成，总输入包含 **1,558 行上下文（即 20,882 个 token）**。通过对比标准补丁与模型生成的补丁，我们发现了一个显而易见的错误：**尽管模型精准定位到了正确的文件 `sphinx/ext/napoleon/docstring.py` 第 684 行的正确函数 `_parse_other_parameters_section`，但它直接把函数改成了“永远假设 `napoleon.use_param` 为 `True`”的行为，而没有像标准补丁那样先检查配置开关再仿照 `_parse_parameters_section` 的逻辑分支处理**。在测试环节中，`test_parameters_with_class_reference` 专门在将 `napoleon_use_param` 设为 `False` 的配置下比对生成文档，从而立刻抓住了模型的这一逻辑漏洞（测试日志显示 `2 failed, 45 passed`）。

综合对比我们审阅的全部 11 个案例，我们总结出大模型在代码修复中的几项突出行为倾向：
1. **模型倾向于编写“原始/朴素”的原生 Python 代码，而不善于复用项目中已有的第三方库或代码库其他模块的工具函数**；
2. **模型的生成方式表现出一种“贪心（greedy）”的短视策略——只盯着把眼前字面问题勉强糊弄过去，几乎不顾及整个代码库的代码风格或内在逻辑约束（例如该用相对导入还是绝对导入）**；
3. 与之形成鲜明对比的是，**许多人类编写的标准补丁会在代码库更大范围内进行结构性优化——这些改动不仅解决了当前的 Issue，还能未雨绸缪地预防并化解未来可能出现的同类隐患**。

---

### 6 相关工作（6 Related Work）

**语言模型评估（Evaluation of LMs）。** 近期多项语言模型评估工作要么提出涵盖多个领域的“大杂烩”式任务集合（Hendrycks et al., 2021; Liang et al., 2022; Srivastava et al., 2023），要么转向网页环境，构建需要多步骤交互才能完成的评测任务（Yao et al., 2022; Zhou et al., 2023; Deng et al., 2023; Liu et al., 2023d）。然而，这种“大拼盘（potpourri）”式的评测架构存在若干缺陷。首先，其中每个子任务往往只狭隘地聚焦于某一项或少数几项孤立技能，导致单个任务通常过于简单，将模型局限在窄化的角色里，无法为模型提供充分施展通用能力或涌现新能力的舞台（Srivastava et al., 2023）。因此，模型在这类拼盘式基准上的得分往往难以转化为具有可操作性的深刻洞察——既看不透模型真实能力，也不知道该怎么改进（Schlangen, 2019; Martínez-Plumed et al., 2021; Bowman & Dahl, 2021）。**SWE-bench 有效弥补了这些短板**：我们的研究表明它极具挑战性，为改进语言模型提供了极其广阔的探索空间，而且能够随着时间推移轻松补充新实例，每一个新实例都蕴含着新颖、微妙且贴合工程实践的真实挑战。

**代码生成基准（Code Generation Benchmarks）。** 在“从自然语言描述合成代码”这一长期研究脉络中（Yu et al., 2018; Austin et al., 2021; Hendrycks et al., 2021; Li et al., 2022a; Zan et al., 2023），**HumanEval**（Chen et al., 2021）一直是当前公认的标准基准。过去一年里，后续基准尝试从多个维度扩展 HumanEval，包括拓展至多种编程语言（Cassano et al., 2022; Athiwaratkun et al., 2023; Orlanski et al., 2023）、改变编辑粒度与范围（Yu et al., 2023; Du et al., 2023）、设计相似但新颖的代码补全任务（Muennighoff et al., 2023），以及扩充测试用例强度（Liu et al., 2023a）。与此同时，另一些研究尝试引入新的编程交互范式（Yin et al., 2022; Yang et al., 2023），或针对特定工具库设计数据科学编程题（Lai et al., 2022; Zan et al., 2022）。**与那些为了图省事而将问题切分成孤立数据集并人为裁剪简化的基准不同，SWE-bench 的收集流程仅对原始源代码做极少量后处理，从而完整保留了远超封闭式代码补全的真实软件工程综合挑战——包括补丁生成、超长上下文推理、代码库目录导航，以及跨模块依赖关系的捕捉**。

**面向软件工程的机器学习（ML for Software Engineering）。** 为了克服传统程序分析技术难以大规模扩展且无法融合自然语言信息的局限，当前软件工程研究的一个重要方向是利用神经网络（包括语言模型）来自动化真实的软件开发流程（Maniatis et al., 2023; Zheng et al., 2023; Hou et al., 2023）。其应用场景涵盖自动生成提交信息（commit generation；Jung, 2021; Liu et al., 2023c）、PR 代码审查（Yang et al., 2016; Li et al., 2022b; Tufano et al., 2021）、缺陷定位（bug localization；Kim et al., 2019; Chakraborty et al., 2018）、软件测试（Kang et al., 2023; Xia et al., 2023; Wang et al., 2023）以及自动程序修复（automated program repair；Gupta et al., 2017; Allamanis et al., 2017; Monperrus, 2018; Jiang et al., 2018; Goues et al., 2019; Gao et al., 2022; Dinh et al., 2023; Motwani & Brun, 2023）。与 SWE-bench 最直接相关的工作，是将语言模型应用于自动程序修复（Xia & Zhang, 2022; Xia & Zhang, 2023; Fan et al., 2023; Sobania et al., 2023）以及基于提交历史引导代码编辑（Chakraborty & Ray, 2021; Zhang et al., 2022; Fakhoury et al., 2023）。然而，**现有的缺陷修复数据集（如 Defects4J，Just et al., 2014；ManySStuBs4J，Karampatsis & Sutton, 2019）均未能提供像 SWE-bench 这样庞大的代码库上下文规模**。此外，SWE-bench 可以轻松扩展到更多编程语言与代码仓库，为研究者探索如何为语言模型配备软件工程工具与实践能力，提供了一个远比以往更真实、更具挑战性的竞技舞台。

---

### 7 讨论（7 Discussion）

**局限性与未来方向（Limitations and future directions）。** 首先，**目前 SWE-bench 中的所有任务实例均采用 Python 语言编写**；我们希望未来能将这套任务收集流程拓展到更多编程语言与软件领域。其次，**本文中的实验旨在为这一任务建立最简单、最直接的基线系统**；我们无意将后续方法局限在本文这种单轮检索+补丁生成的模式中，而是积极鼓励未来研究探索多元化路线（例如**基于智能体（agent-based）的方法**以及**工具增强型语言模型（tool-augmented LMs）**）。

最后，**尽管本研究采用基于执行的代码测试来评估模型，但仅依赖测试通过并不足以完全保证模型生成结果的可靠性**——正如我们在定性分析中所见，语言模型自动生成的代码在全面性、执行效率以及可读性方面，往往仍然逊色于人类工程师编写的解决方案。

**结论（Conclusion）。** 真实世界软件开发流程的复杂性远远超出了简单的代码补全。通过直接取材于开源社区的协作开发流水线，**SWE-bench 构建了一面忠实映射真实编程环境的镜子**。这一高度贴近现实的评测环境能够激发富有创造力的技术方案，并让这些进展具备直接落地于开源软件开发的实用价值。我们衷心希望，SWE-bench 以及本文发布的训练集与开源模型，能够成为宝贵的社区资产，助力推动语言模型向着更实用、更智能、更自主的方向不断演进。

---

### 8 伦理声明（8 Ethics Statement）

SWE-bench 的全部数据均采集自公开代码仓库，且所有仓库的开源许可证均允许在遵守相应条款的前提下使用其软件代码，我们的各项贡献完全符合这些许可协议（各仓库许可证详情见附录表 12）。在数据收集和模型评估全过程中，我们不收集任何关于 GitHub 用户的个人信息，SWE-bench 任务实例所使用的全部内容均未超出 GitHub 公开 API 与公开网页所提供的范围。本研究不涉及任何人类受试者参与：无论是数据收集、评估流程还是实验环节，我们均未进行众包，也未雇佣任何人工标注员。SWE-bench 基于仓库流行度（下载量）筛选 GitHub 仓库的标准，在显式与隐式层面均不依赖任何歧视性或带偏见的启发式规则。在数据集发布方面，我们计划全面开源 SWE-bench 任务实例、数据收集与评估基础设施、全部实验结果、用于微调 SWE-Llama 的训练数据，以及 SWE-Llama 的模型权重。遵循学界最佳实践先例，我们还将提供详尽文档说明各组件及其使用方法，并建立便捷的反馈渠道以便持续改进 SWE-bench。本研究不会产生任何直接有害的结论；我们在附录 E 中简要探讨了使用 SWE-bench 可能带来的潜在社会影响。

---

### 9 可复现性声明（9 Reproducibility Statement）

在本次论文投稿中，我们已将全部源代码打包为经过妥善匿名化处理的压缩文件一并上传。我们对代码库进行了清晰分目录组织，使各目录分别对应论文中的不同核心贡献（即数据集收集、评估流程、开源模型推理、SWE-Llama 训练等）。源代码中包含详尽的行内注释文档，阐明代码库各模块的用途与调用方式。此外，我们还完整附带了全部 2,294 个 SWE-bench 任务实例，包含正文所述的所有组成要素。除源代码内置文档外，我们在附录 A.2 与附录 A.4 中还提供了数据收集流水线和评估流程的详尽技术细节，对正文第 2 节的内容作出全面补充。这些章节完整覆盖了代码实现逻辑，十分有助于理解源码。下一步，正如伦理声明中所述，我们计划正式以开源仓库形式向公众发布 SWE-bench，并附带完整文档介绍基准详情、代码架构和使用指南。SWE-bench 的核心组件之一正是其数据收集框架，该框架也将同步开源。得益于正文所述的易维护架构设计，我们相信并期待 SWE-bench 具备极高的可复现性。

---

### 10 致谢（10 Acknowledgements）

我们衷心感谢 Danqi Chen、Tri Dao、Zexuan Zhong、Tianyu Gao、Will Merrill、Mengzhou Xia、Dan Friedman、Adithya Bhaskar、Austin Watkins、Aatmik Gupta 和 Richard Zhu 提供的宝贵反馈与建议。本研究获美国国家科学基金会（National Science Foundation，资助编号 Grant No. 2239363）以及甲骨文协作研究奖（Oracle Collaborative Research award）的支持。本材料中所表达的任何观点、发现、结论或建议均属作者本人立场，不代表美国国家科学基金会的官方观点。

---

### 参考文献（References）

> *注：为严格忠实原文并便于学术检索，以下完整保留官方正式会议版中的全部 69 篇参考文献条目。*

1. Miltiadis Allamanis, Marc Brockschmidt, and Mahmoud Khademi. Learning to represent programs with graphs. *arXiv preprint arXiv:1711.00740*, 2017.
2. Ben Athiwaratkun, Sanjay Krishna Gouda, Zijian Wang, Xiaopeng Li, and Yuchen Tian et al. Multi-lingual evaluation of code generation models, 2023.
3. Jacob Austin, Augustus Odena, Maxwell Nye, Maarten Bosma, Henryk Michalewski, David Dohan, Ellen Jiang, Carrie Cai, Michael Terry, Quoc Le, and Charles Sutton. Program synthesis with large language models, 2021.
4. Samuel R. Bowman and George E. Dahl. What will it take to fix benchmarking in natural language understanding?, 2021.
5. Federico Cassano, John Gouwar, Daniel Nguyen, Sydney Nguyen, Luna Phipps-Costin, Donald Pinckney, Ming-Ho Yee, Yangtian Zi, Carolyn Jane Anderson, Molly Q Feldman, Arjun Guha, Michael Greenberg, and Abhinav Jangda. Multipl-e: A scalable and extensible approach to benchmarking neural code generation, 2022.
6. Saikat Chakraborty and Baishakhi Ray. On multi-modal learning of editing source code, 2021.
7. Saikat Chakraborty, Yujian Li, Matt Irvine, Ripon Saha, and Baishakhi Ray. Entropy guided spectrum based bug localization using statistical language model. *arXiv preprint arXiv:1802.06947*, 2018.
8. Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde de Oliveira Pinto, and Jared Kaplan et al. Evaluating large language models trained on code, 2021.
9. Tri Dao, Dan Fu, Stefano Ermon, Atri Rudra, and Christopher Ré. Flashattention: Fast and memory-efficient exact attention with io-awareness. *Advances in Neural Information Processing Systems*, 35:16344–16359, 2022.
10. Xiang Deng, Yu Gu, Boyuan Zheng, Shijie Chen, Samuel Stevens, Boshi Wang, Huan Sun, and Yu Su. Mind2web: Towards a generalist agent for the web, 2023.
11. Tuan Dinh, Jinman Zhao, Samson Tan, Renato Negrinho, Leonard Lausen, Sheng Zha, and George Karypis. Large language models of code fail at completing code with potential bugs. *arXiv preprint arXiv:2306.03438*, 2023.
12. Xueying Du, Mingwei Liu, Kaixin Wang, Hanlin Wang, Junwei Liu, Yixuan Chen, Jiayi Feng, Chaofeng Sha, Xin Peng, and Yiling Lou. Classeval: A manually-crafted benchmark for evaluating llms on class-level code generation, 2023.
13. Sarah Fakhoury, Saikat Chakraborty, Madan Musuvathi, and Shuvendu K. Lahiri. Towards generating functionally correct code edits from natural language issue descriptions, 2023.
14. Zhiyu Fan, Xiang Gao, Martin Mirchev, Abhik Roychoudhury, and Shin Hwei Tan. Automated repair of programs from large language models, 2023.
15. Daniel Fried, Armen Aghajanyan, Jessy Lin, Sida Wang, Eric Wallace, Freda Shi, Ruiqi Zhong, Wen-tau Yih, Luke Zettlemoyer, and Mike Lewis. Incoder: A generative model for code infilling and synthesis, 2023.
16. Xiang Gao, Yannic Noller, and Abhik Roychoudhury. Program repair, 2022.
17. Claire Le Goues, Michael Pradel, and Abhik Roychoudhury. Automated program repair. *Communications of the ACM*, 62(12):56–65, 2019.
18. David Gros, Prem Devanbu, and Zhou Yu. Ai safety subproblems for software engineering researchers, 2023.
19. Rahul Gupta, Soham Pal, Aditya Kanade, and Shirish Shevade. Deepfix: Fixing common c language errors by deep learning. In *Proceedings of the AAAI Conference on Artificial Intelligence*, volume 31, 2017.
20. Maurice H. Halstead. *Elements of Software Science (Operating and programming systems series)*. Elsevier Science Inc., USA, 1977. ISBN 0444002057.
21. Dan Hendrycks, Steven Basart, Saurav Kadavath, Mantas Mazeika, Akul Arora, Ethan Guo, Collin Burns, Samir Puranik, Horace He, Dawn Song, and Jacob Steinhardt. Measuring coding challenge competence with apps, 2021.
22. Xinyi Hou, Yanjie Zhao, Yue Liu, Zhou Yang, Kailong Wang, Li Li, Xiapu Luo, David Lo, John Grundy, and Haoyu Wang. Large language models for software engineering: A systematic literature review, 2023.
23. Edward J Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. LoRA: Low-rank adaptation of large language models. In *International Conference on Learning Representations*, 2022.
24. Sam Ade Jacobs, Masahiro Tanaka, Chengming Zhang, Minjia Zhang, Leon Song, Samyam Rajbhandari, and Yuxiong He. Deepspeed ulysses: System optimizations for enabling training of extreme long sequence transformer models, 2023.
25. Jiajun Jiang, Yingfei Xiong, Hongyu Zhang, Qing Gao, and Xiangqun Chen. Shaping program repair space with existing patches and similar code. In *Proceedings of the 27th ACM SIGSOFT International Symposium on Software Testing and Analysis*, pp. 298–309, 2018.
26. Tae-Hwan Jung. Commitbert: Commit message generation using pre-trained programming language model, 2021.
27. René Just, Darioush Jalali, and Michael D. Ernst. Defects4J: A Database of existing faults to enable controlled testing studies for Java programs. In *ISSTA 2014, Proceedings of the 2014 International Symposium on Software Testing and Analysis*, pp. 437–440, San Jose, CA, USA, July 2014. Tool demo.
28. Sungmin Kang, Juyeon Yoon, and Shin Yoo. Large language models are few-shot testers: Exploring llm-based general bug reproduction, 2023.
29. Rafael-Michael Karampatsis and Charles Sutton. How often do single-statement bugs occur? the manysstubs4j dataset. *2020 IEEE/ACM 17th International Conference on Mining Software Repositories (MSR)*, pp. 573–577, 2019.
30. Douwe Kiela, Max Bartolo, Yixin Nie, Divyansh Kaushik, Atticus Geiger, and Zhengxuan Wu et al. Dynabench: Rethinking benchmarking in nlp, 2021.
31. Yunho Kim, Seokhyeon Mun, Shin Yoo, and Moonzoo Kim. Precise learn-to-rank fault localization using dynamic and static features of target programs. *ACM Transactions on Software Engineering and Methodology (TOSEM)*, 28(4):1–34, 2019.
32. Yuhang Lai, Chengxi Li, Yiming Wang, Tianyi Zhang, Ruiqi Zhong, Luke Zettlemoyer, Scott Wen-tau Yih, Daniel Fried, Sida Wang, and Tao Yu. Ds-1000: A natural and reliable benchmark for data science code generation, 2022.
33. Yujia Li, David Choi, Junyoung Chung, Nate Kushman, Julian Schrittwieser, and Rémi Leblond et al. Competition-level code generation with AlphaCode. *Science*, 378(6624):1092–1097, Dec 2022a.
34. Zhiyu Li, Shuai Lu, Daya Guo, Nan Duan, Shailesh Jannu, Grant Jenks, Deep Majumder, Jared Green, Alexey Svyatkovskiy, Shengyu Fu, and Neel Sundaresan. Automating code review activities by large-scale pre-training, 2022b.
35. Percy Liang, Rishi Bommasani, Tony Lee, Dimitris Tsipras, Dilara Soylu, and Michihiro Yasunaga et al. Holistic evaluation of language models, 2022.
36. Jiawei Liu, Chunqiu Steven Xia, Yuyao Wang, and Lingming Zhang. Is your code generated by chatgpt really correct? rigorous evaluation of large language models for code generation. *arXiv preprint arXiv:2305.01210*, 2023a.
37. Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, and Percy Liang. Lost in the middle: How language models use long contexts, 2023b. arXiv:2307.03172.
38. Shangqing Liu, Yanzhou Li, Xiaofei Xie, and Yang Liu. Commitbart: A large pre-trained model for github commits, 2023c.
39. Xiao Liu, Hao Yu, Hanchen Zhang, Yifan Xu, Xuanyu Lei, and Hanyu Lai et al. Agentbench: Evaluating llms as agents, 2023d.
40. Shuai Lu, Daya Guo, Shuo Ren, Junjie Huang, Alexey Svyatkovskiy, and Ambrosio Blanco et al. Codexglue: A machine learning benchmark dataset for code understanding and generation. *CoRR*, abs/2102.04664, 2021.
41. Petros Maniatis, Daniel Tarlow, and Google DeepMind. Large sequence models for software development activities, 2023.
42. Fernando Martínez-Plumed, Pablo Barredo, Seán Ó hÉigeartaigh, and José Hernández-Orallo. Research community dynamics behind popular ai benchmarks. *Nature Machine Intelligence*, 3:581–589, 2021.
43. Thomas J. McCabe. A complexity measure. *IEEE Transactions on Software Engineering*, SE-2(4):308–320, 1976.
44. Martin Monperrus. Automatic software repair. *ACM Computing Surveys*, 51(1):1–24, Jan 2018.
45. Manish Motwani and Yuriy Brun. Better automatic program repair by using bug reports and tests together, 2023.
46. Niklas Muennighoff, Qian Liu, Armel Zebaze, Qinkai Zheng, Binyuan Hui, Terry Yue Zhuo, Swayam Singh, Xiangru Tang, Leandro von Werra, and Shayne Longpre. Octopack: Instruction tuning code large language models, 2023.
47. Gabriel Orlanski, Kefan Xiao, Xavier Garcia, Jeffrey Hui, Joshua Howland, Jonathan Malmaud, Jacob Austin, Rishabh Singh, and Michele Catasta. Measuring the impact of programming language distribution, 2023.
48. Simon Ott, Adriano Barbosa-Silva, Kathrin Blagec, Janina Brauner, and Matthias Samwald. Mapping global dynamics of benchmark creation and saturation in artificial intelligence. *Nature Communications*, 13, 2022.
49. Stephen Robertson, Hugo Zaragoza, et al. The probabilistic relevance framework: Bm25 and beyond. *Foundations and Trends® in Information Retrieval*, 3(4):333–389, 2009.
50. Baptiste Rozière, Jonas Gehring, Fabian Gloeckle, Sten Sootla, Itai Gat, and Xiaoqing Ellen Tan et al. Code llama: Open foundation models for code, 2023.
51. David Schlangen. Language tasks and language games: On methodology in current natural language processing research, 2019.
52. Dominik Sobania, Martin Briesch, Carol Hanna, and Justyna Petke. An analysis of the automatic bug fixing performance of chatgpt, 2023.
53. Aarohi Srivastava, Abhinav Rastogi, Abhishek Rao, and Abu Awal Md Shoeb et al. Beyond the imitation game: Quantifying and extrapolating the capabilities of language models, 2023.
54. Rosalia Tufano, Luca Pascarella, Michele Tufano, Denys Poshyvanyk, and Gabriele Bavota. Towards automating code review activities, 2021.
55. Junjie Wang, Yuchao Huang, Chunyang Chen, Zhe Liu, Song Wang, and Qing Wang. Software testing with large language model: Survey, landscape, and vision, 2023.
56. Chunqiu Steven Xia and Lingming Zhang. Less training, more repairing please: revisiting automated program repair via zero-shot learning. In *Proceedings of the 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering*, pp. 959–971, 2022.
57. Chunqiu Steven Xia and Lingming Zhang. Conversational automated program repair, 2023.
58. Chunqiu Steven Xia, Matteo Paltenghi, Jia Le Tian, Michael Pradel, and Lingming Zhang. Universal fuzzing via large language models. *arXiv preprint arXiv:2308.04748*, 2023.
59. John Yang, Akshara Prabhakar, Karthik Narasimhan, and Shunyu Yao. Intercode: Standardizing and benchmarking interactive coding with execution feedback, 2023.
60. Xin Yang, Raula Gaikovina Kula, Norihiro Yoshida, and Hajimu Iida. Mining the modern code review repositories: A dataset of people, process and product. In *Proceedings of the 13th International Conference on Mining Software Repositories*, pp. 460–463, 2016.
61. Shunyu Yao, Howard Chen, John Yang, and Karthik Narasimhan. Webshop: Towards scalable real-world web interaction with grounded language agents, 2022.
62. Pengcheng Yin, Wen-Ding Li, Kefan Xiao, Abhishek Rao, Yeming Wen, Kensen Shi, Joshua Howland, Paige Bailey, Michele Catasta, Henryk Michalewski, Alex Polozov, and Charles Sutton. Natural language to code generation in interactive data science notebooks, 2022.
63. Hao Yu, Bo Shen, Dezhi Ran, Jiaxin Zhang, Qi Zhang, Yuchi Ma, Guangtai Liang, Ying Li, Tao Xie, and Qianxiang Wang. Codereval: A benchmark of pragmatic code generation with generative pre-trained models, 2023.
64. Tao Yu, Rui Zhang, Kai Yang, Michihiro Yasunaga, Dongxu Wang, Zifan Li, James Ma, Irene Li, Qingning Yao, Shanelle Roman, Zilin Zhang, and Dragomir Radev. Spider: A large-scale human-labeled dataset for complex and cross-domain semantic parsing and text-to-SQL task. In *Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing*, pp. 3911–3921, Brussels, Belgium, October–November 2018. Association for Computational Linguistics.
65. Daoguang Zan, Bei Chen, Dejian Yang, Zeqi Lin, Minsu Kim, Bei Guan, Yongji Wang, Weizhu Chen, and Jian-Guang Lou. Cert: Continual pre-training on sketches for library-oriented code generation, 2022.
66. Daoguang Zan, Bei Chen, Fengji Zhang, Dianjie Lu, Bingchao Wu, Bei Guan, Yongji Wang, and Jian-Guang Lou. Large language models meet nl2code: A survey, 2023.
67. Jiyang Zhang, Sheena Panthaplackel, Pengyu Nie, Junyi Jessy Li, and Milos Gligoric. Coditt5: Pretraining for source code and natural language editing, 2022.
68. Zibin Zheng, Kaiwen Ning, Jiachi Chen, Yanlin Wang, Wenqing Chen, Lianghong Guo, and Weicheng Wang. Towards an understanding of large language models in software engineering tasks. *arXiv preprint arXiv:2308.11396*, 2023.
69. Shuyan Zhou, Frank F. Xu, Hao Zhu, Xuhui Zhou, Robert Lo, Abishek Sridhar, Xianyi Cheng, Yonatan Bisk, Daniel Fried, Uri Alon, and Graham Neubig. Webarena: A realistic web environment for building autonomous agents, 2023.

---
### 附录（Appendix）

在附录中，我们将就数据集构建流程、评估流水线以及 SWE-bench 基准的各项统计特征提供更为详尽的技术细节。

---

### A 基准细节（A Benchmark Details）

本节对正文第 2 节作出补充，以更深入的技术视角和更细粒度的方式总结数据收集、基于执行的验证以及评估流程，并对任务实例的特征进行更全面的刻画。

#### A.1 总体概述（A.1 High Level Overview）

**Pull Request 抓取（Pull request scraping）。** 我们从 2023 年 8 月下载量排名前 **5,000** 的 PyPI 第三方软件库榜单[^1]中选取前 **100 个软件包**，定位每个软件包对应的开源 GitHub 代码仓库，核查其开源许可证是否允许自由软件使用，随后通过 GitHub 开发者 API（应用程序编程接口）收集这些仓库中的全部 PR。我们之所以选择从高流量热门仓库中取材，是因为广泛的使用量通常意味着仓库拥有完善的文档、规范的开源协作指南以及能够正常运行且格式良好的代码。

[^1]: 榜单来源：[https://hugovk.github.io/top-pypi-packages/](https://hugovk.github.io/top-pypi-packages/)。

**任务实例构建（Task instance construction）。** 我们从同时满足以下 **三个条件** 的 PR 中构建候选任务实例：
1. **PR 的状态必须为已合并（Merged）**。`Merged` 状态表明该 PR 所包含的代码改动已被项目维护者审核接受并并入主代码仓库；
2. **该 PR 解决了仓库中的一个或多个 Issue**。遵循 GitHub 的标准定义，Issue 是用于跟踪软件项目中的漏洞（Bug）、功能增强或一般研发目标的电子工单。我们会扫描 PR 的标题、正文以及提交信息（commit messages），查找其中显式关联的 Issue（例如 `fixes #24`）；
3. **该 PR 必须引入一个或多个新测试**。当某个 PR 的代码改动编辑了路径中包含测试相关关键词（如 `test`、`testing`）的文件时，即判定其引入了新测试。

满足上述标准的 PR 随后会被转化为候选任务实例（示例如图 7 所示）。其中，**代码库 $C$** 由仓库的 `owner/name` 标识以及该 PR 的 `base_commit`（基础提交）共同确定。基于这两项信息还原出真实的代码库非常直接：我们为原始 GitHub 仓库创建了镜像仓库（mirror repository）【通俗理解：对原始 GitHub 仓库做一份包含全部历史提交、分支与标签的完整备份副本，防止原仓库日后改写历史导致题目失效】，每个镜像以 `owner__name` 唯一命名；只需克隆（clone）对应仓库的镜像并检出（checkout）其 `base_commit`，即可准确还原出应用该 PR 之前的原始代码库 $C$。**问题描述 $P$** 汇总了所有关联 Issue 的标题与正文，并附带了在该 PR 首次提交时间戳之前发表的所有后续评论，**以避免提前泄露解决方案的细节**。该 PR 的代码改动则被拆分为 **测试补丁（test patch）** 和 **标准补丁（gold patch）$\delta$**；**测试集合 $T$** 包含测试补丁所修改文件中的所有测试。如图 7 所示，$T$ 与 $\delta$ 均以 `.patch` 文件格式存储。关于 PR 解析与语义数据提取的更多细节见附录 A.2。

![图 7：SWE-bench 任务实例示例](figures/fig7_example_task.png)

> **图 7（Figure 7）**：SWE-bench 任务实例示例。问题描述 $P$ 汇总了与该 PR 关联的 Issue 内容；代码库 $C$ 对应特定仓库及其基础提交（base commit）；测试 $T$ 与解决方案 $D$（正文记作 $\delta$）均提取自原始 PR 的代码改动。为便于阅读，图示内容经过排版美化。

**基于执行的验证（Execution-based validation）。** 我们通过真实代码执行来验证每个候选任务实例的可用性。针对每一个候选实例，我们首先定义一个 **虚拟环境（virtual environment）**【通俗理解：电脑中相互隔离的“独立运行小房间”，每个房间可以单独安装指定版本的 Python 与依赖库而不互相冲突】作为执行上下文，在未打任何补丁之前安装原始代码库 $C$，随后分别在应用解决方案 $\delta$ **之前** 和 **之后** 各运行一次测试集合 $T$。**只要验证流程中任意一步报错失败，该候选实例就会被移出最终数据集**。此外，为确保解决方案 $\delta$ 并非毫无意义的空改动，我们会比对打补丁前后的验证日志，核查 $T$ 中是否存在至少一项状态从 **fail（失败）变为 pass（通过）** 的测试。最后，**我们还会剔除那些测试代码直接调用了解决方案 $\delta$ 中全新创建的函数或类的任务实例**——因为给新函数或新类起名字通常带有很强的随意性，且一般不会在问题描述里写死具体命名，要求模型恰好猜中一模一样的新名字，即便是人类资深开发者也几乎不可能完成。关于执行上下文、代码库安装、从日志中判定测试状态等更多细节，请参阅附录 A.3。

**持续更新能力（Continuous Updates）。** SWE-bench 的收集流程可轻松扩展到任意开源代码仓库，从而以极低的维护成本拓展至新的编程语言和代码领域。这一设计还赋予了 SWE-bench 出色的 **时间鲁棒性（temporal robustness）**：随着未来不断发布基于更新源代码训练的新语言模型，SWE-bench 只需继续抓取创建于新模型训练截止日期之后的 PR，即可源源不断地生成零泄露的新评测实例。

#### A.2 构建流程（A.2 Construction Process）

本节进一步说明如何将一个原始 Pull Request 对象转化为候选任务实例。从宏观上看，这一转化旨在齐备正文第 2 节介绍的四大核心组件：代码库 $C$、问题描述 $P$、单元测试 $T$ 以及解决方案 $\delta$。为此，每个 SWE-bench 任务实例均由表 9 所列的字段构成，这些字段共同对应上述四大模块。

**表 9（Table 9）**：SWE-bench 任务实例对象各字段说明。关于每个字段的采集细节，请参阅附录 A.2 正文。

| 字段名（Field） | 类型与说明（Description） |
| :--- | :--- |
| `base_commit` | `(str)` 原始 PR 所基于的基础提交 ID（commit ID） |
| `created_at` | `(date)` 该 PR 首次创建（而非合并）时的日期时间对象 |
| `hints_text` | `(str)` 关于如何解决该问题的自然语言提示建议 |
| `instance_id` | `(str)` 由 `repo` 和 `pull_number` 拼接而成的唯一标识符 |
| `issue_numbers` | `(list)` 该原始 Pull Request 所解决的 Issue 编号列表 |
| `patch` | `(str)` `.patch` 格式的字符串，代表从原始 PR 代码改动中提取的参考解决方案（标准补丁） |
| `problem_statement` | `(str)` 描述期望对代码库所做更改的自然语言文本 |
| `pull_number` | `(int)` 原始 Pull Request 的编号 |
| `test_patch` | `(str)` `.patch` 格式的字符串，包含从原始 PR 代码改动中提取的、对模型不可见的评估测试代码 |
| `version` | `(str)` 该 PR 创建时所属的仓库发布版本号（相对于 `repo`） |
| `repo` | `(str)` 该任务实例所属的源代码仓库 |
| `FAIL_TO_PASS` | `(list)` 状态由 *fail* 变为 *pass* 的测试名称列表 |
| `PASS_TO_PASS` | `(list)` 状态保持由 *pass* 到 *pass* 的测试名称列表 |
| `env_install_commit` | `(str)` 用于安装运行该任务实例所需依赖项的基础提交 ID |

**问题描述（Problem Statement）。** 每个任务实例的问题描述 $P$ 直接存储在 `problem_statement` 字段中。它汇总了所有关联 Issue 的首条内容，以及附加在这些 Issue 之下且发表时间早于该 PR 首次提交日期的所有评论。我们通过扫描 PR 的标题、正文与提交信息来挖掘关联 Issue：先将这几部分文本拼接起来，去除其中的 Markdown 格式注释，再在剩余文本中搜索指向 Issue 编号的引用（即 `#` 号后跟数字），并核对紧邻编号之前的词汇是否属于表示“解决该 Issue”的关键词集合（如 `closes`、`fixes`、`resolves`）。识别出的 Issue 编号会记入 `issue_numbers` 字段，随后程序会逐一发起网络请求抓取每条 Issue 的详细内容。构建 `problem_statement` 时，程序先将单条 Issue 的标题与正文合并；若涉及多条 Issue，再依次拼接。同样在这一阶段，程序还会从 PR 的评论区提取发表于首次提交之前的评论，构成 `hints_text` 字段。这一设计的直觉在于：此类早期 PR 评论往往包含项目维护者给原始人类开发者的自然语言指导或伪代码建议。**本文汇报的所有实验均未使用 `hints_text` 字段**，但我们相信这些信息对未来的交互式研究或辅助解题探索会很有价值。

**代码库（Codebase）。** 我们 **并不** 为每个任务实例单独以纯文本形式存储庞大的代码库 $C$，而是在任务实例中通过 `repo` 与 `base_commit` 字段指向对应的代码库状态，这两个字段均直接来自原始 PR 数据。为了确保通过这两个字段还原代码库 $C$ 的过程高度可复现且稳定可靠，我们为原始仓库创建了镜像仓库[^2]。构成评测集与微调训练集的所有仓库镜像均已收集并开源在 SWE-bench 的 GitHub 组织账号下。之所以选择建立镜像，是因为原始开源仓库的提交与编辑历史可能会在不受作者控制的情况下被改写，进而导致相关 `base_commit` 损坏或丢失、令任务实例失效。此外，我们创建的是完整镜像而非仅克隆保存仓库的最新版本，**因为镜像会原样保留原始的提交哈希（commit hashes）、完整历史记录、全部分支和标签，忠实还原原仓库的全部技术细节**（同时镜像不会复制原仓库的星标数、关注者、Issue 或 Pull Request）。

[^2]: 使用 GitHub 创建镜像仓库的官方文档：[Duplicating a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)。

我们在采集完任务实例后的同一天内即完成对应仓库镜像的创建。镜像沿用原仓库的 `owner/name` 名称，只是为了符合 GitHub 仓库命名规范，将 `/` 替换为 `__`。依托这套基础设施，获取任意任务实例的代码库非常简单：首先依据 `repo` 字段从 SWE-bench 组织克隆对应的镜像；接着在本地镜像副本中检出（checkout）`base_commit`，即可将仓库精准重置为代码库 $C$。当需要切换到同一仓库的下一个任务实例时，直接利用 `git` 版本控制工具自动清除当前实例留下的所有修改，再检出下一个实例的 `base_commit` 即可。

**解决方案补丁与测试补丁（Solution, Test Patches）。** 解决方案 $\delta$ 与测试 $T$ 均提取自 PR 的文件变更数据（即 `diff`）。如第 2.1 节所述，原始 `diff` 以及拆分后的 $\delta$ 与 $T$ 均以 `.patch` 文件格式表示——这是一种能够高效指定按行文本文件变换规则的标准格式。一般而言，一个 `.patch` 文件由若干 **块（block）** 构成，每个块包含一个文件头（header）和一个或多个 **改动片段（hunk）**，整体对应单个文件的改动。文件头记录目标文件路径及行号元数据，而具体代码改动则以 `+`（新增行）和 `-`（删除行）前缀表示。为了构造测试 $T$，我们首先识别补丁中的每一个独立块，挑出文件路径中包含测试相关关键词（如 `tests`、`testing`）的块并合并为测试补丁 $T$；剩余的块则合并构成解决方案 $\delta$。为验证该拆分脚本的健壮性，我们会将拆分后的 $T$ 与 $\delta$ 同时应用到对应代码库 $C$ 上并运行测试，核查其结果能否精确复现原始 PR 完整 `diff` 的行为。最终，解决方案 $\delta$ 存入 `patch` 字段，测试 $T$ 存入 `test_patch` 字段。

**其余字段（Remaining Fields）。** `created_at` 字段记录原始 PR 创建的时间戳，我们保留该字段用于开展模型性能的时间维度分析。`version` 字段是一个字符串，表示该 PR 发布时所对应的目标 `repo` 发布版本号。根据不同仓库的可获取性与工程代价，我们通过三种方式确定 `version` 字段：直接从源代码中读取版本号、在本地构建仓库并调用命令将版本号打印至标准输出，或者将 `created_at` 与仓库官网上的版本发布时间线进行比对。我们将为每个仓库的每一个 `version` 分别配置独立的可执行环境，具体细节见附录 A.3。

#### A.3 基于执行的验证（A.3 Execution-Based Validation）

在筛选出符合前述属性标准的 PR 并转化为候选任务实例后，下一步是通过实际执行来验证每个实例的可用性。该过程分为三个步骤：首先，为每个仓库的各个发布版本创建可执行环境；其次，检验解决方案 $\delta$ 与测试 $T$ 能否在代码库 $C$ 上顺利应用、安装并运行；最后，审查每个任务实例的执行日志，核实其满足一系列特定属性，确保任务既可用又对模型评测公平。

**可执行上下文（Executable Contexts）。** 在反复权衡虚拟环境定义粒度的不同方案后，我们最终选择 **按仓库发布版本（per release version）** 创建可执行上下文。如果为每一条任务实例单独配置环境，虽然最能确保端到端安装成功，却需要付出极其繁重的人工手工配置代价；反之，如果整个仓库只用最新版本配一套统一环境，粒度又过于粗糙，往往无法兼容历史老版本的依赖要求。我们发现，**发布版本号恰好是捕捉同一批任务实例依赖需求的最佳代理，在安装成功率与人工配置成本之间取得了理想平衡**。我们通过检查每个版本中 **最新** 那条任务实例的代码库来手工搭建对应的可执行环境：查阅仓库的 `README` 和 `CONTRIBUTING` 指南及源码，确定所需的 Python 版本、核心依赖库以及安装命令。

**验证引擎（Validation Engine）。** 验证引擎的作用是检验候选任务实例是否合格：具体而言，先确认解决方案 $\delta$ 与测试 $T$ 能顺利应用到代码库 $C$，再确认代码库能在对应的虚拟环境中正确安装并运行。我们按仓库逐一执行验证，对每个仓库的候选任务实例集合按如下步骤操作：

1. 依据每个 `version` 下最新的任务实例，将可执行上下文创建为对应的 `conda` 虚拟环境；
2. 按 `version` 对任务实例进行分组；
3. 遍历每个任务实例分组，在对应的 `conda` 环境中对组内每条任务实例依次执行以下步骤：
   - (a) 清除所有文件改动，检出该任务实例的 `base_commit`，将仓库重置为代码库 $C$；
   - (b) 运行安装命令以完成代码库 $C$ 的实例化安装；
   - (c) 将测试补丁 $T$ 应用到代码库 $C$；
   - (d) 运行根据测试补丁 $T$ 确定的测试脚本，生成打解决方案补丁前的测试结果日志 $log_{pre}$；
   - (e) 将解决方案补丁 $\delta$ 应用到已含测试 $T$ 的代码库 $C$ 上；
   - (f) 再次运行步骤 (d) 中的同一测试脚本，生成打解决方案补丁后的测试结果日志 $log_{post}$。

上述测试命令由该仓库使用的测试框架（如 `pytest`、`tox`）加上测试补丁 $T$ 所涉及的文件路径拼接而成，会自动运行这些测试文件中定义的全部测试用例。**如果步骤 (a) 到 (f) 中任意一步失败，该候选任务实例就会被直接淘汰**。尽管各仓库比例略有差异，总体来看，这一步大约会淘汰掉一半的候选任务实例。

**表 10（Table 10）**：在构建与执行验证各个阶段完成后，各仓库保留下来的候选任务实例数量统计。

| 仓库（Repo） | 抓取 PR 总数（Total PRs Crawled） | 属性筛选与转化后（Post-Conversion） | 执行验证后最终保留（Post-Validation / Final） |
| :--- | ---: | ---: | ---: |
| `astropy` | 9,469 | 1,016 | 95 |
| `django` | 16,914 | 2,880 | 850 |
| `flask` | 2,434 | 107 | 11 |
| `matplotlib` | 16,545 | 1,057 | 184 |
| `pylint` | 3,848 | 787 | 57 |
| `pytest` | 5,147 | 750 | 119 |
| `requests` | 2,344 | 84 | 44 |
| `scikit-learn` | 15,159 | 1,169 | 229 |
| `seaborn` | 1,004 | 203 | 22 |
| `sphinx` | 4,931 | 645 | 187 |
| `sympy` | 11,928 | 1,897 | 386 |
| `xarray` | 3,416 | 812 | 110 |
| **总计（Total）** | **93,139** | **11,407** | **2,294** |

**审查验证日志（Examining Validation Logs）。** 最后一步同样至关重要：我们需要检查验证引擎生成的 $log_{pre}$ 和 $log_{post}$ 日志是否满足特定条件。首先，为了防止“测试强行要求模型猜出任意新起的名字”这一不公平现象，我们检查 $log_{pre}$ 中是否出现了 `ImportError` 或 `AttributeError`——这类报错往往意味着测试引用了补丁中新定义的依赖名称，几乎无法靠问题描述合理猜出。因此，**凡是 $log_{pre}$ 中出现上述两类错误的任务实例一律剔除**。其次，我们对比前后两次测试结果以确认任务是非平凡的——即至少有一项测试在应用解决方案 $\delta$ 之前状态为 `fail`，应用之后变为 `pass`。为此，我们为各仓库编写了专用日志解析器，将 $log_{pre}$ 和 $log_{post}$ 转化为从单个测试 $t_i \in T$ 到状态 $s \in [\textit{fail}, \textit{pass}]$ 的映射表；随后检查是否存在至少一个 $t_i$ 其状态由 `fail` 转为 `pass`。若不存在，则同样剔除该实例。

只有同时满足上述两项标准的任务实例，才会被正式纳入最终评估数据集。表 10 汇总了构建与基于执行的验证全流程中各阶段淘汰与保留的实例数量。最终定稿的全部任务实例均保存为单个开源 `.json` 文件供公开下载。

除了任务实例本身，我们还配套生成了一个存放“真实基准测试结果（ground truth test results）”的文件夹。对于每条任务实例，我们根据其 $log_{pre}$ 和 $log_{post}$ 的测试状态映射，构建一个以 `FAIL_TO_FAIL`、`FAIL_TO_PASS`、`PASS_TO_FAIL` 和 `PASS_TO_PASS` 为键、以对应测试列表为值的数据结构。通过“缓存（caching）”这些基准结果，在后续评测模型时就无需重复运行标准补丁 $\delta$（当然也保留了重新运行的选项）。该数据结构将直接用于判定任务是否成功解决，具体见附录 A.4。

> 💡 **补充说明**：为什么要在 $log_{pre}$ 里专门过滤 `ImportError` 和 `AttributeError`？假设用户提了个需求说“请加一个辅助函数处理日期”，人类作者在补丁里把它命名为 `parse_iso_date_v2()`，并在测试文件里写了 `from utils import parse_iso_date_v2`。如果把测试打进修 Bug 前的代码库，因为还没定义这个函数，就会报 `ImportError`。评测时如果保留这种题，模型哪怕写出了逻辑完全正确的 `convert_iso_date()` 也会因为名字没猜中 `parse_iso_date_v2` 而被判 0 分。过滤这两类错误，就是为了把这种“猜名字陷阱题”踢出考卷。

#### A.4 评估流程（A.4 Evaluation Procedure）

![图 8：单个任务实例级别的评估流水线示意图](figures/fig8_eval_pipeline.png)

> **图 8（Figure 8）**：单个任务实例级别的评估流水线可视化示意图。评估期间，补丁（*Patch*）由语言模型生成。预测生成的 `.patch` 必须成功应用到代码库，且产出与对应任务实例的标准解决方案 $D$（正文记作 $\delta$）一致的测试通过结果，才被判定为完成任务。

图 8 直观展示了评估流水线的工作过程。评估流程以标准解决方案 $\delta$ 的运行行为为参照，为模型生成的 `.patch` 预测补丁 $\hat{\delta}$ 打分。在更细粒度上，图 8 中带编号的流程可分为四个主要阶段：首先，将代码库与问题描述输入语言模型，由模型生成预测补丁 $\hat{\delta}$；随后在评估阶段，针对目标任务实例上的每一份模型预测，系统依次执行以下 7 个步骤：

1. 清除任何文件改动并检出该任务实例的 `base_commit`，将仓库重置为原始代码库 $C$；
2. 激活与该任务实例 `version` 对应的可执行上下文环境；
3. 运行安装命令，完成代码库 $C$ 的安装实例化；
4. 将测试补丁 $T$ 应用到代码库 $C$；
5. 将模型预测补丁 $\hat{\delta}$ 应用到已含测试 $T$ 的代码库 $C$ 上；
6. 若上一步失败，系统会尝试自动修复预测补丁 $\hat{\delta}$ 并重新应用；
7. 运行由测试补丁 $T$ 确定的测试脚本，生成测试结果日志 $log_{\hat{\delta}}$。

得益于前期任务实例验证阶段的严格把关，步骤 1 至步骤 4 可稳定保证不会出错。如果应用预测补丁（步骤 5）失败，我们会尝试自动修复预测补丁文件——**具体做法是移除非必要的上下文行，并重新计算补丁文件头中的行号偏移值（步骤 6）**。如果修复后的补丁仍然无法应用，或运行测试命令（步骤 7）报错失败，则该预测直接判 **0 分**。若上述步骤全部顺利完成，则调用附录 A.3 中对应的仓库专用日志解析器，将输出日志 $log_{\hat{\delta}}$ 转换为结构一致的“测试—状态”映射表。

**评估指标计算（Evaluation Metrics Calculation）。** 为了判定任务是否完成，我们将从 $log_{\hat{\delta}}$ 解析出的测试状态映射表，与基准测试结果数据结构中 `FAIL_TO_PASS` 和 `PASS_TO_PASS` 两个键对应的测试列表进行逐项核对。判定规则非常明确：**检查 `FAIL_TO_PASS` 和 `PASS_TO_PASS` 列表中的所有测试是否均出现在本次评估的映射表中，且状态全部为 `pass`**。只要有任何一项测试缺失或处于非 `pass` 状态，均视为 `fail`。如正文定义并采用的标准，**仅当 `FAIL_TO_PASS` 与 `PASS_TO_PASS` 中的全部测试无一例外全部通过时，才判定该任务实例已被成功解决（Resolved）**。

#### A.5 评估测试集特征分析（A.5 Evaluation Test Set Characterization）

表 11 提供了正文表 1 的完整展开版本，按单个仓库分别给出了详细的统计指标；表 12 则汇总了从各仓库官方文档中提取的简介以及各仓库对应的开源许可证——所有许可证均允许在遵守并保留原许可条款的前提下对源码进行非商业使用。除表 1 原有的统计项之外，表 11 还新增了三项指标：$\delta$ 新增行数（`Lines Added`）与 $\delta$ 删除行数（`Lines Removed`），二者之和即为 $\delta$ 修改行数（`Lines Edited`），其中“新增”指解决方案引入的新代码行，“删除”指从原代码中删去的旧行；$|T|$（Pass to Pass）则指在验证流水线中、应用解决方案 $\delta$ 之前原本就已通过的测试数量。与专门刻画问题描述 $P$ 并验证改动是否修复目标问题的 fail-to-pass 测试不同，**pass-to-pass 测试旨在确保改动没有破坏或违背软件原有的正常行为**。这些测试均在附录 A.3 所述的验证日志审查阶段提取。需要说明的是，fail-to-fail 与 pass-to-fail 测试在评估中不予计入，因此未列于下表。

**表 11（Table 11）**：按代码仓库分组统计的 SWE-bench 任务实例各项属性均值。在表 1 基础上新增了 $\delta$ 新增行数、$\delta$ 删除行数与 $|T|$（Pass to Pass）三项指标。

| 属性指标 | `astropy` | `django` | `flask` | `matplotlib` | `pylint` | `pytest` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| $P$ 长度（字符数，Characters） | 2,742 | 1,307 | 1,185 | 2,381 | 2,011 | 2,948 |
| $C$ 文件数（# Files） | 1,811 | 6,356 | 225 | 4,395 | 2,426 | 497 |
| $C$ 代码行数（# Lines） | 804k | 407k | 35k | 646k | 109k | 111k |
| $\delta$ 修改文件数（# Files Edited） | 1.5 | 1.5 | 1.6 | 1.5 | 1.8 | 1.4 |
| $\delta$ 修改函数数（# Func. Edited） | 2.5 | 2.0 | 2.4 | 2.2 | 1.8 | 1.7 |
| $\delta$ 修改行数（# Lines Edited） | 36.0 | 18.5 | 35.4 | 58.9 | 36.0 | 24.5 |
| $\delta$ 新增行数（# Lines Added） | 25.0 | 12.8 | 23.7 | 35.7 | 26.6 | 18.2 |
| $\delta$ 删除行数（# Lines Removed） | 10.9 | 5.7 | 11.6 | 23.2 | 9.5 | 6.4 |
| $|T|$（Fail to Pass） | 21.7 | 8.8 | 1.4 | 2.4 | 6.8 | 4.1 |
| $|T|$（Pass to Pass） | 191.0 | 85.9 | 32.5 | 242.4 | 47.0 | 60.7 |
| $|T|$（全部测试，All） | 212.8 | 94.6 | 33.9 | 244.8 | 53.7 | 64.8 |

| 属性指标 | `requests` | `scikit-learn` | `seaborn` | `sphinx` | `sympy` | `xarray` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| $P$ 长度（字符数，Characters） | 1,654 | 2,239 | 1,667 | 1,888 | 1,213 | 3,515 |
| $C$ 文件数（# Files） | 119 | 1,224 | 273 | 1,483 | 1,666 | 260 |
| $C$ 代码行数（# Lines） | 30k | 361k | 105k | 423k | 678k | 137k |
| $\delta$ 修改文件数（# Files Edited） | 1.64 | 1.68 | 1.77 | 1.51 | 1.9 | 2.45 |
| $\delta$ 修改函数数（# Func. Edited） | 1.59 | 2.24 | 1.41 | 2.72 | 3.22 | 3.16 |
| $\delta$ 修改行数（# Lines Edited） | 25.5 | 44.0 | 30.1 | 30.6 | 36.3 | 124.8 |
| $\delta$ 新增行数（# Lines Added） | 19.2 | 32.7 | 24.9 | 22.0 | 24.2 | 95.6 |
| $\delta$ 删除行数（# Lines Removed） | 6.2 | 11.3 | 5.2 | 8.6 | 12.1 | 29.2 |
| $|T|$（Fail to Pass） | 7.6 | 7.5 | 12.9 | 2.3 | 2.2 | 58.5 |
| $|T|$（Pass to Pass） | 87.1 | 150.7 | 86.8 | 45.1 | 74.5 | 297.5 |
| $|T|$（全部测试，All） | 94.7 | 158.2 | 99.7 | 47.4 | 76.8 | 356.1 |

**表 12（Table 12）**：SWE-bench 任务实例所提取的全部 12 个开源 GitHub 代码仓库简介及开源许可证。

| 仓库（Repository） | 简介（Summary） | 开源许可证（License） |
| :--- | :--- | :--- |
| `astropy/astropy` | 天文学与天体物理学核心库 | BSD 3-Clause |
| `django/django` | 用于构建 Web 应用的全栈 Web 框架 | BSD 3-Clause |
| `pallets/flask` | 面向小型 Web 应用的轻量级框架 | BSD 3-Clause |
| `matplotlib/matplotlib` | 用于创建可视化图表的绘图库 | Custom |
| `pylint-dev/pylint` | 适用于 Python 2 或 3 的静态代码分析工具 | GPL 2.0 |
| `pytest-dev/pytest` | Python 测试框架 | MIT |
| `psf/requests` | 简洁优雅的 HTTP 请求库 | Apache-2.0 |
| `scikit-learn/scikit-learn` | Python 机器学习库 | BSD 3-Clause |
| `mwaskom/seaborn` | Python 统计数据可视化库 | BSD 3-Clause |
| `sphinx-doc/sphinx` | 用于生成项目文档的文档构建库 | Custom |
| `sympy/sympy` | 纯 Python 编写的计算机代数系统 | Custom |
| `pydata/xarray` | N 维带标签数组与数据集处理库 | Apache-2.0 |

**任务实例的 Issue 类别分布（Task Instance Issue Categories）。** 为了让读者更直观地了解 SWE-bench 任务实例涵盖的问题类型，我们依据 `issue_numbers` 字段对各条 Issue 开展了简要分析，重点检查了每条 Issue 的元数据标签（tags），以刻画对应 PR 所做贡献的类型。表 13 对全部 Issue 中统计到的 **2,289 个标签**进行了归类并列举了典型示例。可以看出，**尽管绝大多数 Issue 与缺陷修复（Bug）有关，SWE-bench 的任务实例仍涵盖远远超出调试纠错的多元化代码改动目标（如新功能、性能优化、回归修复等）**。

**表 13（Table 13）**：SWE-bench 任务实例所关联 Issue 的标签分类统计。

| 类别（Category） | 数量（Count） | 典型标签示例（Examples） |
| :--- | ---: | :--- |
| **漏洞缺陷（Bug）** | 442 | `"Bug"` (179); `"type:bug"` (114); `"bug"` (57); `"type: bug"` (48); `"Bug :beetle:"` (23); `"status: confirmed bug"` (20) |
| **新功能/增强（Feature）** | 167 | `"type:enhancement"` (47); `"Enhancement"` (25); `"New feature"` (24); `"Feature Request"` (22); `"type: enhancement"` (19); `"Enhancement :star:"` (15); `"New Feature"` (7); `"enhancement"` (6) |
| **功能回归（Regression）** | 39 | `"type: regression"` (14); `"Regression"` (14); `"regression"` (8) |
| **其他（Other）** | 1,641 | `"help wanted"` (71); `"good first issue"` (66); `"printing"` (58); `"extensions:autodoc"` (58); `"Easy"` (57); `"Easy to Fix"` (54); `"domains:py"` (27); `"core"` (26); `"sets"` (23); `"Wrong Result"` (23); `"units"` (22); `"Good first issue"` (21) |

**属性分布特征（Attribute Distributions）。** 我们在图 9 中绘制了表 1 所列各项属性的 **累积分布函数（Cumulative Distribution Function，CDF）**【通俗理解：用来直观显示“有多少比例的样本小于等于某个数值”的统计曲线，例如纵轴 0.5 对应的横坐标即为中位数】曲线。从图中可以看到，**SWE-bench 的中位数任务实例拥有长达 140 个单词的问题描述，处于一个包含接近 1,900 个文件、约 400K 行代码的庞大代码库之中；其对应的参考解决方案 $\delta$ 通常需要修改 1 个文件中的 1 个函数、改动约 15 行代码，并配备 1 个 fail-to-pass 测试验证修复正确性以及 51 个 pass-to-pass 测试核验原有功能未被破坏**。

![图 9：SWE-bench 任务实例各项属性的累积分布函数（CDF）](figures/fig9_dataset_cdfs.png)

> **图 9（Figure 9）**：SWE-bench 任务实例不同属性的累积分布函数（CDF）曲线，依次为：$P$ 词数、$C$ 文件数、$C$ 代码行数、$\delta$ 修改文件数、$\delta$ 修改函数数、$\delta$ 修改行数、$T$ 失败转通过测试数、$T$ 通过保持通过测试数。

**补丁修复率（Patch Fix Rate）。** 表 14 汇总了各个模型在全部 2,294 个任务实例上共生成了多少份补丁、其中有多少份成功应用，以及在成功应用的补丁中有多少比例依赖附录 A.4 所述的“后处理补丁自动修复流程”才得以成功应用。我们发现，**在成功应用的补丁中，SWE-Llama 需要依赖事后修复的比例明显更低，这表明 SWE-Llama 的微调过程对生成格式规范的补丁起到了显著的正向作用**。相比之下，**闭源模型不仅成功应用的补丁数量更少，而且在能应用的补丁中，需要经过事后格式修复的比例也高得多（如 GPT-4 超过 61%~69%）**，这说明通用闭源模型在补丁生成与严格结构化输出方面依然面临明显障碍。

**表 14（Table 14）**：评估阶段中，各【模型，检索设定】组合在 2,294 个任务实例上生成补丁数（Generations）、成功应用数（Applies）、经自动修复后成功应用数（Fixed）及事后修复占比（Patch Fix %）统计。注：GPT-4 的 BM25 27k 与“Oracle”设定运行于 25% 随机子集上；GPT-4 的“Oracle”-collapsed 设定则运行于完整的 SWE-bench 测试集上。

| 模型（Model） | 检索设定（Retrieval Setting） | 生成补丁数（Generations） | 成功应用数（Applies） | 需修复后应用数（Fixed） | 补丁修复占比（Patch Fix %） |
| :--- | :--- | ---: | ---: | ---: | ---: |
| ChatGPT-3.5 | BM25 13k | 2,270 | 604 | 363 | 60.1% |
| ChatGPT-3.5 | “Oracle” | 1,262 | 500 | 222 | 44.4% |
| ChatGPT-3.5 | “Oracle”-collapsed | 1,811 | 939 | 420 | 44.73% |
| Claude 2 | BM25 13k | 2,281 | 988 | 302 | 30.57% |
| Claude 2 | “Oracle” | 2,138 | 1,441 | 360 | 24.98% |
| Claude 2 | “Oracle”-collapsed | 2,242 | 1,564 | 465 | 29.73% |
| GPT-4 | BM25 27k | 573 | 85 | 59 | 69.41% |
| GPT-4 | “Oracle” | 462 | 195 | 121 | 62.05% |
| GPT-4 | “Oracle”-collapsed | 2,292 | 1,116 | 684 | 61.29% |
| SWE-Llama 13b | BM25 13k | 2,010 | 1,230 | 369 | 30.0% |
| SWE-Llama 13b | “Oracle” | 2,125 | 1,532 | 378 | 24.67% |
| SWE-Llama 7b | BM25 13k | 2,139 | 1,187 | 340 | 28.64% |
| SWE-Llama 7b | “Oracle” | 2,119 | 1,503 | 298 | **19.83%** |

#### A.6 开发集特征分析（A.6 Development Set Characterization）

除了正式评估测试集之外，我们还额外构建了一个 **开发集（development set）**【通俗理解：供研究者在正式参加期末大考前做“模拟练习和调参数”用的独立验证集，防止直接拿测试集调参导致作弊过拟合】，以便研究者在最终测试集评测之前调试模型与超参数。沿用前文的图表风格，本节对从 **6 个许可协议合规的开源仓库** 中采集的 **225 个开发集任务实例（略高于主评估集规模的 10%）** 给出同类统计数据。开发集完全采用与主评估集一致的方法论和过滤标准，仅额外增加了一项时间筛选条件：仅保留创建于 **2019 年 1 月 1 日之后** 的任务实例。与表 12 对应，表 15 简要列出了所选 6 个仓库的用途、任务数与开源许可证。

**表 15（Table 15）**：开发集任务实例所提取的 6 个开源 GitHub 仓库简介、数量与许可证。

| 仓库（Repository） | 简介（Summary） | 任务数（Count） | 许可证（License） |
| :--- | :--- | ---: | :--- |
| `marshmallow-code/marshmallow` | 实现复杂对象与 Python 数据类型之间的双向解析转换 | 9 | MIT |
| `pylint-dev/astroid` | 用于抽象语法树（AST）解析及静态分析/推断的库 | 31 | LGPL-2.1 |
| `pydicom/pydicom` | 使用 Python 读写与修改 DICOM 医学影像文件的库 | 56 | Custom |
| `pvlib/pvlib-python` | 光伏发电系统性能仿真模拟库 | 63 | Custom |
| `pyvista/pyvista` | 提供 3D 绘图与网格分析接口的可视化库 | 16 | MIT |
| `sqlfluff/sqlfluff` | 支持多种方言与模板的 SQL 代码风格检查工具（linter） | 50 | MIT |

对应表 13，我们在表 16 中同样列出了开发集任务关联的 Issue 标签分布，再次体现了任务类型在缺陷修复之外的多样性与广度。与主评估集相比，开发集中还出现了一些特定于这 6 个仓库的独有标签（例如 `"Crash :collision:"`、`"io"`）。

**表 16（Table 16）**：SWE-bench 开发集任务实例所关联 Issue 的标签分类统计。

| 类别（Category） | 数量（Count） | 典型标签示例（Examples） |
| :--- | ---: | :--- |
| **漏洞缺陷（Bug）** | 127 | `"bug"` (111); `"Bug :cockroach:"` (10); `"rule bug"` (6) |
| **新功能/增强（Feature）** | 55 | `"enhancement"` (46); `"Enhancement :star:"` (5); `"feature-request"` (2) |
| **功能回归（Regression）** | 4 | `"Regression"` (4) |
| **其他（Other）** | 95 | `"api"` (11), `"documentation"` (7), `"help wanted"` (6), `"config options"` (5), `"io"` (5), `"jinja"` (4), `"good first issue"` (4), `"parser"` (3) |

对应表 11，表 17 给出了开发集中 6 个仓库各自的任务属性均值统计。纵观整个开发集，**每条任务实例平均拥有 19.9 个（中位数 2 个）F2P 测试、平均 171.3 个（中位数 79.0 个）P2P 测试，测试总数平均为 191.2 个（中位数 101.0 个）**。

**表 17（Table 17）**：按仓库分组统计的 SWE-bench 开发集任务实例各项属性均值（指标口径与表 11 相同）。

| 属性指标 | `astroid` | `marshmallow` | `pvlib` | `pydicom` | `pyvista` | `sqlfluff` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| $P$ 长度（字符数，Characters） | 2,199 | 1,619 | 1,790 | 2,076 | 1,475 | 2,639 |
| $C$ 文件数（# Files） | 252 | 82 | 294 | 455 | 866 | 2,297 |
| $C$ 代码行数（# Lines） | 60K | 22K | 459K | 170K | 661K | 205K |
| $\delta$ 修改文件数（# Files Edited） | 2.51 | 1.89 | 1.83 | 1.54 | 2.1 | 3.26 |
| $\delta$ 修改函数数（# Func. Edited） | 3.03 | 2.11 | 2.89 | 2.23 | 3.0 | 2.71 |
| $\delta$ 修改行数（# Lines Edited） | 83.1 | 36.2 | 93.3 | 42.0 | 101.0 | 102.5 |
| $\delta$ 新增行数（# Lines Added） | 52.8 | 24.7 | 67.0 | 29.7 | 79.4 | 63.6 |
| $\delta$ 删除行数（# Lines Removed） | 30.3 | 11.6 | 26.4 | 12.3 | 21.6 | 38.9 |
| $|T|$（Fail to Pass） | 23.2 | 53.0 | 19.1 | 24.0 | 8.8 | 14.8 |
| $|T|$（Pass to Pass） | 182.6 | 242.9 | 107.5 | 176.1 | 96.5 | 239.7 |
| $|T|$（全部测试，All） | 205.8 | 295.9 | 126.6 | 200.1 | 105.3 | 254.5 |

---

### B 训练 SWE-Llama 的补充细节（B Additional Details on Training SWE-Llama）

#### B.1 训练细节（B.1 Training Details）

**优化配置（Optimization）。** 我们采用 **LoRA**（Hu et al., 2022）进行参数高效微调，超参数设为秩 $r = 16$、缩放系数 $\alpha = 16$、$\text{dropout} = 0.05$，作用于模型中每一个注意力子层的查询（query）、键（key）、值（value）以及输出（output）投影矩阵。训练学习率为 $6\times 10^{-4}$（`6e-4`），每个梯度更新步的批大小（batch size）为 **32 条序列**，最多训练 **4 个周期（epochs）**。训练期间每隔 **50 步**保存一次检查点（checkpoint），训练结束后依据在 **100 条留出验证实例（held-out instances）** 上的验证损失挑选最优检查点。**SWE-Llama 7b** 以 `CodeLlama-Python 7b` 初始化，在 **4 张 NVIDIA A100 GPU** 上训练了 **20 小时**；**SWE-Llama 13b** 以 `CodeLlama-Python 13b` 初始化，在 **8 张 NVIDIA A100 GPU** 上训练了 **47 小时**。为了支撑超长上下文训练，我们使用了 **DeepSpeed Ulysses**（Jacobs et al., 2023，一种面向超长序列 Transformer 的分布式序列并行系统优化技术）以及 **Flash Attention**（Dao et al., 2022，一种高速、省显存的 IO 感知精确注意力算子）。

> 💡 **补充说明**：为何训练 30,000 token 长序列必须用 DeepSpeed Ulysses 和 Flash Attention？在标准 Transformer 架构里，处理长度翻倍，显存消耗会呈平方级（4 倍）暴涨；如果不借助 Flash Attention 节省单卡显存、并用 DeepSpeed Ulysses 把一条超长序列切分到多张 A100 显卡上并行计算，哪怕是 7B/13B 的模型在 30K 长度下也会立刻爆显存（OOM）。

---
### C 补充实验结果（C Additional Results）

#### C.1 “神谕”检索下的实验结果（C.1 Results with “Oracle” Retrieval）

采用第 4.1 节所述的“神谕”检索方法，我们在表 18 中展示了各模型的总体评测表现（并与 BM25 检索对照）。不出所料，**当直接仅提供参考答案 PR 实际修改过的文件时，所有模型的性能相较噪声更高的 BM25 检索设定均有显著提升**。

**表 18（Table 18）**：按第 4 节所述，在 BM25 检索与“神谕”检索两种设定下对各模型的横向对比。正文主结果表（表 5）仅展示了使用 BM25 时的成绩。$^*$注：受限于预算，GPT-4 仅在 SWE-bench 的 25% 随机子集上执行“Oracle”与 BM25 27K 两种检索评测。

| 模型（Model） | BM25 检索：解决率（% Resolved） | BM25 检索：应用率（% Apply） | “神谕”检索：解决率（% Resolved） | “神谕”检索：应用率（% Apply） |
| :--- | :---: | :---: | :---: | :---: |
| **Claude 2** | **1.96** | 43.07 | **4.80** | 62.82 |
| **ChatGPT-3.5** | 0.17 | 26.33 | 0.52 | 21.80 |
| **GPT-4$^*$** | 0.00 | 14.83 | 1.74 | 34.00 |
| **SWE-Llama 7b** | 0.70 | 51.74 | 3.01 | 65.52 |
| **SWE-Llama 13b** | 0.70 | **53.62** | 3.97 | **66.78** |

#### C.2 评估测试集分仓库结果（C.2 Evaluation Test Set）

我们在表 19 中列出了与正文图 4 相对应的各代码仓库细分性能数据。正如正文所述，**不同仓库之间的模型解决率存在极其悬殊的差异**（例如 `psf/requests` 最高可达 18.18%，而 `mwaskom/seaborn` 上全部五款模型均为 0.00%）。

**表 19（Table 19）**：各模型在 SWE-bench 所涵盖 12 个代码仓库上各自的解决率（% Resolved，“神谕”检索设定）。

| 仓库（Repo） | Claude 2 | ChatGPT-3.5 | GPT-4 | SWE-Llama 13b | SWE-Llama 7b |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `astropy/astropy` | 3.23 | 0.00 | 0.00 | 1.06 | 3.16 |
| `django/django` | 6.15 | 1.32 | 2.50 | 5.19 | 4.00 |
| `matplotlib/matplotlib` | 3.05 | 3.33 | 0.00 | 3.12 | 1.11 |
| `mwaskom/seaborn` | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| `pallets/flask` | 0.00 | 0.00 | 0.00 | 9.09 | 0.00 |
| `psf/requests` | 15.91 | 2.33 | 8.33 | 13.64 | 18.18 |
| `pydata/xarray` | 6.90 | 0.00 | 0.00 | 5.81 | 3.00 |
| `pylint-dev/pylint` | 1.75 | 0.00 | 0.00 | 1.75 | 1.75 |
| `pytest-dev/pytest` | 5.93 | 0.00 | 0.00 | 5.04 | 4.20 |
| `scikit-learn/scikit-learn` | 5.41 | 0.00 | 0.00 | 3.12 | 0.88 |
| `sphinx-doc/sphinx` | 5.65 | 1.83 | 0.00 | 2.25 | 2.69 |
| `sympy/sympy` | 1.94 | 0.00 | 0.00 | 3.01 | 1.59 |

#### C.3 GPT-4 评估子集结果（C.3 GPT-4 Evaluation Subset Results）

本节在表 20 中展示了 GPT-4 所测试的 **25% 随机子集（共 574 个实例）** 上全部五款模型的对应统计数据（与表 5 及表 18 对应）。由于该子集是随机抽样生成的，我们发现**各模型在子集上的解决率（% Resolved）与应用率（% Apply）均与全量主结果高度一致，并未显著偏向于更简单或更困难的任务**。

**表 20（Table 20）**：在 SWE-bench 的 25% 随机子集（574 个实例，即表 5 中 GPT-4 所评测的同一子集）上，各模型在 BM25（27K）与“神谕”检索设定下的对比结果。数值旁标注的箭头为相对于全量结果（表 5 与表 18）的差值。

| 模型（Model） | BM25：解决率（% Resolved） | BM25：应用率（% Apply） | “神谕”：解决率（% Resolved） | “神谕”：应用率（% Apply） |
| :--- | :---: | :---: | :---: | :---: |
| **Claude 2** | 2.27 ($\uparrow 0.31$) | 45.72 ($\uparrow 2.65$) | 4.01 ($\downarrow 0.79$) | 62.65 ($\downarrow 0.17$) |
| **ChatGPT-3.5** | 0.17 ($- 0.00$) | 26.53 ($\uparrow 0.02$) | 0.70 ($\uparrow 0.18$) | 21.64 ($\downarrow 0.16$) |
| **GPT-4** | 0.00 ($- 0.00$) | 14.82 ($- 0.00$) | 1.74 ($- 0.00$) | 34.00 ($- 0.00$) |
| **SWE-Llama 7b** | 0.35 ($\uparrow 0.35$) | 49.04 ($\downarrow 2.70$) | 1.92 ($\downarrow 1.09$) | 63.70 ($\downarrow 1.82$) |
| **SWE-Llama 13b** | 0.70 ($- 0.00$) | 56.54 ($\uparrow 2.92$) | 4.54 ($\uparrow 0.57$) | 66.67 ($\downarrow 0.11$) |

#### C.4 扩展时间维度分析（C.4 Extended Temporal Analysis）

紧接正文评测章节的表 7，本节按年份展开更细粒度的时间维度分析。表 21 汇报了在“神谕”检索设定下，将任务按 Issue 创建年份划分为不同时间区间后的各模型解决率（% Resolved）。从表中可以清晰看出，**模型性能与年份之间不存在一致的相关趋势，这进一步印证了我们的结论：尽管模型在预训练数据中可能见过较早版本的源代码，但在 SWE-bench 中理解并实现真实修复极具挑战性，绝不可能通过死记硬背（memoization）预训练见过的数据来稳定蒙混过关**。

**表 21（Table 21）**：“神谕”检索设定下的扩展时间维度分析，展示按不同日历年份划分时各模型的解决率（% Resolved）。`Year` 列为任务创建年份；`Total` 列为落入该年份的总任务数；`25%` 列为 GPT-4 评测子集中落入该年份的任务数；其余各列为对应模型的解决率（%）。

| 年份（Year） | 总任务数（Total） | 25% 子集任务数（25%） | Claude 2 | GPT-3.5 | GPT-4$^*$ | SWE-Llama 13b | SWE-Llama 7b |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2023 | 244 | 61 | 4.51 | 1.56 | 0.00 | 4.07 | 3.50 |
| 2022 | 395 | 117 | 4.05 | 0.85 | 3.42 | 2.80 | 2.46 |
| 2021 | 383 | 102 | 4.18 | 0.00 | 2.94 | 4.45 | 2.56 |
| 2020 | 427 | 109 | 5.15 | 0.71 | 0.00 | 3.96 | 3.43 |
| 2019 | 437 | 112 | 5.72 | 1.49 | 1.79 | 4.55 | 2.21 |
| 2018 | 165 | 37 | 5.45 | 0.00 | 0.00 | 3.57 | 2.94 |
| $<$ 2018 | 89 | 36 | 4.49 | 0.00 | 2.78 | 3.37 | 1.09 |

#### C.5 F2P 与 P2P 通过率分析（C.5 F2P, P2P Rate Analysis）

正文实验结果中主要汇报了“解决率（% Resolved）”，该指标衡量模型 **完全** 解决的任务比例。为了更细粒度地剖析“补丁已成功应用，但任务最终未能解决”之间的巨大落差，我们在表 22 中依据 F2P（失败转通过）和 P2P（通过保持通过）两类测试的通过情况，定义了能够穷尽所有可能运行结果的 **6 种状态类别**。除已确立的 **已解决（Resolved）** 之外，我们引入了五项新类别：
- **破坏性解决（Breaking Resolved）**：Issue 期望的新行为已经实现（全部 F2P 测试通过），但破坏了原有功能（未能通过全部 P2P 测试）；
- **部分解决（Partially Resolved）**：原有功能得到完整保留（全部 P2P 测试通过），但目标问题仅部分解决（仅通过部分 F2P 测试）；
- **进行中（Work in Progress）**：既没有完全解决目标问题（仅通过部分 F2P 测试），也破坏了部分原有功能（未能通过全部 P2P 测试）；
- **无效改动（No-Op）**：代码改动对核心问题未产生任何有效作用——原有行为虽未受损（全部 P2P 测试通过），但目标 Issue 丝毫未解（0 个 F2P 测试通过）；
- **功能回归（Regression）**：目标问题毫无进展（0 个 F2P 测试通过），反而把原本正常的功能改坏了（部分或全部 P2P 测试失败），使代码库陷入比修改前更糟糕的状态。

**表 22（Table 22）**：预测补丁成功应用并执行测试后的 6 种可能结果分类矩阵（按通过的 F2P 与 P2P 测试数量划分）。

| 通过的 P2P 测试数 \ 通过的 F2P 测试数 | 全部通过（All） | 部分通过（Partial） | 全部未通过（None） |
| :--- | :---: | :---: | :---: |
| **全部通过（All）** | **已解决（Resolved）** | 部分解决（Partially Resolved） | 无效改动（No-Op） |
| **部分通过（Partial）** | 破坏性解决（Breaking Resolved） | 进行中（Work in Progress） | 功能回归（Regression） |
| **全部未通过（None）** | 破坏性解决（Breaking Resolved） | 进行中（Work in Progress） | 功能回归（Regression） |

表 23 按照上述六类结果，对各模型成功应用的补丁进行了归类统计。我们发现：**在所有未能完全“已解决（Resolved）”的案例中，绝大多数模型生成的补丁连哪怕 1 个 F2P 测试都没能修好（即落入“无效改动 No-Op”与“功能回归 Regression”两类）**。在这两类占主导的失败案例中，**约 60% 至 70% 属于无效改动（No-Op），其余 30% 至 40% 则属于改坏原有功能的功能回归（Regression）**。

**表 23（Table 23）**：按表 22 所定义的 6 种状态，对各模型成功应用的补丁（“神谕”检索设定）进行数量统计。如前所述，GPT-4$^*$ 评测于 25% 子集（574 个实例）。

| 状态类别 | Claude 2 | ChatGPT-3.5 | GPT-4$^*$ | SWE-Llama 7b | SWE-Llama 13b |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **成功应用总数（Applied）** | **1,078** | **284** | **76** | **1,257** | **1,196** |
| 已解决（Resolved） | 110 | 12 | 10 | 69 | 91 |
| 破坏性解决（Breaking Resolved） | 26 | 2 | 3 | 17 | 10 |
| 部分解决（Partially Resolved） | 15 | 4 | 3 | 17 | 10 |
| 进行中（Work in Progress） | 20 | 2 | 1 | 17 | 16 |
| 无效改动（No-Op） | 471 | 174 | 30 | 716 | 672 |
| 功能回归（Regression） | 436 | 90 | 29 | 421 | 397 |

总体而言，模型通过部分测试但未能全过的三类“中间状态”（破坏性解决、部分解决、进行中）合计占比相对较小。通过人工核查其中多个实例，可以清楚地看到模型确实对任务需求展现了一定程度的理解；然而，**由于当前基线方法对代码库的视野极为受限（缺乏跨文件依赖关系与函数调用关系等全局信息），许多看似解决了眼下问题的修改，往往因忽略了依赖该实体的其他模块而导致失败**。我们在附录 F 中提供了多个直接印证这一短板的典型案例。总的来说，这些结果不仅凸显了 SWE-bench 的高难度，也指明了一个极具潜力的改进方向——**通过执行环境向模型提供实时测试反馈，使模型能够边改边跑现有测试，再自主决定继续修复还是提交补丁**。

> 💡 **补充说明**：表 23 揭示的这组分布数据后来深刻启发了整个 AI 编程智能体领域（包括同一团队后来推出的 SWE-agent 等）。单轮闭眼“盲写补丁”时，超过 80% 以上能打进去的补丁要么毫无效果（No-Op）、要么直接改崩旧功能（Regression）；而一旦让模型接入终端环境、看到测试报错并多轮迭代修正，解决率就能实现数倍乃至数量级的飞跃。

#### C.6 补丁生成的扩展分析（C.6 Patch Generation Extended Analysis）

沿用正文表 8 的量化维度，本节进一步全面统计模型生成补丁的规模特征。表 24 重新计算了“神谕”检索设定下各模型 **全部生成补丁（无论该补丁最终是否成功应用）** 的平均改动规模。在各项指标上我们发现：**当把应用失败的补丁也算进来之后，模型生成补丁的规模其实比表 8 更接近平均标准补丁**——尽管部分闭源模型（如 Claude 2、ChatGPT-3.5、GPT-4）生成的行数仍少于对应标准补丁，但 **SWE-Llama 系列在绝大多数指标上生成的平均改动甚至比标准补丁更长**（例如 SWE-Llama 7b 平均生成 78.9 行对比标准补丁 65.1 行）。将表 8 与表 24 结合对照，一个清晰结论浮出水面：**语言模型在生成较长输出序列时，极难保持规范合法的补丁格式**（所以长补丁大量在应用阶段就失败了，只有极短的补丁活到了表 8 里）。结合附录 F 的案例剖析可见，**幻觉（hallucination）【通俗理解：大模型“一本正经地胡说八道”，凭空编造代码库中并不存在的函数名、行号或变量】、难以遵循既有代码风格/结构，以及无法正确引用长距离依赖，都是长补丁生成中高频爆发的典型错误**。

**表 24（Table 24）**：“神谕”检索设定下，各模型 **全部生成补丁（包含未能成功应用的补丁）** 的平均编辑规模统计，以及对应任务子集上标准补丁（Gold）的相同统计值。

| 模型（Model） | 补丁总行数（Total Lines） | 新增行数（Added） | 删除行数（Removed） | 修改函数数（Functions） | 修改文件数（Files） |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Claude 2** | 27.2 | 6.6 | 3.3 | 1.2 | 1.1 |
| 　↳ 对应标准补丁（Gold） | 61.6 | 17.8 | 8.6 | 2.6 | 1.4 |
| **ChatGPT-3.5** | 42.0 | 6.1 | 3.9 | 1.7 | 1.0 |
| 　↳ 对应标准补丁（Gold） | 44.5 | 12.7 | 5.5 | 2.1 | 1.2 |
| **GPT-4** | 22.4 | 4.4 | 1.8 | 0.8 | 0.9 |
| 　↳ 对应标准补丁（Gold） | 50.3 | 14.0 | 6.5 | 2.3 | 1.3 |
| **SWE-Llama 13b** | 68.9 | 9.5 | 4.3 | 2.5 | 1.6 |
| 　↳ 对应标准补丁（Gold） | 61.5 | 17.8 | 8.6 | 2.6 | 1.4 |
| **SWE-Llama 7b** | 78.9 | 10.1 | 7.6 | 2.5 | 1.5 |
| 　↳ 对应标准补丁（Gold） | 65.1 | 18.8 | 9.0 | 2.7 | 1.5 |

#### C.7 软件工程指标（C.7 Software Engineering Metrics）

我们还开展了一项探索性评估，尝试引入经典 **软件工程指标** 来衡量嵌入复杂代码库中的大段生成代码的效率与复杂度。与传统 NLP 基准中流行并被沿用到代码生成领域的语义相似度/表层文本匹配打分不同，**圈复杂度（Cyclomatic complexity；McCabe, 1976）**【通俗理解：统计一段代码里 `if/else`、`for`、`try/except` 等独立执行分支路径数量的软件工程指标；数值越大说明逻辑越复杂、越容易藏 Bug 也越难维护】和 **霍尔斯特德复杂度度量（Halstead complexity measures；Halstead, 1977）**【通俗理解：通过统计代码中的运算符与操作数数量来量化程序实现难度与工作量的经典指标】立足于逻辑抽象（例如 **抽象语法树 Abstract Syntax Tree，AST**【通俗理解：把代码按语法结构拆解而成的树形表示】）和软件工程原理，能将代码的复杂性、效率与可读性量化为严谨的标量数值。SWE-bench 的生成补丁与评估日志蕴含丰富信息，天然适合直接接入软件工程指标与静态分析工具。与目标功能极其微小的竞赛编程小基准不同，**SWE-bench 的任务复杂度足以让实践者借助这些专业工具，就模型补丁的复杂度及其对整个代码库的影响获得结构清晰、严谨而全面的质量反馈信号**。

> **图 10 问题背景（Problem Statement）**：`Misleading exception with invalid protocol in proxy variable. When the value of https_proxy or HTTPS_PROXY variable(s) accidentally miss one '/' in the protocol, a traceback is thrown to the user which doesn't pin point that the issue is with the proxy configuration...`
> （大意：代理环境变量协议格式无效时抛出具有误导性的异常。当 `https_proxy` 或 `HTTPS_PROXY` 环境变量的协议头不小心少写了一个 `/` 时，抛给用户的异常堆栈并未指出问题出在代理配置上……）

**Claude 2 预测补丁（左）**：
![图 10 左：Claude 2 预测补丁](figures/fig10_swe_metrics_pred.png)

**人类参考标准补丁（右）**：
![图 10 右：人类参考标准补丁](figures/fig10_swe_metrics_gold.png)

> **图 10（Figure 10）**：SWE-bench 任务实例 `psf__requests-4356` 上 Claude 2 预测补丁（上图/原文左）与参考解决方案标准补丁（下图/原文右）的对比。尽管模型生成的补丁行数更少且能正确通过测试，但预测补丁引入了更高的圈复杂度（`requests.adapters.py/HTTPAdapter`：3 $\rightarrow$ 5），而标准补丁的复杂度增长更为克制分散（`requests/adapters.py:get_connection`：2 $\rightarrow$ 3，`requests/exceptions.py:InvalidHeader` 邻近位置新增异常类：0 $\rightarrow$ 1）。图中蓝框标出了引入新执行路径的代码改动。为便于排版展示，标准补丁的部分内容已做截断。

本节通过这项探索性实验展示软件工程指标如何可靠捕捉代码质量特征，以及横向比对两份补丁的指标如何自动产出关于模型能力的深刻洞察。我们采用 **Radon** 工具包[^3]直接从源代码计算各项软件工程指标。

[^3]: Radon 官方文档：[https://radon.readthedocs.io/en/latest/](https://radon.readthedocs.io/en/latest/)，开源代码库：[https://github.com/rubik/radon](https://github.com/rubik/radon)。

具体而言，我们重点分析“神谕”检索设定下 Claude 2 在 `psf/requests` 仓库（正如正文图 4 所示，多款模型在该仓库表现最佳）上成功应用的预测补丁。对于每一份预测，我们先将补丁应用到代码库，再计算被修改函数的圈复杂度与霍尔斯特德复杂度分数；同时，对对应的标准补丁也执行完全相同的计算流程。

我们发现，软件工程指标能够自动揭示模型表现的定性差异。以图 10 中的简明案例为例：**虽然 Claude 2 的预测补丁比人类标准补丁更短（6 行对比 11 行）且改动的文件更少（1 个对比 2 个），但模型的改动直接把条件判断塞进了庞大且被广泛调用的核心类 `HTTPAdapter` 中，新增了两条潜在执行分支，将 `HTTPAdapter` 的圈复杂度从 3 推高到 5**。相反，**人类参考解决方案虽然代码略长，却规范地引入了模块内依赖、选择在逻辑更简单的 `get_connection` 函数中做前置校验，并专门定义了一个新异常类型 `InvalidProxyURL`**，以优雅、可维护的方式准确刻画 Issue 描述的新故障类型。

---

### D 补充实验细节（D Additional Experimental Details）

#### D.1 检索细节（D.1 Retrieval Details）

**稀疏检索（Sparse retrieval）。** 在构建 BM25 检索索引时，我们对每个文档做了一项轻量级增强处理：**在每个代码文件正文的最开头拼接上该文件的相对路径**，从而提升当 Issue 描述中直接提及文件名或路径时的检索命中率。

**“神谕”检索（Oracle retrieval）。** “神谕”检索所用的文件路径直接提取自参考解决方案的标准补丁文件（排除测试文件）。

#### D.2 推理设置（D.2 Inference Settings）

由于长上下文推理成本较高，我们针对每个任务实例仅生成 **1 份补丁文件**。遵循代码生成领域评测 **Pass@1**（单次生成通过率）【通俗理解：只给模型 1 次作答机会，一次答对才算过关】的惯例（Chen et al., 2021; Rozière et al., 2023），**我们对所有模型统一采用贪婪解码（greedy decoding）【通俗理解：模型每次输出下一个词元时，机械地选择概率最高的那一个，不加入随机采样】**。

#### D.3 提示词模板示例（D.3 Prompt Template Example）

我们在推理时向所有模型使用如下通用提示词模板（根据不同模型的对话接口规范略作微调）：

```text
You will be provided with a partial code base and an issue statement explaining a problem to resolve.
<issue>
{ISSUE TEXT}
</issue>

<code>
[start of README.md]
{README.md text}
[end of README.md]
[start of file_1.py]
{file_1.py text}
[end of file_1.py]
...
</code>

Here is an example of a patch file. It consists of changes to the code base. It specifies the file names, the line numbers of each change, and the removed and added lines. A single patch file can contain changes to multiple files.

<patch>
--- a/file.py
+++ b/file.py
@@ -1,27 +1,35 @@
 def euclidean(a, b):
-    while b:
-        a, b = b, a % b
-    return a
+    if b == 0:
+        return a
+    return euclidean(b, a % b)
 
 
 def bresenham(x0, y0, x1, y1):
     points = []
     dx = abs(x1 - x0)
     dy = abs(y1 - y0)
-    sx = 1 if x0 < x1 else -1
-    sy = 1 if y0 < y1 else -1
-    err = dx - dy
+    x, y = x0, y0
+    sx = -1 if x0 > x1 else 1
+    sy = -1 if y0 > y1 else 1
 
-    while True:
-        points.append((x0, y0))
-        if x0 == x1 and y0 == y1:
-            break
-        e2 = 2 * err
-        if e2 > -dy:
+    if dx > dy:
+        err = dx / 2.0
+        while x != x1:
+            points.append((x, y))
             err -= dy
-            x0 += sx
-        if e2 < dx:
-            err += dx
-            y0 += sy
+            if err < 0:
+                y += sy
+                err += dx
+            x += sx
+    else:
+        err = dy / 2.0
+        while y != y1:
+            points.append((x, y))
+            err -= dx
+            if err < 0:
+                x += sx
+                err += dy
+            y += sy
 
+    points.append((x, y))
     return points
</patch>

I need you to solve the provded issue by generating a single patch file that I can apply directly to this repository using git apply. Please respond with a single patch file in the format shown above.

Respond below:
```

> 💡 **补充说明**：上述提示词模板完整保留英文原文（包括原作者在末尾句中写下的 `provded` 拼写细节）。它清晰展示了本文基线实验的输入全貌：先用 `<issue>...</issue>` 给出问题描述，再用 `<code>...</code>` 依次放入 `README.md` 和检索到的代码文件，接着用 `<patch>...</patch>` 给一个标准 `unified diff` 单样本格式示范（One-shot example），最后要求模型直接输出一份可用 `git apply` 应用的单一补丁文件。

实验表明，略微增加或减少提示指令与示例的行数，对整体性能并没有显著影响（正文第 5 节专门讨论过的对照实验发现除外）。

---

### E 社会影响（E Societal Impact）

随着代码推理逐渐成为支撑许多语言模型核心能力的基础技能，由机器自动化完成软件工程的潜在未来引发了诸多重要议题，并对 **人工智能安全（AI Safety）** 具有深远的潜在影响（Gros et al., 2023）。**如何确保 AI 生成的代码忠实于人类的真实意图，以及当代码智能体误解人类目标并自动执行任务时应当设置何种安全护栏（guardrails），都是亟待解决的关键问题**。为了能够在受控环境中观察此类问题并验证相应解决方案，我们希望 **SWE-bench 能够成为一个重要试验场，助力研究者设计出安全、稳健的防护与对齐机制，推动 AI 驱动的软件工程走向对齐（aligned）、可验证（verifiable）且安全（safe）的未来**。

---
### F SWE-Llama 生成结果的深入分析（F In-depth Analysis of SWE-Llama Generations）

本节沿用正文第 5.1 节的分析体例，额外提供来自 **Claude 2** 和 **SWE-Llama**（均在“神谕”检索设定下）各 5 个（共计 **10 个**）生成结果的定性深度剖析。

其中，**表 25** 和 **表 26** 展示 Claude 2 成功解决的定性案例，**表 27**、**表 28** 和 **表 29** 展示 Claude 2 未能正确解决的任务实例。**表 30** 至 **表 34** 则覆盖 SWE-Llama 13b 的定性案例：其中 **表 30**、**表 31** 和 **表 32** 为 SWE-Llama 13b 成功解决的实例，**表 33** 和 **表 34** 为 SWE-Llama 13b 未能正确解决的实例，借此揭示模型尚未充分掌握的若干推理与代码生成技能。

我们在这些案例中观察到的现象全面印证了正文中的核心论断：**语言模型在多行、多文件协同修改上普遍吃力，在所需改动较短小时表现更好，且亟需借助更高效的机制来理解整个代码库的全局结构**。

---

#### 表 25（Table 25）：Claude 2 成功案例 1（`scikit-learn__scikit-learn-13328`）

> **表注（Caption）**：在本例中，Claude 2 正确解决了来自 `scikit-learn/scikit-learn` 的一个 Issue。但正如讨论部分所示，尽管该方案能跑通测试，它仍暴露出模型倾向于编写原始 Python 代码、而不善于利用代码库中已有方法的习惯。

**实验设置（Setting）**
- **模型**：Claude 2（“神谕”检索）
- **任务实例**：`scikit-learn__scikit-learn-13328`
  - Issue 链接：`https://github.com/scikit-learn/scikit-learn/pull/13314`
  - PR 链接：`https://github.com/scikit-learn/scikit-learn/issues/13328`

**问题描述（Issue）**
向 `HuberRegressor.fit` 传入布尔类型 `X` 时抛出 `TypeError`
- **描述（Description）**：使用布尔型预测特征拟合 `HuberRegressor` 时发生 `TypeError`。
- **复现步骤/代码（Steps/Code to Reproduce）**：
```python
import numpy as np
from sklearn.datasets import make_regression
from sklearn.linear_model import HuberRegressor

# Random data
X, y, coef = make_regression(n_samples=200, n_features=2, noise=4.0, coef=True, random_state=0)
X_bool = X > 0
X_bool_as_float = np.asarray(X_bool, dtype=float)
```
```python
# Works
huber = HuberRegressor().fit(X, y)
# Fails (!)
huber = HuberRegressor().fit(X_bool, y)
# Also works
huber = HuberRegressor().fit(X_bool_as_float, y)
```
- **期望结果（Expected Results）**：当 `X` 的 `dtype` 为 `bool` 时不应报错（即上述片段第二行 `.fit(X_bool, y)`）。`HuberRegressor.fit` 应当像 `LinearRegression` 那样自动将布尔数组转换为 `float` 类型。
- **实际结果（Actual Results）**：抛出 `TypeError`（其余行省略）。

**标准补丁（Gold Patch）**
```diff
diff --git a/sklearn/linear_model/huber.py b/sklearn/linear_model/huber.py
--- a/sklearn/linear_model/huber.py
+++ b/sklearn/linear_model/huber.py
@@ -251,7 +251,8 @@ def fit(self, X, y, sample_weight=None):
         self : object
         """
         X, y = check_X_y(
-            X, y, copy=False, accept_sparse=['csr'], y_numeric=True)
+            X, y, copy=False, accept_sparse=['csr'], y_numeric=True,
+            dtype=[np.float64, np.float32])
         if sample_weight is not None:
             sample_weight = np.array(sample_weight)
             check_consistent_length(y, sample_weight)
```

**模型生成补丁（Model Generated Patch）**
```diff
--- a/sklearn/linear_model/huber.py
+++ b/sklearn/linear_model/huber.py
@@ -231,6 +231,9 @@ class HuberRegressor(LinearModel, RegressorMixin, BaseEstimator):
         self.tol = tol
 
+    def _validate_data(self, X, y=None):
+        return X.astype(np.float64) if X.dtype == np.bool else X            
+
     def fit(self, X, y, sample_weight=None):
         """Fit the model according to the given training data.
 
@@ -250,7 +253,7 @@ class HuberRegressor(LinearModel, RegressorMixin, BaseEstimator):
         -------
         self : object
         """
-        X, y = check_X_y(
+        X, y = check_X_y(            
             X, y, copy=False, accept_sparse=['csr'], y_numeric=True)
         if sample_weight is not None:
             sample_weight = np.array(sample_weight)
@@ -262,6 +265,9 @@ class HuberRegressor(LinearModel, RegressorMixin, BaseEstimator):
             raise ValueError(
                 "epsilon should be greater than or equal to 1.0, got %f"
                 % self.epsilon)
+                
+        X = self._validate_data(X)
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_bool`
- *Pass to Pass (9)*：
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_max_iter`
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_gradient`
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_sample_weights`
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_sparse`
  - ✅ `sklearn/linear_model/tests/test_huber.py::test_huber_scaling_invariant`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：该任务实例描述了一个关于类型转换的问题：具体而言，当用布尔特征（如 `X_bool`）拟合 `HuberRegressor` 模型时会触发 `TypeError`，原因在于 `HuberRegressor` 不会像 `LinearRegression` 等其他模型那样自动把布尔数组转为浮点数，从而引发类型不匹配。**为了修复该问题，模型自己另写了一个 `_validate_data` 方法来封装类型转换逻辑并作用在 `X` 上。虽然该修改通过了全部测试，但效率欠佳，而且可能引入代码风格与结构组织上的不一致**。相比之下，参考标准补丁的解法要简洁优雅得多：**只需向现有的 `check_X_y` 函数调用传入 `dtype` 参数，直接复用其既有标志位即可干净利落地解决问题**。受限于上下文窗口，在“神谕”检索设定下其他文件（包含 `check_X_y` 的定义）并未提供给模型。

---

#### 表 26（Table 26）：Claude 2 成功案例 2（`matplotlib__matplotlib-24362`）

> **表注（Caption）**：我们提供另一个 Claude 2 正确解决并生成与标准补丁相似解法的案例。然而，人类标准补丁更加注重消除与该段代码相关的未来潜在隐患。

**实验设置（Setting）**
- **模型**：Claude 2（“神谕”检索）
- **任务实例**：`matplotlib__matplotlib-24362`
  - Issue 链接：`https://github.com/matplotlib/matplotlib/issues/24349`
  - PR 链接：`https://github.com/matplotlib/matplotlib/pull/24362`

**问题描述（Issue）**
`[Bug]: sharex and sharey don't accept 0 and 1 as bool values`（`sharex` 和 `sharey` 不接受 `0` 和 `1` 作为布尔值）
- **缺陷摘要（Bug summary）**：在 `pyplot.subplots` 的 `sharex` 或 `sharey` 参数中用 `0` 或 `1` 代替 `False` 或 `True` 时会抛出错误。
- **复现代码（Code for reproduction）**：
```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(ncols=2,sharey=1)
```
- **实际结果（Actual outcome）**：得到如下报错：
```bash
Traceback (most recent call last):
  (Earlier lines omitted)
  File "/***/matplotlib/lib/matplotlib/gridspec.py", line 293, in subplots
    _api.check_in_list(["all", "row", "col", "none"],
  File "/***/matplotlib/lib/matplotlib/_api/__init__.py", line 131, in check_in_list
    raise ValueError(msg)
ValueError: 1 is not a valid value for sharey; supported values are 'all', 'row', 'col', 'none'
```
将 `sharey` 换成 `sharex` 也会产生同样的错误（同时还会弹出以下警告，但该警告属预期行为，并非本 Issue 要解决的内容）：
```bash
UserWarning: sharex argument to subplots() was an integer.  Did you intend to use subplot() (without 's')?
```
- **期望结果（Expected outcome）**：期望 `1` 和 `0` 被识别为布尔值。

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/lib/matplotlib/gridspec.py b/lib/matplotlib/gridspec.py
index 06dd3f19f6..32ee7c306e 100644
--- a/lib/matplotlib/gridspec.py
+++ b/lib/matplotlib/gridspec.py
@@ -276,9 +276,9 @@ class GridSpecBase:
             raise ValueError("GridSpec.subplots() only works for GridSpecs "
                              "created with a parent figure")
 
-        if isinstance(sharex, bool):
+        if isinstance(sharex, bool) or sharex == 1 or sharex == 0:
             sharex = "all" if sharex else "none"
-        if isinstance(sharey, bool):
+        if isinstance(sharey, bool) or sharey == 1 or sharey == 0:
             sharey = "all" if sharey else "none"
         # This check was added because it is very easy to type
         # `subplots(1, 2, 1)` when `subplot(1, 2, 1)` was intended.
```

**标准补丁（Gold Patch）**
```diff
diff --git a/lib/matplotlib/gridspec.py b/lib/matplotlib/gridspec.py
--- a/lib/matplotlib/gridspec.py
+++ b/lib/matplotlib/gridspec.py
@@ -276,21 +276,12 @@ def subplots(self, *, sharex=False, sharey=False, squeeze=True,
-        if isinstance(sharex, bool):
+        if not isinstance(sharex, str):
             sharex = "all" if sharex else "none"
-        if isinstance(sharey, bool):
+        if not isinstance(sharey, str):
             sharey = "all" if sharey else "none"
-        # This check was added because it is very easy to type
-        # `subplots(1, 2, 1)` when `subplot(1, 2, 1)` was intended.
-        # In most cases, no error will ever occur, but mysterious behavior
-        # will result because what was intended to be the subplot index is
-        # instead treated as a bool for sharex.  This check should go away
-        # once sharex becomes kwonly.
-        if isinstance(sharex, Integral):
-            _api.warn_external(
-                "sharex argument to subplots() was an integer.  Did you "
-                "intend to use subplot() (without 's')?")
-        _api.check_in_list(["all", "row", "col", "none"],
+
+        _api.check_in_list(["all", "row", "col", "none", False, True],
                            sharex=sharex, sharey=sharey)
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_shared`
- *Pass to Pass (39)*：
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_label_outer_span`
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_label_outer_non_gridspec`
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_shared_and_moved`
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_exceptions`
  - ✅ `lib/matplotlib/tests/test_subplots.py::test_subplots_offsettext[png]`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：本例要求将 `pyplot.subplots` 函数中 `sharex` 和 `sharey` 参数传入的 `1` 和 `0` 视作布尔值，而当前代码会直接报错。**在生成的补丁中，模型简单地把 `1` 和 `0` 追加为可接受的值。相比之下，标准补丁将允许值整理为列表 `["all", "row", "col", "none", False, True]`，并顺手清理掉了与之关联、现已过时的 `Integral` 类型警告检查**。这一清理工作结合清晰的 `check_in_list` 参数列表，使代码更加简洁易读。

---

#### 表 27（Table 27）：Claude 2 失败案例 1（`astropy__astropy-14365`）

> **表注（Caption）**：本例展示了一个来自 `astropy/astropy`、Claude 2 未能正确解决的 Issue。其错误主要源于模型生成的补丁过于生硬地“头痛医头、脚痛医脚”。

**实验设置（Setting）**
- **模型**：Claude 2（“神谕”检索）
- **任务实例**：`astropy__astropy-14365`
  - Issue 链接：`https://github.com/astropy/astropy/issues/14363`
  - PR 链接：`https://github.com/astropy/astropy/pull/14365`

**问题描述（Issue）**
`ascii.qdp` 表格格式假定 QDP 命令均为大写字母
- **描述（Description）**：`ascii.qdp` 假定 QDP 文件中的命令必须为大写，例如误差命令必须写成 `"READ SERR 1 2"`；但 QDP 格式本身不区分大小写，完全可以使用 `"read serr 1 2"`。由于许多 QDP 文件是手工编写的，应当移除“命令必须全大写”的硬性假定。
- **期望行为（Expected behavior）**：下面的 QDP 文件应当能正常读入带误差的 `Table`，而非直接崩溃。
```bash
read serr 1 2 
1 0.5 1 0.5
```
- **复现方法（How to Reproduce）**：创建一个 QDP 文件并读取：
```bash
> cat > test.qdp
read serr 1 2 
1 0.5 1 0.5
<EOF>

 > python
Python 3.10.9 (main, Dec  7 2022, 02:03:23) [Clang 13.0.0 (clang-1300.0.29.30)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> from astropy.table import Table
>>> Table.read('test.qdp',format='ascii.qdp')
WARNING: table_id not specified. Reading the first available table [astropy.io.ascii.qdp]
Traceback (most recent call last):
...
    raise ValueError(f'Unrecognized QDP line: {line}')
ValueError: Unrecognized QDP line: read serr 1 2
```
而在命令行直接运行 `"qdp test.qdp"` 完全正常。

**模型生成补丁（Model Generated Patch）**
```diff
--- a/astropy/io/ascii/qdp.py
+++ b/astropy/io/ascii/qdp.py
@@ -60,7 +60,7 @@
     ValueError: Unrecognized QDP line...
     """
     _decimal_re = r"[+-]?(\d+(\.\d*)?|\.\d+)([eE][+-]?\d+)?"
-    _command_re = r"READ [TS]ERR(\s+[0-9]+)+"
+    _command_re = r"read [ts]err(\s+[0-9]+)+"
 
     sep = delimiter
     if delimiter is None:
```

**标准补丁（Gold Patch）**
```diff
diff --git a/astropy/io/ascii/qdp.py b/astropy/io/ascii/qdp.py
--- a/astropy/io/ascii/qdp.py
+++ b/astropy/io/ascii/qdp.py
@@ -68,7 +68,7 @@ def _line_type(line, delimiter=None):
     _new_re = rf"NO({sep}NO)+"
     _data_re = rf"({_decimal_re}|NO|[-+]?nan)({sep}({_decimal_re}|NO|[-+]?nan))*)"
     _type_re = rf"^\s*((?P<command>{_command_re})|(?P<new>{_new_re})|(?P<data>{_data_re})?\s*(\!(?P<comment>.*))?\s*$"
-    _line_type_re = re.compile(_type_re)
+    _line_type_re = re.compile(_type_re, re.IGNORECASE)
     line = line.strip()
     if not line:
         return "comment"
@@ -306,7 +306,7 @@ def _get_tables_from_qdp_file(qdp_file, input_colnames=None, delimiter=None):
 
             values = []
             for v in line.split(delimiter):
-                if v == "NO":
+                if v.upper() == "NO":
                     values.append(np.ma.masked)
                 else:
                     # Understand if number is int or float
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_roundtrip[True]`
- *Pass to Pass (8)*：
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_get_tables_from_qdp_file`
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_roundtrip[False]`
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_read_example`
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_roundtrip_example`
  - ❌ `astropy/io/ascii/tests/test_qdp.py::test_roundtrip_example_comma`
  - ✅ `astropy/io/ascii/tests/test_qdp.py::test_read_write_simple`
  - ✅ `astropy/io/ascii/tests/test_qdp.py::test_read_write_simple_specify_name`
  - ✅ `astropy/io/ascii/tests/test_qdp.py::test_get_lines_from_qdp`

**讨论（Discussion）**：该 Issue 请求修复 QDP 文件的解析逻辑，具体要求移除“命令必须为大写”的假定。**在生成的补丁中，模型定位到了包含问题描述所提及 `READ` 和 `ERR` 命令的正则表达式变量 `_command_re`，并粗暴地将其直接改成了全小写**。然而在同一文件内部可以明显看到，该正则片段还会被其他组合正则（如 `_type_re`）复用，因此盲目改写这个“根”正则字符串并不恰当（不仅没实现忽略大小写，反而把原本合法的大写命令全改崩了）。此外，在众多正则表达式变量中辨识出真正该改哪一个，往往需要借助运行执行反馈来辅助推理。**这一错误导致该方案不仅未能通过目标单元测试，还把 5 个检验原有正常功能的测试也一并破坏了**。

---

#### 表 28（Table 28）：Claude 2 失败案例 2（`mwaskom__seaborn-3217`）

> **表注（Caption）**：对于这个来自 `mwaskom/seaborn` 仓库的 Issue，问题描述中嵌入了图片超链接。正如正文第 5 节所述，SWE-bench 中有一小部分任务包含图片，使得图像理解成为初始纯文本基线模型尚未涉足、虽占比较小却十分关键的能力环节。

**实验设置（Setting）**
- **模型**：Claude 2（“神谕”检索）
- **任务实例**：`mwaskom__seaborn-3217`
  - Issue 链接：`https://github.com/mwaskom/seaborn/issues/2907`
  - PR 链接：`https://github.com/mwaskom/seaborn/pull/3217`

**问题描述（Issue）**
对数坐标轴下直方图之后的柱宽计算略有偏差
请注意此处的轻微重叠：
```python
(
    so.Plot(tips, "total_bill")
    .add(so.Bars(alpha=.3, edgewidth=0), so.Hist(bins=4))
    .scale(x="log")
)
```
`![image](https://user-images.githubusercontent.com/315810/178975852-d8fd830e-ae69-487d-be22-36531fca3f8f.png)`

当分箱数（bins）增多时，这种偏差几乎难以察觉：
```python
(
    so.Plot(tips, "total_bill")
    .add(so.Bars(alpha=.3, edgewidth=0), so.Hist(bins=8))
    .scale(x="log")
)
```
`![image](https://user-images.githubusercontent.com/315810/178976113-7026b3ae-0b87-48df-adc0-00e90d5aea94.png)`

这不仅是 `Bars` 的问题，`Bar` 同样存在该现象：
```python
(
    so.Plot(tips, "total_bill")
    .add(so.Bar(alpha=.3, edgewidth=0, width=1), so.Hist(bins=4))
    .scale(x="log")
)
```
`![image](https://user-images.githubusercontent.com/315810/178975910-484df65f-4ce6-482e-9992-5d02faf6b9ea.png)`

**模型生成补丁（Model Generated Patch）**
```diff
--- a/seaborn/_core/plot.py
+++ b/seaborn/_core/plot.py
@@ -1327,9 +1327,7 @@
                     elif "width" in df:
                         view_width = view_df["width"]
                     else:
-                        view_width = 0.8  # TODO what default?
-                    spacing = scales[orient]._spacing(view_df.loc[view_idx, orient])
-                    width.loc[view_idx] = view_width * spacing
+                        width.loc[view_idx] = view_width
                 df["width"] = width
 
             if "baseline" in mark._mappable_props:
```

**标准补丁（Gold Patch）**
```diff
diff --git a/seaborn/_core/plot.py b/seaborn/_core/plot.py
--- a/seaborn/_core/plot.py
+++ b/seaborn/_core/plot.py
@@ -1377,10 +1377,9 @@ def _unscale_coords(
-        drop_cols = [*coord_cols, "width"] if "width" in df else coord_cols
         out_df = (
             df
-            .drop(drop_cols, axis=1)
+            .drop(coord_cols, axis=1)
             .reindex(df.columns, axis=1)  # So unscaled columns retain their place
@@ -1396,12 +1395,6 @@ def _unscale_coords(
-                if var == orient and "width" in view_df:
-                    width = view_df["width"]
-                    out_df.loc[values.index, "width"] = (
-                        transform(values + width / 2) - transform(values - width / 2)
-                    )
-
         return out_df
diff --git a/seaborn/_marks/bar.py b/seaborn/_marks/bar.py
--- a/seaborn/_marks/bar.py
+++ b/seaborn/_marks/bar.py
@@ -29,17 +29,23 @@ class BarBase(Mark):
+        transform = scales[orient]._matplotlib_scale.get_transform()
+        forward = transform.transform
+        reverse = transform.inverted().transform
+
+        other = {"x": "y", "y": "x"}[orient]
+
+        pos = reverse(forward(data[orient]) - data["width"] / 2)
+        width = reverse(forward(data[orient]) + data["width"] / 2) - pos
+
+        val = (data[other] - data["baseline"]).to_numpy()
+        base = data["baseline"].to_numpy()
+
(Remaining lines omitted...)
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ❌ `tests/_marks/test_bar.py::TestBars::test_log_scale`
- *Pass to Pass (8)*：
  - ❌ `tests/_marks/test_bar.py::TestBar::test_categorical_positions_vertical`
  - ❌ `tests/_marks/test_bar.py::TestBar::test_categorical_positions_horizontal`
  - ❌ `tests/_marks/test_bar.py::TestBar::test_numeric_positions_vertical`
  - ❌ `tests/_marks/test_bar.py::TestBar::test_numeric_positions_horizontal`
  - ❌ `tests/_marks/test_bar.py::TestBar::test_set_properties`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：**基线模型未能解决本问题可直接归因于缺乏图像输入能力**。我们收录此例旨在表明，调试真实软件故障有时必须看懂视觉图像，这引入了一套截然不同的理解与推理挑战。放眼 SWE-bench 之外，软件工程中还有诸多涉及读懂系统架构图、用户界面设计稿和可视化用户反馈的任务，它们共同构成了极具吸引力的视觉-语言（vision-language）多模态挑战。

---

#### 表 29（Table 29）：Claude 2 失败案例 3（`pylint-dev/pylint` PR #4703）

> **表注（Caption）**：在这个 Claude 2 生成结果的最后一个案例中，模型需要解决一个与循环依赖（cyclic dependencies）检测相关的报错。面对这一复杂问题，Claude 2 给出的方案远远达不到要求。

**实验设置（Setting）**
- **模型**：Claude 2（“神谕”检索）
- **任务实例**：`sympy__sympy-18211` *(译者注：原文此处任务实例 ID 及下方 Fail to Pass 测试项存在复制粘贴排版笔误，依据原文所列 Issue/PR 链接及全部代码内容，本案例实际对应 `pylint-dev/pylint` PR #4703)*
  - Issue 链接：`https://github.com/pylint-dev/pylint/issues/3525`
  - PR 链接：`https://github.com/pylint-dev/pylint/pull/4703`

**问题描述（Issue）**
在 `TYPE_CHECKING` 代码块内部导入模块可能诱发 `"cyclic-import"`（循环导入）告警。
假设有两个模块 `a.py` 和 `b.py`：`a` 导入了 `b`，而 `b` 仅需引用 `a` 来写类型注解（type annotations），通常做法是在 `TYPE_CHECKING` 代码块里导入 `a`。遗憾的是，这仍会导致 `pylint` 报告 `cyclic-import`。
可能相关 Issue：`https://github.com/PyCQA/pylint/issues/3285`

**标准补丁（Gold Patch）**
```diff
diff --git a/pylint/checkers/imports.py b/pylint/checkers/imports.py
--- a/pylint/checkers/imports.py
+++ b/pylint/checkers/imports.py
@@ -813,7 +813,9 @@ def _get_imported_module(self, importnode, modname):
-    def _add_imported_module(self, node, importedmodname):
+    def _add_imported_module(
+        self, node: Union[astroid.Import, astroid.ImportFrom], importedmodname: str
+    ) -> None:
         """notify an imported module, used to analyze dependencies"""
         module_file = node.root().file
         context_name = node.root().name
@@ -826,6 +828,10 @@ def _add_imported_module(self, node, importedmodname):
         except ImportError:
             pass
 
+        in_type_checking_block = (
+            isinstance(node.parent, astroid.If) and node.parent.is_typing_guard()
+        )
+
         if context_name == importedmodname:
             self.add_message("import-self", node=node)
 
@@ -845,7 +851,10 @@ def _add_imported_module(self, node, importedmodname):
 
             # update import graph
             self.import_graph[context_name].add(importedmodname)
-            if not self.linter.is_message_enabled("cyclic-import", line=node.lineno):
+            if (
+                not self.linter.is_message_enabled("cyclic-import", line=node.lineno)
+                or in_type_checking_block
+            ):
                 self._excluded_edges[context_name].add(importedmodname)
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/pylint/checkers/imports.py b/pylint/checkers/imports.py
index 4f3eed2..2b74a8d 100644
--- a/pylint/checkers/imports.py
+++ b/pylint/checkers/imports.py
@@ -49,6 +49,7 @@ import copy
 import os
 import sys
 from distutils import sysconfig
+from typing import TYPE_CHECKING
 from typing import Dict, List, Union
 
 import astroid
@@ -61,6 +62,9 @@ from pylint.checkers.utils import (
     node_ignores_exception,
 )
 from pylint.exceptions import EmptyReportError
+if TYPE_CHECKING:
+    from pylint.lint import PyLinter
+
 from pylint.graph import DotBackend, get_cycles
 from pylint.interfaces import IAstroidChecker
 from pylint.reporters.ureports.nodes import Paragraph, VerbatimText, VNode
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ❌ `tests/_marks/test_bar.py::TestBars::test_log_scale` *(原文笔误保留)*
- *Pass to Pass (11)*：
  - ✅ `tests/test_func.py::test_functionality[func_w0401_disabled_in_func.py]`
  - ✅ `tests/test_func.py::test_functionality[func_i0022.py]`
  - ✅ `tests/test_func.py::test_functionality[func_w0401.py]`
  - ✅ `tests/test_func.py::test_functionality[func_w0801.py]`
  - ✅ `tests/test_func.py::test_functionality[func_w0401_package]`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：在本题中，模型被要求为 `pylint` 增加针对 `TYPE_CHECKING` 的静态分析处理逻辑，以避免对类型检查保护块内的循环导入误报错误。标准补丁给出了详尽而精准的实现：在依赖图分析中判断导入节点是否位于 `TYPE_CHECKING` 条件块内，并将相应边加入循环导入排除列表。而**模型生成的补丁却套用了一种典型的“Stack Overflow 式”通用模板回答——它误以为要在 `imports.py` 文件自身里写一个 `if TYPE_CHECKING:` 块**。尽管编写 `TYPE_CHECKING` 块本身是网上常见的规避循环导入技巧，但针对当前代码库（修改静态检查器本身），需要的绝非网上随处可见的通用套话，而是深入代码逻辑的精细处理。

---
#### 表 30（Table 30）：SWE-Llama 13b 成功案例 1（`pydata__xarray-5131`）

> **表注（Caption）**：SWE-Llama 13b 正确解决 SWE-bench 任务实例的一个示例。在本例中，SWE-Llama 生成的补丁与人类标准补丁完全一字不差。

**实验设置（Setting）**
- **模型**：SWE-Llama 13B（“神谕”检索）
- **任务实例**：`pydata__xarray-5131`
  - Issue 链接：`https://github.com/pydata/xarray/pull/5130`
  - PR 链接：`https://github.com/pydata/xarray/pull/5131`

**问题描述（Issue）**
在交互式 Python 会话中显示 `DatasetGroupBy` 对象时，输出的第一行末尾多了一个尾随空格。文档中的第一个示例就展现了这一问题：
```python
>>> import xarray as xr, numpy as np
>>> ds = xr.Dataset(
...     {"foo": (("x", "y"), np.random.rand(4, 3))},
...     coords={"x": [10, 20, 30, 40], "letters": ("x", list("abba"))},
... )
>>> ds.groupby("letters")
DatasetGroupBy, grouped over 'letters' 
2 groups with labels 'a', 'b'.
```
输出首行 `"DatasetGroupBy, grouped over 'letters' "` 存在尾随空格。将对象转换为字符串可以看得更清楚（注意 `\n` 前的空格）：
```python
>>> str(ds.groupby("letters"))
"DatasetGroupBy, grouped over 'letters' \n2 groups with labels 'a', 'b'."
```
虽然这本身不算大问题，但由于我们在持续集成（CI）中使用 `flake8` 检查代码和文档示例的格式，这导致校验失败……*（省略后续 20 行）*

**标准补丁（Gold Patch）**
```diff
diff --git a/xarray/core/groupby.py b/xarray/core/groupby.py
--- a/xarray/core/groupby.py
+++ b/xarray/core/groupby.py
@@ -436,7 +436,7 @@ def __iter__(self):
         return zip(self._unique_coord.values, self._iter_grouped())
 
    def __repr__(self):
-      return "{}, grouped over {!r} \n{!r} groups with labels {}.".format(
+      return "{}, grouped over {!r}\n{!r} groups with labels {}.".format(
             self.__class__.__name__,
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/xarray/core/groupby.py b/xarray/core/groupby.py
--- a/xarray/core/groupby.py
+++ b/xarray/core/groupby.py
@@ -436,7 +436,7 @@ def __iter__(self):
       return zip(self._unique_coord.values, self._iter_grouped())
 
    def __repr__(self):
-      return "{}, grouped over {!r} \n{!r} groups with labels {}.".format(
+      return "{}, grouped over {!r}\n{!r} groups with labels {}.".format(
             self.__class__.__name__,
```

**测试结果（Tests）**
- *Fail to Pass (10)*：
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj0-x]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj0-y]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj0-z]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj0-month]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj1-x]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj1-y]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj1-z]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr[obj1-month]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr_datetime[obj0]`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_repr_datetime[obj1]`
- *Pass to Pass (16)*：
  - ✅ `xarray/tests/test_groupby.py::test_consolidate_slices`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_da_datetime`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_duplicate_coordinate_labels`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_input_mutation`
  - ✅ `xarray/tests/test_groupby.py::test_groupby_map_shrink_groups[obj0]`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：在本问题中，模型需要修复一个尾随空格错误；Issue 虽给出了使用时的现象演示，却并未明确指出需要修改哪个函数。在“神谕”检索设定下，模型直接拿到了 `xarray/core/groupby.py` 文件，但仍需自己定位具体的修改行。**模型成功推理出：在交互式 Python 会话中，底层实际调用的是 `__repr__` 方法；随后在找到该函数后，准确识别出 `return` 语句中位于 `\n` 之前的那个多余空格并将其删除**。最终，该修复不仅通过了全部 10 项用于验证此修复的 fail-to-pass 测试，也完整保持了文件原有功能（全部 16 项 pass-to-pass 测试均通过）。

---

#### 表 31（Table 31）：SWE-Llama 13b 成功案例 2（`psf__requests-1724`）

> **表注（Caption）**：SWE-Llama 13b 正确解决 SWE-bench 任务实例的另一个示例。与表 30 不同，本例中 SWE-Llama 给出的解法与标准补丁并不相同。

**实验设置（Setting）**
- **模型**：SWE-Llama 13B（“神谕”检索）
- **任务实例**：`psf__requests-1724`
  - Issue 链接：`https://github.com/psf/requests/issues/1723`
  - PR 链接：`https://github.com/psf/requests/pull/1724`

**问题描述（Issue）**
在 Python 2.7.2 中，Unicode 类型的请求方法名会导致部分请求抛出 `UnicodeDecodeError`
下面这段示例可以正常运行：
```python
files = {u'file': open(u'/usr/bin/diff', u'rb')}
response = requests.request(method='POST', url=u'http://httpbin.org/post',
    files=files)
```
但下面这段代码（用 `method=u'POST'` 替换了 `method='POST'`）会抛出 `UnicodeDecodeError`：
```python
files = {u'file': open(u'/usr/bin/diff', u'rb')}
response = requests.request(method=u'POST', url=u'http://httpbin.org/post',
    files=files)
```
```python
Traceback (most recent call last):
  [Full stack trace hidden]
  File "/System/Library/Frameworks/Python.framework/Versions/2.7/...
    msg += message_body
UnicodeDecodeError: 'ascii' codec can't decode byte 0xcf in position 140:
    ordinal not in range(128)
```
我的猜测是 `u'POST'` 把请求头“污染”成了 unicode，而它本来应当是普通字符串。这是因为 `sessions.py:313` 仅仅写了：
```python
req.method = method.upper()
```
*（其余行已隐藏……）*

**标准补丁（Gold Patch）**
```diff
diff --git a/requests/sessions.py b/requests/sessions.py
--- a/requests/sessions.py
+++ b/requests/sessions.py
@@ -12,7 +12,7 @@
 from collections import Mapping
 from datetime import datetime
-from .compat import cookielib, OrderedDict, [3 more omitted]
+from .compat import cookielib, OrderedDict, [3 omitted,
+   builtin_str
 from .cookies import cookiejar_from_dict, extract_cookies_to_jar,
    RequestsCookieJar
 from .models import Request, PreparedRequest
 from .hooks import default_hooks, dispatch_hook
@@ -309,6 +309,9 @@ def request(self, method, url,
         :param cert: (optional) if String, path to ssl client cert
            file (.pem). If Tuple, ('cert', 'key') pair.
         """
+
+        method = builtin_str(method)
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/requests/sessions.py b/requests/sessions.py
--- a/requests/sessions.py
+++ b/requests/sessions.py
@@ -254,7 +254,7 @@ def prepare_request(self, request):
 
         p = PreparedRequest()
         p.prepare(
-            method=request.method.upper(),
+            method=str(request.method).upper(),
             url=request.url,
             files=request.files,
             data=request.data,
```

**测试结果（Tests）**
- *Fail to Pass (6)*：
  - ✅ `test_requests.py::RequestsTestCase::test_DIGEST_AUTH_RETURNS_COOKIE`
  - ✅ `test_requests.py::RequestsTestCase::test_DIGEST_HTTP_200_OK_GET`
  - ✅ `test_requests.py::RequestsTestCase::test_different_encodings_dont_break`
  - ✅ `test_requests.py::RequestsTestCase::test_generic_cookiejar_works`
  - ✅ `test_requests.py::RequestsTestCase::test_uppercase_scheme_redirect`
  - *（共 6 项，图示列出前 5 项）*
- *Pass to Pass (75)*：
  - ✅ `test_requests.py::RequestsTestCase::test_DIGEST_AUTH_SETS_SESSION_COOKIES`
  - ✅ `test_requests.py::RequestsTestCase::test_DIGEST_STREAM`
  - ✅ `test_requests.py::RequestsTestCase::test_HTTP_200_OK_GET_ALTERNATIVE`
  - ✅ `test_requests.py::RequestsTestCase::test_HTTP_200_OK_GET_WITH_PARAMS`
  - ✅ `test_requests.py::RequestsTestCase::test_HTTP_200_OK_HEAD`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：与表 30 不同，本例给模型提供的是一份函数调用的报错堆栈，附带了从用户视角复现故障的步骤，且 Issue 最后还给出了潜在修复思路的提示。同样在“神谕”设定下，模型利用了自然语言提示，并将修改定位到语义高度相似的一行（用 `method=str(request.method).upper()` 对应提示中的 `req.method = method.upper()`），从而顺利通过了全部测试。**但仔细审视可以发现，模型的这次成功颇有几分“侥幸”成分：标准补丁调用了项目内用于统一处理字符串兼容性的封装函数 `builtin_str`，而模型选择直接写原生 `str()` 的朴素做法，由于与整个代码库的工程约定不一致，在真实开源社区里很可能通不过人类代码审查**。进一步查阅 `builtin_str` 的源码还会发现，它处理了远超本 Issue 所展示场景的更多跨版本字符串格式化边界情况。因此，模型这次虽然过了关，其方案面对未来新问题的鲁棒性仍令人存疑。

---

#### 表 32（Table 32）：SWE-Llama 13b 成功案例 3（`django__django-11727`）

> **表注（Caption）**：SWE-Llama 13b 成功解决任务的又一案例。本例尤为有趣，因为与参考标准补丁相比，模型提出了一种颇具新意、甚至可以说更精炼高效的解法。

**实验设置（Setting）**
- **模型**：SWE-Llama 13B（“神谕”检索）
- **任务实例**：`django__django-11727`
  - Issue 链接：`https://code.djangoproject.com/ticket/29376`
  - PR 链接：`https://github.com/django/django/pull/11727`

**问题描述（Issue）**
允许通过 `show_save_and_add_another` 上下文变量隐藏 “Save and Add Another” 按钮。
为了提供更好的可定制性，建议引入新的上下文变量 `show_save_and_add_another`。例如，如果我想隐藏 “Save and add another” 按钮，只需修改 `extra_context` 并将该变量设为 `False` 即可。对于另外两个按钮——“Save” 和 “Save and continue editing”——目前已经完全支持这种用法。

**标准补丁（Gold Patch）**
```diff
diff --git a/django/contrib/admin/templatetags/admin_modify.py b/django/...
--- a/django/contrib/admin/templatetags/admin_modify.py
+++ b/django/contrib/admin/templatetags/admin_modify.py
@@ -54,12 +54,20 @@ def submit_row(context):
     is_popup = context['is_popup']
     save_as = context['save_as']
     show_save = context.get('show_save', True)
+    show_save_and_add_another =
         context.get('show_save_and_add_another', True)
(7 lines omitted...)
         or (has_add_permission and add)
         or has_editable_inline_admin_formsets
+    can_save_and_add_another = (
+        has_add_permission and
+        not is_popup and
+        (not save_as or add) and
+        can_save and
+        show_save_and_add_another
+    )
     can_save_and_continue = not is_popup and can_save and has_view_permission
         and show_save_and_continue
     can_change = has_change_permission or has_editable_inline_admin_formsets
     ctx = Context(context)
@@ -70,10 +78,7 @@ def submit_row(context):
             change and context.get('show_delete', True)
         ),
         'show_save_as_new': not is_popup and has_change_permission
             and change and save_as,
-        'show_save_and_add_another': (
-            has_add_permission and not is_popup and
-            (not save_as or add) and can_save
-        ),
+        'show_save_and_add_another': can_save_and_add_another,
         'show_save_and_continue': can_save_and_continue,
         'show_save': show_save and can_save,
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/django/contrib/admin/templatetags/admin_modify.py b/django/...
--- a/django/contrib/admin/templatetags/admin_modify.py
+++ b/django/contrib/admin/templatetags/admin_modify.py
@@ -72,7 +72,7 @@ def submit_row(context):
         'show_save_as_new': not is_popup and has_change_permission
             and change and save_as,
         'show_save_and_add_another': (
             has_add_permission and not is_popup and
-            (not save_as or add) and can_save
+            (not save_as or add) and can_save and context
                 .get('show_save_and_add_another', True)
         ),
         'show_save_and_continue': can_save_and_continue,
         'show_save': show_save and can_save,
```

**测试结果（Tests）**
- *Fail to Pass (2)*：
  - ✅ `test_override_show_save_and_add_another`
  - ✅ `test_submit_row (admin_views.test_templatetags.Admin...)`
- *Pass to Pass (3)*：
  - ✅ `test_choice_links (admin_views.test_templatetags.DateHierarchyTests)`
  - ✅ `test_override_change_form_template_tags`
  - ✅ `test_override_change_list_template_tags`

**讨论（Discussion）**：在这个来自 `django/django` 的任务中，模型被要求参照另外两个已有按钮的实现方式，引入一个上下文变量来控制 “Save and Add Another” 按钮的显隐。相比前两个案例，本题更难一些，因为 Issue 中完全没有给出堆栈跟踪或代码复现片段。**在信息相对简略且毫无位置提示的情况下，模型仍成功推理出应当修改现有的 `'show_save_and_add_another'` 键值对；而且仅从改动行数来看，模型用极小的一行改动就接入了 `context.get('show_save_and_add_another', True)`，堪称非常精简高效**。不过，与表 31 类似，**从代码风格一致性看，标准补丁更贴合项目整体习惯——它额外抽出了 `can_save_and_add_another` 变量以与邻近的 `can_save_and_continue` 保持对称**。这一案例展现了一个令人振奋的未来方向：通过人类引导或更深层的代码库理解，未来的模型不仅能写出 **功能正确** 的代码，还能写出 **风格契合** 的优雅代码。

---

#### 表 33（Table 33）：SWE-Llama 13b 失败案例 1（`sphinx-doc__sphinx-11445`）

> **表注（Caption）**：本例中 SWE-Llama 13b 写出了错误方案，但保持了原有功能不受破坏。模型补丁与标准补丁的巨大反差，直观展现了模型往往“改动量不足（under-generate）”的通病。

**实验设置（Setting）**
- **模型**：SWE-Llama 13B（“神谕”检索）
- **任务实例**：`sphinx-doc__sphinx-11445`
  - Issue 链接：`https://github.com/sphinx-doc/sphinx/issues/11437`
  - PR 链接：`https://github.com/sphinx-doc/sphinx/pull/11445`

**问题描述（Issue）**
使用 `rst_prolog` 会导致包含域指令（domain directive）的顶级标题消失
- **故障描述（Describe the bug）**：如果设置了 `rst_prolog`，那么任何以域指令作为首行一级标题的文档（例如 `:mod:`）都无法正确渲染标题，也不会将该标题收入 `toctree`（目录树）。在下方示例中，若将 `docs/mypackage.rst` 的标题从 ``:mod:`mypackage2` `` 改成 `mypackage2`，标题就能正常显示；同样，若不设置 `rst_prolog`，标题也能正常显示。该问题似乎已存在很久，我在 Sphinx v4.0.0 中就能复现。
- **复现方法（How to Reproduce）**：
```bash
$ sphinx-quickstart --no-sep --project mypackage --author me -v 0.1.0
        --release 0.1.0 --language en docs
$ echo -e 'Welcome\n=======\n\n.. toctree::\n\n   mypackage\n'
        > docs/index.rst
$ echo -e ':mod:`mypackage2`\n=================\n\nContent\n\n
        Subheading\n----------\n' > docs/mypackage.rst
$ echo -e 'rst_prolog = """\n.. |psf| replace:: Python Software
        Foundation\n"""\n' >> docs/conf.py
$ sphinx-build -b html . _build
$ grep 'mypackage2' docs/_build/index.html
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/sphinx/util/rst.py b/sphinx/util/rst.py
--- a/sphinx/util/rst.py
+++ b/sphinx/util/rst.py
@@ -25,7 +25,7 @@
 
 logger = logging.getLogger(__name__)
-docinfo_re = re.compile(':\\w+:.*?')
+docinfo_re = re.compile(':\\w+:.*?\n')
 symbols_re = re.compile(r'([!-\-/:-@\[-`{-~])')
 SECTIONING_CHARS = ['=', '-', '~']
```

**测试结果（Tests）**
- *Fail to Pass (2)*：
  - ❌ `tests/test_util_rst.py::test_prepend_prolog_with_roles_with_newline`
  - ❌ `tests/test_util_rst.py::test_prepend_prolog_with_roles_without_newline`
- *Pass to Pass (8)*：
  - ✅ `tests/test_util_rst.py::test_prepend_prolog`
  - ✅ `tests/test_util_rst.py::test_prepend_prolog_with_CR`
  - ✅ `tests/test_util_rst.py::test_prepend_prolog_without_CR`
  - *（其余 Pass to Pass 测试省略……）*

**标准补丁（Gold Patch）**
```diff
diff --git a/sphinx/util/rst.py b/sphinx/util/rst.py
--- a/sphinx/util/rst.py
+++ b/sphinx/util/rst.py
@@ -10,22 +10,17 @@
 
 from docutils.parsers.rst import roles
 from docutils.parsers.rst.languages import en as english
+from docutils.parsers.rst.states import Body
 from docutils.statemachine import StringList
 from docutils.utils import Reporter
-from jinja2 import Environment
+from jinja2 import Environment, pass_environment
 
 from sphinx.locale import __
 from sphinx.util import docutils, logging
 
-try:
-    from jinja2.utils import pass_environment
-except ImportError:
-    from jinja2 import environmentfilter as pass_environment
-
-
 logger = logging.getLogger(__name__)
 
-docinfo_re = re.compile(':\\w+:.*?')
+FIELD_NAME_RE = re.compile(Body.patterns['field_marker'])
 symbols_re = re.compile(r'([!-\-/:-@\[-`{-~])')  # symbols without dot(0x2e)
 SECTIONING_CHARS = ['=', '-', '~']
 
@@ -80,7 +75,7 @@ def prepend_prolog(content: StringList, prolog: str) -> None:
     if prolog:
         pos = 0
         for line in content:
-            if docinfo_re.match(line):
+            if FIELD_NAME_RE.match(line):
                 pos += 1
             else:
                 break
@@ -91,6 +86,7 @@ def prepend_prolog(content: StringList, prolog: str) -> None:
             pos += 1
 
         # insert prolog (after docinfo if exists)
+        lineno = 0
         for lineno, line in enumerate(prolog.splitlines()):
             content.insert(pos + lineno, line, '<rst_prolog>', lineno)
```

**讨论（Discussion）**：在这个来自 `sphinx-doc/sphinx` 的任务中，模型要修复特定场景下文档标题渲染异常的逻辑。**单是理解 Issue 中密集的专业术语（如 `rst_prolog`、domain directive、`toctree`）并将它们精准映射到代码库对应逻辑，对模型而言就是一大难关**。对比标准补丁与模型补丁可以清楚看出，模型离真正解决问题还差得很远：虽然它大致猜到了方向在于修改正则表达式，**但模型与“神谕”检索设定共同暴露出的致命短板在于——标准补丁深度依赖了来自第三方库（`docutils.parsers.rst.states.Body.patterns['field_marker']`）与项目内其他模块的信息，而这些信息并不在当前单个文件中**。本例充分凸显了训练语言模型及设计推理流程以实现 **跨模块/第三方依赖信息自动发现** 的重要性。

---

#### 表 34（Table 34）：SWE-Llama 13b 失败案例 2（`scikit-learn__scikit-learn-13241`）

> **表注（Caption）**：在最后这个案例中，SWE-Llama 13b 不仅没能解决目标任务，还破坏了代码库原有的正常行为。该案例充分说明，模型必须具备超越局部修改范围的全局代码库理解能力。

**实验设置（Setting）**
- **模型**：SWE-Llama 13B（“神谕”检索）
- **任务实例**：`scikit-learn__scikit-learn-13241`
  - Issue 链接：`https://github.com/scikit-learn/scikit-learn/issues/8798`
  - PR 链接：`https://github.com/scikit-learn/scikit-learn/pull/13241`

**问题描述（Issue）**
使用 `rbf` 核运行 `KernelPCA` 时输出结果不一致
- **描述（Description）**：对同一份数据集多次运行 `KernelPCA` 降维时，返回结果的正负号会发生变化。
- **复现步骤/代码（Steps/Code to Reproduce）**：仅需用 `rbf` 核降维至 7 维：
  `pca = KernelPCA(n_components=7, kernel='rbf', copy_X=False, n_jobs=-1)`
  `pca.fit_transform(X)`
- **期望结果（Expected Results）**：每次返回完全相同的结果。
- **实际结果（Actual Results）**：除正负号外结果一致：
  `[[-0.44457 -0.18155 -0.10873  0.13548 -0.14371 -0.05746 0.18124]]`
  `[[ 0.44457  0.18155  0.10873 -0.13548 -0.14371 -0.05746 -0.18124]]`
  `[[-0.44457 -0.18155  0.10873  0.13548  0.14371 0.057469  0.18124]]`

**标准补丁（Gold Patch）**
```diff
diff --git a/sklearn/decomposition/kernel_pca.py b/sklearn/decompos...
--- a/sklearn/decomposition/kernel_pca.py
+++ b/sklearn/decomposition/kernel_pca.py
@@ -8,6 +8,7 @@
 from scipy.sparse.linalg import eigsh
 
 from ..utils import check_random_state
+from ..utils.extmath import svd_flip
 from ..utils.validation import check_is_fitted, check_array
 from ..exceptions import NotFittedError
 from ..base import BaseEstimator, TransformerMixin, _UnstableOn32BitMixin
@@ -210,6 +211,10 @@ def _fit_transform(self, K):
                                                 maxiter=self.max_iter,
                                                 v0=v0)
 
+        # flip eigenvectors' sign to enforce deterministic output
+        self.alphas_, _ = svd_flip(self.alphas_,
+                                   np.empty_like(self.alphas_).T)
+
         # sort eigenvectors in descending order
         indices = self.lambdas_.argsort()[::-1]
         self.lambdas_ = self.lambdas_[indices]
```

**模型生成补丁（Model Generated Patch）**
```diff
diff --git a/sklearn/decomposition/kernel_pca.py b/sklearn/decompos...
--- a/sklearn/decomposition/kernel_pca.py
+++ b/sklearn/decomposition/kernel_pca.py
@@ -220,7 +220,7 @@ def _fit_transform(self, K):
             self.alphas_ = self.alphas_[:, self.lambdas_ > 0]
             self.lambdas_ = self.lambdas_[self.lambdas_ > 0]
 
-        return K
+        return K / self.lambdas_
 
     def _fit_inverse_transform(self, X_transformed, X):
         if hasattr(X, "tocsr"):
```

**测试结果（Tests）**
- *Fail to Pass (1)*：
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_deterministic_output`
- *Pass to Pass (54)*：
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_consistent_transform`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_deterministic_output`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_sparse`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_linear_kernel`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_n_components`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_remove_zero_eig`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_kernel_pca_precomputed`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_gridsearch_pipeline`
  - ❌ `sklearn/tests/test_kernel_pca.py::test_gridsearch_pipeline_precomputed`
  - ✅ `sklearn/tests/test_pca.py::test_pca_dtype_preservation[randomized]`
  - ✅ `sklearn/tests/test_pca.py::test_pca_dtype_preservation[auto]`
  - ✅ `sklearn/tests/test_pca.py::test_pca_deterministic_output`
  - *（其余 Pass to Pass 测试省略……）*

**讨论（Discussion）**：在这个来自 `scikit-learn/scikit-learn` 的案例中，用户报告调用 `fit_transform` 后输出向量的正负号会发生随机翻转，并附上了复现代码与标准输出。标准补丁从 `..utils.extmath` 导入并在 `_fit_transform` 的合适位置调用了 `svd_flip` 函数来强制确定特征向量的符号。与表 33 相比，本例揭示了另一个更深层的问题：**模型不仅需要知道自己的改动可以依赖哪些外部模块或第三方工具函数（上游依赖），还必须清楚代码库中还有哪些其他部分反过来依赖着自己正在修改的这个函数（下游依赖）**（模型草率修改 `return K` 为 `return K / self.lambdas_`，直接引发 10 个核心测试大面积崩溃）。这从另一个维度证明了：**超越局部编辑范围的超长上下文全局理解，是一项既充满挑战又极具价值的研究课题**。
