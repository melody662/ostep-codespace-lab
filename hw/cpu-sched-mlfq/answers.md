# OSTEP Ch.8 MLFQ Homework Answers

## Q1
- Prediction / 预测：  
执行命令：python3 mlfq.py -s 2026 -j 3
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  12 - ioFreq   5
  Job  1: startTime   0 - runTime  51 - ioFreq   8
  Job  2: startTime   0 - runTime  11 - ioFreq   3

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
总共有 3 个任务，3 层 MLFQ 队列（队列 2 最高优先级，队列 1 次之，队列 0 最低），每一层：allotment=1，quantum=10，boost=0，ioTime=5，stayAfterIO=False、iobump=False。
Job0：到达 0，需要 CPU 12，每跑 5 个 CPU tick 触发 I/O
Job1：到达 0，需要 CPU 51，每跑 8 个 CPU tick 触发 I/O
Job2：到达 0，需要 CPU 11，每跑 3 个 CPU tick 触发 I/O
预测执行顺序： 三个任务同时在 t=0 进入系统，全部进入最高优先级队列 2。调度器永远优先选高优先级队列队首任务。
1.Job2 最先调度：它每跑 3 个 CPU tick 就发起 I/O，I/O 阻塞 5 个时间单位；I/O 结束后回到当前优先级队列尾部。它 CPU 总需求只有 11，I/O 频繁，大概率最先完成。
2.Job0 其次调度：每跑 5 个 CPU tick 触发 I/O，CPU 需求 12，I/O 频率低于 Job2，会在 Job2 之后完成。
3.Job1 是 CPU 密集型长任务，CPU 需求 51，每 8tick 才一次 I/O；在高层队列用完 allotment 后逐步降级到队列 1、队列 0；因为没有 boost，降级后不会自动抬回高优先级，长期在低优先级缓慢运行，最后完成。
响应时间预测：三个任务同时到达，第一个被调度的 Job2 响应时间为 0；Job0、Job1 响应时间大于 0。 周转时间预测：Job2 < Job0 < Job1。

- Reasoning / 理由：1.调度规则：新任务进入最高优先级队列 2；调度器从最高优先级向低查找就绪队列。每层参数：allotment=1，quantum=10。任务在一层用完 1 个时间片配额（allotment=0）就向下降级一层。
2.I/O 规则：stayAfterIO=False，发起 I/O 时会消耗当前层级配额；I/O 结束后加入当前队列尾部，不会插队（iobump=False）；I/O 期间任务阻塞，让出 CPU。
3.任务特性：
Job2：ioFreq=3，I/O 最频繁，每次跑很短时间就阻塞，它的 CPU 总工作量最小（11），所以最快结束。
Job0：ioFreq=5，CPU 工作量 12，工作量略大于 Job2、I/O 频率更低，排在第二位完成。
Job1：runTime=51，是长任务，ioFreq=8，I/O 很少；在高层队列快速耗尽配额不断降级，落到最低优先级队列 0 之后，只有高优先级队列为空时才能分到 CPU，没有 boost 机制，无法回到高层，周转时间最长。
没有 boost（boost=0），不存在优先级提升，长任务一旦降级就停留在低层，容易被 I/O 密集的短任务抢占。
- Verified result / 验证结果：仿真参数：3 个队列，队列 2 最高优先级，每一层allotment=1、quantum=10，boost=0，ioTime=5，stayAfterIO=False，iobump=False。 任务：
Job0：startTime=0，runTime=12，ioFreq=5
Job1：startTime=0，runTime=51，ioFreq=8
Job2：startTime=0，runTime=11，ioFreq=3
统计结果：
Job 0：response = 0，turnaround = 37
Job 1：response = 5，turnaround = 96
Job 2：response = 13，turnaround = 41 平均响应时间：6.00，平均周转时间：58.00 完成顺序：Job0（t=37）→ Job2（t=41）→ Job1（t=96）

- Analysis / 分析：整体趋势上，本次预测是正确的：长 CPU 任务 Job1 最终最晚完成，周转时间远大于另外两个短任务；I/O 密集的短任务会优先得到高优先级调度，长任务持续降级后被压制在最低优先级队列，没有 boost 机制，无法回到高层。 但是预测存在一处关键遗漏：我之前预测 Job2 最先完成，实际仿真里 Job0 最先结束。 原因在于队列初始化入队顺序：三个任务同时在 t=0 到达，按 0、1、2 的顺序加入最高优先级队列 2，队列是 FIFO。调度器优先取队首 Job0 先运行，Job0 先拿到 CPU，它前 5 个 tick 连续运行直到触发 I/O；而 Job2 排在队列末尾，等到 t=13 才第一次获得 CPU，所以 Job2 的响应时间达到 13，晚于 Job0 和 Job1，因此 Job0 先完成。我之前只考虑了 I/O 频率和任务总工作量，忽略了初始就绪队列的入队顺序对最先调度任务的影响。
其余的 MLFQ 行为符合预期：
1.任务在当前层级用完allotment=1配额后，就会向更低优先级队列降级。Job1 在高层配额耗尽后降到队列 1，之后继续消耗配额降到队列 0，之后一直停留在最低优先级运行。
2.I/O 规则：stayAfterIO=False，发起 I/O 会消耗当前层级配额；iobump=False，I/O 完成后加到队列尾部，不会插队抢占。每次 I/O 阻塞 5 个时间单位，阻塞期间 CPU 可以调度其他就绪任务。
3.没有 boost（boost=0），任务一旦降级，没有机制自动抬回最高优先级，长任务 Job1 落到最低优先级后，只有高层队列为空时才能被调度，周转时间显著拉长。
MLFQ 的核心优势在这里体现：I/O 密集型短任务可以在高层队列持续获得调度机会，只要在耗尽本层配额前频繁触发 I/O 让出 CPU，就不容易降级；而 CPU 密集型长任务会不断耗尽配额、逐级下沉，优先级越来越低，实现了 “优先短任务、优先 I/O 密集任务” 的效果。


## Q2
- Prediction / 预测：
执行命令：python3 mlfq.py -s 2027 -j 3 -B 50 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 50
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  11 - ioFreq   5
  Job  1: startTime   0 - runTime   2 - ioFreq   3
  Job  2: startTime   0 - runTime  41 - ioFreq   9

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
配置：3 层 MLFQ 队列，队列 2 优先级最高，队列 1 次之，队列 0 最低；每层 allotment=1、quantum=10；boost=50（每经过 50 个时间单位，所有就绪任务提升回最高优先级队列 2）；ioTime=5，stayAfterIO=False，iobump=False。
任务信息：

- Job0：startTime=0，runTime=11，ioFreq=5
- Job1：startTime=0，runTime=2，ioFreq=3
- Job2：startTime=0，runTime=41，ioFreq=9

预测：
Job1 是工作量最小的短任务，会最先完成；其次是 Job0；Job2 是长任务，总 CPU 需求最大，最后完成。
响应时间：最先被调度的任务响应时间为 0，另外两个任务响应时间大于 0。
周转时间顺序：Job1 < Job0 < Job2。
boost 机制会在 t=50 触发一次全局优先级提升，所有就绪任务被送回最高优先级队列 2；Job2 如果在 50 时刻还没跑完，会被重新抬回高层，不再一直卡在最低优先级，相比无 boost 的版本，Job2 的周转时间会缩短。

- Reasoning / 理由：1. 基础 MLFQ 规则：新任务进入最高优先级队列 2；调度器优先从高优先级队列取任务；每层 allotment=1，任务耗尽本层配额就向下降级；stayAfterIO=False，发起 I/O 会消耗当前层级配额；iobump=False，I/O 结束后回到当前队列尾部，不插队。I/O 触发后任务阻塞 5 个时间单位，CPU 调度其他就绪任务。
2. 任务特性：
   - Job1：仅需要 2 个 CPU 时间，工作量极小，哪怕 I/O 频率为 3，它在耗尽配额前就会完成，是最快结束的任务。
   - Job0：需要 11 个 CPU 时间，每 5 个 CPU tick 触发 I/O，属于中等工作量、I/O 比较频繁的任务，不容易快速降级，排在第二位完成。
   - Job2：需要 41 个 CPU 时间，是长任务，每 9 个 CPU tick 才一次 I/O，更容易耗尽配额逐级下沉到低层队列。
3. boost（优先级捐赠）机制：boost=50，系统每 50 个时间单位，把所有就绪任务重置到最高优先级队列。这个机制用来防止长任务饥饿。如果 Job2 在 t=50 时仍然就绪，会被抬回队列 2，重新获得高优先级调度机会，避免永久被压制在最低优先级，所以它的周转时间会比 boost=0 的场景更好。
4. 初始三个任务同时到达 t=0，按照模拟器的入队顺序进入最高优先级队列，FIFO 调度。
- Verified result / 验证结果：仿真参数：3 层队列，队列 2 优先级最高，每层 allotment=1、quantum=10；boost=50，ioTime=5，stayAfterIO=False，iobump=False。
任务：
- Job0：startTime=0，runTime=11，ioFreq=5
- Job1：startTime=0，runTime=2，ioFreq=3
- Job2：startTime=0，runTime=41，ioFreq=9

统计结果：
- Job 0：response = 0，turnaround = 31
- Job 1：response = 5，turnaround = 7
- Job 2：response = 7，turnaround = 68
平均响应时间：4.00，平均周转时间：35.33
完成顺序：Job1（t=7）→ Job0（t=31）→ Job2（t=68）

- Analysis / 分析：本次预测整体正确：任务完成顺序 Job1 < Job0 < Job2与仿真结果一致；短任务 Job1 最先结束，长任务 Job2 最后结束；t=50 触发 boost，将当时就绪的 Job2 抬回最高优先级队列 2，避免长任务永久饥饿，相比无 boost 场景，Job2 不会一直停留在最低优先级，验证了 boost 机制的作用。
本次预测没有严重的逻辑错误，但存在一处细节上的忽略：初始就绪队列是 FIFO，三个任务 t=0 同时到达，按 0、1、2 顺序入队，因此最先运行的是 Job0，Job1 在 t=5 才得到 CPU，所以 Job1 的响应时间不是 0，而是 5。我之前只判断了完成顺序，没有考虑初始入队顺序对各个任务响应时间的影响。
其余 MLFQ 行为符合预期：
1. 配额降级规则：任务耗尽当前层级 allotment=1 配额后，向更低优先级队列降级。Job2 在 t=21 耗尽队列 2 配额降到队列 1，后续继续消耗配额下沉到队列 0；直到 t=50 触发 boost，被重新提升至队列 2，重新获得高优先级调度机会。
2. I/O 规则：stayAfterIO=False，发起 I/O 会消耗当前层级配额；iobump=False，I/O 完成后放回当前队列尾部，不会插队抢占 CPU；I/O 阻塞时长固定为 5 个时间单位，阻塞期间 CPU 调度其他就绪任务或者空闲。
3. Boost 机制效果：boost=50 是周期性全局提升，只对就绪状态的任务生效。t=50 时 Job2 处于就绪状态，因此被送回最高优先级；如果任务正在 I/O 阻塞，则不会被 boost。这个机制解决了 MLFQ 原生的长任务饥饿问题，让长时间运行的任务可以周期性回到高层，获得更多 CPU 时间。
4. MLFQ 的设计目标体现：I/O 密集、短任务优先被服务。Job1 总 CPU 需求只有 2，拿到 CPU 后很快完成；Job0 属于中等工作量 I/O 密集任务；Job2 是长任务，正常运行时会不断降级，依靠 boost 机制重新拿到高优先级。

## Q3
- Prediction / 预测：
执行命令：python3 mlfq.py -s 2028 -j 2 -S 
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO True
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  36 - ioFreq   2
  Job  1: startTime   0 - runTime   3 - ioFreq   4

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
配置：3 层 MLFQ 队列，队列 2 优先级最高，队列 1 次之，队列 0 最低；每层 allotment=1、quantum=10；boost=0；ioTime=5；stayAfterIO=True；iobump=False。
任务：

- Job0：startTime=0，runTime=36，ioFreq=2
- Job1：startTime=0，runTime=3，ioFreq=4

预测：
Job1 总 CPU 需求更小，会优先完成；Job0 是长任务，最后完成。周转顺序：Job1 < Job0。
stayAfterIO=True 是关键改动：任务发起 I/O 时不会消耗当前队列的 allotment 配额，I/O 完成后仍然留在当前优先级队列，不会因为 I/O 而丢失本层剩余配额。
Job0 每 2 个 CPU 时间就触发 I/O，属于高频 I/O 任务；只要它没有耗尽本层 allotment，每次 I/O 回来都留在当前高层，不容易降级。Job1 每 4 个 CPU 时间触发 I/O，总 CPU 只有 3，在第一次触发 I/O 前就可以运行完毕。
因为 boost=0，一旦某个任务耗尽一层配额，就会永久降级到更低优先级，没有机会自动抬升。
初始两个任务同时在 t=0 到达，按 0、1 顺序入队到最高优先级队列 2，FIFO 调度，Job0 最先拿到 CPU。

- Reasoning / 理由：1. 基础 MLFQ 规则：新任务进入最高优先级队列 2；调度器优先选择高优先级队列中的就绪任务；每层allotment=1，任务在当前层级连续用完配额才会向低优先级队列降级；iobump=False，I/O 完成后放到当前队列尾部，不插队。
2. stayAfterIO=True的特殊规则：和之前stayAfterIO=False不同，执行 I/O 不会消耗当前层级的 allotment 配额。任务发起 I/O、进入阻塞，配额保留；I/O 结束回到就绪队列时，仍然在原来的优先级队列，配额不变。这对频繁 I/O 的任务非常友好，高频 I/O 任务不容易降级。
3. 任务特性分析：
   - Job0：runTime=36，ioFreq=2，每跑 2 个 CPU 时间就发起 I/O。它每次 I/O 都不消耗配额，只要没有连续跑完 10 个 tick 耗尽 allotment，会一直停留在高层队列。
   - Job1：runTime=3，ioFreq=4，只需要 3 个 CPU 时间，在积累到 4 个 tick 触发 I/O 之前就可以完成，是短任务。
4. boost=0，没有周期性优先级提升机制。如果任务耗尽配额下沉到低层，就会一直停留在低层，存在饥饿风险。但在这个场景里 Job0 频繁 I/O，配额被保留，不容易下沉。
5. 初始就绪队列 FIFO：t=0 同时到达，入队顺序 Job0、Job1，所以 Job0 最先获得 CPU。

- Verified result / 验证结果：仿真参数：3 层队列，队列 2 优先级最高，每层 allotment=1、quantum=10；boost=0，ioTime=5，stayAfterIO=True，iobump=False。
任务：
- Job0：startTime=0，runTime=36，ioFreq=2
- Job1：startTime=0，runTime=3，ioFreq=4

统计结果：
- Job 0：response = 0，turnaround = 121
- Job 1：response = 2，turnaround = 5
平均响应时间：1.00，平均周转时间：63.00
完成顺序：Job1（t=5）→ Job0（t=121

- Analysis / 分析：本次预测整体正确：任务完成顺序 Job1 < Job0和仿真结果一致；stayAfterIO=True 生效，Job0 每次发起 I/O 不会消耗本层配额，I/O 结束后仍然留在最高优先级队列 2，全程没有降级；boost=0，没有全局优先级提升，但是因为 Job0 高频 I/O，始终无法耗尽队列 2 的 allotment，所以一直停留在高层，验证了 stayAfterIO=True 对 I/O 密集型任务的优待效果。

本次预测存在一处细节遗漏：虽然预判了 Job0 会留在最高优先级，但没有精确预判 Job1 的响应时间。初始 FIFO 顺序 Job0 先运行，Job0 在 t0-t2 运行、t2 触发 I/O，CPU 才切换给 Job1，因此 Job1 的响应时间是 2，不是 0。

其余现象符合 MLFQ 规则：

1. stayAfterIO=True 核心效果：任务发起 I/O 时，保留当前层级的 allotment 配额，I/O 阻塞结束后回到原优先级队列。Job0 每跑 2 个 CPU 时间就发起 I/O，远小于 quantum=10，永远耗不完队列 2 的配额，全程都在队列 2 运行，不会下沉到队列 1、队列 0。这是和stayAfterIO=False最大的区别，这个策略专门优待频繁 I/O 的交互型任务。
2. I/O 阻塞时长固定为 5 个时间单位，Job0 每次 I/O 期间 CPU 空闲，没有其他就绪任务可以调度。
3. iobump=False：I/O 完成后放到队列尾部，不是插队到队首；这里只有 Job0 一个就绪任务，所以体现不出插队差异。
4. 任务行为对照：Job1 只需要 3 个 CPU 时间，拿到 CPU 后连续运行 3 个 tick 在 t=5 完成，它还没到 ioFreq=4 就已经结束，不会触发 I/O。
5. 饥饿角度：在这个配置下，Job0 是 I/O 密集任务，靠stayAfterIO=True持续占据高层；如果是 CPU 密集长任务，在 boost=0、stayAfterIO=True 下依然会耗尽配额往下降级，存在饥饿风险。


## Q4
- Prediction / 预测：
执行命令：python3 mlfq.py -s 2029 -j 2 -I 
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump True


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  72 - ioFreq   5
  Job  1: startTime   0 - runTime  92 - ioFreq   7

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
配置：3 层 MLFQ 队列，队列 2 优先级最高，队列 1 次之，队列 0 最低；每层 allotment=1、quantum=10；boost=0；ioTime=5；stayAfterIO=False；iobump=True。
任务：
- Job0：startTime=0，runTime=72，ioFreq=5
- Job1：startTime=0，runTime=92，ioFreq=7
预测：
两个都是长时间运行、会反复触发 I/O 的任务。iobump=True是核心：任务 I/O 完成之后，会被放回当前队列的队首，优先被调度；stayAfterIO=False，触发 I/O 会消耗本层的 allotment 配额。
两个任务一开始都在最高优先级队列 2 运行。Job0 每跑 5 个 CPU tick 就发起 I/O，Job1 每跑 7 个 CPU tick 发起 I/O，都小于 quantum=10。因为 iobump 开启，I/O 结束后直接插队到队首，更容易持续抢占 CPU。
Job0 的 I/O 触发间隔更短，会更频繁地利用 iobump 插队，相比 Job1 更容易拿到 CPU；但两个任务总 CPU 时间都很大，Job0 总工作量更小，Job0 会先完成，Job1 后完成，周转顺序：Job0 < Job1。
boost=0，没有周期性抬升优先级；如果某个任务把一层 allotment 耗尽，就会降级到更低优先级。

- Reasoning / 理由：
1. 基础 MLFQ 规则：新任务进入最高优先级队列 2；调度器优先选高优先级队列里的就绪任务；每层 allotment=1，任务在当前层级用完配额就向低优先级队列降级。
2. stayAfterIO=False：任务发起 I/O 的时候，会消耗当前层级的 allotment 配额，I/O 回来之后，配额不会保留，配额已经被消耗。
3. iobump=True（本实验关键参数）：和 iobump=False 放到队尾不一样，I/O 完成，任务就绪后，插入到当前优先级队列的队首，可以插队，优先被调度，这是用来优待 I/O 密集任务的机制。
4. 任务特性：
   - Job0：runTime=72，ioFreq=5，连续跑 5 个 CPU 时间就 I/O；I/O 阻塞 5 个时间单位。I/O 结束插队到队首，抢占 CPU 的机会更多。
   - Job1：runTime=92，ioFreq=7，连续跑 7 个 CPU 时间才 I/O；总 CPU 时长更长，完成更晚。
5. 初始 t=0 两个任务同时到达，按 0、1 顺序入队队列 2，FIFO，Job0 最先拿到 CPU。
6. 两个任务单次连续 CPU 时间都小于 quantum=10，不会因为时间片到而被抢占；抢占主要来自 I/O 完成后的 iobump 插队。
7. boost=0，没有全局优先级提升，一旦耗尽配额下沉低层，就只能在低层运行，无法自动回到高层。

- Verified result / 验证结果：仿真参数：3 层队列，队列 2 优先级最高，每层 allotment=1、quantum=10；boost=0，ioTime=5，stayAfterIO=False，iobump=True。
任务：
- Job0：startTime=0，runTime=72，ioFreq=5
- Job1：startTime=0，runTime=92，ioFreq=7
统计结果：
- Job 0：response = 0，turnaround = 181
- Job 1：response = 5，turnaround = 194
平均响应时间：2.50，平均周转时间：187.50
完成顺序：Job0（t=181）→ Job1（t=194）

- Analysis / 分析：本次预测整体正确：任务完成顺序 Job0 < Job1 和仿真结果一致；iobump=True 生效，I/O 完成后任务插入当前队列队首，获得优先调度；stayAfterIO=False，每次发起 I/O 都会消耗本层 allotment 配额；boost=0 没有优先级抬升，两个任务在不断耗尽配额后，依次从队列 2 降级到队列 1、最后下沉到最低优先级队列 0，验证了 iobump 对 I/O 密集任务的优待机制。
本次预测存在一处细节遗漏：虽然预判了 iobump 可以插队抢占 CPU，但没有充分意识到，iobump 只是在同优先级队列内部插队，不能阻止配额耗尽带来的降级。两个任务反复触发 I/O、持续消耗 allotment，最终都会下沉到最低优先级队列 0，之后只能在最低优先级里交替运行，不再能回到高层。我之前只重点关注插队抢占，低估了配额持续消耗带来的逐级降级效果。
其余现象符合 MLFQ 规则：
1. stayAfterIO=False：任务发起 I/O 时，消耗当前层级的 allotment 配额，配额不会保留。Job0 每 5 个 CPU tick 触发 I/O、Job1 每 7 个 CPU tick 触发 I/O，每次 I/O 都会消耗配额，配额用完就降级。
2. iobump=True 的作用：I/O 阻塞结束就绪后，放到**当前优先级队列队首**，优先于同队列其他任务调度。这个机制让 I/O 密集任务更容易拿到 CPU，但它**不能提升优先级**，只是同优先级内插队。
3. 降级过程：Job0 先耗尽队列 2 配额，降到队列 1；之后 Job1 也耗尽队列 2 配额降到队列 1；后续二者继续消耗配额，相继下沉到队列 0，之后全程在最低优先级运行。
4. 响应时间：Job0 初始最先运行，响应时间 0；Job1 等到 t=5，Job0 第一次触发 I/O 阻塞后才拿到 CPU，响应时间为 5。
5. 饥饿风险：boost=0，一旦下沉到低层，没有任何机制把任务抬回高层。本实验里两个任务都下沉到队列 0，只能在最低优先级交替调度；如果有一个 CPU 密集长任务，会被持续压制，发生饥饿。
6. 任务工作量影响：Job0 总 CPU 时间 72，小于 Job1 的 92，所以先完成，和预测的周转顺序一致。

## Q5
- Prediction / 预测：
执行命令：python3 mlfq.py -s 2030 -j 3 -n 2 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 2
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  29 - ioFreq   4
  Job  1: startTime   0 - runTime  50 - ioFreq   5
  Job  2: startTime   0 - runTime  46 - ioFreq   4

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
配置：一共 2 层队列，队列 1 优先级更高，队列 0 优先级更低；两层队列 allotment=1，quantum=10；boost=0，ioTime=5，stayAfterIO=False，iobump=False。
任务：
- Job 0：startTime=0，runTime=29，ioFreq=4
- Job 1：startTime=0，runTime=50，ioFreq=5
- Job 2：startTime=0，runTime=46，ioFreq=4
预测：
三个作业同时在 t=0 到达，全部进入最高优先级队列 1。所有任务每运行一小段 CPU 就发起 I/O，I/O 会占用 5 个时间单位。
stayAfterIO=False：每次发起 I/O，都会消耗当前队列的 allotment 配额；iobump=False：I/O 完成后，任务放回当前队列队尾，不会插队优先运行。boost=0，没有全局优先级提升机制。
Job0、Job2 ioFreq=4，每运行 4 个 CPU 时间就触发 I/O；Job1 ioFreq=5，每运行 5 个 CPU 时间触发 I/O。三者单次连续 CPU 时长都小于 quantum=10，不会因为时间片耗尽被抢占，只会因为主动 I/O 阻塞让出 CPU。
所有任务反复消耗 allotment，配额耗尽后会从队列 1 降级到队列 0，降级之后无法回到高层队列。
总 CPU 工作量：Job0 (29) < Job2 (46) < Job1 (50)，结合 I/O 带来的阻塞、队列尾调度的特性，完成顺序大概率 Job0 最先完成，然后 Job2，最后 Job1。
Job0 最先获得 CPU，响应时间为 0；Job1、Job2 需要等待前面任务让出 CPU，响应时间大于 0。

- Reasoning / 理由：
1. 基础 MLFQ 规则：新到达任务进入最高优先级队列 1；调度优先选择高优先级队列；同队列内部 FIFO；每层 allotment=1，配额用完就降级到低一级队列。
2. stayAfterIO=False：任务发起 I/O 时，消耗当前层级的 allotment，I/O 结束后配额不会恢复。每一次 I/O 都会消耗配额，多次 I/O 后配额耗尽，触发降级。
3. iobump=False：I/O 完成、任务重新就绪时，放到当前优先级队列的队尾，不能插队；必须等队列前面所有就绪任务调度完，才能再次拿到 CPU。I/O 密集任务在这里没有优待。
4. 任务 I/O 特征：
   - Job0：每跑 4 个 CPU 时间就 I/O；
   - Job1：每跑 5 个 CPU 时间才 I/O；
   - Job2：每跑 4 个 CPU 时间就 I/O；
   三者单次连续 CPU 时间都小于 quantum=10，不会触发时间片抢占，只有 I/O 阻塞才主动让出 CPU。
5. boost=0：没有周期性的优先级重置，任务一旦降级到队列 0，就永久停留在低优先级队列，无法回到队列 1，存在饥饿风险。
6. 初始状态：t=0 三个任务同时到达，进入队列 1，初始顺序 Job0 → Job1 → Job2。
7. 总 CPU 需求决定大体先后：Job0 总 CPU 时间最短，理论上最先结束；Job1 总 CPU 时间最长，最后结束。

- Verified result / 验证结果：仿真参数：2 层队列，队列 1 优先级更高，队列 0 优先级更低；两层队列 allotment=1，quantum=10；boost=0，ioTime=5，stayAfterIO=False，iobump=False。
任务：
- Job0：startTime=0，runTime=29，ioFreq=4
- Job1：startTime=0，runTime=50，ioFreq=5
- Job2：startTime=0，runTime=46，ioFreq=4
统计结果：
- Job 0：response = 0，turnaround = 98
- Job 1：response = 4，turnaround = 117
- Job 2：response = 9，turnaround = 137
平均响应时间：4.33，平均周转时间：117.33
完成顺序：Job0（t=98）→ Job1（t=117）→ Job2（t=137）

- Analysis / 分析：本次预测整体正确：预测的完成顺序 Job0 最先完成、Job1 最后完成和仿真结果一致；对stayAfterIO=False、iobump=False、boost=0、配额耗尽降级的规则判断都符合实际运行轨迹。
预测存在一处细节遗漏：我之前预判顺序是 Job0 → Job2 → Job1，但实际仿真里 Job1 先于 Job2 完成。原因是 Job2 和 Job0 一样 ioFreq=4，I/O 触发更频繁，I/O 阻塞带来的等待次数更多；Job1 的 ioFreq=5，单次连续 CPU 时间更长、I/O 阻塞次数更少，尽管它总 CPU 时间最长，但是更少的 I/O 阻塞让它比 Job2 更早跑完。我之前只对比总 CPU 时长，忽略了I/O 频率带来的额外阻塞开销这个关键因素。
其余现象符合 MLFQ 规则：
1. stayAfterIO=False：每次发起 I/O 都会消耗当前层级的 allotment 配额，配额不会保留。每个任务在队列 1 里反复消耗配额，配额用完就降级到队列 0。一旦降级，boost=0 没有重置机制，任务永久停留在低优先级队列 0。
2. iobump=False：I/O 完成就绪后，任务放回当前队列队尾，遵循 FIFO 调度，没有插队特权，I/O 密集任务不会被优待。Job0、Job2 I/O 更频繁，每次 I/O 回来都排到队尾，等待时间被拉长。
3. 响应时间：Job0 最先调度，响应时间 0；Job1 在 t=4，Job0 第一次 I/O 让出 CPU 后开始运行，响应时间 4；Job2 在 t=9 才得到第一次 CPU，响应时间 9，和 trace 完全吻合。
4. 调度抢占逻辑：所有任务单次连续 CPU 时长都小于 quantum=10，不会因为时间片到期被抢占，只有 I/O 阻塞才主动让出 CPU。
5. 饥饿风险：boost=0，降级后无法回到高层。三个任务先后下沉到队列 0 之后，只能在最低优先级轮流调度，没有机会回到高优先级队列 1。


## Q6
- Prediction / 预测：
执行命令：python3 mlfq.py -s 2031 -j 3 -q 5 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is   5
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is   5
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is   5
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  66 - ioFreq   3
  Job  1: startTime   0 - runTime  77 - ioFreq   8
  Job  2: startTime   0 - runTime  44 - ioFreq   6

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
配置：一共 3 层队列，优先级：队列 2（最高）> 队列 1 > 队列 0（最低）；三层队列 allotment=1，quantum=5；boost=0，ioTime=5，stayAfterIO=False，iobump=False。
任务：

- Job 0：startTime=0，runTime=66，ioFreq=3
- Job 1：startTime=0，runTime=77，ioFreq=8
- Job 2：startTime=0，runTime=44，ioFreq=6

预测：
三个作业在 t=0 同时到达，全部进入最高优先级队列 2。
stayAfterIO=False：每次发起 I/O，都会消耗当前队列的 allotment 配额；iobump=False：I/O 完成就绪后放回当前队列队尾，不能插队。boost=0，没有全局优先级提升，配额耗尽后逐级降级（2→1→0），降级后无法回到更高优先级队列。
Job0 ioFreq=3，每运行 3 个 CPU 时间就触发 I/O，I/O 最频繁；Job2 ioFreq=6；Job1 ioFreq=8，单次连续 CPU 时间最长，I/O 最少。
所有任务单次连续 CPU 时长都小于 quantum=5，不会因为时间片耗尽抢占，只会主动 I/O 阻塞让出 CPU。
总 CPU 需求：Job2 (44) < Job0 (66) < Job1 (77)。Job0 I/O 非常频繁，每次 I/O 回来都排队尾，额外阻塞开销很大；Job1 I/O 间隔最长，I/O 阻塞次数最少。
整体预判完成顺序：Job2 最先完成，其次 Job0，最后 Job1。
Job0 最先拿到 CPU，响应时间为 0；Job1、Job2 需要等待前面任务 I/O 让出 CPU，响应时间大于 0。

- Reasoning / 理由：
1. MLFQ 基础规则：新任务进入最高优先级队列 2；调度优先选高层队列；同队列 FIFO；每层 allotment=1，配额用完就降到下一级队列。
2. stayAfterIO=False：发起 I/O 直接消耗当前层级 allotment，I/O 结束配额不恢复；多次 I/O 消耗配额，触发逐级降级。
3. iobump=False：I/O 完成放到队尾，I/O 密集任务没有调度优待，频繁 I/O 会不断排队，放大等待时间。
4. 任务 I/O 特征：
   - Job0：每跑 3 个 CPU 时间就 I/O，I/O 最密集；
   - Job2：每跑 6 个 CPU 时间 I/O；
   - Job1：每跑 8 个 CPU 时间 I/O，I/O 最少；
   三者单次连续 CPU 时间都小于 quantum=5，不会触发时间片抢占，只有 I/O 阻塞才让出 CPU。
5. boost=0：没有定时 boost 重置优先级，任务一旦降级，永久停留在低优先级，存在饥饿风险。
6. 初始顺序：t=0 三个任务同时进入队列 2，初始调度顺序 Job0 → Job1 → Job2。
7. 两个因素共同决定结束顺序：总 CPU 时长 + I/O 阻塞次数。Job2 总 CPU 最短，优先结束；Job0 虽然总 CPU 少于 Job1，但 I/O 极多，等待开销大，大概率排在 Job2 之后；Job1 总 CPU 最长，即便 I/O 少，最后完成。

- Verified result / 验证结果：仿真参数：3 层队列，优先级队列 2（最高）> 队列 1 > 队列 0（最低）；三层队列 allotment=1，quantum=5；boost=0，ioTime=5，stayAfterIO=False，iobump=False。
任务：
- Job0：startTime=0，runTime=66，ioFreq=3
- Job1：startTime=0，runTime=77，ioFreq=8
- Job2：startTime=0，runTime=44，ioFreq=6
统计结果：
- Job 0：response = 0，turnaround = 232
- Job 1：response = 3，turnaround = 178
- Job 2：response = 8，turnaround = 137
平均响应时间：3.67，平均周转时间：182.33
完成顺序：Job2（t=137）→ Job1（t=178）→ Job0（t=232）

- Analysis / 分析：本次预测大体方向部分正确：正确预判 Job2 最先完成，也正确识别了所有调度规则（逐级降级、stayAfterIO=False、iobump=False、boost=0 无优先级重置、频繁 I/O 带来额外阻塞开销）；但是最终完成顺序的后半段预测出错。
我之前预判顺序是 Job2 → Job0 → Job1，实际仿真顺序是 Job2 → Job1 → Job0。
遗漏的核心原因：Job0 的 ioFreq=3，是三者中 I/O 最密集的任务。每仅仅运行 3 个时间片就要发起一次 5 时长的 I/O，并且每次 I/O 结束就绪后只能放到当前队列队尾排队。虽然 Job0 总 CPU 时间（66）小于 Job1（77），但是它 I/O 次数极多，大量时间都处于 I/O 阻塞 + 排队等待的状态，持续不断地消耗每层队列的 allotment，很快逐级下沉到最低优先级队列 0。一旦进入队列 0，boost=0 无法回到高层，只能在最低优先级和另外两个任务轮流调度，等待时间被极度拉长。
而 Job1 ioFreq=8，I/O 间隔很长，I/O 阻塞次数少，虽然它总 CPU 需求最长，但是它不需要频繁让出 CPU、频繁排队，因此比 Job0 更早跑完。
其余现象符合 MLFQ 规则：
1. stayAfterIO=False：每次发起 I/O 直接消耗当前层级的 allotment 配额，配额不保留。任务在队列 2 配额耗尽降到队列 1，队列 1 配额耗尽降到队列 0，逐级降级。
2. iobump=False：I/O 完成后放到当前队列队尾，没有插队特权。I/O 越频繁的任务，排队次数越多，周转时间恶化越明显，Job0 就是典型例子。
3. 响应时间：Job0 最先调度，响应时间 0；Job0 在 t=3 发起 I/O 让出 CPU，t=3 开始运行 Job1，所以 Job1 响应时间 3；Job1 在 t=7 用完本层配额，t=8 才调度到 Job2，Job2 响应时间 8，和 trace 完全吻合。
4. 抢占逻辑：所有任务单次连续 CPU 运行时长都小于 quantum=5，不会触发时间片到期抢占，只有任务主动发起 I/O 才让出 CPU。
5. 饥饿风险：boost=0，没有周期性 boost 重置优先级。任务降级到队列 0 之后永久停留在最低优先级，只能和其他已经下沉的任务轮流运行。Job0 因为 I/O 密集早早下沉到最低队列，长期处于低优先级调度，周转时间远远高于另外两个任务。

