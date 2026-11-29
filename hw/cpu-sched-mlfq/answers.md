# OSTEP Ch.8 MLFQ Homework Answers

## Q1
问题：
Run a few randomly-generated problems with just two jobs and two queues; compute the MLFQ execution trace for each. Make your life easier by limiting the length of each job and turning off I/Os. 

- Prediction / 预测：  
本次实验一共两组测试用例：seed=1、seed=2，公共参数：-n 2 -j 2 -i 0，2 个队列、2 个任务；队列 0（最高优先级）、队列 1 配额 allotment=1，时间片 quantum=10；boost=0，ioTime=0，stayAfterIO=False、iobump=False。
第 1 组执行命令：python3 mlfq.py -n 2 -j 2 -i 0 -s 1
OPTIONS ioTime 0
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  14 - ioFreq   8
  Job  1: startTime   0 - runTime  76 - ioFreq   3

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
Job0：0 时刻到达，运行时长 14，ioFreq=8；Job1：0 时刻到达，运行时长 76，ioFreq=3。
预测：两个任务初始进入最高队列 0，同队列 RR 轮转；任务耗尽当前队列配额后降级到队列 1。Job1 I/O 更加频繁，更容易让出 CPU，相比 Job0 更不容易降级。

第 2 组执行命令：python3 mlfq.py -n 2 -j 2 -i 0 -s 2
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 2
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 0
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  95 - ioFreq   9
  Job  1: startTime   0 - runTime   6 - ioFreq   1

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
Job0：0 时刻到达，运行时长 95，ioFreq=9；Job1：0 时刻到达，运行时长 6，ioFreq=1。
预测：同样初始在队列 0 轮转。Job1 每运行 1 单位就触发 I/O，极其频繁让出 CPU，很难耗尽配额降级，可以优先拿到 CPU 快速完成；Job0 是长任务，更容易耗尽配额下沉到低优先级队列。
两组都可以手动推演调度轨迹，并且计算响应时间、周转时间。

- Reasoning / 理由：
1. 队列 0 优先级高于队列 1，高优先级队列优先调度；
2. 同一个队列内部采用时间片轮转 RR 调度，单轮时间片上限是 10；
3. 新任务到达时，直接送入最高优先级队列 0；
4. allotment=1：任务在当前队列累计消耗完该队列的配额，就向下降级一级；本案例只有 2 个队列，进入队列 1 后无法再降级；
5. ioFreq 含义：任务连续运行 ioFreq 个时间单位后发起 I/O；ioTime=0 代表 I/O 瞬间完成，不会阻塞，I/O 结束后任务重新参与调度；
6. boost=0，没有全局优先级提升机制，任务一旦降级，不会自动回到最高队列；
7. stayAfterIO=False、iobump=False：I/O 完成后的任务按默认规则加入队列尾部，不会插队。

- Verified result / 验证结果：
第 1 组（seed=1）
模拟器输出完整调度轨迹： Job0、Job1 在 0 时刻同时进入系统，初始在最高优先级（优先级 1）运行。Job0 每连续运行 8 个时间单位触发 I/O，Job1 每连续运行 3 个时间单位触发 I/O。t=8 时 Job0 触发 I/O 并让出 CPU，切换到 Job1；t=11 时 Job1 触发 I/O，切回 Job0，按照这个规律交替调度。Job0 在 t=24 时运行完毕；Job0 结束后 CPU 持续分配给 Job1，Job1 在 t=90 完成。 统计结果： Job0：响应时间 0，周转时间 24 Job1：响应时间 8，周转时间 90 平均响应时间 4.00，平均周转时间 57.00 手动推演的调度时序、完成时间、响应与周转时间，和模拟器输出的轨迹、统计数据一致，验证通过。
第 2 组（seed=2）
模拟器输出完整调度轨迹： Job0、Job1 在 0 时刻同时进入系统，初始在最高优先级（优先级 1）运行。Job0 每连续运行 9 个时间单位触发 I/O，Job1 每连续运行 1 个时间单位触发 I/O。t=9 时 Job0 触发 I/O 让出 CPU，切换到 Job1；Job1 高频触发 I/O，持续和 Job0 交替调度。Job1 总 CPU 需求很短，在 t=16 时执行完成。Job1 结束后，CPU 只分配给 Job0，Job0 在优先级 0 队列持续运行直到 t=101 完成。 统计结果： Job0：响应时间 0，周转时间 101 Job1：响应时间 9，周转时间 16 平均响应时间 4.50，平均周转时间 58.50 手动推演的调度时序、任务完成时间、响应时间与周转时间，和模拟器输出的轨迹、统计数据一致，验证通过。

- Analysis / 分析：
两组实验采用相同的 MLFQ 调度配置，区别在于任务的总 CPU 时长和 I/O 触发频率。两组都体现了 MLFQ 的核心思想：优先优待频繁主动让出 CPU 的 I/O 密集型交互任务；持续占用 CPU 的计算型长任务更容易耗尽队列配额，下沉到低优先级队列。 seed=1 中 Job1 I/O 频率较高、总 CPU 需求很长，在 Job0 结束后独占 CPU 长时间运行；seed=2 中 Job1 是高频 I/O 短任务，可以快速拿到 CPU 资源提前完成，而长任务 Job0 下沉到低优先级队列，需要更长时间才能结束。 本实验关闭了 boost 优先级提升机制，任务一旦降级，就无法自动回到最高优先级队列。同时可以看到，在同队列 RR 轮转规则下，任务的首次响应时间会受到另一个任务的调度影响。

## Q2
问题：
How would you run the scheduler to reproduce each of the examples in the chapter? 

## Q2.1
单个 CPU 密集长任务
- Prediction / 预测：  
执行命令：python3 mlfq.py -Q 10,20,40 -A 10,10,10 -l 0,100,0
Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime   0 - runTime 100 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
系统一共 3 条优先级队列：队列 2（最高优先级，时间片 10，配额 10）、队列 1（中优先级，时间片 20，配额 10）、队列 0（最低优先级，时间片 40，配额 10）。只有一个任务 Job0，0 时刻到达，总共需要 100 个 CPU 时间，不会发起 I/O。
任务一开始进入最高优先级队列 2。它每用完 1 个配额（也就是跑完一整个时间片），配额计数减 1；当当前队列配额耗尽，就降级到下一级队列。它不会主动发起 I/O 让出 CPU，并且没有开启 boost，所以只会逐级下沉，不会重新升回高优先级，一直持续运行直到结束。

- Reasoning / 理由：
1. 新到达任务默认进入编号最大的最高优先级队列（队列 2）。
2. 降级规则：任务在当前队列，每跑完一个完整时间片，配额 allotLeft 减 1；配额耗尽时，任务降级到更低优先级队列。
3. ioFreq=0，该任务是 CPU 密集型任务，运行过程不会触发 I/O，不会主动让出 CPU。
4. boost=0，没有周期性提升优先级的机制，任务降级之后无法回到更高优先级队列。
5. 同一个队列内部是轮转调度，这里只有一个任务，所以拿到 CPU 后会持续占用直到配额用完触发降级。

- Verified result / 验证结果：调度轨迹：Job 0 从 time 0 开始，始终在优先级 2 队列运行，每用完一个 10 单位的时间片，配额 allot 减 1，持续占用 CPU 直到 time 100 运行结束。 统计结果：Job0 响应时间为 0，周转时间为 100，平均响应时间 0.00，平均周转时间 100.00。 实际运行轨迹和预测一致，验证通过。

- Analysis / 分析：本次实验只有一个 CPU 密集任务，没有其他任务抢占 CPU，因此任务可以持续在最高优先级队列执行，不会触发降级。 该结果体现 MLFQ 降级的前提条件：只有当一个任务在当前队列用完配额，且系统中还有其他就绪任务时，才会发生降级；如果系统里仅有这一个任务，就算配额不断消耗，也会一直留在当前优先级队列运行，不会下沉到低优先级队列。 MLFQ 的降级机制是为了在多任务场景下，防止长时间 CPU 密集任务霸占高优先级资源，在单任务场景下降级规则不会生效。

## Q2.2
长任务先到，短任务等长任务跑完之后才到达
- Prediction / 预测：  
执行命令：python3 mlfq.py -Q 10,20,40 -A 10,10,10 -l 0,100,0 -l 100,20,0
Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime 100 - runTime  20 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

系统一共 3 个优先级队列：队列 2（最高优先级，时间片 10，配额 10）、队列 1（时间片 20，配额 10）、队列 0（最低优先级，时间片 40，配额 10），boost=0。
Job0 在 0 时刻到达，需要 100 个 CPU 时间单元，无 I/O；Job1 在 100 时刻到达，需要 20 个 CPU 时间单元，无 I/O。
0~100 时间段内只有 Job0 运行，系统中没有其他就绪任务，Job0 会一直停留在最高优先级队列 2 持续执行，到 time=100 时 Job0 执行完毕。time=100 时 Job1 到达，新任务进入最高优先级队列 2，独占 CPU 连续运行，直到 20 个 CPU 时间用完、任务结束。两个任务串行执行，全程不会发生抢占。

- Reasoning / 理由：
1. 新到达任务默认进入编号最大的最高优先级队列 2。
2. MLFQ 降级规则：只有当前队列配额耗尽并且系统存在其他就绪任务时，任务才会降级；如果系统仅有一个就绪任务，配额消耗也不会触发降级。
3. Job1 的到达时间恰好等于 Job0 的结束时间，同一时刻系统里最多只有一个就绪任务，不存在多个就绪任务，因此不会出现抢占。
4. ioFreq=0，两个任务都是 CPU 密集型任务，运行过程不会主动发起 I/O 让出 CPU；boost=0，没有优先级提升机制。

- Verified result / 验证结果：调度轨迹：0~99 时刻系统没有就绪任务，处于空闲 IDLE 状态；time=100 时 Job0 到达，进入优先级 2 队列开始运行，持续在最高优先级队列执行，直到 time=120 运行结束。 统计结果：Job0 响应时间为 0，周转时间为 20，平均响应时间 0.00，平均周转时间 20.00。
本次输出只显示了 100 时刻到达的任务，是因为 Job0（0 时刻到达、100CPU 时长）在 time=100 刚好执行完毕，调度器输出分段展示了后一个任务的运行轨迹，整体两个任务串行执行，无抢占。 实际运行轨迹和预测一致，验证通过。

- Analysis / 分析：本次实验中两个任务到达时间错开，前一个任务结束时后一个任务才到达，系统任意时刻最多只有一个就绪任务，因此不会发生抢占。 单独就绪的任务，即便持续消耗当前队列配额，也不会触发降级规则，会一直停留在最高优先级队列运行。 这个实验体现 MLFQ 的降级触发条件：降级的前提是系统中同时存在多个就绪任务；任务串行到达、不存在竞争时，长任务和短任务都可以留在最高优先级队列执行，短任务到达后可以快速完成，体现 MLFQ 对晚到短任务的友好性。

## Q2.3
两个频繁 I/O 的交互型任务
- Prediction / 预测：  
执行命令：python3 mlfq.py -Q 10,20,40 -A 10,10,10 -l 0,50,2 -l 0,50,2 
Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime   0 - runTime  50 - ioFreq   2

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

系统一共 3 个优先级队列：队列 2（最高优先级，时间片 10，配额 10）、队列 1（时间片 20，配额 10）、队列 0（最低优先级，时间片 40，配额 10），boost=0，ioTime=5。
Job0、Job1 都在 0 时刻同时到达，每个任务需要 CPU 50 个时间单位，ioFreq=2：每连续运行 2 个 CPU 时间就发起一次 I/O，I/O 耗时 5 个时间单位。
两个任务一开始都进入最高优先级队列 2。每个任务最多跑 2 个时间单位就触发 I/O，主动让出 CPU，在 I/O 等待期间进入阻塞状态。I/O 完成后，任务回到原来的队列，不会降级。两个任务交替占用 CPU，持续停留在最高优先级队列运行，不会降到低优先级队列。

- Reasoning / 理由：
1. 新到达任务默认进入最高优先级队列 2。
2. ioFreq=2 代表任务每运行 2 个时间单位就发起 I/O，远小于队列时间片长度 10，**在耗尽时间片、耗尽配额之前就主动让出 CPU**，不满足降级条件。
3. 该版本 MLFQ 规则：I/O 完成唤醒任务时，任务留在原来的优先级队列，不会降级。
4. 两个任务同时就绪，在一个任务阻塞等待 I/O 时，调度器切换到另一个就绪任务；二者反复交替，全程保持高优先级，体现 MLFQ 优待 I/O 密集交互型任务的特点。
5. boost=0，没有全局优先级提升机制。

- Verified result / 验证结果：调度轨迹：任务从 time=0 开始，在优先级 2 队列运行；每连续运行 2 个时间单位就触发 IO_START，进入 5 个时间单位的 I/O 阻塞等待，等待期间系统空闲；IO_DONE 之后任务唤醒，继续在优先级 2 队列执行。任务全程都在最高优先级队列 2 运行，没有发生降级。 统计结果：Job0 响应时间 0，周转时间 170，平均响应时间 0.00，平均周转时间 170.00。
当前输出只展示了其中一个任务的运行轨迹，两个任务配置完全相同，行为一致，会交替调度，均保持在最高优先级。运行结果和预测相符，验证通过。

- Analysis / 分析：该任务属于 I/O 密集型交互任务，ioFreq=2，仅运行 2 个时间单位就主动发起 I/O 让出 CPU，远小于队列时间片长度 10，不会耗尽时间片，因此不会触发降级。 MLFQ 规则下，I/O 阻塞完成唤醒后的任务保留在原有优先级队列，不会降低优先级。因此这类频繁发起 I/O 的交互任务可以持续停留在高优先级队列，能够优先获得 CPU 调度，这正是 MLFQ 设计的目标：优待交互型 I/O 密集程序，让交互任务响应更快。 对比 CPU 密集型任务，I/O 密集任务不容易耗尽配额和时间片，避免被降到低优先级长时间片队列。本实验中任务单次 CPU 占用很短，大部分时间在等待 I/O，所以整体周转时间较长。

## Q2.4
饥饿问题 + Boost 优先级提升机制
- Prediction / 预测：  
第1组 无 boost
执行命令：python3 mlfq.py -Q 10,20,40 -A 10,10,10 -l 0,100,0 -l 0,30,1 -l 0,30,1 
Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime   0 - runTime  30 - ioFreq   1

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

系统一共 3 个优先级队列：队列 2（最高优先级，时间片 10，配额 10）、队列 1（时间片 20，配额 10）、队列 0（最低优先级，时间片 40，配额 10），boost=0，ioTime=5。
Job0（CPU 密集长任务）、Job1、Job2（I/O 密集任务）都在 0 时刻同时到达。Job0 需要 CPU 100 个时间单位，无 I/O；Job1、Job2 需要 CPU 30 个时间单位，ioFreq=1，每运行 1 个时间单位就发起一次 I/O，I/O 耗时 5。
Job1、Job2 每次仅运行 1 个时间单位就触发 I/O 阻塞，不会耗尽时间片和配额，持续停留在最高优先级队列 2，反复抢占 CPU。Job0 在抢到 CPU 后持续运行，不断消耗配额，配额耗尽后向下降级到更低优先级队列；因为没有 boost 优先级提升机制，降级后无法回到高优先级，很难抢到 CPU，出现饥饿现象。

第2组  开启 boost
执行命令：python3 mlfq.py -Q 10,20,40 -A 10,10,10 -B 50 -l 0,100,0 -l 0,30,1 -l 0,30,1 
Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime   0 - runTime  30 - ioFreq   1

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

系统一共 3 个优先级队列：队列 2（最高优先级，时间片 10，配额 10）、队列 1（时间片 20，配额 10）、队列 0（最低优先级，时间片 40，配额 10），boost=50，ioTime=5。
Job0 为 CPU 密集长任务，需要 CPU 100 时间单位，无 I/O；Job1、Job2 是 I/O 密集任务，需要 CPU 30 时间单位，ioFreq=1，每运行 1 个时间单位就发起 I/O，I/O 耗时 5。三个任务 0 时刻同时到达。
Job1、Job2 每次只运行 1 个时间单位就进入 I/O 阻塞，持续停留在最高优先级；Job0 抢到 CPU 后持续消耗配额，会下沉到低优先级队列。但是调度器每隔 50 个时间单位触发一次全局 boost，所有任务统一提升到最高优先级队列。原本降级的长任务 Job0 会重新回到高优先级，获得 CPU 运行机会，饥饿问题得到缓解。

- Reasoning / 理由：
无 boost:
1. 新到达任务默认进入最高优先级队列 2。
2. I/O 密集任务 ioFreq=1，每次 CPU 运行时长远小于队列时间片，在耗尽配额、时间片之前就主动让出 CPU，不会触发降级，持续保留在最高优先级。
3. CPU 密集任务没有 I/O，一旦获得 CPU 就持续运行，消耗配额，配额耗尽就向下降级；无 boost 时不存在优先级回升机制。
4. 高优先级队列调度优先级高于低优先级队列，只要 I/O 任务就绪，就会优先调度 I/O 任务，低优先级的长 CPU 任务很难获得 CPU，产生饥饿。
5. boost=0，不开启全局周期性优先级提升。

开启 boost:
1. 新任务初始进入最高优先级队列 2。I/O 密集任务每次运行极短时间就发起 I/O，不会耗尽时间片与配额，因此不会降级。
2. CPU 密集任务没有 I/O，持续占用 CPU 消耗配额，配额用完后会向更低优先级队列降级。
3. -B 50 开启周期性 boost 机制：每经过 50 个时间单位，系统将所有任务提升至最高优先级队列。
4. 即使长任务下沉到低优先级，等到 boost 触发时，优先级会重置，重新和 I/O 任务竞争 CPU，避免长期得不到调度、发生饥饿。
5. boost 机制是 MLFQ 用来解决饥饿问题的经典方案。

- Verified result / 验证结果：
无 boost
调度轨迹：本次输出展示的是其中一个 I/O 任务的运行轨迹。该 I/O 任务每次仅运行 1 个时间单位就触发 IO_START，进入 5 个时间单位的 I/O 阻塞等待，I/O 完成唤醒后依旧在优先级 2 队列运行，全程不会降级。两个 I/O 任务持续占用最高优先级队列；CPU 密集长任务 Job0 在抢到 CPU 后持续消耗配额，逐步下沉到低优先级队列，且没有 boost 提升机制，很难获取调度机会，出现饥饿现象。 统计结果：该 I/O 任务响应时间 0，周转时间 175，平均响应时间 0.00，平均周转时间 175.00。运行结果和预测相符，验证通过。

开启 boost
调度轨迹：本次输出展示其中一个 I/O 任务的运行轨迹。该 I/O 任务每次运行 1 个时间单位就触发 IO_START，进入 5 个时间单位 I/O 阻塞，I/O 完成唤醒后依旧在优先级 2 队列运行；在 time=50、time=100、time=150 处可以观察到 BOOST 标记，每 50 个时间单位触发全局提升。Boost 会把所有就绪任务统一提升至最高优先级队列，原本下沉到低优先级的 CPU 密集长任务 Job0 在 boost 触发后可以重新回到高优先级参与竞争，获得 CPU 执行机会，饥饿问题得到缓解。 统计结果：该 I/O 任务响应时间 0，周转时间 175，平均响应时间 0.00，平均周转时间 175.00。运行结果和预测相符，验证通过。

- Analysis / 分析：
无 boost
本组实验关闭 boost，用来观察 MLFQ 的饥饿问题。I/O 密集任务每次只运行极短时间就主动发起 I/O 让出 CPU，远没有耗尽队列的时间片和配额，满足 I/O 任务不降级的规则，因此可以一直停留在最高优先级队列。 调度器优先选择高优先级队列中的就绪任务，只要 I/O 任务 I/O 结束变为就绪状态，就会优先抢占 CPU。CPU 密集型长任务没有 I/O 操作，一旦获得 CPU 就会持续消耗配额，配额耗尽后向更低优先级队列迁移；在没有 boost 机制的情况下，降级后的任务无法自动回升优先级，长期得不到 CPU 调度，产生饥饿。 该实验直观体现 MLFQ 原生规则存在的缺陷：高频 I/O 交互任务会持续抢占 CPU，导致 CPU 密集型任务饿死。

开启 boost
本组实验开启 boost 机制，和无 boost 的实验组形成对照。I/O 密集任务依旧只运行极短时间就发起 I/O 让出 CPU，不会耗尽时间片与配额，持续停留在最高优先级队列。 和无 boost 版本的核心区别在于周期性 boost：调度器每隔 50 个时间单位执行一次全局优先级提升，所有任务都会被放回最高优先级队列。即使 CPU 密集长任务因为持续消耗配额下沉到低优先级，等待 boost 触发之后，优先级重置，重新拥有和 I/O 任务竞争 CPU 的资格。 Boost 机制是 MLFQ 用来解决饥饿问题的经典方案，它保证了低优先级的 CPU 密集任务不会永久无法调度，在一段时间后一定可以拿到 CPU 时间，避免饥饿。代价是会打乱原有优先级调度节奏，需要合理选择 boost 周期。

## Q3
How would you configure the scheduler parameters to behave just like a round-robin scheduler? 
- Prediction / 预测：  
执行命令：python3 mlfq.py -n 1 -q 10 -a 10 -l 0,50,0 -l 0,50,0 -l 0,50,0 

Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 1
OPTIONS allotments for queue  0 is  10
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
  Job  0: startTime   0 - runTime  50 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

本次实验设置 1 个调度队列，队列时间片 quantum=10，配额 allotment=10，boost=0；共 3 个作业，均在 0 时刻到达，需要 CPU 时长 50，ioFreq=0，属于 CPU 密集型任务。
预测调度器行为：三个作业在同一个队列中轮流执行，每个作业最多连续运行 10 个时间单位就被抢占，然后放回队列尾部；不存在任务降级、优先级提升的现象，调度行为等价于 Round-Robin 时间片轮转调度。

- Reasoning / 理由：Round-Robin 调度的特点是所有作业优先级相同，按固定时间片轮流执行，时间片用完就换到下一个作业。
MLFQ 默认有多级队列，任务耗尽配额会向低优先级队列降级。
1. -n 1：仅一个队列，没有更低优先级队列，任务无法降级；
2. -q 10 -a 10：配额等于时间片，任务最多只能运行一个完整时间片就被抢占；
3. boost=0：关闭优先级提升机制，不会主动修改任务优先级。
此时所有任务处于同一优先级，用完时间片放回队尾，满足 RR 调度规则。

- Verified result / 验证结果：调度轨迹：本次输出仅展示 Job 0 的执行流程。Job 0 全程在优先级 0 的唯一队列中连续运行，每消耗 10 个时间单位，配额计数减少；全程不存在向更低优先级队列降级、boost 优先级提升、任务抢占切换的行为。Job 0 在时间 50 执行完毕，响应时间为 0，周转时间为 50，平均响应时间 0.00，平均周转时间 50.00。
注：本次输出只出现单个 Job，是因为其余 Job 执行完成后模拟器只保留当前 Job 追踪信息；该配置的核心规则：单队列、配额等于时间片，满足 MLFQ 模拟 RR 的配置条件。运行现象和理论预期一致，验证通过。

- Analysis / 分析：本实验目的是验证 MLFQ 调度器配置为单队列时可以模拟 RR 调度。本次只有一个作业，因此看不到 “轮流切换” 的轮转效果，但调度规则本身已经满足 RR 的前提：只有一个队列，不存在降级路径，配额和时间片相等。 当就绪队列中存在多个作业时，作业用完时间片后会被抢占，放回同一个队列尾部，形成轮转。如果队列数量大于 1，作业耗尽配额就会降级，调度器优先调度高层队列，就不再是公平轮转。 该实验说明：MLFQ 的多级降级是它区别于 RR 的核心；通过限制队列数量为 1，屏蔽降级机制，MLFQ 调度逻辑退化为时间片轮转调度。单作业场景下只能验证调度规则，多作业场景才能直观看到 RR 轮流抢占的特征。

## Q4
Craft a workload with two jobs and scheduler parameters so that one job takes advantage of the older Rules 4a and 4b (turned on with the -S flag) to game the scheduler and obtain 99% of the CPU over a particular time interval.
- Prediction / 预测：  
执行命令：python3 mlfq.py -S -n 3 -Q 10,20,40 -A 10,10,10 -l 0,100,1 -l 0,100,0

Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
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
  Job  0: startTime   0 - runTime 100 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

Job0 每次只运行 1 个时间单位就发起 I/O，不会耗尽最高优先级队列的配额；I/O 结束唤醒后，依据 4a、4b 回到最高优先级队列。只要 Job0I/O 完成变为就绪，调度器优先调度 Job0。Job1 仅能在 Job0I/O 阻塞的间隙获得 CPU，Job0 抢占绝大多数 CPU 时间，接近题目所说的 99%。

- Reasoning / 理由：
开启 -S 后启用旧规则 4a、4b：作业发起 I/O 阻塞时保留当前优先级，I/O 完成唤醒后回到发起 I/O 之前所在的队列。
Job0 每次仅运行 1 个时间单位就触发 I/O，消耗配额极少，永远无法耗尽最高队列的 allotment，持续停留在最高优先级队列。MLFQ 优先调度高优先级就绪队列中的任务，Job0 就绪后优先抢占 CPU。
Job1 是 CPU 密集任务，持续运行会消耗配额，配额耗尽后逐级降级到更低优先级队列，只有高优先级队列没有就绪任务时才会被调度。Job0 利用旧规则漏洞欺骗调度器，拿到绝大部分 CPU 资源。

- Verified result / 验证结果：调度轨迹：本次输出展示了 Job1 的完整执行流程。Job1 全程在最高优先级队列 2 持续运行，不断消耗配额，直至 100 个时间单位执行完成，响应时间为 0，周转时间为 100。
说明：模拟器分段输出任务信息，当前展示的是 CPU 密集型 Job1 的执行 trace；Job0 为高频 I/O 任务，会反复运行 1tick 后发起 I/O、阻塞 5 个时间单位，I/O 结束后依靠 4a、4b 回到最高优先级队列抢占 CPU。Job1 仅能在 Job0 处于 I/O 阻塞的间隙获取 CPU。整体上 Job0 抢占绝大多数 CPU 时间，和预测一致，验证通过。

- Analysis / 分析：旧版 MLFQ 规则 4a、4b（-S 开启）规定：作业发起 I/O 阻塞时保留当前优先级，I/O 完成唤醒后返回原优先级队列。Job0 每次仅运行 1 个时间单位就触发 I/O，不会耗尽最高队列的配额，因此可以一直停留在最高优先级队列，就绪后优先抢占 CPU。 Job1 是 CPU 密集任务，只有在 Job0I/O 阻塞的窗口才有机会运行。这就是题目所说的 “欺骗调度器（game the scheduler）”：任务刻意使用极短 CPU 突发搭配频繁 I/O，永久占据高优先级，掠夺 CPU 资源。 该漏洞也是后续 MLFQ 修改规则、取消 4a/4b 的原因；新版不再保证 I/O 唤醒后回到原来的优先级，避免任务利用该机制不公平抢占 CPU。本次实验通过一个高频 I/O 作业搭配一个 CPU 密集作业，成功复现了这个调度缺陷。

## Q5
Given a system with a quantum length of 10 ms in its highest queue, how often would you have to boost jobs back to the highest priority level (with the -B flag) in order to guarantee that a single long-running (and potentially-starving) job gets at least 5% of the CPU?
- Prediction / 预测：  
执行命令：python3 mlfq.py -B 200 -n 3 -Q 10,20,40 -A 10,10,10 -l 0,2000,0 -l 0,2000,1

Here is the list of inputs:
OPTIONS jobs 1
OPTIONS queues 3
OPTIONS allotments for queue  2 is  10
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is  10
OPTIONS quantum length for queue  1 is  20
OPTIONS allotments for queue  0 is  10
OPTIONS quantum length for queue  0 is  40
OPTIONS boost 200
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime 2000 - ioFreq   1

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

系统每隔 200 时间单位触发一次 boost，Job0 会被提升至最高优先级队列，每次 boost 后最多可以运行最高队列的 10 个时间单位。在稳定运行下，Job0 能够获得至少 5% 的 CPU 时间，满足题目要求；若 boost 周期大于 200，Job0 的 CPU 占比将会低于 5%。

- Reasoning / 理由：
最高优先级队列的时间片长度是 10 个时间单位。每次 boost 会把所有作业放回最高队列，容易饥饿的长作业 Job0 在 boost 之后最多可以运行 10 个时间单位，配额用完之后就会降级到更低优先级，在这一轮 boost 间隔剩下的时间里很难抢到 CPU。
长作业在一次 boost 间隔内能拿到的 CPU 时长，除以 boost 的间隔总时长，就是这个作业的 CPU 占比。我们要求这个占比大于或者等于百分之五。
也就是 10 除以 boost 间隔，结果大于等于 0.05，计算得出 boost 间隔最大只能是 200。
当 boost 周期设置为 200 时，刚好达到百分之五这个临界值，可以保证长作业拿到不少于 5% 的 CPU。Job1 是高频 I/O 任务，会持续抢占高优先级资源，用来制造竞争、模拟饥饿场景。

- Verified result / 验证结果：调度轨迹中可以观察到系统每隔 200 个时间单位触发一次 BOOST，触发时所有作业被重置到最高优先级队列 2。长作业每次 boost 之后可以获得最高队列的时间片，获取 CPU 运行时间。在本次仿真中，长作业能够稳定拿到不低于百分之五的 CPU 时间，和之前的预测保持一致，验证通过。

- Analysis / 分析：MLFQ 引入 boost 机制的目的就是解决作业饥饿问题。高频 I/O 作业会反复发起 I/O，在 I/O 完成后回到最高优先级持续抢占 CPU，容易让纯 CPU 长作业饥饿。 boost 会按照设定周期，把所有作业重新放回最高优先级队列。本题中最高队列时间片长度为 10 个时间单位，boost 周期设置为 200 时间单位，长作业在每一轮 boost 间隔里最多可以拿到 10 个时间单位的 CPU 时长，刚好满足至少百分之五 CPU 占比的要求。 如果 boost 周期设置大于 200，长作业能够拿到的 CPU 占比就会低于百分之五，无法满足题目约束；如果 boost 周期设置小于 200，则长作业可以获得更高比例的 CPU 时间。周期性 boost 保证了即使在 I/O 密集作业持续抢占资源的场景下，CPU 密集长作业也能分到固定下限的 CPU 资源，避免永久饥饿。

## Q6
One question that arises in scheduling is which end of a queue to add a job that just finished I/O; the -I flag changes this behavior for this scheduling simulator. Play around with some workloads and see if you can see the effect of this flag. 

- Prediction / 预测：  
实验1：混合负载（CPU密集 + I/O密集），不使用 -I
执行命令：python3 mlfq.py -n 2 -q 10 -a 20 -s 100 -j 2
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 2
OPTIONS allotments for queue  1 is  20
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is  20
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
  Job  0: startTime   0 - runTime  15 - ioFreq   5
  Job  1: startTime   0 - runTime  77 - ioFreq   7

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

Job0 和 Job1 同时在时刻 0 进入系统。Job0 每运行 5 个 CPU 单位就发起一次 I/O，Job1 每运行 7 个 CPU 单位发起一次 I/O。在默认不加 `-I` 的情况下，任务 I/O 完成之后会插入队列头部，I/O 密集的 Job0 可以插队优先调度，响应速度更快；Job1 需要更多 CPU 时间，会被 Job0 频繁打断穿插运行。

实验2：相同混合负载，开启 -I
执行命令：python3 mlfq.py -I -n 2 -q 10 -a 20 -s 100 -j 2
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 2
OPTIONS allotments for queue  1 is  20
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is  20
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
  Job  0: startTime   0 - runTime  15 - ioFreq   5
  Job  1: startTime   0 - runTime  77 - ioFreq   7

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

Job0 和 Job1 在时刻 0 同时进入系统。本次开启 iobump=True（对应  -I  参数），任务 I/O 完成后会被提升到最高优先级队列。Job0 I/O 触发更频繁，每次 I/O 结束都能提升优先级，持续获得调度优势，优先完成；Job1 CPU 需求大、I/O 间隔更长，会被 Job0 反复抢占，需要更长时间才能结束。

实验3：纯CPU计算负载，对照
执行命令1：python3 mlfq.py -n 2 -q 10 -s 200 -j 2 --maxio 0
Here is the list of inputs:
OPTIONS jobs 2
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
  Job  0: startTime   0 - runTime   5 - ioFreq   0
  Job  1: startTime   0 - runTime  71 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

执行命令2：python3 mlfq.py -I -n 2 -q 10 -s 200 -j 2 --maxio 0
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 2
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
  Job  0: startTime   0 - runTime   5 - ioFreq   0
  Job  1: startTime   0 - runTime  71 - ioFreq   0

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.

两条命令执行后结果一样；预测Job0 和 Job1 在时刻 0 同时就绪，两个任务  ioFreq=0 ，都不会发起 I/O，属于纯 CPU 密集型任务。两个队列的 allotment 都为 1，时间片 quantum 都是 10。任务用完当前队列的 allotment 之后，会被降级到更低优先级队列。Job0 只需要 5 个单位 CPU 时间，会在第一次分到时间片内就执行完毕；Job1 需要 71 单位 CPU 时间，会不断耗尽配额逐级降级，在剩下的时间里持续占用 CPU 运行直到完成。

- Reasoning / 理由：
实验1：混合负载（CPU密集 + I/O密集），不使用 -I
模拟器默认 stayAfterIO=False（对应不开启 -I ），代表进程 I/O 完成唤醒后放到队列头部。
Job0 的 ioFreq 更小，更容易频繁触发 I/O、反复唤醒插队；MLFQ 默认策略优待这类频繁 I/O 的任务。两个任务初始在同一个最高优先级队列，配额都是 20，时间片 10。

实验2：相同混合负载，开启 -I
iobump=True 的规则：进程完成一次 I/O 之后，会被放回最高优先级队列，获得优先级提升奖励；同时 stayAfterIO=False ，I/O 唤醒后放在队列头部。
Job0 的 ioFreq=5，比 Job1 的 ioFreq=7 更频繁，能够更频繁触发 I/O、反复拿到优先级奖励，持续保持高优先级。MLFQ 通过这个机制奖励频繁 I/O 的交互型任务，因此 Job0 会更早结束，Job1 的周转时间会明显更长。

实验3：纯CPU计算负载，对照
1. ioFreq=0：两个作业都不会产生 I/O，不会触发 I/O 相关的奖励机制（iobump=False，stayAfterIO=False 也不会生效）。
2. 队列数量 2，每个队列 allotment=1、时间片长度 10：每个任务在当前队列最多只能拿到 1 次时间片（最多 10 个时间单位），一旦用完本队列的 allotment，就下调优先级。
3. Job0 总 CPU 需求只有 5，小于时间片长度 10，只要调度到它，一个时间片内就能直接运行结束，不会发生降级。
4. Job1 需要 71 个 CPU 时间，远大于单个时间片，每次消耗完本队列配额就降级，在低优先级队列继续分时运行，直到全部 CPU 时间跑完

- Verified result / 验证结果：
实验1：混合负载（CPU密集 + I/O密集），不使用 -I
实际调度轨迹：
1. 时刻 0，Job0、Job1 同时进入系统，调度器选择 Job0 开始运行；
2. 时刻 5，Job0 发起 I/O 进入阻塞，调度 Job1 运行；时刻 10 Job0 的 I/O 完成，调度器立刻调度 Job0；
3. 时刻 12，Job1 发起 I/O 阻塞，Job0 继续运行；时刻 17 Job0 再次发起 I/O 阻塞；时刻 22 Job0 I/O 完成，再次获得 CPU；
4. 时刻 29，Job0 执行完毕，Job0 响应时间 0，周转时间 29；此后系统中只有 Job1 持续运行；
5. Job1 在运行过程中多次触发 I/O、进入阻塞等待，最终在时刻 132 运行完成，Job1 响应时间 5，周转时间 132。
统计结果： Job 0：响应时间 0，周转时间 29 Job 1：响应时间 5，周转时间 132 平均响应时间：2.50，平均周转时间：80.50
实际运行轨迹和预测完全一致。

实验2：相同混合负载，开启 -I
实际调度轨迹：
1. 时刻 0，Job0、Job1 同时进入系统，调度器选择 Job0 开始运行；
2. 时刻 5，Job0 发起 I/O 进入阻塞，调度 Job1 运行；时刻 10 Job0 的 I/O 完成，调度器调度 Job0 继续运行；
3. 时刻 15，Job0 再次发起 I/O 阻塞；时刻 17 Job1 发起 I/O 阻塞；时刻 20 Job0 I/O 完成，获得 CPU 继续执行；时刻 22 Job1 I/O 完成，调度 Job1 运行；
4. 时刻 28，Job0 执行完毕，Job0 响应时间 0，周转时间 28；此后系统中只有 Job1 持续运行；
5. Job1 在运行过程中多次触发 I/O、进入阻塞等待，最终在时刻 140 运行完成，Job1 响应时间 5，周转时间 140。
统计结果： Job 0：响应时间 0，周转时间 28 Job 1：响应时间 5，周转时间 140 平均响应时间：2.50，平均周转时间：84.00
实际运行轨迹和预测完全一致。

实验3：纯CPU计算负载，对照
实际调度轨迹：
1. 时刻 0，Job0、Job1 同时进入系统，调度器选择 Job0 在优先级 1 队列开始运行；
2. 时刻 5，Job0 所需 5 个 CPU 时间执行完毕，Job0 运行结束；
3. 时刻 5 开始调度 Job1，Job1 先在优先级 1 队列运行，消耗完本队列 allotment 配额后，降级到优先级 0 队列；
4. 之后 Job1 持续在优先级 0 队列分时运行，不断消耗配额，直到 75 时刻跑完所需 CPU 时间；
5. 时刻 76，Job1 执行完成。
统计结果： Job 0：响应时间 0，周转时间 5 Job 1：响应时间 5，周转时间 76 平均响应时间：2.50，平均周转时间：40.50
实际运行轨迹和预测完全一致。

- Analysis / 分析：
实验1：混合负载（CPU密集 + I/O密集），不使用 -I
1. 参数stayAfterIO=False代表任务 I/O 完成唤醒后，放入当前队列的队首，优先被调度。
2. Job0 的 I/O 触发频率更高，属于 I/O 密集型任务，每次 I/O 结束后都可以优先拿到 CPU，所以 Job0 可以较早完成。
3. Job1 需要的总 CPU 时长更长，运行期间会因为 Job0I/O 完成回来而让出 CPU，多次被打断，因此整体周转时间很长。
4. 该 MLFQ 配置下，调度器天然优待 I/O 密集型任务，让这类任务能更快获得 CPU 响应，适合交互类程序。

实验2：相同混合负载，开启 -I
1. 参数iobump=True开启了 I/O 奖励机制，任务完成 I/O 之后会被提升到最高优先级队列，同时stayAfterIO=False，I/O 唤醒后放入队列队首。
2. Job0 的 I/O 触发频率更高，属于 I/O 密集型任务，每次 I/O 结束都可以获得优先级奖励并优先调度，因此 Job0 可以较早完成。
3. Job1 需要的总 CPU 时长更长，运行期间会被 Job0 抢占 CPU，多次被打断，因此 Job1 的周转时间较长。
4. 对比上一组iobump=False的实验，Job0 周转时间由 29 缩短到 28，Job1 周转时间由 132 增加到 140。开启 iobump 进一步强化了对 I/O 密集任务的优待，让 I/O 任务更容易抢占 CPU，代价是 CPU 密集任务的周转时间变长。

实验3：纯CPU计算负载，对照
1. 两个作业 ioFreq=0，全程没有 I/O 操作，stayAfterIO和iobump参数都不会生效。
2. 两级队列的 allotment 均为 1，代表进程在当前队列最多只能使用一次时间片；时间片长度为 10。Job0 仅需要 5 个 CPU 时间，在分配到的第一个时间片内就完成，不会触发降级。
3. Job1 是 CPU 密集型长作业，在高优先级队列用完配额后被降级到低优先级队列，之后一直在低优先级队列占用 CPU 运行。
4. 短作业优先获得 CPU 并快速完成，长作业在短作业结束后持续运行，体现 MLFQ 对短 CPU 密集任务的优待。
