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
执行命令：

- Analysis / 分析：


## 2
问题：Use the simulator to perform translations given random seeds 0, 1, and 2, and check your answers using the `-c` flag. How many memory references are needed to perform each lookup?

- Prediction / 预测：在没有 TLB 的前提下，两级页表完整翻译并读取数据一共需要 3 次内存访问；如果 PDE 无效，只需要 1 次内存访问就触发缺页；如果 PDE 有效、PTE 无效，则需要 2 次内存访问后触发缺页。随机种子只会改变虚拟地址与页表内容，不会改变内存访问次数的规则。


- Reasoning / 理由：该仿真中页大小为 32 字节，偏移占 5 位；虚拟地址的 VPN 分为两段 5 位索引，分别用来定位 PDE 和 PTE。
1. 依据 PDBR + PDE 索引读取 PDE（第 1 次内存访问），PDE 无效则直接故障；
2. PDE 有效时，使用 PDE 内的页框号 + PTE 索引读取 PTE（第 2 次内存访问），PTE 无效则故障；
3. PTE 有效时，使用 PFN + 页内偏移得到物理地址，读取目标数据（第 3 次内存访问）。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


## 3
问题：Given your understanding of how cache memory works, how do you think memory references to the page table will behave in the cache? Will they lead to lots of cache hits (and thus fast accesses?) Or lots of misses (and thus slow accesses)?

- Prediction / 预测：如果程序访问带有局部性，页目录和热点页表页会被反复读取，页表访问大概率缓存命中；如果访问是随机的、工作集超过缓存容量，或者缓存很小，则会出现大量缓存缺失。缺少缓存参数，无法给出确定的全局命中率。

- Reasoning / 理由：在无 TLB 的两级页表模型中，一次数据访问需要两次页表读取：先读 PDE，再读 PTE。页目录只有一页，会被频繁重复访问；同一个页表页内的多个 PTE 对应连续虚拟页面，顺序访问时具备良好的空间局部性。
以顺序遍历地址空间为例：页目录页仅冷启动缺失一次，后续大多命中；各个二级页表页各自第一次访问发生缺失，之后重复访问命中。在缓存足够容纳这些页表页的理想条件下，页表访问命中率很高。如果缓存容量不够、冲突多或者访问随机，页表页会被替换出去，命中率随之下降。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：


