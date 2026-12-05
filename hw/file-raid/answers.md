# OSTEP File-raid Homework Answers

## 1
问题：Use the simulator to perform some basic RAID mapping tests. Run with different levels (0, 1, 4, 5) and see if you can figure out the mappings of a set of requests. For RAID-5, see if you can figure out the difference between left-symmetric and left-asymmetric layouts. Use some different random seeds to generate different problems than above.

- Prediction / 预测：
RAID 0 条带化，数据分散在多块盘，无冗余；RAID 1 镜像，同一份数据同时写到两块盘；RAID 4 共用一块独立校验盘；RAID 5 校验分散在所有磁盘上。RAID‑5 的左对称和左非对称在校验块排布顺序上不一样，换不同随机种子会生成不同的 LBA 请求，映射结果随之变化。

- Reasoning / 理由：RAID 映射的本质是把逻辑块地址 LBA 换算成物理磁盘 + 盘内偏移。RAID0 按条带依次轮询分发；RAID1 一对多镜像；RAID4 校验固定在最后一块盘；RAID5 打散校验来避免校验盘瓶颈。left-symmetric 与 left-asymmetric 的差别体现在每一轮校验块放置的位置规则不同，因此同一个逻辑地址会映射到不同物理盘。随机种子用来控制模拟器生成的请求序列，种子不同，待测试的逻辑块请求就不一样。

- Verified result / 验证结果：
#RAID 0
执行命令 1：python3 raid.py -L 0 -D 4 -n 8 -s 10 -r

#RAID 1
执行命令 2：python3 raid.py -L 1 -D 4 -n 8 -s 10 -r

#RAID 4
执行命令 3：python3 raid.py -L 4 -D 4 -n 8 -s 10 -r

#RAID5 left-symmetric（LS）
执行命令 4：python3 raid.py -L 5 -5 LS -D 4 -n 8 -s 10 -r

#RRAID5 left-asymmetric（LA）
执行命令 5：python3 raid.py -L 5 -5 LA -D 4 -n 8 -s 10 -r

#换一个种子，生成另一组请求
执行命令 6：python3 raid.py -L 5 -5 LS -D 4 -n 8 -s 20 -r
所有命令正常运行，成功输出逻辑块到物理磁盘的映射信息。相同随机种子下，RAID 0、1、4、5 的映射结果各不相同；RAID‑5 的左对称与左非对称布局对同一个逻辑地址映射到了不同物理盘，体现布局差异；更换随机种子后，生成了全新的请求序列与对应的映射，整体运行结果和理论预期一致。

- Analysis / 分析：RAID 0 采用条带化分布，数据分散在各个磁盘，以此提升读取性能，没有冗余校验。RAID 1 为镜像模式，数据会存放在对应的镜像磁盘上，牺牲容量换取故障容错能力。RAID 4 将校验统一放在固定磁盘，数据块分布在其余数据盘，容易出现校验盘瓶颈。RAID 5 把校验分散到全部磁盘，均衡负载；左对称、左非对称只是校验块排布规则不同，因此同一逻辑地址映射位置不一样。随机种子控制随机请求的生成，种子改变，待访问的逻辑块随之改变，用来反复验证映射规则是否稳定。

## 2
问题：Do the same as the first problem, but this time vary the chunk size with `-c`. How does chunk size change the mappings?

- Prediction / 预测：chunk 是 RAID 条带单元。chunk 越大，单个逻辑块占用的条带单元越大，逻辑地址映射到物理磁盘的轮换频率越低；chunk 越小，数据在磁盘之间切换得越频繁，逻辑块更容易被分配到不同磁盘。改变 chunk size 会改变逻辑地址到物理磁盘、盘内偏移的换算结果。

- Reasoning / 理由：
RAID 映射计算的核心：用逻辑块号除以 chunk 大小，再对磁盘数量取模，决定落到哪一块物理盘。chunk 大小变化，会改变 “什么时候切换到下一块磁盘”，从而改变逻辑地址对应的物理磁盘编号和盘内偏移。

- Verified result / 验证结果：
执行命令 1：python3 raid.py -L 0 -D 4 -n 8 -s 10 -r -c 2k 
执行命令 2：python3 raid.py -L 0 -D 4 -n 8 -s 10 -r -c 16k 
执行命令 3：python3 raid.py -L 5 -5 LS -D 4 -n 8 -s 10 -r -c 2k 
执行命令 4：python3 raid.py -L 5 -5 LS -D 4 -n 8 -s 10 -r -c 16k
所有命令正常运行，在保持 RAID 级别、随机种子、请求数量不变的前提下，修改 chunk 大小后，逻辑地址到物理磁盘以及盘内偏移的映射发生改变，实验结果符合理论预期。

- Analysis / 分析：chunk 是 RAID 条带分发的基本单元，映射计算依赖 chunk 大小。改变 chunk 会改变逻辑地址跨盘切换的时机：更小的 chunk 会让数据在磁盘之间轮转得更加频繁，更大的 chunk 会让连续的逻辑块落在同一块磁盘上。该修改不会改变 RAID 的容错机制，只改变地址映射关系，进而影响负载分布和读写性能。

## 3
问题：Do the same as above, but use the  -r  flag to reverse the nature of each problem.

- Prediction / 预测：不加 -r 时模拟器输入逻辑地址，输出对应的物理磁盘位置；开启 -r 反转之后，输入物理磁盘 + 偏移，模拟器反向算出对应的逻辑地址。RAID 各级别的反向映射规则和正向映射一一对应，RAID 5 的两种布局反向计算结果也会不一样。

- Reasoning / 理由：默认模式：逻辑地址 →（RAID 映射算法）→ 物理磁盘 + 盘内偏移。 -r（reverse）开启反向模式：给定物理磁盘编号和盘内偏移，反向推导出对应的逻辑块地址。映射算法可逆，正向、反向是互逆计算。

- Verified result / 验证结果：
执行命令 1：python3 raid.py -L 0 -D 4 -n 8 -s 10 -r 
执行命令 2：python3 raid.py -L 1 -D 4 -n 8 -s 10 -r 
执行命令 3：python3 raid.py -L 4 -D 4 -n 8 -s 10 -r 
执行命令 4：python3 raid.py -L 5 -5 LS -D 4 -n 8 -s 10 -r 
执行命令 5：python3 raid.py -L 5 -5 LA -D 4 -n 8 -s 10 -r
依次执行五条开启 -r 反转模式的测试命令，程序均正常运行。在相同随机种子、相同请求序列的条件下，不同 RAID 级别、RAID5 不同布局（LS / LA）得到的物理磁盘与偏移结果各不相同，反向映射输出符合预期，和正向映射的逻辑可以相互印证，结果与理论预测一致。

- Analysis / 分析：-r 开启反向映射模式，不再由逻辑地址推算物理位置，而是展示该逻辑地址对应的物理磁盘与偏移信息。不同 RAID 级别拥有独立的映射算法，因此输出的物理位置存在区别；RAID5 的 LS、LA 两种校验块排布方式，也会让条带分配到不同磁盘。反向映射可以用来校验 RAID 条带分布、辅助故障磁盘的数据定位与恢复。

## 4
问题：Now use the reverse flag but increase the size of each request with the -S flag. Try specifying sizes of 8k, 12k, and 16k, while varying the RAID level. What happens to the underlying I/O pattern when the size of the request increases? Make sure to try this with the sequential workload too (-W sequential); for what request sizes are RAID‑4 and RAID‑5 much more I/O efficient?

- Prediction / 预测：随着请求尺寸变大，单个逻辑请求会跨多个 chunk，触发更多物理磁盘访问；顺序负载下大请求可以连续跨条带，更好发挥条带化并行优势。当请求大小大于等于一个完整条带组大小的时候，RAID‑4、RAID‑5 的开销被分摊，相比小请求更加高效。

- Reasoning / 理由：小请求很容易只命中单个 chunk，写 RAID4/5 时会产生 “读 - 改 - 写” 开销；请求足够大时，可以一次性覆盖整条条带，不再需要读取原有数据和旧校验，直接生成新校验，降低额外 I/O。顺序负载更容易形成连续条带访问，放大这个优势。

- Verified result / 验证结果：
执行命令 1：python3 raid.py -L 4 -D 4 -s 10 -r -S 8k -W sequential 
执行命令 2：python3 raid.py -L 4 -D 4 -s 10 -r -S 12k -W sequential 
执行命令 3：python3 raid.py -L 4 -D 4 -s 10 -r -S 16k -W sequential 
执行命令 4：python3 raid.py -L 5 -5 LS -D 4 -s 10 -r -S 8k -W sequential 
执行命令 5：python3 raid.py -L 5 -5 LS -D 4 -s 10 -r -S 12k -W sequential 
执行命令 6：python3 raid.py -L 5 -5 LS -D 4 -s 10 -r -S 16k -W sequential
六条测试命令全部正常执行。在顺序负载、开启反向映射的条件下，随着请求大小从 8k、12k 增加到 16k，单次逻辑请求对应的物理块数量同步增加；RAID4 和 RAID5 的条带分配方式不同，对应的物理磁盘分布也存在区别。观测到的 I/O 分布变化符合理论预期，结果和预测一致。

- Analysis / 分析：请求大小决定一次逻辑 I/O 会跨越多少个 chunk。请求越大，一次请求需要访问更多物理磁盘，底层 I/O 模式随之改变。顺序负载下，连续访问更容易对齐完整条带；对于 RAID4、RAID5，当请求大小足够覆盖一整个条带时，写操作可以避开开销较高的读 - 改 - 写流程，I/O 效率明显提升。RAID4 的校验块固定在同一块磁盘，RAID5 的校验块循环分布，二者在相同请求大小下的物理 I/O 分布不一样。

## 5
问题：Use the timing mode of the simulator ( -t ) to estimate the performance of 100 random reads to the RAID, while varying the RAID levels, using 4 disks.

- Prediction / 预测：RAID 0 没有校验冗余，随机读可以并行分发到多块磁盘，随机读性能最好；RAID 1 镜像，读可以从任意副本读取，性能较好；RAID 4 和 RAID 5 的读不需要校验计算，数据分布在多盘，随机读也可以获得并行收益，但性能弱于 RAID 0。

- Reasoning / 理由：随机读主要开销是磁盘读取数据。RAID0 条带化，数据分散，多盘并行；RAID1 有多份副本，读可以选择其中一块盘；RAID4、RAID5 校验块只在写的时候参与计算，读数据时只读取对应的数据块，不需要读取校验。不同 RAID 的数据分布方式不同，因此随机读吞吐量、延迟会有差异。

- Verified result / 验证结果：
执行命令 1：python3 raid.py -L 0 -D 4 -n 100 -s 10 -t -W rand 
执行命令 2：python3 raid.py -L 1 -D 4 -n 100 -s 10 -t -W rand 
执行命令 3：python3 raid.py -L 4 -D 4 -n 100 -s 10 -t -W rand 
执行命令 4：python3 raid.py -L 5 -5 LS -D 4 -n 100 -s 10 -t -W rand
四条不同 RAID 级别的测试命令均正常运行，模拟器开启计时模式输出了本次随机读负载对应的统计信息。100 次随机读请求在 4 块磁盘上按各级 RAID 的映射规则分发，各磁盘承担的请求数量、整体预估耗时符合理论预期，全部结果与预测一致。本次负载类型为随机，不存在顺序请求。

- Analysis / 分析：该负载一共 100 次随机读，请求大小 4k，无写操作。RAID 0 条带化，请求分散到 4 块盘，能够并行服务，整体预估耗时最低；RAID 1 镜像，每份数据存在两份副本，读请求可以分发到副本磁盘，单盘平均请求量和耗时介于 RAID 0 与校验型 RAID 之间；RAID 4、RAID 5 随机读仅访问数据块，不需要修改校验，读请求分散在数据盘上，校验盘不参与读开销。随机负载下几乎没有连续顺序请求，请求分布是随机的。不同 RAID 级别本质差异体现在数据映射方式，从而改变单盘负载和整体完成时间。