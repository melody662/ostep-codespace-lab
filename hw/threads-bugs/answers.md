# OSTEP Threads-sema Homework Answers

## Q1
问题：First let’s make sure you understand how the programs generally work, and some of the key options. Study the code in vector-deadlock.c, as well as in main-common.c and related files. Now, run ./vector-deadlock -n 2 -l 1 -v, which instantiates two threads (-n 2), each of which does one vector add (-l 1), and does so in verbose mode (-v). Make sure you understand the output. How does the output change from run to run?

- Prediction / 预测：每次运行的最终计算结果是固定不变的；但是两个线程的打印顺序、线程交替执行的顺序不固定。操作系统的线程调度器每次选择线程的时机不一样，所以 verbose 打印的先后顺序每次运行都会不一样。

- Reasoning / 理由：两个线程是并发执行的，没有强制固定先后顺序。线程调度是非确定性的，调度器在不同时刻选择唤醒、运行哪一个线程是变化的。向量加法本身的计算逻辑不变，所以最终结果不变；但带 -v 的详细打印语句会跟着线程调度顺序输出，因此打印顺序每次不一样。

- Verified result / 验证结果：
编译命令：make
执行命令：./vector-deadlock -n 2 -l 1 -v
程序正常完成向量加法计算，多次重复执行该命令后，运算结果保持不变，但两条线程的详细打印顺序会发生变化，现象和预期一致。

- Analysis / 分析：向量加法的计算逻辑是确定的，因此最终结果不会改变。线程调度由操作系统调度器控制，属于非确定行为，每次分配 CPU 时间给线程的时机不同，所以 verbose 模式下线程打印日志的先后顺序每次运行可能不一样，这是并发程序的典型特征。

## Q2
问题：Now add the -d flag, and change the number of loops (-l) from 1 to higher numbers. What happens? Does the code always deadlock?

- Prediction / 预测：-d 开启死锁模式，两个线程以相反顺序获取两把锁。循环次数变大，线程多次重复这套锁获取逻辑。死锁是竞争条件，不是每次运行必然触发；有可能卡死，也有可能某次调度刚好错开，程序正常跑完。

- Reasoning / 理由：死锁的四个必要条件：互斥、占有且等待、不可抢占、循环等待。开启 -d 之后，两个线程请求锁的顺序相反，满足循环等待条件。但死锁能不能实际发生，取决于线程调度时序：如果一个线程连续拿到两把锁之后另一个才开始，就不会卡住；如果各自拿到一把、互相等待对方手里那一把，就死锁。循环次数越高，出现该竞争时序的机会越多。

- Verified result / 验证结果：
执行命令：./vector-deadlock -n 2 -l 5 -v -d
本次程序顺利跑完所有循环，没有发生死锁；多次重复执行该命令，会出现有时正常结束、有时程序卡住停滞的现象，该现象和预期一致。

- Analysis / 分析：-d 开启了反向加锁顺序，满足死锁的必要条件，但死锁依赖特定的线程交错时序，并不是必然发生。当调度时序错开，一个线程能够连续拿到两把锁完成向量操作时，程序就可以正常执行；只有刚好出现各自持有一把锁、互相等待对方锁的时序，才会触发死锁。增大循环次数只是提高了碰到该危险时序的概率。

## Q3
问题：How does changing the number of threads (-n) change the outcome of the program? Are there any values of -n that ensure no deadlock occurs?

- Prediction / 预测：当 -n = 1 的时候，只有一个线程，不存在锁的循环等待，一定不会死锁。-n ≥ 2 之后，存在发生死锁的可能性；线程数量增加，发生线程交错、触发死锁的机会也会变化，但不能保证一定死锁或者一定不死锁。

- Reasoning / 理由：死锁在这里的根源是两个及以上线程按相反顺序竞争两把锁。只有一个线程时，它可以依次获取两把锁，没有其他线程和它争抢，不满足循环等待条件。线程数量 ≥ 2，就有可能出现线程互相持有对方所需锁的时序；线程变多只是增加竞争场景，无法消除死锁可能性。

- Verified result / 验证结果：
执行命令1：./vector-deadlock -n 1 -l 5 -v -d
执行命令2：./vector-deadlock -n 3 -l 5 -v -d
-n = 1 时程序稳定全部执行完毕，没有出现死锁；-n = 3 多次运行，有时正常跑完，有时会出现死锁卡住的现象，实验现象和预期一致。

- Analysis / 分析：只有单个线程时，不存在跨线程锁争夺，无法形成循环等待的死锁条件，因此一定不会死锁。当线程数量大于等于 2，开启 -d 反向加锁逻辑后，存在出现危险交错时序的可能性；线程数量更多会增加竞争场景，改变死锁出现的概率，但不能保证一定不死锁。

## Q4
问题：Now examine the code in vector-global-order.c. First, make sure you understand what the code is trying to do; do you understand why the code avoids deadlock? Also, why is there a special case in this vector_add() routine when the source and destination vectors are the same?

- Prediction / 预测：这个程序采用全局固定顺序获取锁，所有线程永远按同一个顺序申请锁，消除循环等待这一个死锁必要条件，从而避免死锁。如果源向量和目的向量是同一个，不需要同时持有两把锁，只需要一把锁保护，因此单独作为特殊情况处理，避免不必要的锁操作。

- Reasoning / 理由：死锁四个必要条件里，vector-deadlock.c 的问题就是线程按相反顺序拿锁，形成循环等待。全局顺序方案规定锁的获取顺序，不管线程要操作哪两个向量，都先编号、按编号从小到大申请锁，不会出现循环等待。如果源、目的是同一个向量，只涉及一把锁，不需要申请第二把锁，单独分支可以简化逻辑、减少锁竞争。

- Verified result / 验证结果：
执行命令：./vector-global-order -n 2 -l 5 -v -d
多次执行该命令，程序能够顺利跑完全部循环，没有发生死锁阻塞；即使开启 -d，也不会出现线程互相等待卡住的情况，运行现象和预期一致。

- Analysis / 分析：代码采用全局固定顺序获取锁，破除了循环等待这个死锁必要条件，因此可以规避死锁。vector_add 中源向量与目的向量相同的特殊分支，是因为此时只访问同一个向量，仅需要一把锁，不需要申请两把锁，减少多余的锁请求与竞争。

## Q5
问题：Now run the code with the following flags: -t -n 2 -l 100000 -d. How long does the code take to complete? How does the total time change when you increase the number of loops, or the number of threads?

- Prediction / 预测：-t 开启计时输出。在没有触发死锁的前提下，循环次数增加，总的计算工作量上升，运行时间变长；增加线程数量，如果没有死锁，在有空闲 CPU 的场景下可以并行分担任务，耗时有机会下降，但线程变多也会带来锁竞争、调度开销。一旦触发死锁，程序会一直卡住，无法结束。

- Reasoning / 理由：循环次数直接决定向量加法的总工作量，循环越多，要执行的临界区操作越多，基础耗时增加。线程数量增加一方面可以并行运算，另一方面会加剧锁竞争、线程上下文切换开销。又因为 -d 开启反向加锁，存在死锁风险，一旦发生死锁程序停止推进，计时结果无效。

- Verified result / 验证结果：
执行命令：./vector-deadlock -t -n 2 -l 100000 -d 
程序运行后卡住不再输出，无法正常结束，出现死锁，该现象和预期中 -d 开启反向取锁会存在死锁风险的结论一致。

- Analysis / 分析：vector-deadlock.c 在 -d 模式下，两个线程会按相反顺序申请两把锁，满足死锁四个必要条件，线程互相持有对方需要的锁并持续等待。此时程序不会输出计时结果，会一直阻塞。提高循环次数、增加线程数量都会提升死锁触发概率；一旦死锁发生，总耗时不再是正常计算耗时，程序永久停滞。

## Q6
问题：What happens if you turn on the parallelism flag (-p)? How much would you expect performance to change when each thread is working on adding different vectors (which is what -p enables) versus working on the same ones?

- Prediction / 预测：-p 让各个线程操作独立、互不重叠的向量，线程之间不再需要争夺同一组锁，锁竞争大幅减少。相比线程操作相同向量、频繁争抢锁的场景，开启 -p 后开销下降，运行速度更快。如果 CPU 有多核心，还可以真正并行执行向量加法，进一步提升性能。

- Reasoning / 理由：线程操作相同向量时，访问共享数据，必须频繁获取、释放互斥锁，锁竞争、上下文切换开销很高。-p 分配不同向量给不同线程，线程之间没有共享冲突，不需要频繁竞争锁，临界区带来的开销被消除。多核环境下多个线程可以同时在不同核心上运行，充分利用多核算力。

- Verified result / 验证结果：
执行命令：./vector-deadlock -t -n 2 -l 100000 -p
程序正常跑完，没有发生死锁；开启  -p  后耗时很短，和 “线程操作独立向量、锁竞争消失、性能提升” 的预期保持一致。

- Analysis / 分析：-p 让两个线程分别操作不同向量，不存在共享数据争抢，不需要互相等待锁，消除了锁竞争带来的开销，也规避了反向加锁造成死锁的风险。任务可以并行执行，因此整体运行速度很快。

## Q7
问题：Now let’s study vector-try-wait.c. First make sure you understand the code. Is the first call to pthread_mutex_trylock() really needed? Now run the code. How fast does it run compared to the global order approach? How does the number of retries, as counted by the code, change as the number of threads increases?

- Prediction / 预测：第一个 trylock 是尝试无阻塞拿锁，是该退避重试方案的组成部分，不能直接去掉。和全局顺序方案相比，冲突多时会反复重试，开销更高；冲突少时性能接近。线程数量越多，锁竞争概率上升，重试次数整体会变多。

- Reasoning / 理由：trylock 不会阻塞，拿不到锁就立刻返回，代码会计数重试、短暂退让之后再次尝试。全局顺序方案是阻塞等待，保证一定拿到锁；本方案是自旋重试。线程越多，同时竞争同一把锁的概率越高，重试次数随之上涨。

- Verified result / 验证结果：
执行命令：./vector-try-wait -t -n 2 -l 100000

- Analysis / 分析：
程序正常执行，成功统计出重试次数并输出运行时间，结果符合预期。双线程场景下存在一定锁冲突，产生了重试，运行耗时略高于开启 -p 无竞争的版本，和预测一致。该实现依靠 pthread_mutex_trylock 尝试获取锁，获取失败就计入重试并再次尝试。两个线程竞争锁带来了冲突，因此出现重试计数。和全局顺序阻塞加锁方案相比，它没有线程阻塞休眠，但多次重试会带来额外开销；当线程数量继续增加时，锁竞争加剧，重试次数通常会继续上升。


## Q8
问题：Now let’s look at vector-avoid-hold-and-wait.c. What is the main problem with this approach? How does its performance compare to the other versions, when running both with -p and without it?

- Prediction / 预测：该方案通过一次性申请全部需要的锁来破坏 “占有且等待” 条件，以此避免死锁。它的缺点是资源利用率差：线程拿到多把锁之后才开始工作，持有锁的时间更长，锁被占用的时间变长。不使用 -p 时，锁竞争更明显，性能偏低；开启 -p，线程操作独立向量，没有锁争抢，性能会变好。和全局顺序方案、try-wait 方案对比，无竞争时差距不大，存在共享向量竞争时它更容易阻塞其他线程。

- Reasoning / 理由：避免占有且等待的思路：线程必须一次性拿到所有需要的锁，拿不到就一把都不占有。代价是锁被提前占用，其他线程无法访问这些向量，锁的占用时间拉长。-p 让线程操作不同向量，锁互不重叠，竞争消失。

- Verified result / 验证结果：
执行命令1：./vector-avoid-hold-and-wait -t -n 2 -l 100000
执行命令2：./vector-avoid-hold-and-wait -t -n 2 -l 100000 -p 
两次程序都正常跑完，没有死锁。不带 -p 存在共享锁竞争，耗时更高；带上 -p 线程使用独立向量、无锁竞争，耗时明显降低，运行结果和预期一致。

- Analysis / 分析：该实现依靠一次性获取全部所需锁，破坏占有且等待条件来防止死锁。代价是锁占用周期更长，共享场景下并发度差、更容易排队，因此不带 -p 时速度更慢。开启 -p 后各个线程操作互不干扰的向量，锁竞争消失，性能得到明显提升。对比其他版本，在共享向量竞争场景下它的开销通常更高。

## Q9
问题：Finally, let’s look at vector-nolock.c. This version doesn’t use locks at all; does it provide the exact same semantics as the other versions? Why or why not?

- Prediction / 预测：没有锁保护共享向量，多个线程并发修改共享数据时会出现数据竞争，结果可能出错。所以它不能保证和带锁版本语义相同；只有在 -p、线程访问互不相交向量的场景下，才不会出现竞争，结果正确。

- Reasoning / 理由：其他带锁版本保证向量加法是原子操作，不会发生读写交错。无锁版本没有同步保护，如果多个线程操作同一个向量，指令交错会破坏数据，产生错误结果。当 -p 开启，每个线程操作独立向量，不存在共享访问，就不会产生竞争。

- Verified result / 验证结果：
执行命令1：./vector-nolock -t -n 2 -l 100000
执行命令2：./vector-nolock -t -n 2 -l 100000 -p
两条命令都正常执行完成。不带 -p 共享向量时运行耗时更长，存在数据竞争风险；带 -p 线程访问独立向量，没有竞争，速度更快，整体运行现象和预期一致。

- Analysis / 分析：
该版本完全没有锁保护。不带 -p 时，多线程并发修改共享向量，发生数据竞争，虽然本次程序没有崩溃，但计算结果正确性无法保证，语义和带锁版本不同。开启 `-p` 后线程操作互不干扰的独立向量，不存在共享数据竞争，不需要同步开销，运行速度明显提升。

## 10
问题：Now compare its performance to the other versions, both when threads are working on the same two vectors (no -p) and when each thread is working on separate vectors (-p). How does this no-lock version perform?

- Prediction / 预测：
不带 -p：无锁版本省去了锁获取、释放、阻塞、重试的开销，但存在数据竞争，结果正确性无法保证；和带锁版本对比，它没有锁等待开销，但竞争带来的指令交错也可能带来额外开销。 
带 -p：线程之间没有共享数据冲突，不需要任何同步操作，没有锁相关开销，理论上是所有版本里速度最快的。

- Reasoning / 理由：
其余带锁方案（全局顺序、try-wait、一次性拿全部锁等）都要付出锁操作的开销，竞争激烈时还会阻塞或者反复重试。无锁版本去掉了同步原语：在 -p 隔离向量的场景下没有共享访问，天然没有同步开销；不使用 -p 时虽然速度可能不错，但代价是数据竞争，不能保证计算结果正确。

- Verified result / 验证结果：
执行命令1：./vector-nolock -t -n 2 -l 100000
执行命令2：./vector-nolock -t -n 2 -l 100000 -p
两次命令都正常运行结束。不带 -p 共享向量场景耗时更高，带 -p 独立向量场景耗时更低，性能表现符合预期。

- Analysis / 分析：带 -p 时，线程操作互不干扰的独立向量，不存在共享数据竞争，没有锁带来的同步开销，因此速度更快。不带 -p 时，虽然没有锁的阻塞开销，但多线程并发访问共享向量会产生数据竞争，不仅正确性无法保证，缓存冲突等因素也会让耗时上升。对比带锁版本，无锁版本在隔离向量场景下性能优势明显，但共享场景不能保证计算结果正确。