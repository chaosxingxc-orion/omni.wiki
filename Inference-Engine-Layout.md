# 两个 TP4 与 TFRL 实验执行

状态：2026-11-05 已完成两个四卡实例部署。第二实例已通过实际健康、模型身份、runtime与session注册；不做布局研究或吞吐扫参。

## 资源与任务

- 卡0–3：保留现有 TP4/8200，48K、max-num-seqs128。立即推进已授权 ACE candidate0 固定80条诊断，客户端C16；不等待另一实例迁移。候选测试实际消费来源约束，不仅凭ACE算法名声称知识构建改善。
- 卡4–7：两个TP2已合为TP4，64K、max-num-seqs128、token batch2048。`/health`返回200，模型列表报告max_model_len=65536；运行/等待请求均为0。固定原镜像与模型，旧两容器停止后保留。新profile为`qwen3-omni-explore-1xtp4-s128-b2048-ctx64k-v1`，model为`bf16-thinking-explore-tp4-ctx64k-v1`，session为`serving-explore-tp4-ctx64k-v1`。
- 两条持续研究线为知识构建与知识消费。TF-GRPO、ACE、Reflexion作为构建/经验方法对照；GEPA主要优化消费节点，方法跨线时显式声明学习对象。算法不各占一个实例，依赖任务用DAG表达。

## 接续与效率

A0已经13,078/13,078完成且正式评分封存，不再安排重跑。Reflexion候选2的现有双臂分析由CPU核验原预测、请求来源、评分与哈希，不重新生成80条。节点供给和空轨迹审计修复由其他负责人执行，主线程不重复开发。

切换前核对旧生产者终态、未知请求、真实租约及其他负责人占用，保留旧配置、历史响应和失败成本。部署与实验用既有脚本及外部配置，新服务需新profile、runtime receipt、session和队列绑定，不篡改旧身份。新服务健康不等于有实验负载，真实请求/完成轨迹才算有效产出。

每线提前准备独立后继；CPU评分、外部教师与NPU异步。教师只在本机运行，已完成ACE/Reflexion响应共享复用。监控按600秒或终态事件，报告完整样本/总量、秒/条、卡数/实例、ETA和tokens。当前无已证实的稳定TFRL收益，不能把迁移或启动写成精度提升。

## 本轮交付入口

独立执行任务为 ace-tp4-activation、tp4-lane-merge、reflexion-pair-evidence。状态以各自落盘报告和主线程验收为准，委派消息不是完成证据。完整公开基线见 A0-Full-Test-Baseline；实验结果继续原位更新Wiki。

## 已完成合并的运行证据

合并前A/B生产者分别退出0/1；240/80次生成响应与对应FIT封存和端点日志均验证，未知请求0。B旧租约在核验原PID消失、生产者身份及请求完整性后保留并清算。旧guard保留，新lane复用原A guard inode；旧lane保持退役标记，后继须使用新lane和新预检绑定。第一TP4的容器、PID及启动时间保持原值。

通用配置入口`configured_engine_merge.py`复用已有deployment配置、卡占用校验、实际进程身份和resident注册流程，单独支持多lane合并；context-only入口限制保持。固定镜像83项测试通过、3项跳过；旧全目录profile测试将partition误作profile的既有失败单独记录。部署0生成、0教师调用、0benchmark；4卡/1新实例，整体2个TP4，样本0/0、秒/条不适用、剩余0，精确启动成本未知。服务健康不证明实验满载或精度收益。

同一 BF16 adapter 在 32 条新录音、并发 8 下，原生与对齐引擎单条平均 decode 为 3.15 与 29.07 秒。单请求首 token 后的独立采集见[时延与逐层算子数据](https://github.com/chaosxingxc-orion/omni/blob/da201e415c2d5e23bab11fc80c704610929b1fe5/docs/operations/p-node-bf16-engine-comparison.md)。

第二组 32 条新录音经过实际筛样消费者，原生/定制端到端 4.50/43.66 秒，decode 3.05/26.56 秒。[训练、发布与服务端的 LoRA 精度，以及 KV 读页计时](https://github.com/chaosxingxc-orion/omni/blob/0dc8003aad8b331ece7828f31e897969f9854f89/docs/operations/p-node-bf16-engine-comparison.md)。

单改 KV 读页后，32 条新录音的定制/原生 decode 仍为 25.68/3.14 秒。原生与当前恢复训练端的 43 个同动作中 11 个概率超限；[计时、精度诊断与分母](https://github.com/chaosxingxc-orion/omni/blob/fc9b26544199b0bac0c9fe08d60e86528f50b6a3/docs/operations/p-node-bf16-engine-comparison.md)。

P 节点锁定[原生分段图 decode 性能参照](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-native-piecewise-c8-v1.json)。双 TP4、并发 8，64 条筛样与 32 条 RL 新录音；RL decode 3.28 → 2.65 秒、首 token 1.49 → 2.05 秒。相同动作概率 15/44 超过容差，未切换正式 RL。详见[实测报告](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

同一引擎、同一条录音和相同动作历史，原生 eager/分段图均有 4 个重复键的 raw logprob 跨度超过 0.02；已与 HF 对齐的参考 22 个重复键全部一致。详见[同历史复核](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

已核实同一发布件 384/384 个 LoRA 张量是 BF16。第 2→3 步保持观察到的更新量，单步改为从 BF16 权重起算并写回，LoRA A 中 84.71% 的非零更新会被舍入，B 为 0.28%。保留 FP32 主参数供优化器累积。另取 32 条新 RL 录音，定制 tile512 与原生分段图 decode 为 10.63 / 2.76 秒；精度诊断及其覆盖范围见[报告与复核入口](https://github.com/chaosxingxc-orion/omni/blob/df9fc04a/docs/operations/p-node-bf16-engine-comparison.md)。

两组 32 段新录音、TP4、并发 8：原生 batch-invariant 开/关 decode 3.33/2.89 秒，重复历史概率在本轮稳定，但相对 HF 的 36 个共同动作中 12 个超限；减小 MoE 归约的定制候选与配对原生的 decode 是 11.94/2.60 秒，二者都不替换正式 RL。[逐 token 时延分布和诊断分母](https://github.com/chaosxingxc-orion/omni/blob/1cf04dd6/docs/operations/p-node-bf16-engine-comparison.md)。

定制分块路径换回原生语言注意力：另外 32 条新录音，候选/原生 decode 6.014/2.817 秒，HTTP 9.988/4.752 秒。候选 338 个相邻 token 间隔中 186 个仍为 0.75–1 秒；39 个共同动作有 11 个概率差超限，不作正式 RL 基线。[配对时延和概率数据](https://github.com/chaosxingxc-orion/omni/blob/ecd19871/docs/operations/p-node-bf16-engine-comparison.md)。

prefill 只计算本卡专家的候选在 50 个共同动作上与 HF 的概率一致，32 段新录音的 decode 为 14.872 秒，同组原生为 2.802 秒；264/344 个后续间隔超过 1 秒。该项不锁定。[实测、分母和下一项注意力对照](https://github.com/chaosxingxc-orion/omni/blob/3c0254f9/docs/operations/p-node-bf16-engine-comparison.md)。

合并对齐注意力查询块后，32 段新录音持续 8 并发，候选 / 原生 decode 10.82 / 2.88 秒，超过 1 秒的间隔 210/343 与 0/357。50 个共同动作与 HF 同值，4 条完整序列同值，无独立 top‑1。性能未达到对照，未更换正式版本。见[配对报告](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

逐步计量对账了 32 条 RL 新录音的全部 344 个后续 token。纯 decode 步中位 113 ms，混合步中位 1,515 ms；混合步贡献 351.31 / 390.46 请求秒。并发输出确实共享同一步，但同一步有其他请求的 prefill 时也会一起等待。详见[逐迭代分解](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

前向内复用逻辑 KV 页地址，32 对新录音并发 8：候选 / 原生 decode 9.69 / 3.10 秒，50 个共同动作与 HF 相同，4 个完整序列同值。此前逐步窗口中，纯 decode 批大小首次出现均超过 1 秒，之后所有 29 步为 105–156 ms；计时中首遇形状仅占平均 0.89 秒/条以内。见[配对计时与分解](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

不同录音持续 8 并发下，定制侧平均有 7.75 条 HTTP 请求在途，抢占为零，70 个生成步有 64 个同时生成多条。混合步占累计相邻 token 等待的 90%；每步调度预算设为 1,024 后，与同组原生的平均 decode 仍为 9.150 / 2.742 秒，HTTP 为 20.261 / 4.742 秒，未锁为基线。[逐步实例及配额对照](https://github.com/chaosxingxc-orion/omni/blob/982fc98e/docs/operations/p-node-bf16-engine-comparison.md)。

RL/评测按上游整批交付计时：每批从提交到最后一条响应，统计有效条/秒、批尾和逐条 decode。当前对照每批 8 个不同录音，完整返回后才接下一批，保留各样本的采样 seed。旧连续补位混合步占比不能外推到整批。[口径与对照配置](https://github.com/chaosxingxc-orion/omni/blob/f4436c44/docs/operations/p-node-bf16-engine-comparison.md)。

固定批 4×8 的 92 个真实引擎步已与 4 个 TP rank、363 个输出 token 对账。定制端纯 decode 中位 112 ms，混合 prefill 时 1,447 ms。36 个混合步全部在各批首条完成前发生；已开始输出的请求无漏调，输出上限 128 未触发。[首条关键路径、逐请求与逐步台账](https://github.com/chaosxingxc-orion/omni/blob/613c911a/docs/operations/p-node-bf16-engine-comparison.md)。

每步 token 预算提至 4,096 后，四个不同录音批共有 20 个混合步，累计 46.23 秒，中位 2.401 秒。定制与原生每批 15.790 / 5.363 秒，有效吞吐 0.443 / 1.351 条每秒。5 条 HF 参考的 54 个共同动作及 5 个完整序列同值。[真实样本配对与每步明细](https://github.com/chaosxingxc-orion/omni/blob/62b110e6/docs/operations/p-node-bf16-engine-comparison.md)。

定制 prefill 的七层 NPU 区间中，attention/KV 是最大单项；另有专家归并与跨卡等待。按完整 token 归并、只算本卡 QKV 输出列、原生局部路由三项实测都未改善整批时延。正在验证同一调度步内把各请求的绝对 query/KV 边界合并为一次 TND FIA。[设备计时与候选结果](https://github.com/chaosxingxc-orion/omni/blob/9620b2cf/docs/operations/p-node-bf16-engine-comparison.md)。

真实录音固定 8 并发，稠密 FIA 批量读取物理页的候选与同组原生每批 11.039 / 5.375 秒，decode 4.424 / 2.266 秒。5 个独立 HF 诊断有 50 个共同动作与 4 条完整序列同值。直接用 paged FIA 时 7/39 个共同动作超出 0.01，在同动作验收处停止。见[读页实现与无桩计时](https://github.com/chaosxingxc-orion/omni/blob/a16ec46d/docs/operations/p-node-bf16-engine-comparison.md)。

锁定 [p-dense-prefill-c8-v1 工程对照](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-dense-prefill-c8-v1.json)：在独立实例上重用相同的预热与计时输入，4×8 旧/新批耗时 16.633/11.039 秒，四批各省 4.837–6.003 秒。同历史 305 个动作差零，24/32 条完整序列相同。仍约为原生的 2.05 倍，未切换正式训练。诊断版已单独核对取页、FIA、组包与输出；见[详细报告和 CSV](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

后半层图回放已在固定 8 并发的同样本对照中验证：稠密取页父版 / 新版 11.625 / 9.032 秒每批，配对下降 22.3%；原生 5.409 秒。302 个共同动作差零，25/32 完整序列一致，有效 30/32 与 27/32。下一轮优化锁定在 [p-dense-tile-graph-c8-v1](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-dense-tile-graph-c8-v1.json)，未切换正式 RL。

[1,024 行 prefill 性能基线](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-graph-tile1024-c8-v1.json)：同样 32 条真实录音固定 8 并发，512→1,024 行后每批 9.270→7.641 秒，四批均快；同组原生 5.505 秒。性能锁不授权正式 RL。相同 checkpoint 的 FSDP8 train/eval 验收使用自然产生的全部 371 个动作，按原序回放核对独立 top‑1。[逐层台账与训练精度口径](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

该基线已通过第 3 步 checkpoint 的训练前向验收：32 条自然录音、371 个动作，FSDP8 train/eval 与 TP4 的逐动作、整段 logprob 差均为零，top‑1 无翻转。唯一并列位置由隔离实例的全词表实测确认。没有执行 optimizer 更新，正式 RL 未切换。[验收数据](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-graph-tile1024-c8-step3-forward-parity.json)。

1,024 行基线在 8 并发下每批 7.641 秒。2,048 行四批均快，平均 6.934 秒，同组原生 4.965 秒。复用实际 FSDP8 train/eval，第 3 步上 326/376 个同历史动作、27 条完整序列概率差零。单内核读取 K/V 则增加到每批 10.821 秒。两项均未晋级。候选自身的全动作精度及独立 top‑1 仍需单独验收。[配对测量和逐项精度](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

2,048 行的定制与原生两端音频缓存命中都是 0/32。单内核 K/V 实验的定制与原生两端分别为 0/32 和 32/32，因此该轮原生时延受热音频影响。已在逐轮汇总加入两端缓存计数。

直接写专家输出缓冲后每批 7.831 秒，两快两慢，未晋级；344/379 个同历史动作、29 条完整序列的训练前向概率差零。[测量数据](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/graph-output-buffers-performance-train.json)。

锁定 1,024 行的独立诊断：97 步中，35 个混合步累计 19.44 秒，单步中位 584 ms；53 个纯 decode 步中位 125 ms，已生成请求漏调 0 次。混合步七个实测层以后半段输出投影、路由和专家计算区间最大。[逐步与逐层台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/locked-tile-boundaries-device.csv)。

在锁定基线上，合并 Q/K/V 投影使每批从 7.641 降至 7.292 秒（−4.57%），同输入冷音频原生为 5.505 秒。候选 318/383 个同历史动作与 FSDP8 train/eval 概率差零；尚无完整精度准入。[配对数据](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/graph-packed-prefill-qkv-cold-train.json)。

在完整 1,024 行 tile 图内减少无效专家计算，四批均快，平均 7.212 秒（−5.62%），同输入冷音频原生 5.505 秒。331/376 个共同动作和 27 条完整序列与 FSDP8 两种模式概率同值。[结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/graph-owned-routes-cold-train.json)。

锁定 [p-graph-wide-packed-qkv-c8-v1](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/performance-baselines/p-graph-wide-packed-qkv-c8-v1.json)：2,048 行＋合并 Q/K/V，C8 四批均快，平均 7.641→6.579 秒（−13.90%），decode 3.142→2.664 秒，同输入冷音频原生为 5.505 和 2.335 秒。训练概率目前覆盖 298/368 个动作；全动作独立验收由原控制器接续，正式训练未切换。

step‑3 的八卡 train/eval 前向已覆盖全部 32 条、368 个动作，逐 token 和整段 logprob 差零。366 个非并列位置 top‑1 差零；另外两个位置只回放所在的完整一批。[训练前向汇总](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-tiles-replay-forward-public.json)。

两个并列位置已由四个 TP rank 独立核清。新基线 step‑3 八卡训练、评估前向：32/32 条，368/368 动作，逐 token 与整段 logprob 最大差 0，top‑1 翻转 0。[最终回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-packed-argmax-forward-public.json)。

2,048 行基线上削减无效专家使每条 prefill 1.054→0.953 s，但整批 6.579→6.613 s；首批收尾拖慢，暂不晋级。同轮冷音频原生实测 4.916 s/批。[配对台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-packed-owned-same-round-native.json)。

已验收版本距冷原生的 1.075 s/批，65% 在第一条完整回复之后。合并纯 decode 的 Q/K/V 投影没缩短单请求 decode（2.664→2.694 s）；整批只一批改善，不晋级。[批次分解](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/graph-wide-packed-qkv-critical-path.json)。

单分块省略重复拼接也未改善整批（6.754 对 6.579 s）；继续在已验收版本的独立诊断实例定位收尾时延。[结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-single-piece-cold-train.json)。

真实 C8 下已对齐基线从 7.641 降至 6.579 秒/批，较旧版省 13.90%，相对匹配冷音频原生仍慢 19.52%。10% 容差对应 6.055 秒/批，还差 0.524 秒。32 条共 368 个动作的 train/eval 前向概率差均为零。[完整报告](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-node-bf16-engine-comparison.md)。

把跨卡通信放入纯 decode 图后，收尾快 0.089 秒，首条完整回复却晚 0.239 秒，整批由 6.579 增至 6.729 秒。此候选未晋级。[实验结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-decode-collective-cold-train.json)。

4,096 调度预算在 32 条真实录音上只省 0.042 秒/批，且 8/279 个共同动作超出训练误差阈值，不采用。[实测](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-packed-budget4096-cold-train.json)。

只清零 KV 末页比原基线慢 0.198 秒/批。原基线和匹配冷原生在第二批由同一条 20-token 回复收尾，首条到末条相差 1.059 秒。[分批数据](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/graph-wide-packed-qkv-paired-tail.json)。

跨层共享 RoPE 与 LoRA mask 实测 6.609 秒/批，沿用已验收的 6.579 秒/批基线。诊断中单步在剩 7 个请求时为 125.12 ms，剩 1 个时仍为 118.53 ms。[按批内剩余请求数分解](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-packed-boundaries-widths.json)。

交错 KV 取页使四批首条完整回复均提前，但整批延至 6.818 秒；未晋级。[测量](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-kv-interleaved-cold-train.json)。

只在 prefill 交错读 KV 页后，4 个真实八并发批次都更快，均值 6.390 秒，对比已验收版 6.579 秒、匹配冷原生 5.505 秒。仍慢于原生 16.08%，未替换基线。[性能和精度覆盖](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-kv-interleaved-prefill-cold-train.json)。

两个独立诊断窗口都完成了 32 条真实录音，展开后的 prompt token、并发、prefix 命中和冷音频条件一致。按纯 decode 步中实际剩余的请求数比较，两端各有 52 步。8 条时，原生 43.68 ms（6 步），定制 126.65 ms（5 步）。剩 1 条时，原生 41.44 ms（11 步），定制 117.89 ms（15 步）。各宽度中位数相差 76–84 ms，计时覆盖模型结果等待及条件采样，含打桩和同步开销。已部署单 query 行的隔离候选，检查能否削减每层对齐到 128 行的工作。正式验收仍取无桩整批时间和同 checkpoint 的完整精度。[逐宽度计数与时延](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/native-vs-custom-step-widths.json)。

只保留单行真实 query 并取有效 KV 前缀的候选实测 6.521 秒/批，父版 6.579，冷音频原生 5.505。四批三快一慢，单条 decode 2.664→2.680 秒。与 FSDP8 比较的 335 个共同动作有 11 个超限、29 条整段有 7 条超限（train/eval 相同）；该候选未晋级。[单行 query 实测](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-decode-single-query-cold-train.json)。另对已验收父版 52 个纯 decode 步、7 个抽样层逐一比较四个 TP rank：364 次中有 357 次，attention/KV 耗时最短的 rank 随后比耗时最长的 rank 花更久做 all-gather；两者后续区间时长差的中位为 0.508 ms。后半层后接专家 reduce 的对应计数为 364/364、0.347 ms。设备流区间含等待；这些相关性不能把时延全部算作通信。[逐 rank 计时](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-packed-decode-rank-intervals.json)。


八并发平均整批时延的 10% 容差为 6.055 秒。已验收版本为 6.579 秒，比冷音频原生慢 19.52%；相比上一已验收版本，prefill 1.264→1.054 秒/请求、decode 3.142→2.664 秒/请求，整批墙钟下降 13.90%。预热与计时录音分开，原生与定制的冷音频窗口分别运行。

对已验收算术做隔离计时，4 批共 53 个纯 decode 步，四个 rank、七个抽样层数据完整。各层先取四卡设备流时延中位再求和，每步 attention/KV 区间均值 8.496 ms，其中取 KV 页 4.632 ms、页计划和检查 1.379 ms、FIA 0.983 ms、组装 query 0.394 ms、复制结果 0.238 ms。首层页计划区间平均为 1.338 ms，其余抽样层平均 0.007 ms；而取页每层仍为 0.658–0.684 ms（首层与其余层两组均值）。后续 all-gather 区间为 12.822 ms，含等待其他卡；内外层不相加，打桩窗口不作晋级依据。新候选仅在纯 decode 按预先计算的行号一次收集两组连续 K/V，并对无效行补零；六组 CPU 对照逐位相同，实际收益与训推精度由无桩自然录音面板判定。[逐步、逐层区间](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-decode-attention-intervals.csv) · [统计及分母](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-decode-attention-intervals-summary.json)。


按行索引一次取出连续 K/V 后，四批平均 6.558 秒，比已验收版本省 0.022 秒，仍比匹配冷音频原生慢 19.13%。单条 decode 从 2.664 增至 2.713 秒。379 个自然动作中，308 个可比动作与 25 条完整序列在 FSDP8 train/eval 的概率差为零，另有 71 个动作和独立 top‑1 未覆盖。控制器保留原基线。加上 16 条独立录音的预热，六批累计活动墙钟为 56.869 秒，原基线为 56.407 秒。台账按候选实例计算每批放行到最后回执的墙钟，另计服务装载。[自然录音配对结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-decode-plane-rows-cold-train.json) · [预热和测量分账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/plane-rows-thermal-window.json)。


在相同的定制 TP4 上，将完整 prefill 分块的专家计算限制到本卡负责的专家，并在预热阶段准备配置的 decode 宽度。随后四批不同录音分别用时 6.679、6.380、5.630、5.463 秒，对上一个精度已验收版本平均从 6.579 降到 6.038 秒，每批少 0.541 秒（8.23%）。匹配冷音频原生参照为 5.505 秒，本次平均慢 9.69%，低于 10% 容差。预热 16 条的批时长之和为 28.707 秒，对照父版为 30.090 秒。单条 prefill 从 1.054 降至 0.940 秒，decode 从 2.664 降至 2.531 秒。本轮候选有效输出 26/32，父版与冷音频原生各 28/32。相应有效吞吐分别为 1.077、1.064 和 1.272 条/秒。独立 TP4 回放的 32 条、375 个动作及其原始概率全部复现。训练前向与独立全词表 top‑1 另验。[配对时延与训练覆盖](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/wide-owned-ready-widths-cold-train.json) · [预热与测量四批时长](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/owned-ready-windows.json)。


**已锁定 P 节点真实八并发推理基线 `p-wide-owned-ready-widths-c8-native-v1`。** 同一 step‑3 checkpoint 的八卡 train/eval 均覆盖 32/32 条录音、375/375 个自然动作。逐动作与整段 logprob 最大绝对差均为 0。独立 TP4 回放复现全部动作和概率。第一批有一个位置的最高分并列，读取全词表 argmax 后，375 个位置与训练侧的 top‑1 全部一致。6.038 秒/批相对匹配冷音频原生慢 9.69%，达到平均批时延门槛。验收范围为固定批形和该 checkpoint 的前向，优化器未更新，正式 RL rollout 尚未切换。[训练精度回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/owned-ready-argmax-forward-public.json)。


2026-11-22 发布并启用固定 step‑3 的八并发 P 筛样基线。旧任务在 31,926 条有效结果处排空，16 条在途均正常返回。首次部署沿用了源主机的启动身份，16 个请求在生成前被拒绝。修复目标主机身份绑定后，两路均取得适配器激活回执，原 16 条全部返回有效结果，失败尝试独立保留。每路首批耗时 21.1、21.3 秒。接下来的 16 批覆盖 128 条不同录音，从客户端登记到整批返回平均 6.503 秒，两路合计 2.19 条有效结果/秒。北京时间 20:27 已取得 32,187 条有效结果，按配额可入选 2,505/5,000。合成错例累计产出率 2.98%，剩余候选需达 8.48% 才能补足。正式名单尚未封存。[切换与计时回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/engine-profile-bf16/p-screen-release-cutover.json)。

2026-11-22 性能对照结束后，筛样调度扩为两台主机各两套 TP4，每路八并发。此前沿用对照阶段的两路派发配置，另外两套实例仍占卡但没有消费筛样任务。第 33,798 条处排空后，统一调度从原账本恢复，四路均消费未重复录音。四路首批全部返回后的 60 秒内，新增主机两路有效回执分别为 64、57 条，原主机为 64、63 条，合计 248 条，4.13 条/秒。北京时间 20:40 已有效筛选 34,110 条，可入选 2,585/5,000。
