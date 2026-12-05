# OSTEP File-integrity Homework Answers

## 1
问题：

- Prediction / 预测：校验和初始值为 0；依次读取文件每一个字节，不断和校验和做异或运算；全部字节读完后输出最终结果。空文件校验和为 0；文件内容发生改变，校验和一般会跟着改变。


- Reasoning / 理由：异或校验的逻辑就是从 0 开始，逐个字节累积异或。 unsigned char 正好是 8 位，满足题目单字节要求。程序接收一个文件名参数，以二进制方式打开文件，循环读取字节直到文件末尾，最后输出校验值。通过多个测试文件对比手动计算结果，验证正确性。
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
