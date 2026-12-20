# 上架版发布包归档（上架包清单）

> 更新时间：2026-12-20 19:17 +08:00｜位置：`我的Skill登记簿\上架版\`（每个 Skill 一个子目录）
> 用途：把每个已上架 / 已提交审核的 Skill 的「上架版」压缩包原件在登记簿里存一份，避免以后桌面目录改动、旧版混淆后找不到当时交上去的到底是哪一版。

## 一、上架包清单

| # | Skill（slug） | 中文名 | 版本 | 对应渠道 | 归档文件 | 大小 | 文件数 | SHA256 |
|---|---|---|---|---|---|---|---|---|
| 1 | `tianya-skill-doctor` | 天涯技能上架体检器 | 1.1.1 | SkillHub 已上线 v1.1.1；ClawHub 已上线 v1.1.1 | `tianya-skill-doctor/tianya-skill-doctor-v1.1.1.zip` | 26306 B | 10 | `a3df866043c1cc2a301bb762fb9f26134ae678ea651778f07bb7e97357f823de` |
| 2 | `tianya-skill-doctor` | 天涯技能上架体检器 | 1.1.1 | ClawHub 发布包（skills/<slug>/ 结构） | `tianya-skill-doctor/tianya-skill-doctor-v1.1.1-clawhub.zip` | 26846 B | 10 | `9426377a7658d81042d1a5042f57713cd3e91775b2c56131aeb3ea196957f742` |
| 3 | `tianya-digital-human-koubo` | 天涯数字人口播 | 1.0.3 | SkillHub 已上线 v1.0.3；GitHub master v1.0.3；ClawHub 重发 1.0.4 扫描失败待重跑 | `tianya-digital-human-koubo/tianya-digital-human-koubo-v1.0.3.zip` | 1681551 B | 56 | `2f710b8dd5fb82bdaa5aae93c1d6987299a01d984d2d7fc3385678c7a1722ca0` |
| 4 | `xiaohongshu-content-calendar` | 内容平台/短视频平台内容运营工作台 | 0.1.0 | SkillHub 已上线 v0.1.0；ClawHub 已上线 v0.1.0 | `xiaohongshu-content-calendar/xiaohongshu-content-calendar-v0.1.0.zip` | 4787 B | 4 | `f79fd6e1bf7325f4987142a1de25ccdc87c6d19501c9e506ca6e0d8849afcd4e` |
| 5 | `ai-due-diligence-report` | AI调研分析报告生成器 | 0.1.0 | SkillHub 已上线 v0.1.0；ClawHub 已上线 v0.1.0 | `ai-due-diligence-report/ai-due-diligence-report-v0.1.0.zip` | 4792 B | 4 | `6fe0af1024c3fe43b611f6c2c826183ae77bf299b332d4b4d61db27a707eac97` |
| 6 | `free-stock-downloader` | 免费素材下载器 | 1.0.2 | SkillHub 已上线 v1.0.2；ClawHub 已上线 v1.0.2；WorkBuddy 已上架 v1.0.2（使用 21 / 下载 6） | `free-stock-downloader/free-stock-downloader-v1.0.2.zip` | 64138 B | 28 | `4a8b911f77a9fde5533394f4985a38ced8a7d467d2e0db7a278f37fad0db845d` |
| 7 | `magpie-a6api-setup` | 天涯AI大模型接入助手 | 1.2.1 | SkillHub 已上线 v1.2.1（2026-12-20 16:15 提交 / 17:26 过审上线；skillId 382438 / versionId 629980）；GitHub main v1.2.1 | `magpie-a6api-setup/magpie-a6api-setup-v1.2.1.zip` | 26978 B | 10 | `02dd9c272b653383bbe0ddfe87b0c2428ddb1bd06e1143ce74277ab91f329c44` |

> 校验：7 个 zip 全部 `zipfile.testzip()` 通过，且包内 `SKILL.md` frontmatter 的 `version` 与文件名/登记簿一致。

## 二、包是怎么来的 / 与 GitHub 的差异

### 1. `tianya-skill-doctor/tianya-skill-doctor-v1.1.1.zip`（v1.1.1）

- **来源**：技能上架工具\skill-doctor-publish-20261219.zip（原件复制）
- **说明**：平铺结构（SKILL.md 在 zip 根）。与 GitHub main 55333b97 内容一致，仅 CRLF 换行差异。

### 2. `tianya-skill-doctor/tianya-skill-doctor-v1.1.1-clawhub.zip`（v1.1.1）

- **来源**：技能上架工具\skill-doctor-clawhub-20261219.zip（原件复制）
- **说明**：与上一行平铺包 10 个文件逐字节相同，仅多一层 skills/tianya-skill-doctor/ 目录，供 ClawHub 类平台使用。

### 3. `tianya-digital-human-koubo/tianya-digital-human-koubo-v1.0.3.zip`（v1.0.3）

- **来源**：天涯·数字人口播\tianya-digital-human-koubo-publish-202612162135.zip（原件复制）
- **说明**：与 GitHub master 09bc786c 逐文件核对：除 CRLF 换行与 README.md（GitHub 后续多 2 行徽章）外一致。ClawHub 的 1.0.4 内容同 1.0.3（为触发扫描重发），本地无单独 1.0.4 包，以本包为准。

### 4. `xiaohongshu-content-calendar/xiaohongshu-content-calendar-v0.1.0.zip`（v0.1.0）

- **来源**：非桌面原件：按 GitHub 316285964/xiaohongshu-content-skill HEAD 1254dd19 现打（skills/xiaohongshu-content-calendar/ + LICENSE）
- **说明**：桌面无留存上传包；zip 内为 SKILL.md、references/content-templates.md、references/platform-rules.md、LICENSE，共 4 个文件，内容取自 GitHub 仓库 commit 1254dd19（2026-12-19T04:37:17Z）。

### 5. `ai-due-diligence-report/ai-due-diligence-report-v0.1.0.zip`（v0.1.0）

- **来源**：非桌面原件：按 GitHub 316285964/ai-due-diligence-skill HEAD a1519502 现打（skills/ai-due-diligence-report/ + LICENSE）
- **说明**：桌面无留存上传包；zip 内为 SKILL.md、references/data-sources.md、references/report-template.md、LICENSE，共 4 个文件，内容取自 GitHub 仓库 commit a1519502（2026-12-19T04:37:15Z）。

### 6. `free-stock-downloader/free-stock-downloader-v1.0.2.zip`（v1.0.2）

- **来源**：免费素材下载器_上架\free-stock-downloader-v1.0.2.zip（原件复制）
- **说明**：上架原件。与 GitHub main 8f621307 比：zip 少 .gitignore；GitHub 的 SKILL.md 后来补了 slug/summary/displayName/displayName_en 4 个 frontmatter 字段、README 补了 2 个徽章；版本同为 1.0.2，功能无差异。

### 7. `magpie-a6api-setup/magpie-a6api-setup-v1.2.1.zip`（v1.2.1）

- **来源**：技能上架工具\_发布包\magpie-a6api-setup-clean-20261220-v6.zip（原件复制）
- **说明**：干净版 v1.2.1 上架提交包（10 个文件，fileCount 与 SkillHub 提交记录一致）。与 GitHub main bc4d5762 比：zip 无 LICENSE，其余 10 个文件完全一致。SkillHub 线上包（382438/1.2.1.zip，另含 _meta.json）解包核对：10 个文件与本包逐字节相同，两份安全报告（Keen、Sanbu）均 benign。私域版 magpie-a6api-setup-referral 不上架，故意未归档。

## 三、故意没有归档的

- 旧版本包：skill-doctor v1.0.0/v1.1.0、数字人口播 v1.0.0/v1.1.0（talking-head-digital-human-*）、free-stock-downloader v1.0.1、magpie v1.2.0/v5 等，只保留在各自原目录，不进登记簿。
- 私域版 magpie-a6api-setup-referral（v1.2.0/v5）：按用户要求不上架、不登记、不归档。
- 数字人口播 ClawHub 1.0.4：为触发扫描重发、内容同 1.0.3 且未过审，本地无单独包，以 v1.0.3 包为准。

## 四、维护规则

1. 每次平台过审 / 改版 / 补交后，把实际提交用的 zip 复制到 `上架版\<slug>\`，文件名 `<slug>-v<version>[-渠道].zip`。
2. 重跑登记簿生成脚本刷新总表/详情卡，再同步三处：桌面 `我的Skill登记簿\`、`D:\天涯知识库\Skill登记簿\`、GitHub `316285964/skill-development-progress` 的 `skill-registry/` 目录。
3. 只归档当前上架版；旧版留在各自原目录，不往登记簿里堆。
