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