# OSTEP File-implementation Homework Answers

## 1
问题：Run the simulator with some different random seeds (say 17, 18, 19, 20), and see if you can figure out which operations must have taken place between each state change.

- Prediction / 预测：更换随机种子会生成不同的随机操作序列。每一次状态变化，对应一条特定的磁盘操作（读或者写）；通过对比状态前后的差异，可以反推出触发这个状态变化的是哪一条操作。不同种子会产生不同的操作顺序和状态流转。


- Reasoning / 理由：随机种子控制模拟器随机数生成，决定生成操作的顺序、位置。每次执行一条 I/O 操作，磁盘的状态就会更新。观察状态变化前后的差异，能够反向定位是哪一个操作造成了这个状态改变。

- Verified result / 验证结果：
执行命令 1：python3 vsfs.py -s 17 
执行命令 2：python3 vsfs.py -s 18 
执行命令 3：python3 vsfs.py -s 19 
执行命令 4：python3 vsfs.py -s 20
使用种子 17、18、19、20 分别运行 vsfs 模拟器，程序均正常执行并输出连续的状态快照。不同种子产生了完全不同的操作序列，通过对比相邻快照的 inode 位图、数据位图、目录项与 inode 引用计数变化，可以成功推断出每一步对应的文件系统操作，实验现象和预期一致。

- Analysis / 分析：随机种子决定模拟器生成的操作顺序，因此各个种子的状态流转过程互不相同。状态变化包含多种典型操作：新建目录、新建文件、删除目录项、文件写入、释放 inode、释放数据块等。inode 位图标记 inode 是否被占用，数据位图标记数据块分配情况，目录项的增减对应 link /unlink，文件 inode 分配数据块代表写操作。通过比对前后快照差异，能够建立文件系统操作和磁盘持久状态之间的对应关系，直观理解极简文件系统的分配、回收与目录管理逻辑。

## 2
问题：Now do the same, using different random seeds (say 21, 22, 23, 24), except run with the  -r  flag, thus making you guess the state change while being shown the operation. What can you conclude about the inode and data-block allocation algorithms, in terms of which blocks they prefer to allocate?

- Prediction / 预测：开启 -r 反向模式后，模拟器先给出文件系统操作，需要推断执行之后的状态。观察多组种子的分配结果可以发现：inode 分配优先选择编号更小、空闲的 inode；数据块分配同样优先选取编号靠前的空闲数据块，是简单的 “先空闲先分配” 策略。


- Reasoning / 理由：vsfs 的空闲位图从低位到高位扫描，寻找第一个标记为空闲的位置进行分配。所以无论分配 inode 还是数据块，都会优先分配编号最小的空闲块。

- Verified result / 验证结果：
执行命令 1：python3 vsfs.py -s 21 -r
执行命令 2：python3 vsfs.py -s 22 -r 
执行命令 3：python3 vsfs.py -s 23 -r 
执行命令 4：python3 vsfs.py -s 24 -r
使用种子 21、22、23、24 并带上 -r 反向模式运行模拟器，程序正常输出每一步文件系统操作，要求推导对应的文件系统状态。结合多组测试里 mkdir、creat、write、unlink、link 等操作的分配行为，观察到 inode 和数据块总是优先选取编号最小的空闲块，实验现象和预期一致。

- Analysis / 分析：-r 反向模式先展示操作、由人推断状态变化。从多组运行结果可以看出，vsfs 的分配策略是从低位向高位扫描位图，优先分配编号最小的空闲 inode 和空闲数据块。当块被 unlink 释放后，再次分配时会优先复用这个已经空闲、编号更小的位置，而不是往后分配更大编号的块。该首次适配策略实现简单，同时也能直观解释位图标记、inode 引用计数、目录项增减、数据块分配回收之间的联动关系。

## 3
问题：Now reduce the number of data blocks in the file system, to very low numbers (say two), and run the simulator for a hundred or so requests. What types of files end up in the file system in this highly-constrained layout? What types of operations would fail?

- Prediction / 预测：数据块总数极少时，目录本身会优先占用数据块；普通文件写入操作很容易因为没有空闲数据块而失败。小文件、不写入数据的空文件更容易存活；需要分配数据块的写操作会失败。

- Reasoning / 理由：目录本身也需要占用数据块存放目录项。当数据块总量只有 2 个时，留给普通文件存放内容的空间非常紧张。creat 只分配 inode，不需要数据块，可以成功；但 append 写文件需要分配空闲数据块，若无空闲块就会失败。

- Verified result / 验证结果：
执行命令：python3 vsfs.py -d 2 -n 100 
设置数据块数量为 2、执行 100 次请求运行模拟器，程序中途提示数据块耗尽，无法继续执行后续操作。该现象和预期一致，在数据块资源紧张时，文件系统会因为没有空闲数据块而终止处理请求。

- Analysis / 分析：
数据块一共只有 2 块，初始时根目录已经占用了一块数据块存放目录项，仅剩一块可用数据块。随着 mkdir、write 等不断产生需要分配数据块的操作，空闲数据块很快被耗尽。空文件只占用 inode 可以创建成功，但任何需要分配数据块的操作（目录新增、文件写入）都会失败。这个实验区分了 inode 资源和数据块资源，数据块耗尽是独立的资源瓶颈，即使还有空闲 inode，文件系统也无法继续执行需要数据块的操作。

## 4
问题：Now do the same, but with inodes. With very few inodes, what types of operations can succeed? Which will usually fail? What is the final state of the file system likely to be?

- Prediction / 预测：不需要分配新 inode 的操作可以成功；需要新建 inode 的操作（creat、mkdir）会在 inode 耗尽后失败。link、unlink、write 这类不新增 inode 的操作仍可以正常执行。最终文件系统会保留已经成功创建的目录和文件，没有空闲 inode 用来新建对象。

- Reasoning / 理由：每个文件、目录都要占用一个独立 inode。creat、mkdir 都需要分配空闲 inode；link 只是增加引用计数，不分配新 inode；write 只占用数据块，不消耗 inode；unlink 可以释放 inode（引用计数降到 0 时）。当 inode 位图全部占满，新建文件、目录的请求就会失败。

- Verified result / 验证结果：
执行命令：python3 vsfs.py -i 2 -n 100
设置 inode 数量为 2，执行 100 次请求，模拟器运行中途提示 inode 资源耗尽，无法继续执行后续需要分配 inode 的操作。该现象和预期一致，inode 资源耗尽会阻止新建文件或目录的操作。

- Analysis / 分析：初始时根目录已经占用一个 inode，只剩下一个空闲 inode。当这个空闲 inode 被分配之后，文件系统没有多余 inode 可供分配。creat、mkdir 这类需要新建文件或目录的操作会失败；而针对已经存在文件的写入、硬链接、删除等不需要申请新 inode 的操作，在资源条件允许时仍可继续执行。最终文件系统保留已经成功分配 inode 的目录与文件，缺少空闲 inode 来创建新文件对象。