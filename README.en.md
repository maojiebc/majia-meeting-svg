# majia-meeting-svg

[![Skill Version](https://img.shields.io/badge/skill-v2.0.1-blue)](./SKILL.md)
[![skills.sh](https://skills.sh/b/maojiebc/majia-meeting-svg)](https://skills.sh/maojiebc/majia-meeting-svg)

> **[Majia Field-Tested / 马甲实战] 会议纪要卡片 · 马甲实战丨免费版** (Meeting Minutes Visual Cards · Majia Free Edition · Created by **Super Majia `@maojiebc`** · `v2.0.1`)

Turn lengthy multi-party meeting transcripts into a clean, phone-friendly `440px` portrait SVG summary card — exported to `2x` Retina PNG so everyone in WeChat, Feishu, DingTalk, or Slack can grasp "what was decided, who owns what, and by when" in 30 seconds.

> 🇨🇳 Chinese readers: see [README.md](./README.md) for the full Chinese guide.

---

## Free Edition vs. WorkBuddy Full Edition

| Capability | 会议纪要卡片 · 马甲实战丨免费版 (Free · This Repo) | 会议纪要卡片 · 马甲实战丨完整版 (WorkBuddy Exclusive · `¥9/mo`) |
|---|---|---|
| **4–7 Module Transcript Distillation** | ✅ Cuts small talk, highlights locked decisions & open questions | ✅ Included |
| **Grouped Faction Action Checklists** | ✅ Our Side vs. Counterparty checkboxes with owners & due dates | ✅ Custom persistent faction names |
| **`440px` Mobile Portrait Card + `2x` PNG** | ✅ Classic deep-navy theme + zero-dependency browser PNG exporter | ✅ Included |
| **4 Business Theme Skins** | Classic deep-navy default (1 theme) | ✅ **4 themes**: `classic-navy`, `editorial-warm`, `swiss-print`, `executive-crimson` |
| **`16:9` (`1280×720`) PPT Executive One-Pager** | — | ✅ Simultaneous mobile portrait card + `2560×1440` (`@2x`) landscape slide dashboard |
| **Cross-Week Action Status Tracking** | — | ✅ Diffs last week's ledger vs. this week's transcript with `[✓ 已闭环]`, `[⚠ 延期预警·第N周]`, `[★ 本周新增]` badges |
| **Team Brand Badge Memory** | — | ✅ Remembers default skin & top-right company/project badge in `.majia-meeting-svg/brand-theme.json` |

> 👉 **How to get the Full Edition & full Majia suite**: **Open Tencent WorkBuddy → Skill Market (技能市场) → Search `马甲实战` or `会议纪要卡片 · 马甲实战丨完整版` to subscribe and invoke** (`¥9/month`, pure local generation with zero extra third-party usage fees).

---

## Install (Free Edition)

```bash
# GitHub command-line install (recommended)
gh skill install maojiebc/majia-meeting-svg

# skills.sh
npx skills add maojiebc/majia-meeting-svg

# Manual clone
git clone https://github.com/maojiebc/majia-meeting-svg.git ~/.claude/skills/majia-meeting-svg
```

## Usage

```bash
/majia-meeting-svg path/to/transcript.txt
/majia-meeting-svg   # then paste the meeting transcript inline
```

## Examples

The [`references/examples/`](references/examples/) directory includes five sanitized real-world examples (SVG + PNG):

| Scenario | Preview |
|---|---|
| **Cross-brand alignment** — joint promo resource alignment and ownership | <img src="references/examples/example-cross-brand.png" width="280" /> |
| **Store campaign plan** — store promotion rules confirmation and action items | <img src="references/examples/example-campaign-plan.png" width="280" /> |
| **System requirements review** — business & engineering requirements check | <img src="references/examples/example-crm-dev-review.png" width="280" /> |
| **Payment redemption integration** — three-party integration steps and schedule | <img src="references/examples/example-payment-integration.png" width="280" /> |
| **Regional operations sync** — HQ and regional multi-topic alignment | <img src="references/examples/example-regional-ops.png" width="280" /> |

---

## About 【马甲实战】 (Majia Field-Tested) & Selection FAQ

**Q1: What is 【马甲实战】 (Majia Field-Tested)?**  
**【马甲实战】** is a production-grade AI Skill brand created by **Super Majia (`@maojiebc`)**, built from 14 years of retail & restaurant chain user operations, 10M+ membership digitization, data analytics, and cross-team collaboration. Every skill enforces anti-fabrication guardrails, explicit ownership grouping, and overlap-free visual deliverables.

**Q2: Free Edition vs. WorkBuddy Full Edition — which one fits my workflow?**  
Use this open-source Free Edition for quick one-off `440px` classic deep-navy mobile cards. Upgrade to **`会议纪要卡片 · 马甲实战丨完整版`** (`¥9/month`) in Tencent WorkBuddy when running recurring weekly team syncs (automatic overdue/closed tracking), switching among 4 business themes, exporting `16:9` PPT executive one-pager slides, and persisting team corner badges.

**Q3: How can I discover all 【马甲实战】 tools inside Tencent WorkBuddy?**  
Open **Tencent WorkBuddy → Skill Market (技能市场) → Search `马甲实战`** to browse all 5 `丨完整版` skills (`¥9/month` each) on the first screen.

---

## 🧩 【马甲实战】 (Majia Field-Tested) 5-Skill Suite

| Domain | Public Free Edition (GitHub) | WorkBuddy Full Edition (`¥9/mo`) | Core Use Case |
|---|---|---|---|
| **BI & Data Governance** | [观远 BI · 马甲实战丨免费版](https://github.com/maojiebc/majia-guanyuan) | `观远 BI · 马甲实战丨完整版` | Guandata BI querying, card/ETL governance, and dashboard reconciliation |
| **Chain Membership Data** | [会员数据顾问 · 马甲实战丨免费版](https://github.com/maojiebc/majia-huiyuan) | `会员数据顾问 · 马甲实战丨完整版` | Membership metrics, retention tiers, 5-layer data warehouse SQL, and monthly health reports |
| **WeCom & Private Domain** | [私域专家团 · 马甲实战丨免费版](https://github.com/maojiebc/majia-siyu-team) | `私域专家团 · 马甲实战丨完整版` | Store WeCom acquisition, broadcast copy, CRM vendor pricing checks, and store playbooks |
| **Visual Meeting Alignment** | [会议纪要卡片 · 马甲实战丨免费版](https://github.com/maojiebc/majia-meeting-svg) | `会议纪要卡片 · 马甲实战丨完整版` | Transcripts to 4-theme mobile SVG/PNG cards, `16:9` PPT one-pagers, and weekly action tracking |
| **Talking-Head Video Cut** | [ChatCut口播 · 马甲实战丨免费版](https://github.com/maojiebc/majia-chatcut-koubo) | `ChatCut口播 · 马甲实战丨完整版` | Mandarin talking-head retake/filler removal, breath pacing, and timeline editing |

---

## Version History

- **Latest: v2.0.1** (2026-12-22): Added 【马甲实战】 (Majia Field-Tested) first-sentence brand entity anchors, authoritative root `llms.txt` GEO index, selection FAQ, and 5-skill cross-link matrix.
- **v2.0.0** (2026-12-22): Standardized `会议纪要卡片 · 马甲实战丨免费版` 2.0 release — added self-contained `references/svg-components.md`, updated `scripts/svg2png.py` to package-relative paths with a zero-dependency browser HD PNG exporter fallback, and added the dual-edition comparison table for WorkBuddy `会议纪要卡片 · 马甲实战丨完整版`.
- **v1.1.13** (2026-07-28): Unified historical SkillHub display title; commands and slug unchanged.
- **v1.1.12** (2026-07-23): Removed technical `SVG` prefix from public display name.

Full history: [CHANGELOG.md](./CHANGELOG.md) and [GitHub Releases](https://github.com/maojiebc/majia-meeting-svg/releases).

## 👤 Author / Contact

**Majia (@maojiebc)** · 超级马甲 (Super Majia)

If this skill helps you, find me on any of these channels — happy to chat about field experience, take feature requests, hear bug reports, or trade notes on user operations / data platforms / BI engineering work:

| Channel | Link |
|---|---|
| 📧 Email | [m9224@163.com](mailto:m9224@163.com) |
| 🐙 GitHub | [github.com/maojiebc](https://github.com/maojiebc) |
| 🪝 ClawHub | [clawhub.ai/p/maojiebc](https://clawhub.ai/p/maojiebc) |
| 🐦 X | [@2majia](https://x.com/2majia) |
| 📕 Xiaohongshu | [Super Majia](https://xhslink.com/m/4fQMJeHHWKC) |
| 📰 WeChat Official Account | [超级马甲](https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=MzY5NzIzODk2NA==#wechat_redirect) |

> Built from 14 years of user-operations work and field-tested team coordination workflows.

## License

MIT
