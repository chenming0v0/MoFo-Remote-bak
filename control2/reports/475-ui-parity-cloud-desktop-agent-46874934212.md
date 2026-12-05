# 475 · 桌面外壳与业务主页独立复验

正式提交 `e5f490122b56011a79d12943fbe6a6659926ddca`，[Actions 46874934212 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46874934212/attempts/1)。本轮紧凑窗收藏页能读到「取消收藏」的按钮名称，但鼠标命中框实测为零宽，取消流程停在该步。最近连接的回填、单删和清空均已走通。

`P/` 指只读原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`。`R/` 指正式工作树 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F/` 指该提交下的 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`。正式行号来自 `git show e5f490122b56011a79d12943fbe6a6659926ddca:<路径>`。图包使用 Compose/Wasm 演示数据，拼图左为原型、右为正式。

按 [514 的 475 范围](<C:/Users/HEI/Desktop/MoFo-Remote(2)/control2/tasks/514-ui-parity-cloud-review-46874934212.md:12>) 复验。[BUILD-INFO](build/dist/wasmJs/productionExecutable/BUILD-INFO.json) 的提交、gitlink、运行号及 attempt 与 72 组 `DesktopRoot` 的比较和正式元数据一致，53 组为 1440×900，19 组为 960×640，原图、差异图与拼图齐备。重算的 36 个原型依赖和 14 个正式 Kotlin 文件 SHA-256 与清单吻合。32 组主矩阵覆盖宽窄、深浅、未登录与演示登录、四个主页，逐像素核过拼图左右顺序，每组都有可信 Canvas 指针记录。

## 紧凑窗最近连接与收藏

本组 960×640、深色、演示登录。原型使用九位演示 ID `246 813 579` 和 `135 792 468`，正式用 `6a` 和 `7b` 各重复 32 次的设备 ID。下表的点击行号均指同组 [`interactions.jsonl`](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/interactions.jsonl)。固定云端用例从 `R/.github/ui-parity/parity-library.spec.mjs:66` 开始。

| 项目 | 原型与正式起始行 | 同版实证 |
| --- | --- | --- |
| 非空历史与换行 | `P/js/desktop-pages.js:142`、`P/css/desktop.css:675` 渲染可折行胶囊，内含星标、ID 与删除。`F/desktop/DesktopAssistPage.kt:134`、`:177` 用 `FlowRow` 和每项独立动作。 | 正式两枚长 ID 胶囊分两行，一枚已收藏，两个删除均具名。图中原型短 ID 胶囊同行。第 3 行删除按钮仅露 20 px，第 5 行可信滚动后第 6 行露全 32 px。证据为[非空对照图](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/compact-library-recent-pair.png)及同组正式 ARIA 第 33 行起。 |
| 回填伙伴 | `P/js/desktop-pages.js:303` 写回伙伴输入，`F/desktop/DesktopAssistPage.kt:190` 写入对应 `device.id` 和 `device.profileId`，显式连接入口在 `:127`。 | 第 7、8 行在 `(587,464)` 点 `6a…` 并命中 Canvas。用例 `:72` 执行动作，到达 `:74` 的 `expectPartnerFilled`，其 `:33` 起断言两侧完整输入值及零 `connect`。清空后的图仍见已回填的输入和可用连接按钮。 |
| 单删与清空 | `P/js/desktop-pages.js:307` 单删、`:299` 清空，`F/desktop/DesktopAssistPage.kt:202`、`:139` 分别分派 `RemoveRecent` 和 `ClearRecent`。实现按 `trustKey` 删除历史并保留收藏。见 `F/integration/UiActions.kt:174`、`R/app/src/commonMain/kotlin/io/github/chenming0v0/oreach/domain/DeviceLibrary.kt:63`。 | 第 10、11 行真点删除 `(852,464)`。第 12 行的相邻项仍有 `7b…`，用例 `:78`、`:79` 已断言只余一条及备用 ID。第 12、13 行真点清除 `(857.5,426)`，两侧显示「还没有记录」，正式显示「最近连接记录已清除」。后续收藏页仍有同一伙伴。见[清空对照图](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/compact-library-recent-empty-pair.png)。 |
| 收藏入口与具名按钮 | `P/js/desktop-pages.js:157`、`:164` 渲染「添加收藏设备」和具名垃圾桶，`:333` 删收藏。`F/desktop/DesktopDevicesPage.kt:257`、`:295` 具名垃圾桶绑定 `F/desktop/DesktopModel.kt:578`，`F/desktop/DesktopComponents.kt:282` 把标签导出为按钮语义。 | 第 15、16 行真点侧栏收藏 `(118,410)`，两侧均显示「演示伙伴设备」，正式 ARIA 第 22 行为页标题、第 25 行为「连接」、第 26 行为「取消收藏」。用例走过 `:88` 的 enabled 断言与 `:89` 抓图。见[收藏对照图](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/compact-library-favorites-pair.png)及[正式 ARIA](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/compact-library-favorites-app.aria.yml)。 |

**阻断实差 · 收藏行的取消按钮无点击面积。** 原型行尾的连接和垃圾桶可见，行样式见 `P/css/desktop.css:526`、`:560`，按钮见 `P/js/desktop-pages.js:160`。正式图里两项均不可见。`F/desktop/DesktopDevicesPage.kt:275` 的行宽为 636 px，两侧各留 14 px。`:283` 的 ID 文本可换行，作为无权重子项优先测量。日志第 26 行中它从 `x=430` 起占 456 px，加右侧 16 px 内边距正好到行内右缘 `x=902`，后置按钮分不到宽度。第 17、20、23、26 行四次定位取消按钮，均为 `(x=902,y=147,w=0,h=34)`、`point=null`、`ready=false`。滚动容器的内容与可视高度均为 189 px，三次可信滚轮后几何值一致。属布局和交互，一眼可见，界面可单改。见[动作记录](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/interactions.jsonl)及 [云端结果](qa/test-results/results.json) 第 601 行起。

云端用例停在 `R/.github/ui-parity/parity-library.spec.mjs:90`，正式取消没有发出可信指针，也未进入 `:91` 的原型取消与 `:94` 的双侧收藏空态抓图。68 条 [`demo-dto.json`](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/demo-dto.json) 无 `connect` 或 `routes`，104 条 [`preview-state-history.json`](qa/test-results/parity-library-compact-des-b4cc9-cent-and-removes-a-favorite/preview-state-history.json) 中两槽均无目标和连接忙态。取消前后的收藏列表变化仍缺证。

## 服务器主页玻璃

`P/js/page-servers.js:31`、`P/css/route.css:88` 绘制默认线路卡和内玻璃，`P/css/motion.css:397` 的左侧亮带占 34% 宽、中央白色透明度 16%，`:557` 关动效后保留此层。`F/desktop/DesktopServersPage.kt:114` 使用 `F/theme/PrototypeRouteGlass.kt:58`、`:62`、`:75` 的空态透光和静态带，`F/theme/PrototypeRouteBackground.kt:101` 按圆角合成玻璃模糊区。宽窄两档均恢复左侧亮带。

以八组服务器主矩阵的原始单侧图计算灰阶 `Y=(54R+183G+19B)/256`。原型与正式内板顶分别为 `y=181`、`184`，上、下取板内 `[8,24)`、`[100,126)`。宽窗左、中、偏右样区横坐标分别为 `[519,583)`、`[807,869)`、`[918,957)`，窄窗为 `[353,402)`、`[574,622)`、`[659,690)`。每档四种登录和主题组合的取样相同。

| 视口 | 原型左上／左下／中上／中下 | 正式左上／左下／中上／中下 | 偏右下方差值，正式减原型 |
| --- | --- | --- | --- |
| 1440×900 | 105.963／105.472／52.370／78.056 | 106.353／106.366／52.264／79.384 | +3.89 |
| 960×640 | 101.305／105.632／50.021／79.482 | 101.022／106.660／50.647／82.822 | +5.74 |

四个左侧均值差的绝对值均不超过 1.03 灰阶，内宽 17% 峰位附近的 11 px 样带差不超过 0.65。旧横断层位置复取宽窗 `x=[550,1041), y=324→325`、窄窗 `x=[380,768), y=325→326`，正式邻行差为 `+0.177`、`+0.067`，按正式板顶下移 3 px 后为 `+0.183`、`+0.214`。再取中右无字区宽窗 `x=[989,1084)`、窄窗 `x=[714,787)`，扫描板内第 6 至 151 行，正式最大邻行差分别为 `1.189`、`1.342`，实看未再出现横硬边。证据为[宽深登录](qa/test-results/parity-matrix-desktop-Dark-success-servers/desktop-Dark-success-servers-pair.png)、[窄深登录](qa/test-results/parity-matrix-compact-Dark-success-servers/compact-Dark-success-servers-pair.png)、[宽浅登录](qa/test-results/parity-matrix-desktop-Light-success-servers/desktop-Light-success-servers-pair.png)、[窄浅登录](qa/test-results/parity-matrix-compact-Light-success-servers/compact-Light-success-servers-pair.png)、[窄浅未登录](qa/test-results/parity-matrix-compact-Light-signed-out-servers/compact-Light-signed-out-servers-pair.png)及八组单图。

## 其余已验证的回归

| 项目 | 双侧定位与验证结果 | 同版证据 |
| --- | --- | --- |
| 标题栏与铃铛 | `P/js/desktop-shell.js:38`、`P/css/desktop.css:52` 对 `F/desktop/DesktopShell.kt:213`。32 组两侧均有 `#FF5147` 红点，宽窗范围 `x=1173…1179`，窄窗 `x=693…699`，均为 `y=14…20`。未登录人形、已登录头像、打开通知时的红点均在。两侧源码常绘红点。 | [通知对照图](qa/test-results/parity-scenes-desktop-notices-and-menu/desktop-notices-pair.png)。同组动作第 4、5 行点通知 `(1170,24)`，正式 ARIA 第 41 行起为通知、协助请求 `0`、暂无新通知。 |
| 默认工作站与显式导航 | `P/js/desktop-shell.js:18`、`:30` 与 `F/desktop/DesktopModel.kt:297`、`:412` 首选可见在线设备。正式首图在侧栏点击前已进入「演示工作站」。正式点「全部设备」后，云端断言设备详情消失且列表仍有工作站。未登录四组两侧均有「还没有可控设备」和「去登录」。 | [默认设备](qa/test-results/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-initial-device-pair.png)同组动作第 3、6、8 行分别命中更多工具、关闭、全部设备。`R/.github/ui-parity/parity-overlays.spec.mjs:28` 取首图，`:46` 起验证切页。另见[未登录空态](qa/test-results/parity-matrix-desktop-Dark-signed-out-devices/desktop-Dark-signed-out-devices-pair.png)。 |
| 设备列表、详情与工具 | `P/js/desktop-pages.js:24`、`:67`、`:95`、`:215`、`P/注意事项.md:15` 对 `F/desktop/DesktopDevicesPage.kt:52`、`F/desktop/DesktopDevicePage.kt:48`、`:123`、`F/desktop/business/DesktopDeviceDialogs.kt:101`。列表含引导条、电脑和手机分组及本机在线，工作站有标题旁「更多」与绑定数。离线手机仍铺整块横幅。更多工具七项和行间线可见，正式「远程开机」标记禁用。 | [离线手机](qa/test-results/parity-scenes-desktop-device-official-phone/desktop-device-official-phone-pair.png)同组动作第 5 行真实命中 `(838,651)`。[更多工具](qa/test-results/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-device-more-tools-pair.png)正式 ARIA 第 34 行起。[工作站详情](qa/test-results/parity-scenes-desktop-device-official-workstation/desktop-device-info-pair.png)见设备 ID、来源、重命名及完成。 |
| 协助双标题与页内反馈 | `P/js/desktop-pages.js:129`、`:135`、`P/css/desktop.css:583` 对 `F/desktop/DesktopAssistPage.kt:53`、`:58`、`:108`。八组两侧均导出「本设备」「远控伙伴设备」标题。已登录正式侧有总开关和两个具名来源开关。清空反馈位于内容底部中央，原型位置规则在 `P/css/components.css:416`，正式在 `F/desktop/DesktopShell.kt:152`、`F/desktop/DesktopComponents.kt:532`。 | [窄浅协助](qa/test-results/parity-matrix-compact-Light-success-assist/compact-Light-success-assist-pair.png)同组动作第 1、2 行命中开始协助，另见紧凑窗清空图及 ARIA 第 39 行。 |
| 服务器首页与测速 | `P/js/page-servers.js:94`、`P/注意事项.md:83` 对 `F/desktop/DesktopServersPage.kt:46`、`:278`。登录、我的服务器、添加入口在位，正式明确提示粘贴 TUI 输出的地址与指纹。登录后空卡可真点「查看」。浏览工作站再回服务器并真点测速，正式自建行显示信号格及 `538 ms HTTPS`。 | [未选目标时的默认线路](qa/test-results/parity-scenes-desktop-default-route-before-choosing-a-target/desktop-default-route-pair.png)动作第 5 行命中卡片。[测后对照](qa/test-results/parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device/desktop-default-route-measured-pair.png)动作第 13 行命中 `(614,660)`，正式 ARIA 第 29、36 行和两条带响应的 `GET /v0/capabilities` DTO 对证。 |
| 设置四页签 | `P/js/desktop-pages.js:173`、`:185`、`:337`、`P/css/desktop.css:718` 对 `F/desktop/DesktopSettingsPage.kt:32`、`:160`。四页签均在位，浅色选中蓝晕可见，关于显示应用版本及 AGPL-3.0。线路、安全、关于均完成真实切换。 | [常规浅色](qa/test-results/parity-matrix-desktop-Light-signed-out-mine/desktop-Light-signed-out-mine-pair.png)、[线路](qa/test-results/parity-overlays-desktop-settings-secondary-tabs/desktop-settings-route-pair.png)、[安全](qa/test-results/parity-overlays-desktop-settings-secondary-tabs/desktop-settings-safe-pair.png)、[关于](qa/test-results/parity-overlays-desktop-settings-secondary-tabs/desktop-settings-about-pair.png)。后组三次可信指针在动作第 5、8、11 行。 |
| 主菜单与副屏入口 | `P/js/desktop-shell.js:104`、`:153`、`P/css/desktop.css:813` 对 `F/desktop/DesktopPopovers.kt:55`、`:144`、`:236`。菜单七项顺序一致，副屏弹层显示离线手机及「布局方向」。 | [菜单](qa/test-results/parity-scenes-desktop-notices-and-menu/desktop-menu-pair.png)、[手机作副屏](qa/test-results/parity-scenes-desktop-notices-and-menu/desktop-secondary-screen-pair.png)。同组动作第 6、10 行可信外点，第 9、13 行分别真点菜单、副屏，两次弹层均成功切换。 |

## 其余界面实差

| 位置 | 原型与正式起始行 | 同版证据与归属 |
| --- | --- | --- |
| 收藏页头添加按钮底色 | `P/js/desktop-pages.js:168`、`P/css/desktop.css:252` 的带加号圆角按钮足 36 px。`F/desktop/DesktopDevicesPage.kt:260` 已加图标，`:262` 仅给内层内容行铺底色。`F/desktop/DesktopComponents.kt:132` 的外层常态底色透明。 | 收藏图中正式底色只覆盖 `y=78…97`，在文字下方平截，原型底色覆盖 `y=79…114`。加号和名称可见。样式／细看／界面可单改。 |
| 侧栏没有导航地标 | `P/js/app.js:20`、`:26` 使用 `<nav>`，`F/desktop/DesktopShell.kt:281`、`:283` 提供遍历组和「导航」描述。 | 32 组原型 ARIA 均有 `navigation`，正式 0 组。正式按键仍可访问，按地标定位侧栏的入口缺失。见默认设备原型 ARIA 第 6 行、正式第 9 行。无障碍／中／共享 UI 与 Web 语义桥接。 |
| 空线路玻璃中下与偏右亮度 | `P/css/route.css:88` 与 `F/theme/PrototypeRouteGlass.kt:53` 的玻璃合成仍有余差。 | 八组像素中，中央下部正式高 `1.33／3.34` 灰阶，偏右下部高 `3.89／5.74`。窄窗灰雾更亮。色阶／细看／共享 UI 可单改。 |
| 设置线路页的转交导航 | `P/js/desktop-pages.js:192`、`:197` 提示在自建服务器详情单独设置，并有「线路与登录」按钮。`F/desktop/DesktopSettingsPage.kt:77`、`:155` 显示「当前不可用」，该行缺少跳转。 | 线路页对图及正式 ARIA 第 29 行。入口与文案属界面，转交开关需能力接入，详情现状见 `F/desktop/business/DesktopServerDialogs.kt:161`。 |

## 关键缺证

- **收藏动作闭环。** 当前唯一桌面非空收藏页卡在零宽垃圾桶，取消后的空态与状态写入缺证。最近胶囊的星标切换、收藏页「添加收藏设备」打开和保存也无本区可信动作。两侧对应 `P/js/desktop-pages.js:311`、`:319`、`:333` 与 `F/desktop/DesktopAssistPage.kt:185`、`F/desktop/DesktopDevicesPage.kt:260`、`:295`。
- **正式非空通知。** 72 组中唯一打开通知的场景只有请求 `0` 和空提示，缺正式消息或待办进入弹层、进入请求列表后的动作。常亮红点只验得外观。两侧见 `P/js/desktop-shell.js:118` 与 `F/desktop/DesktopPopovers.kt:190`、`F/desktop/DesktopModel.kt:579`。
- **可用线路主页与动态扫光。** 八组服务器主页及两组默认线路弹层比较均为零可用线路。HTTPS 测速见上表，缺非空卡的线路名、状态、延迟和曲线，以及桌面玻璃连续动效帧。两侧非空分支见 `P/js/page-servers.js:44`、`F/desktop/DesktopServersPage.kt:132`，扫光见 `P/css/motion.css:397`、`F/theme/PrototypeRouteGlass.kt:49`。
- **壳与设置的操作状态。** 首次无在线但有离线设备、已登录且列表空的分支缺图。两档主矩阵之外的工具栏紧凑断点、侧栏折叠及切页返回滚动位置、标题提示悬停缺成对动作。见 `P/js/desktop-shell.js:18`、`:38`、`:60`、`P/js/app.js:54` 和 `F/desktop/DesktopModel.kt:412`、`F/desktop/DesktopDevicesPage.kt:210`、`F/desktop/DesktopDevicePage.kt:83`、`F/desktop/DesktopShell.kt:126`、`:256`、`:342`。设置有页签真点，主题切换及重开、桌面许可弹层缺同版动作，见 `P/js/desktop-pages.js:190`、`:207`、`P/js/modal-misc.js:116` 与 `F/desktop/DesktopSettingsPage.kt:95`、`:160`、`F/desktop/DesktopModals.kt:83`。
- **副屏和接收分支。** 副屏仅有离线手机，在线行和「布局方向」缺点击回执。协助仅有未登录及官方加自建，缺仅 Tailscale 登录的桌面协助、各来源监听切换前后。见 `P/js/desktop-shell.js:104`、`P/js/desktop-pages.js:119`、`P/注意事项.md:95` 与 `F/desktop/DesktopPopovers.kt:144`、`F/desktop/DesktopAssistPage.kt:44`、`F/desktop/business/DesktopApprovalDialogs.kt:75`。

## 业务与平台协同

- **协助授权与设备状态。** 原型本设备卡及伙伴说明按 ID 加验证码展示，正式用复制设备 ID、请求在本机批准、按账号监听。设备页叠层在本组离线手机分别写「该设备没有允许屏幕共享」和「设备离线」，正式按实际离线、接收状态优先级渲染。见 `P/js/desktop-pages.js:30`、`:119`、`:135`、`P/注意事项.md:205` 与 `F/desktop/DesktopAssistPage.kt:81`、`:107`、`:161`、`F/desktop/DesktopDevicePage.kt:145`、`F/integration/UiModelProjection.kt:39`。授权、验证码及真实监听要与协议和服务状态一同验收。
- **通知与线路数据。** 原型带类别、正文和时间的通知由 `P/js/desktop-shell.js:118` 固定演示，正式 `F/desktop/DesktopPopovers.kt:190` 合并运行时提示并常驻协助请求入口。时间、类别和已读需事件数据。线路侧原型使用 `P/js/desktop-shell.js:82`、`P/js/page-servers.js:31`、`:83` 的示例线路与状态，正式 `F/desktop/DesktopShell.kt:308`、`F/desktop/DesktopServersPage.kt:118`、`:232` 根据目标、账号、注册状态及 HTTPS 样本分别显示「待选设备」、已登录和测量结果。可拨线路由 `F/desktop/DesktopModel.kt:448` 投影，独立服务可达性需数据源。
- **桌面能力。** 原型副屏和应用目录是演示入口，见 `P/js/desktop-shell.js:104`、`:201`、`P/js/desktop-pages.js:237`。正式副屏扩展与触控、远程应用目录与启动、更多工具中的部分动作仍需平台或业务能力。见 `F/desktop/DesktopPopovers.kt:167`、`F/desktop/business/DesktopDeviceDialogs.kt:120`、`:144`。设置里自动更新、定时测速、自动中继、锁屏、静音及防窥在正式图明确标不可用，证书指纹提醒标为始终开启。见 `P/js/desktop-pages.js:185`、`:192`、`:198`、`P/注意事项.md:256` 与 `F/desktop/DesktopSettingsPage.kt:55`、`:75`、`:82`。
- **原生窗口及系统设置。** 原型标题栏窗口图标与常规开关在 `P/js/desktop-shell.js:47`、`P/js/desktop-pages.js:185`。正式窗口动作和拖动在 `R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:123`，正常 Windows 启动注入开机启动及防休眠端口，见 `R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/settings/WindowsSystemSettings.kt:106`。浏览器常规图只验证「不可用／刷新」的呈现。实际拖动、缩放、最小化、最大化／还原、关闭及系统开关读写仍需原生证据。

FAIL
