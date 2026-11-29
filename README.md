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
| 03 | `Nowjumpboy/obsidian-img-03` | **活跃** | 2017–2026 年工作笔记图片（含跨年引用与 2026-11-29 补录批次） + 此后全部新增图片 |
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

## 2017–2022 历史批次记录（2026-11-29）

- 2022 批次：1,756 张 / 0.324 GB；2017–2021 批次：15,116 张 / 1.011 GB；03 库当时实测 1.2673 GB，补录批次后实测 3.2301 GB（GitHub size 字段为 Git 对象压缩后占用）。
- **路径年月 = 链接里引用的年月，不等于笔记所在年份**：例如 2018 年笔记引用 2019-01 的图、
  2020 年笔记引用 2022-06/09 的图、2021 年笔记引用 2022-10 的图，均按引用年月归档。
- 跨年引用统一由「笔记所在年份」的批次上传，替换链接时对全库做幂等扫描，不会漏改。
- 340 个原始坏链（多为 2018-12 / 2019-01 的 `IMG_*.jpg` 外链照片，本地无实体文件）保留原引用，未编造图片。
- 6 个 `spacer.gif` 用标准 43 字节透明 GIF 补齐。

## 2026-11-29 补录批次（D:\DOC 全量比对）

- 比对 `D:\DOC\360doc_download\40191527\YYYY\MM\Article\*.html`（20,640 篇）与
  `E:\work-notes\工作笔记`（原 1,495 篇），按「日期编号开头 + 工程业务词 − 医疗/新闻排除词」
  分两批补录 **670 篇** 工作笔记（主体批次 + 补充批次；底本为剪藏库 MD 或 HTML 现转）。
- 图片：上传 **17785 张**到本库 `images/YYYY-MM/`；复用已有 blob **457 张**；
  101 个原始坏链（`IMG_*.jpg` 等本地无实体文件）保留原引用；`spacer.gif` 用标准占位图补齐。
- 03 库 GitHub `size` 字段当前 **3.2301 GB**（后台统计存在滞后，仍含补录前数值）；
  2026-11-30 按 `git/trees` 分层实测为 **34,655 个 blob / 101 个月份目录**。
  按 size 口径距 4.5 GB 软线余量约 1.27 GB；后续新增图片接近软线时启用 `obsidian-img-04`。
- 低置信未录入 2225 篇（医疗、养生、新闻、炒股日记等）未写入，清单留在工作区备查。
