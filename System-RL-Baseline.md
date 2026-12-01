# 系统与推理基线

现行 P/S1/S2/D 统一使用 **Qwen3-Omni-30B-A3B-Instruct，thinking OFF**。推理工程继承 **`tp4-batched-decode-v2`** 的源码、镜像、精度、权重和缓存设置。新版本从明确的差量出发，验收固定动作概率、缓存以及同负载吞吐。

直接策略梯度使用配置选择 P、S1、S2、D 和 system 的作用域。实际运行身份、恢复点、采用门和各实例回执在同一链路核对。

[性能锁](https://github.com/chaosxingxc-orion/omni/blob/main/tools/system_rl/instruct_activation/decode-baselines/CURRENT.json) · [工程验收](https://github.com/chaosxingxc-orion/omni/blob/main/docs/system-rl-baseline-status.md) · [工程复现](Reproduction)
