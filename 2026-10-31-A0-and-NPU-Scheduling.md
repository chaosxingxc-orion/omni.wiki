# A0 运行与 NPU 调度结果面板

更新时间：2026-10-31（最近一次只读观测）

## 当前结果

| 项目 | 当前值 | 口径 |
| --- | --- | --- |
| 实验身份 | `SAEA-SLURP-STAGE3-L338-LEVER-COLUMN-FOLD-B-PHASE-WIDTH-V5-NPU-V1` | 初始 A0 已受控停止（ABORTED）；保留检查点，等待 successor 续推 |
| 数据进度 | **427 / 1,080** 行（checkpoint 共 428 行，含表头） | 仅计入持久化且完整渲染的 checkpoint 行 |
| 模型调用 | 8,108 次 | 审计字段，不能当作完成行数 |
| 音频处理量 | 21,550.3 秒 | 审计字段 |
| 有效效率 | 约 **38–39 秒/条**（约 93–95 条/小时，旧并发基线） | 从已完成行和有效墙钟计算 |
| 预计剩余 | 已按效率优先原则停止；待修复版 successor 通过门禁后接续 **653** 行 | 按当前端到端速率估算，实际以 checkpoint 变化为准 |
| 资源 | 4 个 TP2 vLLM 实例，8 张 NPU | 8 卡均有计算；CPU 分析不计入 NPU 满载 |
| 当前精度 | 待 A0 终态后官方评分 | 当前结果不是最终指标 |

停止前窗口的 8 卡 AI 利用率均值约为 **52%–57%**，p10 约 **41%–47%**，8 卡同时达到 90% 的比例为 0；端点运行请求通常约 24–32，等待请求为 0。因此当前是“8 卡都在工作”，不是“8 卡任务满载”。

## 已定位的效率瓶颈与修复

A0 每行约 17 次模型 contact，但 native OpenJiuwen 路径使用 Python 默认线程池，实际并发约 32，未兑现配置声明的 96 个 logical slots；端点没有等待，说明瓶颈在客户端 dispatch，而不是 vLLM 服务队列。路由 `id_slot % 4` 已审计为均衡，不再修改。

修复已合入公开仓库 `main`：[`4948f16c`](https://github.com/chaosxingxc-orion/omni/commit/4948f16c)，使用显式 `ThreadPoolExecutor(max_workers=slot_count)`，并增加 8 卡利用率观察器和并发回归测试。该修复未注入当前 A0；必须在新 successor identity 中重新注册、离线验证并做 4 行诊断后，才允许接续剩余数据。

## 2026-10-31 受控停止与 successor 门禁

按“实验效率优先、NPU 利用率优先”原则，当前低并发 A0 已受控停止，不再等待剩余约 7 小时。队列将该身份记录为 `FAILED/STOPPED`，原因是人工发出的 SIGTERM；这不是模型或评分失败。停止时已保留 **427 / 1,080** 个完整 checkpoint 行、约 8,108 次调用和 21,550.3 秒音频，原 attempt、checkpoint、receipt 和日志均不可覆盖。

公开 `main` 已包含显式 contact executor 修复（`4948f16c`）。在正式 successor 启动前必须完成：

1. 正式 study 容器中的并发回归，确认 4/40/96 槽位无重复 slot、取消可排空、异常不重试；
2. 新部署/新运行身份的 4 行诊断，记录端点 assigned/completed/inflight/error、逐卡利用率和实际秒/条；
3. 诊断通过后从 checkpoint 读取器得到的 427 个已完成 sample ID，successor 只提交剩余 653 行；任何未知请求先核对 receipt 和账本，禁止盲目重放。

若修复版没有实测提效，或持续窗口未达到八卡任务满载门槛，则保留当前停止证据，不继续消耗 NPU 时间。

## 断点续推与恢复规则

每个实验按样本/步骤写入原子 checkpoint、attempt 状态和完成清单。SSH 中断只影响观察，不取消 detached guardian/runner；恢复时读取已有 checkpoint，跳过已完成行，只提交缺失行。未知请求结果先核对 receipt、请求账本和 checkpoint，不能自动重放。终态身份不可复活；工程修复必须创建 successor identity，并记录 predecessor、代码哈希、数据哈希和续推起点。

当前初始 A0 已 ABORTED，尚未形成全量终态指标；不锁定 A0 收益、不启动 TFRL，直到 successor 完成剩余 653 行并通过完整评分。若 successor 通过 4 行诊断并在持续窗口中提高有效并发和卡利用率，再从已封存 checkpoint 继续；否则保留当前 A0 结果并记录失败证据。

## 队列与报告要求

NPU queue 和 CPU queue 独立运行。NPU queue 持续排放已授权的有效模型实验；CPU queue 异步完成评分、诊断、基线锁定和报告，不阻塞 NPU 供给。每次更新报告“已处理/总规模、秒/条、条/小时、卡数/实例数/TP、ETA、结果状态”；模型调用数只作审计字段。

A0 终态后先锁定 Direct/A0 首轮收益和稳定性，再运行首轮 training-free RL（625 construction rows，313/312 split，K=4，最多三轮）。方法冻结后在完整 13,078 条 SLURP test 上报告 Direct、A0、最佳 TFRL；历史 test 子样本未用于调优，不视为污染。

## 证据边界

当前页面只把已完成 checkpoint 和只读运行统计作为进度证据。A0 的最终精度、系统收益、修复后的实机吞吐和持续八卡满载仍待各自终态证据；不能用调用数、显存驻留、单实例繁忙或服务压测吞吐替代这些结果。历史过程记录保留在 Git 提交和受控运行账本中，后续只原位刷新本面板。
