# OSTEP File-ssd Homework Answers

## 1
问题：The homework will mostly focus on the log-structured SSD, which is simulated with the “-T log” flag. We’ll use the other types of SSDs for comparison. First, run with flags -T log -s 1 -n 10 -q. Can you figure out which operations took place? Use -c to check your answers (or just use -C instead of -q -c). Use different values of -s to generate different random workloads.

- Prediction / 预测：-T log 指定日志结构 SSD；-s 1 是随机种子，固定种子会得到固定随机序列；-n 10 代表一共生成 10 次 I/O 操作；-q 是静默模式，只输出 SSD 最终状态，不直接打印操作列表。仅凭静默输出，需要根据 SSD 块的状态反推读、写、擦除操作；加上 -c 或者 -C 可以打印出每一条实际执行的操作，用来核对猜想。修改 -s 种子，随机序列改变，产生的读写负载就不一样。

- Reasoning / 理由：这个模拟器（ssd.py）里，-q 关闭操作明细打印，只展示最终布局；-C 是展示全部操作。日志结构 SSD 的写入是追加式，不会原地覆盖，旧版本标记无效，后续由垃圾回收清理。随机种子 -s 控制随机数生成，不同种子产生不同的随机地址、读写选择。

- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 2
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 3
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 4
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 5
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

## 6
问题：

- Prediction / 预测：


- Reasoning / 理由：
- Verified result / 验证结果：
执行命令：

- Analysis / 分析：
