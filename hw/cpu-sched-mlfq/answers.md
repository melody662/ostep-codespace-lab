# OSTEP Ch.8 MLFQ Homework Answers

## Q1
- Prediction / 预测：  python3 mlfq.py -s 2026 -j 3
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  12 - ioFreq   5
  Job  1: startTime   0 - runTime  51 - ioFreq   8
  Job  2: startTime   0 - runTime  11 - ioFreq   3


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] JOB BEGINS by JOB 2
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 11 (of 12) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 10 (of 12) ]
[ time 2 ] Run JOB 0 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 9 (of 12) ]
[ time 3 ] Run JOB 0 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 8 (of 12) ]
[ time 4 ] Run JOB 0 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 7 (of 12) ]
[ time 5 ] IO_START by JOB 0
IO DONE
[ time 5 ] Run JOB 1 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 50 (of 51) ]
[ time 6 ] Run JOB 1 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 49 (of 51) ]
[ time 7 ] Run JOB 1 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 48 (of 51) ]
[ time 8 ] Run JOB 1 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 47 (of 51) ]
[ time 9 ] Run JOB 1 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 46 (of 51) ]
[ time 10 ] IO_DONE by JOB 0
[ time 10 ] Run JOB 1 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 45 (of 51) ]
[ time 11 ] Run JOB 1 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 44 (of 51) ]
[ time 12 ] Run JOB 1 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 43 (of 51) ]
[ time 13 ] IO_START by JOB 1
IO DONE
[ time 13 ] Run JOB 2 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 10 (of 11) ]
[ time 14 ] Run JOB 2 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 9 (of 11) ]
[ time 15 ] Run JOB 2 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 8 (of 11) ]
[ time 16 ] IO_START by JOB 2
IO DONE
[ time 16 ] Run JOB 0 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 6 (of 12) ]
[ time 17 ] Run JOB 0 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 5 (of 12) ]
[ time 18 ] IO_DONE by JOB 1
[ time 18 ] Run JOB 0 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 4 (of 12) ]
[ time 19 ] Run JOB 0 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 3 (of 12) ]
[ time 20 ] Run JOB 0 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 2 (of 12) ]
[ time 21 ] IO_START by JOB 0
IO DONE
[ time 21 ] IO_DONE by JOB 2
[ time 21 ] Run JOB 1 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 42 (of 51) ]
[ time 22 ] Run JOB 1 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 41 (of 51) ]
[ time 23 ] Run JOB 2 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 7 (of 11) ]
[ time 24 ] Run JOB 2 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 6 (of 11) ]
[ time 25 ] Run JOB 2 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 5 (of 11) ]
[ time 26 ] IO_START by JOB 2
IO DONE
[ time 26 ] IO_DONE by JOB 0
[ time 26 ] Run JOB 1 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 40 (of 51) ]
[ time 27 ] Run JOB 1 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 39 (of 51) ]
[ time 28 ] Run JOB 1 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 38 (of 51) ]
[ time 29 ] Run JOB 1 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 37 (of 51) ]
[ time 30 ] Run JOB 1 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 36 (of 51) ]
[ time 31 ] IO_DONE by JOB 2
[ time 31 ] Run JOB 2 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 4 (of 11) ]
[ time 32 ] Run JOB 2 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 3 (of 11) ]
[ time 33 ] Run JOB 2 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 2 (of 11) ]
[ time 34 ] IO_START by JOB 2
IO DONE
[ time 34 ] Run JOB 1 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 35 (of 51) ]
[ time 35 ] IO_START by JOB 1
IO DONE
[ time 35 ] Run JOB 0 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 1 (of 12) ]
[ time 36 ] Run JOB 0 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 0 (of 12) ]
[ time 37 ] FINISHED JOB 0
[ time 37 ] IDLE
[ time 38 ] IDLE
[ time 39 ] IO_DONE by JOB 2
[ time 39 ] Run JOB 2 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 1 (of 11) ]
[ time 40 ] IO_DONE by JOB 1
[ time 40 ] Run JOB 2 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 0 (of 11) ]
[ time 41 ] FINISHED JOB 2
[ time 41 ] Run JOB 1 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 34 (of 51) ]
[ time 42 ] Run JOB 1 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 33 (of 51) ]
[ time 43 ] Run JOB 1 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 32 (of 51) ]
[ time 44 ] Run JOB 1 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 31 (of 51) ]
[ time 45 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 30 (of 51) ]
[ time 46 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 29 (of 51) ]
[ time 47 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 28 (of 51) ]
[ time 48 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 27 (of 51) ]
[ time 49 ] IO_START by JOB 1
IO DONE
[ time 49 ] IDLE
[ time 50 ] IDLE
[ time 51 ] IDLE
[ time 52 ] IDLE
[ time 53 ] IDLE
[ time 54 ] IO_DONE by JOB 1
[ time 54 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 26 (of 51) ]
[ time 55 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 25 (of 51) ]
[ time 56 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 24 (of 51) ]
[ time 57 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 23 (of 51) ]
[ time 58 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 22 (of 51) ]
[ time 59 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 21 (of 51) ]
[ time 60 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 20 (of 51) ]
[ time 61 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 19 (of 51) ]
[ time 62 ] IO_START by JOB 1
IO DONE
[ time 62 ] IDLE
[ time 63 ] IDLE
[ time 64 ] IDLE
[ time 65 ] IDLE
[ time 66 ] IDLE
[ time 67 ] IO_DONE by JOB 1
[ time 67 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 18 (of 51) ]
[ time 68 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 17 (of 51) ]
[ time 69 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 16 (of 51) ]
[ time 70 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 15 (of 51) ]
[ time 71 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 14 (of 51) ]
[ time 72 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 13 (of 51) ]
[ time 73 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 12 (of 51) ]
[ time 74 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 11 (of 51) ]
[ time 75 ] IO_START by JOB 1
IO DONE
[ time 75 ] IDLE
[ time 76 ] IDLE
[ time 77 ] IDLE
[ time 78 ] IDLE
[ time 79 ] IDLE
[ time 80 ] IO_DONE by JOB 1
[ time 80 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 10 (of 51) ]
[ time 81 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 9 (of 51) ]
[ time 82 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 8 (of 51) ]
[ time 83 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 7 (of 51) ]
[ time 84 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 6 (of 51) ]
[ time 85 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 5 (of 51) ]
[ time 86 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 4 (of 51) ]
[ time 87 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 3 (of 51) ]
[ time 88 ] IO_START by JOB 1
IO DONE
[ time 88 ] IDLE
[ time 89 ] IDLE
[ time 90 ] IDLE
[ time 91 ] IDLE
[ time 92 ] IDLE
[ time 93 ] IO_DONE by JOB 1
[ time 93 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 2 (of 51) ]
[ time 94 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 1 (of 51) ]
[ time 95 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 0 (of 51) ]
[ time 96 ] FINISHED JOB 1

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround  37
  Job  1: startTime   0 - response   5 - turnaround  96
  Job  2: startTime   0 - response  13 - turnaround  41

  Avg  2: startTime n/a - response 6.00 - turnaround 58.00
- Reasoning / 理由：本次实验配置 3 个优先级队列，优先级数值越大优先级越高，队列 2、1、0 的时间片 quantum 均为 10，allotment 均为 1；boost=0，stayAfterIO=False，iobump=False，没有 I/O 优先级奖励。所有作业初始进入最高优先级队列 2；只有当作业在当前队列耗尽 allotment 配额后，才会降级到更低一级队列；作业触发 I/O 主动放弃 CPU 时不消耗配额，I/O 完成后留在原队列队尾，不会提升优先级。如果作业在配额用完前就发起 I/O，则保留在原有高优先级队列，不会降级。三个作业都是 I/O 密集型，会周期性发出 I/O 请求。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：三层队列的时间片长度统一为 10，allotment 都为 1，只有耗尽配额才触发降级。Job0 总 CPU 时间短，最先调度，周转时间 37；Job2 I/O 频率最高（每 3 个 tick 发起 I/O），经常在配额耗尽前就触发 I/O，因此长时间停留在最高优先级队列 2，周转时间 41；Job1 需要的 CPU 总时长最长，持续占用 CPU 直到耗尽配额，依次降级到队列 1、队列 0，进入最低优先级队列后不再有降级空间，只能在最低队列轮转，且每次 I/O 不会带来优先级提升，因此周转时间最长，达到 96。平均响应时间 6.00，平均周转时间 58.00。因为关闭了 iobump，频繁 I/O 的任务不会获得优先级奖励；统一时间片的设置下，降级只改变队列，不改变单次 CPU 时间片大小，长时间 CPU 密集的任务会被逐步压到最低优先级缓慢运行。


## Q2
- Prediction / 预测：python3 mlfq.py -s 2027 -j 3 -B 50 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 50
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  11 - ioFreq   5
  Job  1: startTime   0 - runTime   2 - ioFreq   3
  Job  2: startTime   0 - runTime  41 - ioFreq   9


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] JOB BEGINS by JOB 2
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 10 (of 11) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 9 (of 11) ]
[ time 2 ] Run JOB 0 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 8 (of 11) ]
[ time 3 ] Run JOB 0 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 7 (of 11) ]
[ time 4 ] Run JOB 0 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 6 (of 11) ]
[ time 5 ] IO_START by JOB 0
IO DONE
[ time 5 ] Run JOB 1 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 1 (of 2) ]
[ time 6 ] Run JOB 1 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 0 (of 2) ]
[ time 7 ] FINISHED JOB 1
[ time 7 ] Run JOB 2 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 40 (of 41) ]
[ time 8 ] Run JOB 2 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 39 (of 41) ]
[ time 9 ] Run JOB 2 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 38 (of 41) ]
[ time 10 ] IO_DONE by JOB 0
[ time 10 ] Run JOB 2 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 37 (of 41) ]
[ time 11 ] Run JOB 2 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 36 (of 41) ]
[ time 12 ] Run JOB 2 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 35 (of 41) ]
[ time 13 ] Run JOB 2 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 34 (of 41) ]
[ time 14 ] Run JOB 2 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 33 (of 41) ]
[ time 15 ] Run JOB 2 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 32 (of 41) ]
[ time 16 ] IO_START by JOB 2
IO DONE
[ time 16 ] Run JOB 0 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 5 (of 11) ]
[ time 17 ] Run JOB 0 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 4 (of 11) ]
[ time 18 ] Run JOB 0 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 3 (of 11) ]
[ time 19 ] Run JOB 0 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 2 (of 11) ]
[ time 20 ] Run JOB 0 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 1 (of 11) ]
[ time 21 ] IO_START by JOB 0
IO DONE
[ time 21 ] IO_DONE by JOB 2
[ time 21 ] Run JOB 2 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 31 (of 41) ]
[ time 22 ] Run JOB 2 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 30 (of 41) ]
[ time 23 ] Run JOB 2 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 29 (of 41) ]
[ time 24 ] Run JOB 2 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 28 (of 41) ]
[ time 25 ] Run JOB 2 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 27 (of 41) ]
[ time 26 ] IO_DONE by JOB 0
[ time 26 ] Run JOB 2 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 26 (of 41) ]
[ time 27 ] Run JOB 2 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 25 (of 41) ]
[ time 28 ] Run JOB 2 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 24 (of 41) ]
[ time 29 ] Run JOB 2 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 23 (of 41) ]
[ time 30 ] IO_START by JOB 2
IO DONE
[ time 30 ] Run JOB 0 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 0 (of 11) ]
[ time 31 ] FINISHED JOB 0
[ time 31 ] IDLE
[ time 32 ] IDLE
[ time 33 ] IDLE
[ time 34 ] IDLE
[ time 35 ] IO_DONE by JOB 2
[ time 35 ] Run JOB 2 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 22 (of 41) ]
[ time 36 ] Run JOB 2 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 21 (of 41) ]
[ time 37 ] Run JOB 2 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 20 (of 41) ]
[ time 38 ] Run JOB 2 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 19 (of 41) ]
[ time 39 ] Run JOB 2 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 18 (of 41) ]
[ time 40 ] Run JOB 2 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 17 (of 41) ]
[ time 41 ] Run JOB 2 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 16 (of 41) ]
[ time 42 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 15 (of 41) ]
[ time 43 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 14 (of 41) ]
[ time 44 ] IO_START by JOB 2
IO DONE
[ time 44 ] IDLE
[ time 45 ] IDLE
[ time 46 ] IDLE
[ time 47 ] IDLE
[ time 48 ] IDLE
[ time 49 ] IO_DONE by JOB 2
[ time 49 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 13 (of 41) ]
[ time 50 ] BOOST ( every 50 )
[ time 50 ] Run JOB 2 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 12 (of 41) ]
[ time 51 ] Run JOB 2 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 11 (of 41) ]
[ time 52 ] Run JOB 2 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 10 (of 41) ]
[ time 53 ] Run JOB 2 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 9 (of 41) ]
[ time 54 ] Run JOB 2 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 8 (of 41) ]
[ time 55 ] Run JOB 2 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 7 (of 41) ]
[ time 56 ] Run JOB 2 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 6 (of 41) ]
[ time 57 ] Run JOB 2 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 5 (of 41) ]
[ time 58 ] IO_START by JOB 2
IO DONE
[ time 58 ] IDLE
[ time 59 ] IDLE
[ time 60 ] IDLE
[ time 61 ] IDLE
[ time 62 ] IDLE
[ time 63 ] IO_DONE by JOB 2
[ time 63 ] Run JOB 2 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 4 (of 41) ]
[ time 64 ] Run JOB 2 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 3 (of 41) ]
[ time 65 ] Run JOB 2 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 2 (of 41) ]
[ time 66 ] Run JOB 2 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 1 (of 41) ]
[ time 67 ] Run JOB 2 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 0 (of 41) ]
[ time 68 ] FINISHED JOB 2

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround  31
  Job  1: startTime   0 - response   5 - turnaround   7
  Job  2: startTime   0 - response   7 - turnaround  68

  Avg  2: startTime n/a - response 4.00 - turnaround 35.33
- Reasoning / 理由：本次实验参数 boost=50，代表每 50 个时间节拍，系统会把所有就绪作业提升至最高优先级队列 priority 2。基础调度规则：一共 3 个优先级队列，数值越大优先级越高；每个队列 quantum=10、allotment=1；任务耗尽当前队列的 allotment 才会降级；任务发起 I/O 主动让出 CPU 不会降级，I/O 结束后回到 I/O 之前所在队列，stayAfterIO、iobump 关闭。Job0、Job1 是短任务或 I/O 密集任务，Job2 是长 CPU 任务；不加 boost 时，长任务持续消耗额度会逐级降到最低队列，产生饥饿。boost 机制用来周期性抬升长任务优先级，解决饥饿问题。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：Job1 是最短任务，很快执行完成；Job0 为 I/O 密集任务，在降级后也较早结束。Job2 作为长任务，正常运行时从 priority2 降到 priority1，再降到 priority0，被限制在最低优先级。在 time=50 触发 boost，Job2 被重新提升到最高优先级 priority2，获得调度机会，避免饥饿。对比无 boost 的 MLFQ，boost 是 MLFQ 解决饥饿的关键机制；代价是它会打破原本偏向 I/O 密集短任务的调度策略，让长任务抢占高优先级资源，会影响短任务的调度优势，对整体平均周转时间带来影响。

## Q3
- Prediction / 预测：python3 mlfq.py -s 2028 -j 2 -S 
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO True
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  36 - ioFreq   2
  Job  1: startTime   0 - runTime   3 - ioFreq   4


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 35 (of 36) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 34 (of 36) ]
[ time 2 ] IO_START by JOB 0
IO DONE
[ time 2 ] Run JOB 1 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 2 (of 3) ]
[ time 3 ] Run JOB 1 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 1 (of 3) ]
[ time 4 ] Run JOB 1 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 0 (of 3) ]
[ time 5 ] FINISHED JOB 1
[ time 5 ] IDLE
[ time 6 ] IDLE
[ time 7 ] IO_DONE by JOB 0
[ time 7 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 33 (of 36) ]
[ time 8 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 32 (of 36) ]
[ time 9 ] IO_START by JOB 0
IO DONE
[ time 9 ] IDLE
[ time 10 ] IDLE
[ time 11 ] IDLE
[ time 12 ] IDLE
[ time 13 ] IDLE
[ time 14 ] IO_DONE by JOB 0
[ time 14 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 31 (of 36) ]
[ time 15 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 30 (of 36) ]
[ time 16 ] IO_START by JOB 0
IO DONE
[ time 16 ] IDLE
[ time 17 ] IDLE
[ time 18 ] IDLE
[ time 19 ] IDLE
[ time 20 ] IDLE
[ time 21 ] IO_DONE by JOB 0
[ time 21 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 29 (of 36) ]
[ time 22 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 28 (of 36) ]
[ time 23 ] IO_START by JOB 0
IO DONE
[ time 23 ] IDLE
[ time 24 ] IDLE
[ time 25 ] IDLE
[ time 26 ] IDLE
[ time 27 ] IDLE
[ time 28 ] IO_DONE by JOB 0
[ time 28 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 27 (of 36) ]
[ time 29 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 26 (of 36) ]
[ time 30 ] IO_START by JOB 0
IO DONE
[ time 30 ] IDLE
[ time 31 ] IDLE
[ time 32 ] IDLE
[ time 33 ] IDLE
[ time 34 ] IDLE
[ time 35 ] IO_DONE by JOB 0
[ time 35 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 25 (of 36) ]
[ time 36 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 24 (of 36) ]
[ time 37 ] IO_START by JOB 0
IO DONE
[ time 37 ] IDLE
[ time 38 ] IDLE
[ time 39 ] IDLE
[ time 40 ] IDLE
[ time 41 ] IDLE
[ time 42 ] IO_DONE by JOB 0
[ time 42 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 23 (of 36) ]
[ time 43 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 22 (of 36) ]
[ time 44 ] IO_START by JOB 0
IO DONE
[ time 44 ] IDLE
[ time 45 ] IDLE
[ time 46 ] IDLE
[ time 47 ] IDLE
[ time 48 ] IDLE
[ time 49 ] IO_DONE by JOB 0
[ time 49 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 21 (of 36) ]
[ time 50 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 20 (of 36) ]
[ time 51 ] IO_START by JOB 0
IO DONE
[ time 51 ] IDLE
[ time 52 ] IDLE
[ time 53 ] IDLE
[ time 54 ] IDLE
[ time 55 ] IDLE
[ time 56 ] IO_DONE by JOB 0
[ time 56 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 19 (of 36) ]
[ time 57 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 18 (of 36) ]
[ time 58 ] IO_START by JOB 0
IO DONE
[ time 58 ] IDLE
[ time 59 ] IDLE
[ time 60 ] IDLE
[ time 61 ] IDLE
[ time 62 ] IDLE
[ time 63 ] IO_DONE by JOB 0
[ time 63 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 17 (of 36) ]
[ time 64 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 16 (of 36) ]
[ time 65 ] IO_START by JOB 0
IO DONE
[ time 65 ] IDLE
[ time 66 ] IDLE
[ time 67 ] IDLE
[ time 68 ] IDLE
[ time 69 ] IDLE
[ time 70 ] IO_DONE by JOB 0
[ time 70 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 15 (of 36) ]
[ time 71 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 14 (of 36) ]
[ time 72 ] IO_START by JOB 0
IO DONE
[ time 72 ] IDLE
[ time 73 ] IDLE
[ time 74 ] IDLE
[ time 75 ] IDLE
[ time 76 ] IDLE
[ time 77 ] IO_DONE by JOB 0
[ time 77 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 13 (of 36) ]
[ time 78 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 12 (of 36) ]
[ time 79 ] IO_START by JOB 0
IO DONE
[ time 79 ] IDLE
[ time 80 ] IDLE
[ time 81 ] IDLE
[ time 82 ] IDLE
[ time 83 ] IDLE
[ time 84 ] IO_DONE by JOB 0
[ time 84 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 11 (of 36) ]
[ time 85 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 10 (of 36) ]
[ time 86 ] IO_START by JOB 0
IO DONE
[ time 86 ] IDLE
[ time 87 ] IDLE
[ time 88 ] IDLE
[ time 89 ] IDLE
[ time 90 ] IDLE
[ time 91 ] IO_DONE by JOB 0
[ time 91 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 9 (of 36) ]
[ time 92 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 8 (of 36) ]
[ time 93 ] IO_START by JOB 0
IO DONE
[ time 93 ] IDLE
[ time 94 ] IDLE
[ time 95 ] IDLE
[ time 96 ] IDLE
[ time 97 ] IDLE
[ time 98 ] IO_DONE by JOB 0
[ time 98 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 7 (of 36) ]
[ time 99 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 6 (of 36) ]
[ time 100 ] IO_START by JOB 0
IO DONE
[ time 100 ] IDLE
[ time 101 ] IDLE
[ time 102 ] IDLE
[ time 103 ] IDLE
[ time 104 ] IDLE
[ time 105 ] IO_DONE by JOB 0
[ time 105 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 5 (of 36) ]
[ time 106 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 4 (of 36) ]
[ time 107 ] IO_START by JOB 0
IO DONE
[ time 107 ] IDLE
[ time 108 ] IDLE
[ time 109 ] IDLE
[ time 110 ] IDLE
[ time 111 ] IDLE
[ time 112 ] IO_DONE by JOB 0
[ time 112 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 3 (of 36) ]
[ time 113 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 2 (of 36) ]
[ time 114 ] IO_START by JOB 0
IO DONE
[ time 114 ] IDLE
[ time 115 ] IDLE
[ time 116 ] IDLE
[ time 117 ] IDLE
[ time 118 ] IDLE
[ time 119 ] IO_DONE by JOB 0
[ time 119 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 1 (of 36) ]
[ time 120 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 0 (of 36) ]
[ time 121 ] FINISHED JOB 0

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround 121
  Job  1: startTime   0 - response   2 - turnaround   5

  Avg  1: startTime n/a - response 1.00 - turnaround 63.00
- Reasoning / 理由：
本次实验开启 stayAfterIO=True，boost=0，iobump=False。基础调度设置为 3 个队列，数值越大优先级越高，每个队列 quantum=10、allotment=1。stayAfterIO=True 的规则是：作业完成 I/O 之后，直接放到最高优先级队列 priority 2，而不是回到发起 I/O 前的队列。Job0 是 I/O 密集型作业，每运行 2 个 CPU 时间就发起 I/O；Job1 是短作业。Job0 每次 I/O 结束都会回到最高优先级，不会耗尽额度、不会发生降级。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：从 trace 可见，Job0 每次 I/O 完成后都进入 priority 2，全程维持最高优先级，没有降级。Job1 在 Job0 第一次 I/O 阻塞时被调度，快速执行完毕。该参数专门优待交互式、频繁 I/O 的任务，符合 MLFQ 面向交互程序的设计思路；但弊端是，只要任务持续不断发起 I/O，就可以永久占据高优先级，会压制 CPU 密集任务，引发饥饿。本实验里 Job0 虽然总共需要大量 CPU 时间，但依靠高频 I/O 和 stayAfterIO 机制一直留在最高优先级运行。


## Q4
- Prediction / 预测：python3 mlfq.py -s 2029 -j 2 -I 
Here is the list of inputs:
OPTIONS jobs 2
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump True


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  72 - ioFreq   5
  Job  1: startTime   0 - runTime  92 - ioFreq   7


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 71 (of 72) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 70 (of 72) ]
[ time 2 ] Run JOB 0 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 69 (of 72) ]
[ time 3 ] Run JOB 0 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 68 (of 72) ]
[ time 4 ] Run JOB 0 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 67 (of 72) ]
[ time 5 ] IO_START by JOB 0
IO DONE
[ time 5 ] Run JOB 1 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 91 (of 92) ]
[ time 6 ] Run JOB 1 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 90 (of 92) ]
[ time 7 ] Run JOB 1 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 89 (of 92) ]
[ time 8 ] Run JOB 1 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 88 (of 92) ]
[ time 9 ] Run JOB 1 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 87 (of 92) ]
[ time 10 ] IO_DONE by JOB 0
[ time 10 ] Run JOB 0 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 66 (of 72) ]
[ time 11 ] Run JOB 0 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 65 (of 72) ]
[ time 12 ] Run JOB 0 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 64 (of 72) ]
[ time 13 ] Run JOB 0 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 63 (of 72) ]
[ time 14 ] Run JOB 0 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 62 (of 72) ]
[ time 15 ] IO_START by JOB 0
IO DONE
[ time 15 ] Run JOB 1 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 86 (of 92) ]
[ time 16 ] Run JOB 1 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 85 (of 92) ]
[ time 17 ] IO_START by JOB 1
IO DONE
[ time 17 ] IDLE
[ time 18 ] IDLE
[ time 19 ] IDLE
[ time 20 ] IO_DONE by JOB 0
[ time 20 ] Run JOB 0 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 61 (of 72) ]
[ time 21 ] Run JOB 0 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 60 (of 72) ]
[ time 22 ] IO_DONE by JOB 1
[ time 22 ] Run JOB 1 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 84 (of 92) ]
[ time 23 ] Run JOB 1 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 83 (of 92) ]
[ time 24 ] Run JOB 1 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 82 (of 92) ]
[ time 25 ] Run JOB 0 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 59 (of 72) ]
[ time 26 ] Run JOB 0 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 58 (of 72) ]
[ time 27 ] Run JOB 0 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 57 (of 72) ]
[ time 28 ] IO_START by JOB 0
IO DONE
[ time 28 ] Run JOB 1 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 81 (of 92) ]
[ time 29 ] Run JOB 1 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 80 (of 92) ]
[ time 30 ] Run JOB 1 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 79 (of 92) ]
[ time 31 ] Run JOB 1 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 78 (of 92) ]
[ time 32 ] IO_START by JOB 1
IO DONE
[ time 32 ] IDLE
[ time 33 ] IO_DONE by JOB 0
[ time 33 ] Run JOB 0 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 56 (of 72) ]
[ time 34 ] Run JOB 0 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 55 (of 72) ]
[ time 35 ] Run JOB 0 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 54 (of 72) ]
[ time 36 ] Run JOB 0 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 53 (of 72) ]
[ time 37 ] IO_DONE by JOB 1
[ time 37 ] Run JOB 1 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 77 (of 92) ]
[ time 38 ] Run JOB 1 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 76 (of 92) ]
[ time 39 ] Run JOB 1 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 75 (of 92) ]
[ time 40 ] Run JOB 1 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 74 (of 92) ]
[ time 41 ] Run JOB 1 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 73 (of 92) ]
[ time 42 ] Run JOB 1 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 72 (of 92) ]
[ time 43 ] Run JOB 0 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 52 (of 72) ]
[ time 44 ] IO_START by JOB 0
IO DONE
[ time 44 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 71 (of 92) ]
[ time 45 ] IO_START by JOB 1
IO DONE
[ time 45 ] IDLE
[ time 46 ] IDLE
[ time 47 ] IDLE
[ time 48 ] IDLE
[ time 49 ] IO_DONE by JOB 0
[ time 49 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 51 (of 72) ]
[ time 50 ] IO_DONE by JOB 1
[ time 50 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 70 (of 92) ]
[ time 51 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 69 (of 92) ]
[ time 52 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 68 (of 92) ]
[ time 53 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 67 (of 92) ]
[ time 54 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 66 (of 92) ]
[ time 55 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 65 (of 92) ]
[ time 56 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 64 (of 92) ]
[ time 57 ] IO_START by JOB 1
IO DONE
[ time 57 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 50 (of 72) ]
[ time 58 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 49 (of 72) ]
[ time 59 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 48 (of 72) ]
[ time 60 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 47 (of 72) ]
[ time 61 ] IO_START by JOB 0
IO DONE
[ time 61 ] IDLE
[ time 62 ] IO_DONE by JOB 1
[ time 62 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 63 (of 92) ]
[ time 63 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 62 (of 92) ]
[ time 64 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 61 (of 92) ]
[ time 65 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 60 (of 92) ]
[ time 66 ] IO_DONE by JOB 0
[ time 66 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 46 (of 72) ]
[ time 67 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 45 (of 72) ]
[ time 68 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 44 (of 72) ]
[ time 69 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 43 (of 72) ]
[ time 70 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 42 (of 72) ]
[ time 71 ] IO_START by JOB 0
IO DONE
[ time 71 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 59 (of 92) ]
[ time 72 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 58 (of 92) ]
[ time 73 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 57 (of 92) ]
[ time 74 ] IO_START by JOB 1
IO DONE
[ time 74 ] IDLE
[ time 75 ] IDLE
[ time 76 ] IO_DONE by JOB 0
[ time 76 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 41 (of 72) ]
[ time 77 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 40 (of 72) ]
[ time 78 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 39 (of 72) ]
[ time 79 ] IO_DONE by JOB 1
[ time 79 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 56 (of 92) ]
[ time 80 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 55 (of 92) ]
[ time 81 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 54 (of 92) ]
[ time 82 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 53 (of 92) ]
[ time 83 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 52 (of 92) ]
[ time 84 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 38 (of 72) ]
[ time 85 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 37 (of 72) ]
[ time 86 ] IO_START by JOB 0
IO DONE
[ time 86 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 51 (of 92) ]
[ time 87 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 50 (of 92) ]
[ time 88 ] IO_START by JOB 1
IO DONE
[ time 88 ] IDLE
[ time 89 ] IDLE
[ time 90 ] IDLE
[ time 91 ] IO_DONE by JOB 0
[ time 91 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 36 (of 72) ]
[ time 92 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 35 (of 72) ]
[ time 93 ] IO_DONE by JOB 1
[ time 93 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 49 (of 92) ]
[ time 94 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 48 (of 92) ]
[ time 95 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 47 (of 92) ]
[ time 96 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 46 (of 92) ]
[ time 97 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 45 (of 92) ]
[ time 98 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 44 (of 92) ]
[ time 99 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 43 (of 92) ]
[ time 100 ] IO_START by JOB 1
IO DONE
[ time 100 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 34 (of 72) ]
[ time 101 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 33 (of 72) ]
[ time 102 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 32 (of 72) ]
[ time 103 ] IO_START by JOB 0
IO DONE
[ time 103 ] IDLE
[ time 104 ] IDLE
[ time 105 ] IO_DONE by JOB 1
[ time 105 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 42 (of 92) ]
[ time 106 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 41 (of 92) ]
[ time 107 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 40 (of 92) ]
[ time 108 ] IO_DONE by JOB 0
[ time 108 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 31 (of 72) ]
[ time 109 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 30 (of 72) ]
[ time 110 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 29 (of 72) ]
[ time 111 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 28 (of 72) ]
[ time 112 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 27 (of 72) ]
[ time 113 ] IO_START by JOB 0
IO DONE
[ time 113 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 39 (of 92) ]
[ time 114 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 38 (of 92) ]
[ time 115 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 37 (of 92) ]
[ time 116 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 36 (of 92) ]
[ time 117 ] IO_START by JOB 1
IO DONE
[ time 117 ] IDLE
[ time 118 ] IO_DONE by JOB 0
[ time 118 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 26 (of 72) ]
[ time 119 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 25 (of 72) ]
[ time 120 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 24 (of 72) ]
[ time 121 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 23 (of 72) ]
[ time 122 ] IO_DONE by JOB 1
[ time 122 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 35 (of 92) ]
[ time 123 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 34 (of 92) ]
[ time 124 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 33 (of 92) ]
[ time 125 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 32 (of 92) ]
[ time 126 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 22 (of 72) ]
[ time 127 ] IO_START by JOB 0
IO DONE
[ time 127 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 31 (of 92) ]
[ time 128 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 30 (of 92) ]
[ time 129 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 29 (of 92) ]
[ time 130 ] IO_START by JOB 1
IO DONE
[ time 130 ] IDLE
[ time 131 ] IDLE
[ time 132 ] IO_DONE by JOB 0
[ time 132 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 21 (of 72) ]
[ time 133 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 20 (of 72) ]
[ time 134 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 19 (of 72) ]
[ time 135 ] IO_DONE by JOB 1
[ time 135 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 28 (of 92) ]
[ time 136 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 27 (of 92) ]
[ time 137 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 26 (of 92) ]
[ time 138 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 25 (of 92) ]
[ time 139 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 24 (of 92) ]
[ time 140 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 23 (of 92) ]
[ time 141 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 22 (of 92) ]
[ time 142 ] IO_START by JOB 1
IO DONE
[ time 142 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 18 (of 72) ]
[ time 143 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 17 (of 72) ]
[ time 144 ] IO_START by JOB 0
IO DONE
[ time 144 ] IDLE
[ time 145 ] IDLE
[ time 146 ] IDLE
[ time 147 ] IO_DONE by JOB 1
[ time 147 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 21 (of 92) ]
[ time 148 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 20 (of 92) ]
[ time 149 ] IO_DONE by JOB 0
[ time 149 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 16 (of 72) ]
[ time 150 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 15 (of 72) ]
[ time 151 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 14 (of 72) ]
[ time 152 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 13 (of 72) ]
[ time 153 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 12 (of 72) ]
[ time 154 ] IO_START by JOB 0
IO DONE
[ time 154 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 19 (of 92) ]
[ time 155 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 18 (of 92) ]
[ time 156 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 17 (of 92) ]
[ time 157 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 16 (of 92) ]
[ time 158 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 15 (of 92) ]
[ time 159 ] IO_START by JOB 1
IO DONE
[ time 159 ] IO_DONE by JOB 0
[ time 159 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 11 (of 72) ]
[ time 160 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 10 (of 72) ]
[ time 161 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 9 (of 72) ]
[ time 162 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 8 (of 72) ]
[ time 163 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 7 (of 72) ]
[ time 164 ] IO_START by JOB 0
IO DONE
[ time 164 ] IO_DONE by JOB 1
[ time 164 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 14 (of 92) ]
[ time 165 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 13 (of 92) ]
[ time 166 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 12 (of 92) ]
[ time 167 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 11 (of 92) ]
[ time 168 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 10 (of 92) ]
[ time 169 ] IO_DONE by JOB 0
[ time 169 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 6 (of 72) ]
[ time 170 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 5 (of 72) ]
[ time 171 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 4 (of 72) ]
[ time 172 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 3 (of 72) ]
[ time 173 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 2 (of 72) ]
[ time 174 ] IO_START by JOB 0
IO DONE
[ time 174 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 9 (of 92) ]
[ time 175 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 8 (of 92) ]
[ time 176 ] IO_START by JOB 1
IO DONE
[ time 176 ] IDLE
[ time 177 ] IDLE
[ time 178 ] IDLE
[ time 179 ] IO_DONE by JOB 0
[ time 179 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 1 (of 72) ]
[ time 180 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 0 (of 72) ]
[ time 181 ] FINISHED JOB 0
[ time 181 ] IO_DONE by JOB 1
[ time 181 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 7 (of 92) ]
[ time 182 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 6 (of 92) ]
[ time 183 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 5 (of 92) ]
[ time 184 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 4 (of 92) ]
[ time 185 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 3 (of 92) ]
[ time 186 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 2 (of 92) ]
[ time 187 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 1 (of 92) ]
[ time 188 ] IO_START by JOB 1
IO DONE
[ time 188 ] IDLE
[ time 189 ] IDLE
[ time 190 ] IDLE
[ time 191 ] IDLE
[ time 192 ] IDLE
[ time 193 ] IO_DONE by JOB 1
[ time 193 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 0 (of 92) ]
[ time 194 ] FINISHED JOB 1

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround 181
  Job  1: startTime   0 - response   5 - turnaround 194

  Avg  1: startTime n/a - response 2.50 - turnaround 187.50
- Reasoning / 理由：本次实验开启 iobump=True，boost=0，stayAfterIO=False。调度一共 3 个优先级队列，priority 数字越大优先级越高，每个队列的时间片 quantum=10、配额 allotment=1。iobump 规则：作业完成 I/O 之后，向上提升一级优先级；如果已经在最高优先级队列，则保持不变。作业在当前队列耗尽 allotment 配额之后，正常降级到下一级队列。Job0、Job1 都是 I/O 密集型任务，只有 I/O 完成时才会拿到优先级奖励。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：从 trace 可以观察到，两个作业在耗尽队列配额后会逐步降级；每当 I/O 完成，作业会提升一级优先级，获得调度机会。对比 stayAfterIO（直接送最高优先级），iobump 的奖励更温和，不会让 I/O 任务永久霸占最高队列，兼顾 I/O 密集交互任务和 CPU 密集任务。但奖励幅度有限，随着持续运行，两个作业后期都长期停留在最低优先级 priority 0 队列执行，周转时间变长。

## Q5
- Prediction / 预测：python3 mlfq.py -s 2030 -j 3 -n 2 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 2
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  29 - ioFreq   4
  Job  1: startTime   0 - runTime  50 - ioFreq   5
  Job  2: startTime   0 - runTime  46 - ioFreq   4


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] JOB BEGINS by JOB 2
[ time 0 ] Run JOB 0 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 28 (of 29) ]
[ time 1 ] Run JOB 0 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 27 (of 29) ]
[ time 2 ] Run JOB 0 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 26 (of 29) ]
[ time 3 ] Run JOB 0 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 25 (of 29) ]
[ time 4 ] IO_START by JOB 0
IO DONE
[ time 4 ] Run JOB 1 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 49 (of 50) ]
[ time 5 ] Run JOB 1 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 48 (of 50) ]
[ time 6 ] Run JOB 1 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 47 (of 50) ]
[ time 7 ] Run JOB 1 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 46 (of 50) ]
[ time 8 ] Run JOB 1 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 45 (of 50) ]
[ time 9 ] IO_START by JOB 1
IO DONE
[ time 9 ] IO_DONE by JOB 0
[ time 9 ] Run JOB 2 at PRIORITY 1 [ TICKS 9 ALLOT 1 TIME 45 (of 46) ]
[ time 10 ] Run JOB 2 at PRIORITY 1 [ TICKS 8 ALLOT 1 TIME 44 (of 46) ]
[ time 11 ] Run JOB 2 at PRIORITY 1 [ TICKS 7 ALLOT 1 TIME 43 (of 46) ]
[ time 12 ] Run JOB 2 at PRIORITY 1 [ TICKS 6 ALLOT 1 TIME 42 (of 46) ]
[ time 13 ] IO_START by JOB 2
IO DONE
[ time 13 ] Run JOB 0 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 24 (of 29) ]
[ time 14 ] IO_DONE by JOB 1
[ time 14 ] Run JOB 0 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 23 (of 29) ]
[ time 15 ] Run JOB 0 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 22 (of 29) ]
[ time 16 ] Run JOB 0 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 21 (of 29) ]
[ time 17 ] IO_START by JOB 0
IO DONE
[ time 17 ] Run JOB 1 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 44 (of 50) ]
[ time 18 ] IO_DONE by JOB 2
[ time 18 ] Run JOB 1 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 43 (of 50) ]
[ time 19 ] Run JOB 1 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 42 (of 50) ]
[ time 20 ] Run JOB 1 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 41 (of 50) ]
[ time 21 ] Run JOB 1 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 40 (of 50) ]
[ time 22 ] IO_START by JOB 1
IO DONE
[ time 22 ] IO_DONE by JOB 0
[ time 22 ] Run JOB 2 at PRIORITY 1 [ TICKS 5 ALLOT 1 TIME 41 (of 46) ]
[ time 23 ] Run JOB 2 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 40 (of 46) ]
[ time 24 ] Run JOB 2 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 39 (of 46) ]
[ time 25 ] Run JOB 2 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 38 (of 46) ]
[ time 26 ] IO_START by JOB 2
IO DONE
[ time 26 ] Run JOB 0 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 20 (of 29) ]
[ time 27 ] IO_DONE by JOB 1
[ time 27 ] Run JOB 0 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 19 (of 29) ]
[ time 28 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 39 (of 50) ]
[ time 29 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 38 (of 50) ]
[ time 30 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 37 (of 50) ]
[ time 31 ] IO_DONE by JOB 2
[ time 31 ] Run JOB 2 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 37 (of 46) ]
[ time 32 ] Run JOB 2 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 36 (of 46) ]
[ time 33 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 36 (of 50) ]
[ time 34 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 35 (of 50) ]
[ time 35 ] IO_START by JOB 1
IO DONE
[ time 35 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 18 (of 29) ]
[ time 36 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 17 (of 29) ]
[ time 37 ] IO_START by JOB 0
IO DONE
[ time 37 ] Run JOB 2 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 35 (of 46) ]
[ time 38 ] Run JOB 2 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 34 (of 46) ]
[ time 39 ] IO_START by JOB 2
IO DONE
[ time 39 ] IDLE
[ time 40 ] IO_DONE by JOB 1
[ time 40 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 34 (of 50) ]
[ time 41 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 33 (of 50) ]
[ time 42 ] IO_DONE by JOB 0
[ time 42 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 32 (of 50) ]
[ time 43 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 31 (of 50) ]
[ time 44 ] IO_DONE by JOB 2
[ time 44 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 30 (of 50) ]
[ time 45 ] IO_START by JOB 1
IO DONE
[ time 45 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 16 (of 29) ]
[ time 46 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 15 (of 29) ]
[ time 47 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 14 (of 29) ]
[ time 48 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 13 (of 29) ]
[ time 49 ] IO_START by JOB 0
IO DONE
[ time 49 ] Run JOB 2 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 33 (of 46) ]
[ time 50 ] IO_DONE by JOB 1
[ time 50 ] Run JOB 2 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 32 (of 46) ]
[ time 51 ] Run JOB 2 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 31 (of 46) ]
[ time 52 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 30 (of 46) ]
[ time 53 ] IO_START by JOB 2
IO DONE
[ time 53 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 29 (of 50) ]
[ time 54 ] IO_DONE by JOB 0
[ time 54 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 28 (of 50) ]
[ time 55 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 27 (of 50) ]
[ time 56 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 26 (of 50) ]
[ time 57 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 25 (of 50) ]
[ time 58 ] IO_START by JOB 1
IO DONE
[ time 58 ] IO_DONE by JOB 2
[ time 58 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 12 (of 29) ]
[ time 59 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 11 (of 29) ]
[ time 60 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 10 (of 29) ]
[ time 61 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 9 (of 29) ]
[ time 62 ] IO_START by JOB 0
IO DONE
[ time 62 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 29 (of 46) ]
[ time 63 ] IO_DONE by JOB 1
[ time 63 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 28 (of 46) ]
[ time 64 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 27 (of 46) ]
[ time 65 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 26 (of 46) ]
[ time 66 ] IO_START by JOB 2
IO DONE
[ time 66 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 24 (of 50) ]
[ time 67 ] IO_DONE by JOB 0
[ time 67 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 23 (of 50) ]
[ time 68 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 22 (of 50) ]
[ time 69 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 21 (of 50) ]
[ time 70 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 20 (of 50) ]
[ time 71 ] IO_START by JOB 1
IO DONE
[ time 71 ] IO_DONE by JOB 2
[ time 71 ] Run JOB 0 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 8 (of 29) ]
[ time 72 ] Run JOB 0 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 7 (of 29) ]
[ time 73 ] Run JOB 0 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 6 (of 29) ]
[ time 74 ] Run JOB 0 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 5 (of 29) ]
[ time 75 ] IO_START by JOB 0
IO DONE
[ time 75 ] Run JOB 2 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 25 (of 46) ]
[ time 76 ] IO_DONE by JOB 1
[ time 76 ] Run JOB 2 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 24 (of 46) ]
[ time 77 ] Run JOB 2 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 23 (of 46) ]
[ time 78 ] Run JOB 2 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 22 (of 46) ]
[ time 79 ] IO_START by JOB 2
IO DONE
[ time 79 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 19 (of 50) ]
[ time 80 ] IO_DONE by JOB 0
[ time 80 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 18 (of 50) ]
[ time 81 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 17 (of 50) ]
[ time 82 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 16 (of 50) ]
[ time 83 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 15 (of 50) ]
[ time 84 ] IO_START by JOB 1
IO DONE
[ time 84 ] IO_DONE by JOB 2
[ time 84 ] Run JOB 0 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 4 (of 29) ]
[ time 85 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 3 (of 29) ]
[ time 86 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 2 (of 29) ]
[ time 87 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 1 (of 29) ]
[ time 88 ] IO_START by JOB 0
IO DONE
[ time 88 ] Run JOB 2 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 21 (of 46) ]
[ time 89 ] IO_DONE by JOB 1
[ time 89 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 20 (of 46) ]
[ time 90 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 19 (of 46) ]
[ time 91 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 18 (of 46) ]
[ time 92 ] IO_START by JOB 2
IO DONE
[ time 92 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 14 (of 50) ]
[ time 93 ] IO_DONE by JOB 0
[ time 93 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 13 (of 50) ]
[ time 94 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 12 (of 50) ]
[ time 95 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 11 (of 50) ]
[ time 96 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 10 (of 50) ]
[ time 97 ] IO_START by JOB 1
IO DONE
[ time 97 ] IO_DONE by JOB 2
[ time 97 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 0 (of 29) ]
[ time 98 ] FINISHED JOB 0
[ time 98 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 17 (of 46) ]
[ time 99 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 16 (of 46) ]
[ time 100 ] Run JOB 2 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 15 (of 46) ]
[ time 101 ] Run JOB 2 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 14 (of 46) ]
[ time 102 ] IO_START by JOB 2
IO DONE
[ time 102 ] IO_DONE by JOB 1
[ time 102 ] Run JOB 1 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 9 (of 50) ]
[ time 103 ] Run JOB 1 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 8 (of 50) ]
[ time 104 ] Run JOB 1 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 7 (of 50) ]
[ time 105 ] Run JOB 1 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 6 (of 50) ]
[ time 106 ] Run JOB 1 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 5 (of 50) ]
[ time 107 ] IO_START by JOB 1
IO DONE
[ time 107 ] IO_DONE by JOB 2
[ time 107 ] Run JOB 2 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 13 (of 46) ]
[ time 108 ] Run JOB 2 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 12 (of 46) ]
[ time 109 ] Run JOB 2 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 11 (of 46) ]
[ time 110 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 10 (of 46) ]
[ time 111 ] IO_START by JOB 2
IO DONE
[ time 111 ] IDLE
[ time 112 ] IO_DONE by JOB 1
[ time 112 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 4 (of 50) ]
[ time 113 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 3 (of 50) ]
[ time 114 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 2 (of 50) ]
[ time 115 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 1 (of 50) ]
[ time 116 ] IO_DONE by JOB 2
[ time 116 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 0 (of 50) ]
[ time 117 ] FINISHED JOB 1
[ time 117 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 9 (of 46) ]
[ time 118 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 8 (of 46) ]
[ time 119 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 7 (of 46) ]
[ time 120 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 6 (of 46) ]
[ time 121 ] IO_START by JOB 2
IO DONE
[ time 121 ] IDLE
[ time 122 ] IDLE
[ time 123 ] IDLE
[ time 124 ] IDLE
[ time 125 ] IDLE
[ time 126 ] IO_DONE by JOB 2
[ time 126 ] Run JOB 2 at PRIORITY 0 [ TICKS 9 ALLOT 1 TIME 5 (of 46) ]
[ time 127 ] Run JOB 2 at PRIORITY 0 [ TICKS 8 ALLOT 1 TIME 4 (of 46) ]
[ time 128 ] Run JOB 2 at PRIORITY 0 [ TICKS 7 ALLOT 1 TIME 3 (of 46) ]
[ time 129 ] Run JOB 2 at PRIORITY 0 [ TICKS 6 ALLOT 1 TIME 2 (of 46) ]
[ time 130 ] IO_START by JOB 2
IO DONE
[ time 130 ] IDLE
[ time 131 ] IDLE
[ time 132 ] IDLE
[ time 133 ] IDLE
[ time 134 ] IDLE
[ time 135 ] IO_DONE by JOB 2
[ time 135 ] Run JOB 2 at PRIORITY 0 [ TICKS 5 ALLOT 1 TIME 1 (of 46) ]
[ time 136 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 0 (of 46) ]
[ time 137 ] FINISHED JOB 2

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround  98
  Job  1: startTime   0 - response   4 - turnaround 117
  Job  2: startTime   0 - response   9 - turnaround 137

  Avg  2: startTime n/a - response 4.33 - turnaround 117.33
- Reasoning / 理由：本次实验配置 2 个优先级队列，优先级数值越大优先级越高，每个队列时间片 quantum=10、配额 allotment=1；boost=0，stayAfterIO=False，iobump=False，不开启任何 I/O 奖励机制。所有作业一开始进入最高优先级队列 priority 1；作业在当前队列耗尽分配的 allotment 配额后，才会降级到更低优先级队列；作业发起 I/O 主动让出 CPU 时，不会消耗配额，I/O 完成后停留在原来的队列，不会自动升优先级。三个作业都是 I/O 密集型，会周期性触发 I/O 并释放 CPU。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：从运行轨迹可以看到，作业初始都在 priority 1 调度；只要配额没有耗尽，I/O 结束后仍然留在高优先级队列；一旦某个作业在当前队列用完 allotment，就会被降级到 priority 0，之后 I/O 也无法重新回到高优先级。随着调度推进，三个作业先后落入最低优先级队列，在低优先级里轮转执行。因为没有 I/O 奖励，I/O 密集任务无法借助 I/O 等待重新抢占高优先级，MLFQ 对交互式任务的优待效果消失。Job0 最先完成，Job2 周转时间最长，平均响应时间 4.33，平均周转时间 117.33。对比开启 iobump 或者 stayAfterIO 的配置，该策略对 I/O 密集型任务不友好。


## Q6
- Prediction / 预测：python3 mlfq.py -s 2031 -j 3 -q 5 
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is   5
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is   5
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is   5
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  66 - ioFreq   3
  Job  1: startTime   0 - runTime  77 - ioFreq   8
  Job  2: startTime   0 - runTime  44 - ioFreq   6


Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] JOB BEGINS by JOB 2
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 65 (of 66) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 64 (of 66) ]
[ time 2 ] Run JOB 0 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 63 (of 66) ]
[ time 3 ] IO_START by JOB 0
IO DONE
[ time 3 ] Run JOB 1 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 76 (of 77) ]
[ time 4 ] Run JOB 1 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 75 (of 77) ]
[ time 5 ] Run JOB 1 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 74 (of 77) ]
[ time 6 ] Run JOB 1 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 73 (of 77) ]
[ time 7 ] Run JOB 1 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 72 (of 77) ]
[ time 8 ] IO_DONE by JOB 0
[ time 8 ] Run JOB 2 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 43 (of 44) ]
[ time 9 ] Run JOB 2 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 42 (of 44) ]
[ time 10 ] Run JOB 2 at PRIORITY 2 [ TICKS 2 ALLOT 1 TIME 41 (of 44) ]
[ time 11 ] Run JOB 2 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 40 (of 44) ]
[ time 12 ] Run JOB 2 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 39 (of 44) ]
[ time 13 ] Run JOB 0 at PRIORITY 2 [ TICKS 1 ALLOT 1 TIME 62 (of 66) ]
[ time 14 ] Run JOB 0 at PRIORITY 2 [ TICKS 0 ALLOT 1 TIME 61 (of 66) ]
[ time 15 ] Run JOB 1 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 71 (of 77) ]
[ time 16 ] Run JOB 1 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 70 (of 77) ]
[ time 17 ] Run JOB 1 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 69 (of 77) ]
[ time 18 ] IO_START by JOB 1
IO DONE
[ time 18 ] Run JOB 2 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 38 (of 44) ]
[ time 19 ] IO_START by JOB 2
IO DONE
[ time 19 ] Run JOB 0 at PRIORITY 1 [ TICKS 4 ALLOT 1 TIME 60 (of 66) ]
[ time 20 ] IO_START by JOB 0
IO DONE
[ time 20 ] IDLE
[ time 21 ] IDLE
[ time 22 ] IDLE
[ time 23 ] IO_DONE by JOB 1
[ time 23 ] Run JOB 1 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 68 (of 77) ]
[ time 24 ] IO_DONE by JOB 2
[ time 24 ] Run JOB 1 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 67 (of 77) ]
[ time 25 ] IO_DONE by JOB 0
[ time 25 ] Run JOB 2 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 37 (of 44) ]
[ time 26 ] Run JOB 2 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 36 (of 44) ]
[ time 27 ] Run JOB 2 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 35 (of 44) ]
[ time 28 ] Run JOB 2 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 34 (of 44) ]
[ time 29 ] Run JOB 0 at PRIORITY 1 [ TICKS 3 ALLOT 1 TIME 59 (of 66) ]
[ time 30 ] Run JOB 0 at PRIORITY 1 [ TICKS 2 ALLOT 1 TIME 58 (of 66) ]
[ time 31 ] Run JOB 0 at PRIORITY 1 [ TICKS 1 ALLOT 1 TIME 57 (of 66) ]
[ time 32 ] IO_START by JOB 0
IO DONE
[ time 32 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 66 (of 77) ]
[ time 33 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 65 (of 77) ]
[ time 34 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 64 (of 77) ]
[ time 35 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 63 (of 77) ]
[ time 36 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 62 (of 77) ]
[ time 37 ] IO_DONE by JOB 0
[ time 37 ] Run JOB 0 at PRIORITY 1 [ TICKS 0 ALLOT 1 TIME 56 (of 66) ]
[ time 38 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 33 (of 44) ]
[ time 39 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 32 (of 44) ]
[ time 40 ] IO_START by JOB 2
IO DONE
[ time 40 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 61 (of 77) ]
[ time 41 ] IO_START by JOB 1
IO DONE
[ time 41 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 55 (of 66) ]
[ time 42 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 54 (of 66) ]
[ time 43 ] IO_START by JOB 0
IO DONE
[ time 43 ] IDLE
[ time 44 ] IDLE
[ time 45 ] IO_DONE by JOB 2
[ time 45 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 31 (of 44) ]
[ time 46 ] IO_DONE by JOB 1
[ time 46 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 30 (of 44) ]
[ time 47 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 29 (of 44) ]
[ time 48 ] IO_DONE by JOB 0
[ time 48 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 60 (of 77) ]
[ time 49 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 59 (of 77) ]
[ time 50 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 58 (of 77) ]
[ time 51 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 57 (of 77) ]
[ time 52 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 28 (of 44) ]
[ time 53 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 27 (of 44) ]
[ time 54 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 26 (of 44) ]
[ time 55 ] IO_START by JOB 2
IO DONE
[ time 55 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 53 (of 66) ]
[ time 56 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 52 (of 66) ]
[ time 57 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 51 (of 66) ]
[ time 58 ] IO_START by JOB 0
IO DONE
[ time 58 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 56 (of 77) ]
[ time 59 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 55 (of 77) ]
[ time 60 ] IO_DONE by JOB 2
[ time 60 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 54 (of 77) ]
[ time 61 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 53 (of 77) ]
[ time 62 ] IO_START by JOB 1
IO DONE
[ time 62 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 25 (of 44) ]
[ time 63 ] IO_DONE by JOB 0
[ time 63 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 24 (of 44) ]
[ time 64 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 50 (of 66) ]
[ time 65 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 49 (of 66) ]
[ time 66 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 48 (of 66) ]
[ time 67 ] IO_START by JOB 0
IO DONE
[ time 67 ] IO_DONE by JOB 1
[ time 67 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 23 (of 44) ]
[ time 68 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 22 (of 44) ]
[ time 69 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 21 (of 44) ]
[ time 70 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 20 (of 44) ]
[ time 71 ] IO_START by JOB 2
IO DONE
[ time 71 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 52 (of 77) ]
[ time 72 ] IO_DONE by JOB 0
[ time 72 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 51 (of 77) ]
[ time 73 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 50 (of 77) ]
[ time 74 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 49 (of 77) ]
[ time 75 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 48 (of 77) ]
[ time 76 ] IO_DONE by JOB 2
[ time 76 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 47 (of 77) ]
[ time 77 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 47 (of 66) ]
[ time 78 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 46 (of 66) ]
[ time 79 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 19 (of 44) ]
[ time 80 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 46 (of 77) ]
[ time 81 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 45 (of 77) ]
[ time 82 ] IO_START by JOB 1
IO DONE
[ time 82 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 45 (of 66) ]
[ time 83 ] IO_START by JOB 0
IO DONE
[ time 83 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 18 (of 44) ]
[ time 84 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 17 (of 44) ]
[ time 85 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 16 (of 44) ]
[ time 86 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 15 (of 44) ]
[ time 87 ] IO_DONE by JOB 1
[ time 87 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 14 (of 44) ]
[ time 88 ] IO_START by JOB 2
IO DONE
[ time 88 ] IO_DONE by JOB 0
[ time 88 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 44 (of 77) ]
[ time 89 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 43 (of 77) ]
[ time 90 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 42 (of 77) ]
[ time 91 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 44 (of 66) ]
[ time 92 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 43 (of 66) ]
[ time 93 ] IO_DONE by JOB 2
[ time 93 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 42 (of 66) ]
[ time 94 ] IO_START by JOB 0
IO DONE
[ time 94 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 41 (of 77) ]
[ time 95 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 40 (of 77) ]
[ time 96 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 39 (of 77) ]
[ time 97 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 38 (of 77) ]
[ time 98 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 37 (of 77) ]
[ time 99 ] IO_START by JOB 1
IO DONE
[ time 99 ] IO_DONE by JOB 0
[ time 99 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 13 (of 44) ]
[ time 100 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 12 (of 44) ]
[ time 101 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 11 (of 44) ]
[ time 102 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 10 (of 44) ]
[ time 103 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 9 (of 44) ]
[ time 104 ] IO_DONE by JOB 1
[ time 104 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 41 (of 66) ]
[ time 105 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 8 (of 44) ]
[ time 106 ] IO_START by JOB 2
IO DONE
[ time 106 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 36 (of 77) ]
[ time 107 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 35 (of 77) ]
[ time 108 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 34 (of 77) ]
[ time 109 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 33 (of 77) ]
[ time 110 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 32 (of 77) ]
[ time 111 ] IO_DONE by JOB 2
[ time 111 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 40 (of 66) ]
[ time 112 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 39 (of 66) ]
[ time 113 ] IO_START by JOB 0
IO DONE
[ time 113 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 31 (of 77) ]
[ time 114 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 30 (of 77) ]
[ time 115 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 29 (of 77) ]
[ time 116 ] IO_START by JOB 1
IO DONE
[ time 116 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 7 (of 44) ]
[ time 117 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 6 (of 44) ]
[ time 118 ] IO_DONE by JOB 0
[ time 118 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 5 (of 44) ]
[ time 119 ] Run JOB 2 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 4 (of 44) ]
[ time 120 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 38 (of 66) ]
[ time 121 ] IO_DONE by JOB 1
[ time 121 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 37 (of 66) ]
[ time 122 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 36 (of 66) ]
[ time 123 ] IO_START by JOB 0
IO DONE
[ time 123 ] Run JOB 2 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 3 (of 44) ]
[ time 124 ] Run JOB 2 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 2 (of 44) ]
[ time 125 ] IO_START by JOB 2
IO DONE
[ time 125 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 28 (of 77) ]
[ time 126 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 27 (of 77) ]
[ time 127 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 26 (of 77) ]
[ time 128 ] IO_DONE by JOB 0
[ time 128 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 25 (of 77) ]
[ time 129 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 24 (of 77) ]
[ time 130 ] IO_DONE by JOB 2
[ time 130 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 23 (of 77) ]
[ time 131 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 22 (of 77) ]
[ time 132 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 35 (of 66) ]
[ time 133 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 34 (of 66) ]
[ time 134 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 33 (of 66) ]
[ time 135 ] IO_START by JOB 0
IO DONE
[ time 135 ] Run JOB 2 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 1 (of 44) ]
[ time 136 ] Run JOB 2 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 0 (of 44) ]
[ time 137 ] FINISHED JOB 2
[ time 137 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 21 (of 77) ]
[ time 138 ] IO_START by JOB 1
IO DONE
[ time 138 ] IDLE
[ time 139 ] IDLE
[ time 140 ] IO_DONE by JOB 0
[ time 140 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 32 (of 66) ]
[ time 141 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 31 (of 66) ]
[ time 142 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 30 (of 66) ]
[ time 143 ] IO_START by JOB 0
IO DONE
[ time 143 ] IO_DONE by JOB 1
[ time 143 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 20 (of 77) ]
[ time 144 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 19 (of 77) ]
[ time 145 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 18 (of 77) ]
[ time 146 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 17 (of 77) ]
[ time 147 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 16 (of 77) ]
[ time 148 ] IO_DONE by JOB 0
[ time 148 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 15 (of 77) ]
[ time 149 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 14 (of 77) ]
[ time 150 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 13 (of 77) ]
[ time 151 ] IO_START by JOB 1
IO DONE
[ time 151 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 29 (of 66) ]
[ time 152 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 28 (of 66) ]
[ time 153 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 27 (of 66) ]
[ time 154 ] IO_START by JOB 0
IO DONE
[ time 154 ] IDLE
[ time 155 ] IDLE
[ time 156 ] IO_DONE by JOB 1
[ time 156 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 12 (of 77) ]
[ time 157 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 11 (of 77) ]
[ time 158 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 10 (of 77) ]
[ time 159 ] IO_DONE by JOB 0
[ time 159 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 9 (of 77) ]
[ time 160 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 8 (of 77) ]
[ time 161 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 7 (of 77) ]
[ time 162 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 26 (of 66) ]
[ time 163 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 6 (of 77) ]
[ time 164 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 5 (of 77) ]
[ time 165 ] IO_START by JOB 1
IO DONE
[ time 165 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 25 (of 66) ]
[ time 166 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 24 (of 66) ]
[ time 167 ] IO_START by JOB 0
IO DONE
[ time 167 ] IDLE
[ time 168 ] IDLE
[ time 169 ] IDLE
[ time 170 ] IO_DONE by JOB 1
[ time 170 ] Run JOB 1 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 4 (of 77) ]
[ time 171 ] Run JOB 1 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 3 (of 77) ]
[ time 172 ] IO_DONE by JOB 0
[ time 172 ] Run JOB 1 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 2 (of 77) ]
[ time 173 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 23 (of 66) ]
[ time 174 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 22 (of 66) ]
[ time 175 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 21 (of 66) ]
[ time 176 ] IO_START by JOB 0
IO DONE
[ time 176 ] Run JOB 1 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 1 (of 77) ]
[ time 177 ] Run JOB 1 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 0 (of 77) ]
[ time 178 ] FINISHED JOB 1
[ time 178 ] IDLE
[ time 179 ] IDLE
[ time 180 ] IDLE
[ time 181 ] IO_DONE by JOB 0
[ time 181 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 20 (of 66) ]
[ time 182 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 19 (of 66) ]
[ time 183 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 18 (of 66) ]
[ time 184 ] IO_START by JOB 0
IO DONE
[ time 184 ] IDLE
[ time 185 ] IDLE
[ time 186 ] IDLE
[ time 187 ] IDLE
[ time 188 ] IDLE
[ time 189 ] IO_DONE by JOB 0
[ time 189 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 17 (of 66) ]
[ time 190 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 16 (of 66) ]
[ time 191 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 15 (of 66) ]
[ time 192 ] IO_START by JOB 0
IO DONE
[ time 192 ] IDLE
[ time 193 ] IDLE
[ time 194 ] IDLE
[ time 195 ] IDLE
[ time 196 ] IDLE
[ time 197 ] IO_DONE by JOB 0
[ time 197 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 14 (of 66) ]
[ time 198 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 13 (of 66) ]
[ time 199 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 12 (of 66) ]
[ time 200 ] IO_START by JOB 0
IO DONE
[ time 200 ] IDLE
[ time 201 ] IDLE
[ time 202 ] IDLE
[ time 203 ] IDLE
[ time 204 ] IDLE
[ time 205 ] IO_DONE by JOB 0
[ time 205 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 11 (of 66) ]
[ time 206 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 10 (of 66) ]
[ time 207 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 9 (of 66) ]
[ time 208 ] IO_START by JOB 0
IO DONE
[ time 208 ] IDLE
[ time 209 ] IDLE
[ time 210 ] IDLE
[ time 211 ] IDLE
[ time 212 ] IDLE
[ time 213 ] IO_DONE by JOB 0
[ time 213 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 8 (of 66) ]
[ time 214 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 7 (of 66) ]
[ time 215 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 6 (of 66) ]
[ time 216 ] IO_START by JOB 0
IO DONE
[ time 216 ] IDLE
[ time 217 ] IDLE
[ time 218 ] IDLE
[ time 219 ] IDLE
[ time 220 ] IDLE
[ time 221 ] IO_DONE by JOB 0
[ time 221 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 5 (of 66) ]
[ time 222 ] Run JOB 0 at PRIORITY 0 [ TICKS 3 ALLOT 1 TIME 4 (of 66) ]
[ time 223 ] Run JOB 0 at PRIORITY 0 [ TICKS 2 ALLOT 1 TIME 3 (of 66) ]
[ time 224 ] IO_START by JOB 0
IO DONE
[ time 224 ] IDLE
[ time 225 ] IDLE
[ time 226 ] IDLE
[ time 227 ] IDLE
[ time 228 ] IDLE
[ time 229 ] IO_DONE by JOB 0
[ time 229 ] Run JOB 0 at PRIORITY 0 [ TICKS 1 ALLOT 1 TIME 2 (of 66) ]
[ time 230 ] Run JOB 0 at PRIORITY 0 [ TICKS 0 ALLOT 1 TIME 1 (of 66) ]
[ time 231 ] Run JOB 0 at PRIORITY 0 [ TICKS 4 ALLOT 1 TIME 0 (of 66) ]
[ time 232 ] FINISHED JOB 0

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround 232
  Job  1: startTime   0 - response   3 - turnaround 178
  Job  2: startTime   0 - response   8 - turnaround 137

  Avg  2: startTime n/a - response 3.67 - turnaround 182.33
- Reasoning / 理由：本次实验配置 3 个优先级队列，优先级数值越大优先级越高，队列 2、1、0 的 quantum 均为 5，allotment 均为 1；boost=0，stayAfterIO=False，iobump=False，不开启 I/O 奖励机制。所有作业初始进入最高优先级队列 priority 2；作业在当前队列耗尽 allotment 配额后，降级到下一级更低优先级队列；作业发起 I/O 让出 CPU 时不会消耗配额，I/O 完成后停留在当前队列、放回队列尾部，不会自动提升优先级。三个作业均为 I/O 密集型，会周期性触发 I/O 并释放 CPU。
- Verified result / 验证结果：结果与预测一致。
- Analysis / 分析：从运行轨迹可以看到，所有作业一开始进入最高优先级队列 2，耗尽该队列的 allotment 后依次降级到队列 1、队列 0；I/O 完成后不会获得优先级提升，仅放回当前队列尾部。由于三层队列的时间片长度完全相同，降级仅仅是更换队列，不会获得更长的 CPU 时间片。Job2 总 CPU 需求最少，最先完成；Job0 是 I/O 最频繁的任务（每 3 个 tick 发起 I/O），反复 I/O、反复排队，最后周转时间最长，达到 232。平均响应时间 3.67，平均周转时间 182.33。相比 2 队列版本，3 层队列增加了一轮降级流程，任务要经过两次降级才进入最低优先级队列；但因为每层时间片一致，降级没有带来更长时间片的收益，仅仅多一层排队，长时间 I/O 密集任务依然会被困在最低优先级队列轮转，周转开销更高。

