# Skill 开发进度中转站

> 更新时间：2026-12-16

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
