# 知识供给与完整评测

TFRL 更新外部知识、示例和规则，保持模型参数冻结。知识供给保留来源，训练与留出数据隔离；金标仅用于离线构造和评分。LoRA 在同一工作流更新指定适配器，冻结多模态塔和原投影。

P 在实际收到的供给中排序。S1 从原始音频判断类型；S2 在实际收到的类型下抽取值与次数；D 按实际证据判决。合法空值、缺回复和缺标注分别记录。上游召回、节点表现和系统指标各用匹配的分母和策略。

完整 DEV 用于选模。策略冻结后评估同人口的完整 TEST 13,078 条。正式三臂固定为 Instruct 直出、同基座冻结工作流、工作流加 system RL LoRA。S1 的训练后节点成绩绑定实际 adapter，按录音报告覆盖。未决录音保留在官方分母。

[Training-Free RL 算法与贡献](Training-Free-RL) · [节点接口和评分](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#节点接口) · [正式评测口径](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#正式评测口径) · [最终实验结论](Experiment-Tracking)
