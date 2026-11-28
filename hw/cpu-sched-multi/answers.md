# OSTEP Multi Scheduling Homework Answers
## Q1
- Prediction / 预测：
执行命令：python3 multi.py -n 2 -s 200 -t -C -T
ARG seed 200
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace True
ARG trace_time True
ARG trace_cache True
ARG trace_sched False
ARG compute False

Job name:0 run_time:0 working_set_size:40
Job name:1 run_time:70 working_set_size:20
Job name:2 run_time:80 working_set_size:50

Scheduler central queue: ['0', '1', '2']

   0   0 [  0] cache[   ]     1 [ 69] cache[   ]     
   1   2 [ 79] cache[   ]     1 [ 68] cache[   ]     
   2   2 [ 78] cache[   ]     1 [ 67] cache[   ]     
   3   2 [ 77] cache[   ]     1 [ 66] cache[   ]     
   4   2 [ 76] cache[   ]     1 [ 65] cache[   ]     
   5   2 [ 75] cache[   ]     1 [ 64] cache[   ]     
   6   2 [ 74] cache[   ]     1 [ 63] cache[   ]     
   7   2 [ 73] cache[   ]     1 [ 62] cache[   ]     
   8   2 [ 72] cache[   ]     1 [ 61] cache[   ]     
   9   2 [ 71] cache[   ]     1 [ 60] cache[ w ]     
---------------------------------------------------
  10   2 [ 70] cache[  w]     1 [ 58] cache[ w ]     
  11   2 [ 68] cache[  w]     1 [ 56] cache[ w ]     
  12   2 [ 66] cache[  w]     1 [ 54] cache[ w ]     
  13   2 [ 64] cache[  w]     1 [ 52] cache[ w ]     
  14   2 [ 62] cache[  w]     1 [ 50] cache[ w ]     
  15   2 [ 60] cache[  w]     1 [ 48] cache[ w ]     
  16   2 [ 58] cache[  w]     1 [ 46] cache[ w ]     
  17   2 [ 56] cache[  w]     1 [ 44] cache[ w ]     
  18   2 [ 54] cache[  w]     1 [ 42] cache[ w ]     
  19   2 [ 52] cache[  w]     1 [ 40] cache[ w ]     
---------------------------------------------------
  20   2 [ 50] cache[  w]     1 [ 38] cache[ w ]     
  21   2 [ 48] cache[  w]     1 [ 36] cache[ w ]     
  22   2 [ 46] cache[  w]     1 [ 34] cache[ w ]     
  23   2 [ 44] cache[  w]     1 [ 32] cache[ w ]     
  24   2 [ 42] cache[  w]     1 [ 30] cache[ w ]     
  25   2 [ 40] cache[  w]     1 [ 28] cache[ w ]     
  26   2 [ 38] cache[  w]     1 [ 26] cache[ w ]     
  27   2 [ 36] cache[  w]     1 [ 24] cache[ w ]     
  28   2 [ 34] cache[  w]     1 [ 22] cache[ w ]     
  29   2 [ 32] cache[  w]     1 [ 20] cache[ w ]     
---------------------------------------------------
  30   2 [ 30] cache[  w]     1 [ 18] cache[ w ]     
  31   2 [ 28] cache[  w]     1 [ 16] cache[ w ]     
  32   2 [ 26] cache[  w]     1 [ 14] cache[ w ]     
  33   2 [ 24] cache[  w]     1 [ 12] cache[ w ]     
  34   2 [ 22] cache[  w]     1 [ 10] cache[ w ]     
  35   2 [ 20] cache[  w]     1 [  8] cache[ w ]     
  36   2 [ 18] cache[  w]     1 [  6] cache[ w ]     
  37   2 [ 16] cache[  w]     1 [  4] cache[ w ]     
  38   2 [ 14] cache[  w]     1 [  2] cache[ w ]     
  39   2 [ 12] cache[  w]     1 [  0] cache[ w ]     
---------------------------------------------------
  40   2 [ 10] cache[  w]     - [   ] cache[ w ]     
  41   2 [  8] cache[  w]     - [   ] cache[ w ]     
  42   2 [  6] cache[  w]     - [   ] cache[ w ]     
  43   2 [  4] cache[  w]     - [   ] cache[ w ]     
  44   2 [  2] cache[  w]     - [   ] cache[ w ]     
  45   2 [  0] cache[  w]     - [   ] cache[ w ]     
  使用全局共享队列调度，共 3 个作业：job0 运行时间 0，一开始就结束；job1 运行 70、工作集 20；job2 运行 80、工作集 50。缓存大小 100，预热时间 10，时间片 10。两个 CPU 从同一个全局队列取任务。从日志可以看到，CPU0 持续跑 job2，CPU1 持续跑 job1，任务不会跨 CPU 迁移。两个作业工作集总和 70 小于缓存容量，各自连续运行满 10tick 之后缓存预热成功，保持热缓存加速运行。job1 剩余时间更少，会先完成，之后 CPU1 空闲，CPU0 继续运行 job2 直到结束。
- Reasoning / 理由：全局队列初始任务顺序是[0,1,2]。job0 运行时长为 0，在 time=0 直接结束。之后 job1 分配给 CPU1、job2 分配给 CPU0，两个作业都很长，在时间片到期前不会跑完，不会被放回共享队列，因此不会发生任务切换。job1 在 t=9 满足 10tick 连续运行，进入 warm；job2 在 t=10 满足条件进入 warm。job1 原始运行时间更短，会先结束，job2 后结束。
- Verified result / 验证结果：
- Analysis / 分析：

## Q2
- Prediction / 预测：
执行命令：python3 multi.py -n 2 -p -P 0 -s 200 -t -C -T
ARG seed 200
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 0
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace True
ARG trace_time True
ARG trace_cache True
ARG trace_sched False
ARG compute False

Job name:0 run_time:0 working_set_size:40
Job name:1 run_time:70 working_set_size:20
Job name:2 run_time:80 working_set_size:50

Scheduler CPU 0 queue: ['0', '2']
Scheduler CPU 1 queue: ['1']

   0   0 [  0] cache[   ]     1 [ 69] cache[   ]     
   1   2 [ 79] cache[   ]     1 [ 68] cache[   ]     
   2   2 [ 78] cache[   ]     1 [ 67] cache[   ]     
   3   2 [ 77] cache[   ]     1 [ 66] cache[   ]     
   4   2 [ 76] cache[   ]     1 [ 65] cache[   ]     
   5   2 [ 75] cache[   ]     1 [ 64] cache[   ]     
   6   2 [ 74] cache[   ]     1 [ 63] cache[   ]     
   7   2 [ 73] cache[   ]     1 [ 62] cache[   ]     
   8   2 [ 72] cache[   ]     1 [ 61] cache[   ]     
   9   2 [ 71] cache[   ]     1 [ 60] cache[ w ]     
---------------------------------------------------
  10   2 [ 70] cache[  w]     1 [ 58] cache[ w ]     
  11   2 [ 68] cache[  w]     1 [ 56] cache[ w ]     
  12   2 [ 66] cache[  w]     1 [ 54] cache[ w ]     
  13   2 [ 64] cache[  w]     1 [ 52] cache[ w ]     
  14   2 [ 62] cache[  w]     1 [ 50] cache[ w ]     
  15   2 [ 60] cache[  w]     1 [ 48] cache[ w ]     
  16   2 [ 58] cache[  w]     1 [ 46] cache[ w ]     
  17   2 [ 56] cache[  w]     1 [ 44] cache[ w ]     
  18   2 [ 54] cache[  w]     1 [ 42] cache[ w ]     
  19   2 [ 52] cache[  w]     1 [ 40] cache[ w ]     
---------------------------------------------------
  20   2 [ 50] cache[  w]     1 [ 38] cache[ w ]     
  21   2 [ 48] cache[  w]     1 [ 36] cache[ w ]     
  22   2 [ 46] cache[  w]     1 [ 34] cache[ w ]     
  23   2 [ 44] cache[  w]     1 [ 32] cache[ w ]     
  24   2 [ 42] cache[  w]     1 [ 30] cache[ w ]     
  25   2 [ 40] cache[  w]     1 [ 28] cache[ w ]     
  26   2 [ 38] cache[  w]     1 [ 26] cache[ w ]     
  27   2 [ 36] cache[  w]     1 [ 24] cache[ w ]     
  28   2 [ 34] cache[  w]     1 [ 22] cache[ w ]     
  29   2 [ 32] cache[  w]     1 [ 20] cache[ w ]     
---------------------------------------------------
  30   2 [ 30] cache[  w]     1 [ 18] cache[ w ]     
  31   2 [ 28] cache[  w]     1 [ 16] cache[ w ]     
  32   2 [ 26] cache[  w]     1 [ 14] cache[ w ]     
  33   2 [ 24] cache[  w]     1 [ 12] cache[ w ]     
  34   2 [ 22] cache[  w]     1 [ 10] cache[ w ]     
  35   2 [ 20] cache[  w]     1 [  8] cache[ w ]     
  36   2 [ 18] cache[  w]     1 [  6] cache[ w ]     
  37   2 [ 16] cache[  w]     1 [  4] cache[ w ]     
  38   2 [ 14] cache[  w]     1 [  2] cache[ w ]     
  39   2 [ 12] cache[  w]     1 [  0] cache[ w ]     
---------------------------------------------------
  40   2 [ 10] cache[  w]     - [   ] cache[ w ]     
  41   2 [  8] cache[  w]     - [   ] cache[ w ]     
  42   2 [  6] cache[  w]     - [   ] cache[ w ]     
  43   2 [  4] cache[  w]     - [   ] cache[ w ]     
  44   2 [  2] cache[  w]     - [   ] cache[ w ]     
  45   2 [  0] cache[  w]     - [   ] cache[ w ] 
  本次开启每个 CPU 独立队列（per_cpu_queues=True），共 3 个作业：job0 运行时间 0，启动直接结束；job1 运行 70、工作集 20；job2 运行 80、工作集 50。缓存大小 100，预热时间 10，时间片 10，peek_interval=0，作业不会跨 CPU 迁移。按照种子 200 的分配，CPU0 的本地队列为`[0,2]`，CPU1 本地队列为`[1]`。job0 在 time=0 结束后，CPU0 持续运行 job2；CPU1 一直运行 job1。两个作业工作集总和小于缓存容量，连续运行满 10tick 后缓存预热成功，保持热缓存加速。job1 原始运行时间更短，会先执行完毕，之后 CPU1 空闲，CPU0 继续运行 job2 直到结束。
- Reasoning / 理由：per_cpu_queues 开启后，每个 CPU 拥有独立调度队列，任务一旦分配到某个 CPU，就只会在该 CPU 的队列内调度，不会转移到其他 CPU。CPU0 队列里 job0 最先执行，运行时长为 0，瞬间完成，随后调度 job2；CPU1 队列只有 job1，全程一直执行 job1。job1、job2 各自连续运行，不会被抢占放回队列，因此都有机会完成 10 个 tick 的预热，进入 warm 缓存加速状态。job1 总运行时间更短，会优先完成。
- Verified result / 验证结果：
- Analysis / 分析：

## Q3
- Prediction / 预测：
执行命令：python3 multi.py -n 2 -p -P 10 -s 200 -t -C -T
ARG seed 200
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 10
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace True
ARG trace_time True
ARG trace_cache True
ARG trace_sched False
ARG compute False

Job name:0 run_time:0 working_set_size:40
Job name:1 run_time:70 working_set_size:20
Job name:2 run_time:80 working_set_size:50

Scheduler CPU 0 queue: ['0', '2']
Scheduler CPU 1 queue: ['1']

   0   0 [  0] cache[   ]     1 [ 69] cache[   ]     
   1   2 [ 79] cache[   ]     1 [ 68] cache[   ]     
   2   2 [ 78] cache[   ]     1 [ 67] cache[   ]     
   3   2 [ 77] cache[   ]     1 [ 66] cache[   ]     
   4   2 [ 76] cache[   ]     1 [ 65] cache[   ]     
   5   2 [ 75] cache[   ]     1 [ 64] cache[   ]     
   6   2 [ 74] cache[   ]     1 [ 63] cache[   ]     
   7   2 [ 73] cache[   ]     1 [ 62] cache[   ]     
   8   2 [ 72] cache[   ]     1 [ 61] cache[   ]     
   9   2 [ 71] cache[   ]     1 [ 60] cache[ w ]     
---------------------------------------------------
  10   2 [ 70] cache[  w]     1 [ 58] cache[ w ]     
  11   2 [ 68] cache[  w]     1 [ 56] cache[ w ]     
  12   2 [ 66] cache[  w]     1 [ 54] cache[ w ]     
  13   2 [ 64] cache[  w]     1 [ 52] cache[ w ]     
  14   2 [ 62] cache[  w]     1 [ 50] cache[ w ]     
  15   2 [ 60] cache[  w]     1 [ 48] cache[ w ]     
  16   2 [ 58] cache[  w]     1 [ 46] cache[ w ]     
  17   2 [ 56] cache[  w]     1 [ 44] cache[ w ]     
  18   2 [ 54] cache[  w]     1 [ 42] cache[ w ]     
  19   2 [ 52] cache[  w]     1 [ 40] cache[ w ]     
---------------------------------------------------
  20   2 [ 50] cache[  w]     1 [ 38] cache[ w ]     
  21   2 [ 48] cache[  w]     1 [ 36] cache[ w ]     
  22   2 [ 46] cache[  w]     1 [ 34] cache[ w ]     
  23   2 [ 44] cache[  w]     1 [ 32] cache[ w ]     
  24   2 [ 42] cache[  w]     1 [ 30] cache[ w ]     
  25   2 [ 40] cache[  w]     1 [ 28] cache[ w ]     
  26   2 [ 38] cache[  w]     1 [ 26] cache[ w ]     
  27   2 [ 36] cache[  w]     1 [ 24] cache[ w ]     
  28   2 [ 34] cache[  w]     1 [ 22] cache[ w ]     
  29   2 [ 32] cache[  w]     1 [ 20] cache[ w ]     
---------------------------------------------------
  30   2 [ 30] cache[  w]     1 [ 18] cache[ w ]     
  31   2 [ 28] cache[  w]     1 [ 16] cache[ w ]     
  32   2 [ 26] cache[  w]     1 [ 14] cache[ w ]     
  33   2 [ 24] cache[  w]     1 [ 12] cache[ w ]     
  34   2 [ 22] cache[  w]     1 [ 10] cache[ w ]     
  35   2 [ 20] cache[  w]     1 [  8] cache[ w ]     
  36   2 [ 18] cache[  w]     1 [  6] cache[ w ]     
  37   2 [ 16] cache[  w]     1 [  4] cache[ w ]     
  38   2 [ 14] cache[  w]     1 [  2] cache[ w ]     
  39   2 [ 12] cache[  w]     1 [  0] cache[ w ]     
---------------------------------------------------
  40   - [   ] cache[  w]     2 [ 11] cache[ w ]     
  41   - [   ] cache[  w]     2 [ 10] cache[ w ]     
  42   - [   ] cache[  w]     2 [  9] cache[ w ]     
  43   - [   ] cache[  w]     2 [  8] cache[ w ]     
  44   - [   ] cache[  w]     2 [  7] cache[ w ]     
  45   - [   ] cache[  w]     2 [  6] cache[ w ]     
  46   - [   ] cache[  w]     2 [  5] cache[ w ]     
  47   - [   ] cache[  w]     2 [  4] cache[ w ]     
  48   - [   ] cache[  w]     2 [  3] cache[ w ]     
  49   - [   ] cache[  w]     2 [  2] cache[ ww]     
---------------------------------------------------
  50   - [   ] cache[  w]     2 [  0] cache[ ww]  
  开启 per_cpu_queues 独立 CPU 队列，peek_interval=10，代表每 10 个时间单位会尝试任务窃取。一共 3 个作业：job0 运行时间 0，启动立刻结束；job1 运行 70、工作集 20；job2 运行 80、工作集 50。缓存大小 100，预热时间 10，时间片 10。种子 200 初始分配：CPU0 队列`[0,2]`，CPU1 队列`[1]`。
前期 job0 在 time=0 结束，CPU0 开始运行 job2，CPU1 运行 job1，两个作业连续运行，先后满足预热条件进入热缓存。job1 原始时长更短，会先完成；当 job1 在 CPU1 上结束之后，CPU1 变为空闲，下一次窃取检查点（间隔 10）会尝试从 CPU0 的队列窃取 job2。job2 被窃取到 CPU1 上继续执行，此时 job2 已经在 CPU0 上完成预热，迁移后会丢失原有 CPU 的缓存亲和性，需要在新 CPU 上重新预热。最终总完成时间会比之前关闭窃取（-P 0）的场景更长。
- Reasoning / 理由：per_cpu_queues 开启后每个 CPU 拥有私有队列，peek_interval=10 开启窃取机制，每隔 10tick 空闲 CPU 会去偷其他 CPU 队列尾部的任务。初始阶段 CPU0 跑 job2、CPU1 跑 job1，互不干扰，都可以连续运行、完成预热。job1 先跑完，CPU1 空闲，触发窃取，把 job2 拿到 CPU1 继续执行。任务跨 CPU 迁移会造成缓存失效，需要重新累积 warmup 时间。因此虽然窃取可以利用空闲 CPU，但会带来缓存丢失的代价，增加整体完成时间。
- Verified result / 验证结果：
- Analysis / 分析：

## Q4
- Prediction / 预测：
执行命令：python3 multi.py -n 2 -p -P 0 -M 30 -s 200 -t -C -T 
ARG seed 200
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 0
ARG warmup_time 10
ARG cache_size 30
ARG random_order False
ARG trace True
ARG trace_time True
ARG trace_cache True
ARG trace_sched False
ARG compute False

Job name:0 run_time:0 working_set_size:40
Job name:1 run_time:70 working_set_size:20
Job name:2 run_time:80 working_set_size:50

Scheduler CPU 0 queue: ['0', '2']
Scheduler CPU 1 queue: ['1']

   0   0 [  0] cache[   ]     1 [ 69] cache[   ]     
   1   2 [ 79] cache[   ]     1 [ 68] cache[   ]     
   2   2 [ 78] cache[   ]     1 [ 67] cache[   ]     
   3   2 [ 77] cache[   ]     1 [ 66] cache[   ]     
   4   2 [ 76] cache[   ]     1 [ 65] cache[   ]     
   5   2 [ 75] cache[   ]     1 [ 64] cache[   ]     
   6   2 [ 74] cache[   ]     1 [ 63] cache[   ]     
   7   2 [ 73] cache[   ]     1 [ 62] cache[   ]     
   8   2 [ 72] cache[   ]     1 [ 61] cache[   ]     
   9   2 [ 71] cache[   ]     1 [ 60] cache[ w ]     
---------------------------------------------------
  10   2 [ 70] cache[   ]     1 [ 58] cache[ w ]     
  11   2 [ 69] cache[   ]     1 [ 56] cache[ w ]     
  12   2 [ 68] cache[   ]     1 [ 54] cache[ w ]     
  13   2 [ 67] cache[   ]     1 [ 52] cache[ w ]     
  14   2 [ 66] cache[   ]     1 [ 50] cache[ w ]     
  15   2 [ 65] cache[   ]     1 [ 48] cache[ w ]     
  16   2 [ 64] cache[   ]     1 [ 46] cache[ w ]     
  17   2 [ 63] cache[   ]     1 [ 44] cache[ w ]     
  18   2 [ 62] cache[   ]     1 [ 42] cache[ w ]     
  19   2 [ 61] cache[   ]     1 [ 40] cache[ w ]     
---------------------------------------------------
  20   2 [ 60] cache[   ]     1 [ 38] cache[ w ]     
  21   2 [ 59] cache[   ]     1 [ 36] cache[ w ]     
  22   2 [ 58] cache[   ]     1 [ 34] cache[ w ]     
  23   2 [ 57] cache[   ]     1 [ 32] cache[ w ]     
  24   2 [ 56] cache[   ]     1 [ 30] cache[ w ]     
  25   2 [ 55] cache[   ]     1 [ 28] cache[ w ]     
  26   2 [ 54] cache[   ]     1 [ 26] cache[ w ]     
  27   2 [ 53] cache[   ]     1 [ 24] cache[ w ]     
  28   2 [ 52] cache[   ]     1 [ 22] cache[ w ]     
  29   2 [ 51] cache[   ]     1 [ 20] cache[ w ]     
---------------------------------------------------
  30   2 [ 50] cache[   ]     1 [ 18] cache[ w ]     
  31   2 [ 49] cache[   ]     1 [ 16] cache[ w ]     
  32   2 [ 48] cache[   ]     1 [ 14] cache[ w ]     
  33   2 [ 47] cache[   ]     1 [ 12] cache[ w ]     
  34   2 [ 46] cache[   ]     1 [ 10] cache[ w ]     
  35   2 [ 45] cache[   ]     1 [  8] cache[ w ]     
  36   2 [ 44] cache[   ]     1 [  6] cache[ w ]     
  37   2 [ 43] cache[   ]     1 [  4] cache[ w ]     
  38   2 [ 42] cache[   ]     1 [  2] cache[ w ]     
  39   2 [ 41] cache[   ]     1 [  0] cache[ w ]     
---------------------------------------------------
  40   2 [ 40] cache[   ]     - [   ] cache[ w ]     
  41   2 [ 39] cache[   ]     - [   ] cache[ w ]     
  42   2 [ 38] cache[   ]     - [   ] cache[ w ]     
  43   2 [ 37] cache[   ]     - [   ] cache[ w ]     
  44   2 [ 36] cache[   ]     - [   ] cache[ w ]     
  45   2 [ 35] cache[   ]     - [   ] cache[ w ]     
  46   2 [ 34] cache[   ]     - [   ] cache[ w ]     
  47   2 [ 33] cache[   ]     - [   ] cache[ w ]     
  48   2 [ 32] cache[   ]     - [   ] cache[ w ]     
  49   2 [ 31] cache[   ]     - [   ] cache[ w ]     
---------------------------------------------------
  50   2 [ 30] cache[   ]     - [   ] cache[ w ]     
  51   2 [ 29] cache[   ]     - [   ] cache[ w ]     
  52   2 [ 28] cache[   ]     - [   ] cache[ w ]     
  53   2 [ 27] cache[   ]     - [   ] cache[ w ]     
  54   2 [ 26] cache[   ]     - [   ] cache[ w ]     
  55   2 [ 25] cache[   ]     - [   ] cache[ w ]     
  56   2 [ 24] cache[   ]     - [   ] cache[ w ]     
  57   2 [ 23] cache[   ]     - [   ] cache[ w ]     
  58   2 [ 22] cache[   ]     - [   ] cache[ w ]     
  59   2 [ 21] cache[   ]     - [   ] cache[ w ]     
---------------------------------------------------
  60   2 [ 20] cache[   ]     - [   ] cache[ w ]     
  61   2 [ 19] cache[   ]     - [   ] cache[ w ]     
  62   2 [ 18] cache[   ]     - [   ] cache[ w ]     
  63   2 [ 17] cache[   ]     - [   ] cache[ w ]     
  64   2 [ 16] cache[   ]     - [   ] cache[ w ]     
  65   2 [ 15] cache[   ]     - [   ] cache[ w ]     
  66   2 [ 14] cache[   ]     - [   ] cache[ w ]     
  67   2 [ 13] cache[   ]     - [   ] cache[ w ]     
  68   2 [ 12] cache[   ]     - [   ] cache[ w ]     
  69   2 [ 11] cache[   ]     - [   ] cache[ w ]     
---------------------------------------------------
  70   2 [ 10] cache[   ]     - [   ] cache[ w ]     
  71   2 [  9] cache[   ]     - [   ] cache[ w ]     
  72   2 [  8] cache[   ]     - [   ] cache[ w ]     
  73   2 [  7] cache[   ]     - [   ] cache[ w ]     
  74   2 [  6] cache[   ]     - [   ] cache[ w ]     
  75   2 [  5] cache[   ]     - [   ] cache[ w ]     
  76   2 [  4] cache[   ]     - [   ] cache[ w ]     
  77   2 [  3] cache[   ]     - [   ] cache[ w ]     
  78   2 [  2] cache[   ]     - [   ] cache[ w ]     
  79   2 [  1] cache[   ]     - [   ] cache[ w ]     
---------------------------------------------------
  80   2 [  0] cache[   ]     - [   ] cache[ w ]     
  开启 per_cpu_queues 独立 CPU 队列，peek_interval=0，关闭任务窃取；cache_size=30（-M 30）。3 个作业：job0 运行时间 0，启动立刻结束；job1 运行 70、工作集大小 20；job2 运行 80、工作集大小 50。预热时间 warmup_time=10，时间片 quantum=10。种子 200 初始分配：CPU0 队列`[0,2]`，CPU1 队列`[1]`。
job0 在 time=0 结束，CPU0 开始运行 job2，CPU1 运行 job1。job1 工作集 20 ≤ 缓存大小 30，连续运行 10tick 后可以成功预热，标记 w；job2 工作集 50 > 缓存大小 30，超出缓存容量，无法完成预热，始终不会得到 w 标记。任务不会跨 CPU 迁移。job1 先运行完成，之后 CPU1 空闲，CPU0 继续单独运行 job2 直到结束。整体总耗时会比 cache_size=100 的同配置场景更长。
- Reasoning / 理由：per_cpu_queues 开启、peek_interval=0，每个 CPU 任务固定、不能窃取。缓存大小 30 决定：只有作业的 working_set_size ≤ cache_size，才有可能成功预热进入热缓存。job1 工作集 20 小于 30，满足条件，连续跑够 10tick 即可预热；job2 工作集 50 大于缓存容量 30，缓存放不下它的数据，永远无法预热。两个作业各自连续运行，不会被抢占，job1 总时长更短优先结束，之后只剩 CPU0 跑 job2。
- Verified result / 验证结果：
- Analysis / 分析：