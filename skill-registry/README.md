# 我的 Skill 登记簿

> 更新时间：2026-12-20 22:22 +08:00
> 用途：心中有数——我做了哪些 Skill、在哪个 GitHub 仓库、上架到哪些市场、现在是什么版本、数据如何、还缺什么。

## 文件说明

| 文件 | 用途 |
|---|---|
| `01_Skill总表.md` | 一页看全：主表 + 各市场链接 + 数据快照 + 账号 + 未完成 issue |
| `02_Skill详情卡.md` | 每个 Skill 一张卡：定位、各渠道状态、版本、链接、数据、备注 |
| `skill-registry.csv` | Excel 可直接打开的表格版（UTF-8 BOM） |
| `skill-registry.json` | 机器可读版，以后写脚本做「版本一致性检查 / 自动更新数据」用 |
| `90_模板_新Skill登记卡.md` | 以后新增 Skill 时照抄这张模板 |
| `99_非Skill仓库与待归档.md` | 不是 Skill 的仓库、以及本地还没上 GitHub 的 Skill 提示 |
| `上架版/` | 各 Skill 已上架 / 已提交审核版本的发布包 zip 原件归档（每个 Skill 一个子目录）；`上架版/README.md` 是上架包清单：版本、对应渠道、大小、文件数、SHA256、与 GitHub 的差异；`上架包清单.json` 为机器可读版 |

## 字段口径

- **slug（上架英文名）**：平台 URL 里的英文标识，同时用作 GitHub 仓库名或仓库内子目录名；四个核心 Skill 已做到全平台统一。
- **中文名称**：展示给中文用户的名字（frontmatter `displayName` / `display_name`）。
- **英文展示名**：frontmatter `displayName_en` / `display_name_en`。
- **版本号**：以 GitHub 仓库 SKILL.md frontmatter 的 `version` 为唯一真源；平台单独发版（如 ClawHub 为触发扫描重发的 1.0.4）在备注里写明。
- **状态**：已上线 / 审核中 / 扫描失败待重跑 / 未上架 / issue 开启（未收录）。
- **数据**：下载量、安装量、星标（注明平台和查询日期）。ClawHub 刚上线时数字口径疑似含内部抓取，需谨慎看待。

## 为什么是这几个平台

| 平台 | 怎么上架 | 计数口径 |
|---|---|---|
| SkillHub（skillhub.cn） | 网页/CLI 上传审核 | downloads / installs / stars / comments / versions |
| ClawHub（clawhub.ai） | clawhub CLI 发布，自动安全扫描 | downloads / installs / stars / comments / versions |
| skills.sh | `npx skills add` 安装遥测驱动，靠被安装被索引 | installs（CLI 安装次数） |
| awesome-claude-skills | GitHub issue 提交，人工收录 | 无平台计数（看星标） |
| WorkBuddy 开放平台（open.workbuddy.cn） | 网页上传、人工审核 | 使用量 / 下载量（作者后台数据，平台未公开统计口径；本轮免费素材下载器：使用 21 / 下载 6） |
| WorkBuddy 客户端内置技能市场（builtin-market） | 无需单独上架：直连 SkillHub 数据源（api.skillhub.cn） | 与 SkillHub 同一份 downloads / installs（magpie 22:06 两端同为 4） |

## 维护规则

0. **上架铁律（第一道关）**：任何 Skill 上架前，必须先用「天涯技能上架体检器（tianya-skill-doctor）」体检一遍 + 四相预演——`python scripts/doctor.py <skill目录> --platform both`、`python scripts/rehearse.py <skill目录> --platform both`；硬限制全达标、无白名单外扩展名、无文档-实现矛盾，才允许提交上架；不通过不上架。
1. **先改 GitHub，再发平台**：改 SKILL.md 的 `version` → commit/push → 用同一个版本号发布各平台。
2. **每次发布/过审/改版后**：更新 `skill-registry.json`（真源），再同步本文件夹三份副本：
   - 桌面：`C:\Users\Administrator\Desktop\中转站\我的Skill登记簿\`
   - 知识库：`D:\天涯知识库\Skill登记簿\`
   - GitHub：`https://github.com/316285964/skill-development-progress`（`skill-registry/` 目录）
3. **新增 Skill**：复制 `90_模板_新Skill登记卡.md` 填一张卡，再在总表和 csv/json 里加一行。
4. **命名约定**：slug 用英文小写连字符，全平台统一；中文名不超过 20 字；英文展示名用 Title Case。
5. **仓库命名约定**：一个 Skill 一个仓库用 slug 本身（如 `tianya-skill-doctor`），仓库根目录或 `skills/<slug>/` 放 SKILL.md；合集仓库 `my-skills-collection` 只做镜像。
6. **上架包归档**：每次过审 / 改版 / 补交后，把实际提交用的 zip 复制到 `上架版\<slug>\<slug>-v<version>[-渠道].zip`（只归档当前上架版，旧版留在原目录）；重跑 `archive_release_packages.py` 刷新 `上架版/README.md` 与 `上架包清单.json`，再按第 2 条同步三处。
