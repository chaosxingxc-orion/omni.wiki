# openJiuwen harness 下的节点与系统强化学习

[完整设计与六轮反例审查（定版）](https://github.com/chaosxingxc-orion/omni/blob/4a0d76c3/docs/decisions/Harness-System-RL.md)

节点与系统共用 on-policy GRPO；节点在真实供给范围内计本地奖励，系统沿真实 DAG 计算终局回报。P 排名、S1 识别类型、S2 提取值及次数、D 在已有证据内取舍。上游漏供保留在系统分母，未执行的节点没有动作。当前通用 D 评分与完整金标比较，面向真实可达证据的 D 局部分量属于落实项。此条为设计结论，不是新训练作业或系统收益报告。

[系统 RL 是否需要 rollout：统一的单轨迹候选与适用边界](https://github.com/chaosxingxc-orion/omni/blob/b950f82d/docs/decisions/System-RL-Rollout-Choice.md)。这是研究建议，现行 G4 GRPO 未切换。

[后续算法设计：可验证的离线策略改进](https://github.com/chaosxingxc-orion/omni/tree/6805d226/docs/decisions/Harness-Offline-Policy)。包含统一目标、未覆盖回报下界、CPU 反例、可配置示例和 S2 第 19–23 步的只读实测；尚未发布新策略。

[依赖与归因](https://github.com/chaosxingxc-orion/omni/blob/9e71a19e/docs/decisions/Harness-Offline-Policy/dependencies.md)：实际外部供给、路由、D 证据汇合及官方指标如何进入同一设计。

[分阶段策略改进](https://github.com/chaosxingxc-orion/omni/blob/21d78038/docs/decisions/Harness-Offline-Policy/stagewise.md)：P/S1 并行、S2 接冻结 S1、D 在固定上游上使用系统终局奖励，组合收益按完整系统验收。

[局部最优、可达上界与批量离线训练](https://github.com/chaosxingxc-orion/omni/blob/aec4e9f9/docs/decisions/Harness-Offline-Policy/global-and-batch.md)：分解成立条件、覆盖缺口与按录音构造分支包的要求。

[训练工程设计](https://github.com/chaosxingxc-orion/omni/blob/00624837/docs/decisions/Harness-Offline-Policy/producer-consumer.md)和[工程与算法的七轮对抗审查](https://github.com/chaosxingxc-orion/omni/blob/00624837/docs/decisions/Harness-Offline-Policy/adversarial-review.md)：首包就绪即训，未变的内容按契约复用回执。每 N 包提交候选；只有拟合后的策略通过代末判断才同步。CPU 反例、待做的两代闭环和适用范围见[实验总账](Experiment-Tracking)。

[录音消费模板、局部截断和真实路径 loss](https://github.com/chaosxingxc-orion/omni/blob/5080e92b/docs/decisions/Harness-Offline-Policy/consumption-contract.md)：S1 以实际 fold 和去重类型标签直接建包，不依赖 S2/D；真实系统结果未观测时保留未知。只在剩余证据不可达且终局目标可证明时折叠失败子树；正式评测仍按原 harness 终态。

[分节点计奖、跨节点合并 loss](https://github.com/chaosxingxc-orion/omni/blob/450024d8/docs/decisions/Harness-Offline-Policy/mixed-node-loss.md)：第三阶段以冻结 openJiuwen/TFRL 为环境。每个录音先均衡有效节点，再均衡同节点状态；P 和 S1 不跨任务比较分值。

2026-11-30｜[八卡有限候选 RL 与逐包交接验收](https://github.com/chaosxingxc-orion/omni/blob/2f28c66b101b767937529b624855d3db6bcfdc2d/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：真实 P 历史包 32 条录音、128 个回包，1 次更新，global loss 0.01349008；384/384 LoRA 张量变化，8/8 rank 正常退出，本地恢复点已提交。加载、更新、保存、退出分别为 182.640 / 240.644 / 50.228 / 11.972 秒，仅此单包。CPU 小模型三步和分代恢复另行验证。正式新轨迹 0/3；共享归档容量和 inode 准入未满足，未开展跨机实际热切及 DEV 收益验收。

2026-11-30｜[生产者固定镜像封版验收](https://github.com/chaosxingxc-orion/omni/blob/8f134c74/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：在生产机核对 1,298 个已登记文件及实际模块路径，修复 CPU 封包误探测 NPU 驱动；用真实 Omni 模型目录初始化 tokenizer、音频处理器和位置编码入口。无业务推理、无正式 READY，正式连续更新 0/3。共享归档可用 8.50%，距 10% 约差 0.98 TiB（未计作业预算），可用 inode 未知。
