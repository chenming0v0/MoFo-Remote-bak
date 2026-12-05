# 490 · 475 桌面外壳与主页独立复验

**结论：FAIL。** 宽窄两色的已登录服务器空卡灰带消失；更多工具已导出一个具名 `dialog` 和独立禁用项，分隔线左端修复；工作站默认落页、两批异步更新、提前选「设置」和通知红点均有同版证据。侧栏地标、协助开关命名、设置蓝晕、分隔右端等仍有实差，副屏在线点击反馈仍缺关键取证。

## 版本与证据范围

- 正式提交 `8c5bfd2016cb7e2e577b431453ef59eb27e9542b`，[Actions 46829256418 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46829256418/attempts/1)，组合根 `e3c7d883ea30aec3f007ead8bfa3321b3f582253`，预览基底 `4e97b20dea7edca5799431a733cb6201f9bbd423`。排查只到桌面工作站画面入口、设备菜单及服务器／账号入口；不复判设备详情、选线或认证子流程。
- 路径简称：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`；`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)`；`R` = `W/.temp/agent-worktrees/oreach-ui-parity-fix`；`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`；`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46829256418`；`Q` = `E/qa/test-results`；`B` = `E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json`；`M(组名)` = `Q/parity-matrix-<组名>`。
- 补证目录均在 `Q`：`O` = `parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation`；`N` = `parity-scenes-desktop-notices-and-menu`；`S` = `parity-overlays-desktop-settings-secondary-tabs`；`D` = `parity-scenes-desktop-device-official-workstation`；`C` = `parity-overlays-desktop-mo-8223f--only-outside-taps-close-it`（仅动作）。
- `B:4`、`:650`、`:837`、`:844`、`:951` 与本轮来源相符。编译前共享清单（`E/build/diagnostics/shared-source-before.json:2`）与 `B` 一致，`commonMain` **183/183** 与固定 Git blob 字节哈希一致，紧凑排序 JSON 摘要复算为 `8e1883643ca4c95043224316e124bafdefcb77ae7019089570d22949caec8388`；原型依赖 **36/36** 与 `P` 字节一致，另读 `P/注意事项.md`。正式源码、采集用例及覆盖层均以 `git show` 取固定对象。
- **32/32 主矩阵 + 9 组补图**的比较元数据与正式截图元数据同版。逐组核 PNG 结构和尺寸、双侧 ARIA、动作、DTO 及历史；左原型、右正式，单侧 1440×900／960×640。矩阵四页各 8 组：两视口 × 深浅 × 未登录／已登录；两槽 `0/1` 的设备 ID、来源和在线签名与原型相同，分别为 0 台与 4 台／2 台在线，可用候选均为 0。补图的参考 DTO 记录开页场景，具体落点看 ARIA 和动作。各组以和历史对应的 `comparison.json.final_state` 为准；`desktop-Dark-success-mine` 和 `D` 的单独 `preview-state.json` 比历史末条早，不能代替截图时刻。
- `E/build/diagnostics/build.log:113` 分发构建成功，`E/build/diagnostics/shared-tests.log:88`、`:91` 及 61 个 XML 共 **395 项无失败、错误或跳过**。Playwright `Q/results.json:5421` 为 **110 通过、1 失败**，桌面主矩阵 32/32 通过。唯一失败是手机 Tailnet 用例（`Q/results.json:124`、`:141`），`toBeEnabled` 的「连接」定位匹配两个节点，未执行到唯一控件，归连接分区，不作为桌面失败或产品禁用的证据。

**实看 8 组**（文件名均为组名加 `-pair.png`）：`M` 的 `desktop-Dark-success-servers`、`desktop-Light-success-servers`、`compact-Dark-success-servers`、`compact-Light-success-servers`、`compact-Light-success-mine`；`O` 的 `desktop-initial-device`、`desktop-device-more-tools`；`N` 的 `desktop-secondary-screen`。其余 27 组矩阵与 6 组补图只核同版元数据、ARIA、动作和 DTO；不据此判定未实看状态的排版。证据为 Compose/Wasm `DesktopRoot` 演示夹具，`real_media_evidence=false`。

## 优先复验

### 默认线路卡：四组灰带通过

原型 `P/js/page-servers.js:31`、`P/css/route.css:88`、`:106` 用连续的圆角背景模糊、半透明渐变、细噪和面板外影。正式 `F/desktop/DesktopServersPage.kt:95`、`:100`、`:114` 搭配 `F/theme/PrototypeRouteBackground.kt:101`、`:127` 的独立模糊层与圆角清除；`F/theme/PrototypeRouteGlass.kt:53`、`:74` 的新投影只画在圆角以外。四张实看图内已无上一轮横向硬断层和方形内边，保留正常的圆角描边。以下为本轮原尺寸 PNG 的局部单侧坐标，避开文字与「查看」，取 R 通道相邻行均值（0–255）：

| 样本 | 旧断层坐标 | 本轮原型 | 本轮正式 |
| --- | --- | --- | --- |
| `desktop` 深／浅 | `x=550…1040, y=324→325` | `93.60→93.81` | `85.28→85.50` |
| `compact` 深／浅 | `x=380…767, y=325→326` | `95.09→95.06` | `87.79→87.88` |

同一取样横段内，`y=275…331` 的宽窗和 `y=275…332` 的窄窗，正式最大相邻行跳变分别只有 `0.75`、`0.82`。硬灰带修复与整体偏暗分开判定；材质残差见下表。

### 更多工具：弹窗及禁用语义通过，分隔左端通过

- 原型 `P/js/app.js:118`、`P/js/desktop-pages.js:215`、`:229` 是可见标题「更多工具」的对话框，在线工作站的开机项只有置灰和 `noop`；`O/desktop-device-more-tools-reference.aria.yml:32` 导出未命名 `dialog`，`:39` 的开机按钮无禁用标记。固定 `F/theme/PrototypeModal.kt:100`、`:115`、`F/desktop/DesktopModals.kt:109` 使遮罩／空白只接指针、面板用标题命名；`F/desktop/business/DesktopDeviceDialogs.kt:111`、`:114` 的禁用行不接点击，并导出按钮角色和名称。`O/desktop-device-more-tools-app.aria.yml:34` 现为单一 `dialog "更多工具"`，`:36` 至 `:43` 为七项和关闭，`:41` 是独立 `button "远程开机" [disabled]`，旧的两层伪汇总按钮消失。实看七项顺序、置灰项、底部关闭和图标下分隔左端对应；分隔的右端仍短。
- `O/interactions.jsonl:2`、`:3` 为打开更多工具，`:5`、`:6` 为具名弹窗内「关闭」的可信 Canvas 指针；随后 `:7`、`:8` 可切回「全部设备」。同一宿主另有宽窗面板空白 `(542,252)` 保持、遮罩 `(255,450.5)` 收起的真实点按（`C/interactions.jsonl:4`、`:5`；`R/.github/ui-parity/parity-overlays.spec.mjs:11`；`Q/results.json:3189`、`:3203`），这是公共弹窗命中证据，不替代更多工具的窄窗滚动或禁用点按。

### 异步默认导航：两条共享根用例通过

原型无显式视图时取第一台在线、否则第一台可见，主动切页写入 `dview`（`P/js/desktop-shell.js:17`、`:30`、`:193`）。正式 `DesktopRoot` 记住一个 `DesktopModel`，收集快照并投影；先暂呈「全部设备」，在 `account.loaded && !account.busy` 后按官方／自有／Tailnet 的可见设备顺序优先在线；显式设页通过同一个 setter 锁住初始决策（`F/desktop/DesktopApp.kt:20`、`:28`；`F/desktop/DesktopModel.kt:297`、`:412`；`F/integration/UiModelProjection.kt:20`；`F/desktop/DesktopShell.kt:449`）。

`R/.github/workflows/ui-parity-fix.yml:65`、`:99` 对应云端覆盖与共享测试。取预览基底中 `W/design-preview/src/wasmJsTest/kotlin/io/github/chenming0v0/oreach/preview/` 下的 `ComposeRootStateRegressionTest.kt` 和 `ComposeRootStateFixture.kt`，静态重建 `R/.github/ui-parity/install-fixtures.py:46` 的覆盖，二者哈希与 `B:635`、`:634` 相符。`E/build/test-results/wasmJsBrowserTest/TEST-wasmJsBrowserTest.io.github.chenming0v0.oreach.preview.ComposeRootStateRegressionTest.xml:2` 记录 3 项全通过，本区取 `:5`、`:6`：

| 同版回归 | 门闩／同一对槽 | 页面断言 |
| --- | --- | --- |
| `desktopRootPropagatesTwoAsyncUpdatesAfterFirstComposition` | 正式根只挂载一次。先扣住 `info` 并看到空态；放开后，先交付家庭账号，官方和 Tailnet 初始化继续挂起，槽 `0/1` 均为 2 台、忙、初始化未完成；放开余下两门后，同一对槽均为 4 台、非忙、初始化已完成。基底测试 `:53`、`:64`、`:73`、`:82`、`:104`；夹具 `:39`、`:59`、`:78`。 | 第一批在列表只见家庭主机；第二批先命中「进入桌面」，再真点「全部设备」，以「设备名＋在线」断言两条列表行，排除侧栏同名误命中（覆盖层 `:65`、`:70`；基底测试 `:98`）。 |
| `desktopRootKeepsNavigationChosenBeforeDevicesArrive` | 同一根和两批门闩。释放 `info` 前使用 `performClick()` 点「设置」（覆盖层 `:55`、`:62`），不直写页面模型。 | 两批都仍有「常规」，第二批没有「进入桌面」；主动返回「全部设备」后两条设备行可用（覆盖层 `:65`、`:70`）。 |

独立 Playwright `R/.github/ui-parity/parity-overlays.spec.mjs:28` 通过（`Q/results.json:3229`、`:3243`）：`O/preview-state-history.json:1` 的序号 `3→14→18` 两槽同为 `0→2→4` 台，序号 `28` 截图时两槽就绪；`O/desktop-initial-device-comparison.json:28` 和双侧 ARIA 的 `:23`／`:21` 核定「演示工作站」。`O/interactions.jsonl:7`、`:8` 证明就绪后真点「全部设备」，用例断言绑定栏离开而工作站仍在列表。普通采集中的 Tailnet 初始化已在第一批前完成，不能替代门闩测试的挂起场景。

## 外壳、菜单与各页

| 区域 | 双侧实现 | 本轮证据 |
| --- | --- | --- |
| 标题栏、侧栏和通知红点 | `P/js/desktop-shell.js:38`、`:47`、`:60`、`:68`，`P/css/desktop.css:20`、`:52`、`:91`；`F/desktop/DesktopShell.kt:114`、`:191`、`:213`、`:230`、`:281`、`:332`。 | 实看宽窄的四业务图标、头像、三组侧栏及底部设置；32/32 双侧主导航和四业务按钮具名，正式另有三个窗口控件名。四张服务器图的铃铛右上均有红点，双侧主色 `#FF5147`，本地边界宽窗 `x=1173…1179`、窄窗 `x=693…699`，均为 `y=14…20`。`N/interactions.jsonl:3` 另记录正式点位 `7×7`；原型和正式都无显示条件，即使 `N/desktop-notices-app.aria.yml:41` 是 `0` 也常显，不表示未读数。 |
| 菜单、通知和工作站「更多」 | `P/js/desktop-shell.js:118`、`:153`、`:169`、`:178`，`P/js/app.js:319`，`P/css/desktop.css:807`；`F/desktop/DesktopPopovers.kt:59`、`:190`、`:236`、`:261`，`F/desktop/DesktopShell.kt:97`、`:152`，`F/desktop/DesktopComponents.kt:532`。 | `N/desktop-menu-app.aria.yml:40`、原型 `:39` 开始的七个按钮顺序一致，无伪遮罩按钮。`N/interactions.jsonl:5`、`:6`、`:9`、`:10`、`:13` 确认依次开通知、外点、开菜单、外点、开副屏；后续 ARIA 没残留前层条目（`Q/results.json:4540`、`:4554`）。普通菜单项的先关闭、Esc 与 36dp 底部反馈来自源码。本区只核 `D/interactions.jsonl:7`、`:8`、`:10`、`:11` 的「更多」及设备详情入口命中。 |
| 手机作副屏 | `P/js/desktop-shell.js:104`、`:201`，`P/js/app.js:325`，`P/css/desktop.css:857`，`P/注意事项.md:251`；`F/desktop/DesktopPopovers.kt:144`、`:167`、`:171`，`F/desktop/DesktopModel.kt:382`、`:583`，`F/integration/UiActions.kt:178`。 | `N/desktop-secondary-screen-pair.png` 锚点、宽度与不压暗底层对上；双侧都是离线演示手机、在线区空。正式 ARIA `:40` 读手机离线静态行、`:41` 读「布局方向」；原型 `:41`、`:42` 是「可连接设备」空态及无业务动作的离线按钮。正式明确未接入；在线项或布局方向点击先清 `popover` 再走 Toast 是固定源码路径，本轮 `N/interactions.jsonl:12`、`:13` 只证顶栏打开。 |
| 全部设备 | `P/js/desktop-pages.js:67`、`:86`，`P/css/desktop.css:485`、`:526`，`P/注意事项.md:183`；`F/desktop/DesktopDevicesPage.kt:52`、`:87`、`:132`、`:157`。 | 正式与原型的未登录 4 组 ARIA 均有「去登录」；成功 4 组有引导条、关闭、电脑／手机分组、本机、设备行和行尾入口；可对 `M(compact-Light-success-devices)` 双侧 ARIA `:23`／`:21`。`N` 的副屏图背景还实见宽窗列表。 |
| 工作站入口 | `P/js/desktop-pages.js:24`、`:34`、`:42`、`:60`，`P/css/desktop.css:313`、`:335`、`:360`、`:459`，`P/注意事项.md:68`；`F/desktop/DesktopDevicePage.kt:71`、`:83`、`:118`、`:128`、`:160`、`:278`。 | 初始并排图有绑定栏、16:9 画面、四工具、更多工具、快速启动虚线空卡。未悬停时 `O/desktop-initial-device-app.aria.yml:26`／原型 `:24` 均为「进入桌面」；`D/desktop-device-official-workstation-app.aria.yml:26` 和 `D/interactions.jsonl:16`、`:17` 独立证明真实点击命中画面入口。 |
| 开始协助与收藏入口 | `P/js/desktop-pages.js:112`、`:134`、`:157`、`:303`，`P/css/desktop.css:566`、`:636`，`P/注意事项.md:95`；`F/desktop/DesktopAssistPage.kt:42`、`:103`、`:120`、`:130`、`:188`，`F/desktop/DesktopDevicesPage.kt:257`。 | 8/8 双侧有伙伴 ID 字段、最近连接空态；未登录「登录后连接」，已登录空输入「连接」禁用。`M(compact-Light-success-assist)` 正式 ARIA `:23` 至 `:35` 有本机 ID、复制、停止监听和零请求，同时暴露无名开关。已知宽窄页面语义，不据此认定窄窗首屏高度；收藏页只有侧栏入口与固定代码，无桌面非空场景。 |
| 服务器首页 | `P/js/page-servers.js:31`、`:59`、`:83`、`:97`，`P/注意事项.md:85`、`:91`；`F/desktop/DesktopServersPage.kt:47`、`:87`、`:188`、`:229`、`:275`，`F/desktop/DesktopShell.kt:302`，`F/integration/UiProjection.kt:87`。 | 8/8 双侧空卡有「去登录」或「查看」。成功态正式空文案「连接设备前，可在设备页查询并选择线路」，侧栏「待选设备」，与无候选 DTO 一致；桌面添加行只提示 TUI 地址和指纹，符合桌面不写扫码的规则。四张已登录图另验材质；账号与线路弹窗正文不在本区。 |
| 设置主页 | `P/js/desktop-pages.js:173`、`:185`、`:192`、`:198`、`:204`，`P/css/desktop.css:718`、`:749`；`F/desktop/DesktopSettingsPage.kt:35`、`:54`、`:68`、`:83`、`:92`、`:107`。 | 浅色窄窗实见四标签、常规五行及外观分段；浏览器系统行正确提示不可用。`S/interactions.jsonl:4`、`:7`、`:10` 点击线路、安全、关于（下一行是可信指针）；用例通过（`R/.github/ui-parity/parity-overlays.spec.mjs:52`，`Q/results.json:3279`、`:3293`），三页 ARIA `:27` 各读对应默认线路、「始终开启」和实际版本，关于 `:29` 有许可入口。此三页只核切换及语义。 |

## 实差：可仅改 UI（6 项）

| 位置／严重度 | 原型与固定实现 | 同版证据及影响 |
| --- | --- | --- |
| 侧栏地标 · 中 | `P/js/app.js:26` 为 `<nav>`；`F/desktop/DesktopShell.kt:281`、`:283` 只有遍历分组和「导航」描述。 | 32/32 原型导出 `navigation`，正式 0/32。例 `M(desktop-Dark-success-servers)` 原型 ARIA `:6`，正式 `:9` 直接列设备组。读屏不能按导航地标跳转，逐按钮访问仍有效。UI 语义桥接。 |
| 远程协助开关名称 · 中 | `P/js/desktop-pages.js:131` 的开关标有「允许他人远程协助」；`F/desktop/DesktopAssistPage.kt:56`、`F/desktop/business/DesktopApprovalDialogs.kt:73`、`:85` 的标题与 `DSwitch` 分离，`F/theme/PrototypeSwitch.kt:35` 只输出开关角色。 | 4/4 已登录正式协助样本出现无名 `switch`。`M(compact-Light-success-assist)` 正式 ARIA `:24`、`:33`、`:35` 分别为上方和两个账号的无名开关，原型 `:23` 有名称；读屏难以区分要开哪项。只需给控件关联当前标题或账号，不改监听策略。 |
| 设置浅色蓝色外晕 · 低 | `P/css/desktop.css:796`、`P/css/motion.css:281` 给蓝块 `0 4px 12px` 蓝影；`F/desktop/DesktopSettingsPage.kt:168` 移除了轨道外层裁剪，但 `:182` 的着色 `5.dp` 阴影仍窄。 | `M(compact-Light-success-mine)` 右图贴边弱晕，左图蓝影延伸到轨道外。对齐各自轨道下沿，取选中格中段 `x=774…808`、下方第 4px（原型 `y=476`／正式 `y=481`），蓝减红均值 `19.9/2.0`。选中色、文字可保留；修外晕扩散和偏移。 |
| 更多工具分隔右端 · 低 | `P/css/components.css:78`、`:88` 的普通行从左 18px 画至右边；`F/desktop/business/DesktopDeviceDialogs.kt:113` 改为两端各 18dp。 | `O/desktop-device-more-tools-pair.png` 左端已正确到图标下，正式右侧留下约 18px 白边以外的空隙（与底色同色）。以关机上一条为例，原型 `y=620, x=528…929`，正式 `y=622, x=528…911`（单侧坐标）；`O/interactions.jsonl:5` 另记正式线宽 384。在对齐左端的基础上补到右缘即可。 |
| 服务器空卡明暗分布 · 低 | `P/css/route.css:97` 的 CSS 背景合成，对 `F/theme/PrototypeRouteBackground.kt:101`、`F/theme/PrototypeRouteGlass.kt:53` 的独立模糊和叠色。 | 四图右侧卡内中下部连续但比原型暗；以卡顶对齐，原型 `y=275…326`、正式下移 3px，同前述横段内平均 R 宽窗 `86.97/76.94`、窄窗 `87.79/79.26`。属连续材质色阶，和已修复的硬灰带不是一项，不改数据。 |
| 副屏说明句数 · 低 | `P/注意事项.md:7`、`:251`、`P/js/desktop-shell.js:111` 是一句解释；`F/desktop/DesktopPopovers.kt:147` 把用途、未接入分成两句。 | `N/desktop-secondary-screen-pair.png` 和双侧 ARIA `:40` 可见。可以合为一句并保留未接入事实，不依赖副屏引擎实现。 |

## 能力依赖（7 项，非单改 UI）

| 项／严重度 | 双侧差异、证据与依赖 |
| --- | --- |
| 通知数据 · 中 | `P/js/desktop-shell.js:118`、`P/css/desktop.css:902` 有分类图标、消息和时间；`F/desktop/DesktopPopovers.kt:190` 与 `F/desktop/DesktopModel.kt:579` 用现有事件去重文案与待批数，没有通知分类、时间或已读列表。`N/desktop-notices-reference.aria.yml:39` 对正式 `:40` 至 `:42`；需通知模型，保留红点核对结论。 |
| 手机扩展副屏 · 中 | `P/js/desktop-shell.js:104`、`:201` 是模拟在线连接，规则 `P/注意事项.md:251` 要同账号触控扩展。`F/desktop/DesktopPopovers.kt:144`、`:171`、`F/integration/UiActions.kt:178` 只有在线分组与未接入回执；当前图只见离线手机，真正扩展显示与触控回传需平台和引擎。 |
| 设备身份与动态状态 · 中 | `P/js/desktop-shell.js:73`、`P/js/desktop-pages.js:24`、`:67` 可演示多来源、最近在线、实时画面和被控计数；`F/integration/UiModelProjection.kt:30` 按可信来源投影，`F/desktop/DesktopDevicesPage.kt:87` 将未知平台归其他组，`F/desktop/DesktopModel.kt:494` 只计已核实状态，`F/desktop/DesktopDevicePage.kt:118`、`:133` 依据在线、协助能力和当前控制态示图或提示。`O` 与设备矩阵只证演示数据／占位画面；需设备元数据、跨来源身份与真实画面能力。 |
| 工具与快速启动 · 中 | `P/js/desktop-pages.js:237`、`:271` 演示应用添加及工具路径；`F/desktop/DesktopDevicePage.kt:94`、`:265` 和 `F/desktop/business/DesktopDeviceDialogs.kt:120`、`:144` 有观看入口，其他工具／应用目录提示未接入。`O` 证入口与列表；真实文件、终端、端口、电源及远端应用目录需能力支持。 |
| 协助凭据及收藏归属 · 中 | `P/注意事项.md:95`、`:205`、`P/js/desktop-pages.js:119`、`:251` 演示验证码、刷新与分享；`F/desktop/DesktopAssistPage.kt:76`、`:103`、`:157` 和 `F/desktop/business/DesktopLibraryDialogs.kt:31` 走设备 ID、账号、监听和审批；收藏按账号登记。成功协助 ARIA 显示实际入口而无验证码行；凭据机制、跨服及授权不靠补静态文本对齐。 |
| 线路与服务健康 · 中 | `P/js/page-servers.js:31`、`:83` 演示实时趋势及「仅打洞／中继可用／离线」；`F/integration/UiModelProjection.kt:9`、`F/desktop/DesktopServersPage.kt:104`、`:229` 根据注册、服务提示、候选和有效探测决定文案。成功态只见「待测速」及零候选，不凭已登录判断探活或探测延迟。 |
| 系统设置与窗口 · 中 | `P/js/desktop-pages.js:185`、`:192`、`:198` 和 `P/js/desktop-shell.js:47` 的开关及 Windows 窗口为原型；`F/desktop/DesktopSettingsPage.kt:54`、`:107` 如实显示不可用，`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:123` 已接原生窗口操作，`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:63` 已接系统读写。自动更新、周期测速、中继及安全策略仍需产品能力；浏览器静帧只证界面。 |

## 缺证（5 组）

1. **启动边态与列表操作（中）。** 缺全离线、仅 Tailnet、加载结束仍无设备之后的默认落点，以及侧栏／设备分组折叠、长列表续页、按页滚动回访、引导条关闭与「如何添加设备」实际动作。矩阵只有 0 或 4 台；对照 `P/js/desktop-shell.js:17`、`:197`、`P/js/app.js:69`、`P/js/desktop-pages.js:80`、`:293`，`F/desktop/DesktopModel.kt:412`、`F/desktop/DesktopShell.kt:125`、`:342` 和 `F/desktop/DesktopDevicesPage.kt:52`、`:82`。
2. **菜单、通知和副屏动作（中）。** `N/interactions.jsonl:12`、`:13` 到副屏打开即止；缺在线项／「布局方向」点击后同时见收层与回执、无手机分支、非空通知和正数待批。普通菜单项、Esc、标题悬停及浅色窄窗锚点也未实测。对照 `P/js/desktop-shell.js:104`、`:153`、`P/js/app.js:319`，`F/desktop/DesktopPopovers.kt:144`、`:178`、`:190`、`:236` 与 `F/desktop/DesktopShell.kt:97`、`:256`。
3. **工作站工具与快速启动（中）。** 缺窄窗工具正文可滚而关闭位固定、禁用项点击无业务动作、不可用工具反馈和添加应用弹窗。当前仅宽窗打开／关闭及源码门控。对照 `P/js/desktop-pages.js:215`、`:237`、`P/css/shell.css:289`，`F/desktop/DesktopModals.kt:97`、`F/desktop/business/DesktopDeviceDialogs.kt:111`、`:144`。
4. **主页状态与操作（中）。** 窄窗协助输入／最近区首屏、开启监听、非空最近回填、收藏页与添加、实际外观切换及许可正文未验证；未实看未登录玻璃，服务器首页无非空默认线路场景。`P/js/desktop-pages.js:112`、`:157`、`:190`、`P/js/page-servers.js:31` 对照 `F/desktop/DesktopAssistPage.kt:120`、`:173`、`F/desktop/DesktopDevicesPage.kt:257`、`F/desktop/DesktopSettingsPage.kt:98`、`:186`、`F/desktop/DesktopServersPage.kt:87`。源码还显示最近项的星标／删除及收藏页取消没有给图标动作传名称（原型 `P/js/desktop-pages.js:146`、`:164`；正式 `F/desktop/DesktopAssistPage.kt:181`、`:198`、`F/desktop/DesktopDevicesPage.kt:295`、`F/desktop/DesktopComponents.kt:282`、`F/theme/PrototypeGlyph.kt:79`），待非空状态用 ARIA 独立核定。
5. **原生与时序（中）。** 缺真机 DPI、标题栏拖拽、最小化／还原／关闭、系统设置成功及失败反馈、真实工作站画面／授权和原生副屏。背景平移、弹窗及选中项的连续动画亦没有同版时序证据。对照 `P/js/desktop-shell.js:47`、`P/css/route.css:36`、`P/css/motion.css:143` 与 `F/desktop/DesktopShell.kt:191`、`:230`、`F/theme/PrototypeRouteBackground.kt:92`、`F/theme/PrototypeModal.kt:86`；原生接线见 `R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:123`。静帧的 URL 带 `motion=still`，不能代验证动效或媒体。

FAIL
