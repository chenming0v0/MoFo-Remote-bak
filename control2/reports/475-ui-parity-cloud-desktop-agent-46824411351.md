# 475 · 桌面外壳、主页、设备首页与设置独立复验

**结论：FAIL。** 两条桌面共享根回归均通过；工作站画面的「进入桌面」未悬停时已具名，副屏在线项先收起再反馈的路径已接上。宽窄、深浅的四张已登录服务器页仍能看见玻璃内的矩形灰带；侧栏地标、更多工具的弹窗／置灰行语义与分隔、浅色设置的选中外晕仍有实差。在线副屏点击反馈、桌面收藏及原生窗口等关键状态缺少同版实证。

## 版本与覆盖

- 正式提交 `0dd46d98de7f4d3bf05fc26deea8a1810b1ed028`，[Actions 46824411351 · attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46824411351/attempts/1)。组合根 `26f8ed5e1b755590396419755c06aa63ce54fc5a`，预览基底 `4e97b20dea7edca5799431a733cb6201f9bbd423`。正式源码及覆盖层均从固定提交 `git show` 读取，旧报告仅用于定位。审查到各入口为止，连接选线、认证和远控会话子页不纳入本区判定。
- 路径缩写：`P` = `C:/Users/HEI/Desktop/MoFo-Remote(3)`，`W` = `C:/Users/HEI/Desktop/MoFo-Remote(2)`，`R` = `W/.temp/agent-worktrees/oreach-ui-parity-fix`，`F` = `R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui`，`E` = `C:/Users/HEI/.fastctx/world/conversations/codex-17abbbcc/scratch/ui-parity-review-46824411351`，`Q` = `E/qa/test-results`。`B` 指 `E/build/dist/wasmJs/productionExecutable/BUILD-INFO.json`；`M(<组名>)` 指 `Q/parity-matrix-<组名>`。
- 补证目录：`O` = `Q/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation`，`N` = `Q/parity-scenes-desktop-notices-and-menu`，`S` = `Q/parity-overlays-desktop-settings-secondary-tabs`，`D` = `Q/parity-scenes-desktop-device-official-workstation`，`H` = `Q/parity-scenes-desktop-device-official-phone`。下文组名对应目录内同名前缀文件。
- `B:4`、`:650`、`:844`、`:951` 与 `E/build/diagnostics/shared-source-before.json:2` 对得上。逐文件校验：`commonMain` **183/183** 与固定 Git blob 字节一致，摘要 `464b47277efd23cefc942c197de77e249cbde1521a9a4ac5747dd62beee8acbc` 复算一致；原型依赖 **36/36** 与 `P` 字节一致，另读 `P/注意事项.md`。`E/build/diagnostics/build.log:113` 构建成功；`Q/results.json:5335` 记录 Playwright 109 通过、0 失败，桌面主矩阵 32/32。共享 Wasm 浏览器 XML 共 395 项、0 失败／错误／跳过（`E/build/diagnostics/shared-tests.log:88`、`:91`）。这些是执行结果，视觉结论另判。
- **32/32 主矩阵**：`desktop`／`compact` × `Dark`／`Light` × `signed-out`／`success` × `devices`／`assist`／`servers`／`mine`。逐组核 `comparison.json` 与 `app.metadata.json` 的提交、组合根、run、attempt、主题、视口、场景、共享摘要及原型清单；四份 PNG 结构与尺寸、双侧 ARIA、DTO／历史均在。单侧 1440×900／960×640，并排 2880×900／1920×640，左原型右正式。每组原型与正式槽 `0`、`1` 的设备 ID、来源、在线签名一致：未登录 0 台，已登录 4 台远端设备、2 台在线；均为零条可用候选夹具。矩阵脚本先等就绪再切页（`R/.github/ui-parity/parity-matrix.spec.mjs:7`）。
- **10 组补证**也对上版本、视口／主题和设备签名：`O` 的初始工作站和更多工具，`N` 的通知／菜单／副屏，`S` 的线路／安全／关于，`D`、`H` 的工作站和离线手机主页面。补证的原型 DTO `scene` 是开页入口 `devices` 或 `mine`，具体落点以动作及双侧 ARIA 复核。`D/desktop-device-official-workstation-comparison.json:28` 在序号 49 抓取，两槽各有 4 台且账号忙；该组用于设备入口，已就绪的默认落页使用 `O` 的独立捕获。另只用 `D/desktop-device-info-app.aria.yml:34` 确认设备菜单落点。以上均为 Compose/Wasm `DesktopRoot` 演示夹具，`real_media_evidence=false`。

**实际打开 8 组并排图**（组名加 `-pair.png`）：

| 目录 | 实看组 | 检查点 |
| --- | --- | --- |
| `M`，宽窗 | `desktop-Dark-success-servers`、`desktop-Light-success-servers` | 深浅玻璃内边、首页空态及侧栏 |
| `M`，窄窗 | `compact-Dark-success-servers`、`compact-Light-success-servers` | 640 高度下的玻璃断层及内容布局 |
| `M`，窄窗 | `compact-Light-success-mine` | 常规页签、外观选中块、底部设置导航 |
| `O`、`N`，宽窗 | `desktop-initial-device`、`desktop-device-more-tools`、`desktop-secondary-screen` | 启动落页、设备工具及副屏锚点 |

其余 27 组矩阵和 7 组补证只读元数据、ARIA、DTO 和动作／结果日志。未实看四组未登录服务器、余下常规设置、协助／全部设备专组；通知、主菜单、两份独立设备页、三个设置次级页签也不作视觉通过。

## 异步根与两种导航（D04）

原型无显式页时选第一台在线，全部离线取第一台可见；主动切页写入当前视图（`P/js/desktop-shell.js:17`、`:30`、`:193`）。正式根记住同一 `DesktopModel`，收集运行时状态并通过 `SideEffect` 应用；先以「全部设备」暂呈，`loaded && !busy` 且取到设备才定默认页，来源排序官方／自建／Tailnet，优先在线。主动设页（即使再点「全部设备」）会锁定初始决策，后续快照不会抢页（`F/desktop/DesktopApp.kt:20`、`:28`；`F/desktop/DesktopModel.kt:297`、`:412`；`F/integration/UiModelProjection.kt:20`；`F/desktop/DesktopShell.kt:449`）。

**两条实际共享根用例已通过。** `R/.github/workflows/ui-parity-fix.yml:65` 在云端安装固定覆盖层，`:99` 运行 `wasmJsBrowserTest`。用 `git show` 读取预览基底的 `W/design-preview/src/wasmJsTest/kotlin/io/github/chenming0v0/oreach/preview/ComposeRootStateRegressionTest.kt` 与 `ComposeRootStateFixture.kt`，静态重建 `R/.github/ui-parity/install-fixtures.py:46` 的覆盖结果；两文件 SHA‑256 与 `B:635`、`:634` 一致。测试 XML 在 `E/build/test-results/wasmJsBrowserTest/TEST-wasmJsBrowserTest.io.github.chenming0v0.oreach.preview.ComposeRootStateRegressionTest.xml`，`:2` 明列 3 项、0 失败／跳过，本区取 `:5`、`:6` 的桌面记录。

| 实测用例 | 两批挂起与同一对槽 | 页面断言及结论 |
| --- | --- | --- |
| `desktopRootPropagatesTwoAsyncUpdatesAfterFirstComposition`（XML `:5`） | 正式 `DesktopRoot` 只挂载一次。先卡住 `info`，看到空态且账号、初始化未请求；放开 `info` 后家庭账号请求与 Tailnet 初始化挂起。先放家庭账号，官方账号与初始化仍扣住：槽 `0`／`1` 均为家庭账号、2 台、忙、初始化未完成。再放官方与初始化，同一对槽均为官方＋自建、4 台、非忙、初始化完成。基底测试 `:53`、`:64`、`:82`、`:104`；夹具 `:16`、`:39`、`:59`、`:78`。 | 第一批在列表查到家庭主机在线，工作站不在。第二批**先查「进入桌面」语义存在**，再实际点「全部设备」并按「设备名＋在线」查两行；默认详情与列表各在自己的页面断言，不用侧栏同名节点过关。覆盖层 `:65`、`:70`；基底测试 `:89`、`:98`。 |
| `desktopRootKeepsNavigationChosenBeforeDevicesArrive`（XML `:6`） | 同一套门闩、正式根与两槽条件。在放开 `info` 前，由 Compose 语义 `performClick()` 真点「设置」，不直写页模型。覆盖层 `:55`、`:62`。 | 第一批查到「常规」；第二批到齐后仍有「常规」，没有「进入桌面」。再主动点「全部设备」，家庭主机与工作站两行均可访问。覆盖层 `:67`、`:73`；基底测试 `:89`。提前主动导航未被两批更新覆盖。 |

**独立的 Playwright 落页／指针证据。** `O/preview-state-history.json` 中两槽在 `sequence=3` 同为 0 台，`15` 同为 2 台／1 在线／忙，`19` 同为 4 台／2 在线／不忙；普通浏览历史不等同于门闩测试的早期账号和初始化顺序。`O/desktop-initial-device-comparison.json:28` 捕获在序号 25，左右实际都是「演示工作站」；`O/interactions.jsonl:2`、`:5`、`:7` 分别发出更多工具、关闭、全部设备点击，`:3`、`:6`、`:8` 记录可信 Canvas 指针。`R/.github/ui-parity/parity-overlays.spec.mjs:10` 用例通过（`Q/results.json:3140`），末尾绑定栏退出、工作站设备仍在。这里证实就绪后主动切回列表；全部离线回退、仅 Tailnet 或空列表后才首次收到设备未单独取证。

## 页面及入口核对

| 区域 | 原型与固定实现 | 本轮证据与判定 |
| --- | --- | --- |
| 外壳与全部设备（D01、D02、D07–D10、D13、D15、D41） | `P/js/desktop-shell.js:38`、`:57`、`:68`；`P/css/desktop.css:20`、`:91`、`:234`；`P/js/desktop-pages.js:67`、`:86`；`P/js/app.js:69`。`F/desktop/DesktopShell.kt:114`、`:191`、`:213`、`:230`、`:256`、`:281`；`F/desktop/DesktopDevicesPage.kt:52`、`:132`、`:157`。 | 两种尺寸实看样本都有标题栏、侧栏三组及底部设置，成功态头像和通知常显红点对应；红点不是未读数。32/32 双侧四个顶栏业务按钮、五个业务导航按钮及当前页标题具名；正式三原生窗口入口也均具名。全部设备的 ARIA 核未登录「去登录」与登录后引导条、电脑／手机分组、本机、设备行及行尾详情；成功态另见副屏图后景。导航地标仍有实差。 |
| 主菜单、通知与设备菜单（D05、D06、D09、D23） | `P/js/desktop-shell.js:118`、`:153`、`:169`、`:187`；`P/js/app.js:319`；`P/css/desktop.css:807`、`P/css/components.css:416`。`F/desktop/DesktopPopovers.kt:59`、`:190`、`:236`、`:261`；`F/desktop/DesktopShell.kt:97`、`:152`；`F/desktop/DesktopComponents.kt:532`。 | `N/desktop-menu-app.aria.yml:41` 对原型 `:40`：同顺序七个独立按钮，通知／副屏也无伪遮罩按钮。遮罩只接指针、不改整页底色。`N/interactions.jsonl:6`、`:10` 两次外点 `(720,868)` 后分别拍到只含下一菜单的语义，副屏实看背景保持常态。`D/interactions.jsonl:4`、`:7`、`:10`、`:13` 有工作站行→「更多」→「设备详情」→「完成」的指针动作；只验入口。主菜单普通项先收起、Esc 收起、36dp 底部 Toast 有源码，未实拍对应动作。 |
| 工作站与手机设备首页（D22、D25、D26） | `P/js/desktop-pages.js:24`、`:34`、`:42`、`:60`；`P/css/desktop.css:335`、`:360`、`:459`；`P/注意事项.md:15`、`:68`。`F/desktop/DesktopDevicePage.kt:71`、`:83`、`:118`、`:128`、`:168`、`:278`，`F/desktop/business/DesktopDeviceDialogs.kt:96`。 | 初始工作站可见标题紧邻「更多」、绑定栏、16:9 画面、四工具、透明虚线快速启动卡和圆形加号；更多工具七行顺序及底部关闭对应，分隔仍有差。`O/desktop-initial-device-app.aria.yml:26` 与原型 `:24` 都读 `button "进入桌面"`，未悬停仍成立；固定代码给在线、可协助且未被本机控制的画面独立描述。`D/desktop-device-official-workstation-app.aria.yml:26` 与 `D/interactions.jsonl:16`、`:17` 另证具名入口和实际指针命中。`H/desktop-device-official-phone-app.aria.yml:26` 读「设备离线」，两个常驻工具是禁用按钮，无快速启动；原型的画面替代文案见协同项。 |
| 协助首页与收藏（D27–D30） | `P/js/desktop-pages.js:112`、`:134`、`:157`、`:251`；`P/注意事项.md:95`、`:103`。`F/desktop/DesktopAssistPage.kt:42`、`:76`、`:103`、`:120`、`:130`、`:188`；`F/desktop/DesktopDevicesPage.kt:257`；`F/desktop/business/DesktopLibraryDialogs.kt:31`。 | 8/8 协助双侧都有伙伴 ID 输入、最近空态；各 4 组具名「登录后连接」或「连接」。`M(compact-Light-success-assist)/compact-Light-success-assist-app.aria.yml:23` 至 `:31` 还读出本机 ID、停用监听和零请求；ARIA 存在不等于 640 高度实际首屏。源码有长 ID 换行、复制、仅 Tailnet 去全部设备；普通最近项只回填设备及来源，收藏有加号、空态和按账号添加，无本轮桌面动作／截图覆盖。 |
| 服务器首页（D32–D34、D42） | `P/js/page-servers.js:31`、`:59`、`:83`、`:97`，`P/注意事项.md:85`、`:91`；`F/desktop/DesktopServersPage.kt:47`、`:87`、`:114`、`:229`、`:275`，`F/desktop/DesktopShell.kt:302`，`F/integration/UiProjection.kt:87`。 | 服务器 8/8 双侧标题具名，空卡有对应「去登录」或「查看」。已登录无目标的四图右侧是「先在设备页选择目标，再查询候选线路」，侧栏「待选设备」；比原型夹具同场景仍写「未登录」符合 DTO。添加行只写 TUI 地址及指纹，符合注意事项的桌面不扫码规则。四张成功态玻璃不通过。 |
| 设置（D35–D38） | `P/js/desktop-pages.js:173`、`:185`、`:192`、`:198`、`:204`，`P/css/desktop.css:718`、`:749`；`F/desktop/DesktopSettingsPage.kt:35`、`:54`、`:68`、`:83`、`:92`、`:107`、`:161`。 | `compact-Light-success-mine` 有四标签、常规五行和高亮轨道；系统开关在浏览器显示不可用／刷新，外观样式仍有差。`S/interactions.jsonl:4`、`:7`、`:10` 切线路、安全、关于，`:5`、`:8`、`:11` 有可信指针；用例查每页的对应内容（`R/.github/ui-parity/parity-overlays.spec.mjs:34`，`Q/results.json:3190`）。`S/desktop-settings-route-app.aria.yml:27` 有真空态和「选择」，安全页 `:27` 有「始终开启」，关于页 `:27` 有正式构建版本，`:29` 有许可入口。版本不同是原型示例与正式版本之别；三个次级页签只核内容和切换。 |

## 可单改 UI 的残差

| 位置 | 原型 | 固定实现与复现 | 类型／显著度 |
| --- | --- | --- | --- |
| 服务器首页 · 默认线路空卡玻璃 | `P/css/route.css:88`、`:106` 的圆角范围内连续磨砂、轻噪，无第二层矩形边；结构见 `P/js/page-servers.js:31`。 | `F/theme/PrototypeRouteBackground.kt:91`、`:101`、`:127` 已用边缘 Clamp、加出血的独立模糊层和圆角清除，`F/theme/PrototypeRouteGlass.kt:47` 叠加渐变噪点；`F/desktop/DesktopServersPage.kt:100`、`:114` 使用它。但四张成功态正式半图内仍有硬直的上／左边和底带，圆角线在其外侧。 | 材质／一眼，UI 渲染层。 |
| 侧栏导航地标 | `P/js/app.js:26` 用 `<nav>`。 | `F/desktop/DesktopShell.kt:281` 设遍历分组及「导航」描述，当前浏览器结果未导出导航地标：原型 32/32、正式 0/32，`M(desktop-Dark-success-servers)` 双侧 ARIA 可复核；各按钮仍能单独访问。 | 可访问性／影响地标跳转，UI 语义桥接。 |
| 更多工具 · 弹窗边界和远程开机项 | `P/js/app.js:118` 是 `dialog`；`P/js/desktop-pages.js:215` 的在线工作站开机行是 CSS 置灰／无操作的独立按钮（原型 ARIA 也没标 `[disabled]`）。 | `O/desktop-device-more-tools-app.aria.yml:34`、`:35` 有两层同名汇总按钮，`:36` 将「远程开机」并入标题说明；原型 `:32`、`:39` 有 `dialog` 和独立项目。遮罩与面板双 `clickable` 及置灰时省去点击修饰可解释（`F/theme/PrototypeModal.kt:82`、`:95`；`F/desktop/business/DesktopDeviceDialogs.kt:109`；`F/desktop/DesktopComponents.kt:154`）。 | 可访问性／影响弹窗边界及项目枚举，单改 UI。 |
| 更多工具 · 图标栏下的分隔 | `P/css/components.css:78`、`:88` 的 `.row.plain` 分隔从左 18px 起。 | 同一实看图第二行起，右侧分隔只从文字栏附近开始；`F/desktop/business/DesktopDeviceDialogs.kt:108` 为 64dp 起点。七项顺序、约 66 高的密度和关闭键可保留；`F/desktop/DesktopModals.kt:53`、`:97` 已分开正文滚动。 | 布局／细看，单改 UI。 |
| 常规 · 外观选中的蓝色外晕 | `P/css/desktop.css:796`、`P/css/motion.css:278` 给选中块明显的蓝影。 | `M(compact-Light-success-mine)/compact-Light-success-mine-pair.png` 左侧外晕扩到轨道外，右侧仅较弱贴边影子。`F/desktop/DesktopSettingsPage.kt:168` 的外层裁剪限制 `:183` 的着色阴影；文字、填色和主题动作无需改变。 | 样式／细看，单改 UI。 |

玻璃灰带复测：取已实看的原尺寸并排 PNG，按单侧坐标避开文字和按钮，统计相邻像素行的 R 通道均值（0–255）；同宽度深浅两张结果相同。宽窗 `x=550…1040, y=324→325`：原型 **93.60→93.81**，正式 **83.28→72.67**。窄窗 `x=380…767, y=325→326`：原型 **95.09→95.06**，正式 **85.68→74.51**。断层落在玻璃内侧，并非卡片外沿或字号差；应检查独立模糊层进入圆角遮罩前的合成覆盖，截图不能单独定位渲染器内部的截断点。

## 副屏：面板实拍与反馈源码分开（D39）

- **实拍和 ARIA。** `N/desktop-secondary-screen-pair.png` 证实锚点弹出、底层未整体压暗。两侧同一离线演示手机，在线区均空。原型写「可连接设备」，正式写「在线设备」并明确「副屏连接当前尚未接入」。原型 ARIA `:40` 至 `:44` 将离线行列为按钮（CSS 禁交互），正式 ARIA `:41` 合并为「其他设备 演示手机 离线」文本，`:42` 的「布局方向」仍是按钮。正式未把离线或仅在线写成已可扩展。对看 `P/js/desktop-shell.js:104`、`P/css/desktop.css:857`、`P/注意事项.md:251` 与 `F/desktop/DesktopPopovers.kt:144`、`:171`。
- **关闭与反馈已接线，未实证执行。** 原型先收层再吐演示成功（`P/js/app.js:325`、`P/js/desktop-shell.js:201`）。固定实现在线行先清 `popover`，再走 `unsupported("手机作副屏")`；「布局方向」也先清层（`F/desktop/DesktopPopovers.kt:167`、`:176`）。运行时返回「手机作副屏当前尚未接入」，`F/desktop/DesktopModel.kt:382`、`:583` 将结果显示为 Toast（`F/integration/UiActions.kt:178`、`F/desktop/DesktopShell.kt:152`）。`N/interactions.jsonl:12`、`:13` 只记录顶栏打开，采集在确认「布局方向」节点存在后即截图（`R/.github/ui-parity/parity-scenes.spec.mjs:198`、`Q/results.json:4451`）；没有在线行、布局点击、收层后 Toast 的连续证据。源码交互修正与实际 Windows 扩展屏／触控回传分别记账。

## 后端、引擎及平台协同

| 项 | 两侧差别及所需能力 | 已有证据／显著度 |
| --- | --- | --- |
| 通知模型（D03） | 原型带分类、正文和时间；正式是业务去重提示与待批数，缺时间／类别／已读模型。`P/js/desktop-shell.js:118`、`P/css/desktop.css:902`；`F/desktop/DesktopPopovers.kt:190`。 | `N/desktop-notices-app.aria.yml:42` 只证 0 请求及空态。一眼。 |
| 设备身份、画面与在线限制（D11、D12、D14、D17、D18、D21） | 原型能演示同设备多来源、最近在线、被控计数及独立的屏幕共享许可。正式按可信来源分行，类型未知的 Tailnet 设备进入其他组，投影不含实况缩略图／最近在线时刻；受限提示取是否接收协助，离线优先、被控数只计可核实状态。`P/js/desktop-shell.js:73`、`P/js/desktop-pages.js:24`、`:67`；`F/integration/UiModelProjection.kt:30`、`F/desktop/DesktopDevicesPage.kt:87`、`F/desktop/DesktopModel.kt:494`、`F/desktop/DesktopDevicePage.kt:133`。 | `H/desktop-device-official-phone-reference.aria.yml:24`「该设备没有允许屏幕共享」对正式 `:26`「设备离线」。文案一眼；完整对齐需独立能力状态、设备元数据及可信关联。 |
| 设备工具和快速启动（D19、D20） | 原型有示例应用入列与模拟工具；正式应用弹层提示目录／启动未接入，观看有动作入口，其余工具显示未接入。`P/js/desktop-pages.js:215`、`:237`、`:281`；`F/desktop/DesktopDevicePage.kt:94`、`:265`；`F/desktop/business/DesktopDeviceDialogs.kt:110`、`:134`。 | `O` 的实拍证工具入口、列表、关闭；应用目录、文件、终端、端口、电源需能力支持。操作后一眼。 |
| 协助及收藏凭据（D27–D30） | 原型演示 ID＋验证码刷新、分享，收藏可填验证码；正式按已登录账号、设备 ID、接收开关及审批走实际契约。`P/注意事项.md:95`、`P/js/desktop-pages.js:119`、`:251`；`F/desktop/DesktopAssistPage.kt:76`、`:157`、`F/desktop/business/DesktopLibraryDialogs.kt:31`。 | 成功态协助 ARIA 只证 UI 字段；差异涉及后端凭据、授权和设备归属。一眼。 |
| 服务器健康／读数（D32、D33、D42） | 原型演示实时趋势与「仅打洞／中继可用／离线」。正式保留趋势分支，注册可用加无服务提示用于现有在线判断；可用探测样本才有延迟及 `HTTPS` 标记。「离线／超时」亦可由注册不可用触发，不能据此证明独立探活。`P/js/page-servers.js:31`、`:83`；`F/integration/UiModelProjection.kt:9`、`F/desktop/DesktopServersPage.kt:104`、`:229`。 | `*-success-servers` 只证无候选夹具的「已登录／待测速」。真实健康与读数来源需区分，一眼。 |
| 设置能力与原生窗口（D35–D37） | 更新、定时测速、中继及三个安全项是原型模拟开关，正式按未接入标记；浏览器无系统开关及窗口端口，Windows 壳有拖动、最小化／最大化还原／关闭及系统设置接线。`P/js/desktop-pages.js:185`、`:192`、`:198`、`P/js/desktop-shell.js:47`；`F/desktop/DesktopSettingsPage.kt:54`、`:107`；`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:123`；`R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:63`。 | `*-mine`、`S` 只证浏览器可见文案与控件名称，原生系统及引擎动作仍需取证。设置开关一眼。 |

## 关键缺证及复验点

1. **启动和列表。** 缺全部离线、仅 Tailnet、已登录空设备的实际落点；已证迟到设备不覆盖提前选的「设置」。缺桌面长列表续页、侧栏／设备分组折叠、按页滚动回访、提示条关闭和「如何添加设备」动作（`P/js/app.js:69`、`P/js/desktop-pages.js:80`、`:293`；`F/desktop/DesktopShell.kt:125`、`:342`；`F/desktop/DesktopDevicesPage.kt:52`、`:82`）。现矩阵只有 0 或 4 台的稳定布局场景。
2. **菜单、副屏及工具。** 缺浅色／窄窗锚点、标题悬停、Esc／普通项同动作前后、正数待批／非空通知；副屏缺无手机分支、在线项或「布局方向」点击后的收起及反馈。设备工具缺窄窗下正文滚动／关闭固定、禁用与未接入反馈、快速启动弹层。`P/js/app.js:319`、`P/js/desktop-shell.js:104`、`P/js/desktop-pages.js:215`；`F/desktop/DesktopShell.kt:97`、`:256`，`F/desktop/DesktopPopovers.kt:144`、`:236`，`F/desktop/DesktopDevicePage.kt:83`，`F/desktop/business/DesktopDeviceDialogs.kt:106`。现动作集中在深色宽窗及离线副屏列表。
3. **主页和设置。** 窄窗协助的输入与最近区首屏位置本轮只有语义；缺仅 Tailnet、开启监听、非空最近回填、收藏空／非空与添加的同版桌面取证。服务器矩阵无非空默认线路及真实服务探测状态；未实看未登录玻璃。设置缺实际切换外观、许可正文、原生 Windows DPI／标题拖拽／三窗口动作、系统设置成功及失败反馈。`P/js/desktop-pages.js:112`、`:157`、`:180`，`P/js/page-servers.js:31`；`F/desktop/DesktopAssistPage.kt:120`，`F/desktop/DesktopDevicesPage.kt:257`，`F/desktop/DesktopServersPage.kt:87`，`F/desktop/DesktopSettingsPage.kt:92`、`:177`。浏览器夹具不能替代原生环境。

FAIL
