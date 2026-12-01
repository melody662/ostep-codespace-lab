# OSTEP Threads-api Homework Answers

## Q1
问题：First build main-race.c. Examine the code so you can see the (hopefully obvious) data race in the code. Now run helgrind (by typing valgrind --tool=helgrind main-race) to see how it reports the race. Does it point to the right lines of code? What other information does it give to you?

- Prediction / 预测：  
实验前，基于代码 + 理论的预判
动作：编译（make），编译只是构建程序，还没跑 helgrind
内容：根据 main-race.c 源码，两个线程无同步保护并发修改同一个共享变量，存在数据竞争。预判 Helgrind 会输出Possible data race警告，精准定位到发生自增的代码行；同时输出冲突的两个线程、访问类型（读 / 写）、共享变量内存地址以及线程调用栈信息。

- Reasoning / 理由：main-race.c 创建两个线程，在没有互斥锁同步的情况下并发读写全局共享变量。变量自增不是原子操作，拆分为读、计算、写回三步，满足数据竞争判定条件：多线程无同步访问同一共享内存，并且至少一个是写操作。Helgrind 工具的作用就是检测这类无同步的并发内存访问冲突。

- Verified result / 验证结果：


- Analysis / 分析：

## Q2
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：

## Q3
问题：

- Prediction / 预测：  

- Reasoning / 理由：


- Verified result / 验证结果：。

- Analysis / 分析：

## Q4
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：

## Q5
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：


## Q6
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：


## Q7
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：

## Q8
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：

## Q9
问题：

- Prediction / 预测：  

- Reasoning / 理由：

- Verified result / 验证结果：。

- Analysis / 分析：