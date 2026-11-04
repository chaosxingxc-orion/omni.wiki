# TFRL探索队列与异步接续

## 当前结果

结构化输出构建后继已完成51条固定TRAIN材料准备、注册、准入和环境预检，接入脱离SSH的后台队列。它依赖旧构建队列完成交接验证，尚未发起该后继的模型生成。使用2卡/1个TP2实例，原生64K上下文、completion上限16384、thinking3072；输入名单、任务定义及历史四分支不变。该实验只检验JSON Schema的结构约束，不代表信息充分性或系统精度收益。

另一个独立后继已完成CPU准备、注册、准入及预检并入队，增加explicit-editable-knowledge-v1输入策略，显式区分可编辑经验ID与只读背景引用。它沿用同一51条、相同输出约束和预算，以隔离输入边界变化；已等待Schema队列安全交接。相关实现113项回归通过，但两后继均未取得新精度结果。

## 已核验运行情况

- 全量A0：历史完成6921/13078、剩6157条。恢复进程仍活跃；02:42 UTC后台快照重建3172条历史结果，新增模型请求0。这些行不能叠加到历史进度。4卡/1个TP4实例，历史2.989秒/条；当前新推理效率及ETA未建立。
- 构建旧队列：full-query、full-query-task、diagnostic分别在1/51、3/51、3/51组后失败，已清算，已知响应4/7/7个。最新compact快照6/51组，12已返回、1未返回请求，仍运行；约137.934秒/完成组仅为本次早期读数，不外推可靠ETA。
- 消费：三个GEPA候选各16/16条已完成，均未晋升；见GEPA结果页。新node-grounded四条反馈任务已在FIT容量检查失败，0生成响应；两批各2条完整反馈后继已准入入队等待清算交接，不能声称8卡满载。

## 自动接续与证据

固定镜像及既有configured_job_queue、configured_queue_handoff、configured_terminal_settlement负责依赖图：旧队列终态与请求对账 → schema构建 → 必要时失败清算。交接核验全部旧生成终态、共享租约释放、无未知请求和服务静默；错误不会通过删除锁或盲重发绕过。事件或600秒监测，CPU准备与NPU队列异步。

新队列与交接容器已核验running，交接状态为queue-running；这表示排队等待旧任务，不能称新实验正在推理。异步归档已启动，首份83项清单通过校验；它是活动快照，未声称一致性恢复演练完成。准备期间发现缺失外挂交接脚本、清算目录和调度源树未清洁，均在生成前拒绝；通过补齐配置与独立干净脚本发布树处理，保留失败记录，未修改活跃生成树。

下一步：完成独立信息边界后继准入，追加安全交接；补足消费侧有科学价值的后继任务；解决A0重放瓶颈。并行开展逐节点信息审计与成功修复路径采集，不能用结构约束成功代替算法收益。

## 排队与依赖规则

固定脚本configured_job_queue.py驱动固定镜像launcher。depends_on表示真实成功依赖，after_terminal用于失败清算；后继after_handoff接受已核验生成释放或对应严格清算成功。unless_generation_released防止成功后重复清算。正常生成释放后CPU评分可继续，下一NPU任务不等评分；未知请求或来源漂移仍阻止对应lane接续。

同一lane资源互斥不等于算法依赖。三构建候选只共享来源；每条消费配对只依赖自己的mutation，分支互不等待对方评分。失败候选保留全部成本，其依赖评估被阻塞；清算成功后独立任务继续。活跃队列已绑定摘要，不原位修改，通过后继队列调整优先级。

队列按终态事件或600秒接续；独立进度observer每600秒原位更新，暂不声称即时终态推送。模型只处理需要判断的变化，避免频繁对话轮询。两线各维护多个有效任务和完整报告，不用无科学价值的重复推理凑负载。

## 本次解除的工程阻塞

1. ACE提示4条与compact上限2条矛盾：prepare拒绝错误配置，新配置2/2。
2. source-only容量低估：全51组改用真实native wrapper；新prepare三分支最大44,139/44,360/44,789，原生64k、输出16384、reserve512，静态extra reserve3072。库增长仍每次FIT。
3. 同步artifact封存误套task评分格式：引入独立可验证交接schema，核验manifest、outputs、FINALIZED attempt及phases，不生成虚假score文件。131项固定镜像测试及真实51组封存零调用验证通过。
4. 无release但已FINALIZED的Reflexion：严格清算真实51响应、零重发，生成完成与科学收益分开。
5. 服务输出上限与节点预算混淆：配对核验原生解析后的完整wire decoding，允许服务16k上限而P/S维持历史4096总输出/3072 reasoning，不改科学配置身份。

## 验收与结果

异步DAG已通过115项固定镜像测试，旧8节点仅通过只读plan，从未dispatch；其容量不合格，不能复用启动。上下文迁移40项、同步artifact/GEPA清算最终102项、native wrapper容量231项、pair预算67项分别通过；测试范围不同，不相加冒充唯一总数。新release通过131项回归及真实51组封存零调用验证；源文件未改变，未补写历史release。

下一次汇报包含各任务planned/blocked/ready/queued/running、完成样本/总量、秒/条或秒/组、卡数/实例、ETA及全部成本。详情与精度基线见[研究现状](Research-Status)。

## 已部署的统一观测与交接

配置化observer与queue handoff已审查合入main，正式镜像201项测试通过。实际后台observer覆盖全量和ACE三臂，按真实名单/hash-chain断点及持久学习updates计算进度；同时核验native journal，已知与未知请求分列。全量核验13842已知生成响应、0未知，FIT另有13842条custody，不能当作零FIT成本。GEPA适配尚未完成，不将缺席当零进度。

旧A队列的安全交接已实际核验：三生成终态、原始响应完整、清算完成、无活动lease/unknown，且引擎请求队列静默。后继仍需自己的准入与资源租约。失败队列CLI已修复为非零退出；不再用旧watcher EXIT0推断成功。

[配置与运行入口](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/configs/launcher/progress-and-handoff.md)。固定镜像、版本脚本与外挂配置复用；不为每个实验重写观察器。

## 恢复输入盘点

固定工具直接读取既有启动配置：构建98个挂载根中72可读、26个EACCES；消费paired stage的122个中86可读、36个EACCES。各自required_inputs文件pin检查通过，但不能代替所有依赖可用。目录扫描不是递归资产清单，不证明音频/知识子文件完整。

两条配置继承多个历史run挂载，下一步按实际manifest与验证依赖分析最小集合，使用新配置；不直接删除来源证明，也不修改原运行树。工具已通过固定镜像3项测试，真实盘点0模型调用；上述为Ceph故障期间历史盘点；Ceph已恢复，不能把该盘点当作当前阻塞。详见[脱敏盘点汇总](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/input-inventory-summary.json)。

[信息供给后继的配置和验收范围](TFRL-Information-Supply-Experiments)。

[GEPA容量结果与前置检查](GEPA-Feedback-Capacity)。
