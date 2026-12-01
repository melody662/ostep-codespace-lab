# OSTEP Threads-locks Homework Answers

## Q1
问题：Examine flag.s. This code “implements” locking with a single memory flag. Can you understand the assembly?

- Prediction / 预测：这段汇编代码想要实现自旋锁。约定 flag=0 代表锁空闲，flag=1 代表锁被占用；线程轮询 flag，发现空闲就抢占锁，进入临界区修改共享变量 count，临界区结束后释放锁。但检查锁和抢占锁不是原子操作，多线程并发时会产生竞争漏洞，无法保证互斥，count 最终结果会出错。

- Reasoning / 理由：互斥锁要求 “判断锁是否空闲” 和 “占有锁” 这两个动作不能被线程切换打断，必须一次性完成。该方案使用两条独立的访存指令分开完成判断和抢占，中间存在调度间隙，线程切换会让多个线程同时看到锁空闲，从而同时进入临界区。

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q2
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q3
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q4
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q5
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q6
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q7
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q8
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q9
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：

## Q10
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：