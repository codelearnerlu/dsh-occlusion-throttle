# 发布检查清单 — dsh-occlusion-throttle 0.2.3

> 更新：2027-01-02。本文件是维护者的发布前检查表，不随 npm 包分发。
> **当前状态：0.2.3 已发布到公开 GitHub 仓库及 Release；尚未发布 npm，也未提交市场。**

## 当前版本与远端

| 项 | 状态 |
|---|---|
| 本地版本 | `0.2.3`，`engines.dsh: >=0.2.3-alpha.1 <0.5.0-0`，支持 Windows Desktop |
| 当前运行 | DSH `0.4.0-rc.2`，插件 fiber `active`，状态路由返回 `401`（已注册且受准入保护） |
| 公开仓库 | <https://github.com/codelearnerlu/dsh-occlusion-throttle>（MIT） |
| 远端 `main` | 已更新到 0.2.3 发布提交并打 `v0.2.3` 标签，GitHub Release 附版本无关文件名的 tarball |
| npm | 包名 `dsh-occlusion-throttle` 可用（registry 404），尚未发布 |
| dsh 市场 | 尚未提交收录 |

## 发布前检查（已完成）

- [x] `node --check index.js`、`node --check client.js`。
- [x] `node selftest.mjs`：Host 注册状态/配置/事件路由，真实状态端点响应，轮询间隔写入并重启观察器，测试后恢复配置。
- [x] `node client-selftest.mjs`：rAF 闸门、Web Animations 暂停/恢复、设置页渲染与文案、唤醒后补跑回调、清理逻辑。
- [x] 实机启用：DSH 0.4.0-rc.2 上插件 active；设置页与状态路由正常注册。实际全屏遮挡性能数据是 0.3 阶段测得的，0.4 尚未重新做独占全屏压测。
- [x] 公共元数据：MIT、作者、仓库/主页/问题链接、关键字、`engines.dsh`、`os: ["win32"]`、`dsh.bundle`、`dsh.client`、本地化标题/描述、PNG 图标、发布文件白名单。
- [x] 打包白名单排除 `occlusion-watcher.exe`、`PUBLISHING.md`、测试日志与用户配置；包内仅带观察器源码、PowerShell 回退与可选本地编译脚本。
- [x] 2027-01-02 最终 `npm pack` 成功：`dsh-occlusion-throttle-0.2.3.tgz`，17 个文件、127,020 字节，SHA-256 `dae5dd37ed1ca4713855911f39b7e378af24c40b387b2536cc08c621dcaec650`；tarball 不提交到源码树，只作为 GitHub Release 资产发布。
- [x] 安全面：三条 `/dsh-occlusion-throttle/*` 路由显式 `auth: 'required'`，仅环回地址，仅查询窗口几何，不联网、不上传数据、不含安装脚本。

## 公开发布时已完成

1. 已把 0.2.3 兼容范围更新发布到公开 `main`，打 `v0.2.3` 标签，并创建 GitHub Release。旧 `v0.1.0` 与 `v0.2.2` 标签和 Release 保留不动。
2. 已用 `npm pack` 复验 0.2.3 tarball 清单与哈希，并作为 Release 资产提供；tarball 不提交到源码树。

## 尚未执行：npm 与市场（本轮明确不做市场提交）

1. 发布 npm（需要维护者自己的 npm 登录或 Automation token；本机当前没有 npm 凭据）。目前只有 GitHub/Release，npm registry 上没有本包。
2. 本阶段不提交市场。将来若提交，在 `awesome-dsh-plugin/awesome-dsh-plugin` 的 `data/plugins/` 新增 `codelearnerlu__dsh-occlusion-throttle.yml`，只改这一个文件并提 PR。参考条目（`install_profile` 需上游先支持桌面默认 profile；在该支持合并前省略这一行）：

   ```yaml
   url: https://github.com/codelearnerlu/dsh-occlusion-throttle
   name: codelearnerlu/dsh-occlusion-throttle
   category: ui
   description:
     en: Pauses DSH desktop animations (requestAnimationFrame, CSS animations and Web Animations) while its window is fully occluded by another window, and resumes when it is visible again. Windows desktop only.
     zh: Windows 桌面端被其他窗口完全遮挡时暂停 DSH 动画渲染（rAF、CSS 动画与 Web Animations），重新可见立即恢复；设置页提供启用开关、轮询间隔与最近事件。
   icon: https://raw.githubusercontent.com/codelearnerlu/dsh-occlusion-throttle/main/icon.png
   tarball: https://github.com/codelearnerlu/dsh-occlusion-throttle/releases/download/v0.2.3/dsh-occlusion-throttle.tgz
   install_profile: desktop
   ```

3. 新增仓库创建后需满 24 小时；本仓库早已创建，不涉及该门槛。PR 的 `PR check` 与 `Submission gate` 均绿后再等维护者合并。
4. 不要把本文件、个人绝对路径、凭据或本机日志带入发布物。

## 版本规则

- 当前处于 `0.x`：修 bug 升 patch；新增功能/行为调整升 minor。
- 每次发布同步 CHANGELOG、`package.json`、自检与 README 兼容性说明。
- 当前版本线：0.1.0 对应旧 DSH；0.2.0/0.2.1 面向 DSH 0.3；0.2.2 扩宽为 `>=0.3.0-rc.4 <0.5.0-0`；0.2.3 将兼容范围进一步放宽为 `>=0.2.3-alpha.1 <0.5.0-0`（运行逻辑不变）。
