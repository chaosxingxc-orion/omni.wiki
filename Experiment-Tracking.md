# 实验总账

更新时间：2026-10-31 05:18 UTC

研究顺序：先完成 Direct/A0 收益、稳定性、成本及错误分析，再开展 training-free RL，保留固定 A0 控制组。方法冻结后，Direct、A0、最佳 TFRL 均在完整 13,078 条 SLURP test 上报告指标；此前 test 子样本报告未用于调优，不视为污染。

| 实验 | 数据范围 | 当前状态 | SLU-F1 | 证据边界 |
| --- | --- | --- | --- | --- |
| Direct lock | TRAIN Fold B 1,080 行 | FINALIZED/PASS | 45.1178% | 完整官方评分 |
| Direct aa | 同上 | FINALIZED/PASS | 45.6633% | 重复噪声估计 |
| Direct ab | 同上 | FINALIZED/PASS | 45.2940% | 重复噪声估计 |
| 初始 Agent A0 | 同上 | 正在推理，已核验 190 个持久化样本 | 待完成 | 局部 checkpoint 非全量官方评分 |
| Fold A 编码、检索准备 | TRAIN Fold A 1,080 行 | 已排队，等待 A0 和 paired read 成功 | 不适用 | 准备工作不是任务指标 |
| 当前 A0 方法的 Fold A 评估 | TRAIN Fold A 1,080 行 | 独立准入、完整推理及六列诊断已入队，待上游 | 待运行 | 真实预检与推理尚未执行 |
| TFRL | 首轮 625 条 construction rows | 等待 D0/A0 lock | 待运行 | 313/312 split，K=4，最多三轮 |
| 最终三系统比较 | 全部 13,078 条 test | 方法冻结后执行 | 待运行 | 10,068 子集仅作补充 |

旧 Agent 部分运行已封存，不与当前 A0 混合。中间准备失败保留为工程诊断，不纳入效果表。TFRL 相对固定 A0 至少提升 1 个百分点且通过完整评估后才接受。

[详细运行与工程记录](https://github.com/chaosxingxc-orion/omni/wiki/2026-10-31-A0-and-NPU-Scheduling)

## 2026-10-31 main integration and eight-card utilization gate

- Public code `chaosxingxc-orion/omni` `main` now includes commit `b6d69c35` (`feat: add one-shot Agent campaign coordinator`). The commit adds the campaign-family selector, one-shot full-campaign coordinator, repeat-custody and column-read modules, and their unit tests. It is pushed to `main`.
- The coordinator is deliberately one-shot: each step writes an intent and terminal record, preserves partial evidence on failure, and refuses replay after an existing attempt or output directory. This matches the detached execution rule after SSH interruption.
- A0 remains live and is not restarted. The independent CPU preparation attempt remains live and is not restarted. Current queue evidence still shows `agent-phase-width-v5` running `a0-campaign`; the independent CPU attempt is around 548/1080 contacts and has no terminal marker yet.
- The eight-card requirement is an acceptance gate for effective work across cards. The latest npu2 watchdog sample shows cards 0--7 owned, with AI utilization `[60,69,47,64,59,52,63,51]%`; this proves participation but does **not** pass sustained full-load acceptance. CPU preparation does not count toward NPU utilization. Future queued NPU jobs must transition continuously and report per-card utilization over a sustained window before claiming full load.
- Local pytest could not run because the publication host has no `pytest` executable. Python bytecode compilation and `git diff --check` passed. Run the targeted unit tests in the study development environment before the next code change.

## 2026-10-31 sealed CPU adoption and queue recovery

- The isolated Fold A CPU encoder completed all 1,080 contacts before its outer shell exited 127 on a path typo. The internal evidence is valid and was revalidated read-only: receipt `SEALED`, attempt `FINALIZED`, 1,080 logical encoder contacts, 1,080 query rows, query hash `7919829d9fce05a0e55a97ecf6a9dba6994bc0309f14a94edd8aedf282b6c29e`, index hash `b275bf3c8f568cb97f06b2371996b7e6fd72d92ae8a22c5857e6860a643ce6d3`, receipt hash `3b1f2b2c7904353ab4c2641c817988cc1ae9b834e0bdff80cd7a6b471b2c5008`.
- Adoption identity `SAEA-SLURP-FOLD-A-SPEECH-QUERY-CPU-ISOLATED-ADOPTION-V1` records `replayed=false`, zero added model/encoder contacts, CPU 32--63, and generation overlap. The failed outer wrapper identity remains preserved and is not retried. The queue marks that failed job disabled so its existing detached runner can continue after A0 without replay.
- A0 phase-width-v5 remains live. Latest authoritative checkpoint: 5,317 calls, 273 complete checkpoint rows, 14,296.67 audio seconds; attempt remains `OPENED`. Four vLLM endpoints are healthy, with 8/6/8/10 running requests and zero waiting requests in the latest probe.
- Eight-card acceptance remains open: all eight cards are occupied by our vLLM workers, but the latest AI utilization sample was `[48,60,65,65,50,53,57,57]%`. This demonstrates effective work on every card, not sustained full-load acceptance.

## 2026-10-31 A0 live checkpoint update

- The detached A0 campaign remains live under the original identity; no restart or replay occurred. At the latest read it had 5,537 calls, 14,893.36 audio seconds, 286 checkpoint lines, and 285 complete rows; the attempt remains `OPENED`.
- The queue runner remains the single owner of the live A0 job. Its queue file contains the full 12-job continuation, while the state file intentionally exposes only the currently supervised A0 and its immediate paired successor until A0 reaches a terminal state. The runner will hot-reload the remaining jobs at the next scheduling boundary.
- The latest npu2 card sample remains all eight cards owned, with AI utilization `[48,50,54,58,58,53,46,59]%`; the eight-card sustained-full-load gate remains open.
