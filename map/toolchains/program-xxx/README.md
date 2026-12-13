# 程序的 XXX

程序从源码到跑起来的一段路，分三站：

| 子目录 | 讲什么 | 状态 |
| --- | --- | --- |
| [program-compiling-linking/](program-compiling-linking/README.md) | 编译与链接：前端 / 中间语言 / 后端，符号与重定位，静态与动态链接，打包发布 | 已成稿 |
| [program-loading-running/](program-loading-running/README.md) | 加载与运行：装载器、动态库解析、入口与初始化、进程创建 | 已成稿，带用户态与内核态两套示例 |
| [program-interpreter-emulator/](program-interpreter-emulator/README.md) | 解释与模拟：字节码、模拟器、QEMU 一类的环境转换 | 已成稿 |

分界很干净：编译链接产出"文件"，加载运行把文件变成"进程"，解释模拟处理的是"这个程序不在自己的机器上"的情况。

`program-loading-running/` 里 `usermode/`（`main.c` + `test.c` + Makefile）和 `kernelmode/`（`ktest_module.c` + Makefile）是一对：同一个加载动作，在用户态和内核态各写一遍，对照着看最省劲。

最容易写混的是编译与链接——前者管语法到指令，后者管多个文件怎么拼成一个可执行体。现有正文已按"编译原理 / 链接原理"分开写，沿用这个分法。
