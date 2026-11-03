# 实验总账

核验时间：2026-11-03。当前优先级：小规模锁定 Agent 方案；全量测试已于03:39:58 UTC停止；最终校验338条完整checkpoint，972次原生响应全部observed，unknown=0。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| A0 / Direct，Fold B | 各1080/1080 | SLU 73.2225% / 45.1178%，A0 +28.1046pp | 开发集收益，剩余0 |
| Direct完整test | 13078/13078 | SLU 46.5558%，Intent 77.8789%，FINALIZED | 8卡2×TP4，每实例C96；6415.778秒，0.4906秒/条，剩余0 |
| A0全测试查询编码 | 13078/13078 | SEALED；原始语音查询封存，非A0精度结果 | 4worker/64CPU核/0NPU；12529.962秒，0.9581秒/条，剩余0 |
| A0完整测试推理（暂缓） | 停止后校验338/13078完整条；972次原生响应均observed、unknown=0；其中676次属于完整样本 | 8卡2×TP4；启动至停止1924.86秒，5.6948秒/完整条包含中断开销；无运行ETA，保留全部成本与断点 |
| Dense TFRL H2 | 312/312，936响应 | learned/lock SLU66.7400%/66.0671%，区间跨0，Intent−1.6026pp，不晋升 | 8卡2实例；生成1891.170秒，6.061秒/条；剩余0 |
| ACE v2 | 4/51组、9调用 | 输出截断，ABORTED，无候选 | 762.058秒；输入37652/输出32897 tokens，无完成ETA |
| Reflexion compact v2 | 16/51组、17调用 | 缺schema；存在错误槽位规则，无候选 | 1118.258秒；输入66306/输出53062 tokens，无完成ETA |
| Reflexion errors v3 | 7/51组、8调用 | 缺reflection外层，ABORTED，无候选 | 572.872秒；输入37207/输出25057 tokens；已结清归档，无完成ETA |
| GEPA | CPU组件已实现 | 真实Solver搜索及H2未接入 | 无模型实验结果 |

按用户最新要求，全量A0暂缓，先锁定小规模Agent方案。已SIGINT退出，972次原生响应校验observed、unknown=0；不自动重启，不用全量测试错误做配置选择。

上述秒/条各有统计边界，不混用CPU编码、并发总吞吐、生成阶段和单请求延迟。ACE/Reflexion串行反思链不等于八卡满载；历史共享轨迹成本不重复累加。

[当前研究状态](Research-Status) · [完整计划与决策事项](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/Research-Status-and-Plan.md) · [真实终态费用](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/results/tfrl-mechanism-results.json)

## 当前小规模锁定方案

[Perception thinking与Agent锁定方案](https://github.com/chaosxingxc-orion/omni/blob/main/studies/speech-aware-evidence-acquisition/docs/operations/Perception-Thinking-and-Agent-Lock.md)：H1复用313条，比较P关闭/512/3072预算，S保持3072；冻结后H2完整312条筛查。旧Q4_K_M复测P关闭节省43.1%请求延迟合计但SLU−1.49pp，不能直接当当前BF16/NPU收益。当前模板支持开关，真实服务机制检查仍待执行。

03:30完成187条的平均时延拆解：准入→P140.87秒、P全请求241.53秒、P→S4.43秒、S全请求199.72秒、收尾2.57秒，总589.11秒。单样本并行延迟不是7.1167秒/条的墙钟吞吐；无缺失计时，服务端同期解码占主导，客户端包装与准备也需优化。

## 小规模Agent对照执行

全量 A0 保持暂缓。固定 H1 313 条的 P-off 已进入真实推理：04:25:11 UTC 快照校验 **108/313 条完整记录**，8 卡、2×TP4、每实例 C96；启动以来 580.34 秒，累计 5.37 秒/完成条，包含启动开销。293 个 P 原始服务响应均正常 stop，reasoning 为空、无 think 标记，P 请求均耗 12.40 秒、合计输出 21578 tokens。当前精度待完整官方评分，稳定窗口 ETA 尚不可用，不作提速或持续满载结论。

short 与 baseline 均已完成固定数据准备、登记、准入和真实环境预检，持久队列已运行。P-off 生成封存并释放租约后自动启动 short，与 P-off CPU 评分重叠；baseline 当前等待 short 容器成功退出（含评分），这段交接仍有优化空间。未知请求不自动重试；终态事件或 600 秒监测。结果读取工具支持明确的对照臂与恢复尝试，9 项固定镜像测试通过，已同步 main。
