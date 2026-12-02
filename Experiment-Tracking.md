# 最终实验结论

| 已验收结果 | 范围 |
| --- | --- |
| [Instruct 直推与冻结 Omni System：完整 SLURP TEST](SLURP-Instruct-vs-Omni-System) | 13,078 条同录音配对；意图 50.31% → 80.56%，SLU F1 33.31% → 51.75%，整帧全对 18.29% → 16.41%。系统侧由历史回包离线复算。 |
| [Training-Free RL 策略贡献和采用决定](Training-Free-RL#实测贡献与采用决定) | KB v2 已锁定。S1 判决合同的 TRAIN 收益待 DEV 确认。S2 示例、D 关系知识和历史经验候选均按各自对照记录。 |
| A0 官方 SLU F1 **74.2334%**，较 Direct 高 **27.6775 个百分点** | 历史 Thinking 谱系，完整 TEST **13,078** 条。 |
| 固定双路意图供给命中 **12,677/13,078（96.9338%）** | 独立冻结版本，完整 TEST，上游候选召回。 |
| P 知识库 v2 动态 Top‑5 **106,018/107,060（99.0267%）** | 约定的有效 TRAIN 召回人口。 |
| 强化后的 P 完成 **13,078/13,078** | step 93，P@1 **80.85%**、P@3 **90.07%**。未过覆盖保护项，维持原策略。 |
| 直接 PG 完成实卡更新与归档 | 八卡 P/S1/S2 混编连续三次，D 和 system 各一次有界更新。固定运行镜像另通过跨机锚评分、单次更新和恢复点核验。 |
| 固定录音包合并更新 | 八卡消费两个包、两条不同 TRAIN 录音、88 个候选动作，成功更新一次，完整恢复点独立归档。八卡配置从录音 micro batch 2 推导每包 16 条，两包更新一次，共 32 条；固定镜像 CPU 回归通过。满包实卡吞吐和连续 LoRA 同步待验证。 |
| 固定镜像更新态 LoRA 训推对齐 | FSDP8 / TP4，r256，7 条真实 P 录音、86 个固定动作，冷暖缓存下最大 logprob 差 **0**（门槛 1e-8），top‑1 无翻转。并发上限 8。 [工程验收](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Updated-LoRA-Parity.md) |
| 共享推理实例按录音缺口供给 | 固定镜像 CPU 用封存的真实 TRAIN 材料登记 16 条录音（352 个候选动作行）。受控缺料时连发 7P+9S1、9P+7S1，32 条录音互异。openJiuwen 测试传输首次 16 个请求，重放新增 0 次。多步策略周期仍需整代登记，本次无正式训练或实卡吞吐数据。 |
| TRAIN 首错采样 | 8 条受控录音经 openJiuwen 固定镜像 CPU 回归，首错模式发出 29 次请求，完整 DAG 需 40 次。5 条错例按实际节点构成登记一个测试包。重放新增 0 次请求。 |

强化后的 S1 尚无全量分数。Instruct A/B 已有同录音完整对照；System RL LoRA 第三臂及正式多代采用仍待验收。

[证据、分母和适用范围](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#最终结论)
