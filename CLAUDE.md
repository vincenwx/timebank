# CLAUDE.md — 时间银行

给孩子用的 iPhone 时间储蓄 App。单文件应用：`index.html` 承载全部 HTML/CSS/JS，无构建、无依赖、无后端。维护操作流见 `~/.agents/skills/timebank/SKILL.md`。

## 硬性约定（改动不得违反）

- 数据存 localStorage，键 `timeBank_v2` / `timeBankTimer_v2`；重置数据 = 升键版本号，不写删数据逻辑
- 每页一屏显示不滚动：`100dvh` + flex 纵向布局，按 375×667（iPhone SE）验证；记录列表内部滚动
- 输入框字体 16px（防 iOS 聚焦放大）；触控目标 ≥40px；适配 safe-area
- 用户输入（备注）渲染前必须 `escapeHtml`；禁用原生 alert/confirm，用内置弹窗
- 里程碑 `state.maxLevel` 只升不降
- 提示音 WebAudio 合成（无音频文件资源）；Wake Lock 需 https，file:// 静默失败属预期
- 字体走 fonts.loli.net CDN（ZCOOL KuaiLe + Baloo 2），必须有系统字体兜底

## 验证

- `node -e`：`new Function` 编译 `<script>` 块；比对 getElementById 目标 id 全部存在
- 截图：无头 Chrome 最小宽度 500px，真实手机视口用 iframe 套壳页测

## 部署

`git add index.html && git commit && git push` → GitHub Pages 约 1 分钟生效 → curl 特征串确认 → 提醒用户 iPhone 彻底关开 App。改完直接推，不用逐次请示（用户 2026-09-01 确认）。

## 无关文件

- `儿童日程管理 V23.html`：用户私物，已 gitignore，勿提交勿删除
- `../时间银行.html`（桌面）：旧版深色单文件，保留不动
