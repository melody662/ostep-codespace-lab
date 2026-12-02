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