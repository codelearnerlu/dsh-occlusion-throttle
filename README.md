# dsh-occlusion-throttle

> DSH 桌面端被其他窗口完全遮挡时，暂停它的动画渲染；重新可见时立刻恢复。

**English**: A DeepSeek Harness desktop plugin. While the app window is fully covered by
another window (notably an exclusive-fullscreen game, which Chromium's own occlusion
detection cannot see), the renderer keeps animating — measured at roughly 0.6–1.0 CPU
cores plus GPU work. This plugin detects occlusion through Win32 `WindowFromPoint`
(with per-monitor DPI awareness, ignored click-through/transparent overlays and
DWM-cloaked windows), then pauses `requestAnimationFrame`, CSS animations and Web Animations
until the window is visible again. The observer process itself measured about 0.12% of one core.
Windows desktop only. Public release: **v0.2.3** (DSH `>=0.2.3-alpha.1 <0.5.0-0`).

【中文说明见下，安装 / 验证 / 兼容性 / 发布清单都在后面。】

## 截图

设置 → 「遮挡降频」：

![设置页：实时状态、启用开关、轮询间隔、最近事件](docs/screenshots/settings.png)

## 为什么需要它

实测（本机，2026-11-05/06）：

| 状态 | 渲染进程 | GPU 进程 | 帧提交 | 备注 |
|---|---|---|---|---|
| 窗口可见（哪怕没焦点） | 65–100% 单核 | 50–90% 单核 | 每秒 6.8–9 MB | 页面里有常驻 rAF 循环 |
| 窗口被全屏游戏完全盖住 | 仍 100% 单核 | 仍 ~97% | 仍 8.6 MB/s | **Chromium 识别不到这种遮挡** |
| 窗口最小化 | **0.0%** | **0.0%** | **0** | Chromium 真的停了 |

结论：只要窗口「没被最小化」，Chromium 就按 60fps 一直出帧。Chromium 自带的
遮挡检测对「独占全屏游戏盖住」这一场景无效（游戏绕过了 DWM），所以只能自己判断。

最小化能立刻把占用清零，但最小化会改变窗口状态。本插件改用另一种方式达到同样效果：
**检测到被遮挡后，在前端把 rAF 闸掉 + 暂停 CSS 动画**，窗口重新露出时立即恢复。

## 工作原理

```
Electron 主进程 (6180)
  └─ 宿主进程 (32428)  ← 插件宿主半边 index.js 在这里
        ├─ 起一个常驻 PowerShell 观察器
        │    · 每 400ms 用 WindowFromPoint 采样窗口内 16 个点
        │    · 只要有点属于 DSH 自己 → visible；全都不属于 → occluded
        │    · 状态变化或每 2.5s 心跳时向 stdout 打一行 JSON
        └─ 暴露 GET /dsh-occlusion-throttle/state
              ↑ 前端半边 client.js 每秒轮询一次
                occluded=true 且文档无焦点 → 挂起 requestAnimationFrame
                                              + <html> 加 .dsh-occlusion-sleep
                恢复可见 / 获得焦点 / 出错 → 立即唤醒并补跑挂起的回调
```

安全策略（宁可少省电，也不搞坏界面）：

- 只有宿主明确返回 `occluded: true`，且 `document.hasFocus() === false`、页面可见时才停；
- 接口 404 / 超时 800ms / JSON 解析失败 / 宿主没就绪 → 一律当作「不遮挡」，正常渲染；
- `pointerdown`、`focus`、`visibilitychange` 都会立刻唤醒并强制刷新状态；
- 宿主观察器崩溃会自动重启（5 秒后）；状态超过 8 秒没心跳就按「未知 = 不降频」处理。

## 自身开销（实测，500ms 轮询）

| 版本 | CPU（单核均值） | 占整机 | 工作集 / 私有内存 | 线程/句柄 |
|---|---|---|---|---|
| **`occlusion-watcher.exe`**（默认） | **0.117 – 0.125%** | **~0.005%** | **15.7 MB / 12.1 MB** | 5 / 187 |
| `occlusion-watcher.ps1`（回退） | 0.586% | ~0.024% | 91.9 MB / 73.9 MB | 16 / 560 |

- 快路径：中心点属于自己就判可见（1 次 `WindowFromPoint`）；只有中心被挡住才扫 16 点。
  实测 16 点全扫也只多 0.008%——成本主要不是采样，是进程本身。
- 换算：exe 版每小时约 **4.2 CPU 秒**；PowerShell 版约 21 CPU 秒。
- 前端每秒 1 次 localhost 请求（响应约 200 B），开销 < 0.1% 单核。
- 删除 `occlusion-watcher.exe` 会自动回退到 PowerShell 版，无需改代码；
  重新编译：`csc -nologo -optimize+ -out:occlusion-watcher.exe watcher-exe.cs`。

> 注：Chromium 自带的遮挡检测对**普通窗口**遮挡是有效的（实测被 Edge 窗口盖住时
> 渲染进程自己就掉到 ~6%）。它失效的是**独占全屏游戏**那种遮挡（实测仍 100%）。
> 这个插件的价值主要体现在后者；对前者只是"无感"。

## 文件

| 文件 | 作用 |
|---|---|
| `index.js` | 宿主插件：拉起观察器、解析状态、暴露 HTTP 接口 |
| `client.js` | 前端插件：轮询状态、闸断 rAF、暂停 CSS 与 Web Animations、恢复 |
| `occlusion-watcher.ps1` | 常驻观察器（PowerShell 循环，只做查询，不改系统） |
| `occlusion-watcher.cs` | 上面脚本用到的 Win32 P/Invoke 声明 |
| `watcher-exe.cs` | 可选的 C# 原生观察器源码，可用下面的命令在本机编译 |
| `cordis.patch.yml` | bundle 挂载声明 |
| `selftest.mjs` | 宿主自检：假 ctx 挂载 + 请求状态接口 |
| `client-selftest.mjs` | 前端自检：DOM 打桩验证 rAF 闸门、Web Animations 与恢复 |

## 安装

仅支持 Windows 上的 DSH Desktop，要求 DSH `>=0.2.3-alpha.1 <0.5.0-0`。

插件正式收录到市场后，可在 DSH 插件市场搜索 `dsh-occlusion-throttle`。

在正式发布前，可以从源码安装到 desktop profile：

```sh
dsh plugin --profile desktop add github:codelearnerlu/dsh-occlusion-throttle
```

可安装的预构建包附在 GitHub Release `v0.2.3`。安装后需要重启 DSH。发布状态与打包记录见 [PUBLISHING.md](./PUBLISHING.md)。

观察器默认优先使用插件目录里本机编译的 `occlusion-watcher.exe`（不随 npm 包分发）；没有 exe 时自动回退到 `occlusion-watcher.ps1`。如需本机编译：

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" -nologo -optimize+ -out:occlusion-watcher.exe watcher-exe.cs
```

## 验证

**难点**：要测「被遮挡时暂停渲染」，就得先把窗口盖住，盖住后又看不见面板。

三种办法，任选：

1. **看日志（推荐）** —— 在另一块屏或另一个窗口里实时跟：
   ```powershell
   Get-Content "$env:USERPROFILE\.dsh\occlusion-throttle.log" -Wait -Tail 5
   ```
   然后把 DSH 窗口完全盖住 3 秒再放开，日志里会出现
   `client sleep (occluded)` / `client wake`。
2. **看面板回放** —— 设置 → 遮挡降频 → 「最近事件」列出每次暂停/恢复的时间，
   以及「累计暂停 X 秒 · N 次暂停」。盖住几秒再放开，回来看即可。
3. **命令行查状态** —— 端口每次启动都变，用 GUI 地址里的那个：
   ```powershell
   curl.exe -s http://127.0.0.1:<端口>/dsh-occlusion-throttle/state
   ```

看效果：任务管理器里 `DeepSeek Harness (renderer)` 在遮挡期间应掉到接近 0。

前端调试口：`window.__DSH_OCCLUSION_THROTTLE__`（`{ stats, poll, wakeNow }`）。

## 自检（不装也能跑）

```powershell
node .\selftest.mjs             # 宿主：真实状态接口、配置写入与观察器重启
node .\client-selftest.mjs      # 前端：rAF、Web Animations、设置页与清理
$env:DSH_OCCLUSION_TARGET_PID = "<pid>"  # 可选：盯着别的进程测 occluded 分支
```

## 卸载

1. 从 `package.json` 的 `dependencies` 与 `dsh.profile.bundles` 里删掉对应行；
2. 删掉 `node_modules\dsh-occlusion-throttle` 这个链接；
3. 重启 DSH。

> 发布状态、检查清单与打包注意事项见 [PUBLISHING.md](./PUBLISHING.md)。
> 当前状态：**已发布到公开 GitHub 仓库与 Release `v0.2.3`；尚未发布到 npm，也未提交 dsh 市场。**

## 兼容性

### 兼容范围扩展（0.2.3）

- `engines.dsh` 从 `>=0.3.0-rc.4 <0.5.0-0` 放宽为 `>=0.2.3-alpha.1 <0.5.0-0`。0.1.0 曾在 0.2.1 预发布线上使用；DSH 0.2.3 起对自定义 Web 路由启用准入校验，因此带本机配置/事件接口的 0.2.3 是最早纳入新声明的版本。当前核心逻辑已经过 0.3/0.4 的适配，并将初始化/清理保留在兼容回退中。
- DSH 对 `engines.dsh` 启用预发布匹配；范围包含 `0.4.1-alpha.2` 等当前 0.4 预发布，但不声明未经验证的 0.5.x。
- 0.2.1 的 Web Animations 路径已经覆盖旧版 Chromium；实际长期运行与性能验证仍以 0.3/0.4 为准，早期 0.2.3 线属于声明的兼容范围而非本次重新实机验证的环境。

### DSH 0.4.0-rc.2 适配（0.2.2）

- `engines.dsh` 从 `^0.3.0-rc.4` 扩宽为 `>=0.3.0-rc.4 <0.5.0-0`，同时保留对 DSH 0.3.0 的兼容，并覆盖 0.4.0 预发布版与 0.4.x。
- 对照 DSH 0.4 的升级指南，插件使用的 Host 路由/服务注入、`ctx.effect` 与客户端 `settings.section`、locale 注册接口没有移除或变更，运行时逻辑无需改动。

### DSH 0.3.0-rc.4 适配（0.2.x）

- `engines.dsh` 更新为 `^0.3.0-rc.4`。
- DSH 0.3 的 WebServer 路由默认要求认证；`state` / `config` / `event` 路由显式声明 `auth: 'required'`，由桌面端同源已登录页面访问。
- Client 清单声明了 `@deepseek-ai/dsh-client-locale` 与 `@deepseek-ai/dsh-client-ui-settings` 注入依赖，确保设置分区在服务就绪后注册。
- rAF 闸门、轮询、事件监听器和样式从 factory 移到 `apply` 的 `ctx.effect` 中，禁用或热替换插件时会恢复原始 rAF/定时器并清理样式；同时保留早期的 rAF 接管，避免主界面循环在 apply 前缓存原生 rAF。
- **0.2.1**：DSH 0.3 的主界面动画使用 Web Animations API，CSS `animation-play-state` 和 rAF 闸门无法暂停它们。插件现在在遮挡时暂停 `document.getAnimations()`（含 open shadow root）中的运行中动画，恢复可见时调用 `play()` 继续。
- 2026-12-20 实测（本机 DSH 0.3.0-rc.4）：
  - 普通 Edge 窗口遮挡：Chromium 自带降频有效，渲染进程约 0.96% 单核，GPU 约 0.08%；
  - 独占全屏 `StarRail` 遮挡：渲染进程仍约 32.7% 单核，GPU 约 58.4%，帧写入约 22 MB/s，与可见时基本持平，因此本插件仍然有必要；
  - 启用本插件（0.2.1，修复 Web Animations 后）实测：游戏遮挡时进入 `client sleep (occluded)`；可见时渲染进程 32.1% 单核、GPU 47.9%、帧写入约 20.4 MB/s，遮挡时降到 7.1% / 4.6% / 1.83 MB/s；切回 DSH 后记录 `client wake (visible)`，界面正常恢复。

### 依赖的接口与稳定性

| 依赖 | 稳定性 | 失效后果 |
|---|---|---|
| `WindowFromPoint` / `GetAncestor` / `GetWindowRect` / `EnumWindows` / `IsIconic` / `IsWindowVisible` / `GetForegroundWindow` / `GetSystemMetrics` | Win32 老接口，XP 至今未变 | — |
| `SetProcessDpiAwarenessContext`(Win10 1703+) → `shcore.SetProcessDpiAwareness`(8.1+) → `SetProcessDPIAware`(Vista+) | 三级回退，任一可用即可 | 全是高 DPI 时坐标可能偏，但采样与判定仍在同一坐标系内自洽 |
| `DwmGetWindowAttribute(DWMWA_CLOAKED)` | Win7+ | 取不到时按「未 cloaked」处理 |
| DSH 宿主：`ctx.inject(['webServer'])` / `webServer.register` / `ctx.effect` | **内部契约**，随 DSH 版本可能变 | 路由不注册 → 前端 404 → **永不降频**（安全失败） |
| DSH 前端：`window.__ModuleLoader__.load({id, factory})` | **内部契约** | 前端不加载 → 只有省电失效，不影响 DSH |
| 清单：`dsh.bundle.patch` / `dsh.client` | 半公开 | 插件不加载 |
| 进程模型：宿主是 Electron 主进程的子进程 | 可能变 | 已用 `--pid` + `--name` 双通道兜底；两者都失败则 `nowindow` → 不降频 |

**所有失效路径都是「不生效」，没有一条会拖慢或搞坏 DSH。**

### Windows 更新

- 功能更新（如 24H2 → 26H2）：上面那批 user32 API 不受影响；每次 tick 重新枚举窗口，
  分辨率、缩放、多屏排列变化都能自适应。
- 若 Windows 把游戏改成「窗口化全屏 / 全屏优化」：Chromium 自己的遮挡检测会生效，
  本插件变成 no-op —— 正确且安全。
- 虚拟桌面切换 / RDP 断开：窗口会被 DWM cloaked，已过滤，不会误判成遮挡。
- `.NET Framework 4.8` 的 `csc.exe` 路径（`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\`）
  在 26H2 上仍存在；它只用于**重新编译**观察器，编译不了就自动用 .ps1。

### NVIDIA 驱动更新

插件完全不碰 GPU，所以驱动本身不会破坏它。真正相关的是**覆盖层**：

- GeForce Experience / NVIDIA app 会常驻 `NVIDIA Overlay`（本机实测 5 个进程，窗口覆盖整屏）。
  这类窗口是 layered + 点穿，若被当成遮挡会导致误停。
  **已防护**：`WS_EX_TRANSPARENT`、`WS_EX_LAYERED` 且 alpha < 250、以及 cloaked 的窗口都
  不算「盖住」。
- 驱动设置里的 MPO / VRR / 全屏优化开关，只影响游戏走独占还是 borderless，
  进而影响「插件是否被需要」，不影响判定正确性。
- 换驱动后建议跑一次排查命令，看 `cover` 字段是不是覆盖层：
  `occlusion-watcher.exe --pid <DSH 主进程 pid> --interval 500`

### DSH 版本更新

- 0.1.0 声明 `engines.dsh: ^0.2.1-rc.2`；0.2.0/0.2.1 更新为 `^0.3.0-rc.4`；0.2.2 扩宽为 `>=0.3.0-rc.4 <0.5.0-0`；0.2.3 再把下界放宽到 `>=0.2.3-alpha.1 <0.5.0-0`，不声明路由准入尚未生效的更早版本（市场用它做兼容性标记；顶层优先于 `peerDependencies`）。
- 升级 DSH 后建议跑一次自检：
  ```powershell
  & $node .\selftest.mjs
  & $node .\client-selftest.mjs
  curl.exe -s http://127.0.0.1:6982/dsh-occlusion-throttle/state
  ```

## 发布说明

- 市场条目位于 [`awesome-dsh-plugin/awesome-dsh-plugin`](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) 的 `data/plugins/codelearnerlu__dsh-occlusion-throttle.yml`。
- npm 包只带构建源码与 PowerShell 回退脚本；本机编译的 `occlusion-watcher.exe` 被 `.gitignore` 和 `files` 白名单排除，不随包分发。
- 只读窗口几何、只在本机 `127.0.0.1` 通信、不上传数据、不联网；不包含 `postinstall` 或 `prepack`。
- 当前已带实时状态、启用开关、轮询间隔（300–2000 ms）与最近事件设置页。
- 发布前检查、版本规则和提交步骤见 [PUBLISHING.md](./PUBLISHING.md)。

## 已知边界

- 只支持 Windows（依赖 Win32 `WindowFromPoint`）。
- 判断是「整窗被遮挡」；**部分遮挡**（有任何一个采样点露出来）视为可见，不降频。
- 暂停 rAF 只影响动画；文本流式更新走 React 直接提交 DOM，仍会正常刷新，但**动画类效果在遮挡期间不动**。
- 宿主会拉起一个常驻观察器助手（优先本机编译的 exe，缺失时回退 PowerShell；只做查询，实测开销约 0.12%–0.6% 单核）。
- 如果将来 DSH 自己支持了遮挡检测，这个插件可以直接删掉。
