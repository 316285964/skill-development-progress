# SkillHub 与 WorkBuddy 的关系核实（2026-12-20 22:10）

## 结论
1. **WorkBuddy 客户端里的「技能市场」直连 SkillHub（api.skillhub.cn）取数**——在 SkillHub 上架，WorkBuddy 客户端技能市场里就能搜到，下载数同一份（magpie 22:06 两端都是 4）。
2. **open.workbuddy.cn 开放平台是另一条独立渠道**（网页上传 zip、人工审核、7 个工作日、质量分 60 及格）。免费素材下载器走的是这条，显示「使用量 21 / 下载量 6」；magpie 没走这条。
3. 此前说「WorkBuddy 商店里搜不到 magpie」是未核实的错误说法，作废。

## 证据
- 本机 `C:\Users\Administrator\.workbuddy\logs\daemon.log`（scope `daemon-server:builtin-market`）：
  - `GET https://api.skillhub.cn/api/skills?page=1&pageSize=100&sortBy=score&order=desc&keyword=天涯`
  - `GET https://api.skillhub.cn/api/v1/skills/tianya-digital-human-koubo?namespace=user_a2dd11c0`
  - 同时另有 `POST https://www.workbuddy.cn/v2/operation-platform/market/skill/list`（官方开放平台商店列表）→ 客户端市场是「SkillHub 社区源 + WorkBuddy 官方源」双源。
- 本机 `C:\Users\Administrator\.workbuddy\skills\` 下从市场安装的目录带 `__skillhub` 后缀：`xiaohongshu-content-calendar__skillhub`、`ai-due-diligence-report__skillhub`、`wanfeng-free-ai-selector__skillhub`。
- 数量比对（2026-12-20 22:06）：SkillHub API `magpie-a6api-setup` stats.downloads = 4，与用户在 WorkBuddy 里看到的下载量 4 一致。

## 上架动作含义
- 主渠道：SkillHub（一次提交 = SkillHub 网页 + WorkBuddy 客户端内置市场可见）。
- 可选渠道：open.workbuddy.cn 开放平台（慢，人工审核；只给需要官方商店独立卡片/官方统计的场景用）。
- 其他：ClawHub（下载数偏高、疑似含平台抓取）、GitHub、skills.sh / awesome-claude-skills 走 issue。
