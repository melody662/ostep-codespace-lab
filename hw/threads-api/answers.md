# OSTEP Threads-api Homework Answers

## Q1
问题：First build main-race.c. Examine the code so you can see the (hopefully obvious) data race in the code. Now run helgrind (by typing valgrind --tool=helgrind main-race) to see how it reports the race. Does it point to the right lines of code? What other information does it give to you?

- Prediction / 预测：  
实验前，基于代码 + 理论的预判
动作：编译（make），编译只是构建程序，还没跑 helgrind
内容：根据 main-race.c 源码，两个线程无同步保护并发修改同一个共享变量，存在数据竞争。预判 Helgrind 会输出Possible data race警告，精准定位到发生自增的代码行；同时输出冲突的两个线程、访问类型（读 / 写）、共享变量内存地址以及线程调用栈信息。

- Reasoning / 理由：main-race.c 创建两个线程，在没有互斥锁同步的情况下并发读写全局共享变量。变量自增不是原子操作，拆分为读、计算、写回三步，满足数据竞争判定条件：多线程无同步访问同一共享内存，并且至少一个是写操作。Helgrind 工具的作用就是检测这类无同步的并发内存访问冲突。

- Verified result / 验证结果：
执行命令1：./main-race
执行命令2：valgrind --tool=helgrind ./main-race
==7845== Helgrind, a thread error detector
==7845== Copyright (C) 2007-2017, and GNU GPL'd, by OpenWorks LLP et al.
==7845== Using Valgrind-3.22.0 and LibVEX; rerun with -h for copyright info
==7845== Command: ./main-race
==7845== 
==7845== ---Thread-Announcement------------------------------------------
==7845== 
==7845== Thread #1 is the program's root thread
==7845== 
==7845== ---Thread-Announcement------------------------------------------
==7845== 
==7845== Thread #2 was created
==7845==    at 0x4991C73: clone (clone.S:76)
==7845==    by 0x4991DF2: __clone_internal_fallback (clone-internal.c:64)
==7845==    by 0x4991DF2: __clone_internal (clone-internal.c:109)
==7845==    by 0x490460F: create_thread (pthread_create.c:297)
==7845==    by 0x4905264: pthread_create@@GLIBC_2.34 (pthread_create.c:836)
==7845==    by 0x4854975: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==7845==    by 0x109209: main (main-race.c:14)
==7845== 
==7845== ----------------------------------------------------------------
==7845== 
==7845== Possible data race during read of size 4 at 0x10C014 by thread #1
==7845== Locks held: none
==7845==    at 0x109236: main (main-race.c:15)
==7845== 
==7845== This conflicts with a previous write of size 4 by thread #2
==7845== Locks held: none
==7845==    at 0x1091BE: worker (main-race.c:8)
==7845==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==7845==    by 0x4904B63: start_thread (pthread_create.c:447)
==7845==    by 0x4991C83: clone (clone.S:100)
==7845==  Address 0x10c014 is 0 bytes inside data symbol "balance"
==7845== 
==7845== ----------------------------------------------------------------
==7845== 
==7845== Possible data race during write of size 4 at 0x10C014 by thread #1
==7845== Locks held: none
==7845==    at 0x10923F: main (main-race.c:15)
==7845== 
==7845== This conflicts with a previous write of size 4 by thread #2
==7845== Locks held: none
==7845==    at 0x1091BE: worker (main-race.c:8)
==7845==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==7845==    by 0x4904B63: start_thread (pthread_create.c:447)
==7845==    by 0x4991C83: clone (clone.S:100)
==7845==  Address 0x10c014 is 0 bytes inside data symbol "balance"
==7845== 
==7845== 
==7845== Use --history-level=approx or =none to gain increased speed, at
==7845== the cost of reduced accuracy of conflicting-access information
==7845== For lists of detected and suppressed errors, rerun with: -s
==7845== ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 0 from 0)

Helgrind 成功检测到两处数据竞争，准确定位到 main-race.c 的第 8 行和第 15 行，冲突变量为  balance ；报告中指明发生冲突的线程编号、访问类型（读 / 写）、变量内存地址，并且显示两个线程在访问时都没有持有锁，实验现象和之前的预测保持一致。

- Analysis / 分析：Helgrind 精准定位到了数据竞争对应的源代码行，和代码里无保护并发访问共享变量 balance 的位置匹配。输出信息包含冲突线程、读写操作类型、共享变量地址、调用栈，帮助定位并发冲突。该结果说明，在没有同步锁保护的前提下，多线程同时读写同一个共享变量会触发数据竞争；同时 Helgrind 仅负责发现数据竞争，不会自动修复并发问题。

## Q2
问题：What happens when you remove one of the offending lines of code? Now add a lock around one of the updates to the shared variable, and then around both. What does helgrind report in each of these cases?

- Prediction / 预测：  
场景 1：删除其中一处引发竞争的代码行
删除 main 函数中的 balance 自增语句之后，整个程序只有 worker 线程会读写共享全局变量 balance，不存在两个线程同时访问 balance 的情况。数据竞争的必要条件（多线程并发访问同一个共享变量，且至少一个是写操作）不满足，因此预测 Helgrind 不会输出 Possible data race 的数据竞争警告。
执行编译命令：make

场景 2：恢复原始两行 balance++，仅给 worker 内的共享变量更新加锁
虽然 worker 线程内的 balance 自增操作被互斥锁保护，但是 main 函数中的 balance++ 没有任何同步保护。主线程和 worker 线程仍然可以并发访问共享变量 balance，并且存在写操作，因此预测 Helgrind 会检测到数据竞争，输出 Possible data race 警告。
执行编译命令：make

场景 3：两处 balance++ 都加上同一把互斥锁
worker 线程和 main 线程中对 balance 的自增操作，都由同一把互斥锁保护。同一时刻只会有一个线程进入临界区修改 balance，不存在无同步的并发访问，不满足数据竞争的判定条件，预测 Helgrind 不会检测到数据竞争错误。
执行编译命令：make

- Reasoning / 理由：
场景 1：删除其中一处引发竞争的代码行    
数据竞争的判定需要同时满足 4 个条件：1）多个线程；2）访问同一个共享内存变量；3）没有同步互斥机制；4）至少一个访问是写操作。本场景删掉主线程的写操作之后，只有 worker 线程会修改 balance，主线程不再修改该变量，不存在并发写，竞争的根源消失，所以不会触发 Helgrind 的竞争告警。

场景 2：恢复原始两行 balance++，仅给 worker 内的共享变量更新加锁
互斥锁的作用是保证同一时刻只有一个线程进入临界区，但是锁只包裹了 worker 里面的访问点。主线程可以绕过锁，直接修改 balance。两个线程依然存在无同步的并发访问，且都包含写操作，满足数据竞争全部判定条件，竞争依然存在。

场景 3：两处 balance++ 都加上同一把互斥锁
互斥锁可以保证临界区代码的原子访问，两个线程修改 balance 前都需要先获取这同一把锁，锁会强制串行化两处对 balance 的写操作，不会出现两个线程同时访问该共享变量的情况，因此数据竞争会被消除。


- Verified result / 验证结果：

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