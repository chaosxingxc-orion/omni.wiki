# 最终实验结论

| 已验收结果 | 范围 |
| --- | --- |
| A0 官方 SLU F1 **74.2334%**，较 Direct 高 **27.6775 个百分点** | 历史 Thinking 谱系，完整 TEST **13,078** 条。 |
| 固定双路意图供给命中 **12,677/13,078（96.9338%）** | 独立冻结版本，完整 TEST，上游候选召回。 |
| P 知识库 v2 动态 Top‑5 **106,018/107,060（99.0267%）** | 约定的有效 TRAIN 召回人口。 |
| 强化后的 P 完成 **13,078/13,078** | step 93，P@1 **80.85%**、P@3 **90.07%**。未过覆盖保护项，维持原策略。 |
| 直接 PG 完成实卡更新与归档 | 八卡 P/S1/S2 混编连续三次，D 和 system 各一次有界更新。固定运行镜像另通过跨机锚评分、单次更新和恢复点核验。 |
| 固定录音包合并更新 | 八卡消费两个包、两条不同 TRAIN 录音、88 个候选动作，成功更新一次，完整恢复点独立归档。八卡配置从录音 micro batch 2 推导每包 16 条，两包更新一次，共 32 条；固定镜像 CPU 回归通过。满包实卡吞吐和连续 LoRA 同步待验证。 |
| 固定镜像更新态 LoRA 训推对齐 | FSDP8 / TP4，r256，7 条真实 P 录音、86 个固定动作，冷暖缓存下最大 logprob 差 **0**（门槛 1e-8），top‑1 无翻转。并发上限 8。 [工程验收](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Updated-LoRA-Parity.md) |

强化后的 S1 尚无全量分数。Instruct 三臂、正式多代采用及 system RL 的业务收益仍待验收。

[证据、分母和适用范围](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#最终结论)
