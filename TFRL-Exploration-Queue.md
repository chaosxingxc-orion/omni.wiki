# TFRL探索队列与异步接续

更新：2026-11-04 00:24 UTC。以下是权威进程和队列终态，替换旧运行快照。

## 当前执行状态

| 资源 | 核验终态 | 下一有效任务 | 条件 |
|---|---|---|---|
| 卡0–3，TP4/C96 | A0退出1；断点6921/13078，0坏行/断尾 | 接续剩余6157条 | 解决数据挂载EACCES并核实全部请求、租约和恢复身份；无当前ETA |
| 卡4–5，TP2/C48 | 三构建各0/51组；首响应未知知识ID；均已清算 | 协议修复后的构建与compact对照 | 原响应CPU回放、显式策略和新身份；不直接重发旧失败请求 |
| 卡6–7，TP2/C48 | 四mutation三生成完成、一失败已清算 | 三候选各固定16条parent/child/lock | 原始候选封存验证、真实材料、配对准入；尚无精度结论 |

两个探索推理服务仍运行，不代表实验正在运行或8卡满载。全量历史吞吐2.989秒/条，停止后不沿用线性ETA。Ceph入口主机sudo也返回EACCES，正在只读排查，未擅自重启共享挂载。消费队列已实际演示成功释放、失败清算及独立分支接续；队列最终failed不抹去三个已完成生成分支。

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

两条配置继承多个历史run挂载，下一步按实际manifest与验证依赖分析最小集合，使用新配置；不直接删除来源证明，也不修改原运行树。工具已通过固定镜像3项测试，真实盘点0模型调用；客户端blocklist仍需存储侧确认与恢复。详见[脱敏盘点汇总](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/input-inventory-summary.json)。
