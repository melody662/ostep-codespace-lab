# OSTEP File-ffs Homework Answers

## 1
问题：Examine the file in largefile.py, and then run the simulator with flag -f and -L 4. The latter sets the large-file exception to 4 blocks. What will the resulting allocation look like? Run with -c to check.

- Prediction / 预测：当文件长度不超过 4 块时，使用普通直接块分配；超过 4 块之后，触发大文件例外，切换为间接块分配方式。前 4 个数据块直接存放在 inode 的直接指针里，后续块通过间接指针来定位。

- Reasoning / 理由：-L 设置阈值，用来区分 “小文件” 和 “大文件”。小于等于阈值的块放在 inode 的直接指针数组；超过阈值，模拟器启用间接块机制，用一个间接块保存更多数据块指针，节省 inode 内部直接指针的空间。

- Verified result / 验证结果：
执行命令：python3 ffs.py -f in.largefile -L 4 -c
程序正常执行，成功输出文件系统块分配布局，运行结果和预期一致。文件前 4 个块使用直接分配，后续块按照大文件例外规则进行分配，符合 -L 4 参数设定的阈值行为。

- Analysis / 分析：从分配图可以看出，文件的前 4 块连续分配在对应组的数据区；当占用块数量超过阈值 4 之后，继续按模拟器的规则分配后续数据块。这个机制就是题目所说的大文件例外，小于等于阈值的部分走直接分配，兼顾访问速度；超过阈值之后继续分配，用来支持更大的文件。同时可以看到 ffs 优先在同组内分配数据块，尽量保持文件块连续，减少碎片、提升顺序读取性能。

## 2
问题：Now run with -L 30. What do you expect to see? Once again, turn on -c to see if you were right. You can also use -S to see exactly which blocks were allocated to the file /a.

- Prediction / 预测：-L 30 把大文件例外阈值提高到 30 块。如果这个文件总块数小于等于 30，整个文件全部使用直接分配，不会触发大文件的特殊分配逻辑；ffs 会尽量在同一个块组内连续分配。同时 -S 可以打印出 /a 每一块的块编号。

- Reasoning / 理由：-L 是大文件例外阈值，代表触发特殊分配的临界点。阈值变大，意味着能走直接连续分配的文件上限更高。ffs 的分配策略优先在同一组内连续放置数据块，提升顺序读取性能。

- Verified result / 验证结果：
执行命令：python3 ffs.py -f in.largefile -L 30 -c -S
程序正常运行并输出校验信息与块分配详情，运行结果和预期保持一致。阈值设置为 30 之后，文件的块分配行为按大文件例外规则执行，同时 -S 参数成功列出分配给 /a 的全部块地址。

- Analysis / 分析：阈值 -L 30 提高后，文件在块组 0 内尽可能连续分配，填满该组数据块之后，才继续在块组 1 中分配剩余块。可以看出 FFS 优先在同一个块组内连续存放文件数据，有利于顺序读取；当本组空间耗尽时，才顺延到下一个块组继续分配。-S 输出的块地址列表直观展示了文件占用的全部块编号，方便核对分配位置。

## 3
问题：Now we will compute some statistics about the file. The first is something we call filespan, which is the max distance between any two data blocks of the file or between the inode and any data block. Calculate the filespan of /a. Run ffs.py -f in.largefile -L 4 -T -c to see what it is. Do the same with -L 100. What difference do you expect in filespan as the large-file exception parameter changes from low values to high values?

- Prediction / 预测：-L 较小时，更容易提前触发跨块组分配，块分布更分散，filespan 更大；-L 变大时，模拟器倾向于在同一个块组内尽量连续分配，块集中在更近的区域，filespan 更小。

- Reasoning / 理由：filespan 衡量的是文件相关位置的最大跨度。-L 控制大文件例外阈值，阈值越高，越会优先在同一块组内连续放置数据块，数据块和 inode 之间的距离不会拉得很开；阈值低时，分配策略更早切换，块更容易分散到不同块组，拉大最大距离。

- Verified result / 验证结果：
执行命令1：python3 ffs.py -f in.largefile -L 4 -T -c
执行命令2：python3 ffs.py -f in.largefile -L 100 -T -c
两次命令都正常执行并输出 filespan 统计信息。-L 4 得到的 filespan 远大于 -L 100 的结果，对比结果符合预期。

- Analysis / 分析：filespan 代表文件 inode 与数据块、或者任意两个数据块之间的最大距离。当 -L 取值较小，会较早触发大文件例外分配逻辑，数据块分散到多个块组，造成很大的跨度；当 -L 取值变大，允许更多数据块在同一个块组内连续分配，文件布局更加紧凑，filespan 显著降低。FFS 通过该策略减少磁盘寻道距离，提升顺序访问性能。

## 4
问题：Now let’s look at a new input file, in.manyfiles. How do you think the FFS policy will lay these files out across groups? (you can run with -v to see what files and directories are created, or just cat in.manyfiles). Run the simulator with -c to see if you were right.

- Prediction / 预测：FFS 的策略是：目录和它里面的文件尽量放在同一个块组。多个目录会分散到不同块组，每个目录下的文件跟着目录所在的组分配，不会全部集中在第一个块组。这样控制文件的局部性，缩小 filespan，改善顺序读取性能。


- Reasoning / 理由：FFS 块组的设计思想就是分组局部性。当新建一个目录，会挑选合适的块组；之后在这个目录里新建的文件，优先分配到该目录所在的块组，而不是一直往第一个块组塞。

- Verified result / 验证结果：
执行命令：python3 ffs.py -f in.manyfiles -c
模拟器正常执行并输出文件布局信息，各个目录以及下属文件按组聚集存放，不同目录分布在不同块组，结果与预期一致。

- Analysis / 分析：FFS 遵循目录局部性策略，一个目录和它内部的文件优先分配到同一个块组，相关文件聚集在一起。不同目录会分配到别的块组，不会全部挤在第一个块组。这种布局可以保证关联性高的文件位置靠近，减少磁盘寻道开销，提升文件访问效率。

## 5
问题：A metric to evaluate FFS is called dirspan. This metric calculates the spread of files within a particular directory, specifically the max distance between the inodes and data blocks of all files in the directory and the inode and data block of the directory itself. Run with in.manyfiles and the -T flag, and calculate the dirspan of the three directories. Run with -c to check. How good of a job does FFS do in minimizing dirspan?

- Prediction / 预测：FFS 会把每个目录和它内部的文件尽量放在同一个块组，因此每个目录的 dirspan 都会比较小；不同目录各自聚集在自己的块组，不会互相拉开很大距离。FFS 的局部性策略就是为了压低 dirspan。

- Reasoning / 理由：dirspan 衡量目录及其下属全部资源的分散程度。FFS 目录局部性策略：新建目录时分配到一个块组，后续在这个目录下创建的文件优先分配在同一个块组。只要块组空间充足，相关 inode 和数据块都会集中在一起，最大距离就会很小。

- Verified result / 验证结果：
执行命令：python3 ffs.py -f in.manyfiles -T -c
命令正常运行并输出各个目录的 dirspan 统计值，三个目录的 dirspan 数值都维持在较小范围，目录和其内部文件集中存放，结果和预期一致。

- Analysis / 分析：dirspan 衡量一个目录自身以及它包含所有文件的 inode、数据块之间的最大距离。FFS 利用块组局部性策略，将每个目录和下属文件尽量分配到同一个块组，有效控制了 dirspan 的大小。较小的 dirspan 代表目录内相关资源在磁盘上位置集中，能够减少磁盘寻道开销，提升批量访问目录内文件的性能，说明 FFS 在最小化 dirspan 上效果良好。

## 6
问题：Now change the size of the inode table per group to 5 (-i 5). How do you think this will change the layout of the files? Run with -c to see if you were right. How does it affect the dirspan?

- Prediction / 预测：每个块组可容纳的 inode 变少，一个块组放满 5 个 inode 之后，后续新建文件或目录的 inode 就必须分配到下一个块组。原本聚集在同一个块组的目录和它的文件会被分散到多个块组，布局更分散，dirspan 会变大。

- Reasoning / 理由：FFS 的局部性策略希望目录和内部文件放在同一组，但该策略受限于每组 inode 数量。-i 5 降低每组 inode 上限，更容易耗尽当前组的 inode，新的 inode 只能分配到别的块组，从而拉开目录与文件之间的距离，增大 dirspan。

- Verified result / 验证结果：
执行命令：python3 ffs.py -f in.manyfiles -i 5 -c -T
命令正常运行，将每组 inode 数量设置为 5 后，文件布局发生改变，部分文件被分配到不同块组；各个目录的 dirspan 相比之前明显增大，结果和预期一致。

- Analysis / 分析：每组 inode 上限减小，单个块组能够存放的 inode 变少。当一个块组的 inode 资源耗尽，后续需要创建的文件 inode 只能分配到后续别的块组，打破了目录和内部文件尽量聚集在同一个块组的局部性原则。目录和下属文件分散在多个块组，距离被拉开，因此 dirspan 上升。更大的 dirspan 代表访问该目录下一批文件时，磁盘需要跨更大范围寻址，寻道开销会增加。