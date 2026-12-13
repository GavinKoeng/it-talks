# IT 体系地图

一句话：把 IT 相关的知识按**"谁在看、看什么"**摆到一张图上，做到不漏、不重、能对照。

整张图有三列，来自 `map.pptx`（24 页）：

| 列 | 切入方式 | 目录 |
| --- | --- | --- |
| 计算机 | 电脑的 XXX / 系统的 XXX / IT 的 XXX | [computers/](computers/README.md) |
| 工具链 | 我的 XXX 语言 / 程序的 XXX / 运行时 XXX | [toolchains/](toolchains/README.md) |
| 程序员 | 程序员看 XXX / 程序员的 XXX / 程序员与 XXX | [programmers/](programmers/README.md) |

三列的关系是：**计算机**是被使用的东西，**工具链**是人和计算机之间的接口，**程序员**是使用工具链去驱动计算机的人。所以同一件事（比如"调试"）可以在这三列里各出现一次，讲的角度完全不同——这不是重复，是三个视角。

## 占位符命名法

目录名里的 `xxx` 不是偷懒，是**待填的位置**：

- `computer-xxx`：计算机的某一类属性（硬件模型、软硬接口、软件模型）。
- `system-xxx`：系统对内提供的服务，像私有方法（基础平台、扩展平台、组件）。
- `IT-xxx`：IT 对外提供的价值，像公有方法（领域模型、应用模型、价值生成）。
- `programmer-view-xxx` / `programmer-xxx` / `programmer-and-xxx`：三种视角，见各自目录。

## 原图与旧稿

- `map.pptx`：现行的 IT 地图（计算机 / 工具链 / 程序员 三列全图）。
- `it-talks-old.pptx`：93 页旧提纲，运行时调试、环境转换、硬件虚拟化等细节比现在细，值得当资料查，但结构已过期。

## 状态

三列进度不齐：`toolchains/` 的 `program-xxx`、`runtime-xxx` 两段已有较完整正文，`computers/` 与 `programmers/` 多数只有骨架。

写的时候按"先补一类、再补一类"推进，别平摊：`computers/computer-xxx/` 是根，另外两列都从它长出来；`programmers/` 里反倒是 `与` 组最厚，可以当作另外两组的参照。
