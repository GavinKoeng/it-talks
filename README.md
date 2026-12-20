# IT-talks

把信息技术当成**一套完整体系**来讲的科普仓库：计算机怎么跑，程序员怎么干，工具链怎么搭，这套体系里的人又怎么活。

内容分五块，各自独立成篇，共用一套"分层 + 坐标系"的讲法。

## 目录

```
.
├── map/                    IT 体系地图：计算机 / 工具链 / 程序员
│   ├── computers/            计算机：体系原理 · 平台组件 · 业务应用
│   ├── toolchains/           工具链：语言 · 编译链接 · 运行时（含 tools 笔记）
│   └── programmers/          程序员：看 XXX · 的 XXX · 与 XXX
├── navigation/             学习导航：按课程组织的分集 PPT
│   ├── learning/             编程 · 架构 · 黑客（已开课，架构分集最全）
│   ├── understanding/        OS · 工程 · 全栈（待开课）
│   └── focusing/             IT 教育 · IT 未来 · IT 价值（配置中已注释）
├── common/                 专题长文与口播稿
│   ├── ai/                   AI 专题：技术分层 · 语言演进 · 架构原理 · 调试阅读 · 职业终局 · 产业推演
│   ├── maphyit/              物理与 IT：用物理体系类比 IT 建模
│   └── soec/                 个体·经济·社会：十格系列（个人与自然 / 自身 / 他人 / 时代 …）
├── about.md                关于
└── .vuepress/              VuePress 2 站点配置
```

## 五块内容各自在讲什么

| 块 | 回答的问题 | 主入口 |
| --- | --- | --- |
| IT 体系地图 | 一套 IT 知识，怎么分层才不漏、不重、可对照 | `map/README.md` |
| 编程学习导航 | 想学编程 / 架构 / 黑客，按什么顺序、看哪些分集 | `navigation/README.md` |
| AI 专题 | AI 改的不是工具，是分工与权责；分层、语言、架构、调试、职业怎么变 | `common/ai/README.md` |
| 物理与 IT | 物理是客观世界的第一套建模，能不能反过来校准 IT 的建模语言 | `common/maphyit/README.md` |
| 个体·经济·社会 | 个人跟自然、自身、他人、时代的关系，误区在哪、怎么处理 | `common/soec/README.md` |

`map/` 里已写实的部分是 `toolchains/`：语言、编译链接、加载运行、解释模拟、监控分析调试都有正文，还带 Qt / PNI / srvroute 三套示例代码；`computers/` 与 `programmers/` 多数还是骨架，逐条状态见各自 README。

## 三种内容形态

- **长文**：成篇的论述，适合直接读，如 `common/ai/aiprog.md`。
- **口播逐字稿**：真人出镜用的稿子，一行一句，空行＝停顿换气，`【屏：…】` 是画面提示、不念。字数按两个口径统计：慢速 180 字/分（带停顿）、常规 220 字/分。
- **PPT / PDF 终稿**：讲课用分集，或已经封版的成稿（`common/*/*.pptx`、`common/*/*.pdf`）。

口播稿有两条硬约定：一行不超过 9 个字（长句断行，不切断词）；改动只增不减，确需压缩要先说清压哪一段、为什么。

## 本地预览

```bash
npm install      # Node 20
npm run dev      # 本地预览
npm run build    # 构建静态站
```

站点是 VuePress 2（rc），`base` 固定为 `/it-talks/`，源码目录就是仓库根目录，所以根级 `.md` 会直接变成页面。

## 已知待修

- `.github/workflow/deploy.yml` 目录名少了个 s，GitHub Actions 只认 `.github/workflows/`，现在不会触发；里面的 `npm run docs:build` 在 `package.json` 里也不存在（只有 `dev` / `build`）。
- `.vuepress/config.js` 的侧边栏里，`common/ai/`、`common/maphyit/` 的子项是空的，`common/soec/` 还没进导航。
- `about.md` 只有一行标题。
- `common/sel_career.pptx` 还没归入任何主题目录。

## 写作与提交约定

- 一个主题一个目录；目录内 `README.md` 说明这层讲什么、有哪些文件、哪些还是骨架。
- 文件名用「主题_子题.md」，全小写加下划线，和既有文件保持一致。
- 提交信息写成 `域: 子域: 动作`，例如 `soec: stage/speaking: second review — education misconceptions, ch10 recut`。
- 口播稿改完，同步更新文末的「全稿统计」表，字数、时长、分章三项一起改。
