# OSTEP Dist-nfs Homework Answers

## 1
问题：A first question for your trace analysis: using the timestamps found in the first column, determine the period of time the traces were taken from. How long is the period? What day/week/month/year was it? (does this match the hint given in the file name?) Hint: Use the tools head -1 and tail -1 to extract the first and last lines of the file, and do the calculation.

- Prediction / 预测：预测轨迹总时长约两分钟。将时间戳按 Unix 时间解析，时间落在 1993 年 9 月 18 日，星期六；属于 1993 年 9 月、1993 年，ISO 第 37 周。文件名 sampleTrace.csv 本身不包含日期信息，无法通过文件名核对日期提示。

- Reasoning / 理由：
Unix 时间从 1970-01-01 UTC 开始计算。换算得到首时刻为 UTC 1993-09-18 08:01:06.480440，末时刻为 UTC 1993-09-18 08:03:04.270743，同一天，没有跨天、跨月、跨年。
按 ISO‑8601 标准，该日期属于 1993 年第 37 周（9 月 13 日至 9 月 19 日），当天为星期六。

- Verified result / 验证结果：
执行命令1：
head -1 sampleTrace.csv
执行命令2：
tail -1 sampleTrace.csv
提取得到两个时间戳，计算结果和预测一致：总时长 117.790303 秒

- Analysis / 分析：轨迹采集区间为 117.79 秒，约 1 分 57.79 秒，采集时间为 UTC 1993 年 9 月 18 日，星期六，属于 1993 年 9 月、ISO 第 37 周。首尾时间都在同一天，不存在跨周期。

## 2
问题：Now, let’s do some operation counts. How many of each type of operation occur in the trace? Sort these by frequency; which operation is most frequent? Does NFS live up to its reputation?

- Prediction / 预测：预估 Attr 是出现频率最高的操作；其次可能是 Block（如果负载包含大量顺序读大文件）；Open、Close 数量相对更少，其余操作占比更低。预期排序：Attr > Block > Open / Close > 其他操作。 精确次数和最终排序不能仅凭片段猜测，必须基于完整轨迹文件统计得到。

- Reasoning / 理由：统计规则：取每条记录的第二列作为操作类型，统计每种操作的条目数量，再计算占比，按数量降序排序。 NFS 为实现 close-to-open 一致性，需要频繁校验文件属性，因此 Attr 请求通常很多；大文件读取会被拆分成大量小块请求，因此 Block 也有可能数量很高。 注意区分：第三列的 READ 是访问模式，不是操作类型，不能把 Open READ、Attr READ、Block READ 合并当成同一种操作。Open、Close 一般一次文件访问只触发一次，数量通常低于属性和块操作。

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