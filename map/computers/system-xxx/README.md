# 平台组件（系统的 XXX）

系统对内提供的通用能力，相当于这台机器的"私有方法"——外面看不到，但每个程序都在用。

| 子目录 | 讲什么 |
| --- | --- |
| [system-base-platform/](system-base-platform/README.md) | 基础平台：C 运行时、libc、系统调用封装，程序能跑起来的最小底座 |
| [system-extension-platform/](system-extension-platform/README.md) | 扩展平台：Shell、包管理、容器、虚拟化，把底座能力组织成可用环境 |
| [system-various-components/](system-various-components/README.md) | 各类组件：网络、存储、图形、音视频等横向能力 |

三者的区别是"离硬件多远"：基础平台贴着内核，扩展平台贴着使用方式，组件贴着具体需求。工具链那一列（编译器、加载器、调试器）多数落在这三层的缝隙里，写的时候要指明挂在哪。

## 状态

占位，正文待补。
