# 节点请求效率与工程优化

## 当前结论

2026-11-06 已完成一项固定基座改造：原生 P→Slot→Decision 的调度效率开关
现在可以由外部、SHA 绑定的 `saea-native-efficiency-v1` 配置提供，不再需要
修改科学 baseline。主仓提交为 `d286cdc9`，补充集成覆盖提交为 `4997a43b`。
overlay 可配置 recall 预取、role-input offload、ready-request、准备/校验
线程池以及 `admitted_trajectories`/`model_inflight` 上限；它只改变调度，不
改变模型可见请求、知识、名单或算法参数。配置冲突、vLLM 前提和窗口上下限
在工厂与实际 FlightRuntime 入口共用同一校验器。

本机新 overlay 测试 16 项、缓存/直连/背压回归 49 项通过；固定 release 镜像
内受影响回归为 `111 passed, 5 warnings`。warnings 来自 openJiuwen/Pydantic
弃用提示，没有测试失败。该代码尚未重建并部署到在线双 TP4 服务，故不能把
测试通过当作线上吞吐收益。

2026-11-05/06 UTC 已完成固定效率基座的配置化切换：release 镜像 `sha256:3aa751e2864ca1206bee89e1a517c2c533a3d7ee50b42e1b78b42bc63bc1f17f`（源码 `cf273e52`）启动两个四卡实例 `saea-efficiency-a/b-cf273e52`，分别绑定 0–3/4–7 卡、端口 8200/8202，重启次数 0；两路 `/health` 和 `/v1/models` 均通过。切换期间未发送科学请求，因此这只是基座部署证据，不是吞吐提升结论。

只读 runtime receipt 已通过 `gate_runtime_vllm`，记录于主仓 `docs/receipts/runtime-vllm-efficiency-dual-tp4-ctx64k-v1.json`（SHA256 `96c2a11f…8144ac66`，协议 SHA256 `4da7dc0d…362ac98a`）。它绑定 26 个模型文件、运行时包/源码身份、两个实际 PID、端口、卡映射和 HCCL 环境；采集过程零模型请求。

优先完善固定工程基座，暂缓新增科学实验。运行中的实验保持原样；基座验收后通过停止准入、自然排空、断点核对、新 attempt 接续切换。代码和固定镜像回归已取得进展，**新版在线吞吐尚未验证，不能宣称效率已拉满**。

最新终态证据来自 2026-11-05 20:08/20:10 UTC 的后台观测记录，本轮另核对实际容器退出状态和 A 日志。两个 TP4 服务仍监听，8 张卡的本轮瞬时 AICore 均为 0%；不是持续利用率统计。本轮没有停止或重启实验。

|同一 Fold A 上的实验臂|已记录终态/总样本|退出原因|运行期资源|累计秒/终态|后续|
|---|---:|---|---|---:|---|
|A：P off → Slot off → Decision on|919/1080|17:52 UTC，预期 AdmissionDrained，exit 1|4 卡/1 实例|42.45|161 条尚未记录终态；基座验收后核对恢复集合|
|B：P off → Slot thinking → Decision on|1080/1080|20:04 UTC 正常完成，exit 0|4 卡/1 实例|41.60|独立核验、评分，无须重复生成|

终态包含协议拒绝，不能当作正确答案或完整有效轨迹。上述速度包含启动、排队和排空，不是单样本推理延迟。A 已暂停，ETA 暂不估计；B 生成已结束。观测器报告 A/B 生成调用为 2231/2526、在途或未知为 0；FIT custody 数分别相同，但不等于已完成跨账本恢复核验。历史费用全部保留。

## 已确认的效率瓶颈

旧版本 09:00:26–09:07:48 UTC 引擎窗口：

|指标|A|B|
|---|---:|---:|
|平均服务请求耗时|14.07 秒|39.62 秒|
|平均 prefill|1.03 秒|1.20 秒|
|平均 decode|12.98 秒|38.34 秒|
|prefix token 命中率|40.57%|36.93%|

另一个 10 分钟日志窗口中，两实例平均 running 仅 0.80/2.54，最大 3/6，waiting 最大为 0。引擎上限 128 未被应用持续供满。模型 P、Slot、Decision 在 NPU 推理；数据读取、知识检索、上下文构造、身份检查、响应校验和评分主要在 CPU。

应用一次 render 均值约 38.81/37.25 秒，session 检查约 14.81/13.10 秒；响应返回后到外层请求结束仍有明显等待。重复知识快照校验、预算锁内慢身份检查和 CPU 调度是已识别问题。父子计时重叠，不能把这些均值直接相加。

音频读取均值仅约 0.35/0.28 秒，base64 约 0.0002 秒，因此音频缓存属于辅助优化，不是已证实的主要瓶颈。

## 固定基座已完成的改进

- **输入复用**：同一 flight 复用 adapter、split roster、raw packet binding；媒体校验缓存按身份失效。知识投影采用私有不可变上下文，避免逐条重复校验整份知识。
- **并行流水线**：native 请求准备和 FIT 先于模型发送许可；准备、模型在途、响应校验分别限流。响应计数独立锁，慢 session 检查移出预算临界区。
- **配置驱动**：固定镜像或版本固定的只读挂载代码，外部配置声明并发、线程数和 normal/debug；direct 使用 `saea-runtime-efficiency-v1`，原生节点使用 `saea-native-efficiency-v1`；不为每个实验生成新业务实现。
- **音频缓存**：`SAEA_AUDIO_CACHE_ENABLED=1` 显式启用，默认关闭；条目数和编码字节双限，绑定路径/device/inode/size/mtime/ctime，读取变化拒绝，并发 miss 不重复计费。仅用于冻结输入，不替代内容身份门禁。
- **可观测性**：debug 区分 capacity_wait、executor_wait、execute；normal 保留关键统计。常规观测每 600 秒或终态事件触发。
- **有界校验背压**：prepared pipeline 对已返回但尚未校验的响应设置与
  `queue_depth` 相同的上限；达到上限时仅等待最早完成的校验，避免 CPU
  校验落后时无界保留响应和轨迹。dispatch receipt 额外记录
  `model_queue_wait_seconds`、`validation_backpressure_events`、
  `validation_backpressure_seconds` 和 `max_validation_pending`，用于区分
  NPU 槽位不足与 CPU 校验不足。
- **原生节点调度外置**：P→Slot→Decision 的调度优化通过运行时 overlay
  注入；overlay 不能与 scientific `dispatch`、direct pipeline、node
  batch/pipeline 或 prefix-slot 调度混用，且会进入有效配置哈希和 receipt。

单请求 direct 使用 `configs/runtime/request-pipeline.example.json`；native 多节点使用独立 `dispatch` 配置的 `prepare_workers`、`validation_workers`、`admitted_trajectories`、`model_inflight`、`ready_request`。两者不可混用。`model_inflight` 是 contact 许可，包含最终检查和响应处理，并非纯 HTTP 在途。

## 验证范围

|验证|结果与边界|
|---|---|
|固定历史 P/Slot/Decision 请求投影|body/receipt 相同；无 profiler 的 Slot 5.5630→1.0429 秒，Decision 5.9386→1.1750 秒，P 基本不变；每条件单轮，不推算整体倍数|
|native 请求、持久 FIT 恢复及 fallback|既有固定镜像 91 项通过，另有 2 项取消边界测试|
|runtime/factory/debug 组合|既有固定镜像 219 项通过；发生于最新音频缓存硬化之前|
|音频缓存硬化|本轮固定 saea-base:20261027，27 项通过，源码来自独立候选快照；不是最终发布镜像自身验收|
|prepared pipeline 背压与 native overlay|本机新 overlay 16 项、缓存/直连/背压回归 49 项通过；固定 release 镜像受影响回归 `111 passed, 5 warnings`|
|跨版本恢复与外置准入|既有隔离三节点恢复正例、挂载和故障恢复测试通过；真实终态结算与正式接续仍待|

已构建的发布镜像源码为 `6ea491c9`，后续 roster、调度观测和缓存改进尚不能自动视为已装入该镜像。交付须固定最终版本并使用通用发布入口，不覆盖旧执行树。测试通过不代表线上收益，也不代表全仓测试通过。

## 剩余工作与验收顺序

1. 从 `4997a43b` 重新生成发布源码清单和 release 镜像；在镜像内完成零模型
   预检，并核对 overlay 的实际配置哈希。确认输入在正式推理前加载，动态
   Slot/Decision 内容在上游结果产生后预取。新镜像当前尚未部署。
2. 从 A 真实终态采集 checkpoint、生成/FIT 账本和共享 guard 证据；用原生 reader 确认可保留集合，再生成后继配置。919 条终态不自动等于 919 条可保留；未知请求禁止盲重发。
3. 首实例用未完成的原 Fold A 数据做 600 秒真实效率窗口，同时记录完成数、有效完整轨迹、秒/条、各阶段等待、实际引擎在途、CPU 队列和 NPU 利用率。验证合格后再扩大实验。
4. 根据实际瓶颈调整 32/64/96/128 并发及准备/校验池，直至增加并发不再增加有效吞吐或出现资源压力。不同数据窗口不能声称严格倍数收益；不把逐档重复整份实验设为必需。
5. 只有供给充足后，才考虑 batch token 2048→4096/8192。prefix 已开启；修改 prompt 顺序须另做精度回归。全量科学实验和 TFRL 保持暂缓。

当前无新增用户决策项。GitHub main 与 Wiki 本轮推送均超时，最新本地提交尚未确认远端同步。
## 2026-11-06 基座效率改造（未部署）

主仓已提交 `a631c59b`：新增外部 `saea-runtime-efficiency-v1` 配置和有界音频预热。`preprocess` 阶段可按冻结 roster 去重并行读取原始媒体，复用既有路径/stat 身份校验与条数、字节双上限；缺失或读期间变化会在模型请求前失败。准备、NPU 接触和响应校验流水线继续由 `request_pipeline` 配置。

本轮离线受影响回归 32 项通过。改造尚未构建新 release 镜像、尚未部署、尚未做线上吞吐验收，因此不能宣称效率已提升或 NPU 已满载。现有任务保持运行；切换需先完成镜像源码清单、零模型预检和首实例自然排空，再用新 attempt 做 600 秒真实窗口。

