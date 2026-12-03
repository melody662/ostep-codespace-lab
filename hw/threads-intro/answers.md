# OSTEP Threads-intro Homework Answers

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
问题：Run this: ./x86.py -p loop.s -t 2 -i 3 -r -R dx -a dx=3,dx=3 This makes the interrupt interval small/random; use different seeds (-s) to see different interleavings. Does the interrupt frequency change anything?

- Prediction / 预测：两个线程各自拥有独立的 dx 寄存器，不受对方影响。虽然中断间隔变小、开启随机中断，线程会频繁交替穿插执行，但每个线程内部 dx 的变化规律不变，依旧从 3 递减到 - 1 结束。中断频率只会改变两个线程指令的交错顺序，不会改变每个线程最终 dx 的值，代码不存在数据竞争。

- Reasoning / 理由：dx 是线程私有的寄存器，线程切换时会自动保存和恢复寄存器上下文，两个线程的 dx 相互隔离。-i 3 代表每 3 条指令就可能触发中断，-r 代表开启随机中断，这两个参数只会改变线程什么时候发生切换、指令如何交错运行。程序只操作私有寄存器，没有共享内存变量，无论线程怎么交替执行，都不会互相干扰对方的计算结果。更换不同随机种子只会产生不一样的交错调度序列，不会改变每个线程最终 dx 的结果。

- Verified result / 验证结果：
执行命令: python3 x86.py -p loop.s -t 2 -i 3 -r -R dx -a dx=3,dx=3 -c
运行结果和预测一致。两个线程在随机中断的作用下频繁交替交错执行指令，调度穿插顺序复杂多变，但线程 0 和线程 1 各自的 dx 最终都递减到 - 1 后停止，两个线程的计算过程互相独立，不会互相干扰。

- Analysis / 分析：开启随机中断并且调小中断频率后，线程会在执行少量指令后就发生上下文切换，指令交错的顺序相比之前固定低频中断的版本变得更加多样。dx 是线程私有寄存器，每次切换时寄存器上下文都会被保存和恢复，线程之间的 dx 互不影响。虽然中断频率改变、切换时机随机，只会改变线程指令穿插的顺序，不会改变每个线程内部 dx 的递减逻辑和最终结果。这段代码没有共享内存变量，不存在数据竞争，因此中断频率不会影响最终的计算结果。

## Q4
问题：Now, a different program, looping-race-nolock.s, which accesses a shared variable located at address 2000; we’ll call this variable value. Run it with a single thread to confirm your understanding: ./x86.py -p looping-race-nolock.s -t 1 -M 2000 What is value (i.e., at memory address 2000) throughout the run? Use -c to check.

- Prediction / 预测：单线程运行该程序，没有线程切换、没有竞争。程序会循环读取共享变量 value，自增，再写回内存。地址 2000 的 value 会从初始值，按照循环次数依次稳定递增，最终结果等于初始值加上循环次数。单线程下不存在数据竞争，每一次自增都可以完整执行，不会出现丢失更新的情况。

- Reasoning / 理由：只有一个线程执行，不存在上下文切换打断 “读 - 改 - 写” 这个操作序列。线程可以完整走完一次读取变量、加法修改、写回内存的全过程，不会有其他线程同时修改这块共享内存，所以变量可以稳定、正确地累加。-M 2000 用来监控地址 2000 的内存数值变化。

- Verified result / 验证结果：
执行命令: python3 x86.py -p looping-race-nolock.s -t 1 -M 2000 -c
运行结果和预测一致。单线程执行时，内存地址 2000 的共享变量 value 从初始值 0 开始，完整完成读、加 1、写回的操作，最终 value 变为 1，整个过程没有数值丢失。

- Analysis / 分析：单线程运行时，不存在其他线程并发访问共享内存。“读 - 修改 - 写” 这一串指令可以完整执行，不会被别的线程打断。虽然程序没有加锁保护共享变量，但只有一个线程访问，不存在数据竞争，变量能够正常累加。本次 bx 初始值为 1，只执行一轮自增，所以 2000 地址的值最终由 0 变成 1。

## Q5
问题：Run with multiple iterations/threads: ./x86.py -p looping-race-nolock.s -t 2 -a bx=3 -M 2000 Why does each thread loop three times? What is final value of value?

- Prediction / 预测：参数-a bx=3代表每个线程的 bx 寄存器初始值为 3。循环逻辑是每次循环 bx 减 1，当 bx>0 时继续循环，因此每个线程一共会执行 3 次自增循环。 如果没有中断、线程顺序完整跑完，两个线程各加 3 次，理论上最终 value=6；但因为没有锁保护共享变量，一旦中途发生中断切换线程，“读 - 改 - 写” 序列被打断，会出现丢失更新，最终结果可能小于 6。

- Reasoning / 理由：bx 是线程私有寄存器，-a bx=3把两个线程的 bx 都初始化为 3。循环内部每次执行sub $1, %bx，jgt .top判断大于 0 就回到循环开头，bx=3、2、1 时都满足条件，一共执行 3 轮循环，bx 变为 0 后退出循环。 程序对地址 2000 的共享变量 value 的更新分为三步：读入 ax、ax 加 1、写回内存。这三步不是原子操作。如果在三步中间发生线程切换，就会产生数据竞争，发生更新丢失，最终结果不一定等于 6。-M 2000用来监控这个共享内存变量。

- Verified result / 验证结果：
执行命令: python3 x86.py -p looping-race-nolock.s -t 2 -a bx=3 -M 2000 -c
运行结果和预测一致。每个线程的 bx 初始值为 3，各自完成 3 轮循环自增；本次调度下线程 0 完整执行完 3 次自增后才切换到线程 1 执行，没有在 “读 - 改 - 写” 中间发生抢占，共享变量没有出现更新丢失，最终地址 2000 的 value 值为 6。

- Analysis / 分析：bx 寄存器是每个线程私有的，初始值设置为 3，循环每次将 bx 减 1，bx 大于 0 时继续循环，所以每个线程都会执行 3 次自增。本次中断频率 50，线程 0 一口气跑完全部三轮循环之后才发生切换，两个线程的读、加、写序列没有交错重叠，因此得到了理论上的最大值 6。但该代码没有锁保护，自增操作的读 - 改 - 写不是原子操作；如果中断发生在线程读取 value 之后、写回之前，就会发生数据竞争，造成计数丢失，最终结果小于 6。本次只是刚好没有触发竞争的特殊调度，不代表代码是安全正确的。

## Q6
问题：Run with random interrupt intervals: ./x86.py -p looping-race-nolock.s -t 2 -M 2000 -i 4 -r -s 0 with different seeds (-s 1, -s 2, etc.) Can you tell by looking at the thread interleaving what the final value of value will be? Does the timing of the interrupt matter? Where can it safely occur? Where not? In other words, where is the critical section exactly?

- Prediction / 预测：可以通过观察线程指令交错顺序判断共享变量最终值。中断的发生时机非常关键。 中断发生在读 - 改 - 写序列之前、或者整条读 - 改 - 写全部执行完成之后，属于安全位置，不会引发数据竞争； 中断发生在读共享变量之后、写回内存之前，属于不安全位置，会造成更新丢失。 临界区就是三条指令：mov 2000, %ax、add $1, %ax、mov %ax, 2000。 不同随机种子会生成不同的线程交错，最终 value 结果不同，有可能等于 6，也有可能小于 6。

- Reasoning / 理由：
参数 -r 开启随机中断， -i 4  代表最多 4 条指令就可能触发中断， -s  用来指定随机种子，控制调度序列。
共享变量自增拆分为三步独立指令，不是原子操作：
1. 把内存 2000 的值读到寄存器 ax
2. ax 寄存器加 1
3. 把 ax 的值写回内存 2000
如果线程在第 1 步完成、第 3 步还没执行的时候被中断切换，另一个线程读到旧值，后续写回会覆盖本次修改，产生丢失更新。
只有这三条操作共享变量的指令，是需要互斥保护的临界区。

- Verified result / 验证结果：
执行命令1: python3 x86.py -p looping-race-nolock.s -t 2 -M 2000 -i 4 -r -s 0 -c 
运行结果和预测一致。观察本次线程交错轨迹可以判断最终共享变量 value 的值为 2；本次中断没有插入在读 - 改 - 写三条指令中间，中断发生在临界区之外，没有触发数据竞争，没有发生更新丢失。

执行命令2: python3 x86.py -p looping-race-nolock.s -t 2 -M 2000 -i 4 -r -s 1 -c 
运行结果和预测一致。本次线程交错中，中断发生在读共享变量之后、写回内存之前的临界区内部，产生了数据竞争，出现更新丢失，最终共享变量 value 的值为 1。

执行命令3: python3 x86.py -p looping-race-nolock.s -t 2 -M 2000 -i 4 -r -s 2 -c 
运行结果和预测一致。本次中断发生在临界区执行完毕之后，属于安全位置，没有发生数据竞争与更新丢失，最终共享变量 value 的值为 2。

- Analysis / 分析：
执行命令1: 
本次随机种子 0 产生的调度里，中断都发生在临界区（mov 2000, % ax、add $1, % ax、mov % ax, 2000）执行完成之后，属于安全的中断位置，不会破坏共享变量。
临界区就是这三条对共享变量 value 进行读、修改、写回的指令序列。如果中断发生在 mov 2000, % ax 之后、mov % ax, 2000 之前，就会进入不安全的位置，引发数据竞争，造成计数丢失。使用不同随机种子，会产生不一样的线程交错，中断时机不同，最终 value 的结果也会发生变化。

执行命令2: 
种子 1 对应的调度序列里，线程 0 刚完成读取共享变量，还没有执行加 1 和写回操作时就触发中断、切换到线程 1。两个线程读取到同一个旧值，后续各自计算、写回内存，后一次写回覆盖了前一次的修改，发生计数丢失。 这个位置就是不安全的中断点，刚好落在临界区 mov 2000, %ax、add $1, %ax、mov %ax, 2000 的中间。对比种子 0 的运行结果可以看出，随机中断的时机直接决定最终结果，中断落在临界区内会引发竞争，落在临界区外部则是安全的。

执行命令3: 
种子 2 的调度序列中，线程 0 完整走完一次读 - 改 - 写临界区之后才触发中断切换到线程 1，线程 1 同样完整执行一次临界区操作。中断没有插入在三条临界指令中间，不会出现两个线程读取同一个旧值的情况。 结合种子 0、种子 1、种子 2 三组结果对比：随机种子改变中断时机，结果随之变化；中断落在临界区内部会造成计数丢失，中断落在临界区外部则不会出错，临界区就是mov 2000, %ax、add $1, %ax、mov %ax, 2000这三条指令。

综合种子 0、种子 1、种子 2 三组实验结果：
1. 观察线程交错指令序列可以预判共享变量 value 的最终值；
2. 中断发生的时机非常关键，直接影响运行结果；
3. 安全中断位置：中断发生在读 - 改 - 写临界区全部执行完成之后，或者临界区开始之前；
4. 不安全中断位置：中断发生在读取共享变量之后、写回内存之前；
5. 临界区就是 mov 2000, %ax、add $1, %ax 、 mov %ax, 2000  这三条对共享变量 value 执行读、修改、写回的指令序列。
该代码缺少互斥保护，随机调度下结果不稳定，存在数据竞争、更新丢失的问题。

## Q7
问题：Now examine fixed interrupt intervals: ./x86.py -p looping-race-nolock.s -a bx=1 -t 2 -M 2000 -i 1 What will the final value of the shared variable value be? What about when you change -i 2, -i 3, etc.? For which interrupt intervals does the program give the “correct” answer?

- Prediction / 预测：
-a bx=1 代表每个线程只执行一轮自增，理论正确结果是 value = 2。
-i 1：每 1 条指令就触发中断，很容易打断读 - 改 - 写序列，大概率发生数据竞争，最终 value=1；
-i 2：每 2 条指令触发中断，同样有可能卡在临界区中间，容易竞争丢失；
-i 3：临界区刚好是 3 条指令，中断时机有可能落在临界区末尾；

- Reasoning / 理由：
bx 初始值为 1，每个线程只执行一次自增操作。临界区是连续 3 条指令：mov 2000,%ax、add $1,%ax、mov %ax,2000。 如果中断间隔小于 3，中断很容易插入到这三条指令中间，线程切换后两个线程读到同一个旧值，发生更新丢失； 如果中断间隔 ≥ 4，三条临界指令可以一口气全部执行完毕之后才触发中断，临界区不会被打断，两个线程各自完成自增，得到正确结果 2。 -M 2000 用来监控地址 2000 的共享变量。

- Verified result / 验证结果：
执行命令1: 

执行命令2: 

执行命令3: 

执行命令4: 

- Analysis / 分析：
执行命令1: 

执行命令2: 

执行命令3: 

执行命令4: 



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