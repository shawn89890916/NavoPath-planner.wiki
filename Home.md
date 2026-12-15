# NavoPath Wiki

适用版本：[2.2.0 正式版](https://github.com/shawn89890916/NavoPath-planner/releases/tag/v2.2.0) · 更新于 2026-12-15 · [English](#english-guide)

NavoPath 把项目、任务和时间轴放在同一个工作区。先把项目拆成任务，再把眼下要做的任务安排到具体时间

## 下载与开始使用

| 使用方式 | 打开方式 |
| --- | --- |
| 网页版 | [打开网页版](https://app.navopath.com/)，不用注册就能开始 |
| Windows | 在[官方下载页](https://navopath.com/download)下载安装版；[正式发布页](https://github.com/shawn89890916/NavoPath-planner/releases/latest)也提供便携版 |
| macOS | 从[正式发布页](https://github.com/shawn89890916/NavoPath-planner/releases/latest)下载 DMG，有通用、Apple 芯片和 Intel 版本 |

首次打开时可选择语言、外观和插件，也可以跳过登录。已安装桌面版可在设置里手动检查更新；日常使用选默认的正式更新渠道

## 把项目安排到时间轴

1. **整理任务**：在左侧任务区建立项目、任务和子任务，不用一次排完整个项目
2. **安排时间**：把要做的任务拖到右侧时间轴，拖动时间块可改时间，拖动块的上下边缘可改时长；不用指定具体时间的事项可放进全天栏
3. **调整计划**：用日、三日、周或月视图查看安排；日、三日和周视图的当前时间线会标出现在的位置
4. **开始与完成**：从任务区或时间块勾选完成。桌面版可在设置中打开任务开始提醒，无需启用 Navo AI

## 本地数据、云同步与备份

- **不登录**：桌面数据在这台设备上；网页版数据保存在当前浏览器的站点存储。换设备、换浏览器或清除站点数据前先导出备份
- **跨设备同步**：在设置的账户区域用邮箱注册，确认邮件后，在各台设备上登录同一个账号。忘记密码可用登录页的找回入口
- **从旧云端升级**：2.2.0 使用新云端。旧账号和仅存旧云端的数据不会自动迁移，不要把重新注册当成恢复旧数据
- **恢复工作区**：在还能看到原数据的设备上，打开设置中的 **数据与备份**，先导出备份。升级后注册并登录新账号，再导入备份，核对任务和时间轴是否完整

## 插件、外观与调用接口

- **插件**：用顶栏插件区域的 **＋** 打开添加页；右键插件图标可进入设置或使用该插件提供的快捷操作
- **专注计时**：官方番茄钟提供倒计时、心流计时和正计时。已启用的桌面小组件也可以从顶栏打开
- **外观**：在外观设置中更改主题。Liquid Glass、Retro 98 和新拟物等主题可按需安装
- **Navo AI 与 MCP**：AI 是可选功能，不影响手动排程和本地提醒。连接外部助手请看 [MCP 配置指南](https://github.com/shawn89890916/NavoPath-planner/blob/v2.2.0/docs/mcp-configuration.md)，只授予需要的权限

[官网更新日志](https://navopath.com/changelog) · [源码与本地启动](https://github.com/shawn89890916/NavoPath-planner/tree/v2.2.0) · [自托管部署](https://github.com/shawn89890916/NavoPath-planner/blob/v2.2.0/docs/dayflow-web-deploy.md)

## English guide

Applies to [NavoPath 2.2.0 stable](https://github.com/shawn89890916/NavoPath-planner/releases/tag/v2.2.0), released December 15, 2026

### Install or open

Open the [web app](https://app.navopath.com/) without creating an account, or use the [official download page](https://navopath.com/download). The [latest stable release](https://github.com/shawn89890916/NavoPath-planner/releases/latest) includes a Windows installer, a portable Windows build, and macOS disk images for universal, Apple silicon, and Intel installations

### Plan and schedule

Organize projects, tasks, and subtasks on the left. Drag tasks onto the timeline on the right, or put untimed tasks in the all-day row. Move a time block to reschedule it; drag its top or bottom edge to change the duration. Use the day, three-day, week, or month view to review your plan. Day, three-day, and week views mark the current time. Desktop task-start reminders work without Navo AI

### Sync, backups, and upgrading

- Without an account, data stays on the device or in the current browser's site storage. Export a backup before changing devices or clearing browser data
- To sync across devices, register with an email address, confirm the email, and sign in to the same account on each device. Use the sign-in screen to reset a password
- **2.2.0 uses a new cloud service.** Old accounts and data stored only in the previous cloud do not migrate automatically. On a device that still shows your data, export a backup under **Settings → Data & Backup**. Register and sign in to the new account, then import the backup and check your tasks and timeline

### Plugins and developer guides

Use **＋** in the top plugin toolbar to add plugins. Right-click a plugin icon for settings or available shortcuts. The official Pomodoro combines countdown, flow, and stopwatch modes. Desktop widgets and optional themes can be enabled separately

[Changelog](https://navopath.com/changelog?lang=en) · [MCP configuration](https://github.com/shawn89890916/NavoPath-planner/blob/v2.2.0/docs/mcp-configuration.md) · [Web self-hosting](https://github.com/shawn89890916/NavoPath-planner/blob/v2.2.0/docs/dayflow-web-deploy.md)
