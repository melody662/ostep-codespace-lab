# OSTEP File-afs Homework Answers

## 1
问题：Run a few simple cases to make sure you can predict what values will be read by clients. Vary the random seed flag (-s) and see if you can trace through and predict both intermediate values as well as the final values stored in the files. Also vary the number of files (-f), the number of clients (-C), and the read ratio (-r, from between 0 to 1) to make it a bit more challenging. You might also want to generate slightly longer traces to make for more interesting interactions, e.g., (-n 2 or higher).

- Prediction / 预测：
固定同一个随机种子 -s 时，随机序列是确定的，客户端的读写选择、读取的值、文件最终保存的值都可以预先推算。更换 -s，随机序列改变，读写行为和最终文件内容跟着变化。
-f：文件越多，客户端可选操作对象越多，交互情况更复杂；
-C：客户端数量越多，并发竞争更多；
-r：读比例接近 1 时，客户端大多执行读操作；接近 0 时大多执行写操作；
-n 增大，总操作次数变多，会出现更长、更多的并发交错轨迹。

- Reasoning / 理由：这个是文件读写并发模拟器。随机种子决定所有随机选择（选哪个文件、读还是写、写入什么值）。只要种子固定，随机数序列可复现，理论上可以一步步推演每一步中间状态和最终结果。 -r 控制读写概率：-r 0.8 代表 80% 概率读、20% 概率写。多客户端并发时，调度顺序会影响中间值，但固定种子 + 固定参数的前提下程序行为可复现。增大 -n 会产生更多操作，更容易观察竞争。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 2
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 4
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


## 5
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

