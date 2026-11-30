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
When running with two jobs of length 100 and equal ticket allocations of 100 (-l 100:100,100:100), how unfair is the scheduler? Run with some different random seeds to determine the (probabilistic) answer; let unfairness be determined by how much earlier one job finishes than the other. 

- Prediction / 预测：
seed=1
执行命令：python3 lottery.py -l 100:100,100:100 -s 1
ARG jlist 100:100,100:100
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 1

Here is the job list, with the run time of each job: 
  Job 0 ( length = 100, tickets = 100 )
  Job 1 ( length = 100, tickets = 100 )


Here is the set of random numbers you will need (at most):
Random 134364
Random 847434
Random 763775
Random 255069
Random 495435
Random 449491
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
Random 901428
Random 30590
Random 25445
Random 541413
Random 939150
Random 381204
Random 216599
Random 422116
Random 29040
Random 221691
Random 437888
Random 495812
Random 233084
Random 230866
Random 218781
Random 459603
Random 289781
Random 21489
Random 837578
Random 556454
Random 642295
Random 185906
Random 992544
Random 859947
Random 120890
Random 332695
Random 721485
Random 711192
Random 936441
Random 422107
Random 830036
Random 670306
Random 303368
Random 587581
Random 882479
Random 846198
Random 505284
Random 589002
Random 34525
Random 242740
Random 797405
Random 414314
Random 173007
Random 548799
Random 703041
Random 674486
Random 374703
Random 438962
Random 508426
Random 778443
Random 520938
Random 393255
Random 489694
Random 29574
Random 43487
Random 703382
Random 983188
Random 593184
Random 393600
Random 170349
Random 502239
Random 982077
Random 770523
Random 539617
Random 860290
Random 232176
Random 513772
Random 952468
Random 577795
Random 459132
Random 269279
Random 547996
Random 957117
Random 5709
Random 783656
Random 820486
Random 886180
Random 740504
Random 809140
Random 518678
Random 561358
Random 426091
Random 56123
Random 870011
Random 569999
Random 199839
Random 504720
Random 484925
Random 356790
Random 346078
Random 538479
Random 623490
Random 612453
Random 458147
Random 27975
Random 229605
Random 177211
Random 584461
Random 861009
Random 798439
Random 797098
Random 816438
Random 255294
Random 841745
Random 673114
Random 83234
Random 16690
Random 14559
Random 755587
Random 249559
Random 109488
Random 624802
Random 344423
Random 69515
Random 159625
Random 527380
Random 168145
Random 272914
Random 711590
Random 454702
Random 322002
Random 473771
Random 23634
Random 386557
Random 420919
Random 188039
Random 108761
Random 899819
Random 510116
Random 209091
Random 605649
Random 817040
Random 20818
Random 17864
Random 146461
Random 718836
Random 160227
Random 704606
Random 678176
Random 544702
Random 220599
Random 975595
Random 797811
Random 516600
Random 223196
Random 648507
Random 394898
Random 575846
Random 321246
Random 630948
Random 58785
Random 298606
Random 967904
Random 875535
Random 306386
Random 858515
Random 310363
Random 939289
Random 743842
Random 416172
Random 252358
Random 8480
Random 878718
Random 37916
Random 819414
Random 962202
Random 570281
Random 171517
Random 867781
Random 973776
Random 704023
Random 508874
Random 377969
Random 346931
Random 205761
Random 674153
Random 432950
Random 194118
Random 104424
Random 665958
Random 296072
Random 499800

Job0 和 Job1 需要的运行长度都是 100，分配的彩票数量都是 100 张。彩票调度依靠随机抽奖选择下一个运行的任务，两个任务每一轮抽到 CPU 的概率相同。虽然长期统计上是公平的，但随机序列会带来偏差，本次运行两个任务的完成时间大概率不会完全一样，不公平度 U 会接近 1。

seed=2
执行命令：python3 lottery.py -l 100:100,100:100 -s 2
ARG jlist 100:100,100:100
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 2

Here is the job list, with the run time of each job: 
  Job 0 ( length = 100, tickets = 100 )
  Job 1 ( length = 100, tickets = 100 )


Here is the set of random numbers you will need (at most):
Random 956035
Random 947828
Random 56551
Random 84872
Random 835499
Random 735970
Random 669731
Random 308136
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
Random 136697
Random 510224
Random 998684
Random 674480
Random 181843
Random 893572
Random 796760
Random 734402
Random 906594
Random 762886
Random 789748
Random 353787
Random 980977
Random 961901
Random 161184
Random 754004
Random 715151
Random 461407
Random 530356
Random 490014
Random 924832
Random 500841
Random 831525
Random 353924
Random 882851
Random 899701
Random 461012
Random 567705
Random 920331
Random 723773
Random 486609
Random 221811
Random 324667
Random 699572
Random 166069
Random 907941
Random 268137
Random 911378
Random 309563
Random 957362
Random 706206
Random 504249
Random 517748
Random 651415
Random 587945
Random 311844
Random 207818
Random 511892
Random 934155
Random 623265
Random 75375
Random 820400
Random 725950
Random 907654
Random 191402
Random 744783
Random 58758
Random 652910
Random 273100
Random 226616
Random 875492
Random 106266
Random 522363
Random 853943
Random 244832
Random 210479
Random 880582
Random 422918
Random 716961
Random 31873
Random 362357
Random 171881
Random 672766
Random 82903
Random 954563
Random 25344
Random 729424
Random 21144
Random 255690
Random 813355
Random 157118
Random 183738
Random 691496
Random 385566
Random 43161
Random 990002
Random 151420
Random 36269
Random 344201
Random 615240
Random 742460
Random 113115
Random 337214
Random 30810
Random 448653
Random 765970
Random 739947
Random 902021
Random 755662
Random 862446
Random 705345
Random 472779
Random 225527
Random 660829
Random 316306
Random 102049
Random 447822
Random 874763
Random 127536
Random 584956
Random 392952
Random 514803
Random 143829
Random 959732
Random 259096
Random 606078
Random 419755
Random 18033
Random 557950
Random 140569
Random 56781
Random 33556
Random 161165
Random 95872
Random 635076
Random 508259
Random 983467
Random 934131
Random 994526
Random 232474
Random 444697
Random 250781
Random 591237
Random 624164
Random 800208
Random 709499
Random 256609
Random 423017
Random 526190
Random 4824
Random 35499
Random 408726
Random 111175
Random 723770
Random 240865
Random 99773
Random 181760
Random 231525
Random 217353
Random 520736
Random 464403
Random 309726
Random 641759
Random 212449
Random 906563
Random 963117
Random 728931
Random 433734
Random 511501
Random 581076
Random 51234
Random 418016
Random 525065
Random 181225
Random 93786
Random 802656
Random 366184
Random 519210
Random 921451

本次 seed=2，Job0、Job1 票数均为 100、需要运行时间都是 100，彩票调度单次运行两个任务完成时间会比较接近，二者完成时间差距很小，不公平度接近 1；但因为随机抽奖的随机性，不会完全同时结束，会有一个任务先完成，另一个任务在后完成。

seed=3
执行命令：python3 lottery.py -l 100:100,100:100 -s 3
ARG jlist 100:100,100:100
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 1
ARG seed 3

Here is the job list, with the run time of each job: 
  Job 0 ( length = 100, tickets = 100 )
  Job 1 ( length = 100, tickets = 100 )


Here is the set of random numbers you will need (at most):
Random 237964
Random 544229
Random 369955
Random 603920
Random 625720
Random 65528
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
Random 868046
Random 523181
Random 741252
Random 671412
Random 64031
Random 758231
Random 591100
Random 301267
Random 31011
Random 865528
Random 472749
Random 718824
Random 878813
Random 714130
Random 921099
Random 394963
Random 800909
Random 444621
Random 935587
Random 878867
Random 97454
Random 135968
Random 216987
Random 965481
Random 436162
Random 626648
Random 301026
Random 507243
Random 385866
Random 350910
Random 585074
Random 584252
Random 904202
Random 681982
Random 928946
Random 856401
Random 990990
Random 671274
Random 163099
Random 860638
Random 964633
Random 904696
Random 569108
Random 713817
Random 211125
Random 831608
Random 573532
Random 284957
Random 63460
Random 853943
Random 989807
Random 88518
Random 800596
Random 410462
Random 150765
Random 293891
Random 768792
Random 872767
Random 44190
Random 614533
Random 44940
Random 718441
Random 330954
Random 880906
Random 980636
Random 505420
Random 998509
Random 309670
Random 76970
Random 599763
Random 31377
Random 197385
Random 407936
Random 610467
Random 156199
Random 42435
Random 867779
Random 313830
Random 958660
Random 896660
Random 377789
Random 460410
Random 520073
Random 643889
Random 595650
Random 559261
Random 620126
Random 940622
Random 507027
Random 431191
Random 720311
Random 237635
Random 301087
Random 977798
Random 521127
Random 548431
Random 11457
Random 415210
Random 579965
Random 20052
Random 615798
Random 632181
Random 60080
Random 627341
Random 466250
Random 679282
Random 352577
Random 706950
Random 738035
Random 22182
Random 60576
Random 676020
Random 963306
Random 251122
Random 456312
Random 592672
Random 320025
Random 363955
Random 312670
Random 369154
Random 595622
Random 300404
Random 377160
Random 772274
Random 26921
Random 569258
Random 735173
Random 310017
Random 222538
Random 803808
Random 238695
Random 187394
Random 435234
Random 698067
Random 101841
Random 321966
Random 333753
Random 833539
Random 438431
Random 855536
Random 169284
Random 336710
Random 650233
Random 884899
Random 451102
Random 225028
Random 120919
Random 529628
Random 190803
Random 806778
Random 838477
Random 183586
Random 278592
Random 807227
Random 641937
Random 806258
Random 345283
Random 129689
Random 291943
Random 793862
Random 271174
Random 346354
Random 416906
Random 419771
Random 409522
Random 920613
Random 155998
Random 4661
Random 943268
Random 879979
Random 986914
Random 434352
Random 950162
Random 927378
Random 222090
Random 745523
Random 836699
Random 662987
Random 519015
Random 289042
Random 341069
Random 227466
Random 68067

Job0 和 Job1 彩票数量、所需运行时间完全相同，二者完成时间会比较接近，不公平度接近 1，但因为彩票调度是随机抽奖机制，存在随机波动，两个作业不会严格同时结束，其中一个会略早完成。

- Reasoning / 理由：
seed=1
总彩票数量 = 100 + 100 = 200，Job0、Job1 各自占 100 张彩票，每一次抽奖，两个任务被选中的概率都是 100/200 = 50%。
理想公平情况：两个任务同时完成，U=1；但随机数是无序的，有可能连续多次选中同一个任务，让它更快攒够 100 个 CPU 时间片、提前结束。
不公平度计算公式：U = 先完成任务的完成时间 ÷ 后完成任务的完成时间，U 距离 1 越远，本次调度越不公平。
本次 seed 固定为 1，会生成一套固定的随机数字序列，决定每一轮抽奖结果。

seed=2
1. 彩票调度的公平性是统计期望公平：Job0 和 Job1 拥有相同彩票数量（各 100 张，总彩票 200 张），每一轮抽奖，两个任务被选中运行的概率都是 50%，长期多次运行平均下来二者拿到的 CPU 时间相近。
2. 但每一组随机种子对应的随机序列是固定的，单次运行存在随机波动，不会严格均分 CPU 时间，所以两个任务完成时间会有小幅差别，不会严格同时结束。
3. 两个任务所需 CPU 长度一样，理论上期望完成时刻相同，所以预测不公平度贴近 1，偏差不大，不会出现一个任务早早跑完、另一个很久才跑完的明显不公平现象。

seed=3
1. Job0、Job1 都需要运行 100 个时间片，各持有 100 张彩票，总彩票数 200，理论上每次抽奖二者被选中的概率相等，期望上平分 CPU 时间，公平性很好。
2. 彩票调度是概率公平，不是严格时间片均分；固定随机种子会生成固定的抽奖序列，随机序列会带来一定偏差，因此完成时间会有小幅差距。
3. 当其中一个作业先运行完毕后，剩余全部彩票归剩下的作业，后续所有抽奖都会选中它，它会连续执行直到完成。

- Verified result / 验证结果：
seed=1
本次运行随机种子 seed=1，Job1 在 196 时间片完成，Job0 在 200 时间片完成。先完成时间 Tfirst=196，后完成时间 Tsecond=200，不公平度 U=196/200=0.98。本次结果和之前的预测是一致的，两个任务彩票数量、所需长度相同，不公平度非常接近 1，存在很小的差距，是随机抽奖带来的差异，没有出现某个任务大幅提前完成的极端情况。

seed=2
本次调度 Job1 在时间 190 完成，Job0 在时间 200 完成，不公平度 = 190/200 = 0.95。两个任务彩票数量、所需运行时长完全相同，完成时间差距很小，不公平度非常接近 1，实验结果和之前的预测一致。

seed=3
本次 seed=3 的彩票调度运行结果：Job0 在时间 196 完成，Job1 在时间 200 完成。不公平度 = 196/200 = 0.98。实验结果和之前的预测保持一致：两个作业彩票数、所需运行时长相同，完成时间比较接近，公平度很高；受随机抽奖序列影响，二者没有同时结束，Job0 优先完成。

- Analysis / 分析：
seed=1
从 - c 的轨迹可以看到，每一个时间片都会生成随机数抽奖，总票数 200，Job0 和 Job1 各占 100 张，二者单次中奖概率都是 50%。在本次随机序列里，Job1 抽到的次数稍微多一点，率先攒够 100 个 CPU 时间片，在 196 时刻完成；之后只剩下 Job0 继续运行，在 200 时刻完成。 不公平度 0.98 非常靠近 1，说明本次调度比较公平。这个差距不是调度器刻意偏向 Job1，只是这一组随机数字序列运气上略微偏向 Job1。彩票调度只保证统计意义上的期望公平，单次运行一定会存在这种小幅随机偏差。

seed=2
1. 两个作业拥有相同彩票数，彩票调度在统计期望上是公平的，本次随机序列下二者完成时刻比较接近，体现了彩票调度概率公平的特点。
2. 虽然期望上二者应该均分 CPU 时间，但随机抽奖存在波动，Job1 运气更好，更早拿到足够的 CPU 时间先结束，Job0 后完成，因此没有完全同时结束。
3. 当 Job1 运行结束后，系统中只剩下 Job0，全部彩票都归 Job0 所有，后续每一轮抽奖都会选中 Job0，它会连续占用 CPU 直到运行完毕。
4. 不公平度 0.95 贴近 1，说明本次 seed=2 场景下调度公平性较好，没有出现严重倾斜的情况。

seed=3
1. Job0 与 Job1 各持有 100 张彩票，总彩票 200 张，理论上每次调度被选中的概率均等，期望上均分 CPU 时间，因此公平性较好。
2. 彩票调度属于概率公平调度，不是严格均分时间片，固定随机种子带来的抽奖序列存在随机波动，所以 Job0 更早完成，出现了小幅的完成时间差。
3. Job0 在 196 时刻运行结束后，系统中只剩下 Job1，全部彩票都归 Job1 所有，后续每一轮抽奖都会选中 Job1，Job1 连续占用 CPU 直到 200 时刻运行完毕。
4. 不公平度 0.98 非常接近 1，说明本次调度的公平性很好，符合彩票调度在两个相同彩票、相同长度作业下的行为特征。

总结：
1. 理论预期：当两个作业彩票数量相等、需要运行的时间相同时，彩票调度期望上给两个作业分配均等的 CPU 时间，理想不公平度为 1（同时结束）。但彩票调度是概率型公平调度，不是严格均分，随机抽奖序列会带来天然波动，因此不会每次都同时结束。
2. 三组共性现象：三组实验不公平度都非常接近 1，整体公平性良好，符合彩票调度的设计目标；但不同随机种子下，抽奖序列不一样，谁先跑完、时间差大小都有区别，体现随机性。
3. 收尾阶段的共同行为：任意一个作业提前跑完之后，系统仅剩一个作业，全部彩票归该作业，后续每一次抽奖必然选中它，该作业会连续运行直到结束。
4. 实验结论：彩票调度实现的是统计意义上的公平，而非绝对公平。长期多次运行，两个作业获取的 CPU 资源比例会趋近于彩票占比；单次运行受随机数影响，会出现小幅偏差，种子不同，偏差表现不同。

## Q4
How does your answer to the previous question change as the quantum size (-q) gets larger?

- Prediction / 预测：
执行命令：python3 lottery.py -l 10:1,10:100 -q 5
ARG jlist 10:1,10:100
ARG jobs 3
ARG maxlen 10
ARG maxticket 100
ARG quantum 5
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

相比 Q2 中量子大小 q=1 的情况，当量子大小改为 5 之后，抽签的频率会下降。一旦 Job1 被抽中，就会连续运行 5 个时间单位才重新抽签。Job0 在 Job1 完成前抢到 CPU 的概率会比 q=1 时更低；在极端情况下，两次抽签就可以让 Job1 直接跑完，Job0 几乎没有机会在 Job1 结束前运行。更大的时间片会放大单次抽签带来的影响，彩票失衡带来的资源垄断效果会更明显。


- Reasoning / 理由：彩票调度的规则是选中一个作业后，连续运行一个 quantum 的时长，之后才进行下一次抽签。Q2 中 q=1，每 1 个时间单位就重新抽签，拥有很多次机会去抽到 Job0；本题 q=5，一次抽签可以连续运行 5 个时间单位，抽签次数变少。Job1 拥有 100/101 的高概率被抽中，Job1 只需要两次成功抽签就能跑完 10 单位 CPU。更少的抽签轮次，意味着 Job0 能够被选中的机会窗口变少，所以它在 Job1 运行期间获得调度的可能性进一步下降。

- Verified result / 验证结果：仿真结果和预测一致。本次一共只进行两次抽签就完成了 Job1，Job1 每次被选中后连续运行 5 个时间单位，累计 10 个时间单位完成。在 Job1 运行的整个阶段，没有抽到 Job0，Job0 依旧要等到 Job1 全部执行完毕之后才开始运行。对比 q=1 的场景，抽签次数明显减少，Job0 能够抢占 CPU 的机会窗口变少。

- Analysis / 分析：量子大小决定彩票调度多久触发一次抽签。量子变大，抽签频次降低，单次抽签的影响被放大。在彩票数量悬殊的场景下，高彩票作业一旦被选中，就会长时间占用 CPU，低彩票作业获得调度的机会进一步减少。彩票调度的概率公平特性在量子较大时会被削弱，调度结果更容易出现资源垄断，低彩票作业的响应延迟会比小量子的情况更差。

## Q5


- Prediction / 预测：
执行命令：


- Reasoning / 理由：

- Verified result / 验证结果：

- Analysis / 分析：