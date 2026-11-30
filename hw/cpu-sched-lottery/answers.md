# OSTEP Lottery Scheduling Homework Answers

## Q1
Compute the solutions for simulations with 3 jobs and random seeds of 1, 2, and 3.

- Prediction / 预测：
种子 1、2、3 会生成三组互不相同的随机抽签序列，3 个作业的调度顺序、完成时间都会不一样。彩票调度属于概率调度，只有随机种子完全一致，调度轨迹才能够复现。

seed=1
执行命令：python3 lottery.py -j 3 -s 1 
ARG jlist 
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 1

Here is the job list, with the run time of each job: 
  Job 0 ( length = 1, tickets = 84 )
  Job 1 ( length = 7, tickets = 25 )
  Job 2 ( length = 4, tickets = 44 )


Here is the set of random numbers you will need (at most):
Random 651593
Random 788724
Random 93859
Random 28347
Random 835765
Random 432767
Random 762280
Random 2106
Random 445387
Random 721540
Random 228762
Random 945271

总彩票数 = 84 + 25 + 44 = 153。每次抽签，Job0 中奖概率最高（84/153），Job2 次之（44/153），Job1 最低（25/153）。结合给出的随机数序列抽签，调度顺序大概率优先抽到 Job0；Job0 只需要 1 个 CPU 时间片，会最先完成；之后在 Job1 和 Job2 之间抽签，Job2 拿到 CPU 的机会比 Job1 更多，最终 Job2 先完成、Job1 最后完成。

seed=2
执行命令：python3 lottery.py -j 3 -s 2 
ARG jlist 
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 2

Here is the job list, with the run time of each job: 
  Job 0 ( length = 9, tickets = 94 )
  Job 1 ( length = 8, tickets = 73 )
  Job 2 ( length = 6, tickets = 30 )


Here is the set of random numbers you will need (at most):
Random 605944
Random 606802
Random 581204
Random 158383
Random 430670
Random 393532
Random 723012
Random 994820
Random 949396
Random 544177
Random 444854
Random 268241
Random 35924
Random 27444
Random 464894
Random 318465
Random 380015
Random 891790
Random 525753
Random 560510
Random 236123
Random 23858
Random 325143

总彩票数 = 94 + 73 + 30 = 197。每次抽签，Job0 中奖概率最高（94/197），Job1 次之（73/197），Job2 最低（30/197）。结合给出的随机数序列抽签，Job0 被抽到的机会最多，Job0 需要 9 个时间片、Job1 需要 8 个时间片、Job2 需要 6 个时间片。预测完成顺序大概率是 Job2 最先完成，之后 Job1 完成，最后 Job0 完成；抽签的随机波动有可能改变这个顺序。

seed=3
执行命令：python3 lottery.py -j 3 -s 3 
ARG jlist 
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 3

Here is the job list, with the run time of each job: 
  Job 0 ( length = 2, tickets = 54 )
  Job 1 ( length = 3, tickets = 60 )
  Job 2 ( length = 6, tickets = 6 )


Here is the set of random numbers you will need (at most):
Random 13168
Random 837469
Random 259354
Random 234331
Random 995645
Random 470263
Random 836462
Random 476353
Random 639068
Random 150616
Random 634861

总彩票数 = 54 + 60 + 6 = 120。Job1 中奖概率最高（60/120），Job0 次之（54/120），Job2 中奖概率最低（6/120）。Job0 只需要 2 个 CPU 时间片，Job1 需要 3 个时间片，Job2 需要 6 个时间片。预测大概率 Job0 最先完成，随后 Job1 完成，Job2 因为彩票极少，很难抽到，最后完成；但抽签的随机波动有可能改变这个顺序。

- Reasoning / 理由：
seed=1
彩票调度每次抽签，把随机数对总彩票数取模，落在哪个作业的彩票区间，哪个作业获得 CPU。
总彩票：153
Job0：彩票区间 0 ~ 83
Job2：彩票区间 84 ~ 127
Job1：彩票区间 128 ~ 152
Job0 只需要运行 1 个时间片，只要抽中一次就直接结束；Job2 需要 4 个时间片，Job1 需要 7 个时间片。随机数依次用来逐轮抽签，抽签结果决定调度顺序。

seed=2
彩票调度将随机数对当前总彩票数取模，落在哪个作业的彩票区间，该作业获得 CPU 运行一个时间片。
初始彩票区间划分：
Job0：0 ~ 93（94 张）
Job1：94 ~ 166（73 张）
Job2：167 ~ 196（30 张）
每个作业每被抽中一次，剩余运行时间减 1；作业一旦运行完毕，它的彩票会被移除，剩余作业的总彩票数、中奖区间同步更新，后续抽签概率随之改变。

seed=3
彩票调度将随机数对当前总彩票数取模，落在哪个作业的彩票区间，该作业获得 CPU 运行一个时间片。
初始彩票区间划分：
Job0：0 ~ 53（54 张）
Job1：54 ~ 113（60 张）
Job2：114 ~ 119（6 张）
作业每被抽中一次，剩余运行时间减 1；作业一旦运行完毕，它的彩票会被移除，剩余作业的总彩票数、中奖区间同步更新，后续抽签概率随之改变。

- Verified result / 验证结果：
seed=1
实际调度顺序：第 1 轮运行 Job2，第 2 轮运行 Job0，Job0 在时间 2 完成；后续在 Job1、Job2 之间抽签，Job2 在时间 6 完成；最后只剩 Job1 持续运行，Job1 在时间 12 完成。 整体完成顺序：Job0 → Job2 → Job1，和我们之前的预测一致。抽签过程中，当作业完成后，总彩票数会动态减少，剩余作业的中奖概率随之变化。

seed=2
实际调度完成顺序为 Job0 → Job1 → Job2，和之前的预测不一致。虽然 Job2 需要的 CPU 时间最短，但因为抽签的随机波动，Job0 彩票数量最多，被频繁抽中，最先在时间 14 完成；Job1 随后在时间 22 完成，最后 Job2 在时间 23 完成。当 Job0 结束后，它的彩票被移除，剩余作业的总彩票数发生变化，后续抽签概率随之更新。

seed=3
 实际调度完成顺序为 Job1 → Job0 → Job2，和之前的预测不完全一致。Job1 彩票数量最多，被连续抽中，最先在时间 4 完成；随后 Job0 在时间 5 完成；Job2 彩票数量很少，在最后才被抽到，于时间 11 完成。Job1 结束后它的彩票被移除，剩余作业的总彩票数发生变化，后续抽签概率随之更新。

- Analysis / 分析：
seed=1
彩票调度的彩票集合是动态的，一旦某个作业运行完成，它的彩票就会被移除，剩余作业的中奖概率会重新计算。本次仿真中 Job0 彩票数量最多但仅需要 1 个时间片，较早完成；Job2 彩票数量多于 Job1，因此在两者共存阶段更容易被抽中，优先于 Job1 结束。彩票调度只保证长期统计比例公平，单轮抽签结果存在随机性，不会严格按照彩票比例依次分配 CPU 时间；随机种子固定时，抽签序列、调度轨迹、各作业完成时间可以完全复现。

seed=2
彩票调度仅保证长期统计层面的比例公平，单次仿真存在明显随机波动，作业所需 CPU 时长不能单独决定完成先后。Job0 拥有最多彩票，获得 CPU 的机会更高，即使它需要的运行时间最长，依然可以优先完成。当一个作业运行结束，其彩票会被回收，剩余作业的中奖概率会重新计算。固定随机种子可以复现整套抽签序列与调度轨迹，随机性会打破 “短任务优先” 的直觉预期。

seed=3
彩票调度是概率性调度，仅在长期统计上满足彩票比例对应的 CPU 份额，单次仿真存在随机波动。Job1 拥有最多彩票，获取 CPU 的机会更高，虽然 Job0 需要的 CPU 时间更少，Job1 依然优先完成。Job2 彩票占比极低，很难被抽中，只能等到其他作业全部结束后才会持续运行。固定随机种子可以复现整套抽签序列，抽签的随机性会改变预期的完成顺序。

总结：票调度只保证长期统计意义上的比例公平，单次仿真存在明显随机波动，彩票占比只是获得CPU的期望概率，不能决定作业完成先后。随机种子是复现仿真轨迹的关键，不同种子下，即使作业参数不变，最终完成顺序也可能不同。当作业运行结束，对应的彩票会被移除，剩余作业的抽签概率会重新计算。


## Q2
Now run with two specific jobs: each of length 10, but one (job 0) with 1 ticket and the other (job 1) with 100 (e.g., -l 10:1,10:100). What happens when the number of tickets is so imbalanced? Will job 0 ever run before job 1 completes? How often? In general, what does such a ticket imbalance do to the behavior of lottery scheduling?

- Prediction / 预测：
执行命令：python3 lottery.py -l 10:1,10:100 
ARG jlist 10:1,10:100
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 0

Here is the job list, with the run time of each job: 
  Job 0 ( length = 10, tickets = 1 )
  Job 1 ( length = 10, tickets = 100 )


Here is the set of random numbers you will need (at most):
Random 844422
Random 757955
Random 420572
Random 258917
Random 511275
Random 404934
Random 783799
Random 303313
Random 476597
Random 583382
Random 908113
Random 504687
Random 281838
Random 755804
Random 618369
Random 250506
Random 909747
Random 982786
Random 810218
Random 902166

总彩票一共 101 张，Job1 拥有 100 张彩票，被抽中的概率远高于仅有 1 张彩票的 Job0。Job0 存在很小概率在 Job1 完成之前抢到 CPU 运行一个时间片，但概率很低。大概率会出现 Job1 连续被选中、先跑完 10 个时间片的情况；彩票严重失衡时，彩票数量多的作业会占据绝大多数 CPU 时间。

- Reasoning / 理由：彩票调度每次抽签，在当前所有存活作业的彩票池中随机选一张彩票。Job0 中奖概率为 1/101 ≈ 0.99%，Job1 中奖概率为 100/101 ≈ 99.01%。Job0 的中奖概率大于 0，所以理论上存在机会在 Job1 跑完之前获得调度；但概率极低。Job1 需要累计拿到 10 个时间片才能完成，在这 10 轮抽签过程中，每一轮都只有约 0.99% 的概率选中 Job0。如果一直没有抽到 Job0，Job1 会连续拿到时间片优先结束。

- Verified result / 验证结果：本次仿真和预测趋势一致。在 Job1 完成之前，始终没有抽到 Job0，Job1 连续获得 10 个时间片，在时间 10 率先完成；Job0 直到 Job1 结束之后，才开始独占 CPU 运行。Job0 在 Job1 运行阶段有理论上被选中的可能性，但本次随机序列没有触发该情况，体现了低概率事件不一定会在单次仿真里发生。

- Analysis / 分析：彩票调度是统计意义上的比例公平，长期 CPU 份额期望等于彩票占比，但单次仿真存在随机波动。当彩票数量严重失衡时，持有大量彩票的作业更容易持续抢占 CPU；彩票极少的作业不会被饿死，但在本次抽签序列下得不到调度机会。彩票调度不保证最小 CPU 份额，彩票比值决定了资源分配的期望，彩票差距越大，小彩票作业的响应延迟可能越高。

## Q3


- Prediction / 预测：
执行命令：


- Reasoning / 理由：

- Verified result / 验证结果：

- Analysis / 分析：

## Q4


- Prediction / 预测：
执行命令：


- Reasoning / 理由：

- Verified result / 验证结果：

- Analysis / 分析：

## Q5


- Prediction / 预测：
执行命令：


- Reasoning / 理由：

- Verified result / 验证结果：

- Analysis / 分析：