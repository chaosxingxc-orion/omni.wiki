# Omni 研究总结

研究目标是提升原始语音到结构化业务答案的质量，分别测量工作流和强化学习的增益。openJiuwen 将真实检索和意图排序 P、槽位类型判断 S1、槽值抽取 S2 及终局决策 D 组织成可追溯的图。当前四个节点共享 Qwen3-Omni-30B-A3B-Instruct，关闭 thinking。

- 节点按真实供给和原生输出契约做决策，训练有独立节点效用，最终以完整语音理解任务验收。
- 有限候选策略梯度使用实际 token 概率，并为未枚举动作集中保留概率质量。系统目标按真实路由重建条件输入。
- TFRL 在冻结模型下优化知识供给；LoRA 更新主模型适配器。共用配置、训练、归档与恢复链路。

[研究正文](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md) · [最终结论](Experiment-Tracking) · [工程复现](Reproduction)。
