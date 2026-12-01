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
场景 1：删除其中一处引发竞争的代码行
执行命令：valgrind --tool=helgrind ./main-race
==29342== Helgrind, a thread error detector
==29342== Copyright (C) 2007-2017, and GNU GPL'd, by OpenWorks LLP et al.
==29342== Using Valgrind-3.22.0 and LibVEX; rerun with -h for copyright info
==29342== Command: ./main-race
==29342== 
==29342== 
==29342== Use --history-level=approx or =none to gain increased speed, at
==29342== the cost of reduced accuracy of conflicting-access information
==29342== For lists of detected and suppressed errors, rerun with: -s
==29342== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
Helgrind 检测结束后，一共检测出 0 个错误，没有出现Possible data race数据竞争警告，实验现象和之前的预测保持一致。
- Analysis / 分析：删除 main 函数中的 balance 自增代码后，只有 worker 线程会对共享变量 balance 执行写操作，不存在多个线程并发访问该共享变量的情况，不满足数据竞争的形成条件，因此 Helgrind 没有检测到竞争错误。该方式是通过移除并发写点来规避竞争，而不是依靠互斥锁同步；这种手段实用性有限，实际并发场景通常需要多个线程操作共享数据，不能依靠删减业务代码消除竞争，也验证了数据竞争的前提是多线程同时访问同一共享变量且至少一处是写操作。

场景 2：恢复原始两行 balance++，仅给 worker 内的共享变量更新加锁
执行命令：valgrind --tool=helgrind ./main-race
==33880== Helgrind, a thread error detector
==33880== Copyright (C) 2007-2017, and GNU GPL'd, by OpenWorks LLP et al.
==33880== Using Valgrind-3.22.0 and LibVEX; rerun with -h for copyright info
==33880== Command: ./main-race
==33880== 
==33880== ---Thread-Announcement------------------------------------------
==33880== 
==33880== Thread #1 is the program's root thread
==33880== 
==33880== ---Thread-Announcement------------------------------------------
==33880== 
==33880== Thread #2 was created
==33880==    at 0x4991C73: clone (clone.S:76)
==33880==    by 0x4991DF2: __clone_internal_fallback (clone-internal.c:64)
==33880==    by 0x4991DF2: __clone_internal (clone-internal.c:109)
==33880==    by 0x490460F: create_thread (pthread_create.c:297)
==33880==    by 0x4905264: pthread_create@@GLIBC_2.34 (pthread_create.c:836)
==33880==    by 0x4854975: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x10926B: main (main-race.c:18)
==33880== 
==33880== ----------------------------------------------------------------
==33880== 
==33880==  Lock at 0x10C040 was first observed
==33880==    at 0x48512DC: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x109207: worker (main-race.c:10)
==33880==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x4904B63: start_thread (pthread_create.c:447)
==33880==    by 0x4991C83: clone (clone.S:100)
==33880==  Address 0x10c040 is 0 bytes inside data symbol "lock"
==33880== 
==33880== Possible data race during read of size 4 at 0x10C068 by thread #1
==33880== Locks held: none
==33880==    at 0x109298: main (main-race.c:19)
==33880== 
==33880== This conflicts with a previous write of size 4 by thread #2
==33880== Locks held: 1, at address 0x10C040
==33880==    at 0x109211: worker (main-race.c:11)
==33880==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x4904B63: start_thread (pthread_create.c:447)
==33880==    by 0x4991C83: clone (clone.S:100)
==33880==  Address 0x10c068 is 0 bytes inside data symbol "balance"
==33880== 
==33880== ----------------------------------------------------------------
==33880== 
==33880==  Lock at 0x10C040 was first observed
==33880==    at 0x48512DC: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x109207: worker (main-race.c:10)
==33880==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x4904B63: start_thread (pthread_create.c:447)
==33880==    by 0x4991C83: clone (clone.S:100)
==33880==  Address 0x10c040 is 0 bytes inside data symbol "lock"
==33880== 
==33880== Possible data race during write of size 4 at 0x10C068 by thread #1
==33880== Locks held: none
==33880==    at 0x1092A1: main (main-race.c:19)
==33880== 
==33880== This conflicts with a previous write of size 4 by thread #2
==33880== Locks held: 1, at address 0x10C040
==33880==    at 0x109211: worker (main-race.c:11)
==33880==    by 0x4854B7A: ??? (in /usr/libexec/valgrind/vgpreload_helgrind-amd64-linux.so)
==33880==    by 0x4904B63: start_thread (pthread_create.c:447)
==33880==    by 0x4991C83: clone (clone.S:100)
==33880==  Address 0x10c068 is 0 bytes inside data symbol "balance"
==33880== 
==33880== 
==33880== Use --history-level=approx or =none to gain increased speed, at
==33880== the cost of reduced accuracy of conflicting-access information
==33880== For lists of detected and suppressed errors, rerun with: -s
==33880== ERROR SUMMARY: 2 errors from 2 contexts (suppressed: 0 from 0)

Helgrind 检测到 2 处数据竞争错误，输出了Possible data race警告，对应主线程无锁访问 balance 和 worker 线程加锁访问 balance 发生冲突，实验结果和预测一致。

场景 3：两处 balance++ 都加上同一把互斥锁
执行命令：valgrind --tool=helgrind ./main-race
==36388== Helgrind, a thread error detector
==36388== Copyright (C) 2007-2017, and GNU GPL'd, by OpenWorks LLP et al.
==36388== Using Valgrind-3.22.0 and LibVEX; rerun with -h for copyright info
==36388== Command: ./main-race
==36388== 
==36388== 
==36388== Use --history-level=approx or =none to gain increased speed, at
==36388== the cost of reduced accuracy of conflicting-access information
==36388== For lists of detected and suppressed errors, rerun with: -s
==36388== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 7 from 7)
Helgrind 检测完成后，一共检测出 0 个错误，没有出现Possible data race数据竞争警告，存在的 7 个 suppressed 属于系统自带抑制项，不属于本次实验的数据竞争问题，实验结果和预测一致。

- Analysis / 分析：
场景 1：删除其中一处引发竞争的代码行
删除 main 函数中的 balance 自增代码后，只有 worker 线程会对共享变量 balance 执行写操作，不存在多个线程并发访问该共享变量的情况，不满足数据竞争的形成条件，因此 Helgrind 没有检测到竞争错误。该方式是通过移除并发写点来规避竞争，而不是依靠互斥锁同步；这种手段实用性有限，实际并发场景通常需要多个线程操作共享数据，不能依靠删减业务代码消除竞争，也验证了数据竞争的前提是多线程同时访问同一共享变量且至少一处是写操作。

场景 2：恢复原始两行 balance++，仅给 worker 内的共享变量更新加锁
虽然 worker 线程中对 balance 的自增操作被互斥锁保护，但是 main 函数里的 balance++ 没有加锁，主线程可以不经过锁的保护直接修改共享变量 balance。同一个共享变量的并发访问点没有全部被同一把互斥锁包裹，同步保护不完整，依然会产生数据竞争。这说明互斥锁必须覆盖该共享变量所有并发读写位置，只保护其中一处访问无法消除竞争。

场景 3：两处 balance++ 都加上同一把互斥锁
worker 线程和主线程中对 balance 的写操作都被同一把互斥锁保护，所有并发访问共享变量的位置都完成了同步保护，线程访问临界区被串行化，不再存在无同步的并发写冲突，数据竞争被消除。结合前面场景对比可知，只有共享变量全部并发读写点都使用同一互斥锁包裹，才能够彻底消除数据竞争。被抑制的告警是系统库层面的无关告警，不影响本次实验结论。

## Q3
问题：Now let’s look at main-deadlock.c. Examine the code. This code has a problem known as deadlock (which we discuss in much more depth in a forthcoming chapter). Can you see what problem it might have?

- Prediction / 预测：  代码里有两个线程，按照相反的顺序申请两把不同的互斥锁。线程 1 拿到锁 A 之后等待锁 B，线程 2 拿到锁 B 之后等待锁 A，两个线程互相持有对方需要的锁，谁都无法继续执行，程序卡住，形成死锁。

- Reasoning / 理由：死锁产生的四个必要条件：互斥、占有并等待、不可剥夺、循环等待。这个程序的核心是**锁获取顺序相反，形成循环等待环**。线程各自拿到一把锁，同时又在请求对方手里持有的锁，没有线程可以释放已经拿到的锁，程序永久阻塞。


- Verified result / 验证结果：本次执行 ./main-deadlock ，程序直接运行结束，没有阻塞卡死。多次重复运行，有概率出现程序卡住无法退出的情况，需要 Ctrl+C 强制终止。现象和预测一致。

- Analysis / 分析：代码存在潜在死锁缺陷。根源是不同线程获取锁的顺序不一致。死锁不是稳定必现 bug，调度时序决定是否复现。
修复方案：统一所有线程获取锁的顺序，比如都先拿 m1，再拿 m2，破坏循环等待条件，彻底消除死锁风险。
另外 Helgrind 很难稳定抓到这种死锁，它重点检测数据竞争。

## Q4
问题：现在在这份死锁代码上运行 helgrind。Helgrind 会输出什么报告？

- Prediction / 预测：  Helgrind 的检测目标是数据竞争，而本程序的问题是死锁，不存在无同步保护的并发读写共享变量。预测 Helgrind 不会输出  Possible data race  数据竞争告警；如果运行时刚好触发死锁，程序连同 helgrind 一起卡住，不会输出最终汇总；如果调度时序避开死锁、程序正常跑完，则错误汇总为 0。
执行命令：make

- Reasoning / 理由：数据竞争和死锁是两类完全不同的并发 bug。本代码里所有对锁的操作都是规范的，没有共享变量无保护并发读写，不满足数据竞争的判定条件。Helgrind 只负责检测数据竞争，本身不具备检测死锁的能力。死锁是线程互相等待锁而阻塞，不是内存访问冲突，不在 Helgrind 的检测范围内。

- Verified result / 验证结果：
执行验证命令：valgrind --tool=helgrind ./main-deadlock
Helgrind 检测到锁顺序冲突告警，提示违反锁的获取顺序，最终错误汇总为 1 个错误，和之前的预测有区别：Helgrind 不仅可以检测数据竞争，也能够静态检测出这种锁顺序倒置（潜在死锁风险），本次运行没有发生程序卡死，工具正常输出了锁顺序违规报告。

- Analysis / 分析：Helgrind 会记录所有锁的获取先后顺序，当它观察到不同线程以相反顺序获取同一组锁时，就会报  lock order violated （锁顺序违反）警告，用来提前预警潜在死锁。这个告警不是已经发生死锁，而是发现了存在死锁风险的代码模式。
本程序中一个线程先拿 m1 再拿 m2，另一个线程先拿 m2 再拿 m1，锁顺序不一致，因此触发该告警。该工具的这个功能可以在死锁还没有实际发生的情况下，提前发现锁顺序问题；但该告警不等于数据竞争，代码里不存在共享变量无保护并发读写的情况。想要消除这个告警以及潜在死锁，需要统一所有线程获取锁的先后顺序。

## Q5
问题：Now run helgrind on main-deadlock-global.c. Examine the code; does it have the same problem that main-deadlock.c has? Should helgrind be reporting the same error? What does this tell you about tools like helgrind?

- Prediction / 预测：main-deadlock-global.c 依然是两个线程以相反顺序获取 m1、m2 两把锁，和 main-deadlock.c 拥有完全一样的潜在死锁问题。Helgrind 会记录锁的获取顺序，检测到锁顺序倒置，应当输出同样的 lock order violated 锁顺序违规告警。
执行命令：make

- Reasoning / 理由：两份代码的核心逻辑一致：线程 0 先拿 m1 再拿 m2，线程 1 先拿 m2 再拿 m1，满足循环等待条件，存在死锁风险。只是这个版本里锁的定义方式、变量作用域做了调整（锁是全局变量），锁的获取顺序没有改变。Helgrind 判断锁顺序违规，只关心不同线程获取锁的先后关系，不关心锁是全局变量还是局部变量。因此理论上应该触发相同告警。

- Verified result / 验证结果：
执行验证命令  valgrind --tool=helgrind ./main-deadlock-global  后，Helgrind 同样检测到锁顺序违反告警，错误汇总为 1 个错误，报错类型和上一题 main-deadlock.c 的锁顺序违规告警一致，本次运行程序没有卡死，工具正常输出报告，实验结果和预测一致。

- Analysis / 分析：main-deadlock-global.c 和 main-deadlock.c 拥有完全相同的潜在死锁缺陷，两个线程以相反顺序获取 m1、m2 两把锁，仅仅是锁变量定义为全局变量。Helgrind 判断锁顺序冲突只关心运行时观测到的锁获取先后次序，和锁是全局变量还是局部变量无关。该现象说明 Helgrind 是基于运行时锁的获取行为来检测风险模式，只要出现反向加锁的执行路径就会触发告警；同时也说明这类工具识别该风险，不依赖锁变量的作用域，只依赖锁的访问时序。但该告警仅代表存在死锁风险模式，不等于已经发生死锁，工具是提前预警，不是在死锁发生后才捕获。


## Q6
问题：Let’s next look at main-signal.c. This code uses a variable (done) to signal that the child is done and that the parent can now continue. Why is this code inefficient? (what does the parent end up spending its time doing, particularly if the child thread takes a long time to complete?)

- Prediction / 预测：父线程采用忙等待（自旋循环）的方式，不断循环检查 done 变量的值。在子线程运行的漫长时间里，父线程持续占用 CPU 反复判断条件，不会进入休眠，造成 CPU 资源浪费，因此代码效率低下。
执行命令：make

- Reasoning / 理由：main-signal.c 的核心逻辑：子线程完成工作后，修改共享变量 done = 1；父线程写  while (!done) {}  循环持续轮询 done。
忙等待（busy-waiting）的特点：线程不主动让出 CPU，一直反复执行判断指令。如果子线程执行耗时很久，父线程会长时间占用 CPU 做无意义的循环判断，CPU 资源被无效消耗。理想的做法应该是让父线程阻塞休眠，等子线程完成后再唤醒它，休眠时不占用 CPU。

- Verified result / 验证结果：
执行命令  valgrind --tool=helgrind ./main-signal  后，工具检测到共享变量 done 存在数据竞争，同时程序运行时父线程持续循环检查 done 变量，属于忙等待，实验现象和预测一致。

- Analysis / 分析：这段代码有两个问题：第一是效率问题，父线程在 while 循环里持续读取 done 变量，不进入休眠，占用 CPU 进行无意义的循环判断，也就是忙等待，子线程耗时越长，CPU 资源浪费越严重；第二是存在数据竞争，done 是多线程共享变量，读写没有加锁保护，Helgrind 捕获到了这个竞争访问。
单纯依靠共享变量轮询的方式，既会造成 CPU 浪费，又存在并发安全隐患，规范的做法是使用条件变量，让等待线程阻塞休眠，等待完成后再唤醒，同时配合互斥锁保护共享变量。


## Q7
问题：Now run helgrind on this program. What does it report? Is the code correct?

- Prediction / 预测：代码使用互斥锁保护共享变量 done，搭配条件变量完成等待与唤醒，所有对 done 的并发读写都被锁保护，不存在数据竞争。预测 Helgrind 不会输出 Possible data race 数据竞争警告，代码是正确的同步实现。
执行命令： make  

- Reasoning / 理由：条件变量的标准用法：先加锁，判断 done 条件，不满足则调用 pthread_cond_wait 阻塞休眠；子线程完成后修改 done，调用 pthread_cond_signal 唤醒等待线程。 
共享变量 done 的读写全部在同一个互斥锁的临界区内，满足同步要求，不会产生数据竞争；同时 wait 会让父线程阻塞休眠，不再占用 CPU 忙等待，解决了上一题的效率问题。

- Verified result / 验证结果：执行命令  valgrind --tool=helgrind ./main-signal-cv ，Helgrind 最终统计错误数量为 0，没有检测到数据竞争，程序按预期顺序打印输出，和之前的预测一致。

- Analysis / 分析：代码使用互斥锁保护共享变量 done，配合条件变量完成线程等待与唤醒，共享变量的读写都被锁保护，不存在并发访问冲突，因此 Helgrind 没有检出数据竞争。同时 pthread_cond_wait 会让等待线程阻塞休眠，不再进行忙等待，既解决了上一题的数据竞争问题，也避免了 CPU 资源无效消耗，这份同步代码是正确规范的。

## Q8
问题：Now look at a slightly modified version of the code, which is found in main-signal-cv.c. This version uses a condition variable to do the signaling (and associated lock). Why is this code preferred to the previous version? Is it correctness, or performance, or both?

- Prediction / 预测：这个版本在正确性和性能两方面都更好。性能上，等待线程调用 pthread_cond_wait 进入阻塞休眠，不再占用 CPU 循环轮询；正确性上，共享变量 done 的读写都由互斥锁保护，消除了数据竞争。所以它同时兼顾性能与并发安全，是更推荐的写法。  
执行命令： make

- Reasoning / 理由：main-signal-cv.c 使用互斥锁包裹 done 的读写，保证并发访问安全；条件变量让等待线程阻塞休眠，只有收到 signal 信号时才被唤醒，不会持续消耗 CPU。因此在正确性、性能两个维度都得到改善。

- Verified result / 验证结果：
执行验证命令：valgrind --tool=helgrind ./main-signal-cv
Helgrind 检测结果为 0 错误，不存在数据竞争；程序运行时父线程不会持续占用 CPU 空转，和预测一致。

- Analysis / 分析：对比上一个忙等待版本，这份代码在正确性和性能两个方面都更好。正确性上，互斥锁保护共享变量，避免了无同步的并发读写，消除数据竞争；性能上， pthread_cond_wait 使等待线程进入阻塞休眠，不会持续循环轮询浪费 CPU 资源。所以带条件变量的实现是更优的写法。

## Q9
问题：Once again run helgrind on main-signal-cv. Does it report any errors?

- Prediction / 预测：main-signal-cv 使用互斥锁保护共享变量 done，配合条件变量完成线程通知，所有对共享变量的并发访问都被锁保护，不存在数据竞争，预测 Helgrind 不会报告任何错误。  
执行命令： make

- Reasoning / 理由：该代码遵循条件变量标准写法，done 的读取和修改都放在同一互斥锁的临界区内，不存在无保护的并发读写，不满足数据竞争的判定条件。Helgrind 只检测数据竞争，因此不会输出告警。

- Verified result / 验证结果：
执行命令  valgrind --tool=helgrind ./main-signal-cv ，Helgrind 检测后没有发现任何错误，程序输出顺序正常，和预测一致。

- Analysis / 分析：Helgrind 没有检出错误，说明该条件变量同步代码不存在数据竞争。共享变量 done 的读写操作都被互斥锁保护，线程同步逻辑规范，并发访问安全。