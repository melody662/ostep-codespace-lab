# OSTEP Threads-locks Homework Answers

## Q1
问题：Examine flag.s. This code “implements” locking with a single memory flag. Can you understand the assembly?

- Prediction / 预测：这段汇编代码想要实现自旋锁。约定 flag=0 代表锁空闲，flag=1 代表锁被占用；线程轮询 flag，发现空闲就抢占锁，进入临界区修改共享变量 count，临界区结束后释放锁。但检查锁和抢占锁不是原子操作，多线程并发时会产生竞争漏洞，无法保证互斥，count 最终结果会出错。

- Reasoning / 理由：互斥锁要求 “判断锁是否空闲” 和 “占有锁” 这两个动作不能被线程切换打断，必须一次性完成。该方案使用两条独立的访存指令分开完成判断和抢占，中间存在调度间隙，线程切换会让多个线程同时看到锁空闲，从而同时进入临界区。

- Verified result / 验证结果：
执行命令: python3 x86.py -p flag.s -t 2 -a bx=10 -i 3 -M flag,count -R ax,bx -c  
两个线程各循环 10 次，理论上 count 预期值应当为 20；从运行轨迹可见线程切换发生在检查 flag 和抢占 flag 两条指令之间，触发了数据竞争，最终 count 结果为 13，小于理论最大值 20，出现了共享变量丢失更新的现象，和之前的预测一致。

- Analysis / 分析：从执行轨迹可以观察到竞争窗口：线程读取 flag 判断为 0 之后，还没来得及把 flag 置 1，就发生中断、切换到另一个线程。第二个线程同样读到 flag 等于 0，也进入临界区，两个线程先后读取同一个 count 值、各自加 1 再写回，导致一次递增操作被覆盖，计数丢失。
该锁的实现将 “判断 flag” 和 “修改 flag” 拆成两条独立访存指令，不是原子操作，因此无法实现互斥。想要正确实现自旋锁，必须使用硬件提供的原子指令（如 test-and-set、swap），把检查和抢占锁合并为一条不可被打断的指令，消除竞争窗口。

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