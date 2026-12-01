# 已验收实验结论

| 结论 | 适用范围 |
| --- | --- |
| A0 官方 SLU F1 **74.2334%**，较 Direct 高 **27.6775 个百分点** | 历史 Thinking 谱系，完整 TEST **13,078** 条。 |
| P 知识库 v2 动态 Top‑5 **99.0267%** | 约定 TRAIN 召回人口 **106,018/107,060**。 |
| 强化后 P step 93 全量 **13,078/13,078** | P@1 **80.85%**、P@3 **90.07%**，未过覆盖保护项，维持原策略。 |
| 直接策略梯度完成实卡更新 | 八卡 P/S1/S2 混编连续 **3** 次，D 和 system 各 **1** 次有界更新，恢复点已归档。 |

强化后 S1 step 100 的全量 TEST 已停止，尚无完整分数。TFRL 尚无新晋级结果；Instruct 端到端三臂、正式多代采用和 system RL 收益仍待验收。

[可核对的结论与数据划分](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#最终结果) · [A0 官方结果](A0-Full-Test-Baseline)。
