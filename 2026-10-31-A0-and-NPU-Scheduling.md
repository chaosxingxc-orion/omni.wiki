# A0、真实数据工程基线与后续优化

## 2026-11-01：主机故障定位与 LoRA 环境

用户已撤销旧Claude专属角色、英文与审批限制；当前AGENTS已更新，CLAUDE入口移除。三个当前模型子智能体已实际完成故障归因、主模型LoRA特征验证和H2本地队列准备。

**故障归因进一步收敛：** 当前`ceph.ko`反汇编中的空`req->r_session+8`访问与上游[7acae6183cf3](https://github.com/torvalds/linux/commit/7acae6183cf37c48b8da48bbbdb78820fb3913f3)修复高度匹配，当前模块缺少该检查；需同时核查后续会话竞态修复。第二次故障期间恢复任务原生生成0次，服务日志仅有models查询，CPU200在学习客户端范围。现有证据更支持并发回放/目录fsync触发旧Ceph内核缺陷，尚无特定音频触发vLLM生成bug的直接证据。详见[因果分析](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-engine-ceph-trigger-analysis-zh.md)。

**最新结果：** TF-GRPO候选已正式封存：32/32组更新、63条经验、32个学习样本标记。最终单步合并新增1次调用，4,464输入/6,113输出tokens；后续封存恢复复用该响应，新增生成和FIT均为0。全历史真实学习成本200次调用、3,789,993输入/506,519输出tokens。最终合并HTTP95.774秒、请求总计95.948秒、请求准备0.0065秒、请求FIT预检0.0887秒、输出规范化0.0081秒；区间包含嵌套，不能相加。候选封存不等于接受或精度提高，见[机器可读结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-final-candidate.json)。H2首轮因供应上限声明20漏算其他知识而终止：感知312/312、完整配对0/312；312次真实调用全部有响应、未知0，输入1,199,833/输出569,754 tokens，8卡/2实例墙钟595.248秒，感知阶段1.908秒/条（含预检，非完整系统吞吐）。修复按8条感知边界+28条槽位卡+20条示例推导上界56，原检索/提示保持，执行树94项测试通过。独立V2已完成312/312条配对推理和交付封存，936次请求全部收到响应；生成释放1646.546秒、5.277秒/条，campaign含预检/处理/交付评分1761.263秒。输入8,382,707/输出1,956,355 tokens。CPU配对读取因默认投影版评分器与冻结原版官方TRAIN配置不一致被拒绝，20项测试验证修复后独立CPU接续已成功，新增模型调用0。完整结果：learned/lock SLU-F1为66.3514%/66.8327%，差−0.4813pp（95%区间[−2.6210,+1.5910]pp）；Intent75.9615%/77.8846%，差−1.9231pp，修复3条、破坏9条；当前候选不晋升；NPU本轮已释放；后继固定H1观察已完整313/313封存，结果见下方当前状态。此前69分钟ETA为早期批量流水线高估，以终态阶段时长为准。原成本与终态归档已保留，624份请求/响应文件哈希验证通过。独立Astra启动尝试尚未形成有效审查：子智能体接口反复只返回规则确认，独立任务线程接口连接失败；当前没有Astra审查报告，不能将主线程结果冒充Astra结论。固定证据已准备，待恢复可执行的独立审查通道。[故障与修复结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-h2-supply-bound-repair-zh.md)。

失败止损已修复并在开发树验证：任务失败后停止已准入但尚未发出首次请求的样本，已发请求排空并保留响应，内部停止异常不掩盖原始故障。冻结实验树不改；普通调度52项及额外2项错误保留测试通过，涉及模拟flight初始化的额外集成检查未完成，保留验证限制。[修复与边界](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-dispatch-failure-stop-zh.md)。

完整H2耗时拆解：learned/lock平均输入14332/8690 tokens，额外经验固定增加5642 tokens；平均HTTP399.439/288.410秒，顺序与服务负载混杂，不能直接解释为因果减速。准入→P均值156.972秒（P95 777.765），每样本音频读取/编码仅0.035秒，FIT12.558秒、其中容量等待11.083秒，checkpoint0.0138秒。并发延迟不等于整机5.277秒/条；优先检查经验有效性与排队，不将等待误判为数据搬运。[分项结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-h2-cost-timing-zh.md)。

预检效率诊断：单进程已读取约215GB权重；旧磁盘身份缓存记录设备号49，而服务器重启后为48，只读挂载使缓存无法刷新，造成多次全量哈希。进程内已验证缓存修复已部署到接续树，保留首次全量校验、文件变化检测与强制重校验；真实加速仍待对比测量。监测由终态事件或600秒间隔触发，本地热状态由开发机异步归档。

**LoRA方向已落实：** 只更新主Thinker的192个注意力模块，音频/视觉塔与投影冻结。复用verl多模态输入/FSDP机制，增加音频mask和Omni RoPE薄适配；固定verl镜像内tiny模型原生音频与冻结特征输入两次forward最大logit差0.0，10项测试通过。未加载生产权重训练，未证明多模态能力无回退。详见[主模型LoRA特征复用](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-main-model-lora-feature-plan-zh.md)。

工程完整链路验收后已尝试按用户要求启动独立`gpt-6-astra`，对TFRL-based RSI与RL-based RSI方案进行对抗性审查，逐项输出证据、严重程度、修复与验收条件；调度接口尚未实际执行审查，当前没有审查报告。已完成[双路线具体设计与可证伪问题清单](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-01-rsi-dual-route-review-packet-zh.md)，覆盖奖励、困难集偏差、知识构建/消费归因、LoRA采样策略一致性和多模态回归。见[启动条件](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-01-astra-adversarial-review-gate-zh.md)。

基于nga离线源码与依赖已构建独立`omni-verl-lora-env:20261101-v3`，ID `3fc654a33d39…`；最终镜像内部7项CPU/meta探针通过，Thinker+Processor+文本注意力LoRA范围确认：192模块、384张量、13,369,344参数。正式环境工具/分析测试20项通过（公开仓4.98秒）。未加载真实权重、未前向/反向，尚未证明音频训练或在线RL可用。详见[环境结果与适配缺口](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-verl-omni-environment-zh.md)。H2原始标签分项分析已进入执行树。


更新：2026-11-01；新增系统轨迹与LoRA可行性评估。真实500工程基准、Fold B完整1080条首轮收益和 Fold A 完整1080条 A0 结果已锁定；首轮 construction625/625 官方评分完成。K4 vote 相对 lock 下降0.4040pp，按预定门槛停止当前家族。

## 当前结论

真实500条的三组工程比较均已完成推理和官方评分。**本轮TP4-128最快：8卡、2实例、23.05分钟、2.766秒/条**。TP8-256耗时38.85分钟，吞吐没有收益，不追加384。选择依据是完整500条墙钟耗时；单轮结果不证明全局最优或统计显著优势。

**完整Fold B首轮收益已锁定。** 1080/1080条A0官方SLU-F1为**73.2225%**、Intent为**85.3704%**；相对同名单Direct lock提升**28.1046/7.3148个百分点**。SLU-F1配对95%区间为**[+25.7315,+30.5277]个百分点**。历史427条、工程候选新增300条及接续353条逐条来源核验后统一评分；不平均子集F1。详见[完整锁定记录](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-a0-full1080-baseline-lock-zh.md)。

**Fold A A0 完整结果也已封存。** 1080/1080 条真实录音、2160 次模型调用、SLU-F1 **73.3139%**、Intent **85.7407%**、Scenario **89.5370%**、Span-F1 **64.4628%**；8 卡、2 个 TP4 实例，生成耗时 2773.60 秒，整机吞吐 **2.568 秒/条**。输入/输出 tokens 为 13,239,312/3,507,701，处理音频 6169.057 秒。详见[Fold A 完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-fold-a-c2-verified-result-zh.md)。

## 系统轨迹与 LoRA 参数学习的可行性

**评估结论：8×64GB Ascend值得验证注意力LoRA，但尚未训练、没有新增精度收益。** 本地Qwen3-Omni约31.72B参数，BF16权重59.08GiB；文本注意力rank16约1337万可训练参数，仍需分片、反向激活及训练/推理权重同步。verl已有Ascend、MoE和LoRA相关支持，但本次核查未找到Ascend+Qwen3-Omni音频+LoRA+在线RL的完整已验证组合。

正确轨迹SFT需要可靠监督；GRPO不要求预先全是正确轨迹，但同一输入下需要奖励可区分的当前策略采样。当前seed-only K4实际使用相同提示/证据、仅改变种子并共享P；可作为固定P条件下的S学习资料，不能冒充独立全流程P/S组，也不能跳过策略概率及版本核验直接送入在线GRPO；全错/全对二值奖励组没有组内任务优势。优先验证S求解阶段adapter，保留P和知识配置，然后比较SFT与GRPO；冻结模型TFRL单独保留。训练资源效率和收益需实测，不能用A0推理2.766秒/条外推。

详见[资源、轨迹要求、兼容性和分阶段方案](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-verl-lora-feasibility-zh.md)。本文为可行性评估，没有变更部署或启动权重训练。

## 精度、效率与资源

| 配置 | 样本完成量 | 资源 | 生成封存耗时 | 墙钟秒/条 | SLU-F1 | Intent |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| TP4-96 | 500/500 | 8卡、2实例 | 24.21分钟 | 2.905 | 72.5851% | 86.4% |
| TP4-128 | 500/500 | 8卡、2实例 | 23.05分钟 | 2.766 | 72.6877% | 86.2% |
| TP8-256 | 500/500 | 8卡、1实例 | 38.85分钟 | 4.661 | 71.1400% | 85.8% |

三组均已FINALIZED，剩余0，ETA为0。计时含任务准备和生成封存，不含部署加载及CPU评分。96→128耗时下降4.765%、吞吐增加5.004%。256相比128耗时增加68.51%。保留所有质量结果，不将吞吐选型解释为质量等价结论。

| 配置 | 生成调用 | 输入tokens | 输出tokens | 分配卡时 |
| --- | ---: | ---: | ---: | ---: |
| TP4-96 | 1000 | 6,189,399 | 1,632,704 | 3.227 |
| TP4-128 | 1000 | 6,194,007 | 1,636,795 | 3.074 |
| TP8-256 | 1000 | 6,158,192 | 1,617,376 | 5.179 |

三组断点成本均与封存manifest一致；每条P/S各处理一次音频，总处理音频2947.169秒。96/128的FIT均1000，服务端1000次生成均stop，无length/abort/error/repetition，抢占0；自然前缀token命中分别约46.01%/45.97%。256服务端计数现已核对：1000次均stop，无length/abort/error/repetition，抢占0；输入/输出tokens与manifest完全一致，前缀token命中46.274%。FIT目录各有1000个json/jsonl记录，尚未逐份重验其语义。

**8卡分配不等于8卡算力持续满载。** 96只有3个十分钟硬件采样点，逐卡AI利用率均值14.0%–36.3%；尚不能声称持续满载。以有效吞吐和实验效率为约束，CPU准备、评分、分析与NPU执行异步。

## 数据与测量口径

**输入数据集一次制作，固定版本，多实验共享。** 新实验、代码更新和恢复尝试均不重新抽样或复制音频；只在研究问题要求改变样本总体/规模/划分时建立新版本。已核对K4与odd40共用construction-r01c 625条及原H1/H2名单，元数据逐字节一致。检索与上下文派生产物按实际变化更新，内容和依赖不变时复用。

从SLURP train Fold B的1080条按固定种子无放回抽取500条，500个ID和500个音频哈希均不同。17:59再次复核三个执行目录，dataset文件哈希完全相同，媒体路径均登记为真实录音；[逐配置核验记录](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-real500-dataset-identity-audit.json)保存计数和哈希，不公开原始数据。跨配置共用名单用于配对比较；配置内不重复样本制造并发。 “相同500条”指各配置共用500条不同真实录音，绝非重复同一条合成样本。抽样不读取答案、正确率或历史完成状态。

TFRL construction 使用另一份真实无放回 roster：H1 为313条、H2为312条，合计625条唯一的 `slurp:train` 录音，两个半组无重叠。每条候选共享真实音频和上下文是配对归因设计；这不增加独立样本数，也不能把候选调用成本当作自然分布成本。正式精度、token 和成本只从真实请求收据汇报；合成负载只保留为容量压测记录。完整规则见[真实采样数据与成本估计口径](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-real-sampled-data-policy-zh.md)。

真实音频→检索/上下文→本次P感知→本次S求解→解析/断点。允许自然公共前缀缓存，不重放历史P答案。此前合成轨迹只保留为压力诊断，撤回据此锁定48并发及外推真实成本的结论。后续真实K4采样计划也已移除合成吞吐、token及卡时预测，保留精确调用数和音频量；耗时须由对应真实流程测量。原计划保留归档，修正有独立哈希记录。

500条是每组整机总数，96/128/256指每实例最大并发序列，`max_num_batched_tokens=2048`。当前抽样来自 Fold B 子集，不保证代表完整训练集或 test 的音频时长、上下文长度及任务长尾；训练分布工程测量不代替最终13078条测试集评估。后续消耗预测须用对应真实智能体流程的调用、token 和延迟测量，不能从重复输入或两调用基准直接外推。

## 单条样本耗时拆解

子智能体逐条关联确认：准入→P的281.815秒=进入P FIT前264.938秒+P FIT16.872秒+发送前0.006秒。后244条FIT开始紧随前面轨迹完成，平均间隔0.213秒；首256条FIT渲染前等待31.876秒，渲染及余下工作0.276秒。优先优化轨迹槽位占用与全局FIT锁；首批FIT前42.408秒尚未充分归因，不能全称为数据加载。

两层FIT锁等待的独立计时已合入公开仓代码ecad7b70，默认关闭；保持现有请求、锁和恢复语义，计时写入失败会释放锁。实现树49项测试通过，公开仓46项通过（原有测试集合不同），均退出0。未新增模型调用。随后有界FIT并发已实现：raw-vLLM默认8路，逐contact独立client/counter/sink/receipt，短锁预约预算，未知请求不归还预约自动重发；恢复包装器同样按contact绑定。隔离101项测试通过，公开仓联合候选池/恢复凭证107项通过（32.04秒），退出0。真实任务墙钟提速仍未验证，准备与生成队列尚待分离。

补充归因：对TP4-128原始阶段日志关联完整500条断点重新汇总，客户端音频读取/base64仅0.018秒/条，上下文0.564秒/条、FIT18.492秒/条；这些是嵌套累计区间，不能直接相加。准入时间记录在等待模型槽位之前，因此281.82秒包含排队，不能归因为全量数据搬运。全SLURP真实音频压缩数据约3.91GB，181主存可容纳；当前已有SHM多模态预处理缓存，镜像另有待验证的CPU/NPU两级编码结果缓存。详见[缓存与等待分析](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-input-cache-and-wait-analysis-zh.md)。本次无模型调用、无服务配置变更，缓存收益未验证。

下表为完整500条同轨迹连续区间均值，三组均无计时缺失；单位秒。

| 环节 | TP4-96 | TP4-128 | TP8-256 |
| --- | ---: | ---: | ---: |
| 准入→P请求开始 | 353.34 | 281.82 | 474.31 |
| P请求 | 183.46 | 227.90 | 436.93 |
| P结束→S请求开始 | 3.32 | 3.14 | 1.24 |
| S请求 | 207.94 | 243.44 | 457.43 |
| S结束→样本完成 | 0.22 | 0.30 | 0.15 |
| 单条准入→完成 | 748.28 | 756.60 | 1370.05 |

TP4-128的2.766秒/条是整机吞吐倒数，756.60秒是单条平均延迟。请求时间包含服务排队、音频、prefill、解码及通信，尚不能分离归因。256单条延迟p50/p95为1429.74/2078.47秒。阶段与嵌套计时不能重复相加。

TP4-128平均每条2次生成、输入12,388.014和输出3,273.590 tokens。后续RL若增加分支、轮次或上下文，必须单独核算成本，不能直接套用两调用效率。详见[完整计时及结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-real500-first-progress-zh.md)。

## 系统精度基线与配对比较

| 系统 | 样本范围 | 官方SLU-F1 | 当前结论 |
| --- | --- | ---: | --- |
| Direct lock | Fold B完整1080 | 45.1178% | 完整结果已重新校验 |
| Direct aa | Fold B完整1080 | 45.6633% | 保留重复结果 |
| Direct ab | Fold B完整1080 | 45.2940% | 保留重复结果 |
| 旧A0 lock | 完成子集427 | 74.8657% | 不与Direct1080相减 |
| A0完整结果 | 1080/1080，来源合并评分 | **73.2225%** | 首轮Fold B收益锁定 |

Direct三次原bundle、官方结果、1080条名单均已再次通过校验，无新增推理或评分；历史服务凭证归档的5个查找入口已恢复，原始字节不变。A0完整评分后已完成按语句聚类的10000次配对bootstrap，Direct lock为主参考，aa/ab均保留。置信区间描述样本不确定性，不代表完整A0重复运行方差；不据此作测试集结论。

旧完整五分支约17调用/条，两阶段lock仅2调用/条。历史8707次生成中1448次未进入完整样本断点，全部成本保留。427条上L1/L2相对lock未表现稳定收益；预算减少不能直接等同墙钟提速。详细轨迹与分支证据见仓库既有结果文档。

## A0接续与恢复

**353/353条接续已生成封存并正式成功退出，剩余0；完整A0共1080/1080条来源齐全。** 8卡、2个TP4实例，每实例最大128序列。接续生成耗时1086.34秒（18.11分钟）、3.077秒/条，ETA0。完整断点记录706次生成、4512866输入/1195443输出tokens；断点无损坏，服务计数的独立对账尚待完成。单样本准入至完成均值617.56秒、p50 651.02秒、p95 861.65秒，与整机吞吐分开报告。完整1080条官方评分与配对核验均已成功。随后K4经上下文修复和来源合并，625条已完成；该K4家族因收益门槛未过结束；另行开展的439条A0独立观察现已完成。

登记校验失败源于账本中的大写`SLURP`未匹配精确carrier键`slurp`；已修正文字标签，复用已有准入、供给和服务，通过登记及完整预检后接续。未重复部署、准入或已完成推理；失败现场保留。19项恢复/队列测试通过。完整1080评分与配对分析的独立CPU队列已重新绑定，600秒读取终态。

## Training-free RL：完整625条结果

| 方法 | 完成量 | SLU-F1 | Intent |
| --- | ---: | ---: | ---: |
| lock | 625/625 | 67.2040% | 77.12% |
| aa | 625/625 | 67.0475% | 77.12% |
| K4 vote | 625/625 | 66.8000% | 77.44% |

**vote-minus-lock为−0.4040pp，低于预先登记的+1pp门槛。当前家族停止，两个后继队列均正常结束为stopped-family，第二轮未启动。** H1为−1.2455pp，H2为+0.4074pp；完整结果由官方逐条计数汇总，不平均子集F1。不能事后挑选略高的s4替换投票规则，也不能用另一名单上的A0分数直接相减。

H1完整313条由修复后310条和3条历史上下文完整记录合并并完成七列评分；H2完整312条七列评分完成。新生成共622条，有效结果625/625，剩余0，当前家族ETA0。原失败25条中22条错误上下文不进入有效结果，全部历史消耗保留。

| 生成阶段 | 新生成完成量 | 资源 | 启动到封存 | 吞吐折算 |
| --- | ---: | --- | ---: | ---: |
| H2 | 312/312 | 8卡、2个TP4实例、128序列/实例 | 59.19分钟 | 11.383秒/条 |
| H1接续 | 310/310 | 同上 | 57.56分钟 | 11.141秒/条 |

单条平均延迟分别2571.05秒、2454.97秒；整批耗时排除封存后的CPU评分。K4家族已停止。439条A0观察完整结果见下方；8卡服务驻留不代表算力满载。

## 调用成本与轨迹价值

有效625条共4375次生成：625次感知、2500次候选求解、1250次aa/lock对照。每条恰好7次，没有额外长循环；四候选共享同一次感知与原始上下文。成本仅覆盖有效结果，历史失败尝试和FIT另记。

有效625条共4375次生成，输入34,929,975、输出9,164,770 tokens；推理tokens占输出98.23%。每条恰好7次调用，没有更长循环。

| 用途 | 调用数 | 输入tokens | 输出tokens | 输出占比 |
| --- | ---: | ---: | ---: | ---: |
| 感知 | 625 | 2,401,845 | 1,146,586 | 12.51% |
| 四候选 | 2500 | 21,685,420 | 5,272,426 | 57.53% |
| aa/lock对照 | 1250 | 10,842,710 | 2,745,758 | 29.96% |

291/625条（46.56%）的四个候选规范化答案完全相同，平均每条1.816种答案；候选解析失败0。这里比较规范化结构，不宣称语义等价。正向credit样本消耗1,083,480个输出tokens，其余8,081,290个不能全部称为可避免浪费。

全部4375次调用均完成成本归属；历史3条的21次调用未合入请求阶段计时，其余4354次有对应计时，缺失明确保留。该总数只覆盖有效625条，不含历史22条错误上下文及其他未完成请求、FIT成本。51项正式容器测试通过，全量审计退出0，0新增模型/tokenizer/评分调用。

[机器可读结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-tfrl-first625-summary.json)与[完整成本审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-tfrl-recovered-cost-audit.json)保存来源哈希。

68/625条获得正向credit（10.88%）；99条对照不稳定，337条无超越基线收益，121条无intent正确候选。经验库真实完成：H1为35示例/0规则，H2为32示例/1规则，合并库64示例/1规则；176次tokenizer请求、0新增生成。经验库产出不等于收益，不绕过停止条件。

## 不稳定学习候选的完整625条审计

复用原625条官方计数，新增模型/tokenizer/评分调用均0：439条至少一个aa/lock有意图或精确槽位错误，保留学习候选；其中94条有超过两次对照的候选对比，345条需诊断或补测；186条暂留回归评价。原99条不稳定样本全部保留，其中18条有对比；9条属于意图修正但槽位F1不变。共享P不能估计完整系统长期错误率，故确认统计难例和可发布新规则仍为0。原K4停止结论不改写。实现树54项、公开仓39项定向测试通过，原有测试集合不同。详见[方法与实物审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfrl-learning-method-zh.md)。

## 完整答案聚合筛查结果

固定规则、+1pp SLU且Intent不下降的门槛均在首次评分前登记。完整625条一次官方CPU评分完成：SLU-F1 **67.7474%**、Intent **77.44%**；相对lock **+0.5434pp**，相对原vote **+0.9474pp**。未过门槛，停止该候选，不降低标准、不搜索新阈值，旧K4家族仍停止。

新增模型/tokenizer调用0，复用已有候选；这不表示部署成本为0，方法仍依赖四次候选求解。无独立系统增益或新效率结论。67项相关测试通过。[完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-tfrl-whole-answer-result.json)。

## 当前状态与下一阶段

TF-GRPO 完整 H2 已完成312/312：learned SLU-F1 66.3514%，lock 66.8327%，差−0.4813pp；Intent差−1.9231pp。候选不晋升，保留原lock。H2生成936次、5.277秒/条；CPU评分与终态归档已完成。具体成本和区间见页首。

H1新P/S完整313/313已封存：SLU-F1 **66.5031%**、Intent **75.7188%**，严格任务正确105/313，错误208/313。8卡、2×TP4、626次请求，生成1087.384秒（18.12分钟）、3.474秒/条；输入3,930,206/输出1,240,036 tokens，剩余0、ETA0。CPU全量读取复核通过，不新增评分或生成。626份请求及626份响应逐份哈希核对，未知0。平均P/S HTTP267.588/286.275秒；准入→P102.956秒，P结束→S1.448秒，S结束→完成0.083秒；音频读取/编码0.031秒，FIT11.860秒（容量等待10.714秒），checkpoint0.0093秒。单样本684.758秒与整机3.474秒/条口径不同，嵌套阶段不能相加为墙钟。[完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-h1-fresh-full-result-zh.md)。交叉审计：历史K4全错174条中fresh仍错171、答对3；mixed52中答对23、仍错29；全对87中答对79、新错8。需覆盖持续出现的全错难例，同时保留常对回归。K4共享P且执行条件不同，不将这些记录当五次独立采样。

CPU真实tokenizer审计：63条经验只将展示用长SHA编号换成短编号、正文与顺序不变，经验增量5642→2177 tokens，节省3465（61.414%）。内部ID和来源保持完整。三臂后继比较长ID/短ID/lock，完整H2 312条、正常1248请求；固定顺序不作因果延迟结论。37项定向及97项模板/journal测试通过，独立执行树23项测试及stage/CPU准备/注册/准入通过，三臂现已完成312条/1248请求，短ID与长ID均未过晋升门槛，完整结果见下方。[实测](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-render-cost-audit-zh.md)。


独立Astra审查已满足启动条件，但派发尚无实际报告。2026-11-01 12:10 UTC再次显式指定 `gpt-6-astra`、`fork_turns=none`，提交源码 `07f0886c` 与46项哈希证据。子任务结束时仅返回仓库规则确认，核查报告与issues文件均不存在；因此没有完成独立审查，原因尚不能确定。不自动反复派发，不以主线程分析替代Astra结论。三臂现已完成；最新补派同一Astra线程仍只返回规则确认，没有实际报告，不继续连续重试。继续检查两条RSI路线的困难集选择、全错组信号、知识构建/消费归因、跨轮策略版本、LoRA rollout/log-prob一致性及多模态回归。没有生产权重LoRA训练或已确认的TFRL增益。

## 短ID完整结果与当前学习

三臂H2 **312/312**、1248请求/响应，官方评分已完成。短ID/长ID/lock SLU-F1为 **66.4092%/66.4689%/65.7361%**；Intent为78.8462%/77.5641%/77.2436%。主对照短ID−lock **+0.6731pp SLU**，95%区间[−1.1964,+2.6296]pp，未过预定+1pp门槛，保留lock。生成2236.269秒（37.27分钟）、7.1675秒/条，8卡/2×TP4；输入11,788,171/输出2,736,866 tokens。固定三臂顺序，不宣称因果加速。成本逐请求核验及终态归档已完成：2496文件哈希一致、未知0，输出及官方评分匹配manifest；归档不含共享运行态，不是自动恢复授权。[完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-render-h2-full-result-zh.md)。

平均单样本耗时1612.725秒；准入→P218.235秒，P/长ID/短ID/lock HTTP分别296.780/433.186/373.456/260.556秒。音频读取编码仅0.0478秒/条、FIT12.943秒/条（容量等待11.199秒）。嵌套区间不可相加，HTTP没有TTFT细分，固定顺序不作因果加速结论。[完整耗时审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-render-h2-cost-timing.json)。

部分奖励学习51组的307次请求全部响应：204摘要、51优势分析、51组更新、1次合并。输入6,020,672/输出750,133 tokens。最终99条新增经验16511字符超过16000上限，候选未封存，不能进入精度评估。已验证306个阶段可复用，独立最终修正只增加一次带明确容量限制的合并；109项执行树测试通过，最终修正新增1次调用后仍返回16511字符，候选未封存，停止重复相同修正。已发现上游system提示要求输出操作数等于输入数，阻碍压缩；新有界综合策略允许合并冗余规则，保留条件例外，目标48条/10000字符，硬上限不变。递归来源核验保留308次成本，两个失败均完成终态归档。新策略已封存10条/3442字符；后继完整H2已完成312/312条、936/936请求；learned SLU-F1 66.7400%、lock 66.0671%，差+0.6729pp；Intent差−1.6026pp，未晋升。成本和终态归档已核验。

## H1错误诊断与学习信号

完整H1 313条中错误208：意图单错32、槽位单错132、两者都错44；历史全错且fresh仍错171条中，槽位单错105。P/S未发生length截断，不支持仅增加输出预算。

对同一313条Solver原始输出做完整官方CPU对照，交付规范化使SLU-F1 **56.9463%→66.5031%**、严格正确 **59→105**，修复47条、破坏1条；新增模型调用0。来源绑定评分receipt和归档已核验，应保留规范化。P候选已含正确意图不等于槽位证据充分，不能从最终错误直接归因于感知或Solver。

固定部分奖励 `(IntentExact+ExactSlotF1)/2` 在历史174个全错组中发现51组有对比差异、123组仍同分。独立TF-GRPO奖励模式与恢复绑定已实现，75项测试通过；真实学习已启动。51组/204条真实历史轨迹已导出并核验307次预算派生，覆盖24意图/22槽位/54真实关系；归档哈希已核验。每条反馈包含原始输出和实际被评分的规范化答案。前序释放后已完成独立16384完成预算身份与准入，原4096预算准备件未执行，历史成本保留；不是已验证算法收益。[详细结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-h1-error-diagnosis-and-dense-credit-zh.md)。

## 备用方案与 CPU 准备

odd40 完整答案选择方案已完成 construction625 供给审计：625/625条供给发生变化、0回退，平均重合10/20条；语句与知识池重叠为0。A/B答案相同时交付A，不同时最多一次选择；非法选择回退A，不拼接实体。H1/H2首阶段供给625/625已核验，但未开展真实精度实验，不能当作有效后继收益。[设计与审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-10-31-tfrl-next-method-plan-zh.md)。

输入名单持续复用，CPU准备、评分与分析同NPU推理异步。监测由终态事件或600秒周期触发；本地持久盘保存热日志/checkpoint，开发机异步归档。未知请求不自动重发，失败历史成本保留。8卡持续有效满载尚未达成，后续以完整样本吞吐和逐卡证据验收。

## 固定学习/开发集隔离与覆盖

原始TRAIN审计确认H1/H2及learned/H2在样本ID、原始语句ID、固定音频哈希与规范化文本上均无重叠。32个学习样本仅覆盖22/60个意图、14/55类槽位、26/432种真实意图—槽位关系；H2覆盖50/60个意图、36/55类槽位、115/432种关系。因此当前试验不能代表整个困难分布。分母采用原始TRAIN实际关系，不做笛卡尔积，不基于H2错误回填学习集。[完整覆盖审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-tfgrpo-population-audit-zh.md)。

CPU读取的原始utterance身份和官方评分器选择均已修复，20项定向测试通过，完整H2分析成功；冻结推理树未修改，修正代码及评分来源单独记录。修复接续新增模型调用0。

历史运行快照：10:36 UTC两实例各128个运行请求，等待0、抢占0；逐卡瞬时AICore95/36/28/100/0/100/23/24%，不能声称持续满载。主线程已恢复原位维护[任务现状、需决策内容及下一阶段计划](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-task-status-decisions-next-plan-zh.md)，当前没有需用户补充批准的阻塞。


## 可观测系统：normal 与 debug

normal/debug配置已分离，固定有效配置及SHA。normal保留进度、成本、关键耗时和恢复证据；debug增加客户端音频/编码/JSON/HTTP分段、首次权重校验、真实哈希字节及缓存命中/失效原因，服务端保存queue/prefill/decode/TTFT直方图bucket。默认均600秒或终态事件，细粒度来自执行事件。119项集成测试通过。新增调度/汇总联合45项通过：普通及prefix路径拆分锁/容量/worker调度等待与执行，RSI汇总校验配置哈希并保留进程启动成本；node-pipeline/batch内部和local工具池仍未完整细分。新debug执行树154项通过，准备/注册/准入完成；新合并已FINALIZED：10条/3442字符，新1请求/1响应；累计309调用、6,032,239输入/761,689输出tokens。首次真实哈希26文件/63.45GB耗时84.552秒，同进程后续缓存校验0.011–0.013秒。后继完整H2通过145项隔离测试，来源核验、预算恢复、注册准入均完成，生成已启动；312条/936正常请求，尚无完整精度结果。

已测单请求窗口queue 0.0000345秒、prefill 0.7069秒、decode 142.0853秒、TTFT 0.7347秒；第二实例完成0，延迟为未知。该窗口不能推断高并发分布；逐请求服务端trace、音频encoder细分和normal/debug生产开销尚未完成验收。

[模式配置、启用与证据边界](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-01-observability-modes-zh.md)。

[有界综合完整结果与耗时](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-dense-synthesis-result.json)。


## H1构建审计与下一单组件实验

有界综合10条规则通过容量封存，但H1来源审计发现类型混用、事实查询条件丢失、日期合并冲突等具体问题；部分错误已在组更新阶段发生，不能全部归责最终压缩。审计只读H1，无新模型调用，不读取当前H2/test，也不修改冻结候选。当前H2已完成完整评估；下一轮实验等待工程修复审查。

下一构建实验将保留同一原始提议、消费和其他组件，补齐适用范围、触发条件、动作、例外及支持来源；结构合法不冒充语义正确，未消解冲突不直接成为硬规则。[来源审计](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-dense-construction-audit-zh.md) · [方案与验收](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-01-evidence-conditioned-memory-next-protocol-zh.md)。


来源校验局部提速已测：真实308调用祖先验证35.0417秒→2.8535秒，CPU35.0382秒→2.8527秒，batch哈希310→2次，输出操作和来源证明逐字节一致，新增模型调用0。31项恢复/来源测试通过。只复用函数内不可变对象摘要，不跳过科学校验；约12.28倍是单次来源验证改善，不是整场实验加速，当前H2不热改。[完整证据](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-01-custody-verification-efficiency-zh.md)。


## 尚未落地的效率改进

优先推进CPU准备/FIT与生成槽位分离、兼容任务的实例资源队列、规则构建前置校验；其次复用同次来源验证与长期CPU worker、按学习阶段控制实际输出长度。encoder结果缓存和前缀亲和调度先实测。原始数据已固定共享、SHM和自然前缀缓存已有、FIT有界并发已实现；这些不重复计为待开发。局部来源验证12倍改善已实现，下一执行树部署，不代表全实验12倍。

[优先级、证据、实施边界与验收](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/decisions/2026-11-01-efficiency-backlog-zh.md)。

## 2026-11-02：队列状态持久化修复

公开仓 `main` 已提交并推送 `0f011608`、`6cec43c4`。双队列 coordinator 写入 `state.json` 时现在会先刷新并同步临时文件，再原子替换并同步父目录；启动 guardian 前先持久化 `launching` 意图，拿到 PID 后才发布 `started`，恢复时遇到未知启动会拒绝重放。新增回归测试确认状态可读、无临时文件残留且未知启动被拦截。完整队列/监控回归 **48/48** 通过。该修复只提高 SSH 中断、进程退出或主机重启后的恢复可信度，没有启动新的 NPU 实验，也没有改变服务配置。

2026-11-02 运行态复核：181 上仍只有两个驻留 TP4 vLLM 服务，没有学习任务进程；八卡显存驻留和瞬时 AICore 约 83%–93% 不能作为实验满载证据。下一实验需先完成 CPU 准备/FIT/生成队列解耦的验收，再按固定真实数据集从新执行树准入；未知请求、历史成本和现有 checkpoint 保持不变。

## 2026-11-02：完整 Test 准入审计

完整名单 `SLURP-TEST-FULL-13078-V1` 已核验为 `FROZEN`：13,078 条录音、2,974 个 utterance、36,911.9388 秒音频，完整 split 按 ID 排序且当前 contacts 为 0；disjointness receipt 为 `CLEAN`。用户已明确此前 test 采样汇报没有用于调优，因此该完整 test 仍可使用。审计结果已发布到代码仓的[机器可读结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-02-fulltest-admission-audit.json)和[中文说明](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-02-fulltest-admission-audit-zh.md)，提交 `ed2bb570`。

当前准入结论为 **NOT_ADMITTED，进度 0/13,078**：D、A、best-T 三套最终方法身份、runtime/session 与预算绑定、owner allowance、exposure rows 及 detached queue run identity 尚未完成。名单冻结不等于可以立即发请求；完成这些 CPU 注册和断点凭证后，才按同一名单各执行一次，异步评分并报告成本、秒/条、实例数和逐卡利用率。

## 2026-11-02：完整 Test 三方法准入门禁实现

代码仓新增 fail-closed 的 CPU-only 准入检查 `scripts/checks/final_test_admission.py`（提交 `c5a09851`，已推送 `main`）。门禁固定要求 `SLURP-TEST-FULL-13078-V1`、roster SHA、13,078 条及 `direct`/`agent`/`best_t` 三套 config/runtime/session/budget/owner allowance/exposure rows/queue 文件；每套方法还必须有 detached `run_id`、`checkpointed=true`，并明确 `test_labels_in_runtime=false` 与 `test_tuning=false`。路径越界、缺文件、哈希不匹配或字段缺失都会拒绝准入，不会启动模型请求。

新增 3 项单测全部通过；公开队列、guardian、利用率监控回归 **48/48** 通过。当前仍为 **NOT_ADMITTED，0/13,078**，因为三套真实运行注册和断点身份尚未齐全；本次改动没有启动 NPU 实验或改变服务配置。

## 2026-11-02：ready queue 断点持久化与下一轮 TFRL 协议

提交 `31935f49` 已推送 `main`。ready queue 状态机新增 `checkpoint_to`/`restore_file`：临时文件写入后执行文件 `fsync`、原子替换和父目录 `fsync`，SSH 中断或进程崩溃时恢复只能读到旧的完整状态或新的完整状态；新增测试覆盖恢复、重写和序列化失败保留旧 checkpoint。环境未安装 pytest，因此使用独立 checkpoint smoke、Python 编译检查、完整准入 gate 3/3 和公开队列/guardian/利用率回归 **48/48** 验证。

同时登记下一轮 CPU-only TFRL 单组件协议：只改槽位证据条件化的知识消费，保持 P、知识构建、奖励、模型和解码固定；开发集从固定 TRAIN 困难样本按原始关系分布冻结，不使用 test 调优；官方评分确认轨迹，晋升门槛为 SLU-F1 至少 +1pp 且 Intent 不降。协议尚未准入 NPU，当前仍没有新的实验请求。

## 2026-11-02：运行态与 TFRL 结果核验

181 当前只有两个驻留 TP4 服务（合计 8 卡），没有活跃学习进程。REAL500 的 TP4-S96、TP4-S128、TP8-S256 均已完成 500/500；current-seed H1/H2 也已完成 313/313 与 312/312，checkpoint 和 run manifest 完整，未知请求没有重放。驻留服务占卡不等于持续任务满载。

固定 625 条开发集合的官方合并结果为 `vote - lock = -0.4040pp SLU-F1`，H1 为 `-1.2455pp`、H2 为 `+0.4074pp`，低于预登记 `+1pp` 门槛且方向不一致，current-seed 家族已进入 `stopped-family`，不能在同一 H1/H2 上继续调参。该开发结果不读取完整 test 标签，也不使冻结的 13,078 条 test 失效。

已登记的 TFRL-v2 证据条件化消费仍处于 pending：bank receipt、exemplar bank、rule bank 均为零 hash，flight-start rail 会拒绝 pending/估算 token/来源重叠，因此尚未准入 smoke 或大规模 NPU。最新代码仓结果说明见 [`2026-11-02-runtime-and-tfrl-status-zh.md`](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-runtime-and-tfrl-status-zh.md)。

## 当前工程效率状态（2026-11-02）

181 当前只有两个 TP4 服务驻留，覆盖 8 卡；没有活跃实验，因此不能把驻留服务计作八卡有效利用率。已落地的 CPU 准备优化是 [runtime manifest cache](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/src/speech_aware_evidence_acquisition/data/runtime_manifest_cache.py)：它把已验证真实 roster 的媒体身份、SHA-256、时长和采样率固化为可共享、原子发布、篡改即拒绝的 manifest，内容不含标注或提示词。该优化已推送 `main` 的 `195d5940`，尚未用真实 500 样本做 cold/warm preparation 端到端测速，因此暂不报告加速倍数。

下一阶段先在固定镜像内完成 TFRL-v2 bank 的真实 tokenizer 计量、receipt hash 和 4 行 smoke，再把 CPU bank distillation、评分和成本归因接入独立 ready-queue 后继 job，避免 NPU 等待 CPU；smoke 通过后才安排 1,080 行 Fold B。方法冻结且 D/A/best-T 的 runtime、预算、owner allowance、exposure 和 detached identity 齐全后，才运行完整 13,078 条 test。监控维持 600 秒轮巡或明确终态事件，后续每个 NPU 任务继续报告完成量/总量、秒/条、卡数、实例数、逐卡利用率、成本和 ETA。

## 队列监控效率修复（2026-11-02）

队列监控修复已推送主仓 `016388cf`：进程存活、日志终态和 checkpoint 仍按原轮询频率检查；等待 gated job 时昂贵的 `npu-smi`/Docker 卡探测默认缓存 600 秒，每个任务首次进入门禁强制探测。这样降低监控开销，同时保留断点恢复、未知启动拒绝和防止盲启动的卡安全门禁。CPU 回归 50 项通过；完整 study 测试仍需固定镜像复核。

## 2026-11-02：R01C CPU 准备登记

181 固定 `saea-base` 容器中的 R01C create-only 预检和发布已通过：625 条唯一 TRAIN R01C roster、音频 pin、Fold A/Fold B utterance disjointness、source inventory 和协议 hash 全部通过；`new_contacts=0`、`registered=false`，没有模型、tokenizer、encoder、网络或 NPU 调用。生成/确认的 registration、protocol 和 ledger draft 已记录在[主仓结果](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/2026-11-02-r01c-cpu-preparation-registration-zh.md)，提交 `a5bc669e`。

181 外部受控根已存在 R01C speech-vector segments/content、provenance、agreement 和 alias 文件；这些文件仍需绑定 receipt 并进入 TFRL cell preparation pins。该步骤不是 encoder 执行，也没有翻转任何 cell。`PORT_DEPLOYMENT_PROFILE`、root admission、owner countersign、repin/flip 和 detached 4-row smoke identity 仍未完成，因此尚不启动 NPU smoke 或 Fold B 1,080 条任务。
现有 sealed 的 `SAEA-SLURP-R01C-SPEECH-QUERY-CPU-ISOLATED-V1` receipt 与新 NPU-port registration 的 run identity 和 protocol hash 不同，不能直接冒充 port receipt；必须按新 registration 生成同身份的 preparation receipt。
## TFRL-v2 bank 准入诊断（2026-11-02，状态修正）

公开仓库中的 readiness 描述曾停留在 bank 尚未生成的旧状态。2026-11-02 在 181 的受控外部 data-root 上，使用固定镜像重新运行 `tfrl_v2_bank_readiness.py --data-root /mnt/cephfs/xingchao/omni`，H1、H2 和 union 三份 release 均返回 `ready=true`。canonical receipt、文件字节 hash、内容 hash、schema 与 `vllm-tokenize` token 计量均已通过；三份 receipt hash 为 `98959ae9…cc57`、`d6eecb62…ccef`、`c62a0b44…f9c3`。raw trajectory、credit、contrast-pairs 和 source rows 仍留在受限目录，未进入公开仓库。

该结果只证明 bank 资产可验证，不代表 TFRL flight 已准入。五个 TFRL 配置仍含 R01C 前置 pin 的 zero sentinel，`PORT_DEPLOYMENT_PROFILE`、root admission、owner countersign、cell repin/flip 和 detached 4-row smoke identity 尚未完成；因此仍不启动 smoke 或 Fold B 大规模 NPU。公开仓库的 readiness 工具继续 fail-closed，运行时必须显式提供 181 的 `--data-root`。

## 2026-11-02：工程效率与 TFRL CPU 修复

公开 `main` 已新增并推送：

- `66d93356`：队列 `progress_summary()` 只读解析持久化 `state.json`，汇报完成量、剩余量、吞吐、等待时长和 ETA；不触发 NPU 探测、进程探测或模型调用。3 项针对性测试通过。
- `e61301ed`：开发集难例选择器仅消费开发集失败率，按原始数据中实际出现的 intent-slot 关系做确定性覆盖；不构造笛卡尔积、不读取 test 标签、不产生模型调用。3 项单测通过。
- `03d343dd`：增加向后兼容的 normal/debug 观测契约 fail-closed 校验，不替换既有 stage_timing 字段。3 项标准库单测通过。

组合 CPU 回归在设置 `PYTHONPATH=scripts/npu` 后共 **60 项通过**，覆盖队列断点续推、双队列、守护、卡利用率、bank readiness、队列进度摘要、TFRL 难例选择和观测契约。bank readiness 仍按 fail-closed 规则拒绝，不能启动 TFRL-v2 smoke。

181 当前只有两个 `real500-tp4` 常驻服务，没有运行中的 H2、TFGRPO 或 capacity 实验。服务驻留不计为 NPU 任务满载；下一次 NPU 实验仍需在固定真实数据和完整 bank 凭证就绪后，通过 detached queue 准入。

## 2026-11-02：真实 TFRL-v2 bank 凭证完成绑定

181 上发现的 root-owned current-seed bank 已通过固定镜像只读核验。只将三份 `bank-receipt.json`、六份 bank 内容文件和 `complete.json` 复制到用户可读的受控 data-root staging；raw trajectory、credit、contrast-pairs 和 source-row 文件继续留在受限目录，不进入公开仓库。

主仓 `5c30ceb6` 已推送 `main`：readiness checker 新增显式 `--data-root`，按 rails 的 canonical compact JSON 口径校验 receipt hash，并逐项重验 exemplar/rule 文件字节哈希、内容哈希、token 计量和 receipt schema。H1、H2、union 当前均为 `ready=true`；canonical receipt hash 分别为 `98959ae998cecbaf328ef07e8d1b4416bf090298fd0107ab1908bab3bed0cc57`、`d6eecb62a2e76b31fd49f8737c53cca99ce7fb99fbe16841beff03f3b011ccef`、`c62a0b442189647c98ce4addd59a4e48983f7d9a04431c76f480826de533f9c3`。该结果只证明 bank 资产完整且可验证，不代表 TFRL flight 已准入或已经产生收益。

整条 flight 仍保持 held：五个 TFRL 配置的 R01C 前置准备 pin 仍有 zero sentinel。固定 `saea-base:20261030-naturalend-v1` 镜像中的 rails 已可正常导入并返回 `rails_declared`；`112b87d2` 修复了 Python 3.11 对空映射 dataclass 默认值的兼容问题，未改变数据或实验逻辑。deployment profile、root admission 和 detached 4-row smoke 仍需完成后，才允许把 smoke 放入队列；当前 181 仍只有两个 TP4 驻留服务，没有活跃实验，不能宣称八卡任务满载。

## 2026-11-02：TFRL-v2 Smoke 准入审计

固定 `/mnt/cephfs/xingchao/omni` data-root 使用 `/usr/bin/python3` 校验，TFRL-v2 bank readiness 为 `ready=true`，H1/H2/union 三份 receipt hash 均通过。固定 `saea-base` 镜像中的 derive 预检也已通过，五个 TFRL cell 的 module self-check 均为 `ok`（construction 为 c7，Fold-B 为 c10）。

四行 detached smoke 仍保持拒绝入队，审计结果为 `ready=false`。当前缺口是：root admission 仍为 `DRAFT-NOT-MINTED`，`PORT_DEPLOYMENT_PROFILE` 尚未绑定真实测量，8 个 rails 仍为 `rails_pending`，且尚无 smoke 的 model call/checkpoint 证据。TP4-128 的真实 500 条结果（8 卡、2 个 TP4 实例、2.766 秒/条）只作为工程配置候选，不能替代 port profile、owner admission 或断点身份。

公开仓已记录机器可读审计和中文说明：commit `9c321409`。

## 2026-11-02：TP4-128 Profile 证据边界

真实 500 条 TP4-128 结果继续作为当前候选工程基线：8 卡、2 个 TP4 实例、`max_num_seqs=128`、约 23.05 分钟、2.766 秒/条。该结果已封存且固定数据集不需要重跑。

它仍标记为 `candidate-only`，因为缺少对应的 runtime receipt/session identity 对、detached smoke checkpoint 身份和连续逐卡任务利用率证明。历史逐卡采样不能证明 8 卡持续有效满载，synthetic width binding 也不能替代真实部署 profile。公开仓已同步机器可读审计 `61062a90`；后续只补身份和运行证据，不重复 500 条推理。

## 2026-11-02：R01C CPU Preparation Provenance Bridge

R01C 的 625 条 CPU-only preparation 已在 181 固定环境通过 provenance bridge validator。source identity、protocol hash、receipt hash、closure hash 和内容 pin 均保持原值，并绑定到独立的 TFRL-v2 NPU-port smoke identity。

该审计为 `ready=true`，但 `generation_admitted=false`。它只证明来源可以安全绑定，不会铸造 root admission、修改 cell label、替代 deployment profile 或启动 NPU 请求。owner admission、真实 profile、cell repin/flip 和 detached smoke checkpoint 仍是后续门禁。公开仓记录为 `cbda5815`。

## 2026-11-02：Dense synthesis H2 终态

Dense synthesis H2 已完成 **312/312** 条真实开发样本，936/936 次请求收到响应；8 卡、2 个 TP4 实例。按终态凭证，生成阶段 **1891.170 秒（6.061 秒/条）**。

| 分支 | Intent | SLU-F1 | 结论 |
| --- | ---: | ---: | --- |
| learned | 76.9231% | 66.7400% | 候选 |
| lock | 78.5256% | 66.0671% | 固定对照 |
| learned−lock | −1.6026pp | +0.6729pp | 未通过门槛，不晋升 |

配对 bootstrap 95% 区间：SLU-F1 **[-1.3783,+2.7697]pp**，Intent **[-3.5256,+0.3205]pp**；候选接受标志为 false。该结果属于开发集比较，未用于最终 13,078 条 test。终态明确 `continuous_full_utilization_verified=false`：8 卡是分配资源证据，不能报告为持续满载。

[完整结果](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-01-dense-h2-full-result-zh.md) · [成本](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-01-dense-h2-terminal-cost-timing.json) · [归档核验](https://github.com/chaosxingxc-orion/omni/blob/main/docs/results/2026-11-01-dense-h2-terminal-archive-verification.json)

## 当前工程修复与下一实验

真实 H2 候选未通过晋升门槛；连续八卡任务满载仍未验证。HTTP 首部等待均值 313.866 秒/请求，轨迹槽位等待均值 129.206 秒/样本（P95 804.397），FIT 容量等待均值 3.762 秒/请求；这些是不同测量范围，不能直接相加。

固定 real100 的准入检查已修复并发布到 main（`89543933`）：除 manifest 外，现在核对真正执行的 dataset view、顺序、内容哈希、split identity 及 run/attempt，防止误绑定旧 500 行 runner。固定 saea 镜像中的 9 项针对性测试通过。该结果是代码校验结果，不是吞吐提升。

C32 的固定 100 条真实执行视图、共享 FlightRuntime 首 P 准备和注册均已成功，正式准入返回 `admission_minted=true`。代码已同步 main（`0c269e8b`），固定镜像 10 项针对性测试通过。

身份审计纠正：旧 real500 s128 receipt 不能代表当前 48k 服务。新 candidate 使用当前会话绑定的 `060ddcccb5b480e0a4e5c976a328170688370b21ffd7a1e46edc8b63a70f013c`；服务引擎 profile 保持不变，独立客户端 profile 仅设置每实例并发32。旧队列和错误绑定的历史记录保留。

C32 已完成 **100/100**，官方 SLU-F1 **77.0754%**、Intent **91.00%**；这是固定 TRAIN 工程样本，不是完整测试集或 TFRL 增益。8 卡、2 个 TP4 实例，每实例客户端并发32，引擎 s128/ctx49152，completion4096/reasoning3072。实验入口至评分完成 **609.752秒，6.098秒/条**；至生成释放 **506.650秒**（含预检），二者不能称为纯推理时间。Docker 生命周期651.853秒另含入口前后开销。200次生成全部有响应、200份FIT、100条断点完整核验，未知请求0；输入1,155,633/输出284,122 tokens，累计音频553.509秒。首次身份验证86.617秒。累计请求延迟16,235.496秒是并发请求之和，不能作为墙钟。

C48 已完成 **100/100**、exit0：SLU-F1 **76.2956%**、Intent **89%**，200次调用，输入1,157,462/输出309,674 tokens，音频553.509秒。8卡/2实例、客户端每实例48，campaign **456.319秒，4.563秒/条**；至生成释放435.262秒（含预检），容器观察计时496.934秒。相比C32，campaign缩短25.16%，至释放缩短14.09%；CPU评分尾部也缩短，因此不能全归因于并发。单次输出有波动，不宣称精度因果或稳定最优。

C32完整100条debug计时：槽位等待51.251秒/条，CPU执行器0.868秒/条，上下文0.576秒/条，FIT2.370秒/条（嵌套容量等待1.475秒），HTTP累计162.074秒/条，音频文件读取0.045秒/条，断点写入0.009秒/条。这些重叠区间不能相加。优先改调度/请求路径，不能把等待全算作数据加载。

三队列原型已修复提前占用与重复准入超容量问题、无效结算释放槽位问题，固定镜像49项测试通过；尚未作为生产吞吐收益验收。C64 已完成 **100/100**、exit0：SLU-F1 **75.0040%**、Intent **89%**，200次调用，输入1,164,852/输出286,116 tokens，音频553.509秒。8卡/2实例、客户端每实例64，campaign **436.028秒，4.360秒/条**；至生成释放414.899秒，观察计时476.512秒。相较C48，campaign再缩短4.43%，至释放再缩短4.69%，100条上的收益已趋平，不能外推持续满载或宣称64最优。

H1固定313条反例审查拒绝当前5条条件规则进入H2：列表项/列表名和food_type/ingredient混淆，天气缺正负反例，person规则支持有限。已加入证据约束综合版本，保留TRAIN感知状态与评分反馈、明确省略上下文和适用条件；65项测试通过。固定镜像缺少jinja2，尚未完成原生模板token预算计数；不能以代码测试代替FIT预算验证。

100条名单不能充分验证每实例64/96的持续饱和收益，后续完整500条用于确认工程配置；不把小名单尾部吞吐或服务驻留称为持续满载。

下一步在固定真实名单上验证准备/生成分离、兼容任务调度和候选规则预检查；按完成样本/总数、秒/条、资源、等待、成本与准确率报告。完整 13,078 条 test 在方法冻结后评估。
