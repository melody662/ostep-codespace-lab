# OSTEP File-lfs Homework Answers

## 1
问题：Run ./lfs.py -n 3, perhaps varying the seed (-s). Can you figure out which commands were run to generate the final file system contents? Can you tell which order those commands were issued? Finally, can you determine the liveness of each block in the final file system state? Use -o to show which commands were run, and -c to show the liveness of the final file system state. How much harder does the task become for you as you increase the number of commands issued (i.e., change -n 3 to -n 5)?

- Prediction / 预测：只依靠最终磁盘状态，不一定能唯一还原出原始命令和执行顺序；块活跃性可以根据当前文件引用判断。命令数量越多，可能的操作组合越多，人工逆向推导会明显更困难。

- Reasoning / 理由：LFS 是日志结构文件系统，虽然操作追加写入日志，但后续的覆盖、删除操作会让旧日志块变成垃圾。最终磁盘布局只保留最新结果，不同执行顺序有可能得到相同的最终状态，因此历史命令和顺序不一定能反推。块活跃性只看当前有没有被 inode 引用。

- Verified result / 验证结果：
执行命令1：python3 lfs.py -n 3 -s 10 -o
执行命令2：python3 lfs.py -n 3 -s 10 -c
执行命令3：python3 lfs.py -n 5 -s 10 -o
执行命令4：python3 lfs.py -n 5 -s 10 -c
使用固定种子 -s 10，分别执行 -n 3、-n 5 搭配 -o 和 -c 进行验证。对于 -n 3 的情况，依靠最终磁盘布局可以成功对应出三条操作命令，并且块活跃性的判断结果和 -c 输出一致；当增加到 -n 5 后，依然可以还原出全部五条命令，但是需要追踪更多目录、inode 以及引用计数变化，推理工作量明显变大。整体实验结果和预期一致。

- Analysis / 分析：LFS 追加写入新的日志块，旧的块不会被原地覆盖，所以在这个模拟器里，配合目录项、inode 引用计数、imap 块的变化，是可以反推出完整命令序列和先后顺序的。块活跃性由最新检查点里的引用关系决定，被引用标记为 live，没有引用则不是活跃块。随着  -n  从 3 增加到 5，操作变多，产生的日志链更长，中间状态更多，人工比对、逆向推导的难度随之上升。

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