# LM-harness-purge

本人自用的维护副本。基于上游项目 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)，取自当时 GitHub `master` 快照；上游包版本：`1.1.71`（`package.json` version 为 `1.1.71`）。原作者与完整文档请见上游仓库，本仓库只记录个人改动，不作为独立发布。

## 本地定制

相对于上游 `1.1.71` master 快照，本副本只改了以下文件：

1. `cordis.patch.yml`
   - 将 `personaSuffix` 从 `Your working directory is {{cwd}}.` 改为空字符串，避免把工作目录注入到 persona。

2. `presets/redteam/agent.cordis.yml`
   - 给 `dsh-tool-subagent-control` 增加 `config.interrupt: false`。
   - 删除旧的 `dsh-tool-subagent-control/list-agents` 入口；`list_agents` 现由主控制插件内部注册。
   - 适配新版 `@deepseek-ai/dsh-tool-subagent`（0.3.0-rc.2+）：移除已不支持的 `toolFilter` 配置，改为只使用 `maxDepth: 1` 约束子智能体为叶子节点。
   - 更新相关注释，说明旧字段/旧入口已失效及 `maxDepth: 1` 的运行时约束。

3. `package.json` / `README.md`
   - 仅把包名、仓库地址、主页与 README 标题改为 `LM-harness-purge`，用于 GitHub 自维护副本标识。
   - 保留 `private: true`（仅阻止 npm publish，不影响仓库公开）。

其余文件保持上游 `1.1.71` master 快照内容，包括 `lib/core.js`、`lib/index.js`、`client.js` 与主逻辑。

> 注意：`package.json` 的 `name` 必须保持 `dsh-purge`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。
