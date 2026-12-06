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
#q4-1.txt：统计所有 Block READ / WRITE 的顺序、跳跃、回退统计
awk '$2=="Block" && ($3=="READ" || $3=="WRITE") {fid=$5;op=$3;off=$7+0;sz=$9+0;key=op":"fid;if(key in last_end){d=off-last_end[key];transitions[key]++;if(d==0)seq[key]++;else{nons[key]++;if(d<0)back[key]++;}}blocks[key]++;last_end[key]=off+sz;}END{for(key in blocks){split(key,a,":");printf("op=%s fid=%s blocks=%d transitions=%d seq=%d nonseq=%d back=%d\n",a[1],a[2],blocks[key],transitions[key]+0,seq[key]+0,nons[key]+0,back[key]+0);}}' sampleTrace.csv > ../../../hw/dist-nfs/q4-1.txt

#q4-2.txt：查看 FID=561e00000003601a 的块记录
awk '$2=="Block" && $5=="561e00000003601a"{print $1,$3,$7,$9}' sampleTrace.csv > ../../../hw/dist-nfs/q4-2.txt

#q4-3.txt：查看 FID=211e00000001681c 的块记录
awk '$2=="Block" && $5=="211e00000001681c"{print $1,$3,$7,$9}' sampleTrace.csv > ../../../hw/dist-nfs/q4-3.txt

#q4-4.txt：统计 Block WRITE 总条数
awk '$2=="Block" && $3=="WRITE"{n++} END{print "Block_WRITE=" n+0}' sampleTrace.csv > ../../../hw/dist-nfs/q4-4.txt
实际输出和预测基本吻合：561e00000003601a 以分段顺序读取为主，伴随跳转；211e00000001681c 存在跳跃与回退，属于随机读；同时 trace 中没有 Block WRITE 请求，和预测一致。其余文件也各自出现不同程度的顺序、随机、回退访问。

- Analysis / 分析：
1. 文件 561e00000003601a：
该文件一共 232 次块读，231 次转移，其中 210 次顺序、21 次非顺序、11 次回退。每次读取大小固定 1024 字节，连续一段内块首尾衔接，但经常跳到其他偏移位置，之后再继续顺序读取。整体属于分段顺序读，夹杂随机跳转。轨迹没有写记录，写访问模式无法判定。
2. 文件 211e00000001681c：
一共 5 次块读，4 次转移，2 次顺序、2 次非顺序、1 次回退。块偏移序列：0、8192、110592、98304、106496，存在向前回退。虽然存在两段连续读取，但访问位置不单调，不是完整顺序扫描，判定为随机读。无 Block WRITE 记录，无法判断写模式。
3. 其他文件：
从汇总表可以看到，部分文件顺序占比很低，回退次数多，随机特征明显；少数文件全部转移都是顺序，属于严格顺序读。
4. 写访问判断：
q4-4.txt 结果为 0，本次轨迹中没有观察到任何 Block WRITE。不能判定这些文件是顺序写或者随机写，仅说明在该观测区间内没有写块操作。

## 5
问题：Traffic comes from many machines and goes to one server (in this trace). Compute a traffic matrix, which shows how many different clients there are in the trace, and how many requests/replies go to each. Do a few machines dominate, or is it more evenly balanced?

- Prediction / 预测：- 预期 trace 中存在多个不同客户端，并且请求流量大概率分布不均衡：少数客户端会产生大量请求，其余客户端请求数量较少。仅依靠片段无法给出精确的客户端总数和请求计数，最终是少数主机占主导还是均衡分布，需要对完整 trace 统计之后才能确定。

- Reasoning / 理由：以 trace 中 HOST 字段作为客户端标识，先去重得到全部客户端集合，统计客户端总数量；再按客户端编号分组，累加每个客户端对应的记录条数，作为该客户端的请求数量。 在 NFS 模型中，假设每条请求对应一条回复，那么回复数量与请求数量相等；如果 trace 区分独立请求记录和回复记录，则需要单独统计回复。 统计完成后，通过各个客户端的请求占比判断流量特征：如果一个或少数几个客户端的请求占比很高，则流量由少数机器主导；如果各个客户端请求数量接近，则流量分布均衡。

- Verified result / 验证结果：
#统计不同客户端总数
awk -F'HOST: ' 'NF>1{split($2,a," "); if(a[1]!=""){seen[a[1]]=1; req[a[1]]++}} END{print "clients=" length(seen)}' sampleTrace.csv > ../../../hw/dist-nfs/q5-1.txt

#按请求数降序输出每个客户端的请求数量
awk -F'HOST: ' 'NF>1{split($2,a," "); if(a[1]!="") req[a[1]]++} END{for(h in req) print h, req[h]}' sampleTrace.csv | sort -k2,2nr >  ../../../hw/dist-nfs/q5-2.txt

#流量矩阵（客户端编号，请求数，回复数，基于一一对应的假设）
awk -F'HOST: ' 'NF>1{split($2,a," "); if(a[1]!="") req[a[1]]++} END{for(h in req) printf "%s,%d,%d\n", h, req[h], req[h]}' sampleTrace.csv | sort -t, -k2,2nr > ../../../hw/dist-nfs/q5-3.txt

trace 一共包含 52 个不同客户端。请求数量排名靠前的客户端：4152（233 条）、2012（173 条）、2084（93 条），后续客户端请求数量依次下降，末尾多个客户端仅有 1 条请求。在 “请求与回复一一对应” 的假设下，各客户端回复数量等于请求数量。结果和预测一致，流量分布不均衡。

- Analysis / 分析：
统计依靠 HOST 字段区分不同客户端。本 trace 没有独立的回复标记，因此采用 NFS 请求与回复一一对应的假设，回复数量等价于请求数量；如果题目要求严格区分请求和回复，则当前 trace 字段信息不足，无法单独统计回复。 流量明显集中在少数客户端：客户端 4152、2012 的请求量远高于其他主机，头部少数客户端贡献了大部分流量，属于少数机器主导流量，不是均衡分布。统计时只统计所有带 HOST 的 NFS 记录，Open、Attr、Block 等只是操作类型，不作为区分客户端的依据。

## 6
问题：The timing information, and the per-request/reply unique ID, should allow you to compute the latency for a given request. Compute the latencies of all request/reply pairs, and plot them as a distribution. What is the average? Maximum? Minimum?

- Prediction / 预测：想要计算 NFS 请求延迟，前提是依靠唯一请求 ID 将请求记录和对应的应答记录配对。观察这条 trace 的字段，不存在请求唯一 ID，也没有专门标记 reply 的字段，因此很难完成请求与应答的正确配对，无法可靠计算延迟，也就得不到平均、最大、最小延迟，也无法绘制延迟分布。

- Reasoning / 理由：
延迟定义为应答时刻减去请求发起时刻： latency = t_reply - t_request
如果一共有 N 组合法配对，则平均延迟、最大延迟、最小延迟按下面公式计算：
d_avg = (1/N) * Σ d_i d_max = max(d_i) d_min = min(d_i) 
该计算的核心前提：存在唯一标识，把一条请求和它对应的应答绑定。 FID 是文件标识，不是请求 ID；同一个文件上可以并发多条独立请求，不能用来配对。 HOST、偏移量也不能作为唯一配对键。
如果缺少配对标识，强行依靠相邻行、同 FID 的时间差计算，会发生错配，得到虚假无效的延迟。

- Verified result / 验证结果：
#检查是否存在 reply 相关标记
awk 'BEGIN{n=0;r=0} NF{n++; if(tolower($0) ~ /reply|response|rsp/)r++} END{printf "records=%d reply_markers=%d\n", n, r}' sampleTrace.csv > ../../../hw/dist-nfs/q6-1.txt

#查看不同记录的字段结构
awk 'NF{print NF, $2, $3}' sampleTrace.csv | sort -u > ../../../hw/dist-nfs/q6-2.txt
运行得到：trace 共有 1000 条有效记录，reply_markers=0，整条 trace 没有应答标记；记录类型包含 Attr、Block、Close、Dir、Open 等操作，没有独立的应答记录，也没有请求唯一 ID。运行结果和预测一致，无法完成请求与应答配对，不能计算延迟。

- Analysis / 分析：延迟计算依赖请求和应答的配对，需要请求唯一标识区分每一组 RPC。本次 trace 全部记录都只是 NFS 操作事件，没有 reply 标记、没有独立应答行，缺少配对所必需的关键字段。
FID、HOST、偏移量都不能作为可靠的配对键，强行依靠相邻行、同文件的时间差去计算延迟，会出现错配，得到虚假结果。
因此无法求出平均、最大、最小延迟，也无法绘制延迟分布直方图。如果后续 trace 补充请求 ID，并且区分请求、应答记录，才可以用应答时间减去请求时间计算延迟，再做统计和绘图。