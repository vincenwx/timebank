# 时间银行

给孩子用的时间储蓄网页 App：计划一件事的时间 → 提前完成点「存入」把省下的分钟存进账户 → 之后「支取」消费。浅色薄荷绿主题，为 iPhone 主屏幕全屏使用设计。

线上地址：**https://vincenwx.github.io/timebank/**

## 本仓库的三个页面

- `/`（`index.html`）— 时间银行本体
- `/schedule.html` — 儿童日程 CHECK LIST（早晨任务打卡，iPhone 适配版）
- `/desktop.html` — **儿童虚拟桌面**（推荐入口）：仿 iOS 主屏，把上面两个 App 收进一个壳里；家长中心用 4 位 PIN 守护（首次打开先设 PIN），可给时间银行充值/扣减、**编辑日程（改名/调时长/增删项目/换图标配色，「出门」固定收尾）**、改 PIN、重置数据。配合 iOS「引导式访问」使用 = 完整儿童模式

## iPhone 安装（一次性）

1. Safari 打开 `https://vincenwx.github.io/timebank/desktop.html`
2. 分享 →「添加到主屏幕」（图标名「儿童桌面」）
3. 首次打开由家长设置 4 位 PIN，之后交给孩子使用
4. 开启引导式访问锁定：设置 → 辅助功能 → 引导式访问 → 打开并设密码；在儿童桌面 App 里三连击侧边键 → 开始。之后孩子无法退出 App，家长三连击 + 输密码解除

> 不要长按删除图标重装——数据存在 App 容器里，会一起丢掉。

## 功能

- **计时器**：时间片点击累加设定计划时长（可手输），「清零」重设；提前完成点「💰 存入」，省下的分钟自动入账；到点弹窗+连响三遍提示音
- **支取**：从余额消费时间，超额拦截
- **记录**：最近 200 条收支明细
- 每多存 10 分钟触发一次里程碑庆祝；余额变化有弹跳动效

## 数据说明

数据（余额、记录）只保存在设备本地（浏览器 localStorage），无云同步、无账号。换手机、删 App、清 Safari 网站数据都会丢失。备份导出功能在规划中。

## 部署（维护者）

GitHub Pages 托管本仓库 `main` 分支根目录。改完 `index.html` 后：

```bash
git add index.html && git commit -m "..." && git push
```

约 1 分钟生效；`curl https://vincenwx.github.io/timebank/ | grep <特征串>` 确认。iPhone 端彻底关掉 App 重开取新版。

## 文件

- `index.html` — 时间银行（单文件应用，全部界面样式与逻辑）
- `schedule.html` — 儿童日程 CHECK LIST（`儿童日程管理 V24.html` 的部署副本；Tailwind/FontAwesome 走 CDN，需联网）
- `desktop.html` — 儿童虚拟桌面（iframe 承载上面两个 App，同源共享 localStorage；PIN 存 SHA-256 散列，键 `kidsDesktopPinHash`）
- `apple-touch-icon.png` — 时间银行主屏幕图标（180×180）
- `schedule-icon.png` / `desktop-icon.png` / `icon-timebank.png` / `wallpaper.png` — 日程图标 / 桌面图标 / 桌面内时间银行图标 / 桌面壁纸
