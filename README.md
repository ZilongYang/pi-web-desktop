# Pi Web Desktop

给 [pi-web](https://github.com/agegr/pi-web) 套的 Tauri 2 桌面壳：**自带 Node 运行时 + 内置 pi-web 服务端**，双击即用，不装 Node、不开终端、不碰浏览器。

和命令行 `pi`、浏览器版 pi-web 共享同一份 `~/.pi/agent`（会话、模型、skills、信任设置）。

> 当前进度与待办见 [ROADMAP.md](ROADMAP.md)；文档入口见 [docs/README.md](docs/README.md)。

## 下载 / 安装（macOS）

从 [Releases](https://github.com/ZilongYang/pi-web-desktop/releases/latest) 下载 `Pi-Web-Desktop-aarch64.dmg`（或 `.zip`），拖进「应用程序」。

**首次打开需要放行**：本项目用 **ad-hoc 签名**（和 zWGestures 的做法一致），没有 Apple Developer ID 证书、也没做公证，所以 Gatekeeper 会拦一次。两种放行方式任选：

- 右键点 App → **打开** → 再点「打开」；
- 或终端里执行：`xattr -dr com.apple.quarantine "/Applications/Pi Web Desktop.app"`

为什么不用 Developer ID：申请、年费、公证流程都只为消掉这一次点击；ad-hoc 不需要任何证书，任何人 clone 下来都能复现出同样的包。取舍写在 `scripts/make-dist.sh` 头部。

## 它是怎么跑的

```
Pi Web Desktop.app
├─ Rust (Tauri 2)        原生窗口 / 菜单 / 生命周期 / 侧车守护
│    └─ 窗口直接导航 http://127.0.0.1:<port>
└─ Resources/pi-web/     侧车（npm 包 + 官方 Node 二进制）
     └─ node bin/pi-web.js --no-open -p <port> -H 127.0.0.1
          └─ next start（launcher 的子进程）
```

启动流程：splash 窗口 → 清理上次崩溃残留的侧车 → 若本机已有**同版本** pi-web 在跑就附着 → 否则选稳定端口起侧车 → `GET /` 探活 → 导航过去 → 每 10s 健康监控 → 退出时按进程组收尾（不留孤儿 `next-server`）。

为什么不 iframe、不自己起 `next start`、不 fork pi-web：见 `docs/PLAN-2026-11-01.md`。

## 开发

```bash
npm install                 # 只装 @tauri-apps/cli
npm run sidecar             # 装侧车：npm 包 + 官方 Node + 裁剪（约 400MB，首次要下载）
npm run smoke               # 侧车冒烟测试：起服务 → 探活 → 收尾 → 断言无残留
npm run smoke:app           # App 启动冒烟：真启动构建产物，断言不崩 + 窗口几何存取（发版前必跑）
npm run dev                 # tauri dev（侧车缺失时会先自动下载）
```

要求：macOS 12+ / Xcode Command Line Tools / Rust stable / Node 22（只为跑脚本，App 本身不依赖系统 Node）。

Rust 侧：

```bash
cd src-tauri
cargo test                  # 单元测试（探活、run record 解析、端口选择）
cargo build                 # 调试构建
../node_modules/.bin/tauri build   # 出 .app / .dmg
```

## 内置版本

| 壳版本 | 内置 pi-web | 内置 Node |
|---|---|---|
| 0.3.14 | 0.27.0 | 24.22.3 |
| 0.3.13 | 0.26.1 | 24.22.3 |
| 0.3.12 | 0.25.0 | 24.22.3 |
| 0.3.11 | 0.24.1 | 24.22.3 |
| 0.3.10 | 0.23.0 | 24.22.3 |
| 0.3.9 | 0.22.2 | 24.22.3 |
| 0.3.8 | 0.22.1 | 24.22.3 |
| 0.3.7 | 0.22.0 | 24.22.3 |
| 0.3.5 | 0.21.0 | 24.22.3 |
| 0.3.4 | 0.20.0 | 24.22.3 |
| 0.3.4-beta.3 | 0.20.0 | 24.22.3 |
| 0.3.4-beta.2 | 0.19.0 | 24.22.3 |
| 0.3.4-beta.1 | 0.18.0 | 24.22.3 |
| 0.3.3 | 0.15.0 | 22.23.4 |
| 0.3.2 | 0.15.0 | 22.23.4 |

发版流程与版本号规则见 [docs/RELEASE-PROCESS.md](docs/RELEASE-PROCESS.md)（默认只递增 patch：`0.3.1-beta.1` → `0.3.1` → `0.3.2-beta.1`）。

版本只在 `sidecar.json` 里改一处：改完 `npm run sidecar` 再重建即可。升级 pi-web 后**必须**跑一次 `npm run smoke`。

**Node 要跟安全版本走**：内置 Node 是 pi-web 服务端的运行时，它负责所有出站 HTTPS（模型 API、OAuth 登录、更新检查）。`sidecar.json` 里 pin 的版本低于上游安全修复时，pi 的 Plannotator 扩展会在界面顶部提示（例如 2026-10 的 eMudhra CA 事件要求 Node ≥ 22.23.4 / 24.22.1 / 26.12.1）。升级方式同样是改 `sidecar.json` 的 `nodeVersion` → `npm run sidecar` → `tauri build`。

## 配置

`~/Library/Application Support/com.zilong.piweb.desktop/config.json`：

> `update_channel`：`stable`（默认，正式版）或 `beta`（测试版）。菜单 `Pi Web → 更新通道` 可直接切换；切回正式版时如果当前版本更高，会提示降级重装。

```json
{
  "port": 30241,
  "attach_policy": "same-version",
  "proxy": null,
  "extra_env": {},
  "pi_coding_agent_dir": null,
  "zoom": 1.0,
  "update_channel": "stable",
  "window": { "x": 466, "y": 285, "width": 1470, "height": 1011 }
}
```

- `port`：默认 30241（刻意与 pi-web CLI 的 30141 错开，避免撞端口）。**要稳定**。WebView 的 localStorage 按 origin（含端口）隔离，换端口等于侧栏偏好/主题/语言/草稿全部重置。端口被占时会顺延 10 个并写回这里。
- `attach_policy`：`same-version`（默认，同版本就附着本机已有实例）/ `never`（永远起自己的）。
- `proxy`：GUI 启动拿不到你终端里的 `HTTPS_PROXY`。需要让 pi-web 的服务端请求走 Clash，就填 `"http://127.0.0.1:7890"`（会同时注入 `NO_PROXY=localhost,127.0.0.1`）。
- `pi_coding_agent_dir`：默认 `null`，即共享 `~/.pi/agent`。
- `zoom`：页面缩放（菜单「视图」维护）。
- `update_channel`：`stable`（默认）/ `beta`（菜单「更新通道」维护）。
- `window`：主窗口上次的位置与大小（物理像素，自动维护；拔掉外接屏后会自动居中）。

日志：`~/Library/Logs/com.zilong.piweb.desktop/sidecar.log`（菜单「打开日志目录」）。

## 已知差异 / 注意事项

- **没有 Service Worker**：macOS 的 WKWebView 不支持 SW（Tauri 无法开 App-Bound Domains），pi-web 的 `sw.js` 注册会失败，页面功能不受影响，只是没有离线缓存。
- **`PATH` 怎么来的**：从 Dock/Finder 启动的 app 只有 `/usr/bin:/bin:/usr/sbin:/sbin`，终端里的 `PATH`（nvm、pnpm、deno、go、x-cmd…）全是 `.zshrc` 自己加的。所以侧车启动时的 `PATH` 按这个顺序拼（统一去重保序）：
  1. 登录 shell 的 `PATH` 缓存（`~/Library/Application Support/com.zilong.piweb.desktop/login-path.txt`，7 天有效）；缓存里的死路径（nvm 换版本）**不会再挤掉兜底目录**——兜底目录始终追加；
  2. 常见目录兜底（nvm 各版本按 `~/.nvm/alias/default` 优先、volta/asdf/mise/fnm、pnpm、deno、go、conda、orbstack、x-cmd…），**无论有没有缓存都会并进来**；
  3. 进程继承来的 `PATH`；
  4. 最后才是包内 `runtime`（保证你机器上完全没有 node 时也能跑；正常情况用你自己的 node，和终端一致）。

  缓存**会自愈**：缓存里含已不存在的目录（nvm 换版本）或超过 24h → 后台重新跑一次 `zsh -lic 'printf %s "$PATH"'` 刷新缓存（GUI 里这条命令实测会卡 1s 上下，所以全程不阻塞启动）；没有缓存或超过 7 天 TTL → 先用兜底目录 + 后台探测。探测有 10 分钟节流，不会反复拉起 zsh；写缓存前会清洗掉登录 shell 自带的死目录（cryptexd、`/pkg/env/global/bin` 之类永远不存在的项），避免"每次启动都判陈旧"。

  实测结果：侧车里 `node`/`pnpm`/`mnemon`/`git`/`python3`/`go`/`deno` 的解析结果与终端**完全一致**。想换规则：`config.json` 里 `inherit_login_shell_path: false` 就只用兜底目录；菜单「Pi Web → 重新载入登录环境」可手动清缓存、重新探测并重启侧车（成功才覆盖缓存，失败弹窗）；删掉上面的缓存文件也会强制重新探测。
- **TCC 授权**：项目放在 `~/Documents`、`~/Desktop`、`~/Downloads` 时，首次访问会弹系统授权，允许后才会出现在文件树里。
- **`pi-web stop` 会停掉桌面版的服务**：因为共用同一套 run record；健康监控会弹窗，点「重启服务」即可。
- **导出会话 HTML**：0.3.2 起随 pi-web 0.15.0 已恢复正常；0.3.4 起 pi-web 0.16+ 换了实现（调内置 pi CLI 包的 `dist/core/export-html`，不再字符串替换 SDK 模板），原先的「导出补丁」`scripts/patch-pi-web-export.mjs` 已删除。
- **退出确认覆盖范围**：⌘Q / 菜单「退出」/ 托盘「退出」都会弹确认；但 Dock 右键「退出」和系统关机/注销
  走的是 AppKit terminate，目前**拦不住**（后续若需要可自己实现 `applicationShouldTerminate`）。
- **首次启动会重写 `Resources/pi-web/app/node_modules/@agegr/pi-web/.next/prerender-manifest.json`**（pi-web launcher 轮换 preview 密钥的安全设计）。之后 `codesign --deep --strict` 会因这一个数据文件报签名不符；签名校验请在本机首次运行**之前**做，或改用 Developer ID + 重新签名的发布流程。
- **附着模式**：连的是别人启动的 server，退出时不会杀它；桌面窗口与浏览器窗口的 localStorage 互不共享（WKWebView 的数据目录按 app 隔离）。

## 菜单

全中文，跟系统语言一致（Tauri 自带的 `Menu::default()` 只有英文、而且**没有 View 菜单**，所以这里自己拼）：

![菜单](docs/screenshot-menu-chinese.png)

| 菜单 | 内容 |
|---|---|
| Pi Web Desktop | 关于 / **检查应用更新…** / 服务 / 隐藏 / **退出（⌘Q，会先确认）** |
| 文件 | 关闭窗口（⌘W） |
| 编辑 | 撤销 ⌘Z / 重做 ⇧⌘Z / 剪切 ⌘X / 拷贝 ⌘C / 粘贴 ⌘V / 全选 ⌘A |
| **视图** | **放大 ⌘= / 缩小 ⌘- / 实际大小 ⌘0 / 进入全屏**；档位 50%–300%，会记住（写进 `config.json` 的 `zoom`） |
| 窗口 | 最小化 / 缩放窗口 |
| Pi Web | 重新加载页面 ⌘R / 重启服务 ⇧⌘R / 重新载入登录环境 / **检查应用更新…** / 更新通道（正式版 / 测试版） / 在浏览器中打开 / 复制服务地址 / 打开日志目录 / 开发者工具 ⌥⌘I |
| 帮助 | GitHub 仓库 |

页面缩放只影响显示，不影响终端面板里执行的命令。

**菜单栏托盘**：菜单栏常驻 π 图标（模板图，深浅色自适应），菜单包含
显示 / 隐藏主窗口 · 在浏览器中打开 · 检查应用更新… · 打开日志目录 · 退出（同样会确认）。
**点窗口关闭按钮 = 隐藏到菜单栏**（App 不退出、pi-web 后台任务继续跑）；点 Dock 图标可唤回窗口。

## 更新

**只有一层：应用自更新**（整个 `.app`：壳 + 内置 pi-web + pi SDK + Node 一起换）。

| 时机 | 没有新版 | 有新版 | 失败 |
|---|---|---|---|
| 启动后 20 秒（静默） | 只写日志，**不弹窗** | 弹一次下载确认（同一版本只提醒一次） | 只写日志 |
| 运行期每 6 小时（静默） | 只写日志 | 弹一次（同上） | 只写日志 |
| 菜单 / 托盘「检查应用更新…」 | 弹「已是最新」（含当前版本/通道/内置版本） | 弹「下载并安装 / 跳过」 | 弹失败原因 |

- 更新通道：**正式版**（`releases/latest`）/ **测试版 beta**（固定 `channel-beta` 清单）；切回正式版时若当前更高会提示降级重装。
- **pi-web 版本随 App 固定**（2026-11-04 取消 L3 热更新）：见 [PLAN-2026-11-04-drop-l3.md](docs/PLAN-2026-11-04-drop-l3.md)。
- pi 的扩展/插件/skills 不需要壳参与：pi-web 的插件面板自己就能装/升级。
- 测试用环境变量：`PIWEB_UPDATE_HEADLESS=1`（不弹窗、自动确认）、`PIWEB_PERIODIC_CHECK_SECS`（覆盖定期检查间隔）、`PIWEB_UPDATE_CHECK_ON_STARTUP=1`（启动 3s 后跑一次手动检查）。

## 签名与发布

| 场景 | 签名 | 说明 |
|---|---|---|
| 日常构建（自己用） | 本机自签名证书 | `npm run signing-cert` 建一把固定证书（独立钥匙串），然后 `APPLE_SIGNING_IDENTITY="Pi Web Desktop Local Signing" npm run build`。好处是 App 身份稳定，TCC/授权在重建之间不会被重置 |
| 发布产物（`dist/`） | **ad-hoc**（`codesign -s -`） | 对下载者来说两者等价（都过不了 Gatekeeper 的 Developer ID 要求），ad-hoc 不依赖任何证书，构建可复现 |
| 自动更新包 | Tauri updater 密钥（minisign） | 与 Apple 签名无关；私钥只存在 GitHub Secrets，公钥在 `tauri.conf.json` |

updater 密钥（minisign）与 Apple 签名无关：

```bash
# 一次性生成（私钥不进 git）
./node_modules/.bin/tauri signer generate -w .secrets/updater.key -p "<password>"
# 公钥写进 src-tauri/tauri.conf.json → plugins.updater.pubkey
# 私钥与密码加到 GitHub Secrets：TAURI_SIGNING_PRIVATE_KEY / TAURI_SIGNING_PRIVATE_KEY_PASSWORD
```

发布：改 `src-tauri/tauri.conf.json` 与 `package.json`/`Cargo.toml` 的版本 → 提交 → `git tag v<ver> && git push origin v<ver>`，CI（`.github/workflows/release.yml`）会构建并发布 Release（dmg / zip / updater 包 + `latest.json` / SHA256SUMS）。

本地想先验证打包：`npm run dist`（在普通终端里跑，`diskutil` 需要挂载卷）。

## 构建环境的坑（已内置规避）

- **macOS 26/27 + Rust < 1.99**：cargo 的 release 默认 strip 会作用到 proc-macro，strip 后的 dylib 被新 dyld 拒绝（`mis-aligned LINKEDIT string pool`，表现为 `can't find crate for xxx_derive`）。`src-tauri/Cargo.toml` 已加 `[profile.release.build-override] strip = false` 规避；升到 Rust ≥ 1.99 后可删。
- 侧车 400MB，`tauri build` 打包时会把 `sidecar/` 复制进 `Contents/Resources/pi-web/`，`.app` 体积在 400MB 量级，dmg 压缩后更小。

## 平台

| | macOS | Windows | Linux |
|---|---|---|---|
| 状态 | v1 主线，已跑通 | 代码路径已就绪，需在 Windows 上跑一次 `npm run sidecar && npm run build` | 代码路径已就绪，未验证 |
| 侧车 | `darwin-arm64/x64` | `win32-x64/arm64`（`taskkill /T /F` 收尾、`CREATE_NO_WINDOW`） | `linux-x64/arm64` |
| 产物 | `.app` + `.dmg` | NSIS | deb/AppImage（待配） |

## 目录

```
sidecar.json           # 唯一版本源（pi-web / node）
scripts/               # fetch-sidecar（装+裁剪+manifest）、prune、smoke
ui/index.html          # 本地 splash 页（唯一能用 Tauri IPC 的页面）
src-tauri/src/         # main（状态机/窗口/菜单）、sidecar、tray（托盘）、quit_guard（退出确认）、
                       # window_state（窗口几何）、update（L2+通道）、probe、discovery、logging
docs/PLAN-2026-11-01.md# 方案原文（批准版）+ 事后补记
```

## 文档

总入口：[docs/README.md](docs/README.md)（每份文档的作用与更新规则）

- **路线图 / Backlog**：[ROADMAP.md](ROADMAP.md) —— 现在做到哪、接下来做什么（新需求先记这里）
- 发版流程与版本号规则：[RELEASE-PROCESS.md](docs/RELEASE-PROCESS.md)
- 方案记录：初版壳 [PLAN-2026-11-01](docs/PLAN-2026-11-01.md)、更新机制 [PLAN-2026-11-02-L2L3](docs/PLAN-2026-11-02-L2L3.md)、
  通道 [PLAN-2026-11-03-channels](docs/PLAN-2026-11-03-channels.md)、
  侧车清单 [PLAN-2026-11-03-sidecar-manifest](docs/PLAN-2026-11-03-sidecar-manifest.md)、
  托盘 [PLAN-2026-11-03-tray](docs/PLAN-2026-11-03-tray.md)、**取消 L3** [PLAN-2026-11-04-drop-l3](docs/PLAN-2026-11-04-drop-l3.md)、
  PATH 缓存自愈 [PLAN-2026-11-05-path-selfheal](docs/PLAN-2026-11-05-path-selfheal.md)
- 验收与回归：[QA-2026-11-01.md](docs/QA-2026-11-01.md)
- BUG 留档：[BUG-2026-11-05 登录 PATH 缓存](docs/BUG-2026-11-05-login-path-cache.md)、
  [BUG-2026-11-08 问卷 RPC 单向走查](docs/BUG-2026-11-08-ask-user-question-rpc-oneway.md)
  （本地补丁已于 2026-12-05 **退役**：pi-web 0.21.0 起上游自己声明 `mode="tui"`，补丁脚本已删、本机插件还原 npm 原版；
  剩下 `scripts/verify-ask-user-question.mjs`（上游行为回归验证）与 `scripts/check-extension-host-compat.mjs`（同类插件审计））
- 发版清单：[RELEASE-CHECKLIST-0.2.0.md](docs/RELEASE-CHECKLIST-0.2.0.md)

## License

MIT，见 [LICENSE](LICENSE)。
