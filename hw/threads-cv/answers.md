# OSTEP Threads-cv Homework Answers

## Q1
问题：Our first question focuses on main-two-cvs-while.c (the working solution). First, study the code. Do you think you have an understanding of what should happen when you run the program?

- Prediction / 预测：该程序是有界缓冲区生产者‑消费者实现，使用一把互斥锁、两个条件变量 fill 与 empty。生产者线程获取锁之后，如果缓冲区已满 (num_full == max)，就在条件变量 empty 上等待；当缓冲区有空位，向缓冲区填入数据，发出 fill 信号唤醒消费者。消费者获取锁，如果缓冲区为空 (num_full == 0)，就在 fill 条件变量等待；读到数据后发出 empty 信号唤醒生产者。 等待条件使用 while 循环，用来抵御虚假唤醒。线程等待时会阻塞休眠，不会忙等待占用 CPU。互斥锁保护缓冲区、指针、num_full 等共享状态，不会出现数据竞争。生产者不断放入数据，消费者取出数据，程序可以正确完成生产消费流程。

- Reasoning / 理由：互斥锁保证对共享缓冲区与共享计数的访问互斥，防止并发修改产生数据竞争。 pthread_cond_wait 原子释放锁并阻塞线程；收到信号被唤醒后会重新获取锁。 采用 while 循环判断等待条件：因为存在虚假唤醒，线程被唤醒条件未必成立，需要再次检查条件。 分开两个条件变量：生产者等待空位 empty，消费者等待数据 fill；signal 只会唤醒对应类型线程，减少无效唤醒。线程阻塞等待而不是轮询，CPU 开销低。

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