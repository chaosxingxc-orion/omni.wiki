# Omni 的 Training-Free Reinforcement Learning

Omni 在 SLURP 上把学习分为三个阶段。先测同一基座直接从语音输出语义帧的表现，再用 openJiuwen 搭建并优化冻结权重的工作流，最后在该工作流上研究 System RL LoRA。第二阶段的学习产物是可版本化的知识、检索、示例和判决策略。当前业务基座是 Qwen3-Omni-30B-A3B-Instruct，thinking OFF。早期 Thinking 实验保留各自的模型和评分口径。

## 策略如何学习

用 $\theta$ 表示冻结的模型权重，用 $s_t=(K_t,R_t,E_t,U_t)$ 表示第 $t$ 轮可更新的策略。$K$ 是知识卡和允许使用的 TRAIN 代表，$R$ 决定怎样检索和筛选，$E$ 是有适用条件的经验，$U$ 决定各节点如何呈现和使用证据。openJiuwen 按 $s_t$ 给每个节点构造实际输入，执行采样、记录节点依赖并保留版本。相同的 $\theta$ 在不同 $s_t$ 下可以产生不同的业务判决。经验以文本或配置进入后续输入，无需反向传播、优化器或参数更新。 [方法与实现边界](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfrl-primary-methods-review-zh.md)

```mermaid
flowchart LR
    A["冻结父策略与 TRAIN 学习名单"] --> B["采集真实轨迹或运行受控候选"]
    B --> C["按节点和终局评分，配对找修复与退化"]
    C --> D["教师从正反证归纳经验，或提出单项策略变更"]
    D --> E["程序核验来源与约束，编译可执行候选"]
    E --> F["同录音评价，独立检查回归和成本"]
    F -->|接受| G["封存新策略并在下一轮实际消费"]
    F -->|拒绝| A
    G --> B
```

1. **固定父版本和证据。** 保存录音与来源组身份、实际交付给节点的知识卡和示例、输出契约、原回包、解析结果、奖励及成本。采样同一策略时固定实际请求内容和采样配置，只有登记过的随机种子变化。不同节点、意图分支和提示分别建组。共享 P 后分别运行 S 的轨迹只用于评价给定 P 的条件策略。 [P 方法契约](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/P-TFRL-Method-Contract.md) · [S 组反馈实现](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/delivery/s-tfrl-rolling-v1/code/group_feedback.py)
2. **从同输入组提炼相对反馈。** 对同一录音、同一策略的 $G$ 条真实轨迹，先计算预先冻结的奖励 $r_{ig}$，再用 $A_{ig}=(r_{ig}-\bar r_i)/\sigma_i$ 寻找值得比较的轨迹。$\sigma_i$ 为组内总体标准差，零方差时设 $A_{ig}=0$。保留原始奖励差，同分组进入独立诊断。组内更好只表示相对优势。教师联读实际供给、好坏输出和反例，提炼能跨录音复用的**语义优势**，例如在音频仅出现设备时，引用支持设备角色的证据，避免从意图允许的类型表推断其他实体。 [S 节点协议](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/S-Node-TFRL-Protocol.md) · [反馈实现](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/delivery/s-tfrl-rolling-v1/code/group_feedback.py)
3. **把反馈编译为有边界的策略差量。** 经验记录适用节点、触发条件、来源、支持例、反例、预期改善与回退点。更新操作包括新增、修改、停用和保留。审查首先区分知识缺失、候选被挤出、已供给但未正确使用、输出契约限制和未归因错误。教师提出机制和增量，程序执行配置、校验来源、去重、检查冲突并记录变更。领域定义来自锁定材料，例句来自合格 TRAIN。金标及参考转写用于离线评分和诊断，在线节点读取原始语音与允许的供给。展示可以合并相同输出，计算组内奖励时按原出现次数加权。 [学习方法与交叉验证](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfrl-learning-method-zh.md) · [学习信号审计](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFRL-Learning-Signal-Audit.md)
4. **用绝对收益决定接受。** 新版须实际消费新知识或规则。匹配父策略，在同一批录音上测主指标、修复/退化、关键类别及空槽保护、协议有效率、tokens 和推理成本。探索集可导出经验，TRAIN 内另一来源折用于检查迁移，完整 DEV 用于选策略，完整官方 TEST 在冻结后报告。反复用于选择的历史折仍按开发数据披露。要区分知识内容和使用规则，可在相同录音上比较原/新知识和原/新使用策略的四个组合，保持检索和其余节点一致。独立更换检索时另设供给对照。 [策略搜索设计](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFRL-Strategy-Search-Design.md) · [知识与完整评测](Knowledge-and-Evaluation)

一个具体实现是历史 S 节点条件实验。它固定 545 条录音以及共享的 P 轨迹，每条录音用 8 个种子采样，温度 0.7、top-p 0.9。实现要求全部种子结果已知且完整，之后在同一正确意图分支上评分并计算优势。外部教师对照相对好坏的输出，最多提交两项有证据的建议。编译器仅执行已经审查过的操作，将操作 ID 展开为确定的指令，保持其余请求字段不变。这套组反馈实现的结论适用于固定 P 后的 S 条件任务。完整系统验收另测上游改动及其对后继输入的影响。 [分组参数和奖励](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/S-Node-TFRL-Protocol.md) · [教师与编译约束](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/delivery/s-tfrl-rolling-v1/config/training-free-grpo-template-v1.md)

组内采样用来取得相对反馈，候选配对评价用来确认可部署收益。两者都会消耗推理资源。确定性检索回放可以复用冻结向量，直接计算变更对供给的影响。冻结权重的 TFRL 产出可重放的策略差量，其版本随知识、示例和规则发布。第三阶段的 System RL 保存训练后的 LoRA 权重，并在相同工作流上独立评估。 [System RL 的策略梯度](Harness-System-RL)

Training-Free GRPO 提供同输入轨迹的组内比较和语义优势更新。ACE 提供 Generator、Reflector、Curator 的分工及局部经验增量。Reflexion 用于检验反思记忆在后续尝试中的作用，GEPA 用于评估轨迹驱动的模块修改与候选选择。Omni 的部分轮次采用独立教师分析、程序合并或确定性模板蒸馏。报告分别标注实际执行的步骤、共享上游的范围及经验有没有在后继轮次消费。另有一条**确定性检索策略搜索**路径，在冻结向量上对同一批录音比较增删代表后的 Top‑K 变化，核对修复、挤出和同源约束，再把有价值的变更交给 P 实评。 [Training-Free GRPO](https://arxiv.org/abs/2510.08191) · [ACE](https://arxiv.org/abs/2510.04618) · [Reflexion](https://arxiv.org/abs/2303.11366) · [GEPA](https://arxiv.org/abs/2507.19457) · [Omni 方法契约](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/P-TFRL-Method-Contract.md)

## 工作流上的反馈和可更新动作

| 节点 | 评分对象 | 策略可改的位置 |
| --- | --- | --- |
| P 意图排序 | 检索命中与 P@1、P@3 分开统计。正确意图进了供给但未被保留，归入排序诊断。 | 从合法 TRAIN 增删代表，检查正确类与竞争类的变化。分开验证意图区分卡、示例选择和排序指令。 |
| S1 槽位类型 | 用类型集合评分，报告精确率、召回率、集合全对和无槽录音误报。标签出现次数由后继抽值处理。 | 从语音独立判断类型，发布有来源的角色定义与区分证据。逐类型布尔决策减少选择整组标签的歧义。 |
| S2 槽位抽取 | 在实际 S1 路由下比较类型和值的多重集合，同时检查漏值与新增值。区分合法空、缺标与缺回复。 | 固定 S1，比较类型卡、示例覆盖和抽取规则，保留真实多次提及。 |
| D 最终判决 | 以最终意图、整帧、槽位和返回协议共同评价，记录保留、修正和新增的证据。 | 固定实际 P/S1/S2 上游，验证意图区分、意图与槽位的结合方式、槽位类型和值校验。 |
| 完整系统 | 同录音对比完整终局，报告意图、严格槽位 F1、官方 SLU F1、整帧及成本。 | 上游策略改变后按真实 DAG 生成受影响的后继输入，验证局部改动经下游后留下的收益。 |

P 与 S1 可并行，S1 决定 S2 的路由，D 汇合三路证据。同一节点上的奖励用于提出候选，正式替换看对应范围内的真实结果。例如历史 S 条件实验使用正确意图分支的类型归一化实体 F1，有效空对空计 1，协议失败计 0。另一组系统探索使用 $0.5\times\text{IntentExact}+0.5\times\text{ExactSlotF1}$ 取得连续反馈。两种奖励各自服务于当时的探索，官方 SLU F1 仍按全量词级和字符级槽位贡献汇总，整帧另报。 [S 节点协议](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/S-Node-TFRL-Protocol.md) · [奖励口径验证](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFGRPO-Contract-Control-Results.md) · [完整 SLURP 对照](SLURP-Instruct-vs-Omni-System)

## 实测贡献与采用决定

| 贡献与固定范围 | 实测结果 | 采用或证据边界 |
| --- | --- | --- |
| **P 知识供给改进**。在相同的 107,060 条有效 TRAIN 录音上，按实际 Top‑5 评估知识库 v2。 | 74,965 → 106,018，**70.02% → 99.03%**。修复 31,265 条，挤出 212 条。TRAIN 内预留组 20,934/21,380。 | 锁定 v2。这里计动态卡覆盖，设计排除和素材同源录音按原定义处理，两张默认卡另计。 [正式结果](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/research/Research-Summary.md#最终结论) |
| **S1 改成逐类型布尔判决**。同 6,681 条 TRAIN 录音，保持语音、知识卡、示例和采样条件，比较原 None 合同与新判决。 | 类型 F1 **41.40% → 51.05%**，精确率 **27.37% → 35.96%**，召回 **84.92% → 87.93%**。恢复 364 个正确类型，丢失 170 个。 | 支持改进节点判决合同，卡时 **5.86 → 15.08**，输出 tokens 约 **3.77 倍**。独立 DEV 确认待完成。 [逐类型判决](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/S1-Type-Marking-Results.md) |
| **S2 例句覆盖**。固定 S1 的条件 DEV 1,850 条，比较 S2-v2 与固定五例。 | 严格槽值 F1 **44.5034% → 44.9934%**，恢复 43 个值，丢失 29 个。差值的配对 95% 描述区间为 **−0.23 到 +1.21 个百分点**。 | 保留 S2-v2。 [S2 配对](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/S1-System-Combination-Plan.md) |
| **D 三类关系知识**。固定上游，比较经过历史 P@3 筛选的 6,681 条 TRAIN。 | 意图 **86.62% → 89.00%**，严格槽位 F1 **39.92% → 40.73%**，整帧 **1,105 → 1,097**，协议失败 **0 → 5**。 | 三维知识候选未晋级，保留父策略。 [D 配对](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/docs/results/D-Relational-Knowledge.md) |
| **连续反馈揭示难例的组内差异**。审计 51 组、204 条真实历史轨迹。 | 严格成功 **0/204**，连续奖励在 **51/51 组**有差。58 条是组内重复输出，无权去重会改变 **37/51 组**均值。 | 可从部分正确轨迹生成待验证假设。审计未检验经验发布后的收益。 [学习信号审计](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFRL-Learning-Signal-Audit.md) |
| **经验与合同分别比较**。各 80 条，对照放宽合同后是否加入同一经验。 | 开发集 SLU F1 **66.9765% → 72.1620%**，固定 TRAIN 内确认集 **68.5772% → 65.9813%**。 | 未晋级。确认集分析支持合同本身的贡献，经验增益未维持。确认组在 TRAIN 内，和历史知识可能共享来源。 [开发三臂](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFGRPO-Contract-Control-Results.md) · [固定确认组](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/TFRL-Confirmation-Results.md) |
| **经验组织与成本**。H2 同一批 312 条，控制 63 条经验正文，只改展示编号并保留无经验对照。 | 短编号把经验增量从 **5,642 降到 2,177 tokens**。相对锁定策略的 SLU F1 差为 **+0.6731 个百分点**，95% 区间跨零。 | 确认上下文成本改善，质量未达到预先登记的晋级阈值。 [完整 H2](https://github.com/chaosxingxc-orion/omni/blob/7c82289d46eac3ae26b8266de41885f6bb543b73/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-render-h2-full-result-zh.md) |

同一 Instruct 的完整 TEST 对照提供第二阶段的总体结果。13,078 条录音上，直推到冻结 Omni System 的意图准确率 **50.31% → 80.56%**，官方 SLU F1 **33.31% → 51.75%**，整帧全对 **18.29% → 16.41%**。有槽录音的整帧全对增加 906 条，无槽录音减少 1,152 条。系统侧成绩复用历史回包离线计算。该对照包含工作流分解、检索、上下文和输出约束的合计变化。单条经验的增益由同工作流、同合同的配对对照报告。System RL LoRA 的第三臂继续按完整评测单独记录。 [完整 Instruct 对照](SLURP-Instruct-vs-Omni-System) · [参数学习方法](Harness-System-RL) · [实验台账](Experiment-Tracking)
