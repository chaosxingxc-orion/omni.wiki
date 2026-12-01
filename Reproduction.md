# 工程复现

从 [Omni 主仓](https://github.com/chaosxingxc-orion/omni) 根目录运行 CPU 接入演练：

```bash
python3 scripts/experiments/onboarding_drill.py
```

正式实验绑定源码、数据、图、权重、镜像与评分器。部署信息经逻辑宏解析，状态和缓存落本地持久盘。统一工程负责生产、消费、归档、恢复和适配器采用。直接 PG 实卡复现需使用项目的对应封版和实际资产。

[完整复现与扩展指南](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Reproduction.md) · [资产锁](https://github.com/chaosxingxc-orion/omni/blob/main/docs/datasets.lock.json)。
