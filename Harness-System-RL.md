# 策略梯度与工作流

从真实工作流状态构造互斥合法动作，由冻结锚计算整串 token 事件的绝对概率。候选外概率质量进入残余桶，按同一分桶计 KL。节点使用可验证效用，系统使用互斥的完整终局路径或可验证的失败前缀。上游动作变化时重建下游输入；D 局部优化则固定上游。混编按不同录音归约，复用同一训练入口。

[算法、实现与实卡验收](https://github.com/chaosxingxc-orion/omni/blob/main/docs/research/Research-Summary.md#算法创新) · [五种训练作用域](System-RL-Five-Task-Training)。
