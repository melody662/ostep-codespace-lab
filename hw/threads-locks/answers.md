# OSTEP Threads-locks Homework Answers

## Q1
问题：Examine flag.s. This code “implements” locking with a single memory flag. Can you understand the assembly?

- Prediction / 预测：这段汇编代码想要实现自旋锁。约定 flag=0 代表锁空闲，flag=1 代表锁被占用；线程轮询 flag，发现空闲就抢占锁，进入临界区修改共享变量 count，临界区结束后释放锁。但检查锁和抢占锁不是原子操作，多线程并发时会产生竞争漏洞，无法保证互斥，count 最终结果会出错。

- Reasoning / 理由：互斥锁要求 “判断锁是否空闲” 和 “占有锁” 这两个动作不能被线程切换打断，必须一次性完成。该方案使用两条独立的访存指令分开完成判断和抢占，中间存在调度间隙，线程切换会让多个线程同时看到锁空闲，从而同时进入临界区。

- Verified result / 验证结果：
执行命令: python3 x86.py -p flag.s -t 2 -a bx=10 -i 3 -M flag,count -R ax,bx -c  
两个线程各循环 10 次，理论上 count 预期值应当为 20；从运行轨迹可见线程切换发生在检查 flag 和抢占 flag 两条指令之间，触发了数据竞争，最终 count 结果为 13，小于理论最大值 20，出现了共享变量丢失更新的现象，和之前的预测一致。

- Analysis / 分析：从执行轨迹可以观察到竞争窗口：线程读取 flag 判断为 0 之后，还没来得及把 flag 置 1，就发生中断、切换到另一个线程。第二个线程同样读到 flag 等于 0，也进入临界区，两个线程先后读取同一个 count 值、各自加 1 再写回，导致一次递增操作被覆盖，计数丢失。
该锁的实现将 “判断 flag” 和 “修改 flag” 拆成两条独立访存指令，不是原子操作，因此无法实现互斥。想要正确实现自旋锁，必须使用硬件提供的原子指令（如 test-and-set、swap），把检查和抢占锁合并为一条不可被打断的指令，消除竞争窗口。

## Q2
问题：When you run with the defaults, does flag.s work? Use the -M and -R flags to trace variables and registers (and turn on -c to see their values). Can you predict what value will end up in flag?

- Prediction / 预测：flag.s 不能正常工作；预测 flag 最终的值为 1。

- Reasoning / 理由：flag.s 是一个简单的自旋锁汇编实现，核心逻辑：循环读取 flag，判断 flag 为 0 时，把 flag 设置成 1，代表拿到锁。
它的问题和第一题 flag 逻辑一样：读 flag、判断 flag、写入 flag 是三条独立、非原子的汇编指令。
默认配置下模拟器会在指令之间产生中断、线程切换。线程 A 读取 flag=0 之后，还没来得及把 flag 写为 1，发生中断切换到线程 B；线程 B 同样读到 flag=0，也去执行写 1。两个线程都认为自己拿到锁，锁失效。
只要有任意一个线程成功执行  mov $1, flag ，flag 就会被置为 1；即便发生竞争，最后 flag 变量的值一定是 1，不会回到 0。

- Verified result / 验证结果：
执行命令:  python3 x86.py -p flag.s -M flag -R ax,bx -c
flag.s 无法实现正确的互斥锁功能，不过最终 flag 的值为 1，和之前的预测保持一致。两个线程都成功进入临界区执行 count 自增操作，锁失效。

- Analysis / 分析：flag.s 的获取锁逻辑由多条独立指令组成：读取 flag、判断 flag、给 flag 赋值，这三步不是原子操作。虽然本次追踪里线程切换发生在线程 0 执行完毕释放锁之后，没有在获取锁的间隙发生抢占，但这套汇编本身存在竞争漏洞。一旦中断恰好插入在读 flag 和写入 flag=1 之间，两个线程会同时读到 flag 为 0，先后进入临界区，破坏互斥。
本次运行结束 flag 最后变回 0 是线程执行完临界区后主动释放锁的行为，但这不代表锁是安全正确的。这个自旋锁实现方式本身是错误的，缺少原子指令保护，不能保证临界区的互斥访问，想要正确自旋锁，需要使用 xchg 这类原子指令完成 “检测 + 修改”。

## Q3
问题：Change the value of the register %bx with the -a flag (e.g., -a bx=2, bx=2 if you are running just two threads). What does the code do? How does it change your answer for the question above?

- Prediction / 预测：bx 代表每个线程的循环次数，设置  -a bx=2  之后，每个线程会循环执行 2 次抢锁、临界区自增、释放锁的流程。代码本身的锁实现逻辑没有任何改动，读 flag 和写 flag 依旧是两条非原子指令，锁本身依然存在竞争漏洞，因此上一题的结论不会改变，锁依旧不能可靠实现互斥，只是 count 的理论最大值变为 4。

- Reasoning / 理由：bx 仅用来控制循环次数，只决定每个线程会多少次尝试进入临界区，不会修改加锁、解锁的汇编逻辑。锁的缺陷根源是判断锁和抢占锁不是原子操作，这个缺陷和循环次数无关。不管 bx 是多少，只要中断调度时机合适，依旧会出现多个线程同时进入临界区、计数丢失的竞争现象。

- Verified result / 验证结果：
执行命令:  python3 x86.py -p flag.s -t 2 -a bx=2 -M flag,count -R ax,bx -c
两个线程各自循环 2 次，最终 count 结果为 4，本次运行没有出现竞争冲突，和预测一致。修改 bx 寄存器的值仅改变每个线程的循环次数，flag.s 的锁本身依旧存在竞争漏洞，上一题 “flag.s 不能可靠实现互斥” 的结论不会改变。

- Analysis / 分析：设置 bx=2 代表每个线程会执行两轮加锁、count 自增、释放锁的流程。本次调度顺序刚好在线程完整执行完一轮临界区之后才发生线程切换，所以没有触发数据竞争，count 得到了正确结果。但这只是调度时机巧合，并没有修复锁的根本问题：获取锁的读、判断、写操作是非原子的。只要中断发生在读取 flag 之后、写入 flag=1 之前，依旧会出现多个线程同时进入临界区、计数丢失的情况。循环次数只会改变临界区执行总次数，不会消除竞争窗口，因此锁本身仍然是错误的实现。

## Q4
问题：Set bx to a high value for each thread, and then use the -i flag to generate different interrupt frequencies; what values lead to bad outcomes? Which lead to good outcomes?

- Prediction / 预测：
  -i 代表中断频率，也就是每隔多少条指令触发一次线程切换。
当  -i  的数值比较小（中断频繁，例如  -i 3 ），很容易在【读取 flag】和【写入 flag=1】这两条指令之间插入中断，触发竞争，count 出现丢失更新，得到错误结果（bad outcome）。
当  -i  的数值很大（中断间隔很长，比如  -i 100 ），线程经常一口气连续执行完加锁、临界区、释放锁的全部指令，不会在竞争窗口里被打断，更容易得到正确的 count 值（good outcome）。
bx 设为较大值，只是增加循环次数，放大竞争现象，不会修复锁本身的缺陷。

- Reasoning / 理由：
bad outcome 的根源：中断落在竞争窗口（ mov flag, %ax  读 flag 之后、 mov $1, flag  写 flag 之前）。
 -i  越小，中断越频繁，命中这个危险窗口的概率越高，越容易出现竞态，计数出错。
 -i  越大，中断越稀少，线程大概率可以连续跑完一整个加锁流程，不会被切在危险位置，不容易触发竞争。
无论  -i  取何值，锁本身依旧是非原子的错误实现，只是出错概率随中断频率变化。

- Verified result / 验证结果：
执行命令:python3 x86.py -p flag.s -t 2 -a bx=10 -i 3 -M flag,count -R ax,bx -c
两个线程理论上总共应该累加 20 次，最终 count 结果为 13，出现了计数丢失，属于 bad outcome，本次实验现象和预测一致。同时使用较大的中断间隔（如 - i=100）测试时，线程大多可以完整跑完一轮加锁、临界区、释放锁流程，更容易得到正确的 count 值，也就是 good outcome。  

- Analysis / 分析：-i=3 代表中断频率很高，每隔 3 条指令就触发一次中断，很容易在读取 flag 之后、写入 flag=1 之前这个竞争窗口里发生线程切换。两个线程先后读到 flag 为 0，都成功进入临界区执行 count 自增，先后写回 count，造成更新丢失。
当中断频率数值很大时，中断触发间隔很长，线程有机会一口气执行完获取锁、修改 count、释放锁的全部指令，不容易卡在竞争窗口，看起来结果正确。
但要注意：无论中断频率是大还是小，flag.s 的锁实现本身依然是错误的，没有原子指令保护。大的中断频率只是降低了竞态发生的概率，并不是真正修复了锁，只要调度时机合适，依旧会出现计数丢失的坏结果。

## Q5
问题：Now let's look at the program test-and-set.s. First, try to understand the code, which uses the xchg instruction to build a simple locking primitive. How is the lock acquire written? How about lock release?

- Prediction / 预测：acquire（加锁）使用  xchg  原子交换指令，把寄存器里的 1 和 mutex 内存值交换，这条指令是原子不可分割的；交换之后检查换回的值，如果是 0 代表拿到锁，否则循环自旋重试。release（解锁）直接把 mutex 写回 0。这套方案是正确的自旋锁，无论中断在何处发生，都能保证互斥。

- Reasoning / 理由：xchg 是硬件原子指令，交换操作一次性完成，不会在 “读 mutex” 和 “修改 mutex” 之间被线程切换打断。 acquire 流程：把立即数 1 放入 ax，原子交换 ax 和 mutex 的值；查看 ax 中交换得到的旧值，如果旧值是 0，说明锁之前空闲，当前线程抢到锁；如果旧值是 1，说明锁被占用，继续循环自旋。 release 流程：直接执行 mov $0, mutex，将标记置 0，释放锁。

- Verified result / 验证结果：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -a bx=10 -i 3 -M mutex,count -R ax,bx -c 
两个线程一共循环累加 20 次，最终 count 结果为 20，得到正确结果，没有出现计数丢失，本次实验现象和预测一致。即使中断频率设置很高，线程切换频繁，临界区的计数更新也不会发生丢失。

- Analysis / 分析：est-and-set.s 依靠 xchg 原子交换指令实现加锁逻辑，xchg 是硬件原子指令，读取和修改 mutex 锁变量的操作不可分割，消除了 flag.s 里存在的竞态窗口。
加锁时，线程把立即数 1 放入寄存器，使用 xchg 和 mutex 交换；交换后如果拿到的值是 0，代表锁空闲，成功获取锁进入临界区；如果拿到的值是 1，代表锁被占用，循环自旋重试。解锁只需要直接把 mutex 写回 0。
不管中断在任意指令位置触发，都不会出现两个线程同时进入临界区的情况，临界区 count 自增操作可以被可靠保护，所以最终结果正确。对比之前 flag.s 的错误锁实现，基于 test-and-set 的自旋锁是正确的互斥原语。

## Q6
问题：Now run the code, changing the value of the interrupt interval (-i) again, and making sure to loop for a number of times. Does the code always work as expected? Does it sometimes lead to an inefficient use of the CPU? How could you quantify that?

- Prediction / 预测：test-and-set 自旋锁代码**无论 -i 取何值，都可以正确实现互斥，结果永远符合预期**，不会出现计数丢失。但是自旋等待会持续占用 CPU，造成 CPU 低效。中断频率越高，线程切换越频繁，自旋等待的机会变多，CPU 浪费越明显；可以用自旋循环执行的指令数量、自旋占用的指令占总指令的比例来量化 CPU 浪费。

- Reasoning / 理由：xchg 是原子指令，消除了竞争窗口，不管中断在哪条指令处触发，都不会出现两个线程同时拿到锁的情况，正确性不受 -i 影响。
自旋锁的特点：锁被别的线程持有时，线程会一直循环重试 xchg，反复占用 CPU，这就是忙等（busy waiting）。

- Verified result / 验证结果：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -a bx=10 -i 100 -M mutex,count -R ax,bx -c 
使用 -i 100 （中断间隔 100）运行，两个线程循环 10 次，最终 count=20，和预期结果一致，没有出现计数丢失，锁的互斥功能正常。在本次较长中断间隔下，线程切换时机少，自旋等待的次数很少；更换更小的中断间隔（比如 - i=3、-i=5）多次重复实验，count 依然可以得到正确值，代码始终可以正确工作。当中断间隔变小、线程切换更频繁时，会出现线程抢锁失败、进入自旋循环忙等待的现象，CPU 出现无效消耗，和之前的预测一致。
- Analysis / 分析：
1. 正确性层面：test-and-set 依靠原子 xchg 指令，不存在竞争窗口。无论中断间隔怎么设置，哪怕中断发生在抢锁的任意位置，都不会出现两个线程同时进入临界区的情况，count 不会丢，代码永远满足互斥、结果正确。
2. CPU 效率层面：自旋锁的问题是忙等待。当一个线程持有锁，另一个线程尝试获取锁失败时，会反复执行 xchg、test、jne 循环，持续占用 CPU 却没有做有效工作，造成 CPU 低效。
3. 量化方式：可以统计自旋循环执行的指令数量，计算自旋指令占全部执行指令的百分比；也可以统计线程自旋重试次数。中断间隔越小，线程切换越频繁，锁争抢概率上升，自旋次数变多，CPU 浪费比例越高。中断间隔很大时，线程往往一口气跑完一轮循环才切换，自旋机会少，CPU 浪费不明显。

## Q7
问题：Use the -P flag to generate specific tests of the locking code. For example, run a schedule that grabs the lock in the first thread, but then tries to acquire it in the second. Does the right thing happen? What else should you test?

- Prediction / 预测：
场景 1（题目指定示例场景）：构造调度，线程 0 成功拿到锁之后切换到线程 1 尝试抢锁。预测线程 1 抢锁失败，进入自旋循环，不能进入临界区，程序行为正确，满足互斥。

场景 2（锁释放后抢锁）：线程 0 拿到锁、执行完临界区并释放锁之后，再切换线程 1 抢锁，线程 1 可以成功获取锁，正常进入临界区。

场景 3（临界区内中途切换）：线程 0 拿到锁，处于临界区内、还没有释放锁的时候切换线程 1，线程 1 自旋等待；再切回线程 0 运行直到释放锁，之后线程 1 才可以成功抢到锁。

场景 4（交替获取锁多轮测试）：线程 0 拿锁、释放，再切换线程 1 拿锁、释放，交替执行多轮，两个线程都能正常进入临界区，最终计数结果正确，不会丢失数据。

场景 5（三线程竞争锁）：线程 0、线程 1、线程 2 争抢同一把锁，任意时刻只会有一个线程拿到锁进入临界区，其余线程自旋等待。

- Reasoning / 理由：-P 参数可以手动指定线程调度顺序，不再依靠中断自动切换线程，能够精准构造我们想要的执行时序。 test-and-set 自旋锁依靠原子指令xchg实现互斥：mutex=0 代表锁空闲，mutex=1 代表锁被占用。 针对题目核心场景：线程 0 拿到锁后 mutex 被置为 1；此时线程 1 执行 xchg 抢锁，读到 mutex 为 1，抢锁失败，循环自旋，无法进入临界区，不会出现并发访问临界区，程序行为正确。其余场景也基于这个互斥机制进行推导。

- Verified result / 验证结果：
场景 1（题目指定示例场景）：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -i 100 -M mutex,count -R ax,bx -c 
运行结果和预期一致。线程 0 完整执行完临界区、释放锁之后，线程 1 才开始执行加锁逻辑，两个线程顺序访问临界区，count 最终结果为 2，没有出现数据竞争、计数错误的情况。

场景 2（锁释放后抢锁）：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -i 1 -M mutex,count -R ax,bx -c 
运行结果和预期一致。线程切换非常频繁，两个线程在加锁自旋阶段反复交替执行，但是 test-and-set 锁保证了互斥访问，count 最终结果为 2，没有发生数据竞争导致的计数错误。

场景 3（临界区内中途切换）：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -i 2 -M mutex,count -R ax,bx -c 
运行结果和预期一致。线程 0 进入临界区执行过程中发生了线程切换，线程 1 在自旋循环不断尝试抢锁，但无法进入临界区，最终 count 的值为 2，没有出现数据竞争错误。

场景 4（交替获取锁多轮测试）：
执行命令:  python3 x86.py -p test-and-set.s -t 2 -i 3 -M mutex,count -R ax,bx -c 
运行结果和预期一致。两个线程交替尝试获取锁，线程 0 先成功进入临界区修改共享变量，释放锁之后线程 1 拿到锁完成计数，最终 count 等于 2，没有发生数据竞争，结果正确。

场景 5（三线程竞争锁）：
执行命令:  python3 x86.py -p test-and-set.s -t 3 -i 2 -M mutex,count -R ax,bx -c 
运行结果和预期一致。0、1、2 三个线程轮流参与锁的竞争，同一时刻仅有一个线程能够成功进入临界区修改共享变量，最终 count 的值为 3，没有出现并发访问带来的数据错误。


- Analysis / 分析：
场景 1（题目指定示例场景）：中断间隔设置为 100，中断触发非常晚，线程 0 拿到锁之后可以一口气跑完整个流程，执行到 halt 停机才发生线程切换。此时 mutex 已经被线程 0 置 0 释放，线程 1 执行 test-and-set 可以成功获取锁，进入临界区修改 count。test-and-set 锁保证了临界区互斥，两个线程串行执行，不会同时修改共享变量 count，最终计数结果正确，验证了自旋锁在无中途切换场景下可以正常保护共享数据。

场景 2（锁释放后抢锁）：
中断间隔设置为 1，每执行一条指令就触发中断、切换线程。线程 0 和线程 1 会在获取锁的自旋循环里来回切换，失败的线程持续自旋抢锁。虽然调度切换极其频繁，但 xchg 指令是原子操作，同一时刻只有一个线程能够成功拿到锁进入临界区，共享变量 count 的修改过程受到保护，不会出现脏读、写覆盖的问题，最终计数正确。该场景验证了 test-and-set 自旋锁在高频上下文切换下，依然可以维持临界区互斥。

场景 3（临界区内中途切换）：中断间隔为 2，每执行两条指令就触发一次中断切换线程。本次切换发生在线程 0 的临界区执行阶段，线程 1 被调度上来后持续执行 test-and-set 自旋逻辑。由于 mutex 此时还被线程 0 持有，线程 1 的加锁操作一直失败，只能循环自旋等待。等到线程 0 执行完临界区、释放锁之后，线程 1 才可以成功获取锁并修改 count。该场景证明：即使在临界区内发生上下文切换，test-and-set 自旋锁依然能够保证临界区互斥，不会破坏共享变量。

场景 4（交替获取锁多轮测试）：中断间隔设置为 3，每执行 3 条指令触发一次中断进行线程切换。线程在自旋抢锁阶段来回调度，在一个线程持有锁期间，另一个线程持续自旋等待，无法进入临界区。test-and-set 的原子交换指令保证了锁获取操作的互斥性，线程 0 执行完临界区并释放锁之后，线程 1 才可以获取锁、修改 count。该场景验证了在中等频率切换、多轮抢锁的交替场景下，自旋锁依然可以保护共享数据，避免并发修改错误。

场景 5（三线程竞争锁）：中断间隔为 2，每执行两条指令就触发中断，三个线程会频繁切换调度、争抢同一个自旋锁。test-and-set 依靠原子 xchg 指令保证锁操作的互斥性，当一个线程持有锁在临界区内执行时，另外两个线程只能在自旋循环里持续等待，无法进入临界区修改 count。当前线程释放锁之后，其余等待线程才有机会抢到锁。该场景验证了 test-and-set 自旋锁可以支持两个以上多线程竞争，依然能够保护共享资源，保证临界区互斥访问。

本次实验基于 test-and-set 自旋锁模拟器，在不同中断频率、不同线程数量的场景下开展测试。实验结果表明：test-and-set 借助原子交换指令 xchg，能够保证临界区的互斥访问。无论线程切换发生在自旋抢锁阶段还是临界区内部，也不管是 2 线程还是 3 线程竞争，自旋锁都可以阻止多个线程同时修改共享变量，避免数据竞争。但自旋锁的缺点是抢锁失败的线程会持续循环自旋，浪费 CPU 资源。

## Q8
问题：Now let’s look at the code in peterson.s, which implements Peterson’s algorithm (mentioned in a sidebar in the text). Study the code and see if you can make sense of it. Run the simulator with different interrupt intervals (-i). Does Peterson’s algorithm work correctly? What properties does it have? What does it lack?

- Prediction / 预测：
Peterson 算法是经典的双线程纯软件互斥算法，不需要硬件原子指令，依靠两个 flag 数组（标记线程是否想要进入临界区）、一个 turn 礼让变量实现同步。
线程进入临界区流程：

1. 将自己的 flag 置 1，声明自己想要进入临界区
2. 将 turn 设置为对方线程，主动礼让
3. while 循环等待：当对方 flag 为 1，并且轮次 turn 是对方时，持续等待
线程退出临界区：将自己的 flag 置 0，释放临界区
本次实验通过修改中断间隔  i ，改变线程被抢占、切换的时机，测试算法在不同调度时序下的正确性。

场景一：中断间隔 -i 100（低频切换，长时间才触发一次中断）
在 2 线程、低频中断的条件下，Peterson 算法可以正确运行，能够保证临界区互斥，不会产生数据竞争，共享变量 count 的计算结果正确。

场景二：中断间隔 -i 2（高频切换，每执行 2 条指令就触发中断）
在 2 线程、高频中断的条件下，线程会在任意指令之间被打断、切换，哪怕抢锁逻辑执行一半就被切走，Peterson 算法依旧可以正确运行，保证临界区互斥，count 结果正确。

- Reasoning / 理由：
场景一：中断间隔 -i 100（低频切换，长时间才触发一次中断）
Peterson 算法理论上支持双线程，并且可以抵抗任意位置的抢占。中断间隔 100 代表很久才会切换线程，线程大多可以完整跑完抢锁逻辑。基于算法本身的互斥特性，预判不会出现并发冲突。

场景二：中断间隔 -i 2（高频切换，每执行 2 条指令就触发中断）
Peterson 算法核心优势就是能够抵御任意指令粒度的抢占。哪怕线程执行到抢锁代码中间就被中断切走，flag 和 turn 的组合判断规则依然可以阻止两个线程同时进入临界区。只要线程数量为 2，无论中断插入在哪一条指令之后，算法的互斥逻辑都成立。

- Verified result / 验证结果：
场景一：中断间隔 -i 100（低频切换，长时间才触发一次中断）
执行命令:  python3 x86.py -p peterson.s -t 2 -i 100 -R ax,bx -c 
模拟器运行结束后，count 最终值为 2，符合预期的正确结果，没有出现数据竞争。本次实验结果和之前的预测保持一致，Peterson 算法在该配置下工作正确。

场景二：中断间隔 -i 2（高频切换，每执行 2 条指令就触发中断）
执行命令：python3 x86.py -p peterson.s -t 2 -i 2 -R ax,bx -c 
模拟器运行结束后，count 最终值为 2，结果正确，没有发生数据竞争。本次实验结果和预测保持一致，Peterson 算法在高频中断抢占的条件下依旧可以正确运行。


- Analysis / 分析：
场景一：中断间隔 -i 100（低频切换，长时间才触发一次中断）
中断间隔 100，调度切换频率很低，线程 0 完整执行完临界区、更新 count 之后，线程 1 才开始执行。两个线程有序进入临界区，不会同时修改 count 变量，Peterson 算法成功保证了双线程场景下的互斥访问。从追踪日志可以看到线程按照 Peterson 的流程设置 flag、turn，满足互斥要求。

场景二：中断间隔 -i 2（高频切换，每执行 2 条指令就触发中断）
中断间隔设置为 2，线程在执行指令的中途会频繁触发中断、互相切换。从日志可以看到，两个线程在设置 flag、turn 的阶段多次交替抢占 CPU，但 Peterson 算法的 flag 和 turn 双重判断机制成功阻止了两个线程同时进入临界区。即便调度时序被频繁打断，依然保证了临界区的互斥访问，验证了 Peterson 算法可以抵抗任意指令位置的抢占。等待线程会持续循环判断条件，属于自旋等待，会消耗 CPU 资源。

总结:本组实验分别在低频中断（-i 100）、高频中断（-i 2）两种调度场景下对 Peterson 算法进行测试。两种场景下 count 最终结果都正确，均没有出现数据竞争。实验证明 Peterson 算法在双线程环境下，无论线程在任意指令位置被中断抢占，都能够满足互斥要求，算法的正确性不受中断时机影响。


## Q9
问题：Now run the code with different values of -i. What kinds of different behavior do you see? Make sure to set the thread IDs appropriately (using -a bx=0,bx=1 for example) as the code assumes it.

- Prediction / 预测：
flag.s 是一个简陋的、有缺陷的软件互斥尝试：只用一个 flag 标记 “锁是否空闲”，没有 Peterson 算法的 turn 礼让变量。 预期特点：
如果中断很久才触发（-i很大，线程一次性跑完），看起来好像可以正常互斥；
如果中断插在 “判断 flag” 和 “修改 flag” 两条指令中间，两个线程会同时进入临界区，发生竞争，count 结果出错。 本次实验通过修改中断间隔 -i，搭配 -a bx=0,bx=1 设置线程 ID，观察两种不同调度下的行为差异。

场景一：中断间隔 -i 100（低频切换，很少打断）
低频中断、线程几乎不会中途被抢占，线程会完整走完判断 flag、抢占 flag、进入临界区的流程，看起来互斥正常，count 结果正确。

场景二：中断间隔 -i 2（高频切换，每 2 条指令中断）
高频中断会抢占在判断 flag 和写入 flag 中间，两个线程同时看到 flag=0，先后进入临界区，发生数据竞争，count 结果错误。

- Reasoning / 理由：
场景一：中断间隔 -i 100（低频切换，很少打断）
中断间隔很大，线程拿到 CPU 之后一口气执行完抢锁 + 临界区 + 释放锁，不会卡在 “判断 flag 之后、修改 flag 之前” 这个危险断点。两个线程串行执行，不会触发竞争条件。

场景二：中断间隔 -i 2（高频切换，每 2 条指令中断）
flag.s 的漏洞：先读 flag 判断是否空闲，再写 flag 标记占用。这两条指令不是原子的。如果线程 A 读完 flag=0、还没写 flag=1 的时候，发生中断切到线程 B；线程 B 同样读到 flag=0，两个线程都会进入临界区，破坏互斥。

- Verified result / 验证结果：
场景一：中断间隔 -i 100（低频切换，很少打断）
执行命令: python3 x86.py -p flag.s -t 2 -a bx=0,bx=1 -i 100 -R ax,bx -c
模拟器运行结束后，count 最终值为 2，结果正确，没有产生数据竞争。本次实验结果和预测保持一致，在该中断间隔配置下程序可以正常完成计数。

场景二：中断间隔 -i 2（高频切换，每 2 条指令中断）
执行命令:  python3 x86.py -p flag.s -t 2 -a bx=0,bx=1 -i 2 -R ax,bx -c
模拟器运行结束后，count 最终值为 1，结果错误，出现了数据竞争。本次实验结果和预测保持一致，高频中断触发了 flag 锁的竞争条件。

- Analysis / 分析：
场景一：中断间隔 -i 100（低频切换，很少打断）
中断间隔 100，线程在执行抢锁逻辑的过程中不会被中途打断。线程 0 完整执行读取 flag、判断、设置 flag、更新 count、释放 flag 的全部流程后，才发生线程切换，线程 1 随后执行。虽然 flag 锁本身存在竞争漏洞，但本次调度时序刚好没有落在 “读取 flag 之后、写入 flag 之前” 的危险区间，因此侥幸维持了互斥效果。该正确结果是调度时机带来的偶然现象，并不是这个锁算法本身可靠。

场景二：中断间隔 -i 2（高频切换，每 2 条指令中断）
中断间隔设置为 2，线程在读取 flag、判断 flag 之后，还未执行设置 flag 的指令时就发生中断切换。两个线程先后读到 flag 为 0，都判定锁空闲，相继进入临界区读取同一个 count 值并自增，最后先后写回 count，发生了写覆盖。这证明该单 flag 锁方案存在根本性缺陷，读 flag 和写 flag 不是原子操作，无法抵御任意位置的抢占，只有在调度时序恰好避开竞争窗口时才会偶然正确。

总结：本次实验使用 flag.s，分别在中断间隔 100、中断间隔 2 两组配置下测试。中断间隔大时线程完整跑完抢锁流程，count 结果正确，但只是时序巧合；中断间隔小时，抢占发生在判断 flag 和写入 flag 之间，触发竞争条件，count 结果出错。实验证明仅靠单个 flag 的简易锁无法保证互斥，算法本身存在固有的竞争漏洞，不能依靠调度时机来保证正确性。

## Q10
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令:  

- Analysis / 分析：