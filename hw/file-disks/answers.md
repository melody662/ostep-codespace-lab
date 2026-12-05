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
执行命令1：
执行命令2：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：

## 4
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：

## 5
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：

## 6
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：

## 7
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：