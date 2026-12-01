# 实验总账

2026-12-01｜openJiuwen DAG 完成有界实卡验收。两套 TP4 封闭 8 条真实 TRAIN 录音、32 个 episode、487 个已知回包，本窗口新增未决为零。固定镜像的八卡直接 policy gradient 完成 P/S1/S2 混编连续 3 次更新，启动到三个 loss 为 371、566、718 秒。D 单训和系统联合各有一条具备训练信号的录音，各完成一次八卡更新。三个验证范围均已独立归档完整恢复点。

D 在输入超过两万 token 时遇到显存不足。统一消费者按配置的每卡 token 预算调整微批和波次，保留完整训练包的一次更新。原归档入口沿登记的接续链找到此次恢复点。下一项验收为独立业务配对和正式多代部署，LoRA 加载回执为 0/3。

2026-11-30｜[生产者固定镜像封版验收](https://github.com/chaosxingxc-orion/omni/blob/8f134c74/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：在生产机核对 1,298 个已登记文件及实际模块路径，修复 CPU 封包误探测 NPU 驱动；用真实 Omni 模型目录初始化 tokenizer、音频处理器和位置编码入口。无业务推理、无正式 READY，正式连续更新 0/3。共享归档可用 8.50%，距 10% 约差 0.98 TiB（未计作业预算），可用 inode 未知。

2026-11-30｜采样和封包改到同一生产主机。原控制器先准备所有来源，再按真实 boot、run、Clock 和 endpoint 放行，生产端使用本机服务端口和原 guard。固定镜像验证重启复用请求与归档不足拦截，实机隔离 guard 和跨机登记、乱序封包传输均通过。首代 256 条录音输入已读回；正式 READY 与新作业更新仍为 0（验收 0/3），共享归档可用约 8.5%，可用 inode 未知。[配置与验收](https://github.com/chaosxingxc-orion/omni/blob/bd475c41/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)

## 轨迹包流水线（2026-11-29，设计已发布，尚未运行）

[设计与示例配置](https://github.com/chaosxingxc-orion/omni/blob/00624837/docs/decisions/Harness-Offline-Policy/producer-consumer.md)：每包独立归档、通知并按序消费；每 N 包提交候选，采用后同步 LoRA。内容、消费契约和校验器版本未变时共用校验回执，槽位和策略来源另作登记。

[七轮审查与复现程序](https://github.com/chaosxingxc-orion/omni/blob/00624837/docs/decisions/Harness-Offline-Policy/adversarial-review.md)。CPU 有限队列中，四包、两个预取位，24 种到达顺序在未留缺口位置时有 16 种停滞，预留后为 0。独立并行决策反例中理想联合成功率 0.881，最佳乘积策略拟合仍为 0.5。S2 历史五窗 140/160 组同分；没有用新算法拟合 LoRA 或测得 DEV 增益。

待验两项：① 扣住末包和代末通知，记录前序包归档就绪到首个 microbatch 的时延；② 重投同一包并重启消费者，检查命中可信回执后额外全包扫描为 0、为校验额外读取的载荷为 0 字节。此处记录验收目标；尚无新链路实测吞吐。

## S2 共卡正式训练（2026-11-29）

八卡每卡 16 条、累积 1、rank 256。冻结 S1 从 TRAIN 提供 20,150 条录音、21,358 个槽类型分支；每个完整窗口采样 32 个分支 × 4 条轨迹。原首窗最大同动作 logprob 差为 0.48690176，未产生优化器更新。修复 Q/O 基座投影后对相同条件重新采样，128 条新轨迹、924 个动作最大差为 0，通过 1e-8 阈值。原作业在首个参数更新前已停。21,358 个分支是筛选候选，正式训练须由冻结 S2 的实测结果按难例 80%、简单例 20% 无放回抽取。冻结 S2 实测 21,358 / 21,358 个分支：难例 5,881、简单例 15,477。无放回封存 5,880 难 + 1,470 易 = 7,350 个不同分支，覆盖 7,208 条不同 TRAIN 录音，精确 80:20。训练容器预检实读封存数据、准备首窗，整轮 230 窗。[实验结果与对照口径](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s2-resident-m16.md)

2026-11-29｜S2 八卡共卡作业连续完成三步真实优化器更新，global loss 0.357148 / 0.830117 / 0.437222，梯度范数 13.25082 / 10.39952 / 9.92486。累计 96 个分支、384 条轨迹、3,058 个动作；每步八卡回执和可恢复 checkpoint 均通过核对。第 2、3 步分别为 1,018.0 和 683.2 秒，其中采样占 642.0 和 293.6 秒。第四窗已使用第三步更新后的 LoRA 生成真实动作，三步启动验收通过，原作业继续后台训练。[分阶段耗时、并发与优化优先级](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s2-resident-efficiency.md)

S2 正式训练在 6 次成功更新后切换为整窗 rollout（32 个录音 × 槽类型分支，128 条轨迹，一波采样）。同一窗口按旧/新/新/旧对照，初始权重耗时减少 55.0%；第 6 步权重在修复 LoRA B 的算术差异后，由 265–267 秒降至 96.6–96.7 秒，耗时减少 63.54%，相同 token、EOS、行为和训练打分最大差 0。原恢复尝试在第 7 步更新前失败；正式恢复后首个整批在 98.612 秒内生成，八卡同动作最大差 0。第 7 步已提交，loss 0.175731，整步 496.796 秒。累计 224 / 7,350 个分支，第 8 步已使用新权重发起采样。每卡训练 microbatch 16 不变。[八卡对照与精度证据](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s2-resident-efficiency.md)。

S2 源头按完整宏批封存并通过 CPU 回读。229 个满批各 32 分支，末批 22；满批补齐输入 token 范围从 18,684–28,084 收窄到 17,592–18,500。正式作业已从第 18 步 checkpoint 接续，576 个已消费分支不重放，余下 6,774 个分支使用源头分桶清单。整步时延待测。[配置、范围和原始结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s2-source-macro.md)。

## S1 同一 actor 采样与训练（2026-11-29）

同一组八卡上的 HF/FSDP actor 已连续提交三个带 loss 和可恢复 checkpoint 的更新，第四窗已用第三步的新 LoRA 生成真实动作。三步消费 96 条不同 TRAIN 录音、384 条轨迹和 4,304 个动作，三步全局 loss 分别为 0.030133、0.033748、0.017116；这项验收是启动基线，不是整轮完成或 DEV 收益。作业按 3,200 条录音持续运行。初始策略 32 条录音、128 条自然采样轨迹上逐动作对拍最大绝对差为 0。

两次完整常驻窗口为 879.88 和 887.21 秒，采样至进入消费者分别为 325.23 和 322.45 秒；其中没有单算子计时。每卡同时处理 1 条录音、4 个分支，全机并发 8 条录音 / 32 条分支，32 条录音分四轮。每窗 44 次增量前向，实际有效行 1,320 / 1,408 和 1,312 / 1,408；其中同一录音同一 token 历史的唯一有效行是 499 和 388。多录音批处理与相同历史共享计算需单独通过同动作精度和整窗计时后再切换。[工程实现](https://github.com/chaosxingxc-orion/omni/commit/abedabcfa8b19727ae42ac076299fbeb041b64c3)

[S1 训练时延拆解与优化方案](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s1-resident-performance-plan.md)：第 2–4 步训练输入接收到 loss 为 412–448 秒，采样至消费者入口 322–325 秒；完整 checkpoint 提交约 50 秒，下一窗用内存权重。每 5 个成功步保存一次是待验证方案，预计稳态每步最多省约 40 秒。

## System RL 实验台账（2026-11-25，北京时间）

| 实验 | 完成量及结果 | 证据与判定 |
|---|---|---|
| KB v2 动态召回 | 有效 TRAIN 上从 74,965 / 107,060 升至 106,018 / 107,060（99.0267%） | 两张常设卡另计。分母和来源排除见本页 KB v2 记录。 |
| P 的 r256 正式训练 | 同一作业提交 93 次更新，已消费 2,949 / 2,949 条录音 | 游标进入 DEV 时控制器因缺少 formal_resume 模块退出。epoch 评测和选模结果待补。 |
| P 训练效率 | checkpoint 到下一批首派，两次基线为 244.624 / 242.984 秒，优化后两次为 100.668 / 103.480 秒 | 原作业第 6、7 步整步分别为 635.460、668.228 秒。[线上测量](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-checkpoint-dispatch.md) |
| S1 训练入口和筛样 | 10 条历史回复回放，9 条入选并按三个窗口读取。独立 S1 从 Clock 0 初始化。 | 成品验证和正式采集分别计数。[筛样设计](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/s1-sampled-training.md) |
| S1 全量筛样 | 锁定 94,533 条不同 TRAIN 录音，真实 42,507 条、合成 52,026 条。每条预分配一个 fold，旧面板 480 条分配全部吻合。全量任务已一次提交后台。北京时间 18:38 已落盘 3,584 / 94,533 条，四个 TP4 分别 899、899、894、892 条。模型为冻结 Instruct 基座，无适配器。四路发送配置合计 128 个在途槽位；最近 61 秒约 29 条/秒。真实筛样完成后再生成训练名单。 | 名单 SHA-256 为 `0682b1a6dff6d0000283ca584dd43b0eb982ba077f76642a5179577cf7bfe934`。正式采集进度按取得当前策略回复的不同录音计。 |

| 待开展实验 | 前置输入 | 完成条件 |
|---|---|---|
| S1 全量基线采集及筛选 | 上表名单、冻结 S1 策略、四套 TP4 | 对账全部录音状态、未知请求和成本。按来源组件留出独立检查集，按实测错误和正确类型分层封存训练名单。 |
| S1 正式训练 | 封存名单、独立 adapter、同动作训推数值结果 | 共用 worker 连续完成三个带 loss 和可恢复 checkpoint 的更新，控制器接续。一个 epoch 后在 DEV 评测。 |
| S2、D 和系统级 RL | S2 使用冻结 S1 实际输出。锁定优化后的 P/S1/S2 后重新采集 D 轨迹，再组合到系统配置。 | 分别记录各目标真实更新、checkpoint 及 DEV 收益。范围配置已编译，真实训练待执行。 |
| 最终三组对照 | 完整 DEV 8,690 条选模，冻结模型与系统版本 | 同一 Instruct 直出、冻结 TFRL、TFRL 加 RL 三组分别评测完整官方 TEST 13,078 条，报告系统增益、RL 增益、时延与成本。 |

## 实验配置自检（11 月 25 日）

固定训练镜像复验了 S1 采集回包到训练窗口的消费链。成品包安装 127 项，10 条历史 S1 调用在两种封存格式下内容一致，五类损坏或串单被拒绝。筛样与 rollout 共读解析器配置。正式面板仍为 0/480，专用 DATA 请求与实际服务、策略的采集回执待接入。

实验配置已自检：S1 的参数从同一文件注入，正式 capture 保留名单 seed，读取目标节点解析器，精度预检和发布使用同一可配阈值。固定镜像验证 480→10 条配置变体，以及历史 S1 的 10 条计费、9 条入训窗口。当前正式面板仍为 0/480。 [配置与验证范围](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/experiment-config-audit.md)

固定镜像成品包核对了 126 个安装目标。系统抽样配置从 25/75 改为 75/25，实际每 8 条由 2 错 6 对变为 6 错 2 对；现行两张 P 常设卡的完整请求与冻结版逐字节相同。旧 live01 全池合并因历史代码摘要不同被拒绝；本轮无新增模型调用。

## S1 训练窗口读取（11 月 25 日）

正式训练控制器现在可按封存的 S1 录音、fold 和实测错误类型读入名单，按窗口供给 rollout；抽样比例、seed 及每层纳入概率保留，P 的历史 80/20 协议不变。固定训练镜像 CPU 回放：10 个不同来源组件的历史录音，1 条独立检查，9 条按原顺序进入三个 3 条窗口；逐条读取了与筛样一致的请求、音频和标注。错学习阶段、错分母、错 seed 和不完整面板均拒绝。入口为 check_s1_controller_window.py；ROSTER.json、SAMPLING.json、NODE-POOL.json 仅由完整筛样结果封存。正式面板仍是 0/480；本次未派发 S1。正式 DATA 回执与成本登记、同动作 NPU 验收及首次优化器更新尚未完成。

## KB v2：P 前动态 Top‑5（11 月 23 日封存，11 月 25 日补录）

命中指正确意图出现在检索器供给 P 的前五张动态知识卡中。官方 TRAIN 共 119,881 条；按约定排除 9,749 条设计排除标签、3,072 条与正确意图知识卡编写素材同源的录音，有效分母为 107,060。

| 范围 | 命中 / 有效录音 | Top‑5 命中率 |
|---|---:|---:|
| 旧基线，同一有效 TRAIN | 74,965 / 107,060 | 70.0215% |
| KB v2，有效 TRAIN | 106,018 / 107,060 | **99.0267%** |
| KB v2，TRAIN 内预留组 | 20,934 / 21,380 | 97.9139% |

八卡配对结果：31,265 条由漏召变为命中，212 条由命中变为漏召，净增 31,053 条（+29.0052 个百分点），仍漏 1,042 条。最后两轮从 106,006 增至 106,018。预留组属于 TRAIN；本次结果不衡量 P 输出准确率或官方 DEV/TEST 表现。

S1 来源和标签可用的 106,646 条中，94,533 条同时在 v2 命中名单（真实 42,507、合成 52,026）；其余 12,113 条中，11,355 条不属于召回评测分母，758 条属于分母但漏召。94,533 是 S1 可筛样的候选数。首批 480 条已备好音频和标签，截至本次核对尚无该面板冻结策略回复（0/480）。

P 的固定知识卡只有两张：`general_quirky` 和 `qa_factoid`。两批实际 P 请求的候选记录（25,491 + 80,527 条）均含这两张卡。S1 的 11,355 条分母外录音中，3,697 条金标为 `general_quirky`，4,608 条为 `qa_factoid`；按模板，8,305 条的正确意图均会随固定卡供给。另有 3,045 条知识卡素材同源、5 条 `qa_query` 错标。后两组不能作为固定卡命中。对 S1 来源可用且可评测的 103,596 条，按动态 Top‑5 加固定卡计算的候选覆盖为 102,838 / 103,596（99.2683%），剩余 758 条漏召。该覆盖率按模板与封存名单合算，不表示已对固定卡样本执行 P 或 S1，也不改变现有训练名单。

复核依据：封存版本 MANIFEST 摘要 `c58c9e4345c7e04b020835099a611d4a410fac224a12fb3c391133b675cc6bcb`，八卡结果摘要 `e88d1f06395417d0374d0620f30c6719ad6b581baa445ba4eafbba6a35f7cee6`。按录音 ID 回查八个排名分片、两份实际 P 名单和 S1 静态页；未重跑模型。

## 历史记录

更新：2026-11-04 00:24 UTC终态核验。本文原位维护结果；配置、轨迹和历史故障留在对应证据页。

## 当前实验

| 实验 | 完成量与结果 | 效率、资源与剩余 | 已知成本 |
|---|---|---|---|
| A0 P-off完整测试 | **6921/13078**完整断点，0坏行/断尾；读取数据失败退出，尚无完整精度 | 4卡1×TP4/C96；历史20685.59秒、2.989秒/条；剩6157条，停止后无运行ETA | 断点下界13842调用，输入92730240/输出12222815；断点外成本待对账 |
| ACE完整证据/任务/诊断三臂 | 各0/51组，首响应引用不存在知识ID，三臂均清算 | 各2卡1×TP2；均终止，无完成ETA | 共3调用，输入94156/输出9919，全部保留 |
| GEPA四个mutation | 三生成完成，一失败已清算；尚无paired16精度 | 2卡1×TP2串行队列已结束；首分支207.11秒，其余效率待核验 | 4次生成调用，输入155057/输出24838；FIT单列 |
| Reflexion完整候选 | 51/51组生成封存；47最终规则中37条依赖运行时不可得参考 | 2卡1实例；2996.79秒、58.76秒/组；生成剩0 | 51响应，输入339661/输出159763；无精度收益结论 |
| ACE compact历史对照 | 18/51组后协议失败，已清算；不是完整算法对照 | 2卡1实例，已停止，无ETA | 37响应，输入259648/输出113258 |
| 程序化知识归类去重 | 真实16条CPU回放569→569项，0重复、输入不变 | CPU约0.094秒、0NPU | 0模型调用，无节省或精度收益证据 |

全量退出时间2026-11-03 13:42:38 UTC。错误为原始音频EACCES；内核13:39:50记录Ceph MDS会话被关闭、重连被拒绝，随后主机sudo也不能遍历挂载入口。暂不能认定为单文件权限或推理引擎故障。保留断点和全部请求，先核查存储与安全恢复条件。

两个探索服务仍在线，但队列已终止，不能称8卡满载。失败清算与成功释放后独立分支自动接续已有实际证据；候选生成成功不等于系统精度提升。

## 已锁定历史基线

| 实验 | 完整规模 | 精度结果 | 效率与资源 |
|---|---|---|---|
| A0 / Direct，Fold B | 各1080/1080 | SLU73.2225% /45.1178%，+28.1046pp；开发结果 | 剩余0 |
| Direct完整test | 13078/13078，FINALIZED | SLU46.5558%，Intent77.8789% | 8卡2×TP4/C96；6415.78秒、0.4906秒/条 |
| H1 P thinking | off/512/3072各313/313 | SLU67.2797% /68.6526% /67.2773% | 各626调用；3.0407/2.8799/3.6760秒/条 |
| H2 P thinking | off/reference各312/312 | SLU66.5971% /65.6987%；差异区间跨零 | 各624调用；2.6905/3.9943秒/条 |
| Dense TFRL H2 | 312/312，936响应 | learned/lock SLU66.7400% /66.0671%，Intent−1.6026pp；不晋升 | 8卡2实例；1891.17秒、6.061秒/条 |
| GEPA seed机制probe | 16/16，48调用 | gepa/lock SLU70.4438% /71.2794%；模板相同，无学习收益结论 | 8卡2×TP4；420秒、26.25秒/条 |
| A0旧P3072测试 | 停止于338/13078 | 中断配置，保留历史结果，不混入新配置 | 972响应全部保留；无运行ETA |

吞吐秒/条与单请求延迟分开。H2已用于开发选择，不能称未见测试；完整TEST13078不参与调优，不因历史采样汇报自动失效。当前冻结全量P-off/S3072与原A0知识；探索候选不得混入完整测试。精度晋升必须有固定小集真实配对、repair/break及后续开发回归。

[研究现状与计划](Research-Status) · [探索队列](TFRL-Exploration-Queue) · [thinking对照完整证据](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/Perception-Thinking-Comparison.md) · [全量终态断点证据](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/a0-poff-terminal-progress.json)

[TRAIN 奖励校准与消费模板](https://github.com/chaosxingxc-orion/omni/blob/5080e92b/docs/decisions/Harness-Offline-Policy/consumption-contract.md)：P/S1/S2 共 1,504 组，6,016 次历史回复，无新增业务采样；CPU 复核及留出估算不是 DEV 收益。S1 目标为 0.25 类型 F₂ + 0.75 类型集合全对。联合路径 CPU 教学例有限差分最大误差 9.1e-12，不代表新基座已实卡闭环。

[分节点计奖、跨节点合并 loss](https://github.com/chaosxingxc-orion/omni/blob/450024d8/docs/decisions/Harness-Offline-Policy/mixed-node-loss.md)：固定镜像、两 CPU rank、原生 verl actor 连续消费三个教学包，与独立按录音计算的梯度最大误差 7.11e−14。不是正式模型的启动验收或业务增益。

2026-11-30｜[八卡有限候选 RL 与逐包交接验收](https://github.com/chaosxingxc-orion/omni/blob/2f28c66b101b767937529b624855d3db6bcfdc2d/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：真实 P 历史包 32 条录音、128 个回包，1 次更新，global loss 0.01349008；384/384 LoRA 张量变化，8/8 rank 正常退出，本地恢复点已提交。加载、更新、保存、退出分别为 182.640 / 240.644 / 50.228 / 11.972 秒，仅此单包。CPU 小模型三步和分代恢复另行验证。正式新轨迹 0/3；共享归档容量和 inode 准入未满足，未开展跨机实际热切及 DEV 收益验收。

2026-11-30｜[有限候选逐包工程复核](https://github.com/chaosxingxc-orion/omni/blob/e227e3e555b110994f3afdacec1b425e29219f40/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：锁定 P TRAIN 名单前三窗 96 条录音通过输入读回；按每包 32 条录音 × G4 和八卡 micro 8 × 累积 2 在派发前检查容量。预留绑定以 128 个真实历史回包做身份对拍，旧窗口拒绝重新登记。归档写入器在固定镜像通过首次复制、复用、损坏及容量不足反例。三步脚本只认同一新运行连续成功的 optimizer 回执及对应归档包。新跨机运行仍为 0/3；两台计算主机空闲，共享归档可用空间约 8.5%，可用 inode 未知，暂未派发。

2026-11-30｜[生产主机输入与只读传输复核](https://github.com/chaosxingxc-orion/omni/blob/c9eddf11c87528e65ff4d687e1b8ccfd96c64830/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/engineering-acceptance.md)：8 个 P TRAIN 窗、256 条录音、1,291 个文件已实际搬入生产机本地盘，通过固定镜像逐文件摘要读回。生产机到独立客户端的实机 SSH 测试通过乱序、重复回执复用、坏包及远程失败拒绝；仅本地 CPU 测试。共享归档仍未准入，未开展新采样或正式训练，启动验收 0/3。

2026-11-30｜[三类包的运行口径](https://github.com/chaosxingxc-orion/omni/blob/0e6dec78533bb8107aba6f1b65a8c145c3ee0274/delivery/system-rl-transition-v1/jev-system-rl/offline-policy-design/finite-run.md)：轨迹包供消费者训练；恢复归档包含完整训练状态和游标；推理同步包只含两个 PEFT 文件和轻量清单。CPU 验证原归档入口在提交中断时保留队列、接续后仅清理 checkpoint 覆盖的包；二进制原入口通过三成员传输、跨多个 step 以及错父版本和坏内容拒绝测试。共享归档字节门槛改为 100 GB 加待写预算，当前字节已满足；挂载不提供可用 inode 数，正式实卡热切和新的连续三步仍未验收（0/3）。

2026-12-01｜独立 system 锚臂完成 7/7 条官方 TRAIN 验收录音、110 个实际回包；4/7 有效答案，意图和联合正确均为 0/7。固定镜像用只读证据重评分，未新增模型请求。评分端从统一配置绑定本地可写标签索引。候选侧未跑，结果只用于工程验收，正式 LoRA 生效仍为 0/3。
