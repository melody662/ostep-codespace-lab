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

- Analysis / 分析：

## Q2


- Prediction / 预测：
执行命令：


- Reasoning / 理由：

- Verified result / 验证结果：

- Analysis / 分析：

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