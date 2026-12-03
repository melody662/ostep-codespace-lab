# OSTEP Threads-sema Homework Answers

## Q1
问题：The first problem is just to implement and test a solution to the fork/join problem, as described in the text. Even though this solution is described in the text, the act of typing it in on your own is worthwhile; even Bach would rewrite Vivaldi, allowing one soon-to-be master to learn from an existing one. See fork-join.c for details. Add the call sleep(1) to the child to ensure it is working.

- Prediction / 预测：补全信号量代码后，程序固定按顺序输出：parent: begin → child → parent: end。即使子线程有 sleep(1) 延迟，父线程也会阻塞等待子线程执行完成，不会提前打印 parent: end。

- Reasoning / 理由：使用初值为 0 的信号量实现线程版 fork/join。信号量初始为 0，父线程创建子线程后执行 sem_wait，进入阻塞；子线程打印、执行 sleep(1) 之后调用 sem_post，信号量加 1，唤醒阻塞的父线程，父线程才继续向后执行。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## Q2
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## Q3
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## Q4
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## Q5
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：