# Changelog

## 0.2.3

放宽对旧版 DSH 的兼容声明，运行逻辑不变。

- `engines.dsh` 从 `>=0.3.0-rc.4 <0.5.0-0` 放宽为 `>=0.2.3-alpha.1 <0.5.0-0`：把 0.1.0 曾经使用的早期版本线与 DSH 0.2.3 起启用 Web 路由准入的版本重新纳入声明，但不把带有本机管理路由的插件声明到准入保护尚未生效的 0.2.2 及更早版本。
- DSH 校验启用 `includePrerelease`，新范围覆盖 0.2.3 预发布线、全部 0.3.x、0.4.0 预发布/正式版和当前 npm `alpha` 标签上的 `0.4.1-alpha.2`；仍排除 API 未经验证的 `0.5.0-0` 及以后版本。
- 运行时、设置页、观察器与图标均未改动。

## 0.2.2

适配 DSH 0.4.0-rc.2，同时继续支持原来的 0.3 版本。

- `engines.dsh` 从 `^0.3.0-rc.4` 扩宽为 `>=0.3.0-rc.4 <0.5.0-0`，覆盖 0.3.0 预发布版/正式版、0.4.0 预发布版与 0.4.x，排除 0.5.0 及之后的版本。
- 对照 DSH 0.4 升级指南：本插件使用的 `ctx.inject(['webServer'])`、`webServer.register`、`ctx.effect`、客户端 `settings.section`/locale 注册和 `window.__ModuleLoader__.load` 没有改名或删除，因此没有功能代码变更。

## 0.2.1

修复 DSH 0.3 的 Web Animations API 动画未被暂停的问题。

- DSH 0.3 的主要界面动画不再只走 rAF/CSS；仅在 `sleep` 时挂起 rAF 和暂停 CSS 动画，渲染进程/GPU 仍然有持续动画。
- 遮挡时通过 `Animation.pause()` 暂停文档及 open shadow root 中的 Web Animations，恢复时用 `Animation.play()` 恢复；轮询期间继续暂停新出现的动画。
- 2026-12-20 实测（DSH 0.3.0-rc.4，StarRail 独占全屏遮挡）：
  - 可见时：渲染进程 32.1% 单核、GPU 47.9%、帧写入约 20.4 MB/s；
  - 插件生效遮挡时：渲染进程 7.1%、GPU 4.6%、帧写入约 1.83 MB/s；
  - 与未启用插件时的遮挡基线（渲染 32.7%、GPU 58.4%、写入 22.2 MB/s）相比明显下降。
- 切回 DSH 后日志确认 `client wake (visible)`，动画恢复。

## 0.2.0

适配 DSH `0.3.0-rc.4`。

- `engines.dsh` 从 `^0.2.1-rc.2` 更新为 `^0.3.0-rc.4`。
- Host 路由显式声明 `auth: 'required'`，适配 DSH 0.2.2-rc.2 起 WebServer 路由默认认证。
- Client 清单增加 locale / settings 注入依赖。
- Client 改为在 `apply` 的 `ctx.effect` 内安装 rAF 闸门、轮询、监听器与样式；禁用或热替换时清理。
- 自检通过；已在 DSH 0.3.0-rc.4 实机启用验证：真实遮挡时记录 `client sleep (occluded)`，恢复后记录 `client wake (window-focus)`。

## 0.1.0

首次发布。

**核心**
- 宿主：常驻观察器（编译版 `occlusion-watcher.exe` 优先，缺失时回退 `occlusion-watcher.ps1`），
  通过 Win32 `WindowFromPoint` 判断 DSH 主窗口是否被完全遮挡。
- 前端：被遮挡时挂起 `requestAnimationFrame` 并暂停 CSS 动画，恢复可见立即唤醒并补跑挂起回调。
- 支持 `--pid` 与 `--name` 双通道定位窗口（进程模型变化时按名字兜底）。
- 过滤 cloaked（虚拟桌面 / UWP 挂起）与点穿 / 半透明覆盖层（NVIDIA Overlay、Nahimic 等），
  避免把它们误判成遮挡。

**设置页**
- 设置 → 「遮挡降频」：实时状态（含遮挡者进程名）、启用开关、轮询间隔（300–2000 ms）、
  保存后观察器立即按新配置重启，不需要重启 DSH。
- 「最近事件」：记录每次暂停 / 恢复的时间点与累计暂停时长——遮挡时看不见面板，
  露出来后可以回看。
- 客户端事件同时写入 `%USERPROFILE%\.dsh\occlusion-throttle.log`，可在应用外验证。

**稳定性**
- 恢复时补跑挂起的 rAF 回调，上限 120 个（避免长时间遮挡后一帧爆掉）。
- 800 ms 去抖：拖窗口掠过、通知弹窗、Alt+Tab 预览不会触发暂停/恢复抖动。
- 所有失效路径（路由不可用、宿主接口变更、进程模型变化）都是「不生效」，不会影响 DSH。

**指标（本机实测，Windows 11 26H2 / Electron 44.7 / DSH 0.2.1-rc.2）**
- 观察器：编译版 0.117–0.125% 单核、15.7 MB；PowerShell 版 0.586% 单核、91.9 MB。
- 被独占全屏游戏遮挡时，原先渲染进程约 60–100% 单核 + GPU 进程 50–97%，插件生效后降到 ≈0。
