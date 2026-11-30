# OSTEP Multi Homework Answers

## Q1
问题：To start things off, let’s learn how to use the simulator to study how to build an effective multi-processor scheduler. The first simulation will run just one job, which has a run-time of 30, and a working-set size of 200. Run this job (called job ’a’ here) on one simulated CPU as follows: ./multi.py -n 1 -L a:30:200. How long will it take to complete? Turn on the  -c  flag to see a final answer, and the  -t flag to see a tick-by-tick trace of the job and how it is scheduled.

- Prediction / 预测：  
执行命令：python3 multi.py -n 1 -L a:30:200
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:30:200
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:30 working_set_size:200

Scheduler central queue: ['a']

作业 a 会在 tick 编号 29 执行结束，一共占用 30 个时间 tick（tick 从 0 开始计数：0~29）。

- Reasoning / 理由：从输出参数可以看到，缓存大小 cache_size=100，作业 a 的工作集大小为 200，200 大于 100，工作集无法放进缓存，缓存永远无法预热，始终处于冷缓存状态。冷缓存下每一个时间 tick 只能消耗 1 单位的运行时间，作业总共需要 30 单位 CPU 时间。tick 从 0 开始编号，所以最后执行的 tick 编号是 29。

- Verified result / 验证结果：

- Analysis / 分析：

## Q2
问题：Now increase the cache size so as to make the job’s working set (size=200) fit into the cache (which, by default, is size=100); for example, run ./multi.py -n 1 -L a:30:200 -M 300. Can you predict how fast the job will run once it fits in cache? (hint: remember the key parameter of the warm_rate, which is set by the -r flag) Check your answer by running with the solve flag (-c) enabled.

- Prediction / 预测：  
执行命令：python3 multi.py -n 1 -L a:30:200 -M 300 


作业 a 总共需要 20 个时间单位完成，tick 编号从 0 到 19。
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:30:200
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 300
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:30 working_set_size:200

Scheduler central queue: ['a']

- Reasoning / 理由：从输出参数看到 cache_size=300，作业工作集 200，200＜300，工作集可以放进缓存。默认 warmup_time=10、warm_rate=2。前连续 10 个 tick 是冷缓存阶段，每个 tick 消耗 1 单位运行时间，一共消耗 10；连续跑满 10 tick 后缓存变为热缓存，每个 tick 消耗 2 单位运行时间，剩余 20 的工作量需要 10 tick。总时间 10+10=20，tick 从 0 开始计数，最后 tick 编号为 19。

- Verified result / 验证结果：

- Analysis / 分析：

## Q3
问题：One cool thing about multi.py is that you can see more detail about what is going on with different tracing flags. Run the same simulation as above, but this time with time_left tracing enabled (-T). This flag shows both the job that was scheduled on a CPU at each time step, as well as how much run-time that job has left after each tick has run. What do you notice about how that second column decreases?

- Prediction / 预测：  
执行命令：python3 multi.py -n 1 -L a:30:200 -M 300 -T 
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:30:200
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 300
ARG random_order False
ARG trace False
ARG trace_time True
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:30 working_set_size:200

Scheduler central queue: ['a']

   0   a [ 29]      
   1   a [ 28]      
   2   a [ 27]      
   3   a [ 26]      
   4   a [ 25]      
   5   a [ 24]      
   6   a [ 23]      
   7   a [ 22]      
   8   a [ 21]      
   9   a [ 20]      
----------------
  10   a [ 18]      
  11   a [ 16]      
  12   a [ 14]      
  13   a [ 12]      
  14   a [ 10]      
  15   a [  8]      
  16   a [  6]      
  17   a [  4]      
  18   a [  2]      
  19   a [  0]      

前 10 个 tick，作业剩余运行时间每次减少 1；从第 10 个 tick 开始，剩余运行时间每次减少 2。

- Reasoning / 理由：从输出参数可知缓存大小为 300，作业工作集 200，能够放入缓存。默认 warmup_time=10，warm_rate=2。前 10 个 tick 为冷缓存阶段，每一个 tick 消耗 1 单位运行时间；连续运行满 10 个 tick 之后缓存变为热缓存，每一个 tick 消耗 2 单位运行时间，因此剩余运行时间的下降速度会加快。

- Verified result / 验证结果：

- Analysis / 分析：

## Q4
问题：Now add the cache-tracing flag (-C), which shows the state of the cache at each step. When does the cache become warm for this job? What happens if we change warmup_time to something larger or smaller?

- Prediction / 预测：  
执行命令：python3 multi.py -n 1 -L a:30:200 -M 300 -T -C 
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:30:200
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 300
ARG random_order False
ARG trace False
ARG trace_time True
ARG trace_cache True
ARG trace_sched False
ARG compute False

Job name:a run_time:30 working_set_size:200

Scheduler central queue: ['a']

   0   a [ 29] cache[ ]     
   1   a [ 28] cache[ ]     
   2   a [ 27] cache[ ]     
   3   a [ 26] cache[ ]     
   4   a [ 25] cache[ ]     
   5   a [ 24] cache[ ]     
   6   a [ 23] cache[ ]     
   7   a [ 22] cache[ ]     
   8   a [ 21] cache[ ]     
   9   a [ 20] cache[w]     
-------------------------
  10   a [ 18] cache[w]     
  11   a [ 16] cache[w]     
  12   a [ 14] cache[w]     
  13   a [ 12] cache[w]     
  14   a [ 10] cache[w]     
  15   a [  8] cache[w]     
  16   a [  6] cache[w]     
  17   a [  4] cache[w]     
  18   a [  2] cache[w]     
  19   a [  0] cache[w]    

在第 9 个 tick 结束时缓存变为热缓存；warmup_time 变小，缓存更早进入热状态，总运行时间缩短；warmup_time 变大，缓存预热需要更长连续运行时间，进入热缓存的时间延后，总运行时间变长。

- Reasoning / 理由：当前缓存大小 300，作业工作集 200，可以放入缓存，本次 warmup_time=10。作业需要连续不间断运行累计达到 warmup_time 个 tick，缓存标记为热缓存。warmup_time 代表预热所需连续运行时长，该参数直接决定开启加速的时机。

- Verified result / 验证结果：

- Analysis / 分析：

## Q5
问题：


- Prediction / 预测：  
执行命令：python3 multi.py -n 2 -L a:100:100,b:100:50,c:100:50
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:50,c:100:50
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:50
Job name:c run_time:100 working_set_size:50

Scheduler central queue: ['a', 'b', 'c']

总完成时间预计为 150。作业会在两个 CPU 之间频繁迁移，缓存很难成功预热，几乎无法获得热缓存带来的加速效果。

- Reasoning / 理由：从输出参数可知，系统为 2 核 CPU，采用集中式全局队列轮转调度，quantum=10，一共有 a、b、c 三个作业，每个作业都需要 100 单位 CPU 时间。同一时刻最多只能同时运行两个作业，每 10 个 tick 进行一次调度切换。调度时作业可能被分配到另一个 CPU 上执行，一旦发生 CPU 迁移，之前 CPU 上的缓存状态失效，需要重新累计连续运行时间来预热，因此缓存很难进入热状态。3 个作业总 CPU 需求 300，双核并行，理论理想最小时间 150，在轮转调度下预计最终完成时间接近 150。

- Verified result / 验证结果：

- Analysis / 分析：

## Q6
问题：Now we’ll apply some explicit controls to study cache affinity, as described in the chapter. To do this, you’ll need the -A flag. This flag can be used to limit which CPUs the scheduler can place a particular job upon. In this case, let’s use it to place jobs ’b’ and ’c’ on CPU 1, while restricting ’a’ to CPU 0. This magic is accomplished by typing this ./multi.py -n 2 -L a:100:100,b:100:50,c:100:50 -A a:0,b:1,c:1; don’t forget to turn on various tracing options to see what is really happening! Can you predict how fast this version will run? Why does it do better? Will other combinations of ’a’, ’b’, and ’c’ onto the two processors run faster or slower?


- Prediction / 预测：  
执行命令：python3 multi.py -n 2 -L a:100:100,b:100:50,c:100:50 -A a:0,b:1,c:1
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:50,c:100:50
ARG affinity a:0,b:1,c:1
ARG per_cpu_queues False
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:50
Job name:c run_time:100 working_set_size:50

Scheduler central queue: ['a', 'b', 'c']

总完成时间预计为 200。作业 a 固定在 CPU0 持续运行，缓存可以稳定预热；b、c 被限制在 CPU1 内部轮转，不会跨 CPU 迁移。相比 Q5，缓存局部性被保护，热缓存占比会显著提高。如果更换分配方案，若把更多作业放到同一个 CPU 上，该 CPU 上调度切换变多，预热效果变差、总耗时变长；均衡分配的方案性能更好。


- Reasoning / 理由：从输出参数可知，系统 2 核，-A 设置亲和绑定：a 只能在 CPU0 运行，b、c 只能在 CPU1 运行，quantum=10，warmup_time=10。CPU0 单独执行 a，a 可以连续不间断运行，满足预热时长后缓存保持热状态，持续获得加速；CPU1 上只有 b、c 两个作业轮转，作业不会跑到另一个 CPU，不会因为跨 CPU 迁移清空缓存。CPU0 完成 a 需要 100 时间单位，CPU1 串行轮转跑完 b、c 一共需要 200 时间单位，整体由 CPU1 的耗时决定，总完成时间预计 200。对比上一题无亲和绑定的情况，消除了跨 CPU 迁移带来的缓存失效，缓存可以有效预热。

- Verified result / 验证结果：

- Analysis / 分析：

## Q7
问题：One interesting aspect of caching multiprocessors is the opportunity for better-than-expected speedup of jobs when using multiple CPUs (and their caches) as compared to running jobs on a single processor. Specifically, when you run on N CPUs, sometimes you can speed up by more than a factor of N, a situation entitled super-linear speedup. To experiment with this, use the job description here (-L a:100:100,b:100:100,c:100:100) with a small cache (-M 50) to create three jobs. Run this on systems with 1, 2, and 3 CPUs (-n 1, -n 2, -n 3). Now, do the same, but with a larger per-CPU cache of size 100. What do you notice about performance as the number of CPUs scales? Use 　-c to confirm your guesses, and other tracing flags to dive even deeper.

- Prediction / 预测：  
小缓存组：缓存小 -M 50
执行命令1：python3 multi.py -n 1 -M 50 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 50
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

当缓存大小为 50（小于作业工作集 100），单 CPU 运行 3 个作业时，缓存无法容纳单个作业完整工作集，作业切换会频繁造成缓存失效，预热很难稳定维持，总完成时间较长；增加 CPU 数量到 2、3 后，系统总缓存容量变大，缓存冲突减少，加速效果会明显变好，会出现超线性加速。
当缓存大小为 100（刚好等于作业工作集），单 CPU 就可以把作业完整放入缓存，预热稳定；增加 CPU 后性能接近线性提升，不容易出现超线性加速。

执行命令2：python3 multi.py -n 2 -M 50 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 50
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

缓存大小 50，CPU 数量为 2，两个 CPU 各自拥有独立的 50 容量缓存。3 个作业在双核上并行调度，虽然单个缓存依旧放不下作业 100 大小的工作集，但相比单核，系统总缓存容量变大、调度切换频率降低，会出现一部分缓存预热，整体完成时间会比n=1时明显缩短；但还达不到理想的超线性加速，等到n=3每个作业独占一个 CPU 时，预热收益会更高。

执行命令3： python3 multi.py -n 3 -M 50 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 3
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 50
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

缓存大小 50，CPU 数量为 3，刚好 3 个作业对应 3 个 CPU，每个作业可以独占一个 CPU 运行。但单个缓存容量 50 依旧小于作业工作集 100，不过作业不会被抢占切换，能够持续在同一个 CPU 上运行，有机会累计到 warmup_time，产生缓存预热收益，完成时间相比 n=2 会进一步缩短，有望观察到超线性加速。

大缓存组：缓存大 -M 100
执行命令4：python3 multi.py -n 1 -M 100 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 1
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

缓存大小 100，刚好等于作业的工作集大小 100，单 CPU 串行调度 3 个作业。作业在 CPU 上连续运行时，缓存可以放下完整工作集，运行满 warmup_time 之后就能进入热缓存状态，获得缓存加速；但每次时间片切到别的作业时，缓存内容会被替换，下一个作业需要重新预热。整体完成时间会比 M=50、n=1 的情况更短，存在缓存预热带来的加速收益。

执行命令5： python3 multi.py -n 2 -M 100 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

缓存大小 100，等于作业工作集大小 100，2 个 CPU、3 个作业使用全局队列调度。两个 CPU 可以同时容纳两个作业的完整工作集，有机会达到预热条件；但一共有 3 个作业，会不断发生作业切换，部分缓存的预热状态会被冲刷。整体完成时间相比 n=1 会缩短，存在少量缓存预热收益，但无法全程保持热缓存。

执行命令6： python3 multi.py -n 3 -M 100 -L a:100:100,b:100:100,c:100:100
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:100,c:100:100
ARG affinity 
ARG per_cpu_queues False
ARG num_cpus 3
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:100
Job name:c run_time:100 working_set_size:100

Scheduler central queue: ['a', 'b', 'c']

缓存大小 100，和作业工作集相等，3 个 CPU 对应 3 个作业，全局队列调度。每个作业可以独占一个 CPU 持续运行，不会发生作业切换替换缓存。作业连续运行达到 warmup_time 之后，缓存会成功预热，并且可以一直保持热缓存状态，因此除了 3 核并行带来的加速之外，还能获得缓存预热带来的额外加速，出现超线性加速，总耗时会小于 100。

- Reasoning / 理由：
小缓存组
命令1:
从当前参数可见：3 个作业 a/b/c，每个工作集大小 100，本次缓存 cache_size=50，小于工作集。单 CPU 下，3 个作业轮流调度，缓存容量不足，每次切换作业都会挤占缓存，很难长时间保持热缓存，缓存收益很低。
超线性加速的本质是：每个 CPU 拥有独立缓存，CPU 越多，系统总缓存容量越大。-M 50 场景下，CPU 增加，总缓存变大，缓解了缓存放不下工作集的问题，带来超出线性的加速。
而 - M 100 时，单个 CPU 缓存就足够放下一整个作业，单 CPU 已经拿到缓存全部收益，增加 CPU 只能单纯并行分摊任务，加速比接近线性。

命令2:
作业工作集 100，单 CPU 缓存只有 50，无法完整容纳一个作业的工作集。双核场景下有两套独立缓存，可以同时缓存两个作业的部分数据，相比单核只有一份缓存、频繁被冲刷，缓存更容易累积到 warmup_time，产生一定的热缓存。但一共 3 个作业，只有 2 个 CPU，仍然会发生作业抢占缓存、切换冲刷的情况，所以预热收益有限，加速效果弱于 n=3 的场景。

命令3:每个作业的工作集是 100，缓存只有 50，无法一次性放下全部数据。但 3 核 3 作业，每个作业固定在自己的 CPU 上持续运行，不会和别的作业来回抢占、冲刷缓存，有机会持续填充缓存并达到预热时间。对比 n=1、n=2，不再有作业之间互相替换缓存的情况，更容易获得 warm 缓存带来的额外加速效果。

大缓存组
命令4:cache_size=100 和作业工作集相等，单个作业的数据可以完整放进缓存。当一个作业连续运行 10 个时间单位（warmup_time）后，缓存预热成功，后续运行会更快。但只有 1 个 CPU，3 个作业轮流抢占，每次切换作业都会清空之前的缓存，所以每个作业都需要反复重新预热，缓存收益会被切换抵消一部分。

命令5:缓存容量足够放下单个作业的全部工作集，作业连续运行满 10 个时间单位就可以完成预热。但只有 2 个 CPU，3 个作业需要轮流调度，当新作业被调度上来时，会替换掉 CPU 上原有缓存内容，预热状态丢失。因此只能阶段性出现预热，缓存收益有限，加速主要来自双核并行。

命令6:缓存容量刚好放下单个作业的全部工作集，满足预热的容量条件。3 个作业、3 个 CPU，每个作业分配到一个 CPU 后持续运行，不会有其他作业抢占该 CPU、覆盖缓存。一旦累计运行满 10 个时间单位，缓存预热完成，后续都可以在热缓存下运行，因此会产生缓存加速，耗时比单纯线性并行的 100 更短。

- Verified result / 验证结果：

- Analysis / 分析：

## Q8
问题：One other aspect of the simulator worth studying is the per-CPU scheduling option, the -p flag. Run with two CPUs again, and this three job configuration (-L a:100:100,b:100:50,c:100:50). How does this option do, as opposed to the hand-controlled affinity limits you put in place above? How does performance change as you alter the ‘peek interval’ (-P) to lower or higher values? How does this per-CPU approach work as the number of CPUs scales?

- Prediction / 预测：  
① 基准：-P 30
执行命令：python3 multi.py -n 2 -p -P 30 -L a:100:100,b:100:50,c:100:50
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:50,c:100:50
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 30
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:50
Job name:c run_time:100 working_set_size:50

Scheduler CPU 0 queue: ['a', 'c']
Scheduler CPU 1 queue: ['b']

开启  -p  每 CPU 独立队列调度，peek_interval=30，初始分配：CPU0 队列 [a,c]，CPU1 队列 [b]。系统每隔 30 个时间单位尝试任务窃取。对比手动亲和绑定方案，负载可以自动均衡，但如果发生任务窃取，作业会迁移到其他 CPU，缓存局部性被破坏，热缓存占比下降；整体性能大概率弱于固定亲和绑定。

② 小peek interval，频繁任务窃取
执行命令：python3 multi.py -n 2 -p -P 10 -L a:100:100,b:100:50,c:100:50
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:50,c:100:50
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 10
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:50
Job name:c run_time:100 working_set_size:50

Scheduler CPU 0 queue: ['a', 'c']
Scheduler CPU 1 queue: ['b']

开启  -p  每 CPU 独立队列调度，peek_interval=10，初始分配：CPU0 队列 [a,c]，CPU1 队列 [b]。相比 P=30 的基准组，偷看检查间隔变短，任务窃取触发更加频繁，作业跨 CPU 迁移次数更多，缓存反复失效，热缓存占比会进一步下降，整体性能弱于 P=30 组。

③ 大peek interval，极少窃取
执行命令：python3 multi.py -n 2 -p -P 100 -L a:100:100,b:100:50,c:100:50
ARG seed 0
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list a:100:100,b:100:50,c:100:50
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 2
ARG quantum 10
ARG peek_interval 100
ARG warmup_time 10
ARG cache_size 100
ARG random_order False
ARG trace False
ARG trace_time False
ARG trace_cache False
ARG trace_sched False
ARG compute False

Job name:a run_time:100 working_set_size:100
Job name:b run_time:100 working_set_size:50
Job name:c run_time:100 working_set_size:50

Scheduler CPU 0 queue: ['a', 'c']
Scheduler CPU 1 queue: ['b']

开启  -p  每 CPU 独立队列调度，peek_interval=100，初始分配：CPU0 队列 [a,c]，CPU1 队列 [b]。偷看间隔很长，在整个仿真周期内大概率不会触发任务窃取，所有作业固定在初始分配的 CPU 上运行，缓存局部性能够保留，热缓存占比高于 P=30、P=10 两组，性能更接近手动亲和绑定方案。

- Reasoning / 理由：
① 基准：-P 30: -p 开启 per-CPU 本地队列，初始分配后 CPU0 有两个作业 a、c，CPU1 只有作业 b。peek_interval=30，每隔 30tick 空闲 CPU 才会尝试窃取任务。
手动亲和绑定是固定作业在指定 CPU，不会迁移，缓存预热后可以持续生效；而任务窃取会把作业挪到另一个 CPU，原有热缓存失效，需要重新预热。本案例中 a 的工作集 100 刚好等于缓存大小，一旦迁移代价更大。

② 小peek interval，频繁任务窃取: peek_interval=10 意味着每 10 个时间单位就会检查一次是否可以窃取任务。CPU1 的 b 先运行结束后，会更快触发窃取动作，并且后续还有机会多次窃取。每次作业迁移都会让原有 CPU 上的热缓存失效，a 的工作集等于缓存大小，迁移的预热开销很大，频繁窃取会持续破坏缓存局部性，降低热缓存比例。

③ 大peek interval，极少窃取:peek_interval=100，意味着要间隔 100 个时间单位才会进行一次任务窃取检查。本次仿真总时长不足 100tick，在整个运行过程中不会触发窃取动作。a 和 c 始终在 CPU0 运行，b 始终在 CPU1 运行，作业不会跨 CPU 迁移，缓存预热之后可以持续发挥加速效果。缺点是如果出现负载不均衡，需要很久才能调度，负载均衡能力弱于更小 P 值的配置。

- Verified result / 验证结果：

- Analysis / 分析：

## Q9
问题：Finally, feel free to just generate random workloads and see if you can predict their performance on different numbers of processors, cache sizes, and scheduling options. If you do this, you’ll soon be a multi-processor scheduling master, which is a pretty awesome thing to be. Good luck! 

- Prediction / 预测：  
实验组1：2核
执行命令：python3 multi.py -n 2 -s 100 -p -P 30 -M 100 -t -C -T
ARG seed 100
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues True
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

Job name:0 run_time:10 working_set_size:90
Job name:1 run_time:70 working_set_size:140
Job name:2 run_time:70 working_set_size:80

Scheduler CPU 0 queue: ['0', '2']
Scheduler CPU 1 queue: ['1']

   0   0 [  9] cache[   ]     1 [ 69] cache[   ]     
   1   0 [  8] cache[   ]     1 [ 68] cache[   ]     
   2   0 [  7] cache[   ]     1 [ 67] cache[   ]     
   3   0 [  6] cache[   ]     1 [ 66] cache[   ]     
   4   0 [  5] cache[   ]     1 [ 65] cache[   ]     
   5   0 [  4] cache[   ]     1 [ 64] cache[   ]     
   6   0 [  3] cache[   ]     1 [ 63] cache[   ]     
   7   0 [  2] cache[   ]     1 [ 62] cache[   ]     
   8   0 [  1] cache[   ]     1 [ 61] cache[   ]     
   9   0 [  0] cache[w  ]     1 [ 60] cache[   ]     
---------------------------------------------------
  10   2 [ 69] cache[w  ]     1 [ 59] cache[   ]     
  11   2 [ 68] cache[w  ]     1 [ 58] cache[   ]     
  12   2 [ 67] cache[w  ]     1 [ 57] cache[   ]     
  13   2 [ 66] cache[w  ]     1 [ 56] cache[   ]     
  14   2 [ 65] cache[w  ]     1 [ 55] cache[   ]     
  15   2 [ 64] cache[w  ]     1 [ 54] cache[   ]     
  16   2 [ 63] cache[w  ]     1 [ 53] cache[   ]     
  17   2 [ 62] cache[w  ]     1 [ 52] cache[   ]     
  18   2 [ 61] cache[w  ]     1 [ 51] cache[   ]     
  19   2 [ 60] cache[  w]     1 [ 50] cache[   ]     
---------------------------------------------------
  20   2 [ 58] cache[  w]     1 [ 49] cache[   ]     
  21   2 [ 56] cache[  w]     1 [ 48] cache[   ]     
  22   2 [ 54] cache[  w]     1 [ 47] cache[   ]     
  23   2 [ 52] cache[  w]     1 [ 46] cache[   ]     
  24   2 [ 50] cache[  w]     1 [ 45] cache[   ]     
  25   2 [ 48] cache[  w]     1 [ 44] cache[   ]     
  26   2 [ 46] cache[  w]     1 [ 43] cache[   ]     
  27   2 [ 44] cache[  w]     1 [ 42] cache[   ]     
  28   2 [ 42] cache[  w]     1 [ 41] cache[   ]     
  29   2 [ 40] cache[  w]     1 [ 40] cache[   ]     
---------------------------------------------------
  30   2 [ 38] cache[  w]     1 [ 39] cache[   ]     
  31   2 [ 36] cache[  w]     1 [ 38] cache[   ]     
  32   2 [ 34] cache[  w]     1 [ 37] cache[   ]     
  33   2 [ 32] cache[  w]     1 [ 36] cache[   ]     
  34   2 [ 30] cache[  w]     1 [ 35] cache[   ]     
  35   2 [ 28] cache[  w]     1 [ 34] cache[   ]     
  36   2 [ 26] cache[  w]     1 [ 33] cache[   ]     
  37   2 [ 24] cache[  w]     1 [ 32] cache[   ]     
  38   2 [ 22] cache[  w]     1 [ 31] cache[   ]     
  39   2 [ 20] cache[  w]     1 [ 30] cache[   ]     
---------------------------------------------------
  40   2 [ 18] cache[  w]     1 [ 29] cache[   ]     
  41   2 [ 16] cache[  w]     1 [ 28] cache[   ]     
  42   2 [ 14] cache[  w]     1 [ 27] cache[   ]     
  43   2 [ 12] cache[  w]     1 [ 26] cache[   ]     
  44   2 [ 10] cache[  w]     1 [ 25] cache[   ]     
  45   2 [  8] cache[  w]     1 [ 24] cache[   ]     
  46   2 [  6] cache[  w]     1 [ 23] cache[   ]     
  47   2 [  4] cache[  w]     1 [ 22] cache[   ]     
  48   2 [  2] cache[  w]     1 [ 21] cache[   ]     
  49   2 [  0] cache[  w]     1 [ 20] cache[   ]     
---------------------------------------------------
  50   - [   ] cache[  w]     1 [ 19] cache[   ]     
  51   - [   ] cache[  w]     1 [ 18] cache[   ]     
  52   - [   ] cache[  w]     1 [ 17] cache[   ]     
  53   - [   ] cache[  w]     1 [ 16] cache[   ]     
  54   - [   ] cache[  w]     1 [ 15] cache[   ]     
  55   - [   ] cache[  w]     1 [ 14] cache[   ]     
  56   - [   ] cache[  w]     1 [ 13] cache[   ]     
  57   - [   ] cache[  w]     1 [ 12] cache[   ]     
  58   - [   ] cache[  w]     1 [ 11] cache[   ]     
  59   - [   ] cache[  w]     1 [ 10] cache[   ]     
---------------------------------------------------
  60   - [   ] cache[  w]     1 [  9] cache[   ]     
  61   - [   ] cache[  w]     1 [  8] cache[   ]     
  62   - [   ] cache[  w]     1 [  7] cache[   ]     
  63   - [   ] cache[  w]     1 [  6] cache[   ]     
  64   - [   ] cache[  w]     1 [  5] cache[   ]     
  65   - [   ] cache[  w]     1 [  4] cache[   ]     
  66   - [   ] cache[  w]     1 [  3] cache[   ]     
  67   - [   ] cache[  w]     1 [  2] cache[   ]     
  68   - [   ] cache[  w]     1 [  1] cache[   ]     
  69   - [   ] cache[  w]     1 [  0] cache[   ]   

CPU0 队列：job0、job2；CPU1 队列：job1。job0 运行时间最短，最先在 CPU0 完成；之后 CPU0 持续运行 job2，job1 一直在 CPU1 上运行，整个过程没有发生任务窃取，所有作业都固定在初始分配的 CPU 上执行。job0 工作集 90、job2 工作集 80，都小于缓存 100，都可以成功预热；job1 工作集 140 大于缓存 100，无法完整预热。总完成时间在 69 时刻。

实验组2：4核
执行命令：python3 multi.py -n 4 -s 100 -p -P 30 -M 100 -t -C -T
ARG seed 100
ARG job_num 3
ARG max_run 100
ARG max_wset 200
ARG job_list 
ARG affinity 
ARG per_cpu_queues True
ARG num_cpus 4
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

Job name:0 run_time:10 working_set_size:90
Job name:1 run_time:70 working_set_size:140
Job name:2 run_time:70 working_set_size:80

Scheduler CPU 0 queue: ['0']
Scheduler CPU 1 queue: ['1']
Scheduler CPU 2 queue: ['2']
Scheduler CPU 3 queue: []

   0   0 [  9] cache[   ]     1 [ 69] cache[   ]     2 [ 69] cache[   ]     - [   ] cache[   ]     
   1   0 [  8] cache[   ]     1 [ 68] cache[   ]     2 [ 68] cache[   ]     - [   ] cache[   ]     
   2   0 [  7] cache[   ]     1 [ 67] cache[   ]     2 [ 67] cache[   ]     - [   ] cache[   ]     
   3   0 [  6] cache[   ]     1 [ 66] cache[   ]     2 [ 66] cache[   ]     - [   ] cache[   ]     
   4   0 [  5] cache[   ]     1 [ 65] cache[   ]     2 [ 65] cache[   ]     - [   ] cache[   ]     
   5   0 [  4] cache[   ]     1 [ 64] cache[   ]     2 [ 64] cache[   ]     - [   ] cache[   ]     
   6   0 [  3] cache[   ]     1 [ 63] cache[   ]     2 [ 63] cache[   ]     - [   ] cache[   ]     
   7   0 [  2] cache[   ]     1 [ 62] cache[   ]     2 [ 62] cache[   ]     - [   ] cache[   ]     
   8   0 [  1] cache[   ]     1 [ 61] cache[   ]     2 [ 61] cache[   ]     - [   ] cache[   ]     
   9   0 [  0] cache[w  ]     1 [ 60] cache[   ]     2 [ 60] cache[  w]     - [   ] cache[   ]     
---------------------------------------------------------------------------------------------------
  10   - [   ] cache[w  ]     1 [ 59] cache[   ]     2 [ 58] cache[  w]     - [   ] cache[   ]     
  11   - [   ] cache[w  ]     1 [ 58] cache[   ]     2 [ 56] cache[  w]     - [   ] cache[   ]     
  12   - [   ] cache[w  ]     1 [ 57] cache[   ]     2 [ 54] cache[  w]     - [   ] cache[   ]     
  13   - [   ] cache[w  ]     1 [ 56] cache[   ]     2 [ 52] cache[  w]     - [   ] cache[   ]     
  14   - [   ] cache[w  ]     1 [ 55] cache[   ]     2 [ 50] cache[  w]     - [   ] cache[   ]     
  15   - [   ] cache[w  ]     1 [ 54] cache[   ]     2 [ 48] cache[  w]     - [   ] cache[   ]     
  16   - [   ] cache[w  ]     1 [ 53] cache[   ]     2 [ 46] cache[  w]     - [   ] cache[   ]     
  17   - [   ] cache[w  ]     1 [ 52] cache[   ]     2 [ 44] cache[  w]     - [   ] cache[   ]     
  18   - [   ] cache[w  ]     1 [ 51] cache[   ]     2 [ 42] cache[  w]     - [   ] cache[   ]     
  19   - [   ] cache[w  ]     1 [ 50] cache[   ]     2 [ 40] cache[  w]     - [   ] cache[   ]     
---------------------------------------------------------------------------------------------------
  20   - [   ] cache[w  ]     1 [ 49] cache[   ]     2 [ 38] cache[  w]     - [   ] cache[   ]     
  21   - [   ] cache[w  ]     1 [ 48] cache[   ]     2 [ 36] cache[  w]     - [   ] cache[   ]     
  22   - [   ] cache[w  ]     1 [ 47] cache[   ]     2 [ 34] cache[  w]     - [   ] cache[   ]     
  23   - [   ] cache[w  ]     1 [ 46] cache[   ]     2 [ 32] cache[  w]     - [   ] cache[   ]     
  24   - [   ] cache[w  ]     1 [ 45] cache[   ]     2 [ 30] cache[  w]     - [   ] cache[   ]     
  25   - [   ] cache[w  ]     1 [ 44] cache[   ]     2 [ 28] cache[  w]     - [   ] cache[   ]     
  26   - [   ] cache[w  ]     1 [ 43] cache[   ]     2 [ 26] cache[  w]     - [   ] cache[   ]     
  27   - [   ] cache[w  ]     1 [ 42] cache[   ]     2 [ 24] cache[  w]     - [   ] cache[   ]     
  28   - [   ] cache[w  ]     1 [ 41] cache[   ]     2 [ 22] cache[  w]     - [   ] cache[   ]     
  29   - [   ] cache[w  ]     1 [ 40] cache[   ]     2 [ 20] cache[  w]     - [   ] cache[   ]     
---------------------------------------------------------------------------------------------------
  30   - [   ] cache[w  ]     - [   ] cache[   ]     2 [ 18] cache[  w]     1 [ 39] cache[   ]     
  31   - [   ] cache[w  ]     - [   ] cache[   ]     2 [ 16] cache[  w]     1 [ 38] cache[   ]     
  32   - [   ] cache[w  ]     - [   ] cache[   ]     2 [ 14] cache[  w]     1 [ 37] cache[   ]     
  33   - [   ] cache[w  ]     - [   ] cache[   ]     2 [ 12] cache[  w]     1 [ 36] cache[   ]     
  34   - [   ] cache[w  ]     - [   ] cache[   ]     2 [ 10] cache[  w]     1 [ 35] cache[   ]     
  35   - [   ] cache[w  ]     - [   ] cache[   ]     2 [  8] cache[  w]     1 [ 34] cache[   ]     
  36   - [   ] cache[w  ]     - [   ] cache[   ]     2 [  6] cache[  w]     1 [ 33] cache[   ]     
  37   - [   ] cache[w  ]     - [   ] cache[   ]     2 [  4] cache[  w]     1 [ 32] cache[   ]     
  38   - [   ] cache[w  ]     - [   ] cache[   ]     2 [  2] cache[  w]     1 [ 31] cache[   ]     
  39   - [   ] cache[w  ]     - [   ] cache[   ]     2 [  0] cache[  w]     1 [ 30] cache[   ]     
---------------------------------------------------------------------------------------------------
  40   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 29] cache[   ]     
  41   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 28] cache[   ]     
  42   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 27] cache[   ]     
  43   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 26] cache[   ]     
  44   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 25] cache[   ]     
  45   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 24] cache[   ]     
  46   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 23] cache[   ]     
  47   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 22] cache[   ]     
  48   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 21] cache[   ]     
  49   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 20] cache[   ]     
---------------------------------------------------------------------------------------------------
  50   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 19] cache[   ]     
  51   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 18] cache[   ]     
  52   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 17] cache[   ]     
  53   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 16] cache[   ]     
  54   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 15] cache[   ]     
  55   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 14] cache[   ]     
  56   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 13] cache[   ]     
  57   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 12] cache[   ]     
  58   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 11] cache[   ]     
  59   - [   ] cache[w  ]     - [   ] cache[   ]     - [   ] cache[  w]     1 [ 10] cache[   ]     
---------------------------------------------------------------------------------------------------
  60   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  9] cache[  w]     - [   ] cache[   ]     
  61   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  8] cache[  w]     - [   ] cache[   ]     
  62   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  7] cache[  w]     - [   ] cache[   ]     
  63   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  6] cache[  w]     - [   ] cache[   ]     
  64   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  5] cache[  w]     - [   ] cache[   ]     
  65   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  4] cache[  w]     - [   ] cache[   ]     
  66   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  3] cache[  w]     - [   ] cache[   ]     
  67   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  2] cache[  w]     - [   ] cache[   ]     
  68   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  1] cache[  w]     - [   ] cache[   ]     
  69   - [   ] cache[w  ]     - [   ] cache[   ]     1 [  0] cache[   ]     - [   ] cache[   ]     

4 核场景下，3 个作业分别分配到 CPU0、CPU1、CPU2，CPU3 初始为空。Job0、Job2 工作集小于缓存 100，可以完成缓存预热；Job1 工作集 140 大于缓存，无法预热。在 t=30 的窃取检查点，CPU0 空闲，会从 CPU1 的队列窃取 Job1，Job1 发生跨 CPU 迁移；迁移后 Job1 之前的缓存预热全部失效，需要重新在新 CPU 上运行。总完成时间为 69，相比 2 核版本更快。

- Reasoning / 理由：
实验组1：2核
peek_interval=30，每 30 个时间单位检查一次窃取。在 t=30 检查时，CPU0 和 CPU1 都还有作业在运行，两个 CPU 都不是空闲状态，不会触发窃取。job0、job2 的工作集小于 cache_size=100，满足预热条件，能够形成缓存命中；job1 的工作集 140 超过缓存容量，缓存放不下全部数据，无法完成预热。

实验组2：4核
peek_interval=30，t=30 时刻 CPU0 已经跑完 Job0 进入空闲状态，满足窃取条件，空闲 CPU 会去其他有任务的队列窃取作业。Job1 被窃取后换到新 CPU 执行，原来 CPU1 的缓存数据无法复用。Job0、Job2 工作集小于缓存容量，能够正常预热；Job1 工作集超出缓存上限，无论在哪个 CPU 上运行都无法完成预热。4 核并行资源更多，理论总周转时间更短，但任务窃取带来了作业迁移、缓存失效的代价。

- Verified result / 验证结果：

- Analysis / 分析：