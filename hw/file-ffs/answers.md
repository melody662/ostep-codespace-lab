# OSTEP File-ffs Homework Answers

## 1
问题：Examine the file in largefile.py, and then run the simulator with flag -f and -L 4. The latter sets the large-file exception to 4 blocks. What will the resulting allocation look like? Run with -c to check.

- Prediction / 预测：当文件长度不超过 4 块时，使用普通直接块分配；超过 4 块之后，触发大文件例外，切换为间接块分配方式。前 4 个数据块直接存放在 inode 的直接指针里，后续块通过间接指针来定位。

- Reasoning / 理由：-L 设置阈值，用来区分 “小文件” 和 “大文件”。小于等于阈值的块放在 inode 的直接指针数组；超过阈值，模拟器启用间接块机制，用一个间接块保存更多数据块指针，节省 inode 内部直接指针的空间。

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