# OSTEP Threads-cv Homework Answers

## Q1
问题：Our first question focuses on main-two-cvs-while.c (the working solution). First, study the code. Do you think you have an understanding of what should happen when you run the program?

- Prediction / 预测：该程序是有界缓冲区生产者‑消费者实现，使用一把互斥锁、两个条件变量 fill 与 empty。生产者线程获取锁之后，如果缓冲区已满 (num_full == max)，就在条件变量 empty 上等待；当缓冲区有空位，向缓冲区填入数据，发出 fill 信号唤醒消费者。消费者获取锁，如果缓冲区为空 (num_full == 0)，就在 fill 条件变量等待；读到数据后发出 empty 信号唤醒生产者。 等待条件使用 while 循环，用来抵御虚假唤醒。线程等待时会阻塞休眠，不会忙等待占用 CPU。互斥锁保护缓冲区、指针、num_full 等共享状态，不会出现数据竞争。生产者不断放入数据，消费者取出数据，程序可以正确完成生产消费流程。

- Reasoning / 理由：互斥锁保证对共享缓冲区与共享计数的访问互斥，防止并发修改产生数据竞争。 pthread_cond_wait 原子释放锁并阻塞线程；收到信号被唤醒后会重新获取锁。 采用 while 循环判断等待条件：因为存在虚假唤醒，线程被唤醒条件未必成立，需要再次检查条件。 分开两个条件变量：生产者等待空位 empty，消费者等待数据 fill；signal 只会唤醒对应类型线程，减少无效唤醒。线程阻塞等待而不是轮询，CPU 开销低。

- Verified result / 验证结果：
编译命令：gcc main-two-cvs-while.c -o main-two-cvs-while -pthread 
执行命令：./main-two-cvs-while 
程序正常执行完成，生产者向有界缓冲区写入数据，消费者取出数据；缓冲区满时生产者阻塞等待空位，缓冲区为空时消费者阻塞等待数据，没有出现非法读写缓冲区的错误。使用 helgrind 工具做线程错误检测，检测报告显示不存在数据竞争相关错误，运行现象与预测保持一致。

- Analysis / 分析：
该程序是基于互斥锁与两个条件变量实现的有界缓冲区生产者‑消费者程序。互斥锁对缓冲区、填充指针、取用指针、num_full等全部共享状态做保护，保证临界区访问互斥，因此 helgrind 没有检测到竞争错误。
生产者在缓冲区满时，在empty条件变量上执行Cond_wait阻塞休眠；获取空位后填充数据，发送信号唤醒等待数据的消费者。消费者在缓冲区为空时，在fill条件变量上阻塞；取出数据之后发送信号唤醒等待空位的生产者。两处等待都使用while循环判断条件，用来抵御条件变量的虚假唤醒，保证被唤醒之后条件确实满足才继续执行。
Cond_wait会原子释放互斥锁再阻塞线程，其他线程可以进入临界区修改共享状态；线程被唤醒后会重新获取锁再继续执行。线程等待事件时处于阻塞状态，不会像自旋忙等待那样持续消耗 CPU。两个条件变量分工使用，实现定向唤醒，减少无效的信号通知，提升同步效率。helgrind 的 0 错误结果也印证：这套同步逻辑可以正确保护共享内存，不会产生数据竞争。

## Q2
问题：Run with one producer and one consumer, and have the producer produce a few values. Start with a buffer (size 1), and then increase it. How does the behavior of the code change with larger buffers? (or does it?) What would you predict num_full to be with different buffer sizes (e.g., -m 10) and different numbers of produced items (e.g., -l 100), when you change the consumer sleep string from default (no sleep) to -C 0,0,0,0,0,0,1?

- Prediction / 预测：
- num_full代表缓冲区中现存数据的数量，它的取值范围被限制在  0 ≤ num_full ≤ 缓冲区大小‑m。
在消费者默认不睡眠、消费速度很快的情况下，生产者生产出的数据会被消费者迅速取走，缓冲区很难堆积数据，num_full大多处于比较低的数值。
当缓冲区尺寸增大，可以缓存更多尚未被消费的数据，能够容忍生产者和消费者短暂的速度差异，减少生产者阻塞等待的次数。缓冲区尺寸为 1 时，生产者每生产一条数据缓冲区就满，生产和消费高度耦合，生产者会频繁阻塞。

当使用参数  -C 0,0,0,0,0,0,1 配置消费者睡眠行为：该序列一共 7 个元素，前 6 次消费后不休眠，第 7 次消费后休眠 1 秒，序列循环往复。消费者休眠期间不会取出数据，生产者可以持续向缓冲区填充，直到 num_full 达到缓冲区的最大容量，此时生产者会在 empty 条件变量上阻塞等待。
如果总生产数量小于缓冲区容量，消费者休眠期间生产者可以把全部数据放入缓冲区；若生产总数大于缓冲区容量，生产者会多次因为缓冲区满而阻塞， num_full 最高等于缓冲区设置的大小。

- Reasoning / 理由：
缓冲区大小 ‑m 是有界缓冲的存储上限， num_full不可能超过该上限。
 ‑l 参数控制单个生产者生产数据总条数。
 ‑C 是消费者睡眠序列，0 代表消费完成后不睡眠，1 代表消费完成后 sleep(1) 休眠 1 秒；消费动作会循环读取该序列配置。
生产者逻辑：当 num_full == max （缓冲区满），在条件变量 empty 上等待，缓冲区出现空位才会被唤醒继续填充数据。
消费者逻辑：当 num_full == 0 （缓冲区空），在条件变量 fill 上等待；取出一条数据后，发送信号唤醒生产者。
缓冲区越大，越可以抹平生产、消费短暂的速度差；消费者休眠会人为降低消费速度，造成缓冲区数据堆积，推高 num_full ，触发生产者阻塞。

- Verified result / 验证结果：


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