# Skill 开发进度中转站

> 更新时间：2026-12-19

## 最新状态（2026-12-19 核查）

| 渠道 | 现状 | 结论 |
|------|------|------|
| awesome-claude-skills 4 个 issue | 全部 open，零维护者回复；该仓库最后合并 PR 为 2026-05-22 | 渠道实际停摆，不再等 |
| vercel-labs/skills 2 个 issue | 全部 open；该仓库是 CLI 代码库不是收录台 | 提 issue 走错门，无效 |
| skills.sh 详情页 | 四个仓库全部 404（/316285964/<repo>） | 未收录；收录靠 CLI 安装遥测，不靠审核 |
| ClawHub | 按 owner 与关键词均搜不到 | 未公开上架 |
| SkillHub | 目录 3041 个 skill；搜索接口本机超时/500 | 需登录后台核对 |
| openworkbuddy.com | 停放域名，跳 /lander | 不是平台，待办作废 |

**今日修复**：skill-doctor 的 SKILL.md frontmatter 里 `author` 重复，导致官方 CLI 直接拒收；同时 GitHub 仓库只传了 SKILL.md，脚本与规则全缺。已删除重复键、补齐 7 个文件、版本升至 1.1.1、推送 e6e39c1，复验通过（Found 1 skill）。

**重传（2026-12-19）**：skill-doctor v1.1.1 已通过 CLI 提交到两个平台 —— SkillHub（skillId=376242，reviewStatus=pending）、ClawHub（status=pending-publication）。SkillHub 上其余三个 skill 均在线上（数字人口播 v1.0.3、尽调 v0.1.0、内容平台 v0.1.0）；ClawHub 上其余三个仍为空。

详见 `03-进度核查-2026-12-19.md`。

## 目录结构

```
skill-development-progress/
├── 01-调研报告.md          ← 14 个平台调研 + 8 类热门 Skill 分类 + Top 100 安装数据
├── 02-skills-sh-top100.txt ← skills.sh Top 100 Skill 安装量数据
├── ai-due-diligence-skill/ ← AI 尽调 Skill（完整仓库）
│   ├── skills/ai-due-diligence-report/SKILL.md
│   ├── skills/ai-due-diligence-report/references/report-template.md
│   ├── skills/ai-due-diligence-report/references/data-sources.md
│   ├── skills.sh.json
│   ├── README.md
│   └── LICENSE
├── xiaohongshu-content-skill/ ← 小红书内容 Skill（完整仓库）
│   ├── skills/xiaohongshu-content-calendar/SKILL.md
│   ├── skills/xiaohongshu-content-calendar/references/content-templates.md
│   ├── skills/xiaohongshu-content-calendar/references/platform-rules.md
│   ├── skills.sh.json
│   ├── README.md
│   └── LICENSE
└── my-skills-collection/    ← 聚合仓库（两个 Skill 汇总）
    ├── skills/ai-due-diligence-report/SKILL.md
    ├── skills/xiaohongshu-content-calendar/SKILL.md
    ├── skills.sh.json
    ├── README.md
    └── LICENSE
```

## GitHub 仓库

| Skill | 仓库 | 状态 |
|-------|------|------|
| AI 尽调 | https://github.com/316285964/ai-due-diligence-skill | ✅ 已推送 |
| 小红书内容 | https://github.com/316285964/xiaohongshu-content-skill | ✅ 已推送 |
| 聚合仓库 | https://github.com/316285964/my-skills-collection | ✅ 已推送 |

## 收录提交（均 open）

| 平台 | Issue | 状态 |
|------|-------|------|
| awesome-claude-skills | #2577 AI 尽调 Skill | ✅ 已提交 |
| awesome-claude-skills | #2578 小红书内容 Skill | ✅ 已提交 |
| vercel-labs/skills (skills.sh) | #3150 收录请求 | ✅ 已提交 |

## 用户安装方式

```bash
# 安装 AI 尽调 Skill
npx skills add 316285964/my-skills-collection --skill ai-due-diligence-report

# 安装小红书内容 Skill
npx skills add 316285964/my-skills-collection --skill xiaohongshu-content-calendar
```
