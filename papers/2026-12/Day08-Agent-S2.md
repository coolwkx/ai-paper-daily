# [Day 08] Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents

- **论文原文**：Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents (COLM 2025 / arXiv 2025.04)
- **作者 / 机构**：Saaket Agashe, Kyle Wong, Vincent Tu, Jiachen Yang, Ang Li, Xin Eric Wang（Simular Research、UC Santa Cruz 等）
- **论文链接**：https://arxiv.org/abs/2504.00906
- **开源代码**：有 — [simular-ai/Agent-S](https://github.com/simular-ai/Agent-S)
- **类型**：近期前沿
- **所属模块**：GUI Agent（Computer Use Agent 架构与协调规划）
- **阅读日期**：2026-12-09
- **个人难度反馈**：待填写（太基础 / 刚刚好 / 偏硬核）

---

## 1. 破冰速览（小白视角）

- **一句话总结**：别再幻想靠一个“全能大模型”包打电脑操作天下——Agent S2 把计算机操控拆成**通才大脑（Generalist Planner）**与**专才手眼（Mixture-of-Grounding Specialists）**，再配合每完成一个子目标就主动重规划的**前瞻式分层规划（PHP）**，在 OSWorld、WindowsAgentArena 和 AndroidWorld 上全面刷新 SOTA。
- **解决什么痛点**：
  1. **单模型定位不准（Grounding Bottleneck）**：通用多模态大模型（如 Claude、GPT-4o）很会拆解任务，但在密集界面、细小图标、长段文字选区、复杂表格单元格里，直接输出像素坐标经常点歪。
  2. **专才模型规划太短视（Short-Horizon Tunnel Vision）**：端到端微调出来的原生 GUI 模型（如 UI-TARS）点得准，但长程多应用协同规划与突发弹窗恢复能力弱。
  3. **传统规划过于“被动”（Reactive Replanning）**：以往系统往往“只有报错/卡死才重规划”，但在真实操作系统里，哪怕上一步成功了，屏幕状态也可能悄悄变化（弹窗、焦点丢失、页面跳转），按旧剧本硬走必翻车。
- **直觉类比**：
  想象一台**外科手术团队** vs 一个**单打独斗的全科医生**：
  - **通才 Manager（主刀医生）**负责看全局病历、动态调整手术阶段；
  - **Worker（执行医生）**负责当下这一步的具体操作意图；
  - **Mixture-of-Grounding（专科器械组）**则按场景路由：需要找按钮图标就叫“视觉影像科”（Visual Grounding），需要精准划选某段文字就叫“OCR 文字定位组”（Textual Grounding），需要批量改 Excel/LibreOffice 单元格就走“结构化直连通道”（Structural Grounding via UNO/API）；
  - 每做完一个小步骤，团队不是“等出事再改方案”，而是像**手机实时导航**一样，每过一个路口就根据最新路况（当前屏幕截图）重新校准后续路线（Proactive Replanning）。
- **为什么值得读**：
  1. **直接承接 Day 06（ScreenSpot-Efficiency）**：Day 06 从评测视角剖析了 GUI Grounding 的精度与延迟权衡；Agent S2 则从**系统架构视角**给出工业级答案——如何通过“混合定位路由 + 通用推理分离”打破单模型的性能天花板。
  2. **对 Agent 开发的通用范式价值**：它证明了在复杂多模态长程任务中，**Compositional（组合式通才-专才架构）** 往往比等待一个完美 Monolithic（单体）大模型更快落地、上限更高、且各模块可独立热插拔升级。

---

## 2. 技术脉络（前后引文定位）

- **前世（Backward Lineage）**：
  - **Agent S（Agent S1, Agashe et al., 2024, `arXiv:2410.08164`）**：确立了面向操作系统操控的经验增强分层规划（Experience-Augmented Hierarchical Planning）以及 **Episodic Memory（情景记忆）+ Narrative Memory（叙事记忆）** 架构，通过 Agent-Computer Interface (ACI) 让通用模型像人类一样操作 OS，但仍受限于早期定位精度与偏静态/被动式的子目标执行。
  - **两条对立基线路线**：
    1. **通用闭源 CUA 路线**（如 Claude 3.7 Sonnet Computer Use、OpenAI CUA / Operator）：推理规划强，但纯像素精确定位与结构化文档交互存在短板；
    2. **端到端原生 GUI 专才路线**（如 OS-Atlas、UGround、UI-TARS-72B-DPO）：专攻屏幕感知与点击定位，但长程复杂跨应用推理易偏航。
- **今生（Core Delta）**：
  1. **Mixture-of-Grounding (MoG，混合定位专家路由)**：不再把所有界面操作都硬塞给单一视觉模型，而是根据动作语义，动态路由给**视觉定位专家（Visual）**、**文本 OCR 定位专家（Textual）**或**结构化接口专家（Structural）**。
  2. **Proactive Hierarchical Planning (PHP，前瞻式分层规划)**：区别于“失败才触发”的 Reactive Replanning，PHP 在**每次子目标完成之后（无论成功与否）**都结合当前最新屏幕观测，在 Manager 与 Worker 两个时间尺度上主动重校准规划，自然支持错误回溯修正（Backward Correction）与环境扰动适应。
- **后世（Forward Impact）**：
  - **通用-专才解耦范式（Planner-Grounder Separation）**成为后续 OS Agent 工程框架（如 Simular Agent-S 系列、各类企业级 RPA+LLM 桌面代理）的主流标准设计：规划侧可直接跟进最新推理模型，定位侧可无缝替换为更轻量高速的 Grounding 小模型。
  - 同时也催生了后续研究对“通信开销与多模型调度延迟”的反思（呼应 Day 06 的效率评测趋势，以及 UI-TARS-2 等通过 Multi-Turn RL 将规划与定位重新内化进统一策略的路线之争）。

---

## 3. 核心方法拆解（工程师视角）

### 整体架构与运行流水线（Mermaid）

```mermaid
flowchart TB
    U["用户指令 Q + 历史经验记忆<br/>(Narrative & Episodic Memory)"] --> M["Generalist Manager (M)<br/>高层次战略规划：生成 / 主动重规划 Subgoal 序列"]
    
    Obs["当前环境观测 O_t<br/>(屏幕截图 + 状态上下文)"] --> M
    M -->|"下发当前子目标 g_k"| W["Generalist Worker (W)<br/>低层次战术执行：决定当前原子操作意图"]
    Obs --> W

    W -->|"输出动作类型与目标描述"| R{"Mixture-of-Grounding<br/>路由决策"}
    
    R -->|"按钮 / 图标 / 通用控件"| E1["Visual Grounding Expert<br/>(如 UI-TARS-72B-DPO)<br/>输出像素坐标 (x, y)"]
    R -->|"长文本选中 / 精确字词定位"| E2["Textual Grounding Expert<br/>(OCR 工具，如 Tesseract)<br/>定位起止字符坐标"]
    R -->|"电子表格 / 文档结构操作"| E3["Structural Grounding Expert<br/>(如 LibreOffice UNO / 代码接口)<br/>直接执行结构化操作"]

    E1 & E2 & E3 --> ACI["OS / Mobile 执行环境<br/>(Mouse / Keyboard / API)"]
    ACI -->|"产生新观测 O_{t+1}"| Check{"子目标结束 / 状态变化?"}
    Check -->|"子目标内下一步"| W
    Check -->|"子目标完成或异常<br/>(Proactive Replan)"| M
```

### 关键机制详解

#### 1. 通才-专才组合架构（Compositional Generalist-Specialist Architecture）
Agent S2 明确反对“Single Monolithic Model（单个大模型硬扛所有认知任务）”，而是将认知职责按**“抽象推理 vs 精确定位”**拆解：
- **Generalist（通才，如 Claude 3.7 Sonnet / GPT-4o）**：负责任务理解、跨应用逻辑推理、异常判断以及结合经验记忆（Narrative / Episodic Memory）制定与修正计划。
- **Specialist（专才）**：只负责在通才已经决定“要干什么”之后，把“点哪里 / 怎么操作这个控件”做到极致准确。

#### 2. Mixture-of-Grounding (MoG，混合定位机制)
GUI 上的元素形态差异极大，单一模型用同一种模态去定位必然存在盲区。MoG 将底层交互定位拆分为三类互补专家：
1. **Visual Grounding Expert（视觉定位专家）**：
   - 典型实现：开源原生 GUI 定位/动作模型（论文中采用如 **UI-TARS-72B-DPO**）。
   - 适用场景：图标按钮、菜单栏、弹窗开关、视觉元素等无法纯靠文字描述精准对齐的控件，输入截图与语义描述，返回精确像素坐标 $(x, y)$。
2. **Textual Grounding Expert（文本定位专家）**：
   - 典型实现：基于 OCR 的文本定位引擎（如 **Tesseract**）。
   - 适用场景：文档编辑中“从词 A 选中到词 B”、长段落光标插入、文本高亮与复制。纯视觉模型直接预测文本起止像素往往偏移几个字符，而 OCR 边界框能给出字符级的精确坐标，大幅减少拖拽选区失误。
3. **Structural Grounding Expert（结构化定位专家）**：
   - 典型实现：直接对接应用底层结构化协议或编程接口（例如在 LibreOffice Calc 等表格场景中使用 **UNO — Universal Network Objects** 接口）。
   - 适用场景：密密麻麻的电子表格单元格定位、批量行列读写。比起用鼠标在几十个小格子里盲点并数行列号，结构化接口能做到 100% 确定性寻址。

#### 3. Proactive Hierarchical Planning (PHP，前瞻式分层规划)
Agent S2 将规划拆成两个时间尺度：
- **Manager ($M$)**：工作在**子目标（Subgoal）级别**的慢时间尺度，负责把顶层指令拆解为有序的子目标序列；
- **Worker ($W$)**：工作在**原子动作（Action）级别**的快时间尺度，负责在当前子目标内逐步执行具体鼠标/键盘/结构化指令。

**与传统 Reactive Replanning 的本质区别**：
- **传统 Reactive 模式**：假定初始计划是对的，只有当 Worker 报错或超时失败时才回头找 Manager 重新规划。这导致一旦某一步悄悄产生了“意料之外但没报错的副作用”（或前一步其实漏了小细节），后续所有子目标都在错误状态上越走越偏。
- **Agent S2 的 Proactive 模式**：类似**实时 GPS 导航**——**每当一个子目标完成（哪怕是成功完成）**，控制权都会交还给 Manager，由 Manager 基于**最新的真实屏幕观测**主动重评估并更新剩余子目标计划。这带来两大工程收益：
  1. **动态适应环境噪音与弹窗干扰**；
  2. **隐式纠偏（Backward Correction）**：如果上一个子目标看似完成但其实漏掉了某个小选项，Manager 在重审最新画面时能立刻插回一个补救子目标，而不是硬着头皮往下走。

#### 4. 经验记忆承接（Narrative & Episodic Memory）
沿袭并升级自 Agent S1 的双层经验机制：
- **Narrative Memory（叙事记忆）**：记录跨任务的高层成功/失败流程总结，服务于 Manager 进行宏观子目标拆解；
- **Episodic Memory（情景记忆）**：记录局部状态下的具体动作历史与教训，服务于 Worker 规避重复踩坑（与 Day 07 Reflexion 的情景反思思想一脉相承）。

---

## 4. 实验与证据审计（评测专家视角）

### 评测基准与基线（Benchmarks & Baselines）

以下数据均核实自论文公开基准评测汇报（注：部分表格中其他对比基线的逐行细项数值未在检索摘要中完整打印，此处仅列出已核实数值，未核实细项明确标注）：

| 评测基准 | 环境与步数限制 | Agent S2 表现 | 核心对比基线（已核实） | 相对提升（论文汇报） |
| :--- | :--- | :--- | :--- | :--- |
| **OSWorld** | Linux 桌面真实 OS（15-step） | **27.0%** | UI-TARS-72B-DPO: **22.7%** | **+18.9%** 相对提升 |
| **OSWorld** | Linux 桌面真实 OS（50-step） | **34.5%** | Claude Computer Use 基线: **26.0%**（同步对比 OpenAI CUA 等） | **+32.7%** 相对提升 |
| **WindowsAgentArena** | Windows 桌面 OS | **29.8%** | 此前最优基线（WAA 中 Navi 基线为 19.5%，具体对比项详见原表） | **+52.8%** 相对提升 |
| **AndroidWorld** | 移动端 Android OS | **54.3%** | 此前最优基线（如 UI-TARS-72B-SFT 等，约 46.6% 量级*） | **+16.5% (16.52%)** 相对提升 |

> *【Source-Grounded 说明】*：AndroidWorld 54.3% 与 +16.5% / +16.52% 相对提升、WindowsAgentArena 29.8% 与 +52.8% 相对提升、OSWorld 15-step 27.0% vs 22.7% (+18.9%)、OSWorld 50-step 34.5% vs 26.0% (+32.7%) 均已直接核实；括号中由相对提升反推的基线约数及未打印的其余对比模型完整行数据，未从 PDF 原表逐格读取，故不作精确值断言。

### 核心结果与消融实验（Ablations）

论文在专项子集上对 **Mixture-of-Grounding (MoG)** 与 **Proactive Hierarchical Planning (PHP)** 进行了系统性消融：
1. **去掉 Textual Grounding Expert（OCR / Tesseract）**：在相关文本密集型子集上，子任务成功率从 **70.6% 下降至 65.2%**（-5.4 个百分点），证明纯视觉模型在精确字词选区与文本跨度定位上存在明显精度天花板。
2. **去掉 Structural Grounding Expert（如 UNO 表格接口）**：在相关结构化办公子集上，子任务成功率从 **73.7% 下降至 69.4%**（-4.3 个百分点），证明对于密集表格/文档对象，结构化协议比纯像素点击更稳健。
3. **Proactive vs. Reactive Planning**：对比消融表明，将“仅失败重规划（Reactive）”升级为“子目标级前瞻重规划（Proactive）”，显著降低了长程任务中的误差累积（Error Accumulation）与界面干扰导致的脱轨。（注：PHP 消融的具体百分点差异未在检索摘要中逐字印出，此处保留定性结论而不猜测数值。）

### 证据审计与挑刺（Peer-Review Lens）

- **论文已证明**：
  1. 在通用规划器不变的情况下，仅仅引入专用定位专家路由（MoG）和子目标级前瞻重规划（PHP），就能在跨三大操作系统（Linux / Windows / Android）上稳定超越单体闭源 CUA（Claude / OpenAI CUA）和端到端专才微调模型（UI-TARS-72B）。
  2. 文本与结构化任务确实无法仅靠“把视觉大模型训得更大”来低成本解决，OCR 与底层 API 专家能带来实打实的子任务收益。
- **潜在局限 / 评测盲区 / 成本隐藏项**：
  1. **延迟与多模型推理成本未进主指标（呼应 Day 06 痛点）**：Agent S2 每次执行往往涉及 Manager 推理（如 Claude 3.7 Sonnet）+ Worker 推理 + 潜在的 72B 视觉专家（UI-TARS-72B-DPO）多次调用；在 Proactive 模式下，每个子目标完成都要重新调一次 Manager。这在离线只看 Success Rate 的 OSWorld 上吃香，但在真实交互中会导致**单步延迟（TTFA）与 Token/GPU 成本成倍膨胀**。
  2. **Structural Grounding 的工程脆弱性与“泛化作弊”嫌疑**：引入 LibreOffice UNO 等应用级结构化协议，确实大幅提升了表格任务得分，但这意味着系统开始依赖**特定软件暴露的白盒接口（Accessibility / Scripting API）**。一旦换到没有开放 API 的闭源桌面软件、游戏或网页 Canvas，Structural Expert 立即失效，系统退化回纯视觉模式——评测时需区分“纯 GUI 泛化能力”与“特定应用白盒适配收益”。
  3. **依然存在 ~65%–70% 的失败长尾**：即便在 50-step OSWorld 上达到 34.5%，距离人类水平或生产级可靠性仍有巨大鸿沟，说明跨长程状态追踪与细粒度视觉反馈理解远未解决。

---

## 5. 工程落地映射（实战视角）

### 现代工程版伪代码（Compositional Planner + MoG Router）

```python
class AgentS2Loop:
    def __init__(self, manager_llm, worker_llm, grounding_experts, memory):
        self.manager = manager_llm       # e.g. Claude / GPT-4o (Proactive Planner)
        self.worker = worker_llm         # Generalist Tactical Executor
        self.experts = grounding_experts # {"visual": ui_tars, "textual": ocr, "structural": app_api}
        self.memory = memory             # Narrative + Episodic Memory

    def run_task(self, user_goal: str, env, max_steps: int = 50):
        obs = env.observe()
        subgoals = self.manager.plan(user_goal, obs, self.memory.retrieve_narrative(user_goal))

        step = 0
        while subgoals and step < max_steps:
            current_subgoal = subgoals[0]
            subgoal_done = False

            while not subgoal_done and step < max_steps:
                obs = env.observe()
                # Worker 仅聚焦当前子目标，输出“动作意图 + 建议定位模态 + 目标描述”
                decision = self.worker.act(
                    subgoal=current_subgoal,
                    obs=obs,
                    episodic_hints=self.memory.retrieve_episodic(obs, current_subgoal)
                )

                if decision.status in ("SUBGOAL_DONE", "BLOCKED"):
                    subgoal_done = True
                    break

                # Mixture-of-Grounding (MoG): 按任务性质路由给最合适的专家
                expert = self.experts[decision.grounding_mode]  # "visual" | "textual" | "structural"
                executable_action = expert.ground_and_build(decision.target_spec, obs)

                env.execute(executable_action)
                step += 1

            # Proactive Hierarchical Planning (PHP):
            # 无论刚才子目标是成功还是受阻，都用最新屏幕观测主动重校准剩余计划
            obs = env.observe()
            subgoals = self.manager.proactive_replan(
                user_goal=user_goal,
                latest_obs=obs,
                previous_subgoal=current_subgoal,
                remaining_subgoals=subgoals[1:]
            )

        return env.evaluate_or_finish()
```

### 对 Agent 开发的启发
1. **“能用结构化/OCR 解决的，绝不强迫 VLM 盲猜像素”**：在工程落地中，不要把纯视觉（Pure Vision-Only）当成教条。对于网页 DOM、桌面 Accessibility Tree、OCR 文本锚点、Office COM/UNO 接口，应作为 **Grounding Tool** 纳入路由池，让 VLM 只做它最擅长的语义决策和无法结构化的视觉图标定位。
2. **用“子目标级主动重规划”替代“线性死脚本 + 报错重试”**：真实环境充满非预期状态（登录过期、系统更新弹窗、异步加载）。将 `replan` 从 `except` 分支移到每个子目标结束的**主循环正常路径**，能显著降低长链路漂移。
3. **快慢模型分层配比**：Manager 可以使用强推理高智商大模型（低频调用，每 3–5 步一次），Worker + Visual Grounder 可以替换为更轻、更快的专用小模型（高频调用，每步一次），兼顾成功率与延迟。

### 对 Agent 评测的启发
1. **把“白盒能力”与“通用视觉能力”拆开打分**：评测类似 Agent S2 的组合框架时，必须设计受控消融（如关闭 Structural API 后在跨应用长尾场景的退化幅度），避免把“针对 LibreOffice/Chrome 写了专用插件”的分数误判为通用 GUI 智能的提升。
2. **增设成本与延迟归一化指标**：对比 Agent S2（多模型串联 + Proactive 重规划）与单体模型（如 UI-TARS）时，不能只比较 50-step Success Rate，还应统计 **平均总耗时、总推理 Token 成本、以及单位成功任务的 API 开销**。

### 成本、延迟与稳定性权衡
- **成功率 ↑ vs 延迟/成本 ↑**：Manager（重型闭源模型）+ Worker + 72B Visual Grounder 的三级串联，单步耗时显著高于端到端轻量模型。工程上建议对 **MoG 路由加前置置信度/复杂度门控**：简单高频动作直接走轻量局部 Grounder，只有复杂子目标切换才唤醒 Manager 重规划。

---

## 6. 费曼检验（思考与内化）

1. **【概念题】**：请用自己的话解释：**为什么 Agent S2 要设计 Mixture-of-Grounding (MoG)，而不是直接训练或微调一个更大的全能 VLM？** 其中 Visual、Textual、Structural 三类定位专家各自解决了什么“纯通用大模型”最容易翻车的具体场景？
2. **【架构设计题】**：假设你在为公司内部财务系统开发一个自动化报销与对账的 Desktop Agent（需要频繁操作浏览器后台 + Excel 表格 + PDF 发票文字核对）。如果直接套用 Agent S2 的 **Proactive Hierarchical Planning (PHP) + MoG** 架构，你会如何设计这三类 Grounding 专家以及 Manager/Worker 的触发频率，才能既保证高准确率，又不至于每点一个单元格都卡顿 5 秒？
3. **【评测挑刺题】**：站在评测专家的视角，Agent S2 在 OSWorld 50-step 上拿到 **34.5%**，显著领先纯视觉端到端模型（如 UI-TARS）和闭源 CUA。如果让你来写一份客观的《技术选型评估报告》，你会指出它的哪些**评测隐含前提或潜在失真风险**（例如：白盒接口依赖、步数预算与时间成本不对称、环境适应性等）？你会补测哪两组对比实验？

---

## 7. 个人复盘与问答记录
> 记录对话讨论中的关键收获、纠偏与疑问解答。
