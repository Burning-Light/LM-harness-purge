# LM-harness-purge

本人自用的维护副本。基于上游项目 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)，取自当时 GitHub `master` 快照；上游包版本：`1.1.71`（`package.json` version 为 `1.1.71`）。原作者与完整文档请见上游仓库，本仓库只记录个人改动，不作为独立发布。

## 定制变更（Changelog）

相对上游 `1.1.71` 的所有本地定制按补丁版本记录在 [Releases](https://github.com/Burning-Light/LM-harness-purge/releases)：

- **1.1.71-lm.1** — 核心适配：`cordis.patch.yml` 的 `personaSuffix` 清空；红队 preset 对新版子智能体的兼容（`interrupt: false`、移除 `toolFilter` / `list-agents`、`maxDepth: 1` 兜底）。
- **1.1.71-lm.2** — 仓库元数据与运行时修正：`repository` / `homepage` 指向本仓库，`name` 保持 `dsh-purge`，README 与 DSH 安装源指向 LM 仓库。

> 注意：`package.json` 的 `name` 必须保持 `dsh-purge`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。