# OSTEP Threads-locks Homework Answers

## Q1
问题：Let’s examine a simple program, “loop.s”. First, just read and understand it. Then, run it with these arguments (./x86.py -t 1 -p loop.s -i 100 -R dx). This specifies a single thread, an interrupt every 100 instructions, and tracing of register %dx. What will %dx be during the run? Use the -c flag to check your answers; the answers, on the left, show the value of the register (or memory value) after the instruction on the right has run.

- Prediction / 预测：程序指令总数远小于 100 条，不会触发中断，连续执行。dx 初始值为 3，依次递减为 2、1、0；dx 等于 0 时 jgt 跳转条件不满足，循环结束，最终 dx=0。

- Reasoning / 理由：本次使用 threads-intro 目录下的 loop.s 汇编程序。运行参数代表只开启一个线程，模拟器每累计执行 100 条指令才会触发中断，同时跟踪 dx 寄存器的值。程序里 sub 指令会将 dx 的值减 1，test 指令只会修改判断用的标志位，不会改变 dx 本身的数值，jgt 指令只有在数值大于 0 的时候才跳回循环开头继续执行。整个程序执行需要的指令数量很少，达不到 100 条的中断触发条件，程序运行过程不会被中断打断。

- Verified result / 验证结果：
执行命令:python3 x86.py -t 1 -p loop.s -i 100 -R dx -c
运行模拟器得到的实际结果和之前的预测不一致，程序结束时 dx 寄存器的值为 - 1。

- Analysis / 分析：出现不一致的原因是当前加载的 loop.s 使用的是 jgte 指令（大于等于就跳转），而不是之前预想的 jgt 指令。当 dx 等于 0 时，仍然满足 jgte 的跳转条件，会继续进入循环执行自减，dx 变为 - 1 之后跳转条件才不成立，随后执行 halt 结束程序。本次中断间隔为 100 条指令，程序指令总量少，运行过程没有触发中断，线程连续执行。

## Q2
问题：Same code, different flags: (./x86.py -p loop.s -t 2 -i 100 -a dx=3,dx=3 -R dx) This specifies two threads, and initializes each %dx to 3. What values will %dx see? Run with -c to check. Does the presence of multiple threads affect your calculations? Is there a race in this code?

- Prediction / 预测：两个线程各自拥有独立的 dx 寄存器，互不干扰。每个线程的 dx 都会从 3 依次递减到 2、1、0、-1 之后停止。中断阈值是 100 条指令，线程全部指令总量不足 100，不会触发中断，两个线程依次连续跑完。多线程不会改变各自的计算过程，不存在数据竞争，因为 dx 是线程私有的寄存器，没有共享变量。

- Reasoning / 理由：寄存器属于每个线程独立的上下文，线程切换时会保存和恢复寄存器，两个线程的 dx 互相隔离，不会互相修改。loop.s 只操作自身线程的 dx 寄存器，没有读写任何共享内存，所以不存在多个线程同时修改同一个共享数据的情况，不会产生数据竞争。中断间隔设置为 100 条指令，程序指令总量很少，运行过程不会发生中断抢占。

- Verified result / 验证结果：
执行命令: python3 x86.py -p loop.s -t 2 -i 100 -a dx=3,dx=3 -R dx -c
运行结果和预测一致。线程 0 先完整执行完毕，dx 从 3 递减至 - 1 后 halt；之后切换到线程 1 独立运行，dx 同样从 3 递减至 - 1 后 halt。两个线程的 dx 变化相互独立，没有互相干扰。

- Analysis / 分析：寄存器 dx 属于线程私有资源，每个线程拥有独立的 dx 副本，线程切换时会保存和恢复寄存器上下文，一个线程修改 dx 不会影响另一个线程。本次中断频率设置为 100，单个线程执行完所有指令也不会触发中断，所以线程 0 连续跑完之后才切换到线程 1 执行。代码只操作私有寄存器，不存在共享内存变量，因此不存在数据竞争。多线程只是先后独立执行相同的循环逻辑，不会改变单个线程内部 dx 的递减规律。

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