# 代码依赖图与改动影响分析 · ArchLens（`dsh-archlens`）

**改这个函数，会影响哪些地方？** 在 DeepSeek Harness 右侧栏选一个文件，ArchLens 列出会受影响的调用方、接口路由、数据表，以及改完该跑哪些测试。

![ArchLens 画出的代码架构图：哪些模块依赖哪些模块，改动会波及谁](https://raw.githubusercontent.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens/main/packages/harness/screenshots/01-impact-zh.png)

想先试试：装好后点欢迎条上的“体验示例”。分析自己的代码，前 5 个代码库免费，不用登录。

## 能帮你做什么

- **改代码之前**：看清影响范围。从要改的文件或函数出发，一层层列出谁在用它，并给出 0–100 的风险分。
- **接手陌生代码库**：看代码架构图和依赖图，再按 5 步代码导读，从入口读到核心模块。
- **整理架构**：找出循环依赖、跨层引用（例如界面代码直接访问数据库）、被太多地方依赖的模块，和没有其他文件在用的导出。
- **交给智能体**：点“复制 Agent 简报”，把分析结果贴给智能体，让它改代码前先知道边界。也可以直接在对话里问“改 xx 会影响哪里”。

## 支持的代码

TypeScript、JavaScript、Python、Go、Rust；认得 `tsconfig` 路径别名。

分析在本机完成，不上传源码，也不消耗模型 Token。它读的是源码里的静态引用，运行时才决定的调用（例如反射、拼接出来的路径）看不到。

## 安装

```bash
dsh plugin --profile web add dsh-archlens
```

桌面版把 `web` 换成 `desktop`，装完重启 DeepSeek Harness。

5 个代码库用完后，Pro 为国内 ¥19.9、海外 $5，一次买断，7 天内可全额退款。

主页：https://zhiyuanv.com/archlens.html
