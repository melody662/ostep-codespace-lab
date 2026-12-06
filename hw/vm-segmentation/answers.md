# OSTEP Vm-segmentation Homework Answers

## 1
问题：First let’s use a tiny address space to translate some addresses. Here’s a simple set of parameters with a few different random seeds; can you translate the addresses?
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 0
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 1
segmentation.py -a 128 -p 512 -b 0 -l 20 -B 512 -L 20 -s 2

- Prediction / 预测：
按照分段内存管理规则，预期结果如下表：
种子	VA 序号	虚拟地址（十进制）	所属段	预期结果
0	0	108	段 1	有效，PA = 492（0x000001ec）
0	1	97	段 1	段越界（SEG1）
0	2	53	段 0	段越界（SEG0）
0	3	33	段 0	段越界（SEG0）
0	4	65	段 1	段越界（SEG1）
1	0	17	段 0	有效，PA = 17（0x00000011）
1	1	108	段 1	有效，PA = 492（0x000001ec）
1	2	97	段 1	段越界（SEG1）
1	3	32	段 0	段越界（SEG0）
1	4	63	段 0	段越界（SEG0）
2	0	122	段 1	有效，PA = 506（0x000001fa）
2	1	121	段 1	有效，PA = 505（0x000001f9）
2	2	7	段 0	有效，PA = 7（0x00000007）
2	3	10	段 0	有效，PA = 10（0x0000000a）
2	4	106	段 1	段越界（SEG1）

- Reasoning / 理由：
地址空间大小A=1 28，以地址空间中点 64 作为分段分界：
VA < 64：属于段 0（正向增长段）
VA 大于等于 64：属于段 1（负向增长段）
段 0：基址 B_0=0，界限 L_0=20。 合法条件：0 小于等于 VA < 20；合法时物理地址：PA = VA + B_0 = VA。 因此段 0 合法范围是 0～19，大于等于 20 的段 0 地址都会触发段越界。
段 1：基址 B_1=512，界限 L_1=20，向低地址方向增长。 合法虚拟地址范围：A-L_1 小于等于 VA < A，也就是 108 小于等于VA 小于等于 127。 物理地址计算公式： PA = B_1 + (VA - A) = 512 + (VA - 128) = VA + 384 VA=108 映射到 PA=492，VA=127 映射到 PA=511。VA 小于 108 即使属于段 1，也判定越界。
需要注意：仅仅判断属于哪一个段还不够，落在对应段之后，仍然要检查是否满足该段的界限要求。例如 VA=63 属于段 0，但 63 ≥ 20，依然是段 0 越界。


- Verified result / 验证结果：
执行命令：

- Analysis / 分析：

