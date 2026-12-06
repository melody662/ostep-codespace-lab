# OSTEP Vm-freespace Homework Answers

## 1
问题：First run with the flags -n 10 -H 0 -p BEST -s 0 to generate a few random allocations and frees. Can you predict what alloc()/free() will return? Can you guess the state of the free list after each request? What do you notice about the free list over time?

- Prediction / 预测：在该配置下，堆起始地址为 1000，初始空闲块为 [1000:100]；头部大小 H=0，无对齐要求，空闲链表按地址排序（ADDRSORT），关闭空闲块合并（coalesce=False），分配策略为最佳适配 BEST。预测各步分配释放结果与空闲链表状态如下：
操作	返回值	操作后空闲链表
初始	—	Size 1: [1000:100]
Alloc(3)	1000	Size 1: [1003:97]
Free(ptr[0])	0	Size 2: [1000:3][1003:97]
Alloc(5)	1003	Size 2: [1000:3][1008:92]
Free(ptr[1])	0	Size 3: [1000:3][1003:5][1008:92]
Alloc(8)	1008	Size 3: [1000:3][1003:5][1016:84]
Free(ptr[2])	0	Size 4: [1000:3][1003:5][1008:8][1016:84]
Alloc(8)	1008	Size 3: [1000:3][1003:5][1016:84]
Free(ptr[3])	0	Size 4: [1000:3][1003:5][1008:8][1016:84]
Alloc(2)	1000	Size 4: [1002:1][1003:5][1008:8][1016:84]
Alloc(7)	1008	Size 4: [1002:1][1003:5][1015:1][1016:84]
预测空闲链表项数量逐步增加，并且产生 1 字节这类微小碎片；由于关闭合并，即使两块空闲地址连续，也会保留为两个独立节点

- Reasoning / 理由：
BEST（最佳适配）规则：遍历整个空闲链表，在所有满足大小需求的空闲块中，挑选尺寸最小的一块；大小相同时，由 ADDRSORT 的地址顺序决定。分配时返回选中块的起始地址；如果块大小大于申请大小，剩余部分会作为新空闲块放回链表；如果块大小刚好等于申请大小，则整块移除，不产生剩余碎片。
free() 成功时返回 0，将释放的块按地址升序插入空闲链表。本实验 coalesce=False，相邻空闲块不会自动合并。H=0、关闭对齐，分配不会额外增加头部开销，也不会向上舍入对齐。
以初始块 [1000:100] 为例：Alloc(3) 返回 1000，剩余 [1003:97]；释放后 [1000:3] 插入链表，形成两块连续但独立的空闲区域。后续分配持续遵循最佳适配策略，优先挑选刚好足够或者最小够用的块，逐步产生碎片化。第二次 Alloc(8) 刚好匹配 [1008:8]，整块消耗，链表项数量减少。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 2
问题：How are the results different when using a WORST fit policy to search the free list (-p WORST)? What changes?

- Prediction / 预测：如果同一时刻只有一块满足分配大小要求，WORST 和 BEST 的分配结果一致；当存在多个可用空闲块时，两者行为开始分化：WORST 会挑选其中最大的可用块，BEST 挑选能够满足需求的最小可用块，因此分配返回地址、剩余空闲块大小以及空闲链表状态都会不一样。释放操作依旧成功返回 0；在关闭合并的前提下，释放出来的空闲块不会和相邻空闲块自动合并。分配时遍历搜索的元素数量，会随着空闲链表长度和所选策略的变化而改变。


- Reasoning / 理由：free 将释放块按照 ADDRSORT 地址顺序插入空闲链表；coalesce=False，相邻空闲块不会合并。BEST 与 WORST 都需要扫描候选块来确定极值，扫描数量等于本次分配遍历到的空闲链表节点数量。 在本次操作序列中，前几次分配各自只有一块满足条件，两种策略结果相同；到第 4 次 Alloc(8) 时，链表同时存在大小为 8 和 84 的可用块，WORST 选择大块，BEST 选择刚好匹配的小块，结果开始分叉。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 3
问题：What about when using FIRST fit ( -p FIRST )? What speeds up when you use first fit?

- Prediction / 预测：和 BEST 最佳适配相比，FIRST 首次适配在找到第一个满足大小要求的空闲块之后立刻停止搜索，因此分配时的  searched  统计数量会更少，总的链表搜索次数低于 BEST。但分配返回地址以及最终空闲链表布局不一定会发生改变。


- Reasoning / 理由：假设空闲链表按地址顺序排列，块为 (addr_i,size_i)，分配请求大小为 R。
FIRST 规则：选取下标最小、满足 size_i >= R 的块，找到即停止;只有找不到合适块时，才需要遍历完整条链表。
BEST 在链表没有按大小排序的前提下，必须遍历全部候选块，才能选出满足需求的最小块

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


## 4
问题：For the above questions, how the list is kept ordered can affect the time it takes to find a free location for some of the policies. Use the different free list orderings (-l ADDRSORT, -l SIZESORT+, -l SIZESORT-) to see how the policies and the list orderings interact.

- Prediction / 预测：前三次分配时，空闲链表始终只有一个空闲块，无论采用哪种排序，分配都只能选中这唯一的块，每次 searched 都等于 1，三次总搜索数量为 3。 两次释放之后，链表出现多个空闲块：
BEST + ADDRSORT：空闲块按地址升序排列，顺序为 [1000 sz:16] [1016 sz:12] [1052 sz:48]；
BEST + SIZESORT+、WORST + SIZESORT+：空闲块按大小升序排列，顺序为 [1016 sz:12] [1000 sz:16] [1052 sz:48]。
本测试序列在两次 Free 之后没有继续执行分配，因此 BEST 和 WORST 的选择逻辑不会被触发，二者的搜索差异在本次输出中无法体现。模拟器给出的是搜索节点计数，不是程序实际运行耗时，不能直接用进程运行时间代表分配器查找开销。同时本次没有给出 FIRST、SIZESORT- 的运行结果，无法预测它们对应的搜索次数。

- Reasoning / 理由：本实验参数头部大小 H=4，对齐 a=4，分配占用大小公式：c(s) = H + round_up(s, a)，向上取整到 4 的倍数。
Alloc(10)：占用 16 字节，释放后起始地址 1016；
Alloc(5)：占用 12 字节，释放后起始地址 1028；
Alloc(20)：占用 24 字节，释放后起始地址 1052；
剩余空闲大小：100 - 16 - 12 - 24 = 48。
前三次分配时空闲链表长度为 1，BEST、WORST、FIRST 都只能选择这个块，搜索计数固定为 1。释放 ptr[0]、ptr[1] 后新增两块空闲区域；没有开启 -C，相邻空闲块不会自动合并。 ADDRSORT 按照空闲块起始地址升序维护链表；SIZESORT+ 按照空闲块大小升序维护链表。 策略规则：BEST 挑选满足需求的最小块，WORST 挑选满足需求的最大块，FIRST 挑选链表中第一个满足需求的块。由于本次序列释放之后没有新的分配，BEST 和 WORST 的选择逻辑没有机会执行。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 5
问题：Coalescing of a free list can be quite important. Increase the number of random allocations (say to -n 1000). What happens to larger allocation requests over time? Run with and without coalescing (i.e., without and with the -C flag). What differences in outcome do you see? How big is the free list over time in each case? Does the ordering of the list matter in this case?

- Prediction / 预测：关闭合并时，释放的空闲块不会和相邻空闲块合并，空闲链表会不断积累大量碎片，链表长度持续变长；当需要较大连续内存时，很可能找不到足够大的空闲块，分配失败。
开启合并、同时使用 ADDRSORT（按地址排序）时，地址相邻的空闲块在链表上也是相邻的，可以顺利合并成大块；空闲链表通常维持较短，大分配请求更容易得到满足，释放后大块空间可以恢复。
即便开启合并，如果使用 SIZESORT+（按大小升序），地址相邻的块在链表中不一定相邻，合并无法正常充分执行，碎片依旧会堆积，大请求依然有可能分配失败。因此链表排序方式会显著影响合并效果。

- Reasoning / 理由：本次采用最佳适配 BEST，需要找到一块大小不小于需求的空闲块，找不到则分配失败。
合并的判定条件：若块 A 的结束地址等于块 B 的起始地址，即 addr_i + size_i == addr_{i+1}，两块就合并为一块，地址不变、大小相加。
关闭合并：free 只把块插入链表，碎片持续累积。例如 Alloc(71) 需要 76 字节连续空间，Alloc(68) 需要 72 字节；如果此时最大连续空闲块只有 52 字节，分配就会失败。
ADDRSORT + 开启合并：空闲块按地址顺序排列，相邻内存块在链表上相邻，扫描时可以顺利合并。
SIZESORT+ + 开启合并：链表按块大小排序，内存上相邻的块在链表中可能相隔很远，按链表顺序扫描无法可靠合并，碎片依然存在。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 6
问题：What happens when you change the percent allocated fraction -P to higher than 50? What happens to allocations as it nears 100? What about as the percent nears 0?

- Prediction / 预测：
P > 50：分配操作的概率高于释放，堆内存消耗速度快于回收。如果有释放操作且没有开启合并，空闲链表会产生多个独立空闲块。
P 接近 100：几乎全部是分配操作，释放极少甚至没有。没有释放时，空闲链表一般维持单个连续大块，剩余空间随分配持续减少；当总需求超过堆容量，或是碎片导致没有足够大的连续块时，分配失败。
P 接近 0：分配很少，释放相对更多。但在关闭合并的前提下，反复分配释放依然会拆分出大量小块，空闲链表变长，BEST 最佳适配可能需要遍历更多节点。

- Reasoning / 理由：
-P 是概率参数。总操作次数为 n 时，分配次数期望：A ≈ n × P / 100，释放次数期望：F ≈ n × (1 − P / 100)。本实验 n = 10：
P = 75：期望分配 7.5 次，释放 2.5 次；
P = 99：期望分配 9.9 次，释放 0.1 次；
P = 1：期望分配 0.1 次，释放 9.9 次。
本组参数 H = 0、无对齐，初始空闲块为 [addr:1000, sz:100]。Alloc(s) 成功时从选中空闲块取出 s 字节，剩余部分保留为新空闲块。BEST 策略选择可以满足需求的最小空闲块；命令没有 -C，释放的块不会和相邻空闲块合并。

- Verified result / 验证结果：

执行命令：

- Analysis / 分析：

## 7
问题：What kind of specific requests can you make to generate a highly fragmented free space? Use the  -A  flag to create fragmented free lists, and see how different policies and options change the organization of the free list

- Prediction / 预测：使用请求序列 +10,+10,+10,-0,-2，在当前参数下预测：三次分配依次返回地址 1000、1010、1020，每次分配只搜索 1 个空闲块；释放 ptr[0] 后空闲链表为 [1000,10]、[1030,70]；再释放 ptr[2] 后空闲链表为 [1000,10]、[1020,10]、[1030,70]。 在这组序列里，每次分配之前都只有一块可用空闲空间，因此 BEST、WORST、FIRST 三种策略得到的结果一致。 通用构造高碎片的方法：连续分配一批块，再交错释放不相邻的块，并且关闭合并。这样空闲块会被仍然占用的块隔开，形成大量独立的空闲小洞，造成严重内存碎片。

- Reasoning / 理由：
本组默认参数：头部大小 headerSize=0、无对齐、关闭合并 coalesce=False、链表按地址排序 ADDRSORT，初始空闲块 (1000,100)。 分配 10 字节时，从当前唯一空闲块头部截取：
Alloc(10)：返回 1000，剩余 (1010,90)
Alloc(10)：返回 1010，剩余 (1020,80)
Alloc(10)：返回 1020，剩余 (1030,70)
每次分配前空闲链表仅有一项，三种策略没有选择空间，搜索计数都是 1。 释放 ptr[0]，新增空闲块 (1000,10)；按地址排序链表为 [(1000,10), (1030,70)]。 再释放 ptr[2]，新增空闲块 (1020,10)；链表变为 [(1000,10), (1020,10), (1030,70)]。 因为没有开启合并，即使两块空闲地址相连，也不会合并；ptr[1] 一直占用中间位置，把空闲区域隔开，形成碎片。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

