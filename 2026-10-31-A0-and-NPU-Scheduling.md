# A0、工程效率与TFRL结果追踪

更新：2026-11-02 15:18（北京时间）。本页原位维护当前结果；历史过程见Git历史和各项证据，不把旧运行快照作为当前状态。

**首轮A0收益已锁定；TFRL尚无通过门槛的稳定收益；完整test尚未执行。** 最新终态06:37 UTC：C96完成500/500，8卡/2实例，3.131秒/条、SLU-F1 71.6907%，剩余0。后继学习正式接线待完成，持续队列目标尚未达到。服务驻留和分配8卡均不证明持续满载。

[完整中文说明：现状、决策与下一阶段计划](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-task-status-decisions-next-plan-zh.md)

## 精度和效率基线

| 实验 | 完成量 | SLU-F1 | Intent | 资源/效率 |
| --- | ---: | ---: | ---: | --- |
| Direct lock，Fold B | 1080/1080 | 45.1178% | — | 首轮对照 |
| A0，Fold B | 1080/1080 | 73.2225% | 85.3704% | 同名单SLU提升28.1046pp |
| A0，Fold A | 1080/1080 | 73.3139% | 85.7407% | 8卡/2实例；生成2.568秒/条 |
| 历史REAL500 TP4-S96 | 500/500 | 72.5851% | 86.4% | 8卡/2实例；生成封存2.905秒/条 |
| 历史REAL500 TP4-S128 | 500/500 | 72.6877% | 86.2% | 8卡/2实例；生成封存2.766秒/条 |
| 历史REAL500 TP8-S256 | 500/500 | 71.1400% | 85.8% | 8卡/1实例；生成封存4.661秒/条 |

已完成任务剩余0、ETA0。Fold B首轮SLU差值95%区间[+25.7315,+30.5277]pp。以上为TRAIN/开发及工程数据，不是最终test。历史500每组1000调用；各配置共享500条不同真实录音，非合成重复。S128/S256为引擎序列上限，不是下面的客户端并发。

## 当前48k服务的并发结果

2×TP4，引擎每实例序列上限128、batch tokens2048、context49152；completion4096/reasoning3072。三轮使用同一100条TRAIN真实名单，均8卡/2实例。

| 客户端每实例并发 | 完成量 | 入口至评分墙钟 | 秒/条 | SLU-F1 / Intent | 调用；输入/输出tokens |
| --- | ---: | ---: | ---: | --- | --- |
| C32 | 100/100 | 609.752秒 | 6.098 | 77.0754% / 91% | 200；1,155,633 / 284,122 |
| C48 | 100/100 | 456.319秒 | 4.563 | 76.2956% / 89% | 200；1,157,462 / 309,674 |
| C64 | 100/100 | 436.028秒 | 4.360 | 75.0040% / 89% | 200；1,164,852 / 286,116 |

生成释放计时分别506.650、435.262、414.899秒，均含预检；不能与表中评分墙钟混用。C48总墙钟缩短25.16%，C64再缩短4.43%，但评分尾部、缓存和随机输出也有影响。100条不能验证2×64/96持续饱和，不宣称64最优或并发导致精度退化。

C64固定500条确认已完成 **500/500**：SLU-F1 **72.8317%**、Intent **87.0%**；入口至评分1676.829秒，**3.354秒/条**，观察计时1718.753秒另列。1000次调用、输入6,202,088/输出1,610,231 tokens；全500断点、1000请求/响应/FIT来源核验，未知0。剩余0、ETA0；终态归档完整，逐请求FIT保留，独立FIT attempt缺失如实记录。

C96已于06:37 UTC完成 **500/500**，8卡/2实例，未知请求0。入口至评分1565.286秒、**3.131秒/条**，比C64同口径缩短6.65%；至生成释放1454.200秒，比C64的1566.862秒缩短7.19%。官方SLU-F1 **71.6907%**、Intent **85.2%**，1000调用、输入6,179,793/输出1,648,956 tokens。全500断点、1000请求/响应/FIT核验通过；终态归档394,045,440字节已校验。剩余0、ETA0。单轮随机输出、输出长度和缓存等存在混杂，不能把精度变化归因于并发，也不能宣称全局最优。学习后继共享接线和真实准备/注册已完成；最近核验时尚无新生成，持续队列目标尚未达到。

[完整C64 REAL500结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-concurrency-real500-c64-result.json)

## 等待与效率改进

最新C64 REAL500完整500条debug：槽位等待445.959秒/条（P95 1031.905），两次HTTP累计307.422，执行器1.080，上下文0.555，FIT2.355（容量等待1.592），音频读取0.039，checkpoint0.010。500/500计时与正式断点绑定，无截断。整批提交产生的客户端等待不能直接视为NPU空闲；嵌套/并发区间不相加。优先调度/请求供给，不能把等待归于数据搬运。


C32完整100条：槽位等待51.251秒/条，HTTP两请求累计162.074秒/条，执行器等待0.868秒/条，上下文0.576秒/条，FIT2.370秒/条（其中容量等待1.475），音频文件读取0.045秒/条，checkpoint0.009秒/条。嵌套、并发区间不能相加。

首次身份校验约86.6秒为进程成本。同进程缓存已工作；历史来源校验局部优化35.042→2.854秒，不能称整体实验12倍提速。当前优先修调度/请求路径和任务间空档，原始音频预加载并非已证实主瓶颈。

队列容量/结算修复基础上，权威callback兼容补丁76项测试通过；公开路径adapter的等价移植及真实runner可选入口现有83项测试通过，涵盖工具后模型续接、实际slot准入、失败排空与已知响应保留。生产checkpoint配置及真实吞吐仍待验收，C96使用冻结版本完成。normal/debug已分离；逐请求服务端排队、prefill、decode与audio encoder细分仍待完善。CPU评分、分析与归档应异步接续，监测保持600秒或终态事件。

Ceph故障证据更支持旧内核客户端问题；热状态已改本地持久盘并异步归档，内核缺陷本身没有修复。保留fsync、响应、来源与未知请求保护。

## TFRL结果、成本与结论

| 候选 | 评估量 | 相对同轮lock的SLU | Intent差值 | 判定 |
| --- | ---: | ---: | ---: | --- |
| current-seed vote | 625/625 | −0.4040pp | — | 家族停止 |
| TF-GRPO 63条经验 | 312/312 | −0.4813pp | −1.9231pp | 不晋升 |
| 短ID消费 | 312/312 | +0.6731pp | +1.6026pp | 不晋升，区间跨0 |
| Dense经验 | 312/312 | +0.6729pp | −1.6026pp | 不晋升，区间跨0 |

Dense两臂SLU为66.7400%/66.0671%，Intent为76.9231%/78.5256%；SLU差值95%区间[−1.3783,+2.7697]pp。8卡/2实例、936调用，生成1891.170秒（6.061秒/条），输入6,870,731/输出2,017,156 tokens，未知请求0。该学习链另有309次历史/成功综合调用，输入6,032,239/输出761,689 tokens，失败成本保留；并非全项目总账。

采用Training-Free GRPO的轨迹摘要、语义优势、分组经验更新与综合流程，参数冻结。部分奖励在174个全错组中仅让51组有区分信号，123组仍同分；不能靠重复同样轨迹解决。

当前优先改知识构建，保持消费固定。来源与H1反例发现类型混用、条件丢失和冲突，最新5条条件规则已拒绝进入NPU评估。证据约束综合代码65项相关测试通过，原生模板CPU计量已完成：单次51组需72,133输入tokens，明确超限。新CPU规划器保留51组/102操作分3批，各17组，输入30,270/30,615/30,365tokens，加16,384输出及1,024余量均在48k内；20项测试通过。真实原生来源审计已通过，51组/102操作逐组绑定，逐来源成本307+1+1=309次与总账一致，未知0；来源/规划/历史导入48项测试通过。正式policy/job绑定已完成，跨批最终综合及实际native FIT仍待完成，没有新候选效果。消费排序/回退保留为后续独立实验。

## 数据、LoRA与尚未完成的研究证据

固定H1/H2为313/312，合计625条；名单稳定但不是已统计确认的难例集。625覆盖52/60意图、43/55槽位、144/432种TRAIN实际关系。当前来源隔离下没有额外TRAIN可补抽；先复用历史证据、有限补测后固定难例子集，扩大覆盖须明确知识来源划分影响。H2已多次用于开发，不能称未接触的确认集。最终完整13,078条test不用于调优，历史采样汇报不使其自动失效。

LoRA独立镜像与meta/导入验证完成，主Thinker限定192个注意力模块、约1337万可训练参数，塔与投影冻结；tiny音频/冻结特征forward等价。生产权重训练、反向、checkpoint恢复、adapter回灌及多模态回归尚未完成。独立Astra静态对抗性审查已交付：执行前要求共享入口、完整wire FIT和原生恢复，候选发布前要求跨批融合与语义支持核验。

## 下一阶段与决策

当前没有需要新增用户授权的阻塞。固定500工具验证与交接已完成，C96同名单工程确认已完成，下一步锁定完整推理配置并补齐学习任务接线；CPU并行完成真实队列接入、grounded综合预算/来源绑定和难例证据。候选通过H1语义检查再安排完整H2配对，后续固定更大开发验证和真正跨轮RSI，冻结后全量test。只有有持续积压及服务余量证据时再向更高客户端并发探测，避免重复小样本扫参。

用户已确认：数据覆盖和精度—成本两项按建议推进，先复用固定数据补齐难度/覆盖证据，版本化记录必要扩展影响，保持既定精度门槛并配对汇报成本。**LoRA暂缓**，保留环境与适配成果，当前不启动生产权重训练或切换训练资源。优先系统效率、可靠运行与可信轨迹采集；独立Astra审查继续，先聚焦当前主线。

## 证据链接

- [并发结果与代码边界](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-02-concurrency-results-and-next-actions.md)
- [难例集与覆盖契约](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfrl-hardset-contract-zh.md)
- [H1反例审查](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-conditioned-h1-counterexample-review.json)
- [LoRA环境验证](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-verl-omni-environment-zh.md)
- [Dense H2完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-01-dense-h2-full-result-zh.md)

用户最新方向：先保证有效NPU后继队列和已识别工程修复，再聚焦TFRL设计与优化；不无限扩展工程扫参。讨论重点是难例学习信号、知识构建/消费、规则支持与反例、固定数据配对验证和跨轮RSI。

## 分批学习接线与验证

共享FlightRuntime已接入显式grounded注册、来源预检、metered caller、原生FIT接口、artifact封存和NativeContactReplay。103项运行时回归及后续47项任务/真实FIT路径/封存测试通过（组合重叠，不相加）；网络端点仍为测试替身。真实任务已CPU准备成功：51组/102操作、3次生成和3次FIT预算，完整309次历史成本绑定，新增生成0。注册、预算身份切换和准入已完成；首次启动被生产vLLM身份兼容检查拦在请求前，0新增模型/tokenizer调用，修复与回归进行中；分片不会被发布成最终候选。

[接入与验证边界](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-grounded-runtime-integration-zh.md) · [独立对抗性审查](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-grounded-adversarial-review-zh.md)

## 开发顺序与两阶段研究路线

用户明确：**先完成功能特性并用测试锁定基线，再集中优化非功能质量**。当前优先补齐有证据的知识更新、跨片融合、配对评估、保留/回退和下一轮轨迹采集。实验正确性缺陷及时修复；缓存、进一步并发扫参及更细观测按实测收益排序，不无限扩展工程。

第一阶段：系统构建、TFRL轨迹优化与稳定采集。第二阶段：依赖第一阶段稳定系统和轨迹的LoRA系统级强化学习；目前仍暂缓生产训练。已有TFRL轨迹可用于诊断和适用的监督初始化，不能直接冒充新策略的在线RL rollout。

[可复用功能/非功能工程规范](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/development-and-quality-contract-zh.md) · [两阶段路线与验收](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-02-two-stage-rsi-roadmap-zh.md)
