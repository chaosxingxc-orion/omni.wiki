# 策略梯度与工作流

在真实状态下按原生协议构造互斥动作。冻结锚和当前策略分别对完整动作及终止规则计算 token 概率；直接对已知候选上的中心化效用求梯度，候选外质量进入残余桶并参与 KL。可验证候选无需依赖重复随机采样，覆盖缺口按真实依赖定向补证。

系统奖励使用真实条件路径，改变上游动作就重建后继输入。D 局部目标固定上游；混编先在录音内归约，再按不同录音平均。P、S1、S2、D 和 system 只用配置切换目标与训练范围。

[公式和适用范围](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#有限候选策略梯度) · [节点契约](Knowledge-and-Evaluation) · [工程复现](Reproduction)
