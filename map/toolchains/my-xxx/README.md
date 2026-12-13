# 我的 XXX 语言

从"人怎么表达意图"这一端看语言，按离机器远近排。六格：

| 子目录 | 主题 | 状态 |
| --- | --- | --- |
| [my-asm-language/](my-asm-language/README.md) | 汇编：ISA 的可读形式 | 待补 |
| [my-c-language/](my-c-language/README.md) | C：贴着系统的那一层 | 待补 |
| [my-shell-language/](my-shell-language/README.md) | Shell：命令的组合语言 | 待补 |
| [my-highlevel-languages/](my-highlevel-languages/README.md) | 高级语言：C++ / Rust / Go / JS 等，附 Qt、PNI、srvroute 三套示例代码 | 有代码，说明待补 |
| [my-ai-language/](my-ai-language/README.md) | AI 语言：自然语言直接当接口 | 已成稿 |
| [my-programming-languages/](my-programming-languages/README.md) | 语言总览：这一列的谱系与取舍 | 待补 |

`my-` 是"我的"——重点不是语言规范，而是**我个人怎么用它、用它做什么**。所以每格按功能 / 使用 / 开发三个视角写，不按语法章节写。

总览那一格放在最后，因为谱系要等六格有了内容才排得准；先写一时排出的顺序，后面多半要返工。

## 示例代码

`my-highlevel-languages/` 下有三套可运行的东西，写正文时直接引用，别另起炉灶：

- `qtdemos/`：Qt 5.15 的一批窗口、网络、OpenGL、控件示例，带 qmake 生成的 Makefile。
- `pni/`：一个 C 写的小库（`pni.c` / `libpnic.so` / `build.sh`），配 `test.py` 调用，用来演示 C 与脚本互调。
- `srvroute/`：一个 Node 小服务（`jsroute/` + `public/`），用来演示前后端与路由。

## 与长文的关系

`common/ai/ai_slangs_*.md` 讲语言之争与趋势（直矢量语言、Lean、下一门语言）；这里是落到具体一格的用法。两者别互相抄，重复的地方只留一句指路。
