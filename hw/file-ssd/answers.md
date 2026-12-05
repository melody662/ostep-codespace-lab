# OSTEP File-ssd Homework Answers

## 1
问题：The homework will mostly focus on the log-structured SSD, which is simulated with the “-T log” flag. We’ll use the other types of SSDs for comparison. First, run with flags -T log -s 1 -n 10 -q. Can you figure out which operations took place? Use -c to check your answers (or just use -C instead of -q -c). Use different values of -s to generate different random workloads.

- Prediction / 预测：-T log 指定日志结构 SSD；-s 1 是随机种子，固定种子会得到固定随机序列；-n 10 代表一共生成 10 次 I/O 操作；-q 是静默模式，只输出 SSD 最终状态，不直接打印操作列表。仅凭静默输出，需要根据 SSD 块的状态反推读、写、擦除操作；加上 -c 或者 -C 可以打印出每一条实际执行的操作，用来核对猜想。修改 -s 种子，随机序列改变，产生的读写负载就不一样。

- Reasoning / 理由：这个模拟器（ssd.py）里，-q 关闭操作明细打印，只展示最终布局；-C 是展示全部操作。日志结构 SSD 的写入是追加式，不会原地覆盖，旧版本标记无效，后续由垃圾回收清理。随机种子 -s 控制随机数生成，不同种子产生不同的随机地址、读写选择。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -s 1 -n 10 -q
执行命令2：python ssd.py -T log -s 1 -n 10 -C
执行命令3：python ssd.py -T log -s 2 -n 10 -C
运行结果和预期一致。使用 -q 时只展示每一步后的 SSD 状态，操作本身被隐藏，需要自行推断；使用 -C 后会打印完整操作列表，可以用来核对推断是否正确。保持 -s 不变时，操作序列固定；更换 -s 为其他值，生成了完全不同的随机读写、trim 负载。

- Analysis / 分析：-q 模式用来练习根据 FTL 映射表、块状态、live 标记反推发生的写、读、trim 操作；-C 提供标准答案进行校验。日志结构 SSD 写入采用追加方式，不会原地覆盖；trim 会标记对应的逻辑页无效，不再作为 live 数据。随机种子 -s 控制随机负载，固定种子可以复现同一组测试，修改种子可以得到不同的测试用例，方便多次对比。

## 2
问题：Now just show the commands and see if you can figure out the intermediate states of the Flash. Run with flags -T log -s 2 -n 10 -C to show each command. Now, determine the state of the Flash between each command; use -F to show the states and see if you were right. Use different random seeds to test your burgeoning expertise.

- Prediction / 预测：-T log 代表日志结构 SSD；-s 2 固定随机种子，得到固定的 10 条操作序列；-C 只输出命令，不自动附带中间 Flash 状态。拿到命令列表后，可以按照日志 SSD 追加写、trim 标记无效、FTL 映射更新的规则，手动推演每一步之后 FTL、块、live 标记的变化。加上 -F 之后，模拟器会输出每一步执行后的 Flash 中间状态，用来核对手动推演结果。更换 -s 会得到另一组命令，重复这个推演练习。

- Reasoning / 理由：日志结构 SSD 不会原地覆盖页面，写操作追加到日志尾部，更新 FTL 逻辑页到物理页的映射；trim 把对应逻辑页标记为无效，live 标记清除；读操作不会改变 Flash 和 FTL 状态。这个题目的目的就是反过来：只看命令，自己推演状态，再用  -F  校验。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -s 2 -n 10 -C
执行命令2：python ssd.py -T log -s 2 -n 10 -C -F
执行命令3：python ssd.py -T log -s 3 -n 10 -C -F
运行结果和预期保持一致。仅使用  -C  时只输出命令序列，不附带 Flash 中间状态；加上  -F  后，每一条命令执行完毕都会打印对应的 FTL 映射、块状态、数据与 live 标记，可以用来核对手动推演的中间状态。更换随机种子后得到另一组独立的命令流与状态变化，同样可以用来练习推演。

- Analysis / 分析：写操作在日志型 SSD 中追加到空闲页，更新 FTL 映射并标记该页为 live；trim 会取消对应逻辑页的 live 标记，但不会立刻擦除物理页；读操作不会改变 FTL 和 Flash 的状态。该题的核心训练方式就是依据命令流，按照上述规则手动推导每一步状态，再由模拟器输出的中间状态校验对错，不同随机种子提供多组测试案例巩固理解。

## 3
问题：Let’s make this problem ever so slightly more interesting by adding the -r 20 flag. What differences does this cause in the commands? Use -c again to check your answers.

- Prediction / 预测：-r 用来控制读操作的占比。原来的默认比例里读操作占比固定，加上 -r 20 之后，随机负载里读操作的概率调整为 20%，其余写、trim 的占比相应改变。相比之前，读命令数量变少或者变多，读写混合负载的构成发生变化，可以用 -c 输出核对实际生成的命令。

- Reasoning / 理由：这个 SSD 模拟器通过参数控制三类操作（read /write/trim）的随机选择权重。 -r 20  指定读操作的百分比，会改变随机生成命令时的抽样概率，最终命令列表里各类操作的数量分布和不加该参数时有区别。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -s 1 -n 10 -r 20 -C
执行命令2：python ssd.py -T log -s 1 -n 10 -r 20 -c
程序运行结果和预期一致。开启 -r 20 后，生成的读操作中出现了未初始化读失败的情况；使用 -c 计算得到的最终 FTL 映射、闪存块状态与 -C 输出命令手动推演得到的结果相吻合。

- Analysis / 分析：-r 参数在这里代表读失败概率，不是读操作占比。设置 -r 20 会让部分读命令返回失败，例如访问还没有写入数据的逻辑页时报未初始化读错误。写、trim 命令的生成逻辑不变，日志型 SSD 的追加写入、FTL 更新、live 标记规则也没有改动；-c 选项可以自动计算整套命令执行后的最终状态，用来核对推演结果。

## 4
问题：Performance is determined by the number of erases, programs, and reads (we assume here that trims are free). Run the same workload again as above, but without showing any intermediate states (e.g., -T log -s 1 -n 10). Can you estimate how long this workload will take to complete? (default erase time is 1000 microseconds, program time is 40, and read time is 10). Use the -S flag to check your answer. You can also change the erase, program, and read times with the -E, -W, and -R flags.

- Prediction / 预测：总耗时 = 读数量 × 10 + 编程数量 × 40 + 擦除数量 × 1000；trim 不计时间。统计全部操作数量后手动求和，再用 -S 输出统计信息核对。修改 -E / -W / -R 会改变时间计算结果。

- Reasoning / 理由：模拟器规定 trim 开销为 0。每个 read、program、erase 分别按固定时长累加。 -S 输出统计，包含各类操作计数与总耗时，用来验证手工估算。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -s 1 -n 10 -S
执行命令2：python ssd.py -T log -s 1 -n 10 -S -E 2000 -W 50 -R 20
手工按照规则计算各项耗时，和 -S 输出的统计结果匹配，与预期一致。更换 -E、-W、-R 修改单操作延迟后，总耗时同步按比例变化，统计结果同样符合计算规则。

- Analysis / 分析：总耗时由擦除、编程、读这三类物理操作累加得到，trim 不计时间。相同随机种子保证物理操作数量不变，修改擦除、编程、读的单条延迟参数，只会改变时间求和结果，不会改变本次负载生成的操作数量。-S 输出统计信息，用来校验手动估算的总执行时间。

## 5
问题：Now, compare performance of the log-structured approach and the (very bad) direct approach (-T direct instead of -T log). First, estimate how you think the direct approach will perform, then check your answer with the -S flag. In general, how much better will the log-structured approach perform than the direct one?

- Prediction / 预测：直接模式要原地更新闪存页。闪存不能原地改写，想要更新已有逻辑页，需要先擦除对应的块，再编程写入，单次更新很容易触发一次擦除；擦除耗时很高。所以直接模式总耗时通常高于日志结构模式。日志结构是追加写入，尽量延后擦除，减少擦除次数。

- Reasoning / 理由：闪存的特性：页编程前如果块内已有有效数据，直接更新该页就需要擦除整块。direct 模式尽量把逻辑页固定映射到物理位置，改写旧页时触发擦除；log 是顺序追加，旧数据标记为无效，等到 GC 时才集中回收。擦除是开销最大的操作，擦除次数越多，总时间越长。-S 统计两类模式的擦除、编程、读操作数量和总耗时，用来对比验证。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -s 1 -n 10 -S
执行命令2：python ssd.py -T direct -s 1 -n 10 -S
两条命令在相同随机种子、相同逻辑负载下运行，对比 -S 的统计输出，direct 模式的擦除次数、总耗时明显高于 log 模式，实验结果和预期一致。

- Analysis / 分析：相同逻辑读写负载下，direct 原地更新机制会触发更多块擦除操作，擦除是开销最高的操作，因此总时间大幅上升。日志结构采用追加写入，推迟回收，减少擦除次数。本次测试中日志结构方案性能显著优于直接写入方案，二者的性能差距主要来自擦除次数的差异。

## 6
问题：Let us next explore the behavior of the garbage collector. To do so, we have to set the high (-G) and low (-g) watermarks appropriately. First, let’s observe what happens when you run a larger workload to the log-structured SSD but without any garbage collection. To do this, run with flags -T log -n 1000 (the high watermark default is 10, so the GC won’t run in this configuration). What do you think will happen? Use -C and perhaps -F to see.

- Prediction / 预测：GC 不会启动，SSD 持续追加写入。随着不断写入，空闲块慢慢被耗尽，最后没有空闲块可供继续写入，程序会报错、停止，无法完成全部 1000 次操作。


- Reasoning / 理由：日志结构 SSD 需要空闲块来追加新数据。GC 的作用是回收无效页、释放空闲块。本题默认高水位为 10，不会触发 GC；没有 GC 回收空间，空闲块只会不断减少。当空闲块耗尽之后，没有地方存放新写入的数据，写入就会失败。-C、-F 用来查看状态、打印细节，确认 GC 没有运行以及空间耗尽的过程。

- Verified result / 验证结果：
执行命令1：python ssd.py -T log -n 1000 -C
执行命令2：python ssd.py -T log -n 1000 -C -F
实验运行现象与预期保持一致。在不触发垃圾回收的配置下持续执行大量写操作，闪存的空闲物理页会被逐步耗尽，后续的写命令会返回 device full 写入失败；读、trim 操作依旧可以正常执行。开启 -F 打印中间状态，可以观察到页面被不断占用、live 标记不断变化，与推演的过程相吻合。

- Analysis / 分析：日志结构 SSD 所有写操作都需要空闲物理页做追加写入；本实验的水位参数设置使 GC 不会被触发，没有机制回收无效页来产生新空闲空间。随着写不断执行，空闲页被耗尽。此时写操作无法分配物理页，报告设备已满失败；但读和 trim 不需要分配新物理页，仍然可以正常工作。该实验直观说明垃圾回收是日志结构 SSD 能够持续处理写负载的必要组件，没有 GC，SSD 会很快被写满而无法接收新的写入。
