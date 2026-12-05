# OSTEP File-implementation Homework Answers

## 1
问题：Run the simulator with some different random seeds (say 17, 18, 19, 20), and see if you can figure out which operations must have taken place between each state change.

- Prediction / 预测：更换随机种子会生成不同的随机操作序列。每一次状态变化，对应一条特定的磁盘操作（读或者写）；通过对比状态前后的差异，可以反推出触发这个状态变化的是哪一条操作。不同种子会产生不同的操作顺序和状态流转。


- Reasoning / 理由：随机种子控制模拟器随机数生成，决定生成操作的顺序、位置。每次执行一条 I/O 操作，磁盘的状态就会更新。观察状态变化前后的差异，能够反向定位是哪一个操作造成了这个状态改变。

- Verified result / 验证结果：

执行命令1：

- Analysis / 分析：

## 2
问题：

- Prediction / 预测：


- Reasoning / 理由：

- Verified result / 验证结果：

执行命令1：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：


- Reasoning / 理由：

- Verified result / 验证结果：

执行命令1：

- Analysis / 分析：

## 4
问题：

- Prediction / 预测：


- Reasoning / 理由：

- Verified result / 验证结果：

执行命令1：

- Analysis / 分析：