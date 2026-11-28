# OSTEP Lottery Scheduling Homework Answers
## Q1
- Prediction / 预测：
执行命令：执行命令：python3 lottery.py -j 2 -s 0
ARG jlist 
ARG jobs 2
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 0

Here is the job list, with the run time of each job: 
  Job 0 ( length = 8, tickets = 75 )
  Job 1 ( length = 4, tickets = 25 )


Here is the set of random numbers you will need (at most):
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
参数：jlist=，jobs=2，maxlen=10，maxticket=100，quantum=1，seed=0
任务：Job 0（length = 8, tickets = 75），Job 1（length = 4, tickets = 25），初始总彩票 100
随机数：511275, 404934, 783799, 303313, 476597, 583382, 908113, 504687, 281838, 755804, 618369, 250506

逐轮推演：
1. R=511275，511275 % 100 = 75。75落在Job1区间，运行Job1；Job1剩余时间=3
2. R=404934，404934 % 100 = 34。34落在Job0区间，运行Job0；Job0剩余时间=7
3. R=783799，783799 % 100 = 99。99落在Job1区间，运行Job1；Job1剩余时间=2
4. R=303313，303313 % 100 = 13。13落在Job0区间，运行Job0；Job0剩余时间=6
5. R=476597，476597 % 100 = 97。97落在Job1区间，运行Job1；Job1剩余时间=1
6. R=583382，583382 % 100 = 82。82落在Job1区间，运行Job1；Job1剩余时间=0，Job1结束，总彩票更新为75
7. R=908113，908113 % 75 = 13。13落在Job0区间，运行Job0；Job0剩余时间=5
8. R=504687，504687 % 75 = 12。12落在Job0区间，运行Job0；Job0剩余时间=4
9. R=281838，281838 % 75 = 63。63落在Job0区间，运行Job0；Job0剩余时间=3
10. R=755804，755804 % 75 = 29。29落在Job0区间，运行Job0；Job0剩余时间=2
11. R=618369，618369 % 75 = 69。69落在Job0区间，运行Job0；Job0剩余时间=1
12. R=250506，250506 % 75 = 6。6落在Job0区间，运行Job0；Job0剩余时间=0，Job0结束
调度顺序：1,0,1,0,1,1,0,0,0,0,0,0；Job1在时间6完成，Job0在时间12完成
- Reasoning / 理由：彩票调度采用随机抽签的方式选择下一个运行的作业。每一轮先计算中奖彩票编号 = 随机数 % 当前系统总彩票数。Job0占据0~74号彩票区间，Job1占据75~99号彩票区间。找到中奖票所属作业后，该作业运行一个时间片，剩余运行时长减去quantum。当一个作业执行完毕，它的彩票会从系统总彩票中扣除，不再参与后续抽签。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：彩票调度是概率调度，作业分配的彩票数量决定它被选中的概率，只具备概率公平性，不保证绝对公平。Job0彩票数量更多，获得CPU的概率更高；Job1完成之后，系统仅剩下Job0，后续所有抽签都会选中Job0直到它执行结束。通过修改各个作业的彩票数量，可以自定义不同作业的调度权重。

