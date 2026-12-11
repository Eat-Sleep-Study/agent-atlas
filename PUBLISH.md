# 发布记录与留存

本仓库是《全球 AI Agent 与数字工具生态手册》v1.0（2026-12-08）的发布载体。

## 已完成的发布动作

| 项目 | 状态 |
|---|---|
| 仓库 | `agent-atlas`，公开 |
| 默认分支 | `main` |
| GitHub Pages 发布源 | `main` 分支 `/(root)` |
| 入口文件 | `index.html`（根目录，配 `.nojekyll` 跳过 Jekyll 处理） |
| 仓库地址 | `https://github.com/Eat-Sleep-Study/agent-atlas` |
| 线上地址 | `https://eat-sleep-study.github.io/agent-atlas/` |

> 发布日：2026-12-11。首次构建通常需要 1–3 分钟；若链接 404，等一分钟再刷新。

## 文件构成

| 文件 | 作用 |
|---|---|
| `index.html` | 离线交互版入口，含筛选、图鉴卡片与预算计算器；不依赖外部库 |
| `agent_handbook.md` | 正文 Markdown 源，`index.html` 的下载链接指向它 |
| `agent_handbook.pdf` | 排版定稿 |
| `agent_handbook.docx` | 可编辑版本 |
| `catalog.json` | 40 条图鉴条目的结构化数据 |
| `README.md` | 仓库首页导航页 |
| `CHANGELOG.md` | 版本变更记录 |
| `LICENSE` | MIT 许可 |
| `.nojekyll` | 告知 Pages 不要跑 Jekyll，直接按静态文件服务 |

## 更新与留存规范

1. **改内容先改源。** 正文以 `agent_handbook.md` 为准，`index.html`、PDF、DOCX 是导出物；三者不一致时以 Markdown 为准并重新导出。
2. **同步 `catalog.json`。** 增删图鉴条目时，结构化数据与正文同一次提交更新，避免下游工具读到旧条目。
3. **保留核实日期。** 每条目记「核实日期」，重核功能或许可证后更新该字段，而不是覆盖旧结论。
4. **提交粒度。** 一次提交一件事（内容修订 / 格式重导出 / 链接修复分开），便于 `git diff` 回溯与回滚。
5. **不要上传私钥、账号信息、内部任务记录。** 公开发布前复查：价格数字、许可证判断与厂商能力描述是否仍与官方一致。

## 本地使用

双击 `index.html` 即可，不需要服务器、外部库或 API key。文中的官方文档外链需要联网。

## 参考

GitHub Pages 发布源配置：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
