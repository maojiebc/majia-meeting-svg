# Changelog

All notable changes to **会议纪要卡片 · 马甲实战丨免费版** (`majia-meeting-svg`) are documented in this file.

## [2.0.0] - 2026-12-22

### Added
- 新增包内自包含 `references/svg-components.md`（经典深海配色 `440px` 手机竖版 SVG 组件模板与防重叠规范），确保开箱 100% 闭环可用。
- 在 `scripts/svg2png.py` 中新增本地 Chrome/Edge Headless 渲染支持及无第三方依赖环境下的零外部请求浏览器一键高清 PNG 导出页（`.export.html`）兜底。
- 在 `README.md`、`README.en.md` 与 `SKILL.md` 补充免费版与腾讯 WorkBuddy《会议纪要卡片 · 马甲实战丨完整版》双版功能对照与升级指引。

### Fixed & Changed
- 正式升级品牌展示名为「会议纪要卡片 · 马甲实战丨免费版」（`v2.0.0`）。
- 修正 `SKILL.md` 中 `scripts/svg2png.py` 调用方式为标准包内相对路径，移除历史本机绝对路径写法与运行时安装副作用。

## [1.1.13] - 2026-07-28

### Fixed
- 修复 SkillHub 历史显示名，统一对外标题格式；功能、slug 与安装命令保持不变。

## [1.1.12] - 2026-07-23

### Changed
- 对外展示名去掉「SVG」技术词前缀，统一品牌标题。

## [1.1.11] - 2026-05-21

### Changed
- 效果预览升级为完整 PNG 长图，并补充五类实战场景脱敏示例。
