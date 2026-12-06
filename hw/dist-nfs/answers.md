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
#统计各类操作数量、占比，按次数降序
执行命令：
awk 'NF>=2 {c[$2]++; n++} END {for (k in c) printf "%d %s %.2f%%\n", c[k], k, 100*c[k]/n}' sampleTrace.csv | sort -k1,1nr
#查看总记录行数
wc -l sampleTrace.csv
统计结果和预测保持一致：总记录一共 1000 条， Attr  数量最多。

- Analysis / 分析：按频率从高到低排序：Attr > Block > Open > Dir > Close。最高频操作是 Attr，占全部操作的 51.20%。 这个结果符合 NFS 的典型特征：NFS 依靠频繁的属性校验维持缓存一致性，元数据相关的 Attr 请求占比很高。同时该轨迹里 Block 排在第二，说明负载中也包含较多文件数据读取。

## 3
问题：Now let’s look at some particular operations in more detail. For example, the GETATTR request returns a lot of information about files, including which user ID the request is being performed for, the size of the file, and so forth. Make a distribution of file sizes accessed within the trace; what is the average file size? Also, how many different users access files in the trace? Do a few users dominate traffic, or is it more spread out? What other interesting information is found within GETATTR replies?

- Prediction / 预测：文件大小大概率呈长尾分布，少量大文件会拉高平均值；区分两种统计口径：按每一次 Open READ 访问加权，和按 FID 去重、每个文件只统计一次，两种方式得到的平均文件大小通常不一样。 客户端（HOST）的访问流量存在两种可能性：少数主机承担绝大多数请求，或者请求分散在多个主机上。另外，不能直接拿 Attr READ 里的 SIZE 作为文件大小。

- Reasoning / 理由：
文件大小统计优先选取 Open READ 中的 SIZE 字段：
按访问事件统计：对每一次 Open READ 的文件大小求和，除以访问总次数；
按文件本身统计：用 FID 去重，每个文件只保留一次，再求平均。 Block READ 的 SIZE 是单次数据块的读取长度，不是整个文件大小；部分 Attr 记录里 SIZE 为 0，不能用来代表文件大小。

- Verified result / 验证结果：
执行命令1：
awk '$2=="Open" && $3=="READ" {
  fid=""; size="";
  for (i=1; i<=NF; i++) {
    if ($i=="FID:") fid=$(i+1);
    if ($i=="SIZE:") size=$(i+1);
  }
  if (size!="") {
    n++; sum+=size;
    if (fid!="" && !(fid in seen)) { seen[fid]=1; un++; usum+=size }
  }
} END {
  printf("Open READ次数=%d 平均每次访问文件大小=%.2f\n", n, (n?sum/n:0));
  printf("去重FID数=%d 平均每文件大小=%.2f\n", un, (un?usum/un:0));
}' sampleTrace.csv 

执行命令2：
awk '{
  host="";
  for (i=1; i<=NF; i++) if ($i=="HOST:") { host=$(i+1); break }
  if (host!="") { c[host]++; if ($2=="Attr") a[host]++ }
} END {
  for (h in c) u++;
  for (h in a) v++;
  printf("全部请求的不同HOST数=%d\n", u);
  printf("Attr请求的不同HOST数=%d\n", v);
}' sampleTrace.csv

执行命令3：
awk '{
  host="";
  for (i=1; i<=NF; i++) if ($i=="HOST:") { host=$(i+1); break }
  if (host!="") c[host]++;
} END { for (h in c) print c[h], h }' sampleTrace.csv | sort -nr | head -20   

执行命令4：
awk '$2=="Attr" {for(i=1;i<=NF;i++) if($i=="SIZE:") {print $(i+1); break}}' sampleTrace.csv | sort -n | uniq -c 
文件大小：一共 63 次 Open READ；按访问事件平均：2500895.71；去重后一共 39 个不同文件，单文件平均大小：3718390.56。
客户端：全部请求来自 52 个不同 HOST；其中 Attr 请求来自 49 个 HOST。
主机请求排行：4152（233 次）、2012（173 次）排在前两位，请求量显著高于其余主机。
Attr 中的 SIZE：全部 512 条 Attr 记录的 SIZE 都是 0。

- Analysis / 分析：
1. 平均文件大小：两个口径结果差异明显。按访问事件平均偏小，因为部分大文件被多次打开，拉高了 “单个文件” 的平均值；同时说明轨迹里存在体积较大的文件。因为 `Attr` 的 SIZE 恒等于 0，不能用它统计文件大小。
2. 客户端分布：总共有 52 个客户端发起请求，但流量不是均匀分散。前两个主机（4152、2012）请求数量遥遥领先，属于少数主机主导流量的模式。

## 4
问题：You can also look at requests to a given file and determine how files are being accessed. For example, is a given file being read or written sequentially? Or randomly? Look at the details of READ and WRITE requests/replies to compute the answer.

- Prediction / 预测：预期按照 FID 和读写类型分组，比对相邻块的偏移：如果下一个块的起始偏移刚好等于上一个块的结束位置，则判定为顺序访问；如果出现大幅度跳转、回退或者步长没有规律，则属于随机访问。 根据给出的片段推测：561e00000003601a 整体以 1024 字节为单位分段顺序读取，中间存在一次较大跳跃；211e00000001681c 的读取偏移杂乱，包含回退，属于随机读。片段中没有出现 Block WRITE，无法判断写访问模式。

- Reasoning / 理由：对同一个 FID、同一种操作（READ / WRITE）的 Block 记录按时间先后排序。设第 i 条请求起始偏移为 off_i，长度为 size_i，结束位置 end_i = off_i + size_i。 定义相邻偏移差：delta = off_{i+1} - end_i。
delta = 0：严格连续顺序访问；
delta 很大、为负数、无固定规律：随机 / 乱序访问。
统计时只使用 Block READ 和 Block WRITE。Attr 记录的 SIZE 是元数据，不能作为数据块；Open 里的 SIZE 代表文件总长度，不是单次块读取大小。如果一条轨迹没有该文件的 Block WRITE，只能说明在这条轨迹中没有观测到写操作，不能断定该文件永远不会被写。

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