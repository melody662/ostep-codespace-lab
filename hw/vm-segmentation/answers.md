# OSTEP Vm-segmentation Homework Answers

## 1
问题：First let’s use a tiny address space to translate some addresses. Here’s a simple set of parameters with a few different random seeds; can you translate the addresses?
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 0
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 1
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 2

- Prediction / 预测：
按照分段内存管理规则，预期结果如下表：
种子	VA 序号	虚拟地址（十进制）	所属段	预期结果
0	0	108	段 1	有效，PA = 492（0x000001ec）
0	1	97	段 1	段越界（SEG1）
0	2	53	段 0	段越界（SEG0）
0	3	33	段 0	段越界（SEG0）
0	4	65	段 1	段越界（SEG1）
1	0	17	段 0	有效，PA = 17（0x00000011）
1	1	108	段 1	有效，PA = 492（0x000001ec）
1	2	97	段 1	段越界（SEG1）
1	3	32	段 0	段越界（SEG0）
1	4	63	段 0	段越界（SEG0）
2	0	122	段 1	有效，PA = 506（0x000001fa）
2	1	121	段 1	有效，PA = 505（0x000001f9）
2	2	7	段 0	有效，PA = 7（0x00000007）
2	3	10	段 0	有效，PA = 10（0x0000000a）
2	4	106	段 1	段越界（SEG1）

- Reasoning / 理由：
地址空间大小A=1 28，以地址空间中点 64 作为分段分界：
VA < 64：属于段 0（正向增长段）
VA 大于等于 64：属于段 1（负向增长段）
段 0：基址 B_0=0，界限 L_0=20。 合法条件：0 小于等于 VA < 20；合法时物理地址：PA = VA + B_0 = VA。 因此段 0 合法范围是 0～19，大于等于 20 的段 0 地址都会触发段越界。
段 1：基址 B_1=512，界限 L_1=20，向低地址方向增长。 合法虚拟地址范围：A-L_1 小于等于 VA < A，也就是 108 小于等于VA 小于等于 127。 物理地址计算公式： PA = B_1 + (VA - A) = 512 + (VA - 128) = VA + 384 VA=108 映射到 PA=492，VA=127 映射到 PA=511。VA 小于 108 即使属于段 1，也判定越界。
需要注意：仅仅判断属于哪一个段还不够，落在对应段之后，仍然要检查是否满足该段的界限要求。例如 VA=63 属于段 0，但 63 ≥ 20，依然是段 0 越界。


- Verified result / 验证结果：
执行命令1：python3 segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 0 -c
执行命令2：python3 segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 1 -c
执行命令3：python3 segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 2 -c
根据给出的寄存器参数和虚拟地址推导得到的结果，和预测一致

- Analysis / 分析：
种子 0：只有 VA=108 落在段 1 的合法区间，映射到物理地址 492；97、65 属于段 1，但低于段 1 有效下界；53、33 属于段 0，超过段 0 的界限，全部越界。
种子 1：VA=17 在段 0 的合法范围，PA=17；VA=108 在段 1 的合法范围，PA=492。其余地址越界，其中 VA=63 属于段 0，虽然靠近分段中点，但仍然受段 0 的 limit 约束，判定为 SEG0 越界。
种子 2：VA=122、121 在段 1 合法区间，分别映射到 506、505；VA=7、10 在段 0 合法区间，分别映射到 7、10；VA=106 属于段 1，但小于 108，触发段 1 越界。

## 2
问题：Now, let’s see if we understand this tiny address space we’ve constructed (using the parameters from the question above). What is
the highest legal virtual address in segment 0? What about the lowest legal virtual address in segment 1? What are the lowest and
highest illegal addresses in this entire address space? Finally, how
would you run segmentation.py with the -A flag to test if you
are right?

- Prediction / 预测：段 0 的最高合法虚拟地址是 3；段 1 的最低合法虚拟地址是 11。整个地址空间中最低非法地址是 4，最高非法地址是 10。 使用 -A 3,11,4,10 -c 测试时，预期：地址 3 在段 0 合法、地址 11 在段 1 合法；地址 4 触发段 0 越界，地址 10 触发段 1 越界。

- Reasoning / 理由：地址空间大小 asize = 16，虚拟地址范围为 0 ~ 15。 段 0 正向增长，合法范围： [0,\ limit_0 - 1] = [0,\ 4-1] = [0,\ 3]因此段 0 最高合法地址为 3。段 0 地址转换公式：PA = base0 + VA。例如 VA = 3，PA = 24 + 3 = 27。
段 1 负向增长，合法范围从地址空间末尾向前截取： [asize - limit_1,\ asize - 1] = [16 - 5,\ 15] = [11,\ 15] 因此段 1 最低合法地址为 11。段 1 转换公式：PA = base1 + (VA - asize)。例如 VA = 11，PA = 18 + (11 - 16) = 13。
全部合法地址集合：{0,1,2,3,11,12,13,14,15}。 剩余非法地址集合：{4,5,6,7,8,9,10}。 所以最低非法地址是 4，最高非法地址是 10。

- Verified result / 验证结果：
执行命令1：python segmentation.py -a 16 -p 32 --b0 24 --l0 4 --b1 18 --l1 5 -A 3,11,4,10 -c
执行命令2:python vm-segmentation/segmentation.py -a 16 -p 32 --b0 24 --l0 4 --b1 18 --l1 5 -A 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 -c
 实测结果和预测一致。

- Analysis / 分析：段 0 的合法区间是 0～3，因此 3 是段 0 的上边界；VA=4 归属段 0，但超出 limit，触发段 0 越界。 段 1 为反向增长段，合法下界是 asize - limit1 = 11，不是 0 或者 limit 本身。VA=11 是段 1 第一个合法地址；VA=10 虽然属于段 1 分区，但位置在合法区间之前，触发段 1 越界。
整个地址空间非法区间为 4～10：其中 4～7 属于段 0 越界，8～10 属于段 1 越界。 常见错误：直接把 limit0 = 4 当成段 0 最高合法地址；或是误以为段 1 从 0 开始合法。边界判断规则：正向段最高合法地址为 limit - 1，负向段最低合法地址为 asize - limit。

## 3
问题：Let’s say we have a tiny 16-byte address space in a 128-byte physical memory. What base and bounds would you set up so as to get the simulator to generate the following translation results for the specified address stream: valid, valid, violation, ..., violation, valid, valid? Assume the following parameters: segmentation.py -a 16 -p 128 -A 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 --b0 ? --l0 ? --b1 ? --l1 ?

- Prediction / 预测：选用参数 --b0 0 --l0 2 --b1 6 --l1 2。预期 VA0、VA1 在段 0 合法，分别映射到 PA0、PA1；VA2 至 VA13 全部触发段越界；VA14、VA15 在段 1 合法，分别映射到 PA4、PA5。

- Reasoning / 理由：地址空间大小 asize = 16，以地址中点 8 作为分段分界线：VA < 8 属于段 0，VA ≥ 8 属于段 1。
段 0 正向增长：合法条件为 VA < l0，物理地址计算公式 PA = VA + b0。设置 l0 = 2、b0 = 0，则 VA0、VA1 合法；VA2～VA7 超出段 0 界限，触发段 0 越界。
段 1 负向增长：合法地址是地址空间最后的 l1 个虚拟地址，转换公式 PA = b1 + (VA - asize)。设置 l1 = 2、b1 = 6，合法虚拟地址为 14、15：
VA14：PA = 6 + (14 - 16) = 4
VA15：PA = 6 + (15 - 16) = 5 段 1 内部物理下界为 b1 - l1 = 4，因此 VA8～VA13 都会判定为段 1 越界。
物理内存一共 128 字节，段 0 占用 PA0～1，段 1 占用 PA4～5，都在物理内存范围内，满足约束。

- Verified result / 验证结果：
执行命令：python segmentation.py -a 16 -p 128 -A 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 --b0 0 --l0 2 --b1 6 --l1 2 -c
实测结果和预测一致。

- Analysis / 分析：运行结果完全符合题目要求：VA0、VA1 合法，VA2～VA13 全部越界，VA14、VA15 合法。分段分界点为地址空间中点 8，中间的违规地址分为两部分：VA2～7 属于段 0 越界，VA8～13 属于段 1 越界。

## 4
问题：Assume we want to generate a problem where roughly 90% of the randomly-generated virtual addresses are valid (not segmentation violations). How should you configure the simulator to do so? Which parameters are important to getting this outcome?

- Prediction / 预测：选用地址空间大小 -a 128，段 0 的界限 -l 58，段 1 的界限 -L 57。两段合法地址总数为 58 + 57 = 115，理论有效率 115/128 约等于 89.8%，接近 90%。 模拟器默认只输出 5 条随机地址，小样本会带来随机波动。例如固定 -s 0 得到的样本有效率可能为 80%，这属于采样偏差，并不会改变配置本身的理论有效概率。

- Reasoning / 理由：地址空间总大小为 2^a。段 0 正向增长，合法地址范围是 [0,l_0)；段 1 负向增长，合法地址是地址空间末尾的 L 个地址，即 [2^a-L,\ 2^a)。总的合法地址数量等于两个段的界限之和：l_0 + L，
目标是让有效率接近 90%，也就是满足 l_0 + L 约等于 0.9 \times 2^a。
地址空间被最高位对半划分，段 0、段 1 的界限各自不能超过地址空间的一半，否则多出的部分不会生效。取 2^a = 128，计算得到目标合计约 115.2，因此选择 l_0=58,\ L=57。

- Verified result / 验证结果：
执行命令：python segmentation.py -a 128 -p 512 -b 0 -l 58 -B 512 -L 57 -s 0 -c
本次运行样本一共 5 个地址，其中 4 个合法，样本有效率 80%，和理论值接近但不完全一致，符合小样本随机波动的预期。

- Analysis / 分析：配置思路的核心就是让两段合法虚拟地址数量之和占总地址空间的 90%。本例参数对应的理论有效率约 89.8%，满足题目 “大约 90%” 的要求。

## 5
问题：Can you run the simulator such that no virtual addresses are valid? How?

- Prediction / 预测：可以实现。将段 0 的 limit 和段 1 的 limit 同时设置为 0。在该配置下，地址空间内任意虚拟地址都会触发段越界，不会出现合法有效的地址转换。

- Reasoning / 理由：
-以地址空间大小A=128、段 0 基址 B_0=0、段 1 基址 B_1=512 为例。
段 0 正向增长，合法条件：VA < L_0。当 L_0=0 时，不存在满足条件的虚拟地址，段 0 全部地址越界。

段 1 负向增长，地址转换公式：
paddr = B_1 + (VA - A)
段 1 合法地址是地址空间末尾的 L_1 个地址。当 L_1=0，段 1 同样没有合法地址；所有属于段 1 的虚拟地址计算得到的物理地址都达不到段 1 的基址，判定为越界。

因此参数  -l 0 -L 0  可以让两个段都没有可访问的虚拟地址。

- Verified result / 验证结果：
执行命令：python segmentation.py -a 128 -p 512 -b 0 -l 0 -B 512 -L 0 -s 0 -c
实测结果和预测一致，本次采样的全部虚拟地址都发生段越界，没有合法地址。

- Analysis / 分析：L0 = 0 时，即使是虚拟地址 0，也不满足 VA < L0，段 0 没有任何合法地址；L1 = 0 时，段 1 不会保留任何末尾合法地址，全部判定越界。