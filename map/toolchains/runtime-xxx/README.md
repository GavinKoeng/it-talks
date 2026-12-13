# 运行时 XXX

程序已经在跑了，人怎么看见它、怎么判断它、怎么动手。三格按"看见 → 判断 → 动手"排：

| 子目录 | 讲什么 | 状态 |
| --- | --- | --- |
| [runtime-monitoring/](runtime-monitoring/README.md) | 监控：不停机地看指标、日志、链路 | 提纲 |
| [runtime-analyzing/](runtime-analyzing/README.md) | 分析：从数据里找瓶颈与异常 | 成稿 + pptx + demo |
| [runtime-debugging/](runtime-debugging/README.md) | 调试：停下来看现场，定位到具体一行 | 成稿 + 四套示例 |

分界：监控回答"正不正常"，分析回答"哪里不对"，调试回答"具体错在哪"。线上多用前两格，本地多用第三格。

`runtime-debugging/` 下的示例是按语言分的：`normal/`（C，含 `test` 与 `libtest.so`）、`python/`、`java/`、`kdump/`（内核崩溃转储）。讲一个调试概念时，四套里挑一套跑起来，比截图有说服力。

调试那篇和 `common/ai/aidbg.md` 是一件事的两面：这里讲工具与原理（ptrace、断点、转储），那边讲 AI 时代的方法论（保全现场 → 历史回溯 → 未来推演）。
