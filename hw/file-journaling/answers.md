# OSTEP File-journaling Homework Answers

## 1
问题：First, run fsck.py -D; this flag turns off any corruption, and thus you can use it to generate a random file system, and see if you can determine which files and directories are in there. So, go ahead and do that! Use the -p flag to see if you were right. Try this for a few different randomly-generated file systems by setting the seed (-s) to different values, like 1, 2, and 3.

- Prediction / 预测：-D 代表无损坏，文件系统元数据全部合法。根据打印出来的 inode、目录条目、数据块信息，能够推理出目录树和所有文件名；再加上 -p 可以打印标准答案，用来核对自己的推断。更换不同 -s 种子，会生成完全不一样的目录与文件结构。

- Reasoning / 理由：fsck 的作用是检查文件系统一致性。-D 关闭故障，不会出现非法指针、重复引用、未标记等错误。我们依靠 inode 表、目录块里的记录反向推导目录层次。-s 是随机种子，种子改变，随机生成的文件系统布局就改变；-p 是用来输出正确目录树，作为参考答案。

- Verified result / 验证结果：
执行命令1：python3 fsck.py -D -s 1 -p
执行命令2：python3 fsck.py -D -s 2 -p
执行命令3：python3 fsck.py -D -s 3 -p
程序在无损坏模式下正常输出文件系统元数据与目录汇总信息。先依靠 inode、位图、目录项人工推导目录和文件，再和  -p  输出的汇总结果比对，推导结果和程序给出的汇总一致；三组不同种子生成的文件与目录结构互不相同，和预期一致。

- Analysis / 分析：-D 参数保证文件系统没有损坏，所有 inode、位图、目录条目等元数据都是合法有效的。目录块中存放 .、.. 以及子项名称、对应 inode 编号，fsck 依靠这些关联关系遍历、还原完整目录树。-p 参数输出汇总好的文件与目录清单作为校验依据，-s 随机种子控制随机生成逻辑，种子不同，得到的目录和文件布局就不一样，直观演示了 fsck 依靠元数据恢复文件目录结构的工作方式。

## 2
问题：Now, let’s introduce a corruption. Run fsck.py -S 1 to start. Can you see what inconsistency is introduced? How would you fix it in a real file system repair tool? Use -c to check if you were right.

- Prediction / 预测：-S 1 会注入某一类特定元数据不一致，例如引用计数、位图、目录项、inode 分配的矛盾。识别出不一致类型之后，fsck 的修复逻辑一般是修正引用计数、清理无效目录项、同步位图，消除矛盾。


- Reasoning / 理由：-S 用来选择要注入的故障类型。文件系统不一致常见包括：inode 引用计数和实际目录链接数量不匹配、块被标记空闲但仍被文件引用、目录项指向无效 inode 等。fsck 扫描全部元数据，找出矛盾点，再按规则修正。

- Verified result / 验证结果：
执行命令：python3 fsck.py -S 1 -c
程序显示本次损坏是 inode 位图的第 13 位被篡改。对比初始和最终状态，inode 13 本身的 inode 内容、目录项引用、数据块位图都没有改动，仅仅位图标记发生不一致。识别出的故障类型和修复思路与预期一致。

- Analysis / 分析：该故障属于 inode 分配位图和实际 inode 使用状态不一致：inode 13 仍然被目录项引用、inode 内部数据有效，但是 inode 位图把它标记成了空闲。文件系统修复工具在处理这类问题时，会扫描所有目录项，统计哪些 inode 正在被引用，然后把对应的 inode 位图位重新置为已占用，保证位图和实际使用状态保持一致，消除元数据矛盾。

## 3
问题：Change the seed to -S 3 or -S 19; which inconsistency do you see? Use -c to check your answer. What is different in these two cases?

- Prediction / 预测：-S 3 和 -S 19 会注入两种不同类型的元数据不一致。一个可能是数据块位图与实际引用不一致，另一个可能是 inode 引用计数和目录链接数量不匹配；或者一个是重复引用块、一个是未被引用却标记占用。两者故障类别不一样，对应的修复方式也不同。

- Reasoning / 理由：-S 用来选择故障编号，不同编号对应模拟器预先写好的不同损坏场景。-c 展示检测到的不一致。fsck 区分故障类型，再针对性修复。

- Verified result / 验证结果：
执行命令1：python3 fsck.py -S 3 -c
执行命令2：python3 fsck.py -S 19 -c
-S 3 对应的损坏是 inode 15 的引用计数被人为加大；-S 19 对应的损坏是 inode 8 的引用计数被人为减小。两处属于不同方向的引用计数不一致，识别出的故障差异和预期一致。

- Analysis / 分析：这两个故障都属于 inode 引用计数和实际目录链接数量不匹配，但方向相反。-S 3 是引用计数偏高，fsck 统计真实链接后，需要把引用计数调低到真实链接数量；-S 19 是引用计数偏低，需要把引用计数修正为实际目录统计得到的链接数目。如果不修复，引用计数偏高会导致文件删除时无法释放 inode，造成资源泄漏；引用计数偏低会出现文件还有目录引用却被提前释放的错误。fsck 通过遍历全部目录项统计真实链接数，再覆盖修正 inode 的引用计数，从而消除这类不一致。

## 4
问题：Change the seed to -S 5; which inconsistency do you see? How hard would it be to fix this problem in an automatic way? Use -c to check your answer. Then, introduce a similar inconsistency with -S 38; is this harder/possible to detect? Finally, use -S 642; is this inconsistency detectable? If so, how would you fix the file system?

- Prediction / 预测：-S 5 是一类明显的元数据矛盾，fsck 可以识别并自动修复；-S 38 构造的场景更隐蔽，检测难度更高；-S 642 的不一致要看是否存在可对比的元数据证据，有证据则可以检测并修复，无证据则无法自动判断。

- Reasoning / 理由：fsck 依靠多份元数据互相校验（inode、目录项、块位图）。如果冲突会造成两份记录对不上，就能够检出；如果冲突之后各个元数据表面自洽，就很难被发现。不同编号对应不同损坏场景，检测难度差别很大。

- Verified result / 验证结果：
执行命令1：python3 fsck.py -S 5 -c
执行命令2：python3 fsck.py -S 38 -c
执行命令3：python3 fsck.py -S 642 -c
-S 5 是普通目录项文件名被篡改；-S 38 是目录里 .. 项的名称被篡改；-S 642 造成同一个目录下出现两个重名条目。三种损坏的可检测性、自动修复难度各不相同，运行结果和预期一致。

- Analysis / 分析：
-S 5 只是文件名修改，inode 编号、位图、引用计数全部正确，fsck 只校验元数据一致性时很难发现，自动修复难度高，因为没有规则知道原本正确文件名。
-S 38 改动的是 .. 父目录项，fsck 可以校验目录的父子关系，对比 .. 指向的 inode 和实际父目录，因此更容易检出这个异常。
-S 642 产生同一目录下重名，文件系统规范不允许目录内重名，fsck 遍历目录条目时可以直接检测到冲突；修复时需要人工介入判断保留哪一条，没有完全安全、自动的方案。这类只改名字、不改 inode 编号的损坏，区分重点在于是否破坏目录结构约束（父子关系、名字唯一性）。

## 5
问题：Change the seed to -S 6 or -S 13; which inconsistency do you see? Use -c to check your answer. What is the difference across these two cases? What should the repair tool do when encountering such a situation?

- Prediction / 预测：-S 6 和 -S 13 一般是数据块重复引用（同一个数据块被多个文件引用）的两种变体。一种可能是合法硬链接，另一种是非法重复占用；二者的区别在于是否符合文件系统规则。修复工具要区分是正常硬链接还是块重复损坏，非法重复时需要做复制或者切断引用，避免修改一个文件同时破坏另一个文件。

- Reasoning / 理由：文件系统允许多个 inode 通过硬链接指向同一个文件内容，但不能让两个无关文件随意共享同一个数据块。fsck 扫描所有数据块引用计数，判断重复引用是否合法。

- Verified result / 验证结果：
执行命令1：python3 fsck.py -S 6 -c
执行命令2：python3 fsck.py -S 13 -c
两条命令都产生了孤立 inode（orphan inode），对应的 inode 已经被标记为已占用，但是没有任何目录项引用它。两个案例的区别是被孤立的 inode 编号不同，运行结果和预期一致。

- Analysis / 分析：这两类损坏都属于孤立 inode：inode 位图标记该 inode 为占用，但是遍历全部目录后找不到指向这个 inode 的目录条目。二者本质故障类型一致，只是发生在不同的 inode 上。修复工具遇到这种情况，一般会把这个孤立 inode 对应的文件放到  lost+found  目录中，保留文件内容，由用户后续判断这个文件原本属于哪里；如果确认文件无用，也可以选择释放该 inode 和它占用的数据块，回收存储空间。

## 6
问题：Change the seed to -S 9; which inconsistency do you see? Use -c to check your answer. Which piece of information should a check-and-repair tool trust in this case?

- Prediction / 预测：-S 9 会制造两类元数据互相矛盾的场景，例如 inode 位图、目录引用、数据块标记之间发生冲突。修复工具需要选择可信度更高的元数据作为基准，通常优先信任目录链里的引用信息，或者优先信任位图，取决于该故障的设计。

- Reasoning / 理由：fsck 的核心难点就是多方元数据冲突时的取舍。不同元数据的可靠优先级不一样，没有绝对万能规则，需要看故障类型。

- Verified result / 验证结果：
执行命令：python3 fsck.py -S 9 -c
执行 python3 fsck.py -S 9 -c 后，程序展示的不一致为 inode 类型被篡改，原本是文件类型的 inode 被修改为目录类型，其余位图、目录引用等信息没有同步更新。运行结果和预期一致。

- Analysis / 分析：该故障是 inode 内部类型标记与实际内容、目录引用不一致。这里存在两套信息：inode 里记录的类型标记，以及该 inode 指向的数据块里存储的内容。检查修复工具更适合信任数据块里的实际内容作为判断依据，再同步修正 inode 的类型字段；如果数据块已经损坏无法识别，则需要谨慎处理，避免错误修改文件系统。