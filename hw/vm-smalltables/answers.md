# OSTEP Vm-smalltables Homework Answers

## 1
问题：With a linear page table, you need a single register to locate the page table, assuming that hardware does the lookup upon a TLB miss. How many registers do you need to locate a two-level page table? A three-level table?

- Prediction / 预测：线性页表、两级页表、三级页表都只需要 1 个寄存器。


- Reasoning / 理由：多级页表的设计思路是仅保存根（顶层）页表的物理基址到专用寄存器，下级页表的起始地址由上一级页表内的表项提供，不需要额外寄存器。
线性页表：页表基址寄存器（PTBR）直接存放唯一页表的起始地址。
两级页表：虚拟地址划分为一级索引、二级索引、页内偏移。寄存器存放一级页目录基址；一级表项给出二级页表的物理地址，二级表项最终得到物理页帧号。
三级页表：虚拟地址划分为三级索引段与页内偏移。寄存器存放最顶层页表基址；一级表项指向二级页表，二级表项指向三级页表，三级表项给出物理页帧号。
因此寄存器数量不会随页表层级增加而增加。

- Verified result / 验证结果：
执行命令：python3 paging-multilevel-translate.py -c
运行 -c 输出的地址翻译流程和缺页情况与预测一致。成功翻译的地址一共发生 3 次内存引用；PDE 有效、PTE 无效时触发缺页，对应 2 次内存引用；本次输出里没有出现 PDE 无效的情况，该规则依旧符合理论预期。

- Analysis / 分析：两级页表翻译时，先读取 PDE，再读取 PTE，最后读取目标数据。只要中间某一级表项标记为无效，就会停止后续访问并抛出缺页故障。随机种子只改变页表内容、虚拟地址和表项有效位，不会改变访问次数的判定规则。统计口径上，完整翻译并取出数据是 3 次内存访问；只统计页表查找则为 2 次，需要区分清楚。

## 2
问题：Use the simulator to perform translations given random seeds 0, 1, and 2, and check your answers using the `-c` flag. How many memory references are needed to perform each lookup?

- Prediction / 预测：在没有 TLB 的前提下，两级页表完整翻译并读取数据一共需要 3 次内存访问；如果 PDE 无效，只需要 1 次内存访问就触发缺页；如果 PDE 有效、PTE 无效，则需要 2 次内存访问后触发缺页。随机种子只会改变虚拟地址与页表内容，不会改变内存访问次数的规则。


- Reasoning / 理由：该仿真中页大小为 32 字节，偏移占 5 位；虚拟地址的 VPN 分为两段 5 位索引，分别用来定位 PDE 和 PTE。
1. 依据 PDBR + PDE 索引读取 PDE（第 1 次内存访问），PDE 无效则直接故障；
2. PDE 有效时，使用 PDE 内的页框号 + PTE 索引读取 PTE（第 2 次内存访问），PTE 无效则故障；
3. PTE 有效时，使用 PFN + 页内偏移得到物理地址，读取目标数据（第 3 次内存访问）。

- Verified result / 验证结果：
执行命令：
python paging-multilevel-translate.py -s 0 -c > ../../../hw/vm-smalltables/2-1.txt
python paging-multilevel-translate.py -s 1 -c > ../../../hw/vm-smalltables/2-2.txt
python paging-multilevel-translate.py -s 2 -c > ../../../hw/vm-smalltables/2-3.txt
根据输出统计：
成功完成地址翻译并读出数据：3 次内存引用
PDE 有效、PTE 无效，发生缺页：2 次内存引用
PDE 无效，发生缺页：1 次内存引用
所有种子 0、1、2 的结果都符合上面的规律。

- Analysis / 分析：-c 打印的执行流程对应内存访问顺序：成功翻译会依次读取 PDE、PTE、目标数据；PTE 无效时不会继续读取数据；PDE 无效时直接终止。随机种子只改变页表布局和虚拟地址，不改变两级页表的访问流程。 注意区分统计口径：如果只统计页表查找，是 2 次；本题模拟器同时完成翻译 + 读取数据，所以完整过程是 3 次。不能把 PTE 无效的情况算作 3 次访问，此时还没有读取最终数据。


## 3
问题：Given your understanding of how cache memory works, how do you think memory references to the page table will behave in the cache? Will they lead to lots of cache hits (and thus fast accesses?) Or lots of misses (and thus slow accesses)?

- Prediction / 预测：如果程序访问带有局部性，页目录和热点页表页会被反复读取，页表访问大概率缓存命中；如果访问是随机的、工作集超过缓存容量，或者缓存很小，则会出现大量缓存缺失。缺少缓存参数，无法给出确定的全局命中率。

- Reasoning / 理由：在无 TLB 的两级页表模型中，一次数据访问需要两次页表读取：先读 PDE，再读 PTE。页目录只有一页，会被频繁重复访问；同一个页表页内的多个 PTE 对应连续虚拟页面，顺序访问时具备良好的空间局部性。
以顺序遍历地址空间为例：页目录页仅冷启动缺失一次，后续大多命中；各个二级页表页各自第一次访问发生缺失，之后重复访问命中。在缓存足够容纳这些页表页的理想条件下，页表访问命中率很高。如果缓存容量不够、冲突多或者访问随机，页表页会被替换出去，命中率随之下降。

- Verified result / 验证结果：
执行命令：python3 paging-multilevel-translate.py -s 0 -n 10 -c
本次 seed 0 的运行结果和预测一致。成功完成地址翻译并读取数据的访问一共需要 3 次内存引用；PDE 有效、PTE 无效时触发缺页故障，对应 2 次内存引用；本次输出中没有出现 PDE 无效的情况，该故障规则依旧符合理论预期。

- Analysis / 分析：两级页表翻译流程依次读取 PDE、PTE，表项有效才继续下一步，一旦某一级表项标记为无效就停止访问并抛出缺页。随机种子只会改变生成的虚拟地址、页表内容和表项有效状态，不会改变内存访问次数判定规则。统计口径需要区分：完整翻译并取出数据是 3 次内存访问，只统计页表查找则是 2 次。