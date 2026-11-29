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

- Analysis / 分析：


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
- Verified result / 验证结果：
- Analysis / 分析：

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

- Verified result / 验证结果：

- Analysis / 分析：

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

- Verified result / 验证结果：
- Analysis / 分析：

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
- Analysis / 分析：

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

- Verified result / 验证结果：
- Analysis / 分析：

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

- Verified result / 验证结果：
- Analysis / 分析：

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

- Verified result / 验证结果：
- Analysis / 分析：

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
- Analysis / 分析：