# 体系原理（电脑的 XXX）

计算机本身的三层构成，从下往上：

| 子目录 | 讲什么 |
| --- | --- |
| [computer-hardware-model/](computer-hardware-model/README.md) | 硬件模型：CPU、内存、总线、IO、中断，机器真正在跑的那一层 |
| [computer-lowerlevel-interface/](computer-lowerlevel-interface/README.md) | 软硬接口：指令集、固件、UEFI、裸机启动，软件第一次能碰到硬件的地方 |
| [computer-software-model/](computer-software-model/README.md) | 软件模型：进程、地址空间、文件、系统调用，软件看到的世界长什么样 |

三层是逐级抽象：硬件模型给能力，软硬接口给入口，软件模型给秩序。讲任何一条时先说清它停在哪一层，越层解释是这类科普最常见的错。

## 状态

三个子目录的 README 都是占位，正文待补。
