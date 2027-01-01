# 发版清单 —— 0.2.0 / 0.2.1（2026-11-02）

> 按「每次发版/执行另存打勾清单」的规矩存档。0.2.0 是首个开源版；0.2.1 是签名修复 + L2 链路验证版。

## 0.2.0（首个开源版本）

- [x] 仓库开源：`ZilongYang/pi-web-desktop`（public，master）
- [x] 签名方式仿 zWGestures：发布产物 ad-hoc；本机日常构建用固定自签证书（`scripts/create-signing-cert.sh`）
- [x] `scripts/make-dist.sh`：ad-hoc 断言、`diskutil`/`hdiutil` 自动回退出 dmg、安全断言、L3 侧车包与清单、SHA256SUMS
- [x] L1 检测（npm registry，24h 静默 + 菜单手动）
- [x] L2 应用自更新（tauri-plugin-updater，minisign 公钥进 conf，私钥进 GitHub Secrets）
- [x] L3 pi-web 热更新（GitHub Release 清单 → SHA256 → 解压 → 原子切换 → 双条件探活 → 失败回滚）
- [x] 内置 pi-web 0.13.0 → **0.14.1**；pi SDK 1.4.0；Node 22.23.4
- [x] Release 资产：dmg / zip（版本化 + 固定名）/ updater 包 + sig / latest.json / 侧车包 + 清单 / SHA256SUMS
- [x] `.github/workflows/ci.yml`（master：sidecar + smoke + cargo test）—— 首次跑**绿**
- [x] `.github/workflows/release.yml`（tag `v*`：构建 + 发布）
- [ ] release.yml 首次全绿（首跑挂在 dmg 的 `diskutil --volumeName`，已改成自动回退 hdiutil，待 v0.2.1 那轮确认）
- [ ] Developer ID + 公证（未做；用户选择 ad-hoc，首次打开需右键放行）

## 0.2.1（签名修复 + L2 验证）

- [x] 修「下载后已损坏，无法打开」：Tauri 在无签名身份时只做 linker 签名，资源封印缺失；改为构建时 `APPLE_SIGNING_IDENTITY="-"` 整包 ad-hoc 签名
- [x] `make-dist.sh` 增加 `codesign --verify --deep --strict` 硬断言（防止再发出坏包）
- [x] 重新构建并覆盖 v0.2.0 资产；线上 dmg sha256 与本地一致；挂载验收 `valid on disk` + `satisfies its Designated Requirement`
- [x] **L2 端到端实测**：已安装的 0.2.0 检测到 0.2.1 → 下载 → 安装 → 重启，`/Applications` 版本变为 0.2.1，重启后 `应用已是最新`
- [x] 远端 tag `v0.2.1` 与 Release 对齐，触发 release workflow 复验
- [ ] Windows 侧（NSIS + `taskkill /T /F` 路径）未验证 —— 见 README「平台」

## 0.2.3（更新体验重做）

用户实测反馈："点下载并安装没有进度、App 突然关闭再启动，整个流程很差。"

- [x] 新增进度窗口 `ui/update.html`：标题栏「Pi Web Desktop 更新」+「正在下载 Pi Web Desktop vX」+ 进度条 + 已下载/总大小 + 百分比
- [x] 修进度 bug：updater 回调第一个参数是**本次 chunk 长度**而不是累计值（`on_chunk(chunk.len(), content_length)`），之前进度一直 0MB；改为累加
- [x] 安装完成不再直接 `app.restart()`：弹「新版本已就绪，重启后生效」[立即重启 / 稍后]；选稍后则下次启动生效
- [x] 进度窗 `always_on_top`，capabilities 增加 `update-progress` 窗口
- [x] 实拍验证：本地假 Release（限速 12MB/s）→ 进度窗实时显示 40/60/80/100MB 与百分比（截图 docs/screenshot-update-progress.png）
- 注意：0.2.2 → 0.2.3 这次升级仍走旧体验（进度窗代码在 0.2.3 里），从 0.2.3 起生效

## 0.2.4（验证更新流程，已通过）

- [x] 发布 0.2.4（与 0.2.3 功能相同，只改版本号），线上 `latest.json` = 0.2.4
- [x] **用户在真机 0.2.3 上完整验证通过**：菜单「检查更新…」→ 提示 v0.2.4 →「下载并安装」→ 进度窗实时 20/40/60/80/100/120MB → 「安装完成，等待用户确认重启」→ 点「立即重启」→ 启动 0.2.4
- [x] 日志证据：`开始下载应用更新 v0.2.4` / `下载中 …/120MB` / `安装完成，等待用户确认重启` / `用户选择立即重启` / `启动 Pi Web Desktop 0.2.4`
- [x] 升级后无残留：无 overlay（仍用包内 pi-web 0.14.1）、无 staging、无孤儿 node 进程

结论：L2（应用自更新）在真机上闭环验证完成。

## 0.2.5（菜单中文化 + 视图/缩放）

- [x] 自建完整菜单替代 `Menu::default()`：全中文（Pi Web Desktop / 文件 / 编辑 / **视图** / 窗口 / Pi Web / 帮助）
- [x] 新增「视图」：放大 ⌘=、缩小 ⌘-、实际大小 ⌘0、进入全屏；档位 50%–300%，写入 `config.zoom`，重启保持
- [x] 实拍验证：菜单栏中文化（`docs/screenshot-menu-chinese.png`）；`zoom=1.0` 与 `zoom=2.0` 同区域截图对比，页面确实放大
- [x] 顺带修：「复制服务地址」从"只写日志"改成真正 pbcopy；帮助菜单加 GitHub 仓库入口
- [x] 发布 v0.2.5（线上 latest.json 已更新）

## 0.2.6（F1 + F2，内置 pi-web 0.14.2）

- [x] **F1**：`silent_app_check` / `silent_check` 去掉 24h 节流 → 每次启动都检查；新增「同一版本只提醒一次」（`update-state.json` 记 `notified_*_version`）
- [x] **F2**：App 菜单「关于 Pi Web Desktop」下面新增「检查更新…」，与 Pi Web 菜单入口共用 `manual_check_all`
- [x] pi-web 有新版时的文案改为指向「菜单 → 检查更新…」热更新
- [x] 内置 pi-web 0.14.1 → **0.14.2**（pi SDK 1.5.0）；`npm run smoke` 通过
- [x] 实测：连续两次冷启动，两次都执行检查（日志有 `应用已是最新` 与 pi-web 检查结果）
- [x] 发布 v0.2.6（含 L3 侧车包 0.14.2 + `piweb-sidecar.json`）

## 0.2.6（已撤回）

- 内容：F1 + F2 + 内置 pi-web 升到 0.14.2
- **撤回原因**：把 0.14.2 打进包，等于把用户想验证的 L3 场景（0.14.1 → 0.14.2 热更新）消耗掉。Release 与 tag 已删除。
- 处置：`releases/latest` 回到 v0.2.5；把 **0.14.2 的侧车包与清单挂到 v0.2.5 release**，这样 0.2.5 用户点「检查更新…」时：应用已是最新 → 继续检查 pi-web → 可热更新到 0.14.2（真机验证 L3）。
- 代码状态：F1/F2 的改动保留在 master，随 0.2.7 发布。

## 0.2.7（L3 进度窗 + 独立入口 + F1/F2）

- [x] 抽出 `src-tauri/src/progress.rs`：L2/L3 共用进度窗口（`ui/update.html`）
- [x] **L3 下载有进度**：curl 子进程 + 轮询文件大小，实时 MB/百分比；安装/成功/失败/回滚都有状态文案（实拍：`docs/screenshot-l3-progress.png`）
- [x] 新增菜单「Pi Web → 更新 pi-web…」直达热更新；「检查更新…」在跳过应用更新后继续检查 pi-web
- [x] F1：每次启动都检查（同版本只提醒一次）；F2：App 菜单「关于」下方也有「检查更新…」
- [x] 内置 pi-web 0.14.2 / pi SDK 1.5.0
- [x] 发布 v0.2.7

## 0.2.8（修复「完整历史」崩溃）

- [x] 崩溃报告定位：`WebKit::UIDelegate::UIClient::createNewPage` → NSException → SIGABRT（主线程）
- [x] 根因：新窗口没沿用发起方 webview 的 configuration（Tauri 文档对 macOS 的硬性要求）
- [x] 修复：`new_window_for()` 加 `window_features(features)`，`on_new_window` 透传
- [x] 发布 v0.2.8；待用户复验「完整历史」与「新标签页打开会话」

## 0.2.9（B2 导出修复 + F18 + F15 + F17）—— ⚠️ 已撤回（启动崩溃）

- [x] **B2 走方案 B**：新增 `scripts/patch-pi-web-export.mjs`，把导出路由里的 `if(1!==g)throw …` 改成 `if(g>1)throw …`（0 匹配即跳过 —— SDK 1.5.0 模板已是迭代实现）；幂等 + `--check` + 锚点对不上就报错退出
- [x] 接进 `scripts/fetch-sidecar.mjs`（安装后 + 跳过前校验两处，受 `--no-patch` 控制）→ CI 的 `npm run sidecar` 也会带上
- [x] **F18**：`scripts/smoke.mjs` 写最小 fixture 会话，断言 `/api/sessions` 能看到它 + `export?inline=1` 返回 200 `text/html`
- [x] **F15**：`menu.rs` 的 AboutMetadata 加 credits →「内置 pi-web 0.14.2 · pi SDK 1.5.0 · Node 22.23.4」（3 个单元测试）
- [x] **F17**：菜单「检查更新…」→「检查应用更新…」；应用更新弹窗说明"这一步只处理应用本身"；pi-web 结果弹窗标题改「检查 pi-web 更新」
- [x] 本地验证：patch 前 smoke 红（`HTTP 500 … sortChildren expected 1 match, found 0`）→ patch 后绿（导出 278.9 KB）；`cargo test` 12 项通过；`tauri build --bundles app` 成功
- [x] 打包产物复验：在 `.app/Contents/Resources/pi-web` 上直接起侧车，导出接口 200 + `text/html`（285.5 KB）
- [x] `make-dist.sh` 校验链全绿：签名 adhoc / 资源封印 `--verify --deep --strict` / arm64 / 版本 0.2.9 / 无调试 entitlement / 无构建者路径泄漏 / 侧车可执行位；zip 生成成功
- [x] 产物二进制里核对 F15/F17 文案已编入（`内置 pi-web`、`检查应用更新` 等 UTF-8 字节）
- [ ] 本地 dmg 未生成：受限沙箱里 `hdiutil` 挂载失败（OSStatus error 1），dmg 由 CI（macos-14）生成；非沙箱终端可跑 `npm run dist` 复验
- [x] 发布 v0.2.9：`git tag v0.2.9` + push → ci 绿（含新的导出断言）、release 绿（构建 + dmg + updater 包 + Release 资产齐全）
- [x] 发布侧核验：`latest.json` 版本 0.2.9 + minisign 签名；`SHA256SUMS` 四件套齐全；`piweb-sidecar.json` 指向 0.14.2 侧车包（同版本，L3 不会误弹）
- [ ] 用户真机复验：关于面板能看到三个内置版本号；菜单文案为「检查应用更新…」；pi-web 里点「导出」得到 HTML 而不是 JSON 错误
- [x] **撤回原因**：用户升级后**双击启动即崩**（无窗口）。终端复现：
  `panicked at tauri-2.12.5/src/lib.rs:761: state() called before manage() for tauri_utils::Env`
  —— F15 在 `.menu(|app| ...)` 回调里读内置版本 → `app.path()`，而该回调早于 setup，path state 未初始化。见 ROADMAP B3。
- [x] 处置：v0.2.9 的 Release/tag 已按 0.2.6 先例撤回（`gh release delete --cleanup-tag`，本地/远端 tag 都已删）；修复随 0.2.10 发布

## 0.2.10（修 0.2.9 启动崩溃 + F19 窗口记忆 + 启动冒烟）

- [x] **B3 修复**：删掉 `Builder::menu(|app| …)`，改在 `setup()` 里 `app.set_menu(menu::build(&handle)?)`（并注释写明原因）
- [x] **F19**：`config.json` 新增 `window {x,y,width,height}`（物理像素）；`window_state.rs` 在移动/缩放（800ms 节流）与关窗/退出时保存，启动时 show 前恢复；拔屏/换屏后不在任何显示器内 → 居中；最大化/全屏不覆盖普通态
- [x] **新增 App 启动冒烟** `scripts/smoke-app.mjs`（`npm run smoke:app`）：临时 `PIWEB_CONFIG_DIR` 隔离 + `PIWEB_WINDOW_PROBE=1` 探针，断言「退出码 0 / 无 panic / 有启动行 / 几何能落盘 / 预置几何能恢复」；**已接进 `release.yml`**（构建后、打包前）
- [x] 本地真机验证：`npm run smoke:app` 通过（几何落盘 2560×1720 @ (1024,466) → 物理像素；预置 1000×680 @ (120,140) 恢复成功）
- [x] `cargo test` 12 项通过；`tauri build --bundles app`（`APPLE_SIGNING_IDENTITY=-`）成功
- [x] 发布 v0.2.10：release 流水线绿 —— 其中**「启动冒烟（App 真的能起来）」步骤真跑并通过**（新增的防线生效）
- [x] 撤回 v0.2.9（Release + tag 全删）；`latest.json` 已指向 0.2.10（minisign 签名正常）
- [x] 安装恢复：0.2.10 覆盖安装到 `/Applications`，`codesign --verify --deep --strict` 通过（`valid on disk` / `satisfies its Designated Requirement`），启动正常（`启动 Pi Web Desktop 0.2.10` + `服务就绪用时 1168ms`）
- [ ] 用户真机复验：启动正常；拖动/缩放窗口后重启回到原位；关于面板三个内置版本号；菜单「检查应用更新…」；pi-web「导出」得到 HTML

## 0.2.11（修 F20 输入框横向滚动条）

- [x] 真机定位：注入诊断脚本，确认只有输入框 `<textarea>` 横向溢出（`sw=817 cw=545`），并用对照组排除窗口尺寸因素（100% 正常 / 150% 复现）
- [x] 修复：`main.rs` 增加 `PIWEB_CSS_FIX` 初始化脚本（`.chat-input-textarea{overflow-x:hidden!important}`），主窗口与新开窗口都挂，随每次导航生效
- [x] 真机验证：缩放 110% 与 150% 截图对照，滚动条消失、占位文字完整（`docs/screenshot-composer-scrollbar-{before,after}.png`）
- [x] `cargo test` 12 项通过；`npm run smoke:app`、`npm run smoke` 均通过；安装包签名封印有效（`valid on disk` / `satisfies its Designated Requirement`）
- [x] 0.2.11 已安装到 `/Applications`，缩放已还原为你原来的 110%
- [ ] 发布 v0.2.11（等确认）

## 0.3.0-beta.1（更新通道：正式版 / 测试版）

- [x] 方案存档：`docs/PLAN-2026-11-03-channels.md`（四项决策：只有 stable+beta；允许降级重装；pi-web 不分通道；先发 0.2.11）
- [x] 配置：`config.json` 新增 `update_channel`（默认 `stable`）
- [x] 菜单：`Pi Web → 更新通道` 两个勾选项（正式版 / 测试版 beta）
- [x] 运行时按通道选 endpoint（`UpdaterBuilder::endpoints`）；降级用 `version_comparator` 绕过「只升不降」
- [x] `compare_versions` 改用 semver（预发布顺序：0.3.0-beta.2 < 0.3.0 < 0.3.1）
- [x] CI：版本号带 `-` → 发成 pre-release + 更新固定 `channel-beta` Release 的 `latest.json`
- [x] 单测：通道归一化 / beta endpoint / 降级识别（15 项全过）
- [x] 通道探针 `PIWEB_CHANNEL_PROBE=beta|stable`（只查不装，写日志后退出）用于真机验证端点选择
- [x] 发布 v0.3.0-beta.1（pre-release）+ 固定 `channel-beta` 清单（CI 自动）
- [x] 真机验证：beta 清单可读（探针 `已是最新`）；正式版清单未被 beta 抢走（仍是 0.2.11）；跨通道降级识别正确（探针 `发现 v0.2.11（当前 v0.3.0-beta.1）-> 降级`）
- [x] 真机验证升级链路：v0.3.0-beta.2（pre-release）→ `channel-beta` 清单更新为 beta.2 → 通道=beta 时检出 `v0.3.0-beta.2（当前 beta.1）-> 升级`
- [ ] 用户在界面上点一次「切换到测试版」验证弹窗/下载/安装/重启（当前装的是 0.3.0-beta.1，切过去会提示 beta.2）
- [ ] beta 稳定几天后发 v0.3.0 正式版

## 0.3.0（更新通道转正）

- [x] 由 `0.3.0-beta.2` 转正：版本号去掉 `-beta.2`（四处：package.json / package-lock.json / Cargo.toml / tauri.conf.json）
- [x] 发版前三件套：`cargo test` 15 项通过、`npm run smoke` 通过、`npm run smoke:app` 通过（启动行 0.3.0 / 窗口几何存取）
- [x] 构建 + ad-hoc 整包签名校验：`valid on disk` / `satisfies its Designated Requirement`
- [x] 发布 v0.3.0：CI 绿（ci 1m12s / release 8m59s）；Release 为 **Latest**（非预发布）
- [x] 发布后核验：`releases/latest` = **v0.3.0**；`latest.json` version=0.3.0；`channel-beta` 仍指向 0.3.0-beta.2（符合设计）；本机安装 0.3.0、通道=正式版，启动日志 `应用已是最新`

## 0.3.1-beta.1（F16 托盘 + F14 侧车清单独立）

- [x] 方案存档：`docs/PLAN-2026-11-03-tray.md`、`docs/PLAN-2026-11-03-sidecar-manifest.md`
- [x] **F16**：tauri 特性加 `tray-icon`/`image-png`；新增 `src-tauri/src/tray.rs`（π 模板图标、托盘菜单复用主菜单动作）；主窗口 `CloseRequested` → `prevent_close()` + `hide()`；`RunEvent::Reopen` → 唤回窗口；`PIWEB_TRAY_PROBE` 探针
- [x] **F14**：`hotupdate.rs` 默认清单地址改为 `releases/download/piweb-sidecar/piweb-sidecar.json`；`make-dist.sh` 包 URL 同步；`release.yml` 新增「发布侧车清单到固定 Release `piweb-sidecar`（pre-release）」；应用 Release 仍保留一份清单兼容 ≤0.3.0
- [x] F14 端到端演练（本地假 0.14.3 侧车包 + 本地 HTTP 清单 + `PIWEB_SIDECAR_MANIFEST_URL`）：清单读取 → 下载 79MB → SHA256 → 切换（备份 .prev）→ 侧车重启 → 删备份 → 提示已更新；演练后删 overlay 恢复内置 0.14.2
- [x] F16 关窗探针：`[window] 关闭按钮：已隐藏到菜单栏` + `[tray-probe] close() 之后 visible=false`，进程仍存活
- [x] 菜单栏图标真机截图：`docs/screenshot-tray-icon.png`
- [x] 发版前三件套：`cargo test` / `npm run smoke` / `npm run smoke:app`
- [x] 发布 v0.3.1-beta.1（Pre-release，ci 2m32s / release 8m49s 双绿）
- [ ] 真机手动确认：点关闭 → 窗口隐藏 App 不退出；托盘「显示/隐藏主窗口」「退出」；Dock 图标唤回
- [x] 发布后确认：固定 Release `piweb-sidecar` 存在（Pre-release），含侧车包 + 清单，清单 URL 为 `releases/download/piweb-sidecar/...`；默认地址真机验证通过

## 0.3.1-beta.2（修托盘菜单双触发）

- [x] 现象：0.3.1-beta.1 上点「检查应用更新…」/「更新 pi-web…」会弹两个窗（日志同毫秒两条）
- [x] 根因：托盘菜单也注册了 `TrayIconBuilder::on_menu_event`，而托盘菜单点击同时会走到 App 的全局菜单监听（`Builder::on_menu_event`）→ 同一个动作执行两遍
- [x] 修复：`tray.rs` 不再注册托盘级监听；托盘专有 id（`tray_toggle` / `tray_quit`）统一在 `menu::on_event` 处理
- [x] 真机复验：点击后日志只剩一条「手动检查更新」
- [x] **F22 退出确认**（同一版）：任何退出（⌘Q / 菜单 / 托盘）都先弹确认框；有会话在跑时提示「会中断 N 个会话」；
      取消则继续运行。`cargo test` 覆盖 `runningSessionIds` 解析；更新后自动重启（RESTART_EXIT_CODE）直接放行
- [x] 发布 v0.3.1-beta.2（Pre-release，ci 绿 / release 绿；`channel-beta` 清单 → 0.3.1-beta.2；正式版通道仍 0.3.0）
- [x] 期间修了一个测试本身的坑：smoke-app 的副本 App 放在 temp 里会被 macOS 拒绝访问自身资源
      （`sandbox_extension_issue_file_to_process`），导致「假通过」且失败弹窗跳到屏幕上。
      已改为复制到 `~/Applications/Pi-Web-Desktop-Smoke.app`，并**新增断言：侧车真的在监听端口（HTTP 可连）**
- [x] 用户本机验收通过（托盘/关窗隐藏/⌘Q 确认/退出确认/检查更新单弹窗）

## 0.3.1（正式版：托盘 / 侧车清单独立 / 退出确认）

- [x] 由 `0.3.1-beta.2` 转正（代码不变，仅去掉预发布后缀；四处版本号）
- [x] 发版前三件套：`cargo test` 17 项、`npm run smoke`、`npm run smoke:app`（这次冒烟真验证了侧车端口可连）
- [x] 构建 + ad-hoc 整包签名校验通过；本机安装 0.3.1 并运行（`GET / → 200`）
- [x] 发布 v0.3.1：ci + release 双绿；Release = **Latest**；`latest.json` → 0.3.1；`channel-beta` 仍 0.3.1-beta.2
- [x] 发布后核验：线上 `releases/latest/download/latest.json` = 0.3.1

## 0.3.2-beta.1（取消 L3 + pi-web 0.15.0 + 定期检查）

- [x] 方案存档：`docs/PLAN-2026-11-04-drop-l3.md`（决策：pi-web 随壳固定，取消 L3）
- [x] 删除 `hotupdate.rs`；`sidecar::resolve` 去掉 overlay；启动时清理历史 overlay（`sidecar::cleanup_overlay`）
- [x] 删除 L1 npm 上游检查、菜单/托盘「更新 pi-web…」、CI 侧车清单发布步骤、make-dist 侧车包产物
- [x] pi-web 升到 **0.15.0**（SDK 仍 1.5.0 / Node 22.23.4）：折叠补丁已应用；**导出补丁判定"上游已不再使用字符串补丁"，自动跳过**（等于上游修好了 B2）
- [x] `npm run smoke` 通过（导出 HTML 278.9 KB）
- [x] 新增运行期定期检查：启动查一次 + 每 6 小时查（`PIWEB_PERIODIC_CHECK_SECS` 可覆盖）
- [x] `cargo test` / `npm run smoke:app`；本机验收通过（导出、折叠、托盘、⌘Q 确认、定期检查日志、手动检查反馈）
- [x] 发布 v0.3.2-beta.1（Pre-release；`channel-beta` → 0.3.2-beta.1；正式版通道仍 0.3.1）

## 0.3.2（正式版：取消 L3 / pi-web 0.15.0 / 定期检查）

- [x] 由 `0.3.2-beta.1` 转正（仅版本号变化）；`cargo test` 14 项、`smoke`、`smoke:app` 全过
- [x] 本机安装 0.3.2 并运行（`GET / → 200`），签名封印有效
- [x] 发布 v0.3.2：ci + release 双绿；Release = **Latest**；`latest.json` → 0.3.2；beta 通道仍 0.3.2-beta.1
- [x] 发布资产核对：dmg / zip / updater 包 + sig / latest.json / SHA256SUMS（**不再有侧车包**）

## 0.3.3-beta.1（B4 PATH 缓存自愈）

- [x] 方案存档：[PLAN-2026-11-05-path-selfheal.md](PLAN-2026-11-05-path-selfheal.md)（批准原文 + 事后补记）
- [x] 代码：`sidecar.rs` P0a 并集 / P0b 陈旧自愈 / P1 探测加固（5s、并发读 stdout、同线程最多 2 次尝试）/ 可观测性（缓存年龄、失效条目、mnemon 三态）/ 写前清洗 `normalize_login_path()` / 10 分钟探测节流 / P3 清理；二轮评审加固：`cached_dir_state()`（NotFound vs stat 失败）、空清洗拒绝覆盖缓存、stdout 字节攒 + lossy 解码；`menu.rs` 新增「重新载入登录环境」（成功才覆盖、8s、后台线程、防重入、失败弹窗）；`update.rs` `headless()` 改 `pub(crate)`
- [x] `cargo test` **28 项全过**（path/缓存相关 14 项）
- [x] `npm run smoke` 通过（导出 HTML 278.9 KB）
- [x] `npm run smoke:app`：**首轮构建通过**（启动行 / 窗口几何 / 侧车端口可连 / 恢复几何）；**最终构建未重跑**——脚本检测到端口 30241 已有用户正在用的实例在跑会直接拒绝执行（不关用户 App 就跑不了），启动路径未变、隔离实例启动/侧车验证已覆盖
- [x] 构建 0.3.3-beta.1：`src-tauri/target/release/bundle/macos/Pi Web Desktop.app`，ad-hoc 签名，`codesign --verify --deep --strict` 通过
- [x] 隔离实例真机验收：`~/Applications/PiWebPathTest.app`（配置/日志/agent 隔离）；陈旧缓存首启即并集 + 后台重探测，二次启动不再跑 zsh（证据见 QA 2026-11-05）
- [x] 安装到本机：14:37 用户退出 App 后替换 `/Applications`（0.3.3-beta.1 / adhoc 签名校验通过 / 启动 1.69s 就绪）；真实缓存首次自愈 43→37 条、失效清零
- [x] 子龙本机验收：**通过**。菜单「Pi Web → 重新载入登录环境」手点成功（探测 432ms → 清洗 → 重启侧车 Ready 130ms）；14:45 重启后缓存不再重探测；临时 shim 已删除
- [x] git tag `v0.3.3-beta.1`（commit `77d26ef`）
- [x] 发布后核对：ci `41983433996` + release `41983433908` 双绿；Release = Pre-release（8 资产）；`channel-beta` latest.json → 0.3.3-beta.1；稳定通道 Latest 仍 v0.3.2

## 0.3.3（B4 PATH 缓存自愈转正）

- [x] beta 验证期：`0.3.3-beta.1` 在真实日常使用约 1.5 天（无 PATH 相关异常；重启不再重复探测）
- [x] 版本号五处一致 `0.3.3`；代码与 beta.1 完全一致（只改版本）
- [x] `cargo test` 28 项 / `npm run smoke` / `smoke-app`（期望版本 0.3.3）全过
- [x] 构建 0.3.3 + 本机安装（先经子龙同意退出 App）；adhoc 签名校验通过；启动即并集 PATH、缓存 1.5 天后台刷新
- [x] 子龙本机验收 **通过**
- [x] 修复 CI runner：`macos-14` 镜像已下线（job 直接 cancelled）→ 两个 workflow 改 `macos-latest`（commit `09755e6`），ci 绿
- [x] `v0.3.3` 重打到 `09755e6`（首个 tag 的 ci/release 全 cancelled 且无 Release，重打安全）；release `42266275688` 绿
- [x] 发布后核对：Release = **Latest**、8 资产齐全；`releases/latest/download/latest.json` → 0.3.3；`channel-beta` 仍 0.3.3-beta.1

## 0.3.4-beta.1（内置 pi-web 0.18.0 / SDK 1.6.0 / Node 24.22.3）

方案：[PLAN-2026-11-25](PLAN-2026-11-25.md)（0.15.0 → 0.18.0 三跳合并升级）。

- [x] `sidecar.json`：`piWebVersion 0.18.0` / `nodeVersion 24.22.3`（原定 22.23.5，因 context-mode hook 要求 Node ≥ 24.15.0 而改，见下方补充）
- [x] 删 `scripts/patch-pi-web-export.mjs` + `fetch-sidecar.mjs` 里 `applyExportPatch`（0.16 起上游改用内置 pi CLI 导出）；`patch-pi-web-tui-mode.mjs` 删未用的 `TARGET_VERSION`
- [x] 版本号四处一致 `0.3.4-beta.1`（package.json / package-lock.json / Cargo.toml / tauri.conf.json）；`menu.rs` 测试夹具改为 0.18.0 / 1.6.0 / 24.22.3
- [x] `rm -rf sidecar && npm run sidecar` 干净重装 → manifest `0.18.0 / 1.6.0 / v24.22.3`；侧车 424MB / 19855 文件；折叠补丁 8 个引用
- [x] 修 `smoke-app.mjs`：两个临时配置写 `attach_policy: "never"`（否则会附着到本机同版本 pi-web，自己不起服务 → 端口检查误报）
- [x] `npm run smoke` 通过（GET 200、sessions、export 279.0 KB、run record 清理、端口释放）
- [x] `cargo test` 28 项全过
- [x] `tauri build --bundles app`（adhoc 签名）+ `npm run smoke:app` 通过（期望版本 0.3.4-beta.1、窗口几何、侧车端口、恢复几何）
- [x] 本机安装：隔离实例 `/Applications/Pi Web Desktop 0.3.4-beta.1.app`（端口 30341、独立配置目录、`attach_policy: never`），不动正在用的 0.3.3
- [x] 子龙本机验收 **通过**（2026-11-25 晚；含 `bash`/`ctx_execute`（context-mode）恢复、导出、折叠、侧聊/Agents 条、终端、问卷插件）
- [x] 提交 `05a48d3` + push master（`0f17c97..05a48d3`）
- [x] tag `v0.3.4-beta.1` 并推送 → ci `45642761892` / release `45642769192` 双双成功
- [x] Release `v0.3.4-beta.1` = Pre-release，8 资产齐全；`channel-beta` 清单 → 0.3.4-beta.1（0.3.3 正式通道不变）
- [ ] 稳定期后出 `0.3.4` 正式版（只改版本号，代码与 beta.1 一致）

## 0.3.4-beta.2（内置 pi-web 0.19.0 / SDK 1.6.1 / Node 24.22.3）

方案：[PLAN-2026-11-28](PLAN-2026-11-28.md)（0.18.0 → 0.19.0 单跳；Node 保持 24.22.3）。

- [x] `sidecar.json`：`piWebVersion 0.19.0`（`nodeVersion` 保持 24.22.3；24.x 仍是 2026-11-10 安全版）
- [x] 版本号四处一致 `0.3.4-beta.2`（package.json / package-lock.json / Cargo.toml / tauri.conf.json / Cargo.lock）；`menu.rs` 测试夹具改为 0.19.0 / 1.6.1 / 24.22.3
- [x] 不改 patch 脚本（导出补丁早已删；折叠补丁锚点在 0.19 命中；TUI-mode 实验开关未打）
- [x] 干净重装侧车 → manifest `0.19.0 / 1.6.1 / v24.22.3`；侧车 425MB / 19878 文件；折叠补丁 8 个引用
- [x] `npm run smoke` 通过（GET 200、sessions、export 279.0 KB、run record 清理、端口释放）
- [x] `cargo test` 28 项全过
- [x] `tauri build --bundles app`（adhoc 签名，447.57 MiB）+ `npm run smoke:app` 通过（期望版本 0.3.4-beta.2、窗口几何、侧车端口、恢复几何）
- [x] 本机安装：隔离实例 `/Applications/Pi Web Desktop 0.3.4-beta.2.app`（端口 30341、配置目录 `com.zilong.piweb.desktop-034beta2`、`attach_policy: never`），不动正在用的 0.3.3 与 0.3.4-beta.1
- [x] 子龙本机验收 **通过**（2026-11-28 02:47，30341 隔离实例）
- [x] 提交 `df704cb` + push master（`f61afdd..df704cb`）
- [x] tag `v0.3.4-beta.2` 并推送 → ci `46052388567`（49s）/ release `46052388469`（11m38s）双双成功；Release = Pre-release，8 资产齐全；`channel-beta` 清单 → 0.3.4-beta.2（正式通道仍 0.3.3）
- [ ] beta 通道真实升级一遍
- [ ] 稳定后出 `0.3.4` 正式版（只改版本号）

## 每次发版的固定动作

```bash
# 1. 改版本：src-tauri/tauri.conf.json、package.json、src-tauri/Cargo.toml
# 2. 升侧车（如需）：改 sidecar.json → npm run sidecar → npm run smoke
# 3. 本地打包验收：npm run dist（在普通终端跑，dmg 需要挂载）
# 4. 发布：git commit → git tag v<ver> → git push origin master v<ver>
#    （CI 构建并发布 Release；本次也验证过"本地产物 + gh release create"这条手动后路）
```
## 0.3.4-beta.3（内置 pi-web 0.20.0 / SDK 1.7.0 / Node 24.22.3；壳 0.3.4-beta.2 → 0.3.4-beta.3）
方案：[PLAN-2026-11-29](PLAN-2026-11-29.md)（0.19.0 → 0.20.0 单跳；Node 保持 24.22.3）。
- [x] 壳版本号四处 → **0.3.4-beta.3**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 `cargo metadata` 同步 + `menu.rs` 夹具 `app` 同步
- [x] `sidecar.json`：`piWebVersion` `0.19.0` → `0.20.0`（`nodeVersion` 保持 24.22.3；0.20 的 engines 仍 `node >= 22.19.0`）
- [x] `menu.rs` 测试夹具 → `0.20.0 / 1.7.0 / 24.22.3`（3 处断言同步）
- [x] 不改 patch 脚本：折叠补丁命中（8 个引用）、问卷补丁仍在位（`--check`=0，插件 2.16.0）、TUI-mode 实验开关锚点在但未打
- [x] 干净重装侧车（先删 0.18.0 的 `sidecar/app`）→ manifest `0.20.0 / 1.7.0 / v24.22.3`；侧车 426MB / 19896 文件
- [x] `@earendil-works/*` 8 个包全 1.7.0；`sidecar/app/package-lock.json` 一致；包内 pi-web `version` = 0.20.0
- [x] `npm run smoke` 通过（GET 200、sessions、export 279.0 KB、run record 清理、端口释放）
- [x] `cargo test` 28 项全过
- [x] `tauri build --bundles app`（adhoc 签名，447.81 MiB）
- [x] 本机安装隔离副本 `/Applications/Pi Web Desktop 0.3.4-beta.3 (pi-web 0.20.0).app`（端口 30342、配置目录 `com.zilong.piweb.desktop-034beta3pw020`、`attach_policy: never`），不动正在用的正式版与已发布的 0.3.4-beta.2；旧的 beta.2+0.20.0 隔离副本已删
- [x] `npm run smoke:app` 通过（六项全绿；需先退出正在运行的 App，单实例锁按 bundle id 上锁）
- [x] 应用能启动并在主界面开会话（隔离实例 30342；日志`启动 Pi Web Desktop 0.3.4-beta.3`、侧车就绪 1273ms、`GET /` 200；界面显示 web v0.20.0 · pi v1.7.0，关于面板 Version 0.3.4-beta.3；0.20 新功能：文件行 `⋯` 菜单 + 新建文件夹内联输入框均响应）+ 截图存 `/tmp/piweb-0300-shots/`
- [x] 正常退出（⌘Q → 退出确认 → 退出）：App / 侧车同停、30342 端口释放、无孤儿进程
- [x] 子龙本机验收 **通过**（2026-11-29，在 30342 隔离实例 `/Applications/Pi Web Desktop 0.3.4-beta.3 (pi-web 0.20.0).app`）
- [x] 四处壳版本号升到 `0.3.4-beta.3`（RELEASE-PROCESS §1 后缀递增）并重建
- [x] 提交 `258f074` + push master（`175b66c..258f074`）
- [x] tag `v0.3.4-beta.3` 并推送 → ci `46276101210` / release `46276148428` 双双成功；Release = **Pre-release**，8 资产齐全；`channel-beta` 清单 → **0.3.4-beta.3**（正式通道仍 0.3.3）
- [ ] beta 通道真实升级一遍（本机在 App 里升到 0.3.4-beta.3）
- [x] 稳定后出 `0.3.4` 正式版（只改版本号）→ 见下节 0.3.4

## 0.3.4（正式版；内置 pi-web 0.20.0 / SDK 1.7.0 / Node 24.22.3）

与 `v0.3.4-beta.3` **代码相同**，只把壳版本号从 `0.3.4-beta.3` 定稿为 `0.3.4`（RELEASE-PROCESS §1：正式版号不带后缀，CI 据此不带 `--prerelease`）。

- [x] 四处壳版本号 `0.3.4-beta.3` → **`0.3.4`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步 + `menu.rs` 夹具 `app` 同步
- [x] `sidecar.json` 未动（`piWebVersion 0.20.0` / Node 24.22.3）
- [x] `npm run smoke` 全绿、`cargo test` 28 项全过、`tauri build`（adhoc，447.81 MiB）、`smoke:app` 六项全绿
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.4 (pi-web 0.20.0).app`（端口 30343、配置目录 `com.zilong.piweb.desktop-034pw020`）
- [x] 子龙本机验收 **通过**（2026-11-30，0.3.4 验收版）
- [x] 提交 `d87a79c` + push master（`c08cdc7..d87a79c`）
- [x] tag `v0.3.4`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `262e6f8` → 提交 `d87a79c`
- [x] ci `46338466662`（68s）/ release `46338521004`（约 9m38s）双双成功，同提交 `d87a79c`
- [x] Release `v0.3.4` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.3 → **v0.3.4**
- [x] Release notes 由 CI 占位文案换成中文正文（内置三版本 / 相对 0.3.3 累积变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.4**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.4**；`channel-beta/latest.json` version 仍 **0.3.4-beta.3** 且 pub_date 未变（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.4`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.4**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` HEAD 全部 **200**；下载的 `.app.tar.gz` SHA256 与 `SHA256SUMS` 一致
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] `/Applications` 里的验收副本清理（`0.3.4-beta.3 (pi-web 0.20.0).app`、`0.3.4 (pi-web 0.20.0).app`）——等子龙发话
- [ ] 子龙把更新通道切回「正式版」并在 App 内真实升到 0.3.4
## 0.3.5（正式版；内置 pi-web 0.21.0 / SDK 1.8.0 / Node 24.22.3）
相对 0.3.4 只升级内置 pi-web（0.20.0 → 0.21.0，SDK 1.7.0 → 1.8.0），Node 不变，壳侧只递增版本号。
- [x] `sidecar.json`：`piWebVersion` `0.20.0` → **`0.21.0`**（`nodeVersion` 24.22.3 不动）；重抓后 manifest = `0.21.0 / 1.8.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.8.0
- [x] 壳版本号 `0.3.4` → **`0.3.5`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步 + `menu.rs` 夹具 `app 0.3.5 / pi_web 0.21.0 / pi_sdk 1.8.0`
- [x] `npm run smoke` 全绿、`cargo test` 28 项全过、`tauri build`（adhoc，449.93 MiB）、`smoke:app` 六项全绿
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.5 (pi-web 0.21.0).app`（端口 30344、配置目录 `com.zilong.piweb.desktop-035pw0210`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-05）
- [x] 提交 `a89e9a6` + push master（`5be995e..a89e9a6`）
- [x] tag `v0.3.5`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `6c57ee2` → 提交 `a89e9a6`
- [x] ci `47522061635` / release `47522169525`（约 5m30s）双双成功，同提交 `a89e9a6`
- [x] Release `v0.3.5` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.4 → **v0.3.5**
- [x] Release notes 由 CI 占位文案换成中文正文（内置三版本 / 相对 0.3.4 变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.5**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.5**；`channel-beta/latest.json` version 仍 **0.3.4-beta.3** 且 pub_date 未变（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.5`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.5**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` HEAD 全部 **200**；下载的 `.app.tar.gz` SHA256 与 `SHA256SUMS` 一致
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙把更新通道切回「正式版」并在 App 内真实升到 0.3.5
- [ ] `/Applications` 里验收副本（`0.3.5 (pi-web 0.21.0).app` 等）清理——等子龙发话
- [ ] RPIV 补丁 / `patch-pi-web-tui-mode.mjs` 退役（0.21.0 下已为空操作）——**下一件事，本次未动**

## 0.3.6-beta.1（测试版；内置 pi-web 0.21.0 / SDK 1.8.0 / Node 24.22.3，壳侧只改更新器）
相对 0.3.5 唯一改动：**更新器支持代理**（环境变量优先 → `config.proxy` 探活 → 失败直连重试）。起因是 0.3.4→0.3.5 那次自动更新下 126 MB 用了约 20 分钟。
- [x] 壳版本号 `0.3.5` → **`0.3.6-beta.1`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步
- [x] `cargo test` **30 项**全过（含新增 `proxy_probe_accepts_live_port` / `proxy_probe_rejects_dead_port`）
- [x] `npm run smoke` 全绿；`tauri build --bundles app` 通过（**449.92 MiB**，ad-hoc 签名）；`smoke:app` 六项全绿
- [x] 本机行为验收（子龙，2026-12-05 通过）：设 `HTTPS_PROXY` 重启后日志出现 `更新器使用环境变量代理 http://127.0.0.1:7890/`；撤销后该行消失、其余与改前完全一致
- [x] 提交 `709b3c1` + push master（`274b0db..709b3c1`）
- [x] tag `v0.3.6-beta.1`（附注 tag，**带 `-beta` 后缀**）并推送
- [x] ci `47531556697` / release `47531556656` 双双成功
- [x] Release `v0.3.6-beta.1` = **Pre-release**（`isPrerelease=true`、`isDraft=false`），8 资产齐全
- [x] 通道核对：`channel-beta/latest.json` → **`0.3.6-beta.1`**（`pub_date` 2026-12-05T14:45:01Z）；`releases/latest/download/latest.json` 与 GitHub Latest 仍为 **`0.3.5`**（正式通道未被触碰）
- [ ] 子龙在 App 内切「更新通道 → 测试版 beta」真实升级到 0.3.6-beta.1（重点看下载速度是否 ~1.6 MB/s、升级后可用）
- [ ] 转正：版本号升 `0.3.6` → tag → 正式通道，子龙再真实升级一次

## 0.3.6（正式版；内置 pi-web 0.21.0 / SDK 1.8.0 / Node 24.22.3，壳侧只改更新器）
转正 0.3.6-beta.1。beta 真机升级已走通，正式版与 beta 代码相同，只把版本号定稿。
- [x] 壳版本号 `0.3.6-beta.1` → **`0.3.6`**（四处）+ `Cargo.lock` 随 cargo 同步
- [x] `cargo test` **30 项**全过；`npm run smoke` 全绿；`tauri build --bundles app` 通过（**449.92 MiB**）；`smoke:app` 六项全绿（`当前版本 0.3.6`）
- [x] beta 真机升级验收（子龙，2026-12-05 22:55–23:05）：通道切 beta → 检测到 0.3.6-beta.1 → 下载 → 安装 → 重启，版本正确；整包 126 MB 用时 **9 分 51 秒**（≈218 KB/s，当时链路处于低谷）
- [x] 提交 `f255282` + tag `v0.3.6`（附注 tag，**无 `-beta` 后缀**）并推送
- [x] ci `47534974934` / release `47534975540` 双成功
- [x] Release `v0.3.6` = **Latest**（`isPrerelease=false`、`isDraft=false`），8 资产齐全
- [x] 通道核对：`releases/latest/download/latest.json` → **`0.3.6`**（`pub_date` 2026-12-05T15:24:51Z）；`channel-beta/latest.json` 仍 **`0.3.6-beta.1`**（未动）
- [ ] 子龙把更新通道切回「正式版」并在 App 内真实升到 0.3.6（顺便看下载速度）

## 0.3.7（正式版；内置 pi-web 0.22.0 / SDK 1.9.0 / Node 24.22.3）
相对 0.3.6 只升级内置 pi-web（0.21.0 → 0.22.0，SDK 1.8.0 → 1.9.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.21.0` → **`0.22.0`**（`nodeVersion` 24.22.3 不动，0.22.0 engines 仍 `>=22.19.0`）；重抓后 manifest = `0.22.0 / 1.9.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.9.0
- [x] 壳版本号 `0.3.6` → **`0.3.7`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具此前落后两版（还写着 app 0.3.5 / pi-web 0.21.0），一并对齐成 app 0.3.7 / pi_web 0.22.0 / pi_sdk 1.9.0
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改，0.22.0 上仍命中（chunk 换名为 `page-f084f2fd7d0759f3.js`，8 个引用）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，448.48 MiB）、`smoke:app` 六项全绿（冷启动首次曾挂 1 项「侧车没在监听」，重跑两次均 6/6，判定为 505MB 新副本首启扫描，与 0.22.0 无关）
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.7 (pi-web 0.22.0).app`（端口 30346、配置目录 `com.zilong.piweb.desktop-037pw0220`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-10）
- [x] 提交 `61d7004` + push master（`bf71171..61d7004`）
- [x] tag `v0.3.7`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `9402fff` → 提交 `61d7004`
- [x] ci `48493496680`（约 2m03s）/ release `48493576587`（约 13m14s）双双成功，同提交 `61d7004`
- [x] Release `v0.3.7` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.6 → **v0.3.7**
- [x] Release notes 由 CI 占位文案换成中文正文（内置三版本 / 为什么壳升到 0.3.7 / 0.22.0 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.7**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.7**；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.7`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.7**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同；包内 manifest `0.22.0 / 1.9.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` HEAD 全部 **200**；下载的 `.app.tar.gz` SHA256 `ff716c7d…0fb0` 与 `SHA256SUMS` 一致
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙把更新通道切回「正式版」并在 App 内真实升到 0.3.7（顺便看下载速度，节点最快可到 5.6 MB/s）
- [ ] `/Applications` 里验收副本（`0.3.7 (pi-web 0.22.0).app`、`0.3.5 (pi-web 0.21.0).app`、`backup-2209` 等）清理——等子龙发话

## 0.3.8（正式版；内置 pi-web 0.22.1 / SDK 1.9.1 / Node 24.22.3）
相对 0.3.7 只升级内置 pi-web（0.22.0 → 0.22.1，SDK 1.9.0 → 1.9.1），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.22.0` → **`0.22.1`**（`nodeVersion` 24.22.3 不动，0.22.1 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.22.1 / 1.9.1 / v24.22.3`，8 个 `@earendil-works/*` 全 1.9.1，**20506 文件** / 461,571,274 B
- [x] 壳版本号 `0.3.7` → **`0.3.8`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.8 / pi_web 0.22.1 / pi_sdk 1.9.1（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改，0.22.1 上仍命中（chunk 换名为 `page-d0a3114e8e16e7a3.js`，7 个引用；旧 `page-1c42e094f45f3ecf.js` 已被上游清理）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，455.77 MiB）、`smoke:app` **6/6 首次即全绿**（未复现 0.3.7 那次首启超时）
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.8 (pi-web 0.22.1).app`（端口 30347、配置目录 `com.zilong.piweb.desktop-038pw0221`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-12）
- [x] 提交 `83c576a`（升级）+ `84fbd1b`（docs 修正）+ push master（`7508b3f..84fbd1b`）→ 远端 master = `84fbd1b1d234b32be0f33017e01bea369a8ea654`
- [x] tag `v0.3.8`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `df0471032824baa1e5a991553e3ee671163f4fb3` → 提交 `84fbd1b`
- [x] ci `48974864993`（约 1m39s）/ release `48974929572`（约 14m06s）双双成功，同提交 `84fbd1b`
- [x] Release `v0.3.8` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.7 → **v0.3.8**
- [x] Release notes 由 CI 占位文案换成中文正文（2337 字符：内置三版本 / 为什么壳升到 0.3.8 / 0.22.1 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.8**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.8**（`pub_date` `2026-12-12T12:48:29Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.8`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.8**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（432B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.22.1 / 1.9.1 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `0cb3fc08…7b02` 与 `SHA256SUMS` 一致（dmg 两行同为 `70fe99bf…bde9`、zip 两行同为 `78501fe0…92a8a`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [x] 子龙在 App 内检查更新应提示 **0.3.8**（已证实：发 0.3.9 前 `/Applications/Pi Web Desktop.app` 已升到 0.3.8 正式版）
- [ ] `/Applications` 里副本（`0.3.8 (pi-web 0.22.1).app` 验收副本、`0.3.5 (pi-web 0.21.0).app`、`backup-2209` 等）清理——等子龙发话

## 0.3.9（正式版；内置 pi-web 0.22.2 / SDK 1.10.0 / Node 24.22.3）
相对 0.3.8 只升级内置 pi-web（0.22.1 → 0.22.2，SDK 1.9.1 → 1.10.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.22.1` → **`0.22.2`**（`nodeVersion` 24.22.3 不动，0.22.2 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.22.2 / 1.10.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.10.0，**20516 文件** / 460,967,254 B ≈ 440MB（注：CI 打出的包内 manifest 记 20531 文件，环境差异，不影响版本）
- [x] 壳版本号 `0.3.8` → **`0.3.9`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.9 / pi_web 0.22.2 / pi_sdk 1.10.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改，0.22.2 上仍命中（chunk 换名为 `page-30d80e575cc1b759.js`，7 个引用；旧 `d0a3114e8e16e7a3` 已清理，`.next` 下残留旧 hash 0）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，462.03 MiB）、`smoke:app` **6/6 首次即全绿**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.9 (pi-web 0.22.2).app`（端口 30348、配置目录 `com.zilong.piweb.desktop-039pw0222`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-13，chat 答复「发布」）
- [x] 提交 `6ae23ce` + push master（`0085651..6ae23ce`）→ 远端 master = `6ae23cea30bf621cb17e76788cfe4879e189b55c`
- [x] tag `v0.3.9`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `05e93a79a95d1e3a8224a5ad7b3706ee80e0316e` → 提交 `6ae23ce`
- [x] ci `49079446337`（约 1m30s）/ release `49079516844`（约 9m07s）双双成功，同提交 `6ae23ce`
- [x] Release `v0.3.9` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.8 → **v0.3.9**
- [x] Release notes 由 CI 占位文案换成中文正文（2248 字符：内置三版本 / 为什么壳升到 0.3.9 / 0.22.2 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.9**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.9**（`pub_date` `2026-12-13T07:08:12Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.9`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.9**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（432B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.22.2 / 1.10.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `35436111…7e47` 与 `SHA256SUMS` 一致（dmg 两行同为 `80cd0570…f505`、zip 两行同为 `2326d13c…0513`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [x] 子龙在 App 内检查更新应提示 **0.3.9**（已证实：发 0.3.10 前 `/Applications/Pi Web Desktop.app` 已升到 0.3.9 正式版）
- [ ] `/Applications` 里副本（`0.3.8 (pi-web 0.22.1).app`、`0.3.9 (pi-web 0.22.2).app` 验收副本等）清理——等子龙发话

## 0.3.10（正式版；内置 pi-web 0.23.0 / SDK 1.10.0 / Node 24.22.3）
相对 0.3.9 只升级内置 pi-web（0.22.2 → 0.23.0，SDK 仍 1.10.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.22.2` → **`0.23.0`**（`nodeVersion` 24.22.3 不动，0.23.0 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.23.0 / 1.10.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.10.0，**20645 文件** / 462,537,734 B ≈ 441MB（注：CI 打出的包内 manifest 记 20713 文件，环境差异，不影响版本）
- [x] 壳版本号 `0.3.9` → **`0.3.10`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.10 / pi_web 0.23.0 / pi_sdk 1.10.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改，0.23.0 上仍命中（chunk 换名为 `page-78807d5fe47771aa.js`，7 个引用；旧 `071cdb5064811f3b` 已清理，`.next` 下残留旧 hash 0）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，463.57 MiB）、`smoke:app` **6/6 首次即全绿**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.10 (pi-web 0.23.0).app`（端口 30349、配置目录 `com.zilong.piweb.desktop-0310pw0230`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-19，chat 答复「发布」）
- [x] 提交 `bfbc5c2` + push master（`b33c2bb..bfbc5c2`）→ 远端 master = `bfbc5c2e5be4393b24aec2ef9f69a14c68e50d77`
- [x] tag `v0.3.10`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `96a0887b914dda75bcf89d8ced9d51c4079688db` → 提交 `bfbc5c2`
- [x] ci `50469079275`（约 1m42s）/ release `50469122166`（约 9m36s）双双成功，同提交 `bfbc5c2`
- [x] Release `v0.3.10` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.9 → **v0.3.10**
- [x] Release notes 由 CI 占位文案换成中文正文（2818 字符：内置三版本 / 为什么壳升到 0.3.10 / 0.23.0 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.10**（prerelease=false）；`releases/latest/download/latest.json` version = **0.3.10**（`pub_date` `2026-12-19T09:18:36Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.10`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.10**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（436B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.23.0 / 1.10.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `5357bcdf…8676` 与 `SHA256SUMS` 一致（dmg 两行同为 `21ae5fe0…8e80`、zip 两行同为 `6eece5f5…ea79`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙在 App 内检查更新应提示 **0.3.10**（`/Applications/Pi Web Desktop.app` 目前仍是 0.3.9 正式版；通道保持「正式版」即可）
- [ ] `/Applications` 里副本（`0.3.8 (pi-web 0.22.1).app`、`0.3.9 (pi-web 0.22.2).app`、`0.3.10 (pi-web 0.23.0).app` 验收副本等）清理——等子龙发话

## 0.3.11（正式版；内置 pi-web 0.24.1 / SDK 1.11.0 / Node 24.22.3）
相对 0.3.10 只升级内置 pi-web（0.23.0 → 0.24.1，合并上游 0.24.0 + 0.24.1 共 45 个提交；SDK 1.10.0 → 1.11.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.23.0` → **`0.24.1`**（`nodeVersion` 24.22.3 不动，0.24.1 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.24.1 / 1.11.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.11.0，**20631 文件** / 460,167,650 B ≈ 439MB（注：CI 打出的包内 manifest 记 20645 文件 / 460,618,542 B，环境差异，不影响版本）
- [x] 壳版本号 `0.3.10` → **`0.3.11`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.11 / pi_web 0.24.1 / pi_sdk 1.11.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改未删，0.24.1 上仍命中（chunk 换名为 `page-f9e18f4e4c2a174e.js`，7 个引用；旧 `042b885af1c0c1ce` 已清理，`.next` 下残留旧 hash 0）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，461.33 MiB）、`smoke:app` **6/6 首次即全绿**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.11 (pi-web 0.24.1).app`（端口 30350、配置目录 `com.zilong.piweb.desktop-0311pw0241`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-23，item 13 答「验过就发 v0.3.11」）
- [x] 提交 `71444a3` + push master（`cdf2dcb..71444a3`）→ 远端 master = `71444a3b11dd3c7539bb1375a69291f906467662`
- [x] tag `v0.3.11`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `bf4b8d9c76d89689aa2519cb291f6b950796632c` → 提交 `71444a3`
- [x] ci `51269020392`（job 约 1m27s）/ release `51269145792` 成功（**attempt 2**，job 07:03:11Z → 07:12:42Z 约 9m31s；attempt 1 因 GitHub 托管 macOS arm64 runner 容量排队 15 分钟未分配到被 cancelled，非代码失败，子龙重跑 attempt 2），同提交 `71444a3`
- [x] Release `v0.3.11` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.10 → **v0.3.11**
- [x] Release notes 由 CI 占位文案换成中文正文（3152 字符：内置三版本 / 为什么壳升到 0.3.11 / 0.24.x 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.11**（prerelease=false、draft=false）；`releases/latest/download/latest.json` version = **0.3.11**（`pub_date` `2026-12-23T07:11:27Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.11`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.11**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（436B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.24.1 / 1.11.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `6586e746…deee` 与 `SHA256SUMS` 一致（dmg 两行同为 `0e16b118…95bb`、zip 两行同为 `3b046815…81c3`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙在 App 内检查更新应提示 **0.3.11**（`/Applications/Pi Web Desktop.app` 目前仍是 0.3.10 正式版；通道保持「正式版」即可）
- [ ] `/Applications` 里副本（`0.3.10 (pi-web 0.23.0).app`、`0.3.11 (pi-web 0.24.1).app` 验收副本等）清理——等子龙发话

## 0.3.12（正式版；内置 pi-web 0.25.0（安全更新）/ SDK 1.11.0 / Node 24.22.3）
相对 0.3.11 只升级内置 pi-web（0.24.1 → 0.25.0，一版，**安全更新**），pi SDK 仍 1.11.0，Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.24.1` → **`0.25.0`**（`nodeVersion` 24.22.3 不动，0.25.0 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.25.0 / 1.11.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.11.0，**20645 文件** / 460,285,176 B ≈ 439MB（注：CI 打出的包内 manifest 记 20659 文件 / 460,736,417 B，环境差异，不影响版本）
- [x] 安全更新核对：上游 `0f36ef55` 启动前轮换 `.next/prerender-manifest.json` 与 `.next/server/preview-props.json` 的预览密钥（任一失败不启动）；`7d7d209a` 子代理命令环境不再继承 Pi Web 专用环境变量（含 `PI_WEB_PASSWORD`）
- [x] 壳版本号 `0.3.11` → **`0.3.12`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.12 / pi_web 0.25.0 / pi_sdk 1.11.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改未删，0.25.0 上仍命中（chunk 换名为 `page-374986f2f7757730.js`，7 个引用；旧 `b062a053b84db517` 已清理，`.next` 下残留旧 hash 0）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，461.44 MiB）、`smoke:app` **6/6 首次即全绿**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.12 (pi-web 0.25.0).app`（端口 30351、配置目录 `com.zilong.piweb.desktop-0312pw0250`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-25，item 14 答「验过就发 v0.3.12」）
- [x] 提交 `27388e0` + push master（`91e7c4e..27388e0`）→ 远端 master = `27388e076b4f055a4ffd13b5e3dba892db3c6569`
- [x] tag `v0.3.12`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `8191dc094483d6d99c7cdf47ebcba65bcce8db0f` → 提交 `27388e0`
- [x] ci `51740301382`（attempt 1，job 06:33:06Z → 06:36:19Z 约 3m13s）/ release `51740350002`（attempt 1，job 06:33:28Z → 06:44:07Z 约 10m39s）双双成功，同提交 `27388e0`；无容量排队、无 rerun
- [x] Release `v0.3.12` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.11 → **v0.3.12**
- [x] Release notes 由 CI 占位文案换成中文正文（2469 字符：内置三版本 / **安全更新** / 为什么壳升到 0.3.12 / 0.25.0 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.12**（prerelease=false、draft=false）；`releases/latest/download/latest.json` version = **0.3.12**（`pub_date` `2026-12-25T06:42:50Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.12`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.12**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（436B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.25.0 / 1.11.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `482aada0…dd65` 与 `SHA256SUMS` 一致（dmg 两行同为 `d88f7e10…0c56`、zip 两行同为 `b9c1f3d1…006b`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙在 App 内检查更新应提示 **0.3.12**（`/Applications/Pi Web Desktop.app` 目前仍是 0.3.11 正式版；通道保持「正式版」即可）
- [ ] `/Applications` 里副本（`0.3.10 (pi-web 0.23.0).app`、`0.3.11 (pi-web 0.24.1).app`、`0.3.12 (pi-web 0.25.0).app` 验收副本等）清理——等子龙发话

## 0.3.13（正式版；内置 pi-web 0.26.1 / SDK 1.12.0 / Node 24.22.3）
相对 0.3.12 只升级内置 pi-web（0.25.0 → 0.26.1，合并上游 0.26.0 + 0.26.1 共 63 个提交；SDK 1.11.0 → 1.12.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.25.0` → **`0.26.1`**（`nodeVersion` 24.22.3 不动，0.26.1 engines 仍 `>=22.19.0`）；重抓后 `sidecar/manifest.json` = `0.26.1 / 1.12.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.12.0，**20595 文件** / 456,286,229 B ≈ 435MB（注：CI 打出的包内 manifest 记 20609 文件 / 456,737,121 B，环境差异，不影响版本）
- [x] 启动行为与安全修复核对：上游 0.26.1 启动不再写安装目录（移除启动前轮换 `.next/prerender-manifest.json` / `.next/server/preview-props.json`，`#2381`，两份文件启动前后 sha256/mtime 完全不变、无 `Cannot start pi-web safely`）；拒绝同站其他来源 API 读取（`#2328`）
- [x] 壳版本号 `0.3.12` → **`0.3.13`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.13 / pi_web 0.26.1 / pi_sdk 1.12.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改未删，0.26.1 上仍命中（chunk 换名为 `page-1674ad0ae29d4aed.js`，7 个引用；旧 `e17599d61d96a5ff` 已清理，`.next` 下残留旧 hash 0）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，457.61 MiB）、`smoke:app` **6/6 首次即全绿**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.13 (pi-web 0.26.1).app`（端口 30352、配置目录 `com.zilong.piweb.desktop-0313pw0261`，用 `PIWEB_CONFIG_DIR` 隔离）
- [x] 子龙本机验收 **通过**（2026-12-28，item 16 答「验过就发 v0.3.13」）
- [x] 提交 `e21c47d` + push master（`2a47433..e21c47d`）→ 远端 master = `e21c47d56602fb2d59ba90a2227cb4af52d5bafa`
- [x] tag `v0.3.13`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `62aba1658d9ad5817620c2d825be54bcad6a4eed` → 提交 `e21c47d`
- [x] ci `52238769534`（attempt 1 因 macOS runner 容量排队被 cancel，0 步；attempt 2 job 06:56:35Z → 06:58:07Z 约 1m32s）/ release `52238802490`（attempt 1 同样容量排队被 cancel，0 步；attempt 2 job 06:51:33Z → 07:02:51Z 约 11m18s）**attempt 2 双双成功**，同提交 `e21c47d`；各 `gh run rerun` 1 次（未重打 tag、未重推提交、未删 tag）
- [x] Release `v0.3.13` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.12 → **v0.3.13**
- [x] Release notes 由 CI 占位文案换成中文正文（2515 字符：内置三版本 / 启动不再写安装目录 + 拒绝同站跨来源 API GET 安全修复 / 为什么壳升到 0.3.13 / 0.26.x 对外变化 / 验证 / 安装说明），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.13**（prerelease=false、draft=false）；`releases/latest/download/latest.json` version = **0.3.13**（`pub_date` `2026-12-28T07:00:49Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.13`；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.13**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（436B）；包内 `Contents/Resources/pi-web/manifest.json` = `0.26.1 / 1.12.0 / v24.22.3`
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `7f905b1d…a9ef5` 与 `SHA256SUMS` 一致（dmg 两行同为 `b48fde41…a43f6`、zip 两行同为 `5ffeda2f…0ccb6`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙在 App 内检查更新应提示 **0.3.13**（`/Applications/Pi Web Desktop.app` 目前仍是 0.3.11 正式版；通道保持「正式版」即可）
- [ ] `/Applications` 里副本（`0.3.10 (pi-web 0.23.0).app`、`0.3.11 (pi-web 0.24.1).app`、`0.3.12 (pi-web 0.25.0).app`、`0.3.13 (pi-web 0.26.1).app` 验收副本等）清理——等子龙发话

## 0.3.14（正式版；内置 pi-web 0.27.0 / SDK 1.12.0 / Node 24.22.3）
相对 0.3.13 只升级内置 pi-web（0.26.1 → 0.27.0，合并上游 177 个提交，性能优化为主；SDK 保持 1.12.0），Node 不变，壳侧只递增版本号 + 对齐 `menu.rs` 夹具。
- [x] `sidecar.json`：`piWebVersion` `0.26.1` → **`0.27.0`**（`nodeVersion` 24.22.3 不动）；重抓后 `sidecar/manifest.json` = `0.27.0 / 1.12.0 / v24.22.3`，8 个 `@earendil-works/*` 全 1.12.0，**20617 文件** / 457,659,449 B ≈ 436MB（注：CI 打出的包内 manifest 记 20703 文件 / 458,414,870 B，环境差异，不影响版本）
- [x] 启动行为核对：0.27.0 启动仍不写安装目录（两份预览文件 sha256/mtime 前后不变、`.app` 无新写文件、无 `Cannot start pi-web safely`）
- [x] 壳版本号 `0.3.13` → **`0.3.14`**（`package.json` / `package-lock.json` 2 处 / `src-tauri/Cargo.toml` / `src-tauri/tauri.conf.json`）+ `Cargo.lock` 随 cargo 同步；`menu.rs` 夹具对齐成 app 0.3.14 / pi_web 0.27.0 / pi_sdk 1.12.0（两处断言）
- [x] 折叠补丁 `scripts/patch-pi-web-collapse.mjs` 未改未删，0.27.0 上仍命中（chunk 换名为 `page-d1bce708460ae4e9.js` → `page-b70570e7fd103924.js`，7 个引用）
- [x] `npm run smoke` 全绿、`cargo test` **30 项**全过、`tauri build`（adhoc，458.93 MiB）、`smoke:app` **6/6**
- [x] 本机验收版隔离副本 `/Applications/Pi Web Desktop 0.3.14 (pi-web 0.27.0).app`（端口 30353、配置目录 `com.zilong.piweb.desktop-0314pw0270`）
- [x] 子龙本机验收 **通过**（2027-01-01，item 27 答「验过就发 v0.3.14」）
- [x] 提交 `9c44b35` + push master（`7238473..9c44b35`）→ 远端 master = `9c44b35508bfafd3482ce10a3c1ce63e7995d36d`
- [x] tag `v0.3.14`（附注 tag，**无 `-beta` 后缀**）并推送；远端 tag 对象 `05e739f5a4ca4c0e751a329d320b365b8f22f0a3` → 提交 `9c44b35`
- [x] ci `53102068928`（attempt 1 成功，job `test` 06:41:49Z → 06:43:10Z 约 1m21s）/ release `53102098685`（attempt 1 成功，job `macos` 06:41:56Z → 06:51:02Z 约 9m06s），同提交 `9c44b35`；**无 rerun**
- [x] Release `v0.3.14` = **正式版**（`isPrerelease=false`、`isDraft=false`），8 资产齐全；GitHub Latest 从 v0.3.13 → **v0.3.14**
- [x] Release notes 由 CI 占位文案换成中文正文（2278 字符：内置三版本 / 为什么壳升到 0.3.14 / 0.27.0 对外变化摘要 / 验证 / 安装说明含 adhoc 右键打开），`gh release edit` 后仍是正式版
- [x] 通道核对：`releases/latest` → **v0.3.14**（prerelease=false、draft=false）；`releases/latest/download/latest.json` version = **0.3.14**（`pub_date` `2027-01-01T06:49:56Z`）；`channel-beta/latest.json` version 仍 **0.3.6-beta.1** 且 `pub_date` 仍 `2026-12-05T14:45:01Z`、该 `channel-beta` Release 的 `latest.json` 资产 `updated_at` 仍是 `2026-12-05T14:45:17Z`（beta 通道未被触碰）
- [x] 签名与包内版本一致：`.sig` trusted comment `version:0.3.14`（`timestamp:1798786091`）；包内 `CFBundleShortVersionString` / `CFBundleVersion` 均 **0.3.14**；`latest.json` 的 signature 与已发布 `.sig` 逐字节相同（436B，sha256 `14d0189b…1298962`）
- [x] 资产可达性：`latest.json` / `.app.tar.gz` / `.app.tar.gz.sig` / 两个 `.dmg` / 两个 `.zip` / `SHA256SUMS` 逐个 `curl -sIL` 全部 **200**；下载的 `.app.tar.gz` SHA256 `9e968d33…a60e05` 与 `SHA256SUMS` 一致（dmg 两行同为 `759c2e72…62f087`、zip 两行同为 `66584c7d…53e58c`，固定名与版本名是同一份文件）
- [x] 发布记录：本清单 + [QA](QA-2026-11-01.md) + [ROADMAP](../ROADMAP.md) + [PLAN-2026-11-29](PLAN-2026-11-29.md) 事后补记
- [ ] 子龙在 App 内检查更新应提示 **0.3.14**（`/Applications/Pi Web Desktop.app` 目前仍是 0.3.11 正式版；通道保持「正式版」即可）
- [ ] `/Applications` 里副本（`0.3.10 (pi-web 0.23.0).app`、`0.3.11 (pi-web 0.24.1).app`、`0.3.12 (pi-web 0.25.0).app`、`0.3.13 (pi-web 0.26.1).app`、`0.3.14 (pi-web 0.27.0).app` 验收副本等）清理——等子龙发话
