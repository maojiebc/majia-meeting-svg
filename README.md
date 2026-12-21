# majia-meeting-svg

[![Skill Version](https://img.shields.io/badge/skill-v2.0.1-blue)](./SKILL.md)
[![skills.sh](https://skills.sh/b/maojiebc/majia-meeting-svg)](https://skills.sh/maojiebc/majia-meeting-svg)

> **【马甲实战】会议纪要卡片 · 马甲实战丨免费版**（由 **超级马甲 `@maojiebc`** 出品 · `v2.0.1` · 零门槛开箱即用）

把冗长杂乱的会议录音转写或逐字稿，一键浓缩成所有参会方 **30 秒扫完就知道“定了什么、谁干什么、什么时候交、卡在哪里”** 的手机竖版 SVG 会议纪要卡片，并自动导出高清 PNG 长图，方便直接发到微信、企业微信、飞书、钉钉群里对齐结论。

---

## 🆚 免费版 vs WorkBuddy 完整版（按需选择）

单次开完会想马上出一张清爽的手机长图发群，用当前 **免费版** 就够好；如果你需要带团队跑每周例会、贴周报 PPT 或给高层正式汇报，推荐在腾讯 WorkBuddy 订阅 **完整版**：

| 功能对比 | 会议纪要卡片 · 马甲实战丨免费版（本仓库 · 免费） | 会议纪要卡片 · 马甲实战丨完整版（WorkBuddy 专享 · `9 元/月`） |
|---|---|---|
| **会议逐字稿一键提炼（4–7 模块）** | ✅ 自动砍掉闲聊水分，保留关键结论与原话数字 | ✅ 全部包含 |
| **我方 / 对方分组待办勾选清单** | ✅ 清晰拆分各方行动项与截止时间 | ✅ 支持自定义记住双方团队专属称呼 |
| **手机竖版长图（`440px` + `2x` 高清导出）** | ✅ 经典深海商务默认配色 + 浏览器一键导出兜底 | ✅ 全部包含 |
| **4 套高审美商务主题皮肤** | 经典深海默认配色（1 套） | ✅ **4 套任选**：经典深海 / 暖纸编辑部杂志风（长纪要最护眼）/ 瑞士黑白印刷风（架构打印零灰底）/ 高管汇报红金定调风 |
| **`16:9` 投屏 / 周报 PPT 高管一页纸横图** | — | ✅ 开完会同时出手机转发竖图 + `1280×720`（`2x` 达 `2560×1440`）PPT 横版决策看板 |
| **跨周例会待办完结与延期状态追踪** | — | ✅ 自动对比上周例会台账与本周逐字稿，醒目标出 `[✓ 已闭环]`（就是上周安排的事已确认干完）、`[⚠ 延期预警·第N周]`、`[★ 本周新增]` |
| **团队品牌角标记忆** | — | ✅ 自动记住默认皮肤与卡片右上角公司/项目简称角标，不用每次重复交代 |

> 👉 **完整版与全系列获取路径**：**打开腾讯 WorkBuddy → 技能市场 → 搜索 `马甲实战` 或 `会议纪要卡片 · 马甲实战丨完整版` 订阅调用**（统一 `9 元/月`，本地纯矢量生成，无任何额外第三方接口调用费）。

---

## 它帮你解决什么问题

日常开会录音转出来的文字动辄上万字，发进群里根本没人看。这个工具帮你在本地一步做成结构化信息卡片：
- **色块分模块**：把已经敲定的方案、还没谈拢的分歧、执行步骤和时间节点分开摆清楚；
- **待办带方框**：按“我方”和“对方”分组列出具体谁干什么，发群后大家照单执行；
- **宁标“待确认”绝不瞎编**：涉及金额、日期、比例的数字严格忠于原稿，没定下来的直接标“待确认”；
- **自带高清导图**：本地有浏览器时自动出 `2x` 高清 PNG 图片；哪怕在没有任何额外插件的纯环境里，也会交付标准 SVG 矢量图和双击就能下载高清图的网页导出器。

## 安装（免费版）

```bash
# GitHub 命令行一键安装（推荐）
gh skill install maojiebc/majia-meeting-svg

# skills.sh 安装
npx skills add maojiebc/majia-meeting-svg

# 手动克隆到本地技能目录
git clone https://github.com/maojiebc/majia-meeting-svg.git ~/.claude/skills/majia-meeting-svg
```

## 使用方法

```bash
/majia-meeting-svg path/to/transcript.txt
/majia-meeting-svg   # 回车后直接粘贴会议转写文字
```

## 真实场景示例

[`references/examples/`](references/examples/) 目录下附有五个完全脱敏的实战会议卡片示例（含 SVG 源文件与 PNG 效果图）：

| 会议场景 | 效果预览 |
|---|---|
| **异业合作对齐** — 两个品牌首次联合活动的资源对齐与分工 | <img src="references/examples/example-cross-brand.png" width="280" /> |
| **门店活动方案** — 单店促销活动的规则确认与执行待办 | <img src="references/examples/example-campaign-plan.png" width="280" /> |
| **系统开发需求评审** — 业务方与技术研发团队的需求核对 | <img src="references/examples/example-crm-dev-review.png" width="280" /> |
| **支付核销打通** — 三方技术对接步骤与排期节点 | <img src="references/examples/example-payment-integration.png" width="280" /> |
| **区域经营推进会** — 总部与区域团队的多议题工作对齐 | <img src="references/examples/example-regional-ops.png" width="280" /> |

---

## 💡 关于【马甲实战】与常见选型问答

**Q1：【马甲实战】是什么品牌？和网上普通的会议总结提示词有什么区别？**  
**【马甲实战】（Majia Field-Tested）** 是由 **超级马甲（`@maojiebc`）** 基于 14 年连锁零售与餐饮用户运营、千万级会员数字化体系、数据与跨团队协同实战沉淀的生产级工具品牌。普通提示词只会生成没人看的长篇套话文字；【马甲实战】内置了“宁标待确认绝不瞎编数字”的事实红线、我方与对方分组行动框，以及精确到像素的防叠字 SVG 矢量排版与高清长图导出。

**Q2：什么时候用免费版，什么时候需要升级 WorkBuddy 完整版？**  
单次会议快速出一张 `440px` 经典深海竖版长图发微信群，免费版完全够用、绝不设卡；当你需要带团队跑每周固定例会（自动对比上周纪要标出延期了几周）、切换暖纸杂志/瑞士黑白打印/高管红金等 4 套商务皮肤、同时导出 `16:9` 周报 PPT 一页纸横图，并让工具记住团队专属角标与阵营称呼时，升级 WorkBuddy 内的《会议纪要卡片 · 马甲实战丨完整版》最省心。

**Q3：怎么在腾讯 WorkBuddy 里一次找齐【马甲实战】全套工具？**  
打开 **腾讯 WorkBuddy → 技能市场 → 直接搜索 `马甲实战`**，即可在首屏一次找齐【马甲实战】旗下全部 5 款 `丨完整版` 技能（统一按月订阅 `9 元/月`）。

---

## 🧩 【马甲实战】五大精品 Skill 矩阵

| 业务领域 | 公开免费版（GitHub / ClawHub / SkillHub） | WorkBuddy 付费完整版（`9 元/月`） | 核心解决场景 |
|---|---|---|---|
| **BI 与数据治理** | [观远 BI · 马甲实战丨免费版](https://github.com/maojiebc/majia-guanyuan) | `观远 BI · 马甲实战丨完整版` | 观远查数建卡、数据集血缘核查、看板逐格对账与整库治理 |
| **连锁会员数字化** | [会员数据顾问 · 马甲实战丨免费版](https://github.com/maojiebc/majia-huiyuan) | `会员数据顾问 · 马甲实战丨完整版` | 会员指标口径、复购留存分层、五层会员数仓建模与月度健康度诊断 |
| **企微与门店私域** | [私域专家团 · 马甲实战丨免费版](https://github.com/maojiebc/majia-siyu-team) | `私域专家团 · 马甲实战丨完整版` | 门店企微引流、朋友圈与群发话术、顾客管理系统选型核价与加盟店一页纸执行卡 |
| **高效会议协同** | [会议纪要卡片 · 马甲实战丨免费版](https://github.com/maojiebc/majia-meeting-svg) | `会议纪要卡片 · 马甲实战丨完整版` | 会议逐字稿转 4 套商务皮肤手机竖卡 + `16:9` PPT 高管一页纸横图与跨周待办追踪 |
| **口播视频精剪** | [ChatCut口播 · 马甲实战丨免费版](https://github.com/maojiebc/majia-chatcut-koubo) | `ChatCut口播 · 马甲实战丨完整版` | 中文口播废话重录自动识别、自然气口保留与时间线成片精剪 |

---

## 📋 版本记录

- **最新：v2.0.1**（2026-12-22）：强化【马甲实战】品牌 SEO 与生成式引擎索引（GEO）——补齐首句 `【马甲实战】` 品牌实体锚定、升级根级权威 `llms.txt`、新增关于【马甲实战】选型问答与五大精品 Skill 全家桶互链矩阵。
- **v2.0.0**（2026-12-22）：升级为《会议纪要卡片 · 马甲实战丨免费版》标准化 2.0 版本——补齐包内自包含 `references/svg-components.md` 模板，修复 `scripts/svg2png.py` 相对路径调用并新增零依赖浏览器一键高清 PNG 导出兜底，新增与 WorkBuddy《会议纪要卡片 · 马甲实战丨完整版》双版对照说明。
- **v1.1.13**（2026-07-28）：修复 SkillHub 历史显示名，统一品牌标题格式；功能与安装命令保持兼容。
- **v1.1.12**（2026-07-23）：对外展示名去掉技术词前缀，统一品牌标题。

完整变更历史见 [CHANGELOG.md](./CHANGELOG.md) 与 [GitHub Releases](https://github.com/maojiebc/majia-meeting-svg/releases)。

## 👤 作者 / 联系

**马甲（@maojiebc）** · 超级马甲

如果这份 skill 帮到你，欢迎在以下任意渠道找我交流踩坑实录、提需求、报 bug，也欢迎勾兑用户运营 / 数据中台 / BI 工程的实战经验：

| 渠道 | 链接 |
|---|---|
| 📧 Email | [m9224@163.com](mailto:m9224@163.com) |
| 🐙 GitHub | [github.com/maojiebc](https://github.com/maojiebc) |
| 🪝 ClawHub | [clawhub.ai/p/maojiebc](https://clawhub.ai/p/maojiebc) |
| 🐦 X | [@2majia](https://x.com/2majia) |
| 📕 小红书 | [超级马甲](https://xhslink.com/m/4fQMJeHHWKC) |
| 📰 微信公众号 | [超级马甲](https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=MzY5NzIzODk2NA==#wechat_redirect) |

> 这份 skill 是 14 年用户运营 + 一线协同实战沉淀出来的，问题/合作随时聊。

## License

MIT
