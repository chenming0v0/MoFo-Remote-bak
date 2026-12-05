# 475 · 电脑端外壳与业务主页独立复验

固定提交 `41ab0a76f890284e7281dba07aa6411c3575a1cb`，[Actions 46866745493 attempt 1](https://github.com/chenming0v0/Chenova-Oreach/actions/runs/46866745493/attempts/1)。覆盖标题栏、侧栏、全部设备与设备主页、远程协助、收藏、线路与登录、设置及桌面弹层。

- `P/` 指唯一原型 `C:/Users/HEI/Desktop/MoFo-Remote(3)`，规则取 `P/注意事项.md`。`R/` 指 `C:/Users/HEI/Desktop/MoFo-Remote(2)/.temp/agent-worktrees/oreach-ui-parity-fix`，`F/` 指其中 `app/src/commonMain/kotlin/io/github/chenming0v0/oreach/ui/`。正式源码及行号取固定提交的 `git show`。
- [BUILD-INFO](build/dist/wasmJs/productionExecutable/BUILD-INFO.json) 中正式提交、gitlink、run 和 attempt 一致。重算了 14 个本区正式 Kotlin blob 和 36 个原型运行依赖的 SHA-256，均吻合清单。72 组 `DesktopRoot` 比较包的版本、app 元数据和 PNG 尺寸一致。32 组主矩阵另逐像素验证拼图左半为原型、右半为正式，正式侧每组都有命中对应入口的可信 Canvas `pointerdown`。
- 主矩阵为 1440×900／960×640、深／浅、未登录／演示登录、四个主页。实看宽深与窄浅的未登录服务器、窄浅的已登录协助、宽浅的未登录设置，以及默认工作站、离线手机、通知和测速弹层共八组。其余结论据同版单图取样、ARIA、动作记录和状态。该包使用 Compose/Wasm 演示数据。

## 宽窄玻璃亮度和旧断层

**左侧静态亮带已对齐，旧横断层未回归。** 原型 `P/js/page-servers.js:31`、`P/css/route.css:88` 先合成模糊和斜向玻璃渐变，`P/css/motion.css:397` 叠左侧 34% 宽、峰值 16% 白色的亮带，`:557` 关闭动画后保留该层。正式 `F/desktop/DesktopServersPage.kt:114` 使用共享玻璃，`F/theme/PrototypeRouteGlass.kt:58` 保留空态透光，`:62` 和 `:75` 在静态分支绘制同规格亮带。`F/theme/PrototypeRouteBackground.kt:101` 的模糊层按圆角裁合。

以下来自八组服务器主矩阵的原始单侧 PNG。`Y=(54R+183G+19B)/256`，玻璃内板高 158 px，原型与正式的顶部分别为 `y=181` 和 `y=184`。按各自板顶取上 `[8,24)`、下 `[100,126)`，避开文字、CTA 和描边。宽窗左／中取 `x=[519,583)`／`[807,869)`，窄窗取 `[353,402)`／`[574,622)`。每个宽度的四种主题及登录组合在这些采样区数值一致，双方均为零条可用线路。

| 视口 | 原型左上／左下／中上／中下 | 正式左上／左下／中上／中下 | 正式减原型 |
| --- | --- | --- | --- |
| 1440×900 | 105.963／105.472／52.370／78.056 | 106.353／106.366／52.264／79.384 | +0.390／+0.894／−0.106／+1.328 |
| 960×640 | 101.305／105.632／50.021／79.482 | 101.022／106.660／50.647／82.822 | −0.283／+1.028／+0.626／+3.341 |

- **亮带峰位。** 以原型 CSS 峰位 17% 为中心取 11 px 宽，上／下正式减原型分别为宽窗 `−0.364／+0.640`、窄窗 `−0.511／+0.577`。左带四个均值差均在 1.03 灰阶内，窄窗中下略亮。证据为 [`desktop-Dark-signed-out-servers`](qa/test-results/parity-matrix-desktop-Dark-signed-out-servers/desktop-Dark-signed-out-servers-pair.png) 和 [`compact-Light-signed-out-servers`](qa/test-results/parity-matrix-compact-Light-signed-out-servers/compact-Light-signed-out-servers-pair.png) 及同组单图。
- **旧断层坐标。** 宽窗 `x=[550,1041), y=324→325`，原型 `93.603→93.813`、正式 `96.880→97.057`。窄窗 `x=[380,768), y=325→326`，原型 `95.093→95.064`、正式 `98.809→98.876`。正式按板顶下移 3 px 复取，两窗邻行差分别为 `+0.183`、`+0.214`。再沿避字的中右列（宽 `[989,1084)`、窄 `[714,787)`）扫板内 `y+6…151`，正式最大邻行均值跳变仅 `1.189／1.342`。两图内均未见横硬边，采样也未发现横硬边移位。

## 同版截图与可信点击

| 项目 | 双侧定位与结果 | 同版证据 |
| --- | --- | --- |
| 标题栏红点 | `P/js/desktop-shell.js:38`、`:42` 和 `P/css/desktop.css:52` 对 `F/desktop/DesktopShell.kt:213`、`:216`。32 组两侧均在铃铛右上检测到 37 个红色像素，主色 `#FF5147`，宽窗边界 `x=1173…1179`，窄窗 `x=693…699`，均为 `y=14…20`。未登录的人形图标与已登录头像均保留该位置。两侧源码常绘红点，打开通知后也保留，这是外观回归通过。 | [`desktop-notices`](qa/test-results/parity-scenes-desktop-notices-and-menu/desktop-notices-pair.png) 可见弹层。该目录 `interactions.jsonl:4` 的铃铛框为 `(1151,7,38,34)`，`:5` 的可信指针命中 `(1170,24)`，正式 ARIA `:41` 起读出通知及请求 `0`。 |
| 启动默认设备与显式切页 | `P/js/desktop-shell.js:17` 对 `F/desktop/DesktopModel.kt:297`、`:412`。两侧在点侧栏前默认打开首台在线的「演示工作站」，标题、账号绑定、进入桌面、工具栏和添加应用都在。正式侧真点「全部设备」后，云端断言详情正文消失且列表设备仍在。未登录四组均见「还没有可控设备」及「去登录」。 | [`desktop-initial-device`](qa/test-results/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-initial-device-pair.png)，同目录 `interactions.jsonl:3`、`:6`、`:8` 依次命中更多工具 `(1214,653)`、关闭 `(720,730)`、全部设备 `(118,280)`。固定 `R/.github/ui-parity/parity-overlays.spec.mjs:28` 先取初始图，`:46` 后验证切页，`results.json` 对应用例首轮通过。 |
| 协助两个标题 | `P/js/desktop-pages.js:129`、`:135`、`P/css/desktop.css:583` 对 `F/desktop/DesktopAssistPage.kt:53`、`:58`、`:108`。八组协助的两侧 ARIA 均导出「本设备」「远控伙伴设备」为标题，窄窗实看两标题都完整。四组演示登录的正式快照均有具名总开关及官方、自建两个接收开关。 | [`compact-Light-success-assist`](qa/test-results/parity-matrix-compact-Light-success-assist/compact-Light-success-assist-pair.png)，`interactions.jsonl:1`、`:2` 命中「开始协助」`(118,368)`，正式 ARIA `:23`、`:29` 报两个标题。接收开关实现见 `F/desktop/business/DesktopApprovalDialogs.kt:75`。 |
| 设备布局与工具入口 | `P/js/desktop-pages.js:24`、`:66`、`:215`、`P/css/desktop.css:360`、`P/注意事项.md:15` 对 `F/desktop/DesktopDevicesPage.kt:52`、`F/desktop/DesktopDevicePage.kt:81`、`:123`、`F/desktop/business/DesktopDeviceDialogs.kt:101`。登录后列表保留添加设备条和电脑／手机分组。离线手机两侧均铺整块横幅，工作站的更多工具有七项，正式「远程开机」明确禁用。 | [`desktop-device-official-phone`](qa/test-results/parity-scenes-desktop-device-official-phone/desktop-device-official-phone-pair.png)，`interactions.jsonl:5` 命中手机行 `(838,651)`。[`desktop-device-more-tools` 正式 ARIA](qa/test-results/parity-overlays-desktop-op-83b63-d-keeps-explicit-navigation/desktop-device-more-tools-app.aria.yml) 第 34 行起有对话框、七项和关闭。 |
| 服务器及设置 | `P/js/page-servers.js:94`、`P/注意事项.md:91` 对 `F/desktop/DesktopServersPage.kt:46`、`:278`。默认线路、登录、我的服务器和添加入口在位，正式添加行提示粘贴 TUI 地址和证书指纹。`P/js/desktop-pages.js:173`、`P/css/motion.css:281` 对 `F/desktop/DesktopSettingsPage.kt:38`、`:160` 和 `F/theme/PrototypeSegmentGlow.kt:11`，浅色选中蓝晕可见，线路／安全／关于均有可信点按及对应快照。 | [`desktop-Light-signed-out-mine`](qa/test-results/parity-matrix-desktop-Light-signed-out-mine/desktop-Light-signed-out-mine-pair.png)，`parity-overlays-desktop-settings-secondary-tabs/interactions.jsonl:5`、`:8`、`:11`。 |
| 菜单与副屏入口 | `P/js/desktop-shell.js:104`、`:153`、`P/css/desktop.css:813` 对 `F/desktop/DesktopPopovers.kt:55`、`:144`、`:235`。菜单七项顺序一致，副屏保留一句说明、离线手机和「布局方向」。正式说明标明功能当前尚未接入。 | `parity-scenes-desktop-notices-and-menu/interactions.jsonl:6`、`:10` 是外点 `(720,868)`，`:9`、`:13` 分别真点菜单、副屏。该组 `desktop-menu` 与 `desktop-secondary-screen` 的 ARIA 对应打开后的内容。 |

**收藏移除名称在固定源码已修。** 原型 `P/js/desktop-pages.js:164` 的垃圾桶用 `aria-label="取消收藏"`，`:333` 执行删除。正式 `F/desktop/DesktopDevicesPage.kt:273` 的非空行在 `:295` 传 `label = "取消收藏"`，`F/desktop/DesktopComponents.kt:299` 将它导出为具名按钮，仍经 `F/desktop/DesktopModel.kt:578` 切换收藏。该结果为源码确认，实际朗读及移除后的列表变化缺证。

## 已确认的 UI 实差

| 位置 | 原型与正式 | 证据 | 类型／显著度／归属 |
| --- | --- | --- | --- |
| 侧栏导航地标 | `P/js/app.js:26` 用 `<nav>` 包住侧栏。`F/desktop/DesktopShell.kt:281`、`:283` 提供了遍历分组和「导航」描述，浏览器快照仍把按钮平铺为顶层节点。逐个按钮可访问，按地标跳到导航的入口缺失。 | 主矩阵原型 `navigation` 为 32/32，正式为 0/32。`desktop-initial-device-reference.aria.yml:6` 与 `desktop-initial-device-app.aria.yml:9` 可直接对照。 | 无障碍语义／中／共享 UI 与 Web 语义桥接可改 |
| 默认线路空卡中下部 | `P/css/route.css:88` 的背景合成与 `F/theme/PrototypeRouteGlass.kt:53` 的叠层仍有轻微差别。左侧偏暗已收敛，窄窗中下偏亮 `3.341`。在内宽 60%–65%、板内 `y=[100,126)` 的无字区，宽窗偏亮 `3.890`、窄窗 `5.742`。 | 两档空卡单图和上文测量，按 `x=[918,957)`／`[659,690)` 可复算。 | 视觉色阶／低、细看／共享 UI 可单改 |

## 关键缺证

1. **非空最近连接与收藏专页。** 八组协助的双侧 ARIA 全是「还没有记录」。72 组 `DesktopRoot` 的已抓取快照未见「清除记录」、收藏页页头／添加入口或收藏移除名称，侧栏「收藏设备」只证明入口存在。`P/js/desktop-pages.js:142`、`:157`、`:299` 对 `F/desktop/DesktopAssistPage.kt:134`、`:176`、`F/desktop/DesktopDevicesPage.kt:257` 可静态核对换行、收藏／取消、删除及清除。仍缺非空项换行、ID 回填、星标切换、清除、收藏页垃圾桶具名及移除前后的同版截图、ARIA 和可信动作。
2. **正式非空通知。** 本包只有一组打开通知，正式 ARIA `:42`、`:43` 是请求 `0` 和「暂无新通知」。缺非零请求或实际消息进入弹层后的呈现与动作，常亮红点本身无法区分有未读和无未读。相关数据及行样式见下节。
3. **有可用线路的主页玻璃。** 八组服务器首页及两个桌面默认线路弹层组，比较元数据的两侧 `available_route_count` 均为 0。`P/js/page-servers.js:44` 对 `F/desktop/DesktopServersPage.kt:106`、`:132` 有非空分支。实看的 [`desktop-default-route-measured`](qa/test-results/parity-scenes-desktop-defa-7bca7-ers-after-browsing-a-device/desktop-default-route-measured-pair.png) 在 `interactions.jsonl:13` 真点测速，`demo-dto.json` 有两条带响应的 `/v0/capabilities`，画面仍是空默认线路卡，显示的是服务器 HTTPS 测速。缺同版非空卡的线路名、状态、延迟和曲线；本包的桌面玻璃取证为静帧，动态扫光缺连续帧。
4. **其他未采的壳状态。** 副屏本包只打开至离线分组，在线行和「布局方向」的点击回执缺证。协助矩阵覆盖未登录和官方＋自建演示登录，未采只登录 Tailscale 的主页及各来源监听切换前后。`P/js/desktop-shell.js:108`、`P/js/desktop-pages.js:128` 对 `F/desktop/DesktopPopovers.kt:153`、`:171`、`F/desktop/DesktopAssistPage.kt:47` 和 `F/desktop/business/DesktopApprovalDialogs.kt:88`。

## 原生与业务协同

- **协助与设备状态。** `P/js/desktop-pages.js:119`、`:135` 和 `P/注意事项.md:207` 是设备 ID 加验证码的演示，`F/desktop/DesktopAssistPage.kt:72`、`:107`、`:161` 显示复制 ID、本机批准和分账号接收。两标题对齐，验证码与接收入口差异需产品和授权能力共同决定。离线手机对图中原型先报「该设备没有允许屏幕共享」，正式先报「设备离线」，在线但不接收时才报相应原因。真实接收状态从 `F/integration/UiModelProjection.kt:39` 投影，由 `F/desktop/DesktopDevicePage.kt:145` 决定显示优先级，原型顺序见 `P/js/desktop-pages.js:30`。
- **通知数据。** `P/js/desktop-shell.js:118` 与 `P/css/desktop.css:902` 渲染三条示例的图标、正文和时间。`F/desktop/DesktopPopovers.kt:190` 固定呈现协助请求入口，普通快照消息去重后用纯文本显示。如需类别图标、时间与已读行为，须由通知事件提供对应字段，届时再验非空行。
- **平台与能力。** 副屏扩展与触控回传、远程应用目录及启动、更多工具中仍走未接入提示的动作，需要平台或业务接口。原型模拟入口见 `P/js/desktop-shell.js:201`、`P/js/desktop-pages.js:237`，正式接线见 `F/desktop/DesktopPopovers.kt:167`、`F/desktop/business/DesktopDeviceDialogs.kt:120`、`:144`。开机启动、防休眠在浏览器图中明确不可用，真实设置端口和主窗口拖动、最小化、最大化／还原、关闭接在 `R/desktopApp/src/main/kotlin/io/github/chenming0v0/oreach/desktop/DesktopWindow.kt:101`、`:123`，本包仅证标题栏控件和预览状态。自动更新、自动测速和部分安全设置的限制见 `F/desktop/DesktopSettingsPage.kt:55`、`:75`、`:83`。
- **线路语义。** `P/js/desktop-shell.js:82`、`P/js/page-servers.js:35` 在有账号但无线路时仍显示「未登录」或引导登录。正式 `F/desktop/DesktopShell.kt:308` 和 `F/desktop/DesktopServersPage.kt:118` 根据目标、查询、可用线路分别提示，保留已登录但待选设备的真实状态。已测服务器行显示 HTTPS 耗时，实际线路可拨状态仍由 `F/desktop/DesktopModel.kt:448` 的线路投影提供。

左侧亮带、旧断层、红点、默认工作站及协助标题通过所采状态。侧栏地标仍缺，非空历史／收藏、正式非空通知和有线路的主页仍缺关键证据。

FAIL
