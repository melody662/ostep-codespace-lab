# OSTEP File-journaling Homework Answers

## 1
问题：First, run fsck.py -D; this flag turns off any corruption, and thus you can use it to generate a random file system, and see if you can determine which files and directories are in there. So, go ahead and do that! Use the -p flag to see if you were right. Try this for a few different randomly-generated file systems by setting the seed (-s) to different values, like 1, 2, and 3.

- Prediction / 预测：-D 代表无损坏，文件系统元数据全部合法。根据打印出来的 inode、目录条目、数据块信息，能够推理出目录树和所有文件名；再加上 -p 可以打印标准答案，用来核对自己的推断。更换不同 -s 种子，会生成完全不一样的目录与文件结构。

- Reasoning / 理由：fsck 的作用是检查文件系统一致性。-D 关闭故障，不会出现非法指针、重复引用、未标记等错误。我们依靠 inode 表、目录块里的记录反向推导目录层次。-s 是随机种子，种子改变，随机生成的文件系统布局就改变；-p 是用来输出正确目录树，作为参考答案。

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