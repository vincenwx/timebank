# CLAUDE.md — 时间银行

给孩子用的 iPhone 时间储蓄 App。主入口是 `desktop.html`（儿童虚拟桌面，iframe 承载 `index.html` 时间银行与 `schedule.html` 日程清单，同源共享 localStorage）。每个 App 均为单文件应用，无构建、无后端。维护操作流见 `~/.agents/skills/timebank/SKILL.md`。

## 硬性约定（改动不得违反）

- 数据存 localStorage，键 `timeBank_v2` / `timeBankTimer_v2`；重置数据 = 升键版本号，不写删数据逻辑
- 桌面 PIN 键 `kidsDesktopPinHash`，存 SHA-256 散列（djb2 兜底）；家长中心充/扣时间必须维护 `maxLevel` 只升不降；iframe 已加载时用 `w.state = w.loadState()` 就地同步
- 日程自定义键 `scheduleTasksCustom_v1`：「出门」必须锁定末项（duration 0，星星/出门逻辑依赖它）；家长中心改完把 `loadedFrames.schedule` 置 false 让 iframe 下次重载；日程母版 V25 与 `schedule.html`、desktop.html 的 `SCHED_DEFAULTS` 三处默认任务表必须同步改
- Font Awesome 限用 4.7.0 真实存在的图标（`fa-tshirt` 不存在，曾致「穿衣」图标空白，已改 `fa-male`）；上新图标前先 grep CDN CSS 验证
- 每页一屏显示不滚动：`100dvh` + flex 纵向布局，按 375×667（iPhone SE）与 414×896（iPhone 11）验证；列表内部滚动
- 输入框字体 16px（防 iOS 聚焦放大）；触控目标 ≥40px；适配 safe-area
- 用户输入（备注）渲染前必须 `escapeHtml`；禁用原生 alert/confirm，用内置弹窗
- 里程碑 `state.maxLevel` 只升不降
- 提示音 WebAudio 合成（无音频文件资源）；Wake Lock 需 https，file:// 静默失败属预期
- 字体走 fonts.loli.net CDN（ZCOOL KuaiLe + Baloo 2），必须有系统字体兜底；日程另依赖 Tailwind/FontAwesome CDN（需联网）
- 不模仿 iOS 系统手势（上划返回）；App 内导航一律用左上「‹ 桌面」按钮

## 验证

- `node -e`：`new Function` 编译 `<script>` 块；比对 getElementById 目标 id 全部存在
- 截图：无头 Chrome 最小宽度 500px，真实手机视口用 iframe 套壳页测（`_frame*.html` 已 gitignore，用完即删）

## 部署

`git add <改动文件> && git commit && git push` → GitHub Pages 约 1 分钟生效 → curl 特征串确认 → 提醒用户 iPhone 彻底关开 App。改完直接推，不用逐次请示（用户 2026-09-01 确认）。日程的母版是 `儿童日程管理 V24.html`（gitignore 私物），改完要同步到 `schedule.html`。

## 无关文件

- `儿童日程管理 V23.html` / `儿童日程管理 V24.html`：用户私物，已 gitignore，勿提交勿删除
- `../时间银行.html`（桌面）：旧版深色单文件，保留不动
