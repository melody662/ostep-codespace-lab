# OSTEP File-raid Homework Answers

## 1
问题：Use the simulator to perform some basic RAID mapping tests. Run with different levels (0, 1, 4, 5) and see if you can figure out the mappings of a set of requests. For RAID-5, see if you can figure out the difference between left-symmetric and left-asymmetric layouts. Use some different random seeds to generate different problems than above.

- Prediction / 预测：
RAID 0 条带化，数据分散在多块盘，无冗余；RAID 1 镜像，同一份数据同时写到两块盘；RAID 4 共用一块独立校验盘；RAID 5 校验分散在所有磁盘上。RAID‑5 的左对称和左非对称在校验块排布顺序上不一样，换不同随机种子会生成不同的 LBA 请求，映射结果随之变化。

- Reasoning / 理由：RAID 映射的本质是把逻辑块地址 LBA 换算成物理磁盘 + 盘内偏移。RAID0 按条带依次轮询分发；RAID1 一对多镜像；RAID4 校验固定在最后一块盘；RAID5 打散校验来避免校验盘瓶颈。left-symmetric 与 left-asymmetric 的差别体现在每一轮校验块放置的位置规则不同，因此同一个逻辑地址会映射到不同物理盘。随机种子用来控制模拟器生成的请求序列，种子不同，待测试的逻辑块请求就不一样。

- Verified result / 验证结果：
执行命令 1：

- Analysis / 分析：

## 2
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令 1：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令 1：

- Analysis / 分析：

## 4
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令 1：

- Analysis / 分析：

## 5
问题：

- Prediction / 预测：

- Reasoning / 理由：

- Verified result / 验证结果：
执行命令 1：

- Analysis / 分析：