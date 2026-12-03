# Omni 研究 Wiki

这里记录同一 Instruct 基座在 SLURP 上的三阶段研究：裸模型听音直出、冻结的 Omni Agentic System + Training-Free RL，以及面向整套工作流的 System Level RL。完整 TEST 中，冻结系统比裸模型多答对 3,955 条意图，却少交付 246 个完全正确的语义帧。当前技术问题是如何让模型保留有语音依据的槽值，同时在无槽时正确留空。

| 阅读入口 | 内容 |
| --- | --- |
| [研究进展：从录音到语义帧](Research-Status) | 三阶段结果、净增、退化与归因范围 |
| [技术方案：强化学习与多模态对齐](Speech-Alignment-Technical-Report) | 冻结权重时学什么、系统奖励如何更新决策、怎样测量对语音的依赖 |
| [Training-Free RL 算法与贡献](Training-Free-RL) | 组内反馈、经验更新、策略晋级及实测贡献 |
| [策略梯度与工作流](Harness-System-RL) | 合法动作、剩余概率、真实路径奖励 |
| [知识供给与完整评测](Knowledge-and-Evaluation) | 来源约束、节点职责和官方评测 |
| [SLURP：Instruct 直推与 Omni System](SLURP-Instruct-vs-Omni-System) | 同一批完整 TEST 的质量对照和整帧误差分析 |
| [最终实验结论](Experiment-Tracking) | 已验指标、策略采用及覆盖范围 |
| [系统与推理基线](System-RL-Baseline) | 固定模型和推理性能锁 |
| [工程复现与扩展](Reproduction) | CPU 演练、离线评分、实卡工程入口 |

[项目主仓](https://github.com/chaosxingxc-orion/omni) · [历史资料](Historical-Archive)
