# OSTEP File-lfs Homework Answers

## 1
问题：Run ./lfs.py -n 3, perhaps varying the seed (-s). Can you figure out which commands were run to generate the final file system contents? Can you tell which order those commands were issued? Finally, can you determine the liveness of each block in the final file system state? Use -o to show which commands were run, and -c to show the liveness of the final file system state. How much harder does the task become for you as you increase the number of commands issued (i.e., change -n 3 to -n 5)?

- Prediction / 预测：只依靠最终磁盘状态，不一定能唯一还原出原始命令和执行顺序；块活跃性可以根据当前文件引用判断。命令数量越多，可能的操作组合越多，人工逆向推导会明显更困难。

- Reasoning / 理由：LFS 是日志结构文件系统，虽然操作追加写入日志，但后续的覆盖、删除操作会让旧日志块变成垃圾。最终磁盘布局只保留最新结果，不同执行顺序有可能得到相同的最终状态，因此历史命令和顺序不一定能反推。块活跃性只看当前有没有被 inode 引用。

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

## 6
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 7
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 8
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：