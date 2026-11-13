# 配置驱动实验基座

当前存储约束覆盖下方旧共享部署说明：未修复175/181采用本地持久热状态并保留fsync，由已修复或已验收的独立客户端拉取已封闭不可变提交归档Ceph；禁止Ceph热写和目标文件/目录fsync。旧模板未完成适配前不能启动。见[存储规约](Hot-State-Storage-Policy)。

当前工程修复已提交公共仓 `886bcf16c`。业务继续复用 FlightRuntime、TaskAdapter、原生 generation lease、ContactJournal 和官方评分器；新入口仅负责执行编排。

- [统一运行约定与非功能约束](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Experiment-Base.md)
- [12 类反复失败根因、已有修复与迁移边界](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Experiment-Base-Root-Causes.md)
- [统一 CLI](https://github.com/chaosxingxc-orion/omni/blob/main/scripts/experiments/experiment.py)
- [现有容器任务迁移模板](https://github.com/chaosxingxc-orion/omni/blob/main/configs/experiments/existing-container.template.json)

运行流程：`validate → plan → prepare → run → status/reconcile`，所有阶段读取同一配置文件。新实验修改配置，已有派发不自动重复；前台等待任务终态，CPU/NPU 依赖就绪后异步执行。NPU 失败或不可观测保留未知状态与租约。

本地验收：91 项测试通过；独立三任务 CPU 流水线完成输入生成、并行分析和结果消费，模型调用为 0。容器入口复用现有 launcher，新增显式 hostname 和等待终态的 run 模式；镜像构建改为显式共享根和 CPU/内存配置。

限制：两台计算主机不可达期间未完成固定镜像实际挂载、权限与 NPU 接续验收。公共仓和共享权威树存在版本差异，必须选定一个完整 release，不能混用。旧活动请求、评分、guard/journal 不迁移或重发；旧动态恢复 adapter 尚未全部迁入普通模块接口。当前是工程本地验收通过，不是科学指标晋级或完整双机部署完成。

后续完成三轮对抗审查及两路独立 CLI 复核，修复回执串线、排队源码漂移、输出冲突、状态身份漂移、旧worker并发漏计、模板准入冲突、容器替代、输入挂载覆盖等问题；增加上下层字段绑定与共享容器缓存/日志配置。当前109项回归通过，远端部署仍待验收。详见[对抗审查报告](https://github.com/chaosxingxc-orion/omni/blob/main/docs/engineering/Experiment-Base-Adversarial-Review.md)。
