# 系统基线

统一业务基座为 Qwen3-Omni-30B-A3B-Instruct、thinking OFF。正式三臂使用同一个 Instruct 基座、官方录音和评分器，分别测基模直出、冻结系统和 system RL LoRA。以完整 DEV 选模后冻结，最终使用完整 TEST。历史 Thinking 结果有独立证据和适用范围。

当前推理工程版本为 `tp4-batched-decode-v2`。后续候选按同负载的显式差量验收。 [当前性能锁](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/decode-baselines/CURRENT.json) · [验收结论](Experiment-Tracking)。
