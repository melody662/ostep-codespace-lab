# OSTEP Threads-sema Homework Answers

## Q1
问题：First let’s make sure you understand how the programs generally work, and some of the key options. Study the code in vector-deadlock.c, as well as in main-common.c and related files. Now, run ./vector-deadlock -n 2 -l 1 -v, which instantiates two threads (-n 2), each of which does one vector add (-l 1), and does so in verbose mode (-v). Make sure you understand the output. How does the output change from run to run?

- Prediction / 预测：每次运行的最终计算结果是固定不变的；但是两个线程的打印顺序、线程交替执行的顺序不固定。操作系统的线程调度器每次选择线程的时机不一样，所以 verbose 打印的先后顺序每次运行都会不一样。

- Reasoning / 理由：两个线程是并发执行的，没有强制固定先后顺序。线程调度是非确定性的，调度器在不同时刻选择唤醒、运行哪一个线程是变化的。向量加法本身的计算逻辑不变，所以最终结果不变；但带 -v 的详细打印语句会跟着线程调度顺序输出，因此打印顺序每次不一样。

- Verified result / 验证结果：
编译命令：make
执行命令：./vector-deadlock -n 2 -l 1 -v
程序正常完成向量加法计算，多次重复执行该命令后，运算结果保持不变，但两条线程的详细打印顺序会发生变化，现象和预期一致。

- Analysis / 分析：向量加法的计算逻辑是确定的，因此最终结果不会改变。线程调度由操作系统调度器控制，属于非确定行为，每次分配 CPU 时间给线程的时机不同，所以 verbose 模式下线程打印日志的先后顺序每次运行可能不一样，这是并发程序的典型特征。

## Q2
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q3
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q4
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q5
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q6
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q7
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q8
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## Q9
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：

## 10
问题：
- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：

编译命令：
执行命令：

- Analysis / 分析：