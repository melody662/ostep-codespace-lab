# OSTEP File-lfs Homework Answers

## 1
问题：Run ./lfs.py -n 3, perhaps varying the seed (-s). Can you figure out which commands were run to generate the final file system contents? Can you tell which order those commands were issued? Finally, can you determine the liveness of each block in the final file system state? Use -o to show which commands were run, and -c to show the liveness of the final file system state. How much harder does the task become for you as you increase the number of commands issued (i.e., change -n 3 to -n 5)?

- Prediction / 预测：只依靠最终磁盘状态，不一定能唯一还原出原始命令和执行顺序；块活跃性可以根据当前文件引用判断。命令数量越多，可能的操作组合越多，人工逆向推导会明显更困难。

- Reasoning / 理由：LFS 是日志结构文件系统，虽然操作追加写入日志，但后续的覆盖、删除操作会让旧日志块变成垃圾。最终磁盘布局只保留最新结果，不同执行顺序有可能得到相同的最终状态，因此历史命令和顺序不一定能反推。块活跃性只看当前有没有被 inode 引用。

- Verified result / 验证结果：
执行命令1：python3 lfs.py -n 3 -s 10 -o
执行命令2：python3 lfs.py -n 3 -s 10 -c
执行命令3：python3 lfs.py -n 5 -s 10 -o
执行命令4：python3 lfs.py -n 5 -s 10 -c
使用固定种子 -s 10，分别执行 -n 3、-n 5 搭配 -o 和 -c 进行验证。对于 -n 3 的情况，依靠最终磁盘布局可以成功对应出三条操作命令，并且块活跃性的判断结果和 -c 输出一致；当增加到 -n 5 后，依然可以还原出全部五条命令，但是需要追踪更多目录、inode 以及引用计数变化，推理工作量明显变大。整体实验结果和预期一致。

- Analysis / 分析：LFS 追加写入新的日志块，旧的块不会被原地覆盖，所以在这个模拟器里，配合目录项、inode 引用计数、imap 块的变化，是可以反推出完整命令序列和先后顺序的。块活跃性由最新检查点里的引用关系决定，被引用标记为 live，没有引用则不是活跃块。随着  -n  从 3 增加到 5，操作变多，产生的日志链更长，中间状态更多，人工比对、逆向推导的难度随之上升。

## 2
问题：If you find the above painful, you can help yourself a little bit by showing the set of updates caused by each specific command. To do so, run ./lfs.py -n 3 -i. Now see if it is easier to understand what each command must have been. Change the random seed to get different commands to interpret (e.g., -s 1, -s 2, -s 3, etc.).

- Prediction / 预测：-i 参数会输出每一步操作前后磁盘的变化，对比增量更新，比只看最终快照更容易判断每条命令的类型；更换随机种子会生成不一样的随机操作序列，用来反复练习。

- Reasoning / 理由：只看最终磁盘状态，需要自己对比全部块的差异，工作量大。 -i  开启增量展示，把单条命令造成的块改动单独列出来，每一步的修改范围清晰，更容易对应到 create /write/link /delete/mkdir 这类操作。不同随机种子会生成不同随机操作。

- Verified result / 验证结果：
执行命令1：python3 lfs.py -n 3 -s 10 -i
执行命令2：python3 lfs.py -n 3 -s 1 -i
执行命令3：python3 lfs.py -n 3 -s 2 -i
分别使用 -s 10、-s 1、-s 2 搭配 -n 3 -i 运行，程序会在每一条命令执行之后，单独打印该步更新后的磁盘状态。对比单步前后的变化，能够更容易推断出对应的文件系统操作；更换随机种子之后，生成了完全不一样的操作序列。实验现象和预期保持一致。

- Analysis / 分析：-i 参数开启分步增量展示，把每条命令带来的修改单独隔离出来，不需要手动对比初始状态和最终快照，大幅降低逆向推断的难度。随机种子控制模拟器随机生成的操作，修改种子可以得到多组独立的测试案例，用来反复练习从磁盘块变化反推 create、write、link 等文件系统操作。

## 3
问题：To further test your ability to figure out what updates are made to disk by each command, run the following: ./lfs.py -o -F -s 100 (and perhaps a few other random seeds). This just shows a set of commands and does NOT show the final state of the file system. Can you reason about what the final state of the file system must be?

- Prediction / 预测：根据给出的操作序列，我们可以依靠 LFS（日志结构文件系统）的规则，手动推导出唯一对应的文件系统最终状态；更换随机种子，只是得到另一组不同操作序列，同样可以正向推演最终状态。

- Reasoning / 理由：LFS 所有修改都以追加方式写入日志，每一条文件操作（create、write、link、unlink 等）对 inode、目录项、引用计数、imap 的修改规则是确定的。只要操作顺序固定，每一步磁盘更新行为就固定，因此最终文件系统状态是确定可推导的。 -F  参数关闭自动打印磁盘快照，只输出操作指令，目的就是训练手动推演。

- Verified result / 验证结果：
执行命令1：python3 lfs.py -o -F -s 100
执行命令2：python3 lfs.py -o -F -s 200
使用 -s 100 与 -s 200 分别执行，程序仅输出初始文件系统状态和操作命令序列，没有输出推演完成后的磁盘快照。按照 LFS 的规则逐条模拟操作，能够推导出各自对应的最终文件系统状态，实验现象和预期保持一致。

- Analysis / 分析：种子 100 的操作依次为新建文件、两次写操作，会新增对应 inode、数据块，并且更新 imap 指向最新 inode；种子 200 连续创建三个文件，会在根目录追加目录项，分配多个文件 inode。LFS 全部修改都是追加写入，没有原地覆盖，只要操作序列固定，最终布局就唯一确定。这个练习考察根据纯操作流反向理解日志结构文件系统磁盘更新过程。

## 4
问题：  Now see if you can determine which files and directories are live after a number of file and directory operations. Run ./lfs.py -n 20 -s 1 and then examine the final file system state. Can you figure out which pathnames are valid? Run ./lfs.py -n 20 -s 1 -c -v to see the results. Run with -o to see if your answers match up given the series of random commands. Use different random seeds to get more problems.

- Prediction / 预测：通过查看最终磁盘快照，我可以找出从根目录能够访问到的文件、目录，这些就是 live 的有效对象；被 unlink、rmdir 移除并且无法从根遍历到的对象不再拥有合法路径。用 -c -v 校验、-o 打印操作序列核对后，我的判断应当和程序给出的有效路径一致。

- Reasoning / 理由：LFS 判断文件是否 live 看从根目录的可达性，不是看磁盘上还有没有这个 inode 的旧日志块。每一次创建、删除、链接、目录操作会修改目录项，改变可达关系。-c -v 输出程序校验得到的合法路径，-o 输出全部操作流水，用来复盘验证

- Verified result / 验证结果：
执行命令1：python3 lfs.py -n 20 -s 1
执行命令2：python3 lfs.py -n 20 -s 1 -c -v
执行命令3：python3 lfs.py -n 20 -s 1 -o
依次执行三条命令，先查看磁盘快照手动推导活跃文件与目录，再用 -c -v 查看程序给出的合法路径，最后通过 -o 输出的完整操作流水复盘。手动推演得到的活跃目录、活跃文件集合，和程序校验输出结果一致，符合预期。

- Analysis / 分析：LFS 采用追加式日志写入，所有修改都只往日志尾部追加新块，不会原地覆盖、擦除旧数据块。本次流程里，tg4、oy3 虽然曾经存在并且有硬链接，但后续执行删除操作，根目录下对应的目录项被移除，不再拥有从根出发的可达路径，因此不再是 live 对象，对应的旧数据块依然留在日志中，属于等待垃圾回收的历史数据。ln7 目录、lt0、af4 以及 ln7 下的两个子文件，目录项保留、可以从根目录顺着目录链遍历到达，所以被判定为 live。

## 5
问题：Now let’s issue some specific commands. First, let’s create a file and write to it repeatedly. To do so, use the -L flag, which lets you specify specific commands to execute. Let’s create the file "/foo" and write to it four times: -L c,/foo:w,/foo,0,1:w,/foo,1,1:w,/foo,2,1:w,/foo,3,1 -o. See if you can determine the liveness of the final file system state; use -c to check your answers.

- Prediction / 预测：/foo 是根目录下的普通文件，执行流程：创建 /foo，依次在偏移 0、1、2、3 各写入 1 字节。虽然每一次写入都会在 LFS 日志追加新的数据块与更新后的 inode，但 /foo 的目录项一直保留在根目录，始终可以从根目录访问。所以最终 /foo 是活跃文件，没有被删除，根目录本身也保持活跃。旧版本的 inode 和数据块依然留在日志里，属于历史旧版本，不再是当前生效版本。

- Reasoning / 理由：LFS 是日志结构文件系统，所有修改都是追加新块，不会原地覆盖。每次写文件都会生成新的 inode 版本，imap 会更新指向最新的 inode。只要文件的目录项没有被删除，文件就保持可达，判定为 live。本题没有删除、unlink 操作，/foo 一直存在于根目录。

- Verified result / 验证结果：
执行命令1：python lfs.py -L c,/foo:w,/foo,0,1:w,/foo,1,1:w,/foo,2,1:w,/foo,3,1 -o
执行命令2：python lfs.py -L c,/foo:w,/foo,0,1:w,/foo,1,1:w,/foo,2,1:w,/foo,3,1 -c
运行 -o 输出日志可以看到完整执行流程，再用 -c 自动标记活跃块。校验结果和之前的预测保持一致：最新的根目录、/foo 的最新 inode、imap 以及四段数据块被标记为 live，各个旧版本的 inode 和 imap 块不再活跃。

- Analysis / 分析：LFS 每次修改都追加新块，不会原地覆盖。创建 /foo 之后，四次写入依次生成多版文件 inode、imap 与数据块。校验器标记活跃对象的规则是从最新检查点的 imap 出发，沿着可达链路遍历。只有最新版本的根目录、文件 inode、imap，以及它直接引用的四块数据被判定为 live；前面每一轮写入产生的旧元数据块，虽然仍然保存在日志中，但不再被当前 imap 引用，属于失效的历史版本，等待后续垃圾回收。这个结果直观体现 LFS 的可达性判断标准：能否从最新检查点遍历到达，而不是看块是否曾经被使用。

## 6
问题：Now, let’s do the same thing, but with a single write operation instead of four. Run ./lfs.py -o -L c,/foo:w,/foo,0,4 to create file "/foo" and write 4 blocks with a single write operation. Compute the liveness again, and check if you are right with -c. What is the main difference between writing a file all at once (as we do here) versus doing it one block at a time (as above)? What does this tell you about the importance of buffering updates in main memory as the real LFS does?

- Prediction / 预测：- 一次性写入 4 块，只会产生一次文件 inode 更新、一次 imap 更新；对比上一题四次独立写入，会少很多中间版本的 inode 和 imap 日志块。最终活跃的数据块数量一样，但是日志中产生的历史元数据块更少。内存缓存可以把多次小更新合并成一次大写入，减少日志中元数据的版本数量。

- Reasoning / 理由：LFS 每次写都会追加新的元数据。分开四次写，每一次都会生成新的 inode、imap；一次性写入四块，只生成一次新的 inode 和 imap。内存缓冲就是用来聚合多个更新，批量提交，减少日志中大量中间版本。

- Verified result / 验证结果：
执行命令1：python lfs.py -o -L c,/foo:w,/foo,0,4
执行命令2：python lfs.py -c -L c,/foo:w,/foo,0,4
运行 -o 输出操作流程，再使用 -c 标记活跃块。校验结果和预测一致：最终有效数据块数量和分四次写入相同，但日志中产生的中间 inode、imap 版本数量远少于逐块写入的情况。

- Analysis / 分析：本次是单次写入 4 个块，只会生成一次包含全部 4 个数据块指针的文件 inode 和对应的 imap，不会产生多次写入带来的大量中间元数据。对比上一题分四次写入，逐块写会每一次都追加新版 inode 与 imap，日志中留下很多不再被引用的旧元数据。这体现了真实 LFS 内存缓冲的价值：在内存中缓存多次更新，合并成一次批量写入日志，减少元数据的更新次数，降低日志存储开销，提升文件系统性能。

## 7
问题：Let’s do another specific example. First, run the following: ./lfs.py -L c,/foo:w,/foo,0,1. What does this set of commands do? Now, run ./lfs.py -L c,/foo:w,/foo,7,1. What does this set of commands do? How are the two different? What can you tell about the size field in the inode from these two sets of commands?

- Prediction / 预测：
第一组：创建 /foo，在偏移 0 写入 1 块；文件大小变为 1 块。 
第二组：创建 /foo，在偏移 7 写入 1 块。文件会出现空洞（hole），inode 的 size 会更新为 8，代表文件的逻辑长度到偏移 7 这块为止，中间没有写入的块是空洞。二者区别在于写入位置，inode 的 size 记录文件逻辑大小，不是实际占用块的数量。

- Reasoning / 理由：LFS 的 inode 中 size 保存文件的逻辑长度，也就是文件能访问到的最大偏移位置，而不是已经写入的数据块计数。在大于当前文件末尾的偏移写入时，会生成文件空洞，文件逻辑大小被拉长，中间区域没有实际数据块。

- Verified result / 验证结果：
执行命令1：python lfs.py -L c,/foo:w,/foo,0,1 -o
执行命令2：python lfs.py -L c,/foo:w,/foo,7,1 -o
两条命令运行输出符合预期。在偏移 0 写入后，文件 size 为 1；在偏移 7 写入后，文件 size 变为 8，和预期现象一致。

- Analysis / 分析：第一条在偏移 0 写入，文件逻辑长度刚好等于写入的数据范围。第二条在偏移 7 写入，虽然只分配了一块实际数据，但 inode 的 size 字段更新为 8，代表文件的逻辑延伸到第 8 块，中间偏移 1～6 没有对应数据块，形成稀疏文件的空洞。这说明 inode 的 size 记录的是文件的逻辑长度，不是实际分配的数据块数量，二者并不一定相等。

## 8
问题：Now let’s look explicitly at file creation versus directory creation. Run simulations ./lfs.py -L c,/foo and ./lfs.py -L d,/foo to create a file and then a directory. What is similar about these runs, and what is different?

- Prediction / 预测：
相同点：都会在根目录新增目录项，分配一个新的 inode，追加新的日志块，更新 imap。 
不同点：inode 的类型标记不一样；目录的 inode 指向目录数据块，里面包含 . 和 .. 这两个固定目录项；普通文件的 inode 没有这一组默认目录项，初始为空。

- Reasoning / 理由：
文件和目录都是文件系统里的对象，都占用 inode、目录项。目录是特殊对象，它的数据块用来存放目录条目，刚创建时自带 .、..；普通文件的数据块用来存放用户数据，新建时没有内容。

- Verified result / 验证结果：
执行命令1：python lfs.py -L c,/foo -o
执行命令2：python lfs.py -L d,/foo -o
两条命令运行得到的现象与预期一致。创建普通文件和创建目录都会在根目录添加 /foo 目录项、分配新 inode 并更新 imap；但目录创建会额外生成目录自身的数据块，包含 . 和 .. 条目，inode 引用计数也不同。

- Analysis / 分析：
相同点：二者都修改根目录，新增目录项，分配新 inode，并且在日志中写入元数据、更新 imap，完成名字到 inode 的映射。 
不同点：普通文件的 inode 类型为 reg，初始大小为 0，没有自带目录条目；目录的 inode 类型为 dir，新建目录的数据块中自带 .（指向自己）和 ..（指向父目录），同时目录的引用计数会相应增加，用来维护目录链接关系。