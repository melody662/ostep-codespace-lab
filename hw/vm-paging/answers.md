# OSTEP Vm-paging Homework Answers

## 1
问题：Before doing any translations, let’s use the simulator to study how linear page tables change size given different parameters. Compute the size of linear page tables as different parameters change. Some suggested inputs are below; by using the -v flag, you can see how many page-table entries are filled. First, to understand how linear page table size changes as the address space grows, run with these flags:
-P 1k -a 1m -p 512m -v -n 0
-P 1k -a 2m -p 512m -v -n 0
-P 1k -a 4m -p 512m -v -n 0

- Prediction / 预测：页大小固定为 1 KB。
地址空间 1 MB：VPN 总数 1024，线性页表一共 1024 个 PTE；每个 PTE 占 4 字节，页表总大小 4 KB。
地址空间 2 MB：VPN 总数 2048，线性页表一共 2048 个 PTE；页表总大小 8 KB。
地址空间 4 MB：VPN 总数 4096，线性页表一共 4096 个 PTE；页表总大小 16 KB。
地址空间翻倍，页表项数量和页表总大小同步翻倍。-p 512m 设置物理内存大小，只会决定物理帧编号 PFN 的范围，不影响 VPN 数量，因此不会改变线性页表大小。默认 -u 50 控制有效页表项比例，只是概率上接近一半，无法得到精确有效项数目。

- Reasoning / 理由：
线性页表需要为每一个 VPN 维护一个 PTE。模拟器中每个页表项占 4 字节，总大小 = VPN 数量 × 4 B。 物理内存 512 MB 对应的物理帧数量是 512MB/1KB，它只决定 PFN 可以表示多大范围，不改变虚拟地址空间划分出来的 VPN 个数。 -u 50 是随机填充有效位的概率参数，有效项只是统计上约一半，不能保证精确值。-n 0 代表不生成待翻译虚拟地址，只是打印页表本身。

- Verified result / 验证结果：
执行命令1：
python paging-linear-translate.py -P 1k -a 1m -p 512m -v -n 0
执行命令2：
python paging-linear-translate.py -P 1k -a 2m -p 512m -v -n 0
执行命令3：
python paging-linear-translate.py -P 1k -a 4m -p 512m -v -n 0
页表项数量和预测一致，对应的页表大小分别为 4 KB、8 KB、16 KB。实测结果和预测相符。

- Analysis / 分析：固定页大小时，线性页表的大小随虚拟地址空间大小线性增长。地址空间翻倍，VPN 数量翻倍，页表总大小随之翻倍。物理内存大小只影响物理帧编号，不改变虚拟地址空间的页划分，因此不改变线性页表的开销。
-n 0 只是不运行地址翻译，完整的线性页表依然会被建立并打印。-v 输出页表索引和对应的 PTE 值；有效页表项以高位标记（0x800...）区分，无效项一般为 0x00000000。本次输出是片段，无法统计准确的有效 PTE 数量，如果要统计需要保留完整输出。

## 2
问题：Then, let’s understand how linear page table size changes as page size grows. Before running any of these, try to think about the expected trends. How should page-table size change as the address space grows? As the page size grows? Why not use big pages in general?
-P 1k -a 1m -p 512m -v -n 0
-P 2k -a 1m -p 512m -v -n 0
-P 4k -a 1m -p 512m -v -n 0

- Prediction / 预测：固定虚拟地址空间为 1 MB，页大小依次取 1K、2K、4K，页表项数量依次减半，分别是 1024、512、256 项。若每个 PTE 占 4 字节，则对应的页表总大小依次为 4 KiB、2 KiB、1 KiB。
当页大小、PTE 大小固定时，地址空间增大，页表大小线性增加；地址空间固定时，页大小增大，页表大小反向减小。大页虽然可以缩小页表，但会带来更严重的内部碎片，内存分配粒度变粗，所以系统不会无条件全部使用大页。

- Reasoning / 理由：本题固定虚拟地址空间 1 MB（1048576 B），模拟器中每个页表项为 4 字节：
P = 1k：条目数 1024，页表大小 4 KiB
P = 2k：条目数 512，页表大小 2 KiB
P = 4k：条目数 256，页表大小 1 KiB
物理内存 512 MB 只决定物理帧编号 PFN 的范围，不影响 VPN 数量，因此不会改变线性页表的条目总数。 大页的权衡：大页减少页表项、提升 TLB 命中率；但会产生内部碎片，单个进程最后一页平均浪费约半个页大小，稀疏地址空间、小型进程会浪费大量内存。同时换页、内存清零、写时复制的粒度更大，开销更高，因此不会一概使用大页。

- Verified result / 验证结果：
执行命令1：
python  paging-linear-translate.py -P 1k -a 1m -p 512m -v -n 0
执行命令2：
python paging-linear-translate.py -P 2k -a 1m -p 512m -v -n 0
执行命令3：
python paging-linear-translate.py -P 4k -a 1m -p 512m -v -n 0
页表项数量与预测一致，实测结果符合预期。

- Analysis / 分析：1. 地址空间增大：页大小和 PTE 大小不变的前提下，VPN 数量随地址空间成正比增加，页表大小线性增长。
2. 页大小增大：地址空间固定，一页能覆盖更多虚拟地址，所需 VPN 数量变少，页表大小随之减小。本次三组实验直观验证了该反比关系。
3. 不普遍使用大页的原因：大页的收益是页表更小、TLB 效率更高；代价是内部碎片增加、内存分配粒度粗。对于小程序、稀疏使用的地址空间，大页会造成内存浪费；同时大页的换页、拷贝开销更高。操作系统一般按需配合大页，而不是全部使用大页。

## 3
问题：Now let’s do some translations. Start with some small examples, and change the number of pages that are allocated to the address space with the -u flag. What happens as you increase the percentage of pages that are allocated in each address space?
-P 1k -a 16k -p 32k -v -u 0
-P 1k -a 16k -p 32k -v -u 25
-P 1k -a 16k -p 32k -v -u 50
-P 1k -a 16k -p 32k -v -u 75
-P 1k -a 16k -p 32k -v -u 100

- Prediction / 预测：
-u 0：所有 16 个 VPN 全部无效，测试的虚拟地址都无法完成翻译。
-u 25：期望大约 4 个有效页，地址翻译失败概率较高；实际有效页数受随机影响，不一定严格等于 4。
-u 50：期望大约 8 个有效页，一部分虚拟地址可以正常翻译，另一部分无效；实际数量会存在随机偏差。
-u 75：期望大约 12 个有效页，大部分虚拟地址能够成功翻译，少量无效。
-u 100：全部 16 个 VPN 标记为有效，所有待翻译虚拟地址都可以正常转换。
整体趋势：-u 的数值越大，有效页表项越多，能够成功翻译的虚拟地址占比上升，无效地址的比例下降。

- Reasoning / 理由：页大小为 1 KB，偏移量占低 10 位；虚拟地址空间一共 16 KB，一共划分出 16 个 VPN，编号范围 0～15。物理内存 32 KB，一共 32 个物理帧，PFN 范围 0～31。

- Verified result / 验证结果：
执行命令1：
python paging-linear-translate.py -P 1k -a 16k -p 32k -v -u 0
执行命令2：
python paging-linear-translate.py -P 1k -a 16k -p 32k -v -u 25
执行命令3：
python paging-linear-translate.py -P 1k -a 16k -p 32k -v -u 50
执行命令4：
python paging-linear-translate.py -P 1k -a 16k -p 32k -v -u 75
执行命令5：
python paging-linear-translate.py -P 1k -a 16k -p 32k -v -u 100
实测趋势和预测一致。

- Analysis / 分析：-u 0 时所有页表项无效，注意 0x00000000 代表无效映射，不等于映射到物理帧 0。-u 是概率参数，不是固定配额，所以 -u 50 不一定刚好得到 8 个有效页，本次实验出现 9 个有效页就是随机波动的体现

## 4
问题：Now let’s try some different random seeds, and some different (and sometimes quite crazy) address-space parameters, for variety. Which of these parameter combinations are unrealistic? Why?

- Prediction / 预测：三组参数里，第一组最不现实；第二组配置也很不常规、脱离普通进程场景；第三组属于边缘情况，模拟器逻辑合法，在支持大页的硬件（如嵌入式、老系统）下是可行的，只是不属于标准 4KB 小页的常见配置。

- Reasoning / 理由：记地址空间大小为 a，物理内存大小为 p，页大小为 P。 虚拟页数 = 地址空间大小 / 页大小；物理帧数 = 物理内存大小 / 页大小；线性页表项数量等于虚拟页数
参数组合	虚拟页数	物理帧数	VPN 位数	偏移位数	PFN 位数	页表项数
-P 8 -a 32 -p 1024	4	128	2	3	7	4
-P 8k -a 32k -p 1m	4	128	2	13	7	4
-P 1m -a 256m -p 512m	256	512	8	20	9	256
1. 第一组：页大小仅 8 B，地址空间只有 32 B。页粒度远小于常规数据、缓存行大小，进程地址空间过小，无法承载普通程序运行。
2. 第二组：8 KB 页本身是合理页大小，但整个进程地址空间只有 32 KB，仅 4 个虚拟页，远远小于常规进程地址空间规模。虽然硬件上可以实现，但现实中几乎不会这样配置一个进程。
3. 第三组：页大小 1 MB，地址空间 256 MB，物理内存 512 MB。计算上全部合法；现代硬件支持大页，嵌入式系统也可能使用大粒度映射，因此该配置逻辑可行，只是不是默认小页方案。

- Verified result / 验证结果：
执行命令1：
python paging-linear-translate.py -P 8 -a 32 -p 1024 -v -s 1
执行命令2：
python paging-linear-translate.py -P 8k -a 32k -p 1m -v -s 2
执行命令3：
python paging-linear-translate.py -P 1m -a 256m -p 512m -v -s 3
模拟器运行结果和预测的逻辑一致。

- Analysis / 分析：
第一组参数明显不现实：8 字节的页粒度太小，地址空间只有 32 字节，无法存放普通程序、栈、堆等基础结构，不符合 MMU 的常规设计目标。
第二组参数中，8 KB 页大小本身合理，但整个进程地址空间仅有 4 个虚拟页。物理内存可以给多个进程共用，物理内存更大本身没有错误，但单进程地址空间规模过小，不符合普通应用程序的使用场景，属于很不现实的配置。
第三组属于边缘可行配置：1 MB 大页是真实硬件支持的功能。该配置的页表规模、物理帧范围都合法，在嵌入式、特殊高性能场景下可以使用；只是如果全部使用大页，会带来较大内部碎片，因此通用操作系统不会默认全部采用这种方案。

## 5
问题：Use the program to try out some other problems. Can you find the limits of where the program doesn’t work anymore? For example, what happens if the address-space size is bigger than physical memory?

- Prediction / 预测：
如果地址空间大于物理内存，模拟器会直接报错退出，不会生成页表和执行地址翻译。该模拟器要求物理内存严格大于地址空间。
页大小不是 2 的幂，或者地址空间、物理内存不能被页大小整除时，参数校验阶段就会报错。
所有参数满足约束（都是 2 的幂、可以整除、物理内存更大）时，模拟器正常运行，完成页表生成与地址翻译；有效页表项完成映射，无效项标记翻译失败。

- Reasoning / 理由：
虚拟地址拆分规则：
VPN = VA 小于等于 log_2({page size})
offset = VA &(page size-1)
页表项有效时：
PA = (PFN 大于等于 log_2(page size)) | offset
无效则翻译失败。
这个模拟器自带参数检查规则：
- 页大小、地址空间、物理内存都必须是 2 的幂；
- 地址空间、物理内存必须是页大小的整数倍；
- 物理内存大小必须严格大于地址空间大小。
一旦违反任意一条，程序直接报错，不会继续执行分页模拟。

- Verified result / 验证结果：
执行命令1：
python paging-linear-translate.py -P 1k -a 1m -p 512k -v -n 5
执行命令2：
python paging-linear-translate.py -P 16 -a 64 -p 128 -v -n 5
执行命令3：
python paging-linear-translate.py -P 3k -a 16k -p 64k -v -n 5
实测现象和预测一致。

- Analysis / 分析：这个模拟器和真实操作系统不一样：真实系统支持地址空间远大于物理内存，依靠交换 / 换页；但这个教学模拟器不支持交换，它要求物理内存足够容纳整个地址空间，物理内存必须严格更大。
第一组实验验证了这个限制：地址空间超过物理内存直接报错。
第三组实验验证对齐约束：地址空间必须是页大小整数倍，同时页大小本身需要是 2 的幂，否则参数校验失败。
第二组合法案例可以手工校验翻译：页表中有效项携带有效位 + PFN，翻译时拆分 VPN 和页内偏移，拼接得到物理地址；VPN 对应的页表项无效时，地址翻译失败。本次运行中部分虚拟地址命中有效页，成功映射，其余地址无效