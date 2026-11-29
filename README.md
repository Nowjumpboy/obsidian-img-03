# Obsidian 图床 · 分片 03（活跃）

CDN 根：`https://cdn.jsdmirror.com/gh/Nowjumpboy/obsidian-img-03@main`

## 命名与分片规则（2026-11-29 定）

- **库名用序号，不写年份**：年份是计划，容量是现实；年份只出现在路径 `images/YYYY-MM/`。
- **按容量分片**：单库接近 4.5 GB 时启用下一分片，不再按年份预判。
- **旧库只读冻结**：不改名、不删除、不转私有、不 archive，历史链接永远有效。
- **唯一权威配置**：`C:\Users\Administrator\WorkBuddy\imgbed_config.json`；
  运行 `sync_imgbed_config.py` 把 `active_repo` 同步到 PicGo 与 Obsidian 插件。

## 分片台账

| 分片 | 仓库 | 状态 | 收录范围 |
|---|---|---|---|
| 01 | `Nowjumpboy/obsidian-img` | 只读冻结 | 2026-01 及更早笔记图片（约 8.51 GB） |
| 02 | `Nowjumpboy/obsidian-img-2027` | 只读冻结 | 2023 及 2024–2026 工作笔记图片（约 5.57 GB） |
| 03 | `Nowjumpboy/obsidian-img-03` | **活跃** | 2022 年工作笔记图片 + 此后全部新增图片 |
| 04 | `Nowjumpboy/obsidian-img-04` | 未创建 | 本库接近 4.5 GB 时启用 |

> 02 号库名字带 2027 属历史遗留：CDN 的 `/gh/OWNER/REPO@main/` 路径不跟随仓库改名，
> 改名会让数万处历史链接 404，因此保持原名，仅靠本台账消歧义。

## 路径规范

- 批量脚本（360doc 转换笔记）：`images/YYYY-MM/原文件名`
- PicGo 剪贴板粘贴：`images/时间戳文件名`（沿用现有 `path: images/` 设置）
- 单文件控制在 20 MB 以内（CDN 对更大文件返回 403），GitHub 硬上限 100 MB

## 上传通道

| 通道 | 配置文件 | 说明 |
|---|---|---|
| PicGo（Obsidian 粘贴自动上传） | `%APPDATA%\picgo\data.json` | `picBed.github.repo` + `customUrl` |
| Obsidian `image-upload-toolkit` | `E:\work-notes\.obsidian\plugins\image-upload-toolkit\data.json` | `githubSetting.repositoryName` |
| 批量脚本 | 各工作区脚本 | 从 `imgbed_config.json` 读 `active_repo`，写入前校验不在 `readonly_repos` |
