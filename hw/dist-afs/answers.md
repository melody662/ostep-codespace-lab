# OSTEP Dist-afs Homework Answers

## 1
问题：Run a few simple cases to make sure you can predict what values will be read by clients. Vary the random seed flag (-s) and see if you can trace through and predict both intermediate values as well as the final values stored in the files. Also vary the number of files (-f), the number of clients (-C), and the read ratio (-r, from between 0 to 1) to make it a bit more challenging. You might also want to generate slightly longer traces to make for more interesting interactions, e.g., (-n 2 or higher).

- Prediction / 预测：
固定同一个随机种子 -s 时，随机序列是确定的，客户端的读写选择、读取的值、文件最终保存的值都可以预先推算。更换 -s，随机序列改变，读写行为和最终文件内容跟着变化。
-f：文件越多，客户端可选操作对象越多，交互情况更复杂；
-C：客户端数量越多，并发竞争更多；
-r：读比例接近 1 时，客户端大多执行读操作；接近 0 时大多执行写操作；
-n 增大，总操作次数变多，会出现更长、更多的并发交错轨迹。

- Reasoning / 理由：这个是文件读写并发模拟器。随机种子决定所有随机选择（选哪个文件、读还是写、写入什么值）。只要种子固定，随机数序列可复现，理论上可以一步步推演每一步中间状态和最终结果。 -r 控制读写概率：-r 0.8 代表 80% 概率读、20% 概率写。多客户端并发时，调度顺序会影响中间值，但固定种子 + 固定参数的前提下程序行为可复现。增大 -n 会产生更多操作，更容易观察竞争。

- Verified result / 验证结果：
#基础简单测试
执行命令1：python3 afs.py -s 10 -C 1 -f 1 -r 0.5 -n 1 -c
#换种子对比
执行命令2：python3 afs.py -s 20 -C 1 -f 1 -r 0.5 -n 1 -c
#多客户端、多文件、更长轨迹
执行命令3：python3 afs.py -s 10 -C 2 -f 2 -r 0.7 -n 3 -c -d 1
三组测试运行结果均和预期一致。固定随机种子、其余参数不变时，客户端动作序列、读取值以及服务器最终文件状态保持稳定；更换随机种子后，生成的操作发生改变，出现读或者写不同行为。增加客户端数量、文件数量与操作步数之后，可以观察到多客户端缓存、回写、回调失效流程，全部现象符合 AFS 模型规则。

- Analysis / 分析：
第一组种子 10 触发读操作，文件内容全程不变；种子 20 触发写操作，close 时向服务器提交新值，服务器文件更新。第三组双客户端场景中，客户端各自在 open 时拉取文件到本地缓存，读写操作优先在本地缓存执行；客户端写并且 close 之后，新版本推送至服务器，服务器主动发送 invalidate 回调，让其他客户端对应文件缓存失效。AFS 不会在写操作时立刻同步，只有 close 才提交修改，依靠 callback 机制在后续 open 时获取最新版本，这个机制牺牲即时一致性换取更好的分布式文件系统扩展性。

## 2
问题：Now do the same thing and see if you can predict each callback that the AFS server initiates. Try different random seeds, and make sure to use a high level of detailed feedback (e.g., -d 3) to see when callbacks occur when you have the program compute the answers for you (with -c). Can you guess exactly when each callback occurs? What is the precise condition for one to take place?

- Prediction / 预测：
只有客户端修改文件后执行 close，向服务器发起 putfile 提交新版本时，才有可能触发回调。服务器会向除本次写者之外、缓存表中存有该文件的所有客户端发送回调，使其缓存失效。 三组测试预期：
python afs.py -C 2 -n 2 -s 12 -c -d 3：c0 的 putfile 触发发给 c1 的回调；c1 的 putfile 触发发给 c0 的回调，合计 2 次回调。
python afs.py -C 2 -n 2 -s 7 -c -d 3：c1 的 putfile 触发发给 c0 的回调，合计 1 次回调。
python afs.py -C 3 -n 2 -s 19 -c -d 3：c0 第一次 putfile 时没有其他客户端缓存该文件，无回调；c0 第二次 putfile 触发发给 c1 的回调；c1 的 putfile 触发发给 c0 的回调，合计 2 次回调。

- Reasoning / 理由：putfile 只会出现在客户端关闭一份被修改过的文件；单纯只读之后关闭不会向服务器提交更新，也就不会产生回调。 服务器收到 putfile 时，检查其余所有客户端：只要该文件存在于客户端缓存表内，无论该文件当前是否被打开（refcnt 的取值）、缓存是否为脏，该客户端都会收到回调，缓存标记失效。如果此时没有其他客户端持有这份文件的缓存，则不发送回调。回调只在 putfile 发生的那一刻检查状态，不会补发给之后才打开该文件的客户端。

- Verified result / 验证结果：
执行命令1：python afs.py -C 2 -n 2 -s 12 -c -d 3
执行命令2：python afs.py -C 2 -n 2 -s 7 -c -d 3
执行命令3：python afs.py -C 3 -n 2 -s 19 -c -d 3
三条测试命令的运行输出与预先预测全部吻合。-s 12 包含两次 putfile，对应两次跨客户端回调；-s 7 只有一次有效的 putfile 和一次回调；-s 19 的第一次 putfile 没有其他客户端缓存目标文件，因此无回调，后续两次提交分别触发对应的回调。实验结果同时证实：refcnt = 0 和 refcnt > 0 的缓存条目，都能够正常接收回调并被标记失效。

- Analysis / 分析：回调是服务器处理 putfile 的即时动作，并不会延迟到其他客户端后续执行 open 或者 read 的时候才触发。 这里有两个容易混淆的点：第一，文件被更新不等于一定产生回调，如果没有其他客户端缓存该文件，即使提交新版本也没有回调；第二，回调不要求客户端正在打开该文件。只要文件在客户端缓存表中，就算已经 close、引用计数为 0，依旧会收到失效回调。 这个就是 AFS callback 一致性机制：客户端 open 时拉取完整文件到本地缓存，读写操作在本地完成；修改内容在 close 时才提交服务器；服务器主动通知持有旧缓存的客户端作废缓存，保证客户端下一次打开文件时拿到最新版本。

## 3
问题：Similar to above, run with some different random seeds and see if you can predict the exact cache state at each step. Cache state can be observed by running with -c and -d 7.

- Prediction / 预测：
缓存状态标记格式：[文件: data (v=valid, d=dirty, r=refcnt)]。
-C 2 -n 2 -s 12：可以逐事件预测两端客户端缓存状态。初始两端缓存均为空；后续随着 open、read、write、close、putfile、callback 依次发生，缓存的 data、有效位、脏标记、引用计数同步变化。c0 提交更新后 c1 缓存被置为无效；c1 在缓存无效但 fd 仍然打开的情况下继续写本地旧数据；c1 提交新版本后，c0 的缓存又被回调置为无效，c0 后续读取拿到缓存里的旧值，而不是服务器最新值。服务器最终文件值为 2。
-C 2 -n 3 -s 7：现有输出只保留尾部片段，无法逐行推断全部中间缓存状态；仅能预测末尾结果：c0、c1 缓存均为 a:1 v1 d0 r0，服务器文件值为 1。
-C 3 -n 2 -s 19：同样只有尾部输出可用。预测回调后 c0 缓存为 a:2 v0 d0 r0，c1 缓存为 a:3 v1 d0 r0；c2 后续 open 拉取服务器最新值 3；最终三个客户端缓存都持有值 3（有效、干净、引用计数为 0），服务器文件值为 3。


- Reasoning / 理由：
AFS 模拟器缓存规则：
open：本地没有有效缓存时，向服务器 getfile，拿到服务器当前值，标记 valid=1, dirty=0，引用计数 refcnt +1；本地已有有效缓存，则只增加引用计数。
read：读取本地缓存中的数据；即使缓存已经被回调置为 valid=0，只要文件描述符还处于打开状态，仍然读取本地缓存里保存的旧数据。
write：修改本地缓存 data，设置 dirty=1；写操作只作用在客户端本地，不会立刻同步到服务器。
close：如果文件标记为脏，执行 putfile 把新版本提交服务器，同时本地缓存改为干净 dirty=0；服务器更新文件内容，并向其他持有该文件缓存的客户端发送回调失效消息。
callback / invalidate：仅将对应缓存项的 valid 置为 0，缓存内的数据、引用计数保留不变，不会直接删除缓存。
refcnt：记录文件被打开且尚未关闭的次数，open 加一、close 减一，和 valid 有效位是相互独立的字段。
-d 7 是调试掩码（1 + 2 + 4），开启服务器事件、失效事件以及客户端缓存状态打印，输出中括号内就是每一步缓存快照。

- Verified result / 验证结果：
执行命令1：
python afs.py -C 2 -n 2 -s 12 -c -d 7
执行命令2：
python afs.py -C 2 -n 3 -s 7 -c -d 7
执行命令3：
python afs.py -C 3 -n 2 -s 19 -c -d 7
三组命令运行结果与预测相符。-s 12 的完整轨迹验证了整套缓存状态流转：回调只会作废有效位，不会清除缓存数据和引用计数；已经打开的文件描述符依旧操作本地副本，出现 “缓存无效但还可以读写旧数据” 的现象。-s 7 和 -s 19 只有末尾片段可供核对，末尾缓存状态、服务器最终值和预判一致；中间省略部分无法确认。

- Analysis / 分析：
本题重点区分 valid、dirty、refcnt 三个独立属性，这也是 AFS 缓存理解最容易出错的地方。 第一，回调失效不等于删除缓存，只是标记 valid=0，原有数据和引用计数保留；c1 在收到回调后，依靠还打开的 fd，继续基于旧缓存数据执行写操作。 第二，缓存失效不代表不能读。c0 在缓存被置为无效之后，依旧读到缓存里保存的旧值，而不是服务器最新版本。AFS 的语义是：已经打开的会话继续使用当时拿到的本地副本，下一次 open 才会重新拉取最新文件。 第三，写修改延迟提交。write 只改本地，只有 close 并且文件为脏时，才会通过 putfile 更新服务器。 另外，如果输出截断、中间轨迹缺失，就不能强行推断全部中间缓存状态；想要完整逐步追踪，必须拿到完整 -d 7 的输出。

## 4
问题：Now let’s construct some specific workloads. Run the simulation with -A oa1:w1:c1,oa1:r1:c1 flag. What are different possible values observed by client 1 when it reads the file a, when running with the random scheduler? (try different random seeds to see different outcomes)? Of all the possible schedule interleavings of the two clients’ operations, how many of them lead to client 1 reading the value 1, and how many reading the value 0?

- Prediction / 预测：
一共有 20 种合法执行交错。只有一种交错顺序：c0 完整走完 open、write、close 提交更新之后，c1 才执行 open、read、close，此时 c1 读到 1。剩下 19 种交错，c1 都会读到 0。 使用 -A 指定固定动作序列 oa1:w1:c1,oa1:r1:c1，配合不同随机种子、显式调度串测试：种子 1、种子 12、调度串 011100 对应的执行顺序都会让 c1 在 c0 完成 close 提交之前打开文件，读取结果为 0；调度串 000111 是唯一可以让 c1 读到 1 的交错。

- Reasoning / 理由：AFS 的修改是延迟提交的：write 仅修改客户端本地缓存，只有写者执行 close 并且文件为脏时，才会执行 putfile，更新服务器上的文件。 c1 读取到的值，取决于它 open 文件的时刻： 如果 c1 在 c0 的 close（putfile）之前执行 open：它拿到的是服务器旧值 0；就算后续收到回调失效，只要文件描述符已经打开，依然读取本地旧副本。 如果 c1 在 c0 的 close（putfile）之后执行 open：open 时从服务器拉取最新值，读到 1。 随机调度只是随机选择交错，不等于在全部 20 种交错上等概率均匀抽样，不能用少量运行结果估算概率。

- Verified result / 验证结果：
执行命令1：
python afs.py -C 2 -s 12 -A oa1:w1:c1,oa1:r1:c1 -c -d 7
执行命令2：
python afs.py -C 2 -s 1 -A oa1:w1:c1,oa1:r1:c1 -c -d 7
执行命令3：
python afs.py -C 2 -S 011100 -A oa1:w1:c1,oa1:r1:c1 -c -d 7
执行命令4：
python afs.py -C 2 -S 000111 -A oa1:w1:c1,oa1:r1:c1 -c -d 7
前三组运行输出一致：c1 的读取结果为 0，服务器最终文件值为 1，和预测吻合。使用调度串 000111 可以触发唯一合法交错，c1 读到更新后的值 1。

- Analysis / 分析：- 本题最容易出错的误区：不是比较 write 和 read 的先后顺序，而是比较 c1 的 open 和写者 c0 的 close（putfile）的先后。写发生在本地缓存，在 close 之前对服务器不可见；一旦 c1 提前 open，后续回调只能标记缓存无效，无法改变已经打开的 fd 对应的本地副本，依然读到旧值。
统计上，全部合法交错一共 20 种：只有 1 种交错可以读到新值 1，其余 19 种都会读到旧值 0。但要注意：少量随机运行结果只能证明存在读到 0 的情况，不能直接推算随机调度下两种结果出现的概率，随机调度不一定均匀分配所有交错。


## 5
问题：Now let’s construct some specific schedules. When running with the -A oa1:w1:c1,oa1:r1:c1 flag, also run with the following schedules: -S 01, -S 100011, -S 011100, and others of which you can think. What value will client 1 read?

- Prediction / 预测：
固定动作序列：c0 执行 open → write → close；c1 执行 open → read → close。
-S 01：c1 读到 0
-S 100011：c1 读到 0
-S 011100：c1 读到 0 额外构造两组调度作为理论预判（无实测结果）：
-S 000111：c0 完整执行完毕之后 c1 才打开文件，预期读到 1
-S 10：c1 在 c0 提交更新前完成打开读取，预期读到 0

- Reasoning / 理由：
调度字符串每一位代表下一步调度执行的客户端。AFS 的规则：客户端 open 时从服务器拉取文件副本；write 只修改本地缓存；只有在 close 脏文件时，才通过 putfile 更新服务器并发送回调。read 读取当前文件描述符绑定的本地缓存值。 判断核心：看 c1 的 open 是否发生在 c0 的 close（写回服务器）之后。
如果 c1 在 c0 写回前 open：拿到旧值 0；就算后续收到回调失效，已经打开的 fd 依旧读取旧本地副本。
如果 c1 在 c0 写回完成之后 open：拉取服务器最新值 1。

- Verified result / 验证结果：
执行命令1：
python afs.py -C 2 -A oa1:w1:c1,oa1:r1:c1 -S 01 -c
执行命令2：
python afs.py -C 2 -A oa1:w1:c1,oa1:r1:c1 -S 100011 -c
执行命令3：
python afs.py -C 2 -A oa1:w1:c1,oa1:r1:c1 -S 011100 -c
三条已执行命令的输出均和预测吻合。三个调度里 c1 的 open 都发生在 c0 将修改写回服务器之前，读取结果都是 0。

- Analysis / 分析：这三组调度共同特点：c1 打开文件时，c0 的修改还保存在本地缓存、没有提交到服务器。即便后续 c0 执行 close 触发回调、把 c1 的缓存标记失效，只要文件描述符已经打开，读取仍然使用之前拿到的旧副本，结果为 0。
其中 -S 100011`容易混淆：虽然 c0 在 c1 read 之前完成了 close、服务器文件已经更新，但是 c1 的 open 发生更早，所以依旧读到旧值。

## 6
问题：Now run with this workload: -A oa1:w1:c1,oa1:w1:c1, and vary the schedules as above. What happens when you run with -S 011100? What about when you run with -S 010011? What is important in determining the final value of the file?

- Prediction / 预测：
两个客户端动作序列固定为 open → write → close。
-S 011100：c0 先打开，随后 c1 打开、写入、关闭，先向服务器提交值 1；之后 c0 在本地旧缓存基础上写入，关闭提交值 2。文件最终值为 2。
-S 010011：c0 先打开、写入、关闭，先提交值 1；随后 c1 打开、在本地旧缓存基础上写入、关闭，提交值 2。文件最终值同样为 2。 决定文件最终值的关键，不是谁先打开文件或者谁先执行本地 write，而是哪一个客户端最后执行 close 完成 putfile，以及该客户端此时本地缓存里提交的值。

- Reasoning / 理由：调度字符串每一位选定下一步运行的客户端。AFS 语义：open 时拉取服务器版本到本地缓存；write 只修改客户端本地缓存；只有关闭脏文件时，才执行 putfile 更新服务器，并发送回调让其他客户端缓存失效。 回调只会标记缓存 valid=0，不会终止已经打开的文件描述符。客户端只要 fd 还打开，依然可以基于原本缓存里的旧数据继续写，后续关闭时把自己算出的值提交服务器。
-S 011100（顺序 0,1,1,1,0,0）：c1 先完成一轮提交，服务器变成 1；c0 收到回调但 fd 仍打开，继续在旧值上写，最后提交 2。
-S 010011（顺序 0,1,0,0,1,1）：c0 先提交，服务器变成 1；c1 收到回调但 fd 仍打开，继续在旧值上写，最后提交 2。

- Verified result / 验证结果：
执行命令1：
python afs.py -C 2 -S 011100 -A oa1:w1:c1,oa1:w1:c1 -c -d 7
执行命令2：
python afs.py -C 2 -S 010011 -A oa1:w1:c1,oa1:w1:c1 -c -d 7
两组命令运行结果和预测一致。两条调度最后服务器文件的值都是 2。输出可以看到回调确实发送给另一个客户端，但不阻止对方后续写操作和写回。

- Analysis / 分析：
虽然两条调度最后的结果相同，但是执行过程不一样：-S 011100 是 c1 先提交、c0 后覆盖；-S 010011 是 c0 先提交、c1 后覆盖。结果碰巧一致，不代表两条调度等价。 核心规则：文件最终值由最后一次 putfile 的值决定。AFS 是 close-to-open 一致性：保证下一次 open 拿到最新服务器版本，但已经打开的会话不受回调自动更新，允许基于旧缓存继续修改。 常见误区：不能以本地 write 的先后判断最终结果，也不能认为服务器更新之后其他客户端就不能覆盖。随机调度下，如果提交顺序调换，最后 putfile 的客户端不同，最终值也会改变。
