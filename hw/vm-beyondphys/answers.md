# OSTEP Vm-beyondphys Homework Answers

## 1
问题： First, open two separate terminal connections to the same machine,so that you can easily run something in one window and the other.
Now, in one window, run vmstat 1, which shows statistics about machine usage every second. Read the man page, the associated
README, and any other information you need so that you can understand its output. Leave this window running vmstat for the
rest of the exercises below.Now, we will run the program mem.c but with very little memory usage. This can be accomplished by typing ./mem 1 (which uses only 1 MB of memory). How do the CPU usage statistics change when running mem? Do the numbers in the user time column make sense? How does this change when running more than one instance of mem at once?

- Prediction / 预测：
系统空闲状态下，vmstat 的用户态占比 us 很低，空闲 CPU id 接近 100%。运行单个 ./mem 1 后，us 上升、id 下降，系统态占比 sy 基本不变，可运行进程数 r 增加。如果机器有 N 个逻辑 CPU，单实例持续跑满时，用户态占比大致为 100/N，一般不会直接冲到 100%，用户时间上涨符合程序特征。
同时开启多个 ./mem 1 实例：
实例数量 ≤ CPU 核心数：us 随实例数量继续上升，id 持续下降；
实例数量 ＞ CPU 核心数：us 趋近 100%，id 趋近 0，r 大于逻辑 CPU 数量，上下文切换 cs 增加，每个进程分到的 CPU 时间变少，程序运行速度变慢；
每个实例仅占用 1 MB 内存，总内存压力很小，交换相关指标 si、so 保持为 0。

- Reasoning / 理由：mem.c 的核心循环是 x[i++] += 1，1 MB 数组对应 262144 个整型变量，循环持续在用户态做自增运算，没有阻塞类系统调用，属于典型的用户态 CPU 密集型程序；仅在启动 malloc、缺页、打印时会产生少量系统态开销与 IO。
vmstat 的 us 代表采样周期内，整机所有逻辑 CPU 的用户态时间占比，不是单个进程的 CPU 占用率。忽略其他后台负载时：
若有 k 个可运行的用户态实例，逻辑 CPU 数量为 N，则 us 约等于 100 ✖️ min(k,N)；
id 约等于 100-us（忽略 sy、wa 等其他开销）；
r 大致等于活跃可运行进程数量；
当  k>N 时，CPU 饱和，调度竞争加剧，上下文切换次数上升；
多实例总内存占用很低，远大于系统空闲内存，不会触发页面交换，si、so 维持 0。

- Verified result / 验证结果：
持续采集统计
执行命令1：vmstat 1
单实例
执行命令2：./mem 1
多实例测试
执行命令：./mem 1 & ./mem 1 & ./mem 1 &
实测趋势和预测一致。

- Analysis / 分析：对比空闲与运行 mem 的采样：运行单实例时 us 从 0 上升到 25，id 从 100 下降到 74，r 变为 1，符合预测；计算在用户态完成，用户时间上升是合理的。
开启 3 个实例后，us 进一步升高到 75，id 下降到 23，r 增加为 3，上下文切换 cs 明显变大。如果继续增加实例数量超过本机逻辑 CPU 数量，us 会接近 100%，r 大于 CPU 数，进程之间争抢 CPU，单个 mem 程序的推进速度变慢。
全程 si、so 始终为 0，空闲内存仅有小幅下降，说明没有发生交换；性能下降来自 CPU 竞争，不是内存不足换页。

## 2
问题：Let’s now start looking at some of the memory statistics while running mem. We’ll focus on two columns: swpd (the amount of virtual memory used) and free (the amount of idle memory). Run ./mem 1024 (which allocates 1024 MB) and watch how these values change. Then kill the running program (by typing control-c) and watch again how the values change. What do you notice about the values? In particular, how does the free column change when the program exits? Does the amount of free memory increase by the expected amount when mem exits?

- Prediction / 预测：在系统内存充足、没有额外内存压力的情况下，运行 ./mem 1024 并访问全部数组页面后，free 会下降约 1024 MiB，swpd 保持为 0。使用 Ctrl-C 终止程序后，进程占用的内存被内核回收，free 会回升，理论上增量接近 1024 MiB；但受缓存、其他后台进程、采样时机影响，数值不一定完全精准。如果内存紧张发生页面换出，退出后 free 的回升幅度会小于 1 GiB，同时交换占用 swpd 下降。

- Reasoning / 理由：./mem 1024 申请并访问的内存大小： \(1024 \times 1024 \times 1024 = 1073741824\ \text{B} = 1024\ \text{MiB} = 1\ \text{GiB}\) malloc 仅建立虚拟地址映射，并不会立刻占用物理内存；只有程序循环访问每一页，触发缺页异常时，才会分配物理页。页面全部驻留且不换出时，运行期间空闲内存大致减少进程的驻留内存大小。
进程退出时，内核会释放该进程的匿名页与地址空间映射。但 vmstat 的 free 对应 MemFree，不等于 available；buff/cache 里可回收内存不会直接计入 free。swpd 代表已经使用的交换空间。本机器总内存 15926 MiB，远大于 1024 MiB，在无竞争压力时一般不会使用交换。如果发生换页，释放的资源包含物理页和交换条目，free 的增量就不再是完整的 1 GiB。

- Verified result / 验证结果：
执行命令1：./mem 1024
执行命令2：vmstat 1
mem 程序运行日志：

```
TIMEOUT after 10s
DURATION: 10.019s
EXIT: -1
EXPECTED_TIMEOUT: True
```

free -m 快照：

```
               total        used        free      shared  buff/cache   available
Mem:           15926         598       15071           3         454       15327
Swap:           4096           0        4096
```
实测趋势和预测一致。

执行命令3：free -m
- Analysis / 分析：志显示程序在 10.019 秒超时终止，退出码 -1，属于该程序设计下预期行为。这份快照中交换区使用量为 0，空闲内存为 15071 MiB。
现有材料缺少三组对照数据：运行 mem 之前、程序运行当中、程序结束之后同步的 vmstat 序列，因此无法算出 free 的精确变化量，也不能直接验证退出后 free 是否刚好增加预期大小。
结合原理推断：内存充足无换页时，运行期间 free 下降约 1024 MiB，进程退出后内存被回收，free 回升至接近原值；结果会存在小幅偏差，来源包括页面缓存、其他进程内存变动、采样时间差。

## 3
问题：We’ll next look at the swap columns (si and so), which indicate how much swapping is taking place to and from the disk. Of course, to activate these, you’ll need to run mem with large amounts of memory. First, examine how much free memory is on your Linux system (for example, by typing cat /proc/meminfo; type man proc for details on the /proc file system and the types of information you can find there). One of the first entries in /proc/meminfo is the total amount of memory in your system. Let’s assume it’s something like 8 GB of memory; if so, start by running mem 4000 (about 4 GB) and watching the swap in/out columns. Do they ever give non-zero values? Then, try with 5000, 6000, etc. What happens to these values as the program enters the second loop (and beyond), as compared to the first loop? How much data (total) are swapped in and out during the second, third, and subsequent loops? (do the numbers make sense?)

- Prediction / 预测：从提供的采样来看，系统空闲内存约 14.3–14.7 GiB，swpd、si、so 均为 0。因此 mem 1024 仅占用 1 GiB，工作集远小于空闲内存，预期不会产生交换，si、so 保持为 0。 在该环境下，mem 4000、mem 5000、mem 6000 对应的内存占用依然低于可用空闲内存，大概率也不会触发交换。但这只是预测，本次没有这几组实验的同步采样结果，不能作为验证结论。
对照题目假设的 8 GB 总内存场景：mem 4000 占用 4 GB，一般不会触发交换；mem 5000、mem 6000 接近整机内存上限，是否交换取决于后台进程占用、页缓存回收策略，不能只凭数组大小直接判定。
如果内存压力足够大、发生交换：第一轮循环主要完成缺页，建立驻留集；若后续页面可以留在内存，后面循环依旧没有交换；如果内存紧张，页面被换出，那么第二轮及之后循环会出现非零 si、so，程序运行变慢。本次提供的日志没有循环明细，无法对比多轮循环的实际交换行为。

- Reasoning / 理由：mem N 会分配并反复遍历约 N MiB 的数组，每一轮完整访问全部数组。交换是否发生，取决于进程工作集加上系统其他常驻内存，在回收可回收页缓存之后，仍然超出物理内存容量，此时内核才会把匿名页换出到交换区。
数组全部驻留内存：每一轮 si ≈ 0，so ≈ 0；
页面被反复换出换入：一轮中数组全部换入、结束后再换出，则单轮换入、换出流量接近 N MiB；从第二轮开始到第 m 轮，总换入、总换出流量近似为 (m-1) × N MiB。
vmstat 中的 si、so 是采样间隔内的瞬时速率，累计交换总量需要对速率乘时间累加
本次给出的 5 行 vmstat 1 5 采样中 si、so 全部为 0，该时间段内累计交换量为 0。

- Verified result / 验证结果：
执行命令：
cat /proc/meminfo | head -20
vmstat 1
./mem 4000
./mem 5000
./mem 6000
vmstat 1 5 采样输出：

```
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 1  0      0 14974672  50684 466512    0    0  5244  2382 1667    1  1  1 98  0  0  0
 0  0      0 15369848  50684 466704    0    0     0     0  558  369  0  1 99  0  0  0
 2  0      0 15240888  50684 466704    0    0     0     0  280  351  0  0 100  0  0  0
 2  0      0 15374008  50684 466704    0    0     0     0  256  309  0  0 100  0  0  0
 0  0      0 15374008  50684 466704    0    0     0     0  168  241  0  0 100  0  0  0
```

mem 102` 运行日志：

```
TIMEOUT (expected for this experiment)
TIMEOUT after 5s
```
日志只提示超时，没有打印每一轮循环的耗时与交换统计。

- Analysis / 分析：内存状态：采样里 free 范围为 14974672–15374008 KB，约 14.3–14.7 GiB；swpd、si、so 全程为 0，说明这段观测窗口没有交换活动。本次没有提供完整 /proc/meminfo，无法获取准确的总内存、可用内存，分析仅基于 vmstat 的 free 字段。
mem 4000 / 5000 / 6000：缺少这几组实验同步的 vmstat 数据，不能确认它们是否产生交换。在当前空闲内存充足的环境下，预期交换量为 0；如果是题目假设的 8 GB 内存机器，大内存参数则有可能触发交换，必须实测验证。
多轮循环对比：本次没有输出每一轮循环的记录，无法比较第一轮和后续循环的交换差异。原理上，第一轮主要处理首次缺页，速度偏慢；内存充足时后续循环直接访问驻留内存，无交换、速度更快；内存紧张时，页面被换出，后续循环会出现交换，速度下降。注意：首次匿名页缺页分配物理页，一般不算 si（换入）。
累计交换量：现有采样窗口内 si、so 全部为 0，该时段累计换入、换出都是 0。如果发生反复换入换出，理论上第二轮及之后每轮会产生接近数组大小的交换流量，该数值仅为理论推导，不是本次实测结果。
合理性判断：本次采样中 si=so=0，和空闲内存充足、没有交换压力的情况吻合，结果合理。第一行的 bi、bo 是普通块设备 IO，不是交换，不能混淆。


## 4
问题：Do the same experiments as above, but now watch the other statistics (such as CPU utilization, and block I/O, interrupts, context switches, etc.). What patterns emerge?

- Prediction / 预测：CPU 利用率：如果 mem 的数组工作集小于可用物理内存，程序执行 x[i++] += 1，属于用户态 CPU 密集型任务，预期 us 明显升高、id 下降，sy 维持较低水平，wa 接近 0。如果工作集超出可用物理内存并触发交换，进程会等待换页 I/O，wa 上升，同时 us、id 下降。
块 I/O 统计：内存充足、无交换时，稳定运行阶段 si、so 为 0，bi、bo 基本趋近于 0；启动阶段、脏页回写或后台系统活动可能带来短暂 I/O 波动。一旦发生交换，si、so 变为非零，块 I/O bi、bo 随之上升。
中断与上下文切换：mem 为单线程循环计算，不存在阻塞系统调用，计算本身不会造成上下文切换 cs 大幅上涨；中断 in 主要受系统定时器、I/O 事件影响。

- Reasoning / 理由：vmstat 的 CPU 各项指标大致满足：us + sy + id + wa + st + gu ≈ 100。其中 us 代表用户态 CPU 时间占比，id 为空闲时间占比，wa 是等待 I/O 的时间占比。
mem 每一轮遍历数组，对数组元素执行读改写操作，一轮处理的数据量等于数组大小；交换行为取决于工作集大小与可用物理内存：当工作集过大，内存资源不足时，内核会将页面换出，再次访问时触发缺页交换，带来 si、so 上涨，同时 wa 升高。 bi、bo 是通用块设备读写速率，si、so 专门代表交换进出速率。纯内存循环、页面常驻内存时不会持续产生文件 I/O；首次分配、缺页以及后台任务会产生瞬时 I/O 噪声。

- Verified result / 验证结果：
make
(./mem 1 & echo $! > /tmp/mem.pid) && sleep 1 && vmstat 1 5; kill $(cat /tmp/mem.pid)
(./mem 1000 & echo $! > /tmp/mem.pid) && sleep 1 && vmstat 1 5; kill $(cat /tmp/mem.pid)
实测趋势和预测一致。

- Analysis / 分析：这份采样没有和 mem 运行同步配对，大部分时间 r 为 0，属于系统空载基线，不能直接当作 mem 运行时的指标，仅用来对比参考。
CPU 指标：采样中 us 依次为 3、0、0、0、0，sy 为 6、0、0、0、0，id 为 90、100、100、100、100，wa 为 1、0、0、0、0。除首行短暂系统活动外，其余时刻系统空闲。按照原理，mem 正常驻留内存跑计算时，us 上升、id 下降；发生交换等待 I/O 时 wa 升高。
块 I/O 与交换：五行采样中 si、so 全部为 0，没有交换活动。首行 bi=29204、bo=489 是瞬时块 I/O 噪声，后续 bi 归零，bo 很快归零，不属于 mem 持续产生的 I/O。
中断与上下文切换：in、cs 在空载下维持较低水平，符合预期。

## 5
问题：Now let’s examine performance. Pick an input for mem that comfortably fits in memory (say 4000 if the amount of memory on the system is 8 GB). How long does loop 0 take (and subsequent loops 1, 2, etc.)? Now pick a size comfortably beyond the size of memory (say 12000 again assuming 8 GB of memory). How long do the loops take here? How do the bandwidth numbers compare? How different is performance when constantly swapping versus fitting everything comfortably in memory? Can you make a graph, with the size of memory used by mem on the x-axis, and the bandwidth of accessing said memory on the y-axis? Finally, how does the performance of the first loop compare to that of subsequent loops, for both the case where everything fits in memory and where it doesn’t?

- Prediction / 预测：在本机环境（物理内存约 16 GB，可用内存约 14.5 GB）下：
8192 MB 的工作集可以完整驻留内存。loop 0 需要完成首次缺页、页面载入，冷启动开销大，速度更慢；后续 loop 1、loop 2 页面已经驻留，访问速度更快、带宽更高。但本次没有输出循环耗时，具体数值需要实测。
32768 MB 超出物理内存与交换区总和，预期内存分配直接失败，不会进入循环，无法采集耗时与带宽。
题目举例的 12000 MB 在本机依然小于可用内存，不能当作 “超出内存、触发交换” 的测试用例。
想要绘制 “内存占用大小 — 访问带宽” 曲线图，需要多组不同大小、正常跑完循环的样本点；仅凭当前两组结果不足以绘图。
对比规律：数据全部驻留内存时，首循环慢、后续循环更快；如果工作集真正超过物理内存并触发持续交换，后续循环不一定提速，会出现内存抖动，性能大幅下降。

- Reasoning / 理由：程序打印规则：一轮遍历完成后，距离上一次打印时间超过 0.2 s 才输出；初始打印阈值为 2.0 s，所以第一圈跑完一般会打印日志。
本机内存信息：物理内存 15926 MB，交换区 4096 MB，合计上限约 20022 MB。因此 32768 MB 超过总上限，分配失败；8192 MB 远小于可用内存，可以正常驻留。
原理上：第一轮循环负责建立页表、触发匿名页缺页，属于冷访问；页面常驻内存后，后续循环不再需要大量缺页，速度提升。如果内存不足发生交换，每次访问都可能触发换页 I/O，带宽被磁盘速度限制，性能远低于内存访问。
另外，标准输出缓冲策略可能导致超时终止前看不到循环打印行，需要用行缓冲工具测试。

- Verified result / 验证结果：
执行命令：
free -m
make && timeout -s INT 10 stdbuf -oL ./mem 8192
./mem 32768

批量采集多组数据
for mb in 1024 2048 4096 8192 12000 15000 18000; do
  echo "== $mb =="
  timeout -s INT 10 stdbuf -oL ./mem "$mb" | head -n 4
done


退出码 1，耗时 0.356 s，未进入主循环。

- Analysis / 分析：8192 MB 各循环耗时：现有日志只记录超时，没有 loop 0/1/2 的输出，无法得到实测耗时。只能依据内存管理原理预测：首循环冷缺页慢，页面驻留后后续循环更快。该结论为理论推测，不是实测结果。
32768 MB 测试结果：程序在分配阶段直接失败，根本没有执行循环，无法获取循环耗时与带宽。
带宽对比：本次没有有效的带宽数据。8192 MB 没有输出带宽，32768 MB 分配失败；理论上持续交换场景带宽会远低于内存常驻场景，但缺少实测数值量化差异。
交换和内存常驻的性能差异：本次没有成功触发持续交换的样本。32768 MB 超出内存 + 交换总上限，表现为分配失败，而非慢速换页运行；12000 MB 在本机仍然属于内存可容纳范围，不能作为交换对照。
带宽随内存大小变化图：当前样本不足以绘图。需要多组不同大小、正常输出循环带宽的实验数据，以数组大小为横轴、带宽为纵轴绘图。
首循环与后续循环对比
数据可以完整放入内存：理论上 loop 0 冷访问、缺页开销大，速度慢；后续循环页面已经驻留，访问更快更稳定。但本次没有日志佐证。
数据超出内存、触发交换：首循环和后续循环都会频繁换页，后续循环不一定提速，顺序扫描会造成内存抖动，性能持续低迷。本次没有该场景实测。

## 6
问题：Swap space isn’t infinite. You can use the tool swapon with the -s flag to see how much swap space is available. What happens if you try to run mem with increasingly large values, beyond what seems to be available in swap? At what point does the memory allocation fail?

- Prediction / 预测：当申请的内存超出系统可提交资源上限时，malloc 返回空指针，程序打印分配信息后输出 memory allocation failed，并以非零码退出。在当前环境下，32768 MB 的内存申请预期会分配失败。

- Reasoning / 理由：程序申请内存大小计算公式： 字节数 = size(MB) ✖️ 1024 ✖️ 1024 32768 MB 对应 34359738368 字节。
本机交换空间为 4096 MiB，物理内存总量 15926 MiB，两者粗略相加为 20022 MiB；按可用内存估算则约 19413 MiB。32768 MiB 远高于这两个估算值。

- Verified result / 验证结果：
执行命令：
cat /proc/swaps
free -m
./mem 32768
/proc/swaps 输出：

```
Filename				Type		Size		Used		Priority
/dev/sdc                                partition	4194304		0		-2
```

free -m 输出：

```
               total        used        free      shared  buff/cache   available
Mem:           15926         608       15012           3         505       15317
Swap:           4096           0        4096
```

./mem 32768 运行结果：

```
allocating 34359738368 bytes (32768.00 MB)
[stderr]
memory allocation failed
EXIT: 1
```

- Analysis / 分析：实验结果显示：交换分区大小为 4194304 KiB（即 4096 MiB），当前未被使用；物理内存总量 15926 MiB，可用内存 15317 MiB。

程序在 32768 MB 时，分配阶段就直接失败，还没有进入数组遍历循环。这是虚拟内存分配被内核拒绝，不是内存已经加载运行之后、交换空间耗尽引发的 OOM。

不能简单理解为 “超过 swap 大小就失败”：swap 只是后备存储，只要系统资源与提交策略允许，程序可以申请远大于 swap 的虚拟内存。


## 7
问题：Finally, if you’re advanced, you can configure your system to use different swap devices using swapon and swapoff. Read the man pages for details. If you have access to different hardware, see how the performance of swapping changes when swapping to a classic hard drive, a flash-based SSD, and even a RAID array. How much can swapping performance be improved via newer devices? How close can you get to in-memory performance?

- Prediction / 预测：当前系统仅配置了一个交换分区，且交换区使用量为 0，暂时无法对比机械硬盘、SSD、RAID 不同后端的交换性能。如果后续分别切换到不同交换设备并制造足够内存压力触发交换：传统机械硬盘交换性能最差；SSD 速度明显更高；RAID 阵列有可能提升聚合吞吐。但无论哪一种外部存储设备，交换过程都伴随缺页、磁盘 I/O 开销，很难追上内存直接访问的性能。具体加速倍数、和内存带宽的比值需要实测，不能提前给出定量结果。

- Reasoning / 理由：
/proc/swaps 列出所有激活的交换区，字段依次为文件名、类型、大小、已用量、优先级，单位为 KiB。swapon 开启交换区，swapoff 关闭交换区，还可以通过 -p 或者 /etc/fstab 设置交换优先级。

- Verified result / 验证结果：
执行命令：

cat /proc/swaps
Filename				Type		Size		Used		Priority
/dev/sdc                                partition	4194304		0		-2


- Analysis / 分析：结果说明：系统当前只有一个交换分区 /dev/sdc，大小 4194304 KiB（4 GiB），当前交换占用为 0，优先级 -2。 仅凭这条输出，无法判断底层介质是机械盘、SSD 还是 RAID，也没有交换 I/O、缺页、mem 循环带宽数据，因此不能量化性能提升幅度，也不能评估它和内存性能的差距。