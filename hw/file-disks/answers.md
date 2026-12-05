# OSTEP File-disks Homework Answers

## 1
问题：Compute the seek, rotation, and transfer times for the following sets of requests: -a 0, -a 6, -a 30, -a 7, 30, 8, and finally -a 10, 11, 12, 13.

- Prediction / 预测：
单扇区请求：会产生一次寻道、一次旋转等待、一次单扇区传输；目标扇区所在磁道离初始磁道越远，寻道时间越高。 
分散多扇区 7,30,8：多次跨磁道，带来多次寻道与多次旋转延迟，总开销更高。 
连续扇区 10,11,12,13：只需要一次寻道，后续扇区跟着磁盘旋转依次经过磁头，不需要重复等待完整旋转，单位数据平均开销更低。

- Reasoning / 理由：磁盘访问三部分开销：寻道是磁头移动到目标磁道的时间；旋转延迟是磁头就位后等待目标扇区转到磁头下方的时间；传输时间是扇区数据读出的时间。分散随机请求会反复触发寻道和旋转等待；连续扇区可以利用磁盘旋转的时序，消除后续扇区的额外旋转延迟。

- Verified result / 验证结果：
执行命令1：
执行命令2：

- Analysis / 分析：

## 2
问题：

- Prediction / 预测：

- Reasoning / 理由：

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