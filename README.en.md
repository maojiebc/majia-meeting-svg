# majia-meeting-svg

[![Skill Version](https://img.shields.io/badge/skill-v2.0.0-blue)](./SKILL.md)
[![skills.sh](https://skills.sh/b/maojiebc/majia-meeting-svg)](https://skills.sh/maojiebc/majia-meeting-svg)

> **会议纪要卡片 · 马甲实战丨免费版** (Meeting Minutes Visual Cards · Majia Free Edition · `v2.0.0`)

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

> 👉 **How to get the Full Edition**: **Open Tencent WorkBuddy → Skill Market (技能市场) → Search `会议纪要卡片 · 马甲实战丨完整版` to subscribe and invoke** (`¥9/month`, pure local generation with zero extra third-party usage fees).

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

## Version History

- **Latest: v2.0.0** (2026-12-22): Standardized `会议纪要卡片 · 马甲实战丨免费版` 2.0 release — added self-contained `references/svg-components.md`, updated `scripts/svg2png.py` to package-relative paths with a zero-dependency browser HD PNG exporter fallback, and added the dual-edition comparison table for WorkBuddy `会议纪要卡片 · 马甲实战丨完整版`.
- **v1.1.13** (2026-07-28): Unified historical SkillHub display title; commands and slug unchanged.
- **v1.1.12** (2026-07-23): Removed technical `SVG` prefix from public display name.
- **v1.1.11** (2026-05-21): Replaced cropped preview with full PNG and added five scenario examples.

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
