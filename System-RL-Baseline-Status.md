2026-11-29｜P step 93 全量 TEST 已完成：13,078/13,078 条有效，未决 0。相对冻结 P，P@1 从 80.05% 升至 80.85%（+0.80 个百分点），P@3 从 92.77% 降至 90.07%（−2.70 个百分点）。双 TP4 阶段 24 个完整块共 6,144 条，含评分的共同墙钟为 1.301 条/秒。15 个同长度稳态请求窗中位 1.344 请求/秒、最低 1.311，历史同卡组的同长度滚动峰值为 1.248。两路服务已排空并释放原评测租约。该比较仅验收 P 评测吞吐，不能归因于 rank，也不代表端到端 SLU 收益。

2026-12-01｜独立 system 双臂同一批 7 条官方 TRAIN 录音，锚和候选分别封闭 110、113 个原生回包，均无未决。固定镜像复算得到有效答案 4/7→6/7、意图正确 0/7→1/7、联合正确 0/7→0/7、官方 SLU F1 0.29730→0.30000。候选 1 条在 P 阶段退出，其余 6 条进入 D 时均缺正确意图或槽值。正式采用门返回 hold。正式三次更新和双实例 LoRA 生效均为 0/3。

独立评分入口从封版显式加载官方模块。固定镜像断网复算逐条一致，新增请求为零。真实封存窗验证每个任务可单独声明 TRAIN 名单、顺序及来源。D 独立验收使用同一配置化输出契约，同报文真机配对待验。

历史 step 3 是 r8/alpha 16/dropout 0；引擎预留 rank 容量为 16。step 93 的 adapter 为 r256/alpha 512/dropout 0.1，服务容量为 256；两者缩放均为 2。训练从新的 rank 档位初始化时，使用独立优化器和训练计步；从同一作业恢复仍使用原 checkpoint。Q/K/V 继续复制 A、按输出切分 B，O 继续按输入切分 A、复制 B。

启动及热切现在以封闭精度配置中的 rank 和算子缩放核对已发布的 adapter 元数据。两种投影路径均使用该缩放在 BF16 转换前还原 B、再对投影结果应用缩放，因此改变 alpha 时不能沿用旧倍率。热切会在卸载旧 adapter 和清缓存前拒绝不匹配。CPU 对照覆盖 r8/r16/r256 在 alpha/r=2 时通过、倍率或 rank 不符、摘要变化和非均匀缩放拒绝；线上评测未重启。不同倍率须另封精度配置并通过同动作验收。训练微批、梯度累积、学习率与 checkpoint 空间独立配置。

本轮每路保持并发 8、decode 图宽 1–8、prefill 2048 行、KV/prefix cache 和已验收的 LoRA 布局与精度。显存预算、图尺寸和调度 token 预算独立配置。prefill 算子的 2048 行和音频 encoder 的 2048 token 不等同于调度上限；下次部署可显式记录启动的 token 预算。同一输入和缓存状态下结合 HBM、批尾和同动作概率验证后，再提高并发或 token 预算。历史 4096 候选只缩短 0.042 秒/批，279 个可比动作有 8 个超出概率容差，未采用。历史短面板与本轮用不同 checkpoint、算术和负载，不能单独归因于 rank。

正式训练控制器现在可按封存的 S1 录音、fold 和实测错误类型读入名单，按窗口供给 rollout；抽样比例、seed 及每层纳入概率保留，P 的历史 80/20 协议不变。固定训练镜像 CPU 回放：10 个不同来源组件的历史录音，1 条独立检查，9 条按原顺序进入三个 3 条窗口；逐条读取了与筛样一致的请求、音频和标注。错学习阶段、错分母、错 seed 和不完整面板均拒绝。入口为 check_s1_controller_window.py；ROSTER.json、SAMPLING.json、NODE-POOL.json 仅由完整筛样结果封存。正式面板仍是 0/480；本次未派发 S1。正式 DATA 回执与成本登记、同动作 NPU 验收及首次优化器更新尚未完成。

KB v2 有效 TRAIN 的 P 前 Top‑5 已达 **106,018 / 107,060（99.0267%）**；S1 的 94,533 条为两份名单的交集。详见[实验总账](Experiment-Tracking)。

S1 可用静态录音 106,646 条；按现行 RL 的 P 前召回准入取交集后为 94,533 条。首轮 480 条已准备原始音频和官方标签，当前冻结回复为 0/480。训练候选名单仅在真实回复收齐后封存。[计数与读取验证](https://github.com/chaosxingxc-orion/omni/blob/5c5e69d/docs/operations/partner-handoff/s1-sampled-training.md)

训练目标和 checkpoint 来源现可分别配置。同一 S1 目标用基座 adapter 和真实 step 80 权重完成 CPU 读回，训练与推理包摘要一致。发布扫描按源码清单和 checkpoint 各 rank 文件清单执行。S1 冻结面板的 NPU 采样和实训仍待验收。[配置与发布范围](https://github.com/chaosxingxc-orion/omni/blob/c1efcb8/tools/system_rl/continuous_training/package/rl-ready-window-configuration/DEPLOYMENT-ENV.md)

P 训练仍使用每页 128 条录音的正式基线。微批生产者已回放 3 个真实更新；首轮只读 16 个封闭录音组，整批验收独立运行。固定镜像 CPU 对照通过，尚未替换正式 FSDP8 worker。[调用链、时间分解与验收范围](https://github.com/chaosxingxc-orion/omni/blob/fadf77b83b1a1ee848fe6a6292963dd07379fa32/docs/operations/partner-handoff/p-recording-wave-consumption.md)

**P 节点已切换为每 128 条录音准备一页静态材料。** 第 55 步已在原实验提交，8 卡实际消费 32 条录音的 128 条新轨迹；输入发布耗时由旧三步均值 38.60 秒降到 26.73 秒。[线上时延台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-recording-macros.md)

**原 P 训练已接入按版本复用的派发输入，八卡完成第 7 步更新。** 优化前 checkpoint 返回至下批首派为 244.624、242.984 秒，首次切换后为 100.668 秒；128 个真实请求均已返回。工程版本包括对导出文件的内容摘要核验，后续实验由同一配置入口启用。[时延台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-checkpoint-dispatch.md)

**P 节点 r256 正式训练已从 Clock 0 连续提交三步。** 每步 32 条录音、128 条轨迹；全局 loss 为 0.597369、−0.056478、0.030324，三份 checkpoint 已封闭，第 4 批由原控制器自动派发。三步工程验收通过；两次热步首派到首派为 793.928 秒和 782.636 秒，尚未达到 600 秒，也不代表 DEV 收益。[单配置入口](https://github.com/chaosxingxc-orion/omni/commit/427a84b)

两次从 checkpoint 返回到下一批首条派发为 244.624 秒和 242.984 秒，其中双端热切完成后仍有 140.472 秒和 140.244 秒。优先将逐样本不变的 CPU 准备提前，按不可变版本复用校验结果；训练请求仍须等新 adapter 热切、旧缓存失效且未知请求已对账。第 4 批 128 条实际请求两端各 64 条，每端等待峰值 61，KV 使用率峰值约 3.3%，没有抢占。此为基线，优化后的收益尚待同口径实测。

以下为历次运行记录。

**常驻 worker 已完成第 3 个正式更新，loss 0.0322433。** 本步 32 条录音、128 条轨迹，从首派到下批首派为 804.536 秒，训练输入组装和发布占 88.352 秒。原控制器已接续第 4 批。

训练输入候选按录音在各 rank 分工，组内复用静态音频和逐样本召回；服务热切支持按配置并发。32 组真实数据 CPU 回放中，各组还原后的内容摘要全部一致，组内音频字段的紧凑编码从 84.86 MiB 降至 21.21 MiB。两路历史服务各 4 份回执逐文件一致。新版本已经组包，正式运行的端到端提速待测。[实现](https://github.com/chaosxingxc-orion/omni/commit/1edf147)

**Clock 1 的 r128 LoRA 已在两套在线 TP4 上热切成功。** 各 4 个 rank 回读，逐 rank 比较 384 个张量，旧 adapter 卸载、缓存失效均成功。原控制器按新策略完成下一窗 128/128 个真实请求，首派到末回 58.444 秒，未知 0。八卡训练恢复使用已提交的命令级 checkpoint；上述采样时间不等于端到端优化步耗时。连续三步各 ≤600 秒仍未验收。[恢复实现](https://github.com/chaosxingxc-orion/omni/commit/175bdbe)

**P 节点训练包、推理包和控制器现在共享一份实验配置。** 固定训练镜像与推理机组包确认同一摘要；64 条轨迹配置联动测试、拒绝旧权重读取器、环境变化后恢复不漂移均已通过。双 TP4 服务返回初始策略 READY。r128 训练累计一次真实更新，尚未验证新包线上使用 Clock 1 或连续三步达标。[配置及部署入口](https://github.com/chaosxingxc-orion/omni/blob/8cc2d06/tools/system_rl/continuous_training/package/rl-ready-window-configuration/DEPLOYMENT-ENV.md)

**七档计算图通过 Clock 8 训推数值验收。** 128 条请求、1,382 个动作 token 与恢复的训练态分数零差，原始 argmax 无翻转。新图热诊断整批 50.00 秒；真实训练是否连续三步各 ≤600 秒尚待验证。[测量范围与对照条件](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-clock8-seven-graphs.md)

**P 节点正式训练已连续提交三次更新。** 从 Clock 3 恢复后，Clock 4、5、6 的全局 loss 分别为 0.20355810781084194、0.13397837143478242、0.1484938485412215。每步 32 条录音、128 条 actor 轨迹；累计消费 96/2949 条录音。独立观察器核对了三次参数更新、八卡 checkpoint 和样本游标。原控制器已使用 Clock 6 的新权重启动下一窗的真实音频验收，后续训练由原脚本驱动。

**Clock 5 已提交。** 全局 loss 为 0.13397837143478242（分母 128），累计 64/2949 条录音。八卡 checkpoint 已返回控制端，独立观察器已核实连续两次正式 loss。控制器已使用本次提交的新权重启动下一窗采样前的真实音频验证。

Clock 5 已收齐更新后 actor 的 128 条真实采样（32 条录音），首个派发至最后回执约 173 秒。八卡评分前 23 组的平均间隔为 77.1 秒。128 条含 88 个不同的组内评分键；候选可省 129419/402182 个 actor 无梯度评分 token，未测得 NPU 墙钟提速。正式已提交 loss 为 1/3。[完整耗时台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-formal-startup-incident-20261123.md)

**Clock 4 更新后已通过训推验证，Clock 5 已开始采样。** 同一台机器分时运行 TP4 推理和 FSDP8 评分。5 条真实音频、58 个动作 token，训练态和评估态的逐 token 及整段 logprob 最大绝对误差均为 0，top-1 翻转为 0。校验通过后，原控制器通过新实例发送了下一窗的正式 P 请求。这次校验没有增加 optimizer step。

**DEV 特征准备已完成。** 175、69 各用 8 卡、单卡每批最多 128 条，补齐 6,572 条新向量；复用 129 条原回执与 1,989 条同录音向量。派发至双机完成 109.1 秒，至本地封存 198.4 秒。固定镜像验证 8,690/8,690 条特征读取与召回，耗时 106.9 秒；每种来源各抽一条，均生成 1 个 P 和 10 个 S1 请求包。本次验收未调用模型；完整 DEV 推理及正式参数更新仍待执行。[验收台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/dev-feature-consumption.json)

**Clock 4 已正式提交。** 独立观察器从已封闭的八卡 checkpoint 读回全局 loss 0.20355810781084194（正式新增 1/3），累计消费 32/2,949 条录音。本步含 128 条独立采样、1,331 个动作 token；每卡 microbatch 16，全局 128。后续窗口须从更新后的 actor 重新采样。

**P 专项进入第一个正式更新窗口。** 11 月 23 日 23:03，八个 rank 均已接收 32 组、128 条真实轨迹和 1331 个动作 token，并写入 Clock 4 的更新意图。已补齐录音索引，复用了全部 32 组评分。当时新增全局 loss 为 0/3。[首步故障与耗时台账](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-formal-startup-incident-20261123.md)

P 知识库 v2 的动态 Top‑5 命中 106,018/107,060（99.0267%）。四套 TP4 筛完全部 106,018 条，均有有效 P 结果。正式训练集封存并由固定镜像读回 2,949 条：真实错例 1,290、真实命中 422、合成错例 659、合成命中 578。5,000 是采样上限，缺额来自真实错例 399 条和合成错例 1,652 条。正式续训断点为 Clock 3。 [交接说明](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/README.md)。

Clock 3 的双 TP4 训推验收已通过：补验的五条真实录音请求与独立 TP4 回放匹配，八卡训练和评估前向的单动作及整段 logprob 最大差均为零。本轮正式训练尚未提交参数更新。完整 DEV（8,690 条）基线准备曾因旧账本所在卷余量不足退出，原窗口已按零提交结清，保留原预算、请求账本与互斥锁后接续。新窗口的远端 CPU 计划在编码前因依赖缺失退出，原批次留待对账恢复。正式训练消费 0/2,949，新 loss 0/3。

本轮启动时，正式环境引用的探针路径指向较新的工作区版本，恢复锁定的探针与同包依赖后，在固定镜像中通过摘要和加载检查。部署配置仅提供 SSH 目标时，租约命令已能使用固定镜像的 SSH，但端口转发因缺少执行路径而在发单前退出。[端口转发修复](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/formal-provider-tunnel.patch)按原租约的环境规则选择 SSH，保留部署参数。原断点核验并接续同一租约后，缺少精度证明的推理实例收到的 5 个探针请求均返回 HTTP 200；此处只确认传输与服务响应，数值及参数更新另验。

观察器核对正式运行中前三次参数更新的全局 loss 和可恢复 checkpoint，达到目标后由控制器继续消费冻结的 2,949 条。Clock 1–3 的工程验收结果不计入。

正式 DEV 内层已接上任务授权期限，避免旧的 12 小时总限提前结束评测。完整 DEV 配置已通过固定镜像绑定检查，实际评测仍待名单封闭。

四实例真实 TRAIN 筛样累计 5,861 个引擎请求，平均 queue/prefill/decode 分别为 2.05/8.55/32.58 秒，请求计权 TPOT 3.306 秒/token。该流量与两条录音反复使用的并发 8 基准不同。[指标、分母及适用范围](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-rollout-inference-performance.md)。

P 筛样按域和召回排名估算全池错例，优先派发的历史难例单列。见[报告方法](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/screen-population-yield.patch)，完成时间以实际封存为准。 对原随机派发的前 2,048 条合成记录，实测 68 个错例；37,705 条合成候选的错例总量单侧 95% 上界为 1,708，低于目标 2,311。见[统计假设与复现入口](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/README.md)。

正式 P 窗口现用同一逻辑源码路径跨机传递消费者引用，恢复接口复用已验收 Clock 3 实现；[CPU 复验及范围](https://github.com/chaosxingxc-orion/omni/blob/3eae8731bf7f33d642faf7c722ce1bc7bbbadd6a/docs/operations/partner-handoff/README.md)。正式更新仍以训练回执计。

P rollout 的官方 TRAIN 标注索引已按数据源复用。在两域四条标注上，预热后绑定耗时 0.16 秒；独立窗口重建时 4.45 秒。详见[配置及测量范围](https://github.com/chaosxingxc-orion/omni/blob/c1ff5ec763c76051962f36f476f3231d2698edfa/docs/operations/partner-handoff/README.md)。

P 节点正式训练接续：固定镜像已用原八卡 checkpoint 验证 Clock 3 的续训启动契约，尚无本轮正式 loss。启动器按发布清单读取回执模块，Git 对象库只读挂载。[复现条件与修复补丁](https://github.com/chaosxingxc-orion/omni/blob/230e7847c50ad5bcf2e2916f79bb7e09947a8262/docs/operations/partner-handoff/README.md)。

锁定的 TP4 基线与 FSDP8 已用 Clock 3 复验：两条真实录音，5 条自然响应、54 个动作；训练和评估的单 token 及整段 logprob 最大差均为 0，top‑1 零翻转。独立诊断回放取 top‑1，正式服务保持原协议。此证据仅适用于该 checkpoint 和已覆盖的输入。

P 节点在同一严格确定性 FSDP8 谱系完成三次 optimizer 更新。每步使用两组 TRAIN 录音和 8 条轨迹，三步分别有 86、98、91 个动作，全局 loss 分别为 0.6874986886978149、0.8127936070072792、0.8128709792945301。每步 8 个 rank 正常退出。第 3 步 checkpoint 保留原 Adam、scheduler、RNG 状态，Clock 为 3，累计消费 6 组。

已锁定唯一四卡推理工程基线 **`tp4-batched-decode-v2`**。两台机器各运行一套 TP4 候选和一套 TP4 原算术对照，共用 16 卡。26 轮无探针测量、每侧合计 148 个真实请求，逐轮按请求计权的 decode TPOT 全部低于上游 55.84 ms 的十倍。原始输入是两条真实 P 录音，不同并发、seed、进程和缓存窗口复用相同逐样本供给。

| 每实例并发 | 轮数 | 每侧请求数 | 首轮 TPOT 范围（ms） | 热轮 TPOT 范围（ms） | 最慢轮 / 上游 |
|---:|---:|---:|---:|---:|---:|
| 1 | 10 | 20 | 102.75–105.04 | 101.69–107.96 | 1.933 倍 |
| 4 | 10 | 80 | 109.97–342.21 | 137.48–297.79 | 6.128 倍 |
| 8 | 6 | 48 | 390.68–558.23 | 124.57–235.69 | 9.997 倍 |

在同一台机器、相同的两条录音上，旧基线并发 4 首轮/热轮的请求 TPOT 为 752.05/1404.15 ms。新版本两个窗口的首轮为 342.21/112.43 ms，热轮为 297.79/137.49 ms。取各自较慢的复测轮，新版本仍分别快 2.20 和 4.72 倍。四轮共 32 对请求全部自然生成相同序列，352 个动作的原始 logprob 逐值相等。

并发 8 最慢轮的 TPOT 为 558.23 ms，ITL 为 562.97 ms，阈值按公开的 TPOT 判定。并发 8 仅在机 A 测过。固定动作回放 8 对、86 个动作，单 token 与整段概率差均为零，top‑1 零翻转。每 rank 384 个张量读回、KV/prefix cache 和 reset 均有回执。训练准入独立，正式训练仍为 0/5,000。

[固定版本与实测报告](https://github.com/chaosxingxc-orion/omni/blob/tp4-batched-decode-v2/docs/operations/p-rollout-inference-performance.md)

同机 TP4、step 3 LoRA 的真实语音 decode，单并发 5,422 → 322 ms/token，22 个输出 token 和概率逐值一致。图与输入都预热后，5,526 → 190 ms/token（29.1 倍），26 个 token 与概率一致。并发 4 为 6,965 → 1,638 ms/token，8 请求用时 241.79 → 117.24 秒，其中 2 对采样序列出现分叉。上游昇腾 55.84 ms/token 实测用 vLLM 0.33.0，硬件与请求长度不同。正式训练仍为 0/5,000。[实测版本、分母和原始回执摘要](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-rollout-inference-performance.md)。

第二台同机复验：串行热缓存 5,395 → 197 ms/token，26 个动作与概率相同；热并发 4 为 7,448 → 1,448 ms/token，8 对共 90 个动作与概率相同，墙钟 215.55 → 67.36 秒。两台均达到串行目标，并发仍需优化。

P decode 同机对照：跳过 MoE 空专家权重块后，真实语音串行 ITL 5.427 → 3.797 秒，22 个动作及概率逐值一致；并发 4 为 5.989 → 5.685 秒，有 3/8 对采样序列分叉，候选待完整验收。上游 [#10631](https://github.com/vllm-project/vllm-omni/pull/10631) 的 55.84 ms 实测使用 vLLM 0.33.0、Ascend commit 221fb096c、CANN 9.2.1、Runner V2。[版本与实测](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-rollout-inference-performance.md)。

本次补测并发 2／8 的 ITL 为 6.087 → 5.566／8.617 → 7.301 秒，32 个真实请求已排空。三个独立采样的纯 decode 步在 rank 0 每步均有 5,040 次 all-gather 和 1,488 次 grouped matmul。Qwen 首发公开安装分支配 vLLM 0.9.2 CUDA wheel，技术报告 Thinker 单并发 75 tokens/s 未披露实测版本。

每层完整专家固定归属到四个 rank 并在 LoRA 激活后预备投影，单实例并发 1／4 的后续 token 间隔为 1.272／1.550 秒（同机 5.426／6.956 秒）；并发 4 的 8 请求墙钟 242.60 → 119.20 秒。另一台机器上的固定路由候选串行 1.242 秒，离 558.4 ms 还有 2.22 倍；候选仍待并发精度复验。

两套 TP4 均已在线，依次在常驻基础模型中热切到第 2、3 步 LoRA。第 3 步切换确认卸载旧 adapter、重置缓存，每实例四个 rank 各读回 384 个张量。两条新权重语音请求共 20 个动作。从第 3 步恢复的 FSDP8 在训练与评估模式下，最大单 token 差、整段 logprob 差及全词表 top-1 翻转均为 0。正式 TRAIN 和 DEV 评测仍待完成。 [三步与部署验收](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/system-rl-training-topology.md)。

第 3 步采样均值 75.68 秒／请求，包含全词表取证和实例内串行。FSDP8 容器耗时 400.21 秒，从模型就绪到更新意图约 191 秒，从更新意图到 loss 约 43 秒。两条热切后的诊断请求首 token 为 54.18／52.95 秒，预处理缓存各命中一次。常规吞吐仍待独立测量。

双 TP4 在第 3 步 LoRA 上完成 48/48 个短测请求，已排空。每实例并发 1、2、4 的同组同实例吞吐分别为 0.394、0.546、0.946 组/分。当前解码间隔 5.5–6.4 秒，公开同款模型在 Ascend 多模态文本输出中约 56–67 毫秒/输出 token（负载不同）。优先精简校准重复计算，并将运行时升级作为独立对照。正式训练 0/5,000，三步仍是有限验收。 [回执、对照与版本判断](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-rollout-inference-performance.md)。

前置审查实测：两批从训练配置落盘到容器启动约 10 秒；合并远程读写后，控制端提交到无卡预检通过中位数由 7.02 秒降为 6.68 秒。约 5.5 分钟的更新前等待，主要发生在容器启动后的模型加载、恢复和同动作评分。[阶段分解及后续方案](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/p-training-preflight-latency.md)。

以下为历史记录。

真实 P rollout 更新态复验：在同机，冷请求 12 动作与 HF 逐值一致；跨录音部分命中时热请求 11 动作的最大单 token 差 0.042679，整段差 0.041136，固定 4096 行没有修复。正式训练仍为 step 1。本次将实际 LoRA 投影实现补入统一源码锁；发布副本 9/9 匹配，历史现场仍有 3 项不同。[发布和复验](https://github.com/chaosxingxc-orion/omni/blob/a67a28bab/docs/operations/partner-handoff/p-rollout-cache-parity.md)。

实际 P rollout：同机更换请求历史后，跨录音共享 2,176 个文本前缀 token 可逐值复现原来的 11 个动作及行为概率。正式训练仍为 step 1。对照原发布与现场的 8 项关键源码，5 项一致，3 项不同。已发布[复现结论、源码审计和验收口径](https://github.com/chaosxingxc-orion/omni/blob/17c1071cb/docs/operations/partner-handoff/p-rollout-cache-parity.md)。

2026-11-20：独立推理主机上的两套 TP4 已排空并正常退出。当前批次的 8 个请求均已对账，推理租约已释放，8 张 NPU 卡均无运行进程。该主机暂停派发和自动恢复。

此前验收中，两套 TP4 在独立推理主机部署并启用 KV 和 prefix cache，每个 rank 读回 384 个严格首步 LoRA 张量。两实例对同一条真实录音各完成一次请求，共 20 个实际动作。训练主机从同一 checkpoint 恢复，8/8 rank 正常结束；训练和评估前向的最大单 token 和整段 logprob 差均为 0，top-1 无翻转。两条诊断耗时 105.58 / 107.66 秒，含适配器装载和全词表观测。训练仍为 1/3，尚未测量常规 rollout 吞吐。 [跨机复核回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/cross-host-active-parity.json)。

严格确定性 P 首步的同一份八卡 checkpoint 已完成同机更新态校准。四卡/八卡的 384 个 LoRA 张量、梯度及 Adam 更新逐值一致。两套 TP4 在旧版请求排空后切到新权重，清除旧缓存；两条录音共 6 个新权重请求、70 个动作，HF train/eval 与 vLLM 的单 token 差、整段差和 argmax 翻转均为 0。本次未执行连续训练或 DEV 评测。 [配置与回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/README.md)。

历史记录：

八卡 FSDP 完成并恢复 P 节点第 1 步：loss 0.68749869，2 组、8 条真实轨迹、86 个动作 token。两套 TP4 均已装入第 1 步 LoRA 并失效旧缓存。用相同操作数重放证实第 0 层 Q/O 基础投影受实际 560 行分块影响。改成分组 GEMM 后，第 0 层已观测边界逐值相同，提示首差移到第 1 层。同动作最大 token / 整段 logprob 差为 0.108583 / 0.079442，零 top-1 翻转；仍未过 0.01 门槛，第 2、3 步尚未执行。[拓扑、对照与恢复入口](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/system-rl-training-topology.md)。

**当时的接手点：** 原八卡首步更新后的权重在一条真实语音、两次 TP4 自然解码上，与恢复后的 FSDP8 训练及评估前向逐值一致。独立的严格确定性首步中，四卡与八卡的全部 LoRA 梯度、Adam 状态和更新量也逐值一致。原双机服务已经释放。尚无连续训练及 DEV 收益。 [合作交接](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/README.md)。

以下为此前的实验记录。

以下为历史记录。

最新两条录音批量对照 4/8 个请求通过；第二条未对齐，P optimizer 更新 0。此前同机同四卡已验证单条原始录音的冷暖缓存（暖命中 4608/4656），并完成整模训练模式反向。10/10 个固定动作分数与冻结参考相等，6,684,672 个 LoRA 参数梯度覆盖完整；P optimizer 更新 0，更新态与多样本未验收。 [同机验收报告](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/same-host-training-parity.md)。以下为历史记录。

P 验收的采样范围已随训练目标缩减，新配置已由固定控制器启动。成功 optimizer 更新仍为 0，前三次 loss 尚未产生；正式镜像未发布，S1 训练未启动。

已证实根因：诊断目标设为 P，但采集器仍用四节点默认配额，导致无关的 S2/D 请求阻塞 P 验收。修复把诊断 Clock、实际请求筛选、完整 logits 观测、token 与容量预算统一到显式配额。P 训练每批仍为两组、每组四次新采样；诊断只采 P 和必要的 S1 因果对照，S1 不参与这轮梯度更新。未改变采样温度、输出截断或因果控制验收要求。

| 配置项 | 原配置 | 新配置 |
|---|---:|---:|
| 每轮诊断 HTTP 上限 | 32 | 16 |
| 诊断采集逻辑 token 上限 | 376832 | 139264 |
| 诊断采集记账 token 上限 | 1130496 | 417792 |
| 完整 logits 观测请求上限 | 16 | 8 |
| 诊断保留记录上限 | 6 | 4 |
| P 训练每批请求数 | 8 | 8 |

以上是配置上限，不是实际吞吐或实际占用。旧任务通过原 watchdog 恢复，全部所有者终态已核验；新增五个 HTTP 请求（含端点验证）、已完成轨迹和历史成本保留，无未知请求重发。新版本复用旧数值实现与已封闭端点证据；重新采样只用于当前未通过的实际概率验收与后续 on-policy 更新。

验证：13项请求选择/负例检查、6项真实迭代配置与容量检查、5项真实输入隔离检查、6项最终启动配置核对通过。原奖励53项回归沿用；reward 为正确意图第1/2/3位得1/0.75/0.5，未命中0，P pairwise辅助项为0，SFT尚未开启。新配置已在远端实际派发：诊断 Clock、请求名单和服务 logits 配额均为 P/S1，S2/D 为零。独立固定镜像对两条真实 TRAIN 输入的实际消费复验通过。常规首次启动入口也已接入统一范围绑定并通过8项配置检查；当前接续任务无需重启。真实数值通过与训练成功仍待结果。

每批 P 训练对同一输入的四个新输出分别按正确意图的名次评分。当前有限验收重复使用同两条 TRAIN 输入，更新后按新策略重新生成；不能用它估计全训练集的名次分布或收益。loss 报告只读取控制器已接收的封闭更新返回和 checkpoint 元数据，验证步号连续、分母和摘要；真实返回格式的五项 CPU 测试通过，测试数值不计入实验。

正式 TRAIN 的 P 难例分层随学习配置绑定 position_reward_v1：前置召回包含正确意图时，历史第 2/3 位和未命中进入 80% 待改善池，第 1 位进入 20% 保持池。由封闭 TRAIN 请求、原始排序与标签用同一 scorer 离线计算；拒绝缺证和矛盾记录。保留真实/合成配比、原始系统结果和每条抽样概率。固定镜像中的 24 项 CPU 检查通过；v310 是正式采样候选，未在全 TRAIN 派发。v308 已完成 8/8 个诊断 episode、16 个响应和 182 个输出 token。P 七个有效、一个协议错误；S1 八个有效。回收器先前把样本来源引用的全量人口文件误列为本轮传输依赖；现核对封闭版本、池清单和引用，继续验实际 records/outcomes。已启动的传输也不再重做启动前的冷输入准备。11 项 CPU 检查通过，同一封闭批次的 396 个文件通过原路径读取，正在接续数值验收。尚无已提交的 optimizer 更新。

正式 P 阶段在完整 DEV（8690 条）上按配对的名次奖励选模，并检查 Top-3 净覆盖率不下降和既有系统指标。前置召回未命中的录音仍保留为零分。v315 的固定镜像测试验证了覆盖率持平时的排名提升、覆盖率下降时拒绝晋级和完整分母。测试无模型调用，尚无真实 DEV 收益。

本轮八卡数值验收已返回失败。P 的 10 个输出位置中第 1、8 个超出 0.01 的同动作 log-probability 差阈值，最大 0.518165；S1 对照的 12 个位置中第 5 个超限，最大 0.332003。HF 同输入重复前向差为零，全部输出位置 argmax 未翻转；从完整 logits 重算与各端记录之差小于 3e-7。已定位输出行，首次内部算子分歧尚未证实。更新 0 次。

下一步依次为：完成 P 与必要对照的实际概率验收、取得同一 optimizer 的连续三次真实 loss、验收后发布镜像、核验 S1 可训练范围。三步工程验收不代表完整 TRAIN 训练完成或 DEV 收益。

正式 P 节点的默认配置现已同时绑定位置奖励和 TRAIN 难度抽样。前置召回含正确意图的录音才可入池；历史第 2、第 3 和未命中共同构成 80% 待改善组，历史第 1 构成 20% 保持组。真实/合成配比由原采样配置控制。历史动作仅用于分组；训练使用当前策略的新动作。已用固定镜像验证默认配置的宏解析、奖励一致性和冲突拒绝；没有由此产生训练更新。

在原推理镜像内用 CPU 重放被拒绝的 P 请求和 S1 对照（同一段语音、两个提示）。与封闭的训练输入逐值比较：51200 个波形采样点、每请求 128×320 个 BF16 音频特征、两个提示的 token ID 和三轴提示位置完全一致。此证据覆盖模型入口，不含原运行中的音频塔、逐层激活或 decode 中间张量；同动作概率差仍未解决，训练更新次数为 0。

首次在保留的同一条失败输入上重放音频卷积段：单卡使用已安装的 HF、vLLM 前向方法、checkpoint 权重和现有 conv1 修复，记录三层卷积的输入、输出及首个投影的输入。7 个观测点的 BF16 差异均为零。此结果覆盖短卷积段，不代表音频编码器或整模型完成验收；下一处要比较投影输出、音频编码器出口和解码器入口。

在同一输入的单卡重放中，已把对照延伸至音频编码器第 0 层入口：包括卷积后的投影输出、参与加法的位置向量，以及形状为 42×1280 的隐藏状态和序列边界，11 个观测点全部逐值一致。尚无完整编码器输出及真实 TP4 生成中间轨迹的对照；下一步应先比较编码器出口与语言解码器入口，再决定向哪个模块内部定位。

同一条失败录音在两端处理器产生的 42 个音频占位位置逐个相等。P 提示中的零基位置为 2262 至 2303，S1 对照为 2181 至 2222。音频塔出口和实际送入语言模型的向量仍待对比。

同一失败 P 输入在原训练镜像中重放：525 个冻结音频权重、32 个音频层，音频塔出口形状 42×2048。进入语言模型的 42 行与音频塔出口逐值相等；已保留全部层输出和语言模型入口。此项为单卡子模块重放，未运行语言层或优化器；须与原推理镜像 TP4 的同输入结果配对。

四卡重放已通过具名 RPC 执行音频塔，但在拼接提示时失败：诊断程序把音频位置掩码放在设备上，推理引擎用 CPU token 作布尔比较。现已按引擎实际接口把该掩码留在 CPU，用原输入复验。此处修复的是观测程序；尚无跨后端数值通过结论或成功训练更新。

原失败 P 音频的四卡重放已成功退出，四个 rank 均取回 32 层音频输出及提示拼接张量。音频第 0 层输入 53760 个 BF16 值完全一致，输出有 11911 个值不同，最大绝对差 0.5。音频塔出口 42×2048 中 72447 个值不同，最大差 0.0029296875；拼接后的完整提示差异数与最大差相同。该结果定位了首个不同的层，未证明具体算子，也未证明这足以解释同动作概率偏差。第 0 层实际操作数、权重分片及执行精度已在训练侧采集，推理侧同输入对照接续中。真实更新仍为 0。

四卡的第 0 层算子对照完成：全部 64 个权重与偏置分片摘要一致，序列边界与归一化 epsilon 相同。首个 LayerNorm 的 FP32 与 BF16 原始值不同，但统一舍入后完全一致；Q/K/V 输出和注意力输出投影的输入逐值相等。首个引入有效输出差异的算子为 self_attn.out_proj，53760 个 BF16 值中 24031 个不同，最大差 0.03125。CPU 偏置和分片舍入对照不能单独证明具体 NPU 内核根因。已排队按完整输入宽度执行同一 BF16 投影的单因素四卡复验；此算子结论尚不能解释全部 token 概率差，训练仍为 0 次成功更新。

对相同输入做单因素干预：32 层仅注意力输出投影改用完整宽度计算，四卡在每层各调用一次。第 0 层该投影的 BF16 差异由 24031/53760 变为 0；后续 fc1 的输出及 fc2 输入均精确一致，fc2 输出仍有 21377/53760 个值不同，权重分片摘要一致。整塔出口最大绝对差由 0.0029296875 降至 0.00244140625。下一组将同类修正扩展至 fc2，并在相同引擎中对原 P 和 S1 输入自然解码，按真实匹配前缀检查原动作概率；上限 22 个输出 token，不计入训练。尚无正式镜像、optimizer 更新或开发集收益。

两个完整宽度音频投影共同应用后，原 P 输入的第 0、1 层一致，首差移至第 2 层。真实请求 temperature=1、无分布截断；第八个原动作在更新前的 rollout 概率为 0.86255，训练侧重算为 0.51374。修正后的自然解码虽复现全部 10 个 P token，该位置 logprob 差仍为 0.53165。概率一致性与随机抽到同一答案分开判定；首差不自动证明因果。追加单因素对照：同一录音、原提示和采样配置，仅在音频塔出口注入冻结 HF 表示，按实际相同前缀比较概率。该干预只诊断，不作生产准入或训练样本。

第 2 层的真实 Q/K/V 在四个分片均逐值一致。进入输出投影前，注意力的 53,760 个值中仅一个不同：位置 26、头 8、分量 58 的 HF 值为 0.059814453125，TP4 为 0.0595703125，恰差一个 BF16 间隔。后续投影已有 65 个值不同，不能据传播结果定位该投影为新的根因。此单样本证据不足以解释整段动作概率。新回放增加了固定原动作的 prefill 评分路径，按展开后的全部输入 ID 校验，消除自然采样分叉导致的观测缺口；固定动作数与额外生成数分别计数，不作为 optimizer 更新。

四卡音频替换对照已完成：原生音频激活摘要一致，四个 rank 均观测到干预。前十个 P 动作相同；第一个动作概率对数误差从 0.12297 降至 0.04417，第八个只从 0.53165 降至 0.52390，仍超过 0.01。S1 匹配前缀由 4/12 变为 12/12，但第 5 个位置仍差 0.18546。单样本干预证明仅对齐音频出口不足以闭合这一 P 轨迹。下一项比较同一 P 前缀在缓存解码与整段 prefill 下的分数及实际语言边界；数值根因尚未封闭。

同一四卡实例、相同输入/动作与 HF 音频表示下，P 第 8 个 token 的原始 logprob：actor -0.666030、推理整段 prefill -0.036959、缓存解码 -0.142128。两条推理路径自身差 0.105169，说明仅更换芯片无法解释全部误差。两主机分别为 910B3 与 910B4-1，驱动同为 26.0.rc1。为分离硬件和后端因素，另以同一训练镜像、同一输入张量和 HF 实现测两台主机；910B4-1 上该 HF 对照已复现原 DP8 actor 的 10/10 个动作分数，最大差为 0。

同镜像两机 HF 对照完成。同一 P 轨迹 10 个动作在 910B3 上 HF 与该机 TP4 vLLM 的全段 prefill 评分全部精确相同；910B4-1 的 HF 与原 DP8 actor 也全部相同。两机 HF 第 8 个位置分别为 -0.036959 和 -0.666030。故该位置的跨平台项为 +0.629071，910B3 上从 prefill 切到 decode 的增量为 -0.105169，两项相加为原跨路径差 +0.523902。两次独立引擎同路径复验 P10/S112 的记录分数相同。当前可归因到主机/芯片执行路径，但没有证明具体硬件缺陷，也不应跨样本套用同一补偿。预测位置的首次已观测差异为第 2 个语言块 post-attention norm；继续获取该层实际 Q/K/V 和注意力输出。

原始批量的全部 8 条回复在替换 48 层路由投影前后 token 序列均未变。候选两端均正常退出，第一条录音 4/4 通过、第二条 0/4；86 个动作中，最大单 token / 整段差为 0.8381394 / 1.5768621，第二条录音第 2 个 seed 的第 9 个动作有一次非并列 top-1 翻转。全层路由候选未晋级。沿用历史冻结权重投影的输入 VJP 方法，路由形状 8/8 个算子用例恢复了输入梯度且保留前向，梯度相对 FP64 的最大相对 L2 为 0.001667；该结果不改变整模判决。P 有效更新 0。

复用了历史的“目标动作 + 完整提示扫描”观察器，把源请求、动作序号及实际 RoPE 偏移绑定到新录音。第二条录音第 2 个 seed、第 9 个动作，原 BF16 路径实测：完整前向对 HF 的 11/11 个动作分数精确，自然解码最大 token / 整段差 0.8318183 / 0.5270893。与未加观察器的两臂分数分别逐值相等。四个 rank 的目标动作均在第 2 层 post-attention norm 首次见差；扫描全部 5237 个共同提示位置，首差均在第 1 层 MoE 的位置 2491（1224 个元素），随后第 2 层 attention 有 2694 个不同位置。第 2 层 MoE 在更早的位置 1278 也有差异；在因果模型中不能归到未来位置 2491，须独立追踪。

保留原始音频、seed、请求及冷缓存，只改变 48 层路由投影，两个诊断生成了完全相同的 11 个动作。采用 grouped 投影后，vLLM 自然解码相对自身完整前向，11 个动作的 token / 整段差均为 0，raw top-1 全同。四个 rank 第 9 个动作 98 个观测边界、前三层 5237 个提示位置都无差异。这是同请求的内部一致性；候选在原始共享前缀批量下对 HF 的通过数仍为 4/8。后续独立改变跨请求 cache salt，保留 KV、prefix cache 与相同的八请求并发提交。

八请求并发、实际跨请求命中全为 0 的对照完成。HF4 对本次实际采样（其中一条相对共享模式改变）独立评分：完整前向 86/86 分数精确；自然解码仅 1/8 条通过，最大 token / 整段差 0.7607207 / 0.7703657，全词表未出现非并列翻转。首次 token 也会偏差。相同路由投影在普通共享前缀模式为 4/8：共享命中不是该批量误差的必要条件，为每请求设置独立 cache salt 不能作为生产修复。

批量中按原请求 seed 与调度器实际行位置观测，七个活跃请求里的第六个正在消费位置 5244。四个 rank 上第 9 个动作的首个可见差异都前移到第 0 层 post-attention norm，解码最大误差 0.7607207、完整前向精确，均复现未插桩分数。这定位到边界，尚不能证明 attention kernel、缓存或投影为根因。

位置 6 的第四次配对已经完成：rank 1 的 decoder 输入、归一化输出逐值相等，第 0 层 QKV 投影出口首次不同 1 个 BF16 元素（差 0.000003814697265625），实际 V 与注意力输出也各差 1 个元素，经过输出投影后四个 rank 各有 36 个元素不同。在该位置，四个 rank 的首次注意力 K/V 与后续实际缓存读取逐值相等。这排除了此位置的缓存读写篡改，未区分基座 GEMM 与 adapter 分支。按历史全宽投影复算方法直接以真实操作数对照单行、整批及 grouped matmul，保持原输出供给下游。

在位置 6 截获 BF16 全宽 V 基座投影，比较自然批量的第 2834/8192 行和完整前向的第 6/5248 行（行号从零计）。四个 rank 上目标输入行和权重的摘要相同，原始 V 结果不同；单行运算与两臂 grouped matmul 的结果相同。实际执行两端仅在第 0 层替换 K/V 基座线性运算后，该位置全部观测边界及缓存读回在四个 rank 都一致，第 9 个动作的首差从第 0 层移到第 2 层 post-attention norm。全批重采 88 个动作，HF4 同动作评分只有 1/8 个请求通过，最大 token / 整段差 1.3685064 / 1.6769261，1 个非并列翻转。修复了定点误差，但单层候选不晋级。

双端 48 层 K/V 投影均有实际调用回执；8 个并发冷请求新采 87 个动作，vLLM 完整前向与 HF 87/87 分数逐值相等。自然解码 4/8 请求通过，最大单 token 差 1.4196858、整段差 1.4825423，全词表 0 个非并列翻转。与替换前比较有 2 个请求的实际回复改变；各方案按自己的动作评分。先前观测的第 2 条录音第 2 个 seed 已精确，本轮最大偏差在该录音第 1 个 seed 的第 8 个动作。相同算术、同一并发下按调度器分块收集完整历史，不将 4/8 作为训练准入。

失败请求的 5237 个提示位置分块复原后，第 0 层的输入、归一化、QKV 投影及实际 Q/K/V 全部相同。第 0 层注意力出口在四个 rank 分别有 0、2、3、4 个元素不同，分布在 9 个历史位置；目标动作首差已经是第 1 层 post-attention norm。未加观察器的动作分数逐值复现。已在双端仅第 0 层试验按绝对位置切 128 行的因果 FIA，固定同一输出行的 Q/KV 算子形状；CPU 上单步、跨块、整块、不满块共 4 组均与显式因果掩码相符。NPU 结果以实际回执为准。

仅第 0 层使用相同绝对位置的 128 行 FIA 后，目标请求全部 5237 个提示位置的第 0 层观测项在四个 rank 均精确，前缀首差移到了第 1 层 attention 输出（每个 rank 分别 3、5、3、4 行不同），目标动作的首差移到第 2 层。两端实测整批 86 个新动作，4/8 请求通过，最大 token / 整段差 0.3434998 / 0.5354121，1 个非并列 top-1 翻转。整模未通过。已按同一已复现原语扩展到 48 层。

冻结策略的同机四卡验收通过。两条真实 P 语音，各四个 seed，保持 BF16、thinking OFF；HF/FSDP4 对 vLLM/TP4 自然采样的每个实际动作重新计算概率。在不共享前缀的冷缓存批量上 8/8 请求、87/87 动作精确；原始共享前缀批量上 8/8 请求、86/86 动作精确，7/8 请求有真实命中（2176–5120 个 token）。两种模式各自的最大单 token 与整段 logprob 差均为 0，全词表 raw top-1 零翻转。两种缓存条件之间有 1 个采样回复不同；两端均以本条件实际动作为准。全层 K/V 投影与固定绝对位置的 128 行因果注意力消除了之前的可复现差异。新增两类算子各 8 个反向用例通过，前向均未改变，K/V 输入梯度、注意力三项梯度对 FP64 的最大相对 L2 分别为 0.0016611、0.0028724。真实 HF4 actor 的 10 个固定动作，训练模式与无梯度分数逐值一致，6684672 个 LoRA 参数均有有限梯度，全局范数 1.172566；诊断不执行 optimizer。此次封存两条录音、冻结权重及对应配置；生产接入、更新后导出/重载、开发集收益与稳定吞吐另验。

配置化 FSDP4 actor 已实测：两条 TRAIN 录音，每条四个 seed，启用梯度的训练前向和 eval 都与自然 TP4 解码精确一致（冷 87/87、共享前缀 86/86 动作；无 argmax 翻转）。权重冻结，optimizer 更新 0。[对应回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/configured-actor-parity.json)。

The first bounded TRAIN cohort now passes the original consumer: two recordings, four new samples each, 86 action tokens. Both actor modes and an independently evaluated frozen base reference exactly match TP4. Pre-update reward was 0.875; one protocol failure and one constant-reward group remain in the denominator. The data release is ready; optimizer updates remain zero. The scope excludes updated weights, DEV gains, and throughput.

The first complete P optimizer step used 8 TP4 trajectories and 86 actions. Four FSDP ranks report global loss 0.68749869, gradient norm 8.51780, and the same updated BF16 adapter identity (384 tensors). This bounded step does not measure DEV improvement or verify inference reload.

合作团队从 Omni 仓库的 [Omni System RL 首步交接说明与 CPU 复核脚本](https://github.com/chaosxingxc-orion/omni/tree/main/docs/operations/partner-handoff)开始。更新态重载与可恢复 checkpoint 可并行开发。

跨录音部分前缀命中已有双 TP4 实际算子证据：四个 rank 上，第 30 层 O 投影输入相同而输出不同。归因仍需分离基座和 LoRA 增量。正式准备增加两端实装源码比对；8 项源码中 3 项现场差异可精确重建，并不表示新路径已通过训练验收。见[失败报告、回执及封存规则](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-rollout-cache-parity.md)。

后续实测：同一第 30 层 O 的完整输入、基座输出与 adapter 索引四个 rank 全相等；LoRA A 输出有差异，继续传播到 B 和 O。底层原因及修复后数值验收仍待定点复验。

两套实例的 3072 个 LoRA 分片与 checkpoint 相符。第 30 层 O LoRA A 在冷、热公共后缀有 9 个 BF16 元素不同，同卡重放可完全复现。单独改变 token 的批内位置即可产生舍入差异。分组矩阵乘消除了本窗口的冷、热差异，整模验收仍需双端实测。[算子回执](https://github.com/chaosxingxc-orion/omni/blob/main/docs/operations/partner-handoff/p-rollout-o-row-replay.json)

48 层 O LoRA A 的双端 grouped BF16 对照已完成。第 30 层冷、热公共后缀在 O 的已测边界一致，第 31 层 post 仍有差异。冷请求训推评分逐值相同，部分前缀命中请求的最大单 token / 整段差为 0.042679 / 0.041136。两者门槛均为 0.01。此次对照没有优化器更新。详见[整模对照回执](https://github.com/chaosxingxc-orion/omni/blob/b03930919/docs/operations/partner-handoff/p-rollout-o-grouped-control.json)。

P 节点更新态校准：保留 QKV 和 O 各自的分片，48 层的四支 LoRA A 在服务和 actor 均采用 grouped BF16。原失败热请求 11 个动作保持不变，单 token/整段误差从 0.042679/0.041136 降为 0。定点复验、原失败批次及历史回归共 16 次请求、191 个动作，HF train/eval 的两项概率差和全词表翻转全为 0。正式 Clock 仍为 1。见[源码与逐请求回执](https://github.com/chaosxingxc-orion/omni/blob/142943af9/docs/operations/partner-handoff/p-rollout-cache-parity.md)。

合作团队接入时请从[LoRA 更新态训推偏差排查与复用指南](https://github.com/chaosxingxc-orion/omni/blob/c5c913159/docs/operations/partner-handoff/lora-parity-playbook.md)开始。指南列出逐项排除分片错误、定位 BF16 行位置效应的证据，并提供两端共用的配置和 CPU 复核命令。

四卡推理工程基线锁定为 tp4-fullgraph-v1，锁清单摘要 d7d638c141a3。正式构建从已测包继承运行源码和配置并校验声明的改动。该包热串行 197 ms/token。分块候选的连续并发四首轮和热轮分别为 599 和 369 ms/token，固定动作回放及重复测量完成后决定是否晋级。

同一步 LoRA 的组合候选完成真实录音配对测量，串行首/热请求 TPOT 为 103.51/102.49 ms，并发 4 为 326.23/138.72 ms，并发 8 为 558.23/124.57 ms。并发 8 首轮与上游 55.84 ms 的十倍线仅差 0.17 ms。构建已拒绝混用 top-1/top-2 的诊断组件，固定动作对照与独立重复窗口尚待收齐，沿用现有性能基线。

机 B 修复诊断封包后，原失败路径在独立批次用同一组冻结动作复验：8 对、95 个动作，最大单 token 差与整段差均为 0，top-1 翻转 0，回执 `f6efc5844094`。这是分块候选的精度证据；批量 attention 组合候选单独验收。

P 知识库刷新后，用新召回结果重筛旧训练样本。实际供给发生变化的样本重新推理和打分，正式 RL 继续使用当前策略采集的行为轨迹。训练与续训通过配置指定宿主内存，启动器要求大于 1024 GiB，并在训练进程启动前读回实际 Docker 限制。固定训练镜像的无卡验证中，Docker 和容器内存控制器均读到 1280 GiB。


连续训练候选已将精度验收与训练循环分开。旧正式窗口从首个业务派发到下一窗首个派发约 81 分钟。候选在固定镜像中通过八进程 CPU、三步 AdamW 的常驻测试，连续三个历史窗口的训练输入与恢复身份已重放核验。新工程尚未取得 NPU 三个正式规模窗口各 ≤600 秒的实测，不计为已达标。正式任务保持暂停。


正式控制器常驻训练候选已组装为独立运行包。原正式启动器离线读取最后一次成功提交的实际八卡回执，通过续训配置检查。控制端接收 128 条轨迹对应的历史 loss 与 LoRA，未传输 Adam 分片；本验证不含真实 NPU 训练。旧版三步实测：rollout 159–175 秒、带梯度前后向 233–241 秒、集合通信就绪至轨迹收尾 2642–2691 秒（包含模型构建与恢复）。目标仍为真实三窗每窗 ≤600 秒。

For an archived 32-recording / 128-trajectory window, one CPU process took 50.324 s to rebuild accepted inputs. The new path took 0.687 s to seal these inputs, and eight concurrent readers took 0.826–0.836 s each. Every field matched the old implementation. The original consumer acceptance still took 49.084 s. These measurements cover input preparation only. Three consecutive real optimizer windows under 600 s have not been demonstrated.

The next training candidate reuses the original restored bundle for publication. On the same 32 recordings / 128 trajectories, the old consumer build plus second restore took 53.21 + 32.70 s. The combined operation took 45.74 s, with identical complete bundles, tensors and canonical reports; it rejected an altered draw. The timing report now binds each interval to the observed loss, eight rank receipts and committed checkpoint for the exact sampled group roster. No end-to-end NPU speed is claimed.

On three historical rollout windows, peak client concurrency was 4 and average concurrency was 3.06–3.27. There were 25.8–29.3 s per window with no request in flight. The candidate now schedules the full optimizer batch (32 recordings × 4 samples) with a configurable limit of eight outstanding requests per lane. A recorded-request CPU replay covered continuous refill despite a straggler, a partial resumed batch, and refusal to send fresh requests after an unknown intent. No model throughput or end-to-end timing is claimed from this replay.

The continuous rollout now resolves the pinned ranked-reply parser inside its release. A CPU replay of 128 recorded replies matched all original statuses and rankings with the old parser environment variable removed. The latest formal TP4 launch configuration limits the engine to eight scheduled sequences per iteration; the current optimizer window contains 128 requests.

训练效率实验已开始实际采样。实验持有一个推理资源租约，worker 按本机心跳准入，原并发远端探测已移出请求路径。历史三窗的新增分解显示，训练提交到更新回执占 53.9–54.4 分钟，更新回执到新策略发布另占 23.2–23.7 分钟；各自是区间总耗时。训练候选尚未通过连续三个真实更新各 ≤600 秒的验收。

P 节点 rank 128、alpha 256、dropout 0.1 已在原显存不足的 128 条轨迹上完成一次隔离更新。8 卡每卡 microbatch 8，累积两次，最慢卡更新耗时 234.13 秒，最高显存预留 35.69 GiB。同一批数据的 CPU 输入构建从 44.47 秒降到 29.30 秒，输出张量、轨迹和报告一致。正式训练最近一次提交为旧策略第 9 步。新策略的端到端效率仍待连续三步实测。

同一批 32 个输入、128 条真实轨迹的固定镜像 CPU 对照：消费者接管刚解码的私有轨迹；校验音频形状后复用已验证的维度。原部署版本 43.47 秒，新版本 25.93 秒，节省 17.53 秒（40.3%）。张量、轨迹和报告相等，错配 draw 仍被拒绝。此耗时仅覆盖输入构建。

[部署配置与恢复说明](https://github.com/chaosxingxc-orion/omni/blob/a3449de/tools/system_rl/continuous_training/package/rl-ready-window-configuration/DEPLOYMENT-ENV.md)：启动时只读取 profile 声明的环境变量，恢复使用首次解析快照。固定镜像已验证两套部署、类型错误和旧配置兼容；实际分支准备的输入与原封存配置逐字段一致。此项未改变训练批大小或 LoRA 超参。

P 节点新 LoRA 已接入正式采样和常驻训练入口。首次使用可以从已发布权重启动新的 Adam 与 Clock，恢复则读取原 checkpoint。两路常驻 TP4 从实际激活回执核对卡号。真实训练首窗含 32 条录音，每条采样 4 次，两路各返回 64 条，首派到末回应为 70.29 秒。八卡训练进程在同一 guard 下启动，预检和提交合计 9.24 秒。连续三个完整更新的 600 秒目标仍待实测。[部署文档](https://github.com/chaosxingxc-orion/omni/blob/226d7d0/tools/system_rl/continuous_training/package/rl-ready-window-configuration/DEPLOYMENT-ENV.md)

正式 r128 第一批完成：8 rank、128 条真实轨迹，Clock 1 的 checkpoint 与优化器状态均已提交，总 loss 1.404713。首次冷启动超过 600 秒。首次尝试发布更新时，旧推理包保留了 rank 8 的 checkpoint 元素数检查；在实际容器中，配对版本的读取模块已通过同一 rank 128 checkpoint 的校验。实际热切回执和连续三步时延单独验收。

训练控制器的回包容量预算改为按整包核一次。对同一份 218081280 字节的正式 checkpoint 回包做隔离回放，38 个文件逐个比对均一致；按对象分段盘点时封存用时 78.31 秒，整包预算用时 17.40 秒，完整容量盘点一次用时 0.95 秒。写入时保留文件系统余量与 inode 检查。常驻训练输入在接收与投影回执均确认后回收传输 tar，恢复使用原数据和 checkpoint。上述数字仅衡量 CPU 回放，不代表端到端单步已低于 600 秒。

P 节点已按 128 条录音准备静态页；每个完整策略步处理 32 条录音 × 4 次新采样，8 张训练卡各按 8 条轨迹消费两轮。第 66 步更新至 loss 为 253.124 秒，封组后至整批发布为 26.588 秒。CPU 回放的首轮字段在 1.095 秒就绪，含 dropout 的测试头前向、梯度和 RNG 逐值一致；八卡整模与热步收益待验。控制器已修复第 66 步回传的 SSH 单参数上限；从该 checkpoint 继续消费已封闭的下一批，不重复采样。[工程说明与复现入口](https://github.com/chaosxingxc-orion/omni/blob/ef69cdd/docs/operations/partner-handoff/p-recording-wave-consumption.md)

正式第 68 步已核实：宏批按 128 条录音准备，32 条录音对应 128 条真实轨迹，每卡两轮各 8 条；2,176/2,949 条已消费。生产回包只检查本次 30 个引用，盘点用 0.053 秒；完整步首派到首派 719.680 秒。第 69 批两路各 64 个请求，首派前本路材料准备跨度约 46 秒。首轮提前前向仍为 CPU 验证的可选候选，本轮保持已验收八卡 worker。[分段台账与切换依据](https://github.com/chaosxingxc-orion/omni/blob/7675a9e/docs/operations/partner-handoff/p-recording-wave-consumption.md)

第 71 批采用已验收的采样写入配置，每路 64 个请求均取得对应响应，未知 0。首份供给到首派 2.980 秒，最近正常窗口为 4.476–4.752 秒；端到端仍需继续观察。配置只复用挂载类型检查，每次空间和 inode 门限仍实时核对。固定镜像同批 384 个文件全部相同。[第 71 批验收及台账](https://github.com/chaosxingxc-orion/omni/blob/b34a8e1/docs/operations/partner-handoff/p-recording-wave-consumption.md)

第 72 步 checkpoint 已提交，第 73 批复用原两路服务、按新策略完成 32 条录音 × 4 次采样，128 个响应与请求匹配。LoRA 改为清单加原始字节传输，原始文件和设备回读均已核验。连续两窗的待发布策略到远端标记为 13.748 → 3.924 秒，checkpoint 返回至首派为 110.336 → 101.952 秒。此为首个真实切换窗。服务端重复计算另有 CPU 对照，本轮保持当前服务。[配置、台账及切换依据](https://github.com/chaosxingxc-orion/omni/blob/6642c87/docs/operations/partner-handoff/p-recording-wave-consumption.md)

S1 首轮选出 480 条不同 TRAIN 录音，每条只处理一个 fold。按来源组件切成 388 条筛选和 92 条独立检查，组件交集为零。历史 1,810 个已知回复中，396 次仅误报、13 次仅漏报、2 次两者兼有。新面板对应的冻结策略回复为 0/480，正式 S1 训练集和 NPU 精度仍待实测。[采样配置、原始回复核对与适用范围](https://github.com/chaosxingxc-orion/omni/blob/8a462f6/docs/operations/partner-handoff/s1-sampled-training.md)

S1 已独立生成冻结基座的 rank-256 LoRA；在正式训练镜像中，原 actor reader 读回 384 个张量，差值为零。480 个音频请求经原处理器计算，输入 P95 为 2,509 token，最长 2,557，现行 S1 输入和上下文上限均容纳。启动器在资源部署前拒绝 S1 使用 P 的学习阶段或训练名册。仍需 S1 真实同动作精度、面板结果、正式名册与 worker 验收。[工程与适用范围](https://github.com/chaosxingxc-orion/omni/blob/75fe148/docs/operations/partner-handoff/s1-sampled-training.md)
