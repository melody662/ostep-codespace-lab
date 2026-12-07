# OSTEP Vm-beyondphys-policy Homework Answers


## 1
问题：Generate random addresses with the following arguments: -s 0 -n 10, -s 1 -n 10, and -s 2 -n 10. Change the policy from FIFO, to LRU, to OPT. Compute whether each access in said address traces are hits or misses.

- Prediction / 预测：
缓存大小为 3。下面表格汇总三组随机种子、三种页面替换策略下，每一次访问是命中（H）还是缺失（M），以及命中总数 / 缺失总数：

种子	页访问序列	策略	逐次命中 / 缺失	命中 / 缺失
0	8,7,4,2,5,4,7,3,4,5	FIFO	M M M M M H M M M M	1 / 9
0	8,7,4,2,5,4,7,3,4,5	LRU	M M M M M H M M H M	2 / 8
0	8,7,4,2,5,4,7,3,4,5	OPT	M M M M M H H M H H	4 / 6
1	1,8,7,2,4,4,6,7,0,0	FIFO	M M M M M H M M M H	2 / 8
1	1,8,7,2,4,4,6,7,0,0	LRU	M M M M M H M M M H	2 / 8
1	1,8,7,2,4,4,6,7,0,0	OPT	M M M M M H M H M H	3 / 7
2	9,9,0,0,8,7,6,3,6,6	FIFO	M H M H M M M M H H	4 / 6
2	9,9,0,0,8,7,6,3,6,6	LRU	M H M H M M M M H H	4 / 6
2	9,9,0,0,8,7,6,3,6,6	OPT	M H M H M M M M H H	4 / 6


- Reasoning / 理由：判断规则：访问的页面已经在缓存中则命中，否则缺失；缓存已满时按照对应策略淘汰页面。
FIFO：淘汰最早进入缓存的页面；命中不会改变页面进入顺序。
LRU：淘汰最久没有被访问的页面；命中时刷新该页面的最近访问时间。
OPT（最优替换）：淘汰未来最久才会被访问、或者之后不再访问的页面。

种子 0：FIFO 仅在第 6 次访问 4 命中；LRU 命中第 6、9 次的 4；OPT 可以预知未来，保留后续还要用到的页面，一共命中 4 次。
种子 1：FIFO、LRU 命中第 6 次的 4 和第 10 次的 0；OPT 可以保留页面 7，多出一次命中。
种子 2：访问存在大量重复，9、0、6 反复出现，三种策略都可以保留这些页面，命中情况一致。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 2
问题：For a cache of size 5, generate worst-case address reference streams for each of the following policies: FIFO, LRU, and MRU (worst-case reference streams cause the most misses possible). For the worst case reference streams, how much bigger of a cache is needed to improve performance dramatically and approach OPT?

- Prediction / 预测：FIFO：使用页面序列 0,1,2,3,4,5 循环访问。缓存大小为 5 时，预期每次访问都缺失；18 次访问结果为 0 次命中、18 次缺失，命中率 0.00%。
LRU：同样使用 0,1,2,3,4,5 循环。缓存大小为 5 时，预期持续缺失；18 次访问结果为 0 次命中、18 次缺失，命中率 0.00%。
MRU：使用序列 0,1,2,3,4,5,4,5,4,5,…。填满缓存后交替访问 4、5；缓存大小为 5 时，除初始装入外持续缺失，16 次访问结果为 0 次命中、16 次缺失，命中率 0.00%。
对于这几组最坏序列，缓存只需要增加 1 页，由 5 提升至 6 页，就可以容纳全部 6 个不同页面。FIFO、LRU 的 18 次访问理论上仅有 6 次强制缺失、12 次命中，命中率约 66.67%；MRU 的 16 次访问为 6 次缺失、10 次命中，命中率 62.5%，达到该序列下 OPT 的理论缺失下界。


- Reasoning / 理由：FIFO 与 LRU 的最坏访问序列构造思路：工作集页面数量比缓存容量多 1。页面集合为 {0,1,2,3,4,5}，共 6 页，缓存容量为 5。循环访问时，页面被依次换入；一轮结束再次访问旧页面时，FIFO 会淘汰最早进入缓存的页面，LRU 会淘汰最久未使用的页面，恰好造成想要访问的页面已经被移出缓存，形成持续全缺失。
MRU 策略淘汰最近刚被访问的页面。先访问 0,1,2,3,4 填满缓存；访问 5 发生缺失，MRU 淘汰最近使用的 4；接下来访问 4 发生缺失，MRU 又淘汰最近使用的 5。之后交替访问 4、5，每次都会把即将访问的页面淘汰，从而持续产生缺失。
当缓存容量扩大到 6，这 6 个页面可以全部驻留。对固定长度的访问序列，缺失次数等于不同页面数量（强制初始缺失），其余访问全部命中，此时结果已经贴近 OPT 的最优下界。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 3
问题：Generate a random trace (i.e., use python and write a script that outputs random addresses, which you can then feed into the simulator). How would you expect the different policies to perform on such a trace?

- Prediction / 预测：在完全随机生成的页面访问序列上，FIFO、LRU、MRU 的命中率通常比较接近，不会出现像精心构造的最坏序列那样一边倒的差距。OPT 依然是理论最优，命中率最高。

- Reasoning / 理由：随机访问意味着页面之间没有稳定的局部性，很难被替换策略利用：
LRU：依赖时间局部性，在随机访问下，“最近用过” 的信息几乎没有预测价值，淘汰效果一般。
FIFO：只看页面载入顺序，不关心访问时间，随机序列下表现通常和 LRU 相差不大。
MRU：淘汰最近访问的页面；随机访问时刚访问过的页面未必马上再用到，性能也不会明显优于其他策略。
OPT：拥有未来访问信息，总是选择未来最晚使用的页面淘汰，在任何访问序列上都能取得最低缺失次数，是性能上界。
如果随机序列中碰巧出现重复访问，LRU 会相对更有优势；如果随机分布均匀、没有局部性，三种策略的命中率会趋于接近。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 4
问题：Now generate a trace with some locality. How can you generate such a trace? How does LRU perform on it? How much better than RAND is LRU? How does CLOCK do? How about CLOCK with different numbers of clock bits?

- Prediction / 预测：
选用访问序列：1,1,1,2,2,2,3,3,3,1,1,1,2,2,2,4,4,4,1,1,1，缓存大小 C=4。
LRU：仅 4 个不同页面初次访问时产生缺页，合计 4 次缺失，其余 17 次命中，命中率 17/21 = 80.95%。
RAND：本序列的工作集 {1,2,3,4} 刚好可以全部放进大小为 4 的缓存，全程不会触发页面替换，结果同样为 4 次缺失、17 次命中，命中率 80.95%。
在该 trace 上，LRU 相比 RAND 没有优势，缺失次数、命中率完全一致。
CLOCK（-b 2）同样是 4 次缺失、17 次命中，命中率 80.95%。
由于本实验不会发生页面驱逐，理论上 CLOCK 使用 -b 1、-b 2、-b 3 都不会改变结果；但缺少 -b 1、-b 3 的实测输出，该推论有待运行验证。

- Reasoning / 理由：构造带局部性的访问轨迹：选取少量热点页面，每个页面连续重复多次，之后反复回到之前访问过的页面，按需引入新页面。示例模式：1^3, 2^3, 3^3, 1^3, 2^3, 4^3, 1^3，同时具备时间局部性与工作集局部性。
整条序列一共 21 次访问，一共 4 个不同页面。缓存初始为空，前 4 个不同页面第一次访问属于强制缺页；缓存容量刚好等于工作集大小，后续访问不会出现缓存满了再访问新页面的情况，不会触发替换。 LRU、RAND、CLOCK 的替换逻辑只有在缓存已满且发生缺页时才会生效。本场景没有替换动作，因此策略差异无法体现。CLOCK 的 -b 参数用来控制引用位的位数，只在需要淘汰页面时才会影响选择，在这条轨迹中不起作用。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 5
问题：Use a program like valgrind to instrument a real application and generate a virtual page reference stream. For example, running valgrind --tool=lackey --trace-mem=yes ls will output a nearly-complete reference trace of every instruction and data reference made by the program ls. To make this useful for the simulator above, you’ll have to first transform each virtual memory reference into a virtual page-number reference (done by masking off the offset and shifting the resulting bits downward). How big of a cache is needed for your application trace in order to satisfy a large fraction of requests? Plot a graph of its working set as the size of the cache increases.

- Prediction / 预测：地址转页号：以 4 KiB 页面为例，VPN = VADDR >> 12，页内偏移 offset = VADDR & 0xfff；如果是 64 KiB 页面，则移位位数改为 16。相同缓存页数，在不同页大小下对应的实际内存容量差异很大。
轨迹预处理：valgrind 输出需要提取 I/L/S/M 后面的虚拟地址，剔除无效行，转换为十进制页号，每行一个，供模拟器 -f 读取。
命中率曲线趋势：命中率 h(C) 随缓存页数 C 单调不减，曲线先快速上升，之后趋于平缓。缓存较小时大量缺失；当缓存容量覆盖程序主要工作集后，命中率提升幅度明显变小。受强制缺页限制，命中率无法达到 100%。
真实程序一般带有时间局部性（循环、栈、局部堆访问），预期命中率拐点通常落在几十到几百页区间；该数值仅为预估，最终取决于实测轨迹。
策略对比：OPT 缺失次数最少；LRU、CLOCK 表现接近；FIFO 有可能出现 Belady 异常，命中率随缓存增大反而下降；RAND 的结果依赖随机种子，对比时需要固定种子。
工作集视角：对于 LRU 这类栈算法，一次访问是否命中取决于它的栈距离；命中率曲线等价于栈距离的分布函数，可以用来刻画程序工作集随缓存大小变化的特征。

- Reasoning / 理由：
LRU 的栈距离解释：对每一次访问，栈距离代表该页面上次访问和本次访问之间出现的不同页面数量。当缓存容量大于等于栈距离时，本次访问命中。因此扫描不同缓存容量得到的命中率曲线，就是工作集特征的量化表达。
栈算法（LRU、OPT、CLOCK）满足包含性质，缺失次数随缓存增大单调不增；FIFO 不属于栈算法，存在 Belady 异常；随机策略每次运行结果会受随机种子影响。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：