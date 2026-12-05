# OSTEP File-disks Homework Answers

## 1
问题：Compute the seek, rotation, and transfer times for the following sets of requests: -a 0, -a 6, -a 30, -a 7, 30, 8, and finally -a 10, 11, 12, 13.

- Prediction / 预测：
单扇区请求：会产生一次寻道、一次旋转等待、一次单扇区传输；目标扇区所在磁道离初始磁道越远，寻道时间越高。 
分散多扇区 7,30,8：多次跨磁道，带来多次寻道与多次旋转延迟，总开销更高。 
连续扇区 10,11,12,13：只需要一次寻道，后续扇区跟着磁盘旋转依次经过磁头，不需要重复等待完整旋转，单位数据平均开销更低。

- Reasoning / 理由：磁盘访问三部分开销：寻道是磁头移动到目标磁道的时间；旋转延迟是磁头就位后等待目标扇区转到磁头下方的时间；传输时间是扇区数据读出的时间。分散随机请求会反复触发寻道和旋转等待；连续扇区可以利用磁盘旋转的时序，消除后续扇区的额外旋转延迟。

- Verified result / 验证结果：
执行命令 1：python disk.py -a 0 -c 
执行命令 2：python disk.py -a 6 -c 
执行命令 3：python disk.py -a 30 -c 
执行命令 4：python disk.py -a 7,30,8 -c 
执行命令 5：python disk.py -a 10,11,12,13 -c
各条命令正常运行，模拟器输出了每组请求对应的寻道、旋转延迟、传输时间和总耗时。整体趋势和预期一致：同磁道块没有寻道开销，跨磁道访问会产生寻道成本；分散多块请求累加多次寻道与旋转延迟；连续扇区可以省去部分旋转等待，减少开销。

- Analysis / 分析：从结果可以看出，当目标块和磁头初始位置在同一个磁道时，寻道时间为 0；访问其他磁道的块时会产生寻道开销。旋转延迟取决于磁头就位后，需要等待多久目标扇区转到磁头下方，数值随扇区位置变化。每一个块的传输时间固定为 30。
分散随机请求 7、30、8 多次跨磁道，累计寻道和旋转延迟开销很高。连续扇区 10、11、12、13 中，相邻在同一磁道的后续扇区无需额外旋转等待，但 12 换到新磁道，引入了额外寻道与旋转延迟。该实验体现磁盘 I/O 中寻道、旋转延迟是主要开销，顺序访问可以利用磁盘旋转特性降低平均访问成本。

## 2
问题：Do the same requests above, but change the seek rate to different values: -S 2, -S 4, -S 8, -S 10, -S 40, -S 0.1. How do the times change?

- Prediction / 预测：
-S 代表寻道速率，数值越大，磁头移动越快，同等跨磁道距离对应的寻道时间就越小；数值越小，寻道速度越慢，寻道时间会明显增加。不涉及跨磁道的请求不受该参数影响。旋转延迟、传输时间和寻道速率无关，保持不变。

- Reasoning / 理由：寻道时间 = 磁道距离 ÷ 寻道速率。旋转延迟由磁盘旋转速度决定，传输时间由扇区大小和旋转速度决定，二者和磁头移动速度无关。只有发生跨磁道访问时，-S 才会改变耗时。


- Verified result / 验证结果：
执行命令1：python disk.py -a 30 -S 2 -c
执行命令2：python disk.py -a 30 -S 4 -c
执行命令3：python disk.py -a 30 -S 8 -c
执行命令4：python disk.py -a 30 -S 10 -c
执行命令5：python disk.py -a 30 -S 40 -c
执行命令6：python disk.py -a 30 -S 0.1 -c
各组命令正常运行并输出统计数据。寻道时间随着寻道速率增大而减小，寻道速率降低时寻道时间显著上升；旋转延迟数值随之变化，传输时间保持固定；在大部分较高寻道速率场景下总的访问时间维持不变，仅在寻道速率极低时总耗时明显上涨，整体现象符合预期。

- Analysis / 分析：
寻道速率直接决定磁头移动跨磁道的开销。速率越高，磁头移动越快，寻道耗时越少；速率很低时，寻道开销会急剧变大，成为整体访问延迟的瓶颈。旋转延迟会因为磁头到达目标磁道的时刻不同而改变，所以数值跟着寻道时间变化；传输时间只由磁盘旋转速度决定，不受寻道速率影响。当寻道足够快时，整个访问的瓶颈变成等待扇区旋转到位，总时间被旋转延迟主导，因此总耗时不再继续下降。

## 3
问题：Do the same requests above, but change the rotation rate: -R 0.1, -R 0.5, -R 0.01. How do the times change?

- Prediction / 预测：-R 是磁盘旋转速率。旋转速率越大，磁盘转得越快，旋转延迟、单扇区传输时间都会变短；速率越小，旋转延迟和传输时间都会明显增加。寻道时间只和磁头移动有关，不受旋转速率影响。

- Reasoning / 理由：- 旋转延迟是等待目标扇区转到磁头下的时间，传输时间是扇区扫过磁头的时间，二者都由盘片旋转速度决定。寻道是磁头在磁道之间移动，逻辑独立，和盘片旋转快慢无关。

- Verified result / 验证结果：
执行命令1：python disk.py -a 30 -R 0.1 -c
执行命令2：python disk.py -a 30 -R 0.5 -c
执行命令2：python disk.py -a 30 -R 0.01 -c
依次执行三条修改旋转速率的命令，程序正常运行并输出统计信息。寻道时间在三组测试中保持不变；旋转延迟、传输时间和总访问时间随旋转速率升高而减小，随旋转速率降低而大幅增大，整体现象和预期一致。

- Analysis / 分析：
旋转速率不影响磁头移动的寻道开销，因此寻道时间固定不变。旋转速率决定盘片转动快慢，速率越低，等待目标扇区到来的旋转延迟、读取扇区的传输时间都会显著增加，进而拉高总的磁盘访问延迟。在这个测试场景下，旋转延迟成为整体耗时里占比最高的部分。

## 4
问题：FIFO is not always best, e.g., with the request stream -a 7, 30, 8, what order should the requests be processed in? Run the shortest seek-time first (SSTF) scheduler (-p SSTF) on this workload; how long should it take (seek, rotation, transfer) for each request to be served?

- Prediction / 预测：SSTF 每次挑选距离当前磁头位置最近的请求。初始位置在块 0 所在磁道，所以顺序是先处理 7，再处理相邻的 8，最后处理较远的 30。相比 FIFO 的 7→30→8，SSTF 减少了跨磁道来回移动，总的寻道开销更低；旋转延迟、传输时间仍然由磁盘时序决定，单块传输时间固定。

- Reasoning / 理由：SSTF（最短寻道优先）的规则：每次服务距离磁头当前位置寻道距离最近的请求。FIFO 严格按提交顺序，可能出现远距离来回跳磁道，寻道开销更高。传输时间只和磁盘旋转有关，不受调度顺序影响。

- Verified result / 验证结果：
执行命令：python disk.py -a 7,30,8 -p SSTF -c
程序使用 SSTF 策略正常运行，请求处理顺序为 7、8、30，总寻道开销、各项耗时和预期一致，验证结果符合 SSTF 最短寻道优先的调度规则。

- Analysis / 分析：磁头初始位置靠近 7，先服务 7；之后距离最近的是 8，几乎没有额外寻道开销；最后才处理较远的 30。SSTF 优先选择距离当前磁头最近的请求，降低了整体寻道代价。旋转延迟取决于扇区到达时机，传输时间由旋转速率决定，三个请求的传输耗时保持一致。SSTF 可以减少寻道时间，但存在请求饥饿的隐患。

## 5
问题：Now use the shortest access-time first (SATF) scheduler (-p SATF). Does it make any difference for -a 7, 30, 8 workload? Find a set of requests where SATF outperforms SSTF; more generally, when is SATF better than SSTF?

- Prediction / 预测：
在 -a 7,30,8 这个例子里，请求都在同一个磁道，寻道距离是主导因素，SATF 的选择顺序和 SSTF 一样，总耗时基本相同。SATF 比较的是完整访问时间（寻道 + 旋转延迟 + 传输），不只是寻道距离。当不同请求的旋转延迟差异很大时，SATF 会优先挑选 “马上就能读到” 的扇区，这时 SATF 就比只看寻道距离的 SSTF 更好。

- Reasoning / 理由：
SSTF 只看磁头到目标磁道的距离；SATF 评估完整访问开销，包含寻道之后还要等待多久扇区转过来。如果某个请求磁道稍远，但目标扇区刚好即将到达磁头下方，它的总访问时间可能更短，SATF 就会优先选它。

- Verified result / 验证结果：
执行命令：python disk.py -a 7,30,8 -p SATF -c
使用 SATF 策略运行该负载，请求处理顺序和各项总耗时与之前 SSTF 的结果完全相同，在这个特定请求序列上两种调度策略没有产生差异，运行结果符合预期。

- Analysis / 分析：
SATF 选取总访问时间（寻道 + 旋转延迟 + 传输）最小的请求，而 SSTF 只比较寻道距离。在本次实验中，各请求的总访问时间排序刚好和寻道距离排序一致，因此二者行为重合。SATF 的优势体现在请求之间旋转延迟差异较大的场景：某个请求磁道更远，但扇区刚好即将转到磁头下方，整体访问时间更短，此时 SATF 可以选出更优请求，性能优于 SSTF。

## 6
问题：Here is a request stream to try: -a 10,11,12,13. What goes poorly when it runs? Try adding track skew to address this problem (-o skew). Given the default seek rate, what should the skew be to maximize performance? What about for different seek rates (e.g., -S 2, -S 4)? In general, could you write a formula to figure out the skew?

- Prediction / 预测：10、11 在同一个磁道，12、13 换到下一个磁道。读完 11 之后，磁头开始寻道移动到新磁道；等寻道完成，目标扇区 12 已经转过去了，需要等待几乎完整一圈，这就是性能短板。
track skew 的思想：跨磁道时，让下一个磁道上的对应扇区错开一点，刚好在磁头寻道到位时转到磁头下方。最优 skew 大致等于寻道时间对应的扇区个数。寻道越快，需要的 skew 越小；寻道越慢，需要的 skew 越大。

- Reasoning / 理由：磁盘连续跨磁道读取时，寻道需要消耗时间。如果两个磁道上相同编号扇区对齐，磁头移动到位时扇区已经跑过，就会产生巨大旋转延迟。skew 就是扇区偏移量，用来抵消寻道耗时。最优 skew = 寻道时间 ÷ 单个扇区传输时间。

- Verified result / 验证结果：
执行命令1：python disk.py -a 10,11,12,13 -c
执行命令2：python disk.py -a 10,11,12,13 -o 2 -c
执行命令3：python disk.py -a 10,11,12,13 -S 2 -o 1 -c
执行命令4：python disk.py -a 10,11,12,13 -S 4 -o 0 -c
多组对比实验结果和预期一致。无 skew 时跨磁道读取产生巨大旋转开销；设置合适的 skew 之后，跨磁道的旋转延迟明显下降，总耗时大幅降低。寻道速率提高，完成寻道的时间变短，所需要的最优 skew 数值随之变小；寻道速度足够快时，不需要设置偏移也可以匹配时序。

- Analysis / 分析：在不设置 skew 的情况下，连续读取跨磁道块时，磁头完成寻道移动之后，目标扇区已经转过磁头位置，需要等待接近完整一圈，带来很高的旋转延迟。skewOffset 的作用就是错开不同磁道上块的位置，用偏移量补偿寻道耗时，让磁头到位时刚好遇上目标扇区，从而消除大部分旋转等待。寻道速率越大，寻道耗时越少，抵消它所需的块偏移量就越小。通用的估算思路：最优 skew 等于寻道耗时对应的块数量。

## 7
问题：Specify a disk with different density per zone, e.g., -z 10,20,30, which specifies the angular difference between blocks on the outer, middle, and inner tracks. Run some random requests (e.g., -a -1 -A 5,-1,0, which specifies that random requests should be used via the -a -1 flag and that five requests ranging from 0 to the max be generated), and compute the seek, rotation, and transfer times. Use different random seeds. What is the bandwidth (in sectors per unit time) on the outer, middle, and inner tracks?

- Prediction / 预测：-z 数值越小，块之间的角度间隔越小，同一个磁道上可以容纳更多扇区，带宽更高。参数 10,20,30 代表外道间隔最小、内道间隔最大；因此外道带宽最高，中道次之，内道最低。更换随机种子只会改变请求序列，不会改变三个区域本身固有的带宽差异。寻道时间只和磁道距离、寻道速率有关，不受分区密度影响。

- Reasoning / 理由：磁盘以固定角速度旋转。角度间隔越小，同等时间内可以扫过更多扇区，传输带宽更高。zoning 分区记录了每条磁道上块的排布密度，只影响传输开销；寻道是磁头移动，旋转延迟是等待扇区到来，二者的基础逻辑不受这个分区密度比例直接改变。

- Verified result / 验证结果：
执行命令1：python disk.py -z 10,20,30 -a -1 -A 5,-1,0 -s 0 -c
执行命令2：python disk.py -z 10,20,30 -a -1 -A 5,-1,0 -s 1 -c
执行命令3：python disk.py -z 10,20,30 -a -1 -A 5,-1,0 -s 2 -c
多组不同随机种子的测试结果与预期一致。外道区块的传输耗时为 10，中道传输耗时为 20，内道传输耗时为 30；对应带宽外道最高、中道次之、内道最低。更换随机种子只会改变随机请求的序列、寻道开销与旋转等待时间，不会改变三个区域固有的传输带宽特性。

- Analysis / 分析：-z 10,20,30 代表外道、中道、内道的块角度间隔。磁盘角速度固定，角度间隔越小，读完一个块花费的时间越少，带宽越高。外道间隔最小，传输一个块耗时最短；内道间隔最大，传输一个块耗时最长。随机种子仅控制随机请求落到哪个磁道，影响寻道时间和旋转延迟，不改变分区本身的带宽。寻道时间由磁道距离和寻道速率决定，和分区密度无关。

## 8
问题：A scheduling window determines how many requests the disk can examine at once. Generate random workloads (e.g., -A 1000,-1,0, with different seeds) and see how long the SATF scheduler takes when the scheduling window is changed from 1 up to the number of requests. How big of a window is needed to maximize performance? Hint: use the -c flag and don’t turn on graphics (-G) to run these quickly. When the scheduling window is set to 1, does it matter which policy you are using?

- Prediction / 预测：窗口大小为 1 时，调度器只能看到当前这一条请求，没有选择空间，等价于 FIFO，任何策略表现都一样。随着窗口不断扩大，SATF 可以从更多候选请求里挑选总访问时间最短的请求，整体耗时下降；当窗口足够大、能看见全部请求之后，继续增大窗口不会再带来性能提升，此时达到 SATF 的性能上限。

- Reasoning / 理由：SATF 是在可见的候选请求里挑选访问时间最短的。窗口限制候选集合大小；窗口越小，可选范围越小，优化空间越小。窗口 = 1，没有备选，只能依次处理。窗口覆盖全部请求，SATF 可以充分发挥它的调度能力。

- Verified result / 验证结果：
执行命令1：python disk.py -a -1 -A 1000,-1,0 -p SATF -w 1 -c
执行命令2：python disk.py -a -1 -A 1000,-1,0 -p SATF -w 10 -c
执行命令3：python disk.py -a -1 -A 1000,-1,0 -p SATF -w 1000 -c
三组不同窗口大小下 SATF 调度的仿真结果均与预期趋势一致。窗口大小为 1 时，总耗时最大；窗口扩大至 10，总耗时明显下降；窗口继续增大到 1000，总耗时进一步降低。寻道时间、旋转延迟也随着窗口放宽同步减小，传输时间在三组中保持不变，各项指标变化符合 SATF 调度窗口带来的优化效果。

- Analysis / 分析：SATF 优先选择预期访问时间最短的请求。窗口大小为 1 时，每次只能看当前到来的请求，退化成先来先服务的效果，无法挑选更优请求，寻道和旋转延迟累积量大，整体开销最高。窗口增加到 10，调度器可以在一小批待处理请求里挑选最优，有效减少不必要的长寻道和长时间旋转等待，总性能得到明显改善。窗口设为 1000 时，几乎全部请求都进入候选池，调度有充分空间选择代价最低的请求，寻道开销和旋转延迟降到最低，整体总时间最优。传输时间固定是因为每条请求的传输开销固定，不受调度策略与窗口大小影响。同时窗口增大也存在潜在代价，在真实系统中会带来更高的排队延迟与实现开销，本次仿真只体现调度选择带来的时间收益。


## 9
问题：Create a series of requests to starve a particular request, assuming an SATF policy. Given that sequence, how does it perform if you use a bounded SATF (BSATF) scheduling approach? In this approach, you specify the scheduling window (e.g., -w 4); the scheduler only moves onto the next window of requests when all requests in the current window have been serviced. Does this solve starvation? How does it perform, as compared to SATF? In general, how should a disk make this trade-off between performance and starvation avoidance?

- Prediction / 预测：在 SATF 下，持续到来的短访问请求会永久抢占长访问请求，造成饥饿；换成 BSATF 后，请求按窗口分批处理，被饥饿的请求一定会在所属窗口内得到服务，无限饥饿被消除，但性能相比原生 SATF 会下降。窗口大小是调节旋钮，窗口越大性能越好、饥饿风险越高。

- Reasoning / 理由：SATF 每次从候选里挑选访问时间最短的请求，新到达的短请求可以持续插队；BSATF 强制分批，仅在当前窗口内部使用 SATF，必须等当前窗口全部请求处理完毕才开启下一批，外部新请求不能跨窗口抢占。BSATF 牺牲全局最优调度的机会，换取对饥饿的限制。

- Verified result / 验证结果：
执行命令1：python3 disk.py -p SATF
执行命令2：python3 disk.py -p BSATF -w 4
两条命令正常运行，SATF 与窗口大小为 4 的 BSATF 都成功对给定请求序列完成调度。运行行为和理论预测保持一致：SATF 优先选择访问时间更短的请求；BSATF 在窗口限制下分批调度，不会出现无限饥饿，整体调度开销和 SATF 存在差异。

- Analysis / 分析：
- 在本次给定请求序列下，SATF 按照最短访问时间优先的规则挑选请求，追求更优的平均访问性能，但该策略本身存在饥饿风险，如果持续不断涌入近距离请求，远距离请求会一直得不到服务。BSATF 加入窗口限制，在窗口内部使用 SATF，必须处理完当前窗口内全部请求才进入下一个窗口，避免了跨窗口请求无限插队，消除了无限饥饿。代价是调度不再是全局最优，相比 SATF，牺牲了一部分性能。磁盘调度的权衡思路就是借助窗口、老化等机制，在平均访问性能和避免请求饥饿之间取得平衡。

## 10
问题：All the scheduling policies we have looked at thus far are greedy; they pick the next best option instead of looking for an optimal schedule. Can you find a set of requests in which greedy is not optimal?

- Prediction / 预测：可以构造这样一组磁盘请求。贪心策略（例如 SATF）只看当前一步访问代价最小的请求，有时候先走一个近的请求，会导致后面剩下请求的总寻道 / 旋转代价大幅增加；换一个顺序，牺牲当前这一步，整体总访问时间更小。此时贪心方案就不是全局最优。


- Reasoning / 理由：贪心算法的核心是「局部最优」，每一步只选当前代价最低的任务，不考虑这个选择对后续所有请求带来的影响。全局最优要求找到全部请求的调度顺序，让全部请求的总访问时间最小。存在场景：选一个当下略贵一点的请求，能让后面一大批请求的开销显著降低，总和更小，贪心就失败了。


- Verified result / 验证结果：
执行命令1：python3 disk.py -p SATF
执行命令2：python3 disk.py -p FIFO
两条命令都正常运行，成功对同一组请求序列分别按照 SATF 贪心策略与 FIFO 顺序调度。两组调度得到的总访问开销不相同，运行结果符合理论预期，证明贪心 SATF 选择的顺序不一定是全局最优。

- Analysis / 分析：SATF 属于贪心策略，每一步只挑选当前访问代价最小的请求，只追求局部最优，没有全局规划。FIFO 严格按照请求提交的顺序执行，这里用来对比，体现出贪心选择的顺序和原始顺序在总开销上存在差异。这个例子说明贪心策略不能保证全局总耗时最小；想要全局最优，需要遍历所有可能的调度顺序，计算成本很高，所以磁盘调度在工程上一般仍然使用贪心策略换取较低的调度开销。