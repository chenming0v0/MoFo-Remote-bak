# 494 · 475 桌面区独立复验

**结论：FAIL。** 协助三只开关可按账号来源区分、更多工具分隔线右端到边、浅色蓝晕恢复；顶栏红点、工作站默认落页及保留主动导航、副屏一句说明均有同版证据。服务器空卡仍整体偏暗，桌面侧栏地标与协助子标题语义仍缺；在线副屏项与布局方向的点击回执也未取证。

## 版本与取证

- 正式代码只取 `git show f4a41157609744bd9c9de9cb4de98be5c5d5952e` 对应对象；图包只取 [Actions 46833565694 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46833565694/attempts/1)。范围止于桌面外壳、通知／副屏、四主页、工作站画面与工具入口。494、490 和 46829256418 本区终稿用于复验口径，旧图不作本版证据。
- 路径简称：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`（唯一原型）；`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)`；`R` = `W/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46833565694`；`Q` = `E/qa/test-results`；`B` = `E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json`。
- `M(组名)` = `Q/parity-matrix-<组名>`；补证目录均在 `Q`：`O` = `parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation`；`N` = `parity-scenes-desktop-notices-and-menu`；`S` = `parity-overlays-desktop-settings-secondary-tabs`；`D` = `parity-scenes-desktop-device-official-workstation`（只取工作站首页与入口动作）。
- `B:4` 至 `:9` 记录组合根 `c4eb8ed9f6f5f45bc9a91526e82053b1113056c4`、正式 SHA、run 和 attempt；预览基底由 `B:954` 固定为 `4e97b20dea7edca5799431a733cb6201f9bbd423`。编译前快照 `E/build/diagnostics/shared-source-before.json:2` 与 `B:652` 一致，`commonMain` **184/184** Git blob 字节哈希一致，排序紧凑 JSON SHA-256 复算为 `b082a32a922681877f12e2f84cbb3bb0b73c4223df802606817dee358658245a`（`B:840`）；原型依赖 **36/36** 与 `P` 字节一致（`B:847`），另读 `P/注意事项.md`。
- **32/32 桌面矩阵 + 9 组区内补图**：逐组校验 PNG 结构与尺寸、双侧 ARIA、比较和正式截图元数据、截图对应的状态历史；主矩阵上下文为两视口 × 深浅 × 未登录／成功 × 四主页，单侧 1440×900 或 960×640，对照图左原型、右正式。主矩阵两槽 `0/1` 的设备 ID、来源和在线签名与原型相符：未登录 0 台，成功 4 台／2 台在线，两者可用线路候选均为 0。截图取匹配 `preview-state-history.json` 的 `comparison.json.final_state`；两个宽窗未登录服务器组的单独 `preview-state.json` 比历史末条早一条。
- `E/build/diagnostics/build.log:113` 分发成功，`E/build/diagnostics/shared-tests.log:88`、`:91` 与 61 份 XML 记录 **400 项通过**，无跳过、失败或错误。`Q/results.json:5595` 的 Playwright **115 通过、0 失败／跳过／不稳定**，其中桌面主矩阵 32/32；这是采集和断言结果，图包仍标记 `review-required`。运行入口为 `DesktopRoot`，同版元数据及本区 DTO 标记 `real_media_evidence=false`。

**实看 8 组**（各组 `*-pair.png`）：`M` 的 `desktop-Dark-success-servers`、`desktop-Light-success-servers`、`compact-Dark-success-servers`、`compact-Light-success-servers`、`compact-Light-success-mine`、`compact-Light-success-assist`，`O` 的 `desktop-device-more-tools`，`N` 的 `desktop-secondary-screen`。其余成组图只核格式、元数据、ARIA、动作和 DTO，不从日志推断未实看的版式。

## 494 重点

| 检查项／类别 | 双侧路径与行号 | 同版结果与证据边界 |
| --- | --- | --- |
| 协助开关 · 无障碍，具名通过 | `P/js/desktop-pages.js:129`、`:131` 只有一只具名主开关；`F/desktop/DesktopAssistPage.kt:59`、`:64`、`:168`，`F/desktop/business/DesktopApprovalDialogs.kt:75`、`:80`、`:88`，`F/theme/PrototypeSwitch.kt:35`。 | 4/4 成功协助组都有三只不同名称的 `switch`，0 只无名。`M(compact-Light-success-assist)` 的正式 ARIA `:24`、`:33`、`:35` 分别读「允许他人远程协助」「允许通过 演示家庭服务器 远程协助」「允许通过 官方演示服务 远程协助」；原型 `:23` 只读主开关。上方控件改本设备所选主来源的监听（`F/desktop/DesktopModel.kt:331`、`:336`），接收设置两只各用自己的 `profileId`；Tailscale 监听另有源码名称，本轮桌面矩阵没有该控件实出或任何一只的切换前后证据。 |
| 更多工具分隔 · 版式，通过 | `P/js/desktop-pages.js:215`、`:226`，`P/css/components.css:78`、`:88`；`F/desktop/business/DesktopDeviceDialogs.kt:101`、`:111`、`:113` 只设左 18dp 内缩。 | `O/desktop-device-more-tools-pair.png` 的七项顺序与关闭位置对应。关机上一根分隔，原型 `y=620`、正式 `y=622`，两侧 `x=528…929` 同为 **402 px**，右端均到面板边；`O/interactions.jsonl:5` 正式坐标也为 `(528,622,402,1)`。宽窗已证，窄窗滚动另列缺证。 |
| 更多工具容器与开机项 · 语义及交互，通过所采状态 | `P/js/app.js:118`、`P/js/desktop-pages.js:223`、`:229`；`F/desktop/DesktopModals.kt:109`、`F/theme/PrototypeModal.kt:100`、`:117`、`F/desktop/business/DesktopDeviceDialogs.kt:114`、`:139`。 | `O/desktop-device-more-tools-reference.aria.yml:32` 是未具名对话框，`:39` 为置灰但语义未禁用的开机项；正式 `:34` 是单一 `dialog "更多工具"`，`:36` 至 `:43` 各项及关闭独立，`:41` 明确 `[disabled]`。`O/interactions.jsonl:2`、`:3` 和 `:5`、`:6` 是打开与弹窗内关闭的可信 Canvas 指针，`:7`、`:8` 随后命中「全部设备」。 |
| 设置浅色外观 · 样式，蓝晕通过 | `P/js/desktop-pages.js:190`、`P/css/desktop.css:796`、`P/css/motion.css:281`；`F/desktop/DesktopSettingsPage.kt:168`、`:181`、`F/theme/PrototypeSegmentGlow.kt:11`、`:17`。 | `M(compact-Light-success-mine)` 右图可见越出轨道的下方蓝晕，正式略浓，两侧均渐隐。以各自轨道下方首行为 `y₀=472/477`，取蓝块下方 `x=774…808`，`y₀+4` 的平均 B−R 为 **19.89／24.00**，`y₀+10` 为 **3.91／4.00**。色块、字和外晕兼在，深浅切换动作未采。 |
| 服务器空卡玻璃 · 样式，硬断层通过，明暗有实差 | `P/js/page-servers.js:31`、`P/css/route.css:88`、`:99`、`:107`；`F/desktop/DesktopServersPage.kt:95`、`:100`、`:114`、`F/theme/PrototypeRouteBackground.kt:101`、`:127`、`F/theme/PrototypeRouteGlass.kt:53`、`:58`、`:79`。 | 宽窄各两色保留圆角、连续磨砂和白色叠层，未见旧横灰带或方形内边；正式中下部仍明显压暗，像素统计见下表。材质调校只需 UI，与真实线路数据分开。 |
| 通知红点 · 样式，通过 | `P/js/desktop-shell.js:42`、`P/css/desktop.css:52`；`F/desktop/DesktopShell.kt:213`、`:216`。 | 四张服务器并排图两侧红点皆在铃铛右上，核心像素同为 `#FF5147`。`N/interactions.jsonl:3` 正式宽窗范围 `(1173,14,7,7)`，窄窗截图的对应横坐标为 `x=693`；点在 `N/desktop-notices-app.aria.yml:42` 待批为 0 时仍常显。两侧都没有未读控制条件，红点本身不证明未读状态。 |
| 手机作副屏 · 文案与布局，一句通过 | `P/注意事项.md:7`、`:251`、`:253`，`P/js/desktop-shell.js:104`、`:111`、`P/css/desktop.css:813`、`:829`；`F/desktop/DesktopPopovers.kt:55`、`:68`、`:144`、`:147`。 | `N/desktop-secondary-screen-pair.png` 两侧宽面板锚在顶栏按钮下，底层不压暗。原型 ARIA `:41`「把登录同一账号的手机或平板扩展成这台电脑的触控副屏。」，正式 `:41`「同账号的手机和平板可作为触控副屏，此功能尚未接入。」一句保留范围、触控和当前状态，换行不算第二句。空的「可连接设备／在线设备」及离线演示手机可见；原型离线按钮只是 `noop`，正式为静态行。`N/interactions.jsonl:12`、`:13` 只证打开；在线行与「布局方向」的收层和回执未点验。 |

### 玻璃亮度取样

四组均使用本版 PNG 的单侧坐标，取同一横段、避开文字及「查看」，比较 R 通道（0–255）。深浅两组本段数值相同。卡内平均以原型 `y=275…326`／正式 `y=278…329` 对齐中下部，跳变另按原坐标取样。

| 视口 | 横段 | 原断层位置的相邻行均值，原型／正式 | 正式区间最大相邻行跳变 | 卡内均值，原型／正式 |
| --- | --- | --- | --- | --- |
| 宽窗，深／浅 | `x=550…1040` | `y=324→325`：`93.60→93.81`／`83.35→83.57` | `y=275…331`：`0.75` | `86.97／75.29` |
| 窄窗，深／浅 | `x=380…767` | `y=325→326`：`95.09→95.06`／`85.92→85.99` | `y=275…332`：`0.84` | `87.79／77.58` |

### 两批更新与工作站默认落页

- **导航／默认顺序通过所采场景。** 原型 `P/js/desktop-shell.js:17`、`:30`、`:193` 仅在没有显式页面时取第一台在线、否则首台可见，并记住主动导航。正式 `F/desktop/DesktopApp.kt:20`、`:28` 保持同一页面模型；`F/desktop/DesktopModel.kt:297`、`:412` 在 `account.loaded && !account.busy` 时用相同优先条件，显式设页由 `F/desktop/DesktopShell.kt:449` 经 `DesktopModel.kt:301` 锁住初始决策。`F/integration/UiModelProjection.kt:20` 固定官方、自有、Tailnet 的来源排序。
- **门闩回归通过。** `R/.github/workflows/ui-parity-fix.yml:65`、`:99` 接入覆盖层和共享测试。基底 `W/design-preview/src/wasmJsTest/kotlin/io/github/chenming0v0/oreach/preview/` 下 `ComposeRootStateFixture.kt:39`、`:59`、`:78` 与 `ComposeRootStateRegressionTest.kt:53`、`:64`、`:73`、`:82`、`:98`，结合 `R/.github/ui-parity/install-fixtures.py:46`、`:64`、`:73` 静态核对，两个文件哈希与 `B:636`、`:637` 一致。同一根先见空态，槽 `0/1` 第一批同为 2 台且忙、初始化挂起，第二批同为 4 台且非忙、初始化完成。默认用例见「进入桌面」后用语义动作返回列表，按设备名加「在线」核两行；提前用语义动作点「设置」的用例在两批后仍见「常规」、不见「进入桌面」，再能回列表。两条结果是 `E/build/test-results/wasmJsBrowserTest/TEST-wasmJsBrowserTest.io.github.chenming0v0.oreach.preview.ComposeRootStateRegressionTest.xml:5`、`:6`。
- **浏览器独立证据。** `R/.github/ui-parity/parity-overlays.spec.mjs:28` 对应 `Q/results.json:3220`、`:3234`；`O/preview-state-history.json:1` 的序号 `3→15→19` 两槽均达到 `0→2→4` 台，抓图序号 `31`（`O/desktop-initial-device-comparison.json:28`）两槽就绪。普通采集中第一批齐时 Tailnet 已初始化，挂起条件由上条门闩用例证明。`O/desktop-initial-device-reference.aria.yml:21`／正式 `:23` 均为「演示工作站」，`:24`／`:26` 均为「进入桌面」；`O/interactions.jsonl:7`、`:8` 是就绪后真正点回「全部设备」，用例断言绑定栏消失且工作站仍在列表。

## 外壳及四主页

| 区域／类别 | 原型和正式定位 | 同版覆盖 |
| --- | --- | --- |
| 侧栏与标题栏 · 布局／入口 | `P/js/desktop-shell.js:38`、`:47`、`:60`、`:68`、`P/css/desktop.css:20`、`:91`、`:208`；`F/desktop/DesktopShell.kt:114`、`:191`、`:230`、`:281`、`:332`。 | 实看浅色窄窗协助组整窗，以及宽窄深浅服务器顶栏区域。32/32 双侧均有三组侧栏、全部设备、开始协助、收藏设备、设置和四个具名顶栏业务入口；正式另有三个具名窗口按钮。导航地标缺失另列，实际窗口行为归原生取证。 |
| 顶栏菜单、通知 · 入口／交互 | `P/js/desktop-shell.js:118`、`:153`、`:178`，`P/js/app.js:319`、`:330`、`P/css/desktop.css:807`；`F/desktop/DesktopShell.kt:97`、`F/desktop/DesktopPopovers.kt:59`、`:190`、`:236`，`F/desktop/DesktopComponents.kt:532`。 | `N/desktop-menu-reference.aria.yml:40`／正式 `:41` 起七项等序；`N/interactions.jsonl:4` 至 `:13` 有开通知、外点、开菜单、外点、开副屏的可信点按，后续状态无旧层。`R/.github/ui-parity/parity-scenes.spec.mjs:188` 的外点后立即断言针对原型，正式外点处理和 Esc 可由源码定位，采集没有单独断言正式外点后的即时状态。通知内容数据差另列。 |
| 全部设备 · 页面结构 | `P/js/desktop-pages.js:67`、`:80`、`:86`、`P/css/desktop.css:485`、`:526`、`P/注意事项.md:185`、`:190`；`F/desktop/DesktopDevicesPage.kt:52`、`:63`、`:87`、`:110`、`:157`。 | 4/4 未登录组两侧具名「全部设备」及「去登录」（例 `M(compact-Light-signed-out-devices)` 原型 ARIA `:16`、`:19`／正式 `:18`、`:20`）；4/4 成功组两侧有引导、关闭、本机、电脑 4／手机与平板 1 和设备行（`M(compact-Light-success-devices)` 原型 `:21`／正式 `:23` 起）。副屏并排图也见宽窗设备页背景，分组折叠等操作未采。 |
| 开始协助 · 页面结构／表单 | `P/js/desktop-pages.js:112`、`:129`、`:135`、`:142`，`P/css/desktop.css:567`、`:606`，`P/注意事项.md:95`；`F/desktop/DesktopAssistPage.kt:42`、`:105`、`:112`、`:132`、`:159`、`:207`。 | 8/8 两侧有伙伴 ID 输入、最近连接空态；未登录「登录后连接」，成功态空输入「连接」禁用。实看浅色窄窗上方两卡、输入与最近区，正式长设备 ID 能折行、复制位保留；「接收设置」三开关的导出语义由同组 ARIA 核定。 |
| 服务器 · 首页结构／空态 | `P/js/page-servers.js:31`、`:97`、`:106`、`P/注意事项.md:85`、`:91`；`F/desktop/DesktopServersPage.kt:47`、`:87`、`:114`、`:229`、`:275`，`F/desktop/DesktopShell.kt:302`。 | 8/8 两侧均有默认线路空卡及「去登录／查看」，下方是服务器入口。`M(desktop-Light-success-servers)` 原型 ARIA `:22`、`:28`／正式 `:24`、`:30`：正式成功态说可到设备页查询线路，桌面添加行不写「或扫码」，符合桌面规则；零候选不等于探测失败。 |
| 设置 · 首页结构／分标签 | `P/js/desktop-pages.js:173`、`:185`、`:192`、`:198`、`:204`，`P/css/desktop.css:718`、`:749`；`F/desktop/DesktopSettingsPage.kt:32`、`:54`、`:68`、`:83`、`:92`、`:106`。 | 8/8 四标签和深浅入口具名；浅色常规外观已实看。`S/interactions.jsonl:4`、`:7`、`:10` 及后一行的可信指针确认切换线路、安全、关于，`Q/results.json:3270`、`:3284` 对应通过；`S/desktop-settings-{route,safe,about}-app.aria.yml:27` 读到各页锚点，关于 `:29` 有许可入口。原型相应 ARIA 为 `:25`／`:31`／`:25`，关于许可 `:27`。系统项浏览器标为不可用；许可正文和外观切换未点验。 |
| 工作站画面与工具 · 入口／可操作语义 | `P/js/desktop-pages.js:24`、`:34`、`:42`、`:60`，`P/css/desktop.css:313`、`:335`、`:360`，`P/注意事项.md:68`；`F/desktop/DesktopDevicePage.kt:71`、`:83`、`:118`、`:128`、`:265`，`F/desktop/DesktopPopovers.kt:261`。 | 初始与独立工作站的双侧 ARIA 均有绑定栏、进入桌面、四个工具、更多工具和添加应用（`O/desktop-initial-device-reference.aria.yml:23`／正式 `:25` 起）。`D/interactions.jsonl:4`、`:5` 命中设备行，`:7`、`:8` 命中工作站「更多」，`:16`、`:17` 命中具名画面入口（`820×461`，约 16:9）；`Q/results.json:4431`、`:4445` 对应用例。证据止于入口点击。 |

## 已证实差：可单改 UI

| 差异／显著度 | 双侧定位及证据 | 可见影响 |
| --- | --- | --- |
| 侧栏导航地标 · 中 | `P/js/app.js:26` 给原生 `<nav>`；`F/desktop/DesktopShell.kt:281`、`:283` 只有遍历分组及「导航」描述。32/32 原型有 `navigation`，正式 0/32；如 `M(desktop-Dark-success-servers)` 原型 ARIA `:6`／正式 `:9` 直接列组按钮。 | 浏览器读屏无法按导航地标定位该侧栏；逐按钮仍可访问。修语义桥接，不改导航模型。 |
| 协助两张卡的子标题 · 中 | `P/js/desktop-pages.js:131`、`:135` 为 `h3`；`F/desktop/DesktopAssistPage.kt:56`、`:106` 两处为普通文本。8 组原型各导出两个子标题，正式共 0 个；例 `M(compact-Light-success-assist)` 原型 ARIA `:21`、`:29` 对正式 `:23`、`:27` 的普通文本。 | 读屏只能跳到总页标题，不能直接跳「本设备」或「远控伙伴设备」；和已修复的开关名称是两件事。 |
| 默认线路空卡色阶 · 低 | `P/css/route.css:99`、`:100`、`:107` 对 `F/theme/PrototypeRouteGlass.kt:53`、`:58` 和 `F/theme/PrototypeRouteBackground.kt:101`。本版四图连续，但同一取样带正式宽／窄平均 R 低 **11.68／10.21**。 | 首卡中下部比原型低亮，仍可看出渐变；可调背景与玻璃合成，不需要业务数据。 |
| 协助最近项图标名称 · 中，源码确证 | `P/js/desktop-pages.js:146`、`:148` 给「收藏」「删除」；`F/desktop/DesktopAssistPage.kt:183`、`:200` 用仅含图标的可点盒，`F/desktop/DesktopIcons.kt:11` 转给 `F/theme/PrototypeGlyph.kt:79`、`:82` 的无描述图标。 | 有最近记录时，两个图标动作缺名称；可各自补语义，无须改收藏逻辑。同版 8/8 最近记录为空，缺非空 ARIA 复核。 |

## 需产品、引擎或平台协同

| 项／显著度 | 双侧对照、已证状态与依赖 |
| --- | --- |
| 通知数据 · 中 | `P/js/desktop-shell.js:118`、`:123`、`P/css/desktop.css:902` 展示示例分类、消息及时间；`F/desktop/DesktopPopovers.kt:190`、`:194` 和 `F/desktop/DesktopModel.kt:579` 只汇总当前事件文案与待批数。`N/desktop-notices-reference.aria.yml:40` 对正式 `:41` 至 `:43`，当前为 0／暂无；分类、时间和已读列表需事件数据，红点几何已证。 |
| 手机扩展副屏 · 中 | `P/注意事项.md:251`、`P/js/desktop-shell.js:109`、`:201` 是扩展目标及模拟提示；`F/desktop/DesktopPopovers.kt:167`、`:178` 先关闭后走未接入反馈，经 `F/desktop/DesktopModel.kt:382`、`:583` 与 `F/integration/UiActions.kt:178`。真扩展显示及触控回传需要平台和引擎，不能以「在线」代称已可连接。 |
| 工作站工具与快速启动 · 中 | `P/js/desktop-pages.js:42`、`:237`、`:271` 演示工具和应用目录；`F/desktop/DesktopDevicePage.kt:94`、`:265`、`F/desktop/business/DesktopDeviceDialogs.kt:120`、`:144` 是观看入口与其余工具／目录未接入。`O` 可证入口及列表；工作站真实画面、文件、终端、端口、电源与应用目录须由相应能力提供。 |
| 协助及服务器首页的数据口径 · 中 | `P/js/desktop-pages.js:119`、`P/注意事项.md:205` 演示验证码与分享；`F/desktop/DesktopAssistPage.kt:84`、`:92`、`:159` 用设备 ID、复制与接收设置。本版协助 ARIA 反映实际 UI 口径，不能靠补静态验证码对齐。`P/js/page-servers.js:45`、`:83` 的实时趋势和服务健康对 `F/desktop/DesktopServersPage.kt:104`、`:130`、`:229`、`:264`，本夹具首页只证空候选与「待测速」，实值需探测或服务状态。 |
| 原生窗口及设置能力 · 中 | `P/js/desktop-shell.js:47`、`P/js/desktop-pages.js:185`、`:192`、`:198` 的原型控件对 `F/desktop/DesktopShell.kt:191`、`:230`、`F/desktop/DesktopSettingsPage.kt:54`、`:106`。`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:126` 与同目录 `settings/WindowsSystemSettings.kt:63`、`:69` 有原生窗口操作及系统读写接线；浏览器通道只证界面。自动更新、部分线路及安全配置需相应产品能力。 |

## 缺证

| 未覆盖项／显著度 | 双侧入口和需要补采的状态 |
| --- | --- |
| 默认落页边态 · 中 | `P/js/desktop-shell.js:17` 对 `F/desktop/DesktopModel.kt:412`。同版只证空→两批设备及显式导航；缺所有设备离线、仅 Tailnet、初始化后持续为空再出现设备的落页。 |
| 监听及最近项操作 · 中 | `P/js/desktop-pages.js:131`、`:142`、`:303` 对 `F/desktop/DesktopAssistPage.kt:61`、`:132`、`:175`、`F/desktop/business/DesktopApprovalDialogs.kt:75`、`:88`。缺三只已具名开关的实际切换及对应状态变化、Tailnet 控件实出、非空最近项回填与图标 ARIA；收藏只证侧栏入口。 |
| 通知、副屏及菜单行为 · 中 | `P/js/desktop-shell.js:104`、`:118`、`:153`、`P/js/app.js:325` 对 `F/desktop/DesktopPopovers.kt:66`、`:144`、`:167`、`:178`、`:190`、`:236`、`F/desktop/DesktopShell.kt:98`。`N` 末条是打开副屏；缺在线或无手机分支、在线行／布局方向点击后收层且有反馈、非空通知和正数待批。菜单项与 Esc 没有本区动作，窄窗浅色未验证弹出锚点。 |
| 窄窗工具与快速启动 · 中 | `P/js/desktop-pages.js:215`、`:229`、`:237`、`P/css/shell.css:289` 对 `F/desktop/DesktopModals.kt:98`、`F/desktop/business/DesktopDeviceDialogs.kt:111`、`:114`、`:144`。缺窄窗工具正文滚动时关闭位保留、禁用项点按无动作、不支持工具反馈及添加应用弹窗；当前只有宽窗打开、置灰及关闭。 |
| 主页交互与其他视觉状态 · 中 | `P/js/app.js:69`、`P/js/desktop-shell.js:197`、`P/js/desktop-pages.js:80`、`:190`、`:293`、`P/js/page-servers.js:45` 对 `F/desktop/DesktopShell.kt:125`、`:342`、`F/desktop/DesktopDevicesPage.kt:52`、`:82`、`F/desktop/DesktopSettingsPage.kt:96`、`:184`、`F/desktop/DesktopServersPage.kt:129`。缺侧栏／设备组折叠、长列表续页、滚动回访、引导条操作、主题实际切换、许可内容和非空默认线路首页；未登录空卡只做本版日志核验。 |
| 原生与连续时序 · 中 | `P/js/desktop-shell.js:47`、`P/css/route.css:36`、`P/css/motion.css:281` 对 `F/desktop/DesktopShell.kt:191`、`:230`、`F/theme/PrototypeRouteBackground.kt:92`、`F/theme/PrototypeModal.kt:86`、`F/theme/PrototypeSegmentGlow.kt:11`。缺 Windows 实际 DPI、拖拽、窗口控制、系统设置反馈及真实副屏；截图元数据为 `motion=still`，未采背景、弹层和外观选中项的连续动画。 |

FAIL
